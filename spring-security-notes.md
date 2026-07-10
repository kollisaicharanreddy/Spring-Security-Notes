# Spring Security — Complete Study Notes

> **Target:** Java developers who know Spring Boot but are new to Spring Security.
> **Purpose:** Quick learning, revision, and interview preparation.

---

# TABLE OF CONTENTS

| Part | Topic |
|------|-------|
| I | Security Fundamentals |
| II | HTTP & Web Security Basics |
| III | Spring Security Architecture |
| IV | Core Spring Security Concepts |
| V | Authentication in Spring Security |
| VI | JWT |
| VII | OAuth 2.0 & Social Login |
| VIII | OpenID Connect |
| IX | Method Security |
| X | Advanced Topics |
| XI | Production Security |
| XII | Final Project Summary |

---

# PART I — SECURITY FUNDAMENTALS

---

## 1.1 Introduction to Security

**Why security exists:**
- Applications handle sensitive data (passwords, payments, personal info).
- Without security, anyone can access, modify, or steal that data.

**What application security covers:**
- Who can access the system → **Authentication**
- What they can do → **Authorization**
- Protecting data in transit → **Encryption**
- Preventing attacks → **Input validation, headers, rate limiting**

---

## 1.2 Authentication

**Definition:** Verifying *who you are*.

**Why it matters:** Before giving access, the system must confirm your identity.

**Key points:**
- User provides credentials (username + password, token, biometric).
- System verifies credentials.
- If valid → identity confirmed.

**Simple analogy:** Showing your ID at the door.

**Common authentication methods:**
| Method | Description |
|--------|-------------|
| Username + Password | Most common |
| Token (JWT) | Stateless, used in APIs |
| OAuth | Third-party login (Google, GitHub) |
| OTP | One-time password via SMS/email |
| Biometric | Fingerprint, face recognition |


---

## 1.3 Authorization

**Definition:** Determining *what you are allowed to do*.

**Why it matters:** Even authenticated users should only access what they are permitted to.

**Key points:**
- Happens **after** authentication.
- Based on roles or permissions.
- Examples: ADMIN can delete users, USER can only view their profile.

**Simple analogy:** You entered the building (authenticated). But only certain floors are accessible (authorized).

---

## 1.4 Identity, Credentials, Principal

| Term | Definition |
|------|------------|
| **Identity** | Who you claim to be (username, email) |
| **Credentials** | Proof of identity (password, token, certificate) |
| **Principal** | The currently authenticated user/entity in the system |

**In Spring Security:**
- `Authentication` object holds the principal + credentials + authorities.
- After login, the principal is stored in `SecurityContext`.

---

## 1.5 Roles, Authorities, Permissions

| Term | Definition | Example |
|------|------------|---------|
| **Role** | A broad group of permissions | `ROLE_ADMIN`, `ROLE_USER` |
| **Authority** | A fine-grained permission | `user:read`, `user:delete` |
| **Permission** | Often used interchangeably with authority | `product:write` |

**Key points:**
- In Spring Security, roles are authorities prefixed with `ROLE_`.
- `hasRole("ADMIN")` internally checks for `ROLE_ADMIN`.
- `hasAuthority("user:read")` checks exact string match.

---

## 1.6 Authentication vs Authorization

| | Authentication | Authorization |
|-|---------------|---------------|
| **Question** | Who are you? | What can you do? |
| **When** | First | After authentication |
| **Failure result** | 401 Unauthorized | 403 Forbidden |
| **Based on** | Credentials | Roles / Permissions |
| **Spring class** | `AuthenticationManager` | `AccessDecisionManager` |

---

# PART II — HTTP & WEB SECURITY BASICS

---

## 2.1 HTTP vs HTTPS

| | HTTP | HTTPS |
|-|------|-------|
| **Stands for** | HyperText Transfer Protocol | HTTP Secure |
| **Encryption** | None | TLS/SSL encrypted |
| **Port** | 80 | 443 |
| **Data safety** | Visible to anyone | Encrypted in transit |
| **Use in prod** | ❌ Never | ✅ Always |

**Why HTTPS matters:**
- Passwords sent over HTTP can be intercepted (man-in-the-middle attack).
- HTTPS encrypts data between client and server.

---

## 2.2 TLS / SSL

**TLS (Transport Layer Security):** The protocol that encrypts HTTP traffic.
**SSL (Secure Sockets Layer):** Older predecessor to TLS. Often used interchangeably.

**How TLS works (simplified):**
```
Client                          Server
  |------- Hello + cipher list -->|
  |<------ Certificate + key -----|
  |------- Session key (encrypted)|
  |<====== Encrypted channel =====>|
```

**Key points:**
- TLS uses asymmetric encryption to establish a session.
- Then uses symmetric encryption for actual data transfer (faster).
- Certificate is issued by a trusted Certificate Authority (CA).


---

## 2.3 Request-Response Lifecycle

```
Browser/Client
    |
    |-- HTTP Request (GET /api/users) -->
    |   Headers: Authorization, Content-Type
    |   Body: (for POST/PUT)
    |
    |                          Server (Spring Boot)
    |                              |
    |                         Filter Chain
    |                              |
    |                         Controller
    |                              |
    |                         Service/DB
    |
    |<-- HTTP Response (200 OK) ----------
    |   Headers: Set-Cookie, Content-Type
    |   Body: JSON data
```

**Key points:**
- Filters run before and after controllers.
- Spring Security plugs into the filter chain.
- Headers carry auth tokens (Authorization: Bearer <token>).

---

## 2.4 Stateful vs Stateless

| | Stateful | Stateless |
|-|----------|-----------|
| **Session stored** | On server | Not stored (client holds token) |
| **Scales** | Harder (sticky sessions) | Easily (any server can verify) |
| **Used in** | Traditional web apps | REST APIs, microservices |
| **Example** | HTTP Sessions + Cookies | JWT tokens |

---

## 2.5 Sessions & Cookies

**Session:**
- Server creates a session ID after login.
- Session ID stored on server (in memory or DB).
- Client sends session ID in a cookie on every request.

**Cookie:**
- Small data stored in browser.
- Sent automatically with every request to the server.

**Security flags for cookies:**
| Flag | Purpose |
|------|---------|
| `HttpOnly` | JS cannot access cookie (prevents XSS theft) |
| `Secure` | Cookie sent only over HTTPS |
| `SameSite` | Prevents CSRF by restricting cross-site sending |

---

## 2.6 CSRF, XSS, SQL Injection

### CSRF — Cross-Site Request Forgery

**What:** Attacker tricks a logged-in user into making an unwanted request.

**Example:**
- User is logged into bank.com.
- Attacker sends a link that silently submits a transfer form to bank.com.
- Bank sees valid session cookie → executes transfer.

**Prevention:**
- CSRF tokens (Spring Security includes this by default for form-based apps).
- `SameSite=Strict` cookies.
- Stateless JWT (naturally CSRF-safe since no cookies used for auth).

---

### XSS — Cross-Site Scripting

**What:** Attacker injects malicious JavaScript into a webpage.

**Types:**
- **Stored XSS:** Malicious script saved in DB and served to all users.
- **Reflected XSS:** Script injected via URL parameter.

**Prevention:**
- Encode output (never render raw HTML from user input).
- Content Security Policy (CSP) header.
- `HttpOnly` cookies (prevents JS from stealing tokens).

---

### SQL Injection

**What:** Attacker injects SQL code into an input field to manipulate the database.

**Example:**
```sql
-- Input: ' OR '1'='1
SELECT * FROM users WHERE username = '' OR '1'='1'
-- Returns all users!
```

**Prevention:**
- Always use **parameterized queries** or JPA/Hibernate.
- Never concatenate user input into SQL strings.

---

## 2.7 CORS & Same-Origin Policy

**Same-Origin Policy:**
- Browsers block JavaScript from making requests to a different origin (domain/port/protocol).
- Protects against malicious scripts stealing data.

**CORS (Cross-Origin Resource Sharing):**
- Server tells the browser: "This origin is allowed to call me."
- Configured via response headers.

**Key CORS headers:**
| Header | Purpose |
|--------|---------|
| `Access-Control-Allow-Origin` | Which origins are allowed |
| `Access-Control-Allow-Methods` | Which HTTP methods are allowed |
| `Access-Control-Allow-Headers` | Which headers are allowed |

**Spring Security CORS config:**
```java
@Bean
public CorsConfigurationSource corsConfigurationSource() {
    CorsConfiguration config = new CorsConfiguration();
    config.setAllowedOrigins(List.of("https://myfrontend.com"));
    config.setAllowedMethods(List.of("GET", "POST", "PUT", "DELETE"));
    config.setAllowedHeaders(List.of("*"));

    UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
    source.registerCorsConfiguration("/**", config);
    return source;
}
```


---

## 2.8 Security Headers

**Why:** HTTP response headers can instruct the browser to enforce security policies.

| Header | Purpose |
|--------|---------|
| `Strict-Transport-Security` | Force HTTPS |
| `X-Content-Type-Options: nosniff` | Prevent MIME sniffing |
| `X-Frame-Options: DENY` | Prevent clickjacking |
| `Content-Security-Policy` | Control resource loading |
| `X-XSS-Protection` | Enable browser XSS filter (legacy) |
| `Referrer-Policy` | Control referrer info sent |

**Spring Security adds most of these automatically.**

---

# PART III — SPRING SECURITY ARCHITECTURE

---

## 3.1 Overview

**What Spring Security is:**
- A powerful, customizable authentication and authorization framework for Spring applications.
- Plugs into the Servlet filter chain.
- Works with Spring Boot via auto-configuration.

**Core responsibility:**
- Intercept every HTTP request.
- Authenticate the user.
- Authorize access to resources.

---

## 3.2 Filter Chain

**Why filters:**
- Spring Security works as a chain of Servlet filters.
- Each filter handles one security concern.
- Filters run in order before the request reaches your controller.

**Simplified flow:**
```
HTTP Request
     |
     v
[Filter 1: CORS]
     |
[Filter 2: CSRF]
     |
[Filter 3: UsernamePasswordAuthenticationFilter]
     |
[Filter 4: JwtAuthFilter (custom)]
     |
[Filter 5: ExceptionTranslationFilter]
     |
[Filter 6: AuthorizationFilter]
     |
     v
DispatcherServlet → Controller
```

**Key built-in filters:**
| Filter | Role |
|--------|------|
| `UsernamePasswordAuthenticationFilter` | Processes form login |
| `BearerTokenAuthenticationFilter` | Processes JWT bearer tokens |
| `CsrfFilter` | Validates CSRF tokens |
| `ExceptionTranslationFilter` | Handles 401/403 errors |
| `AuthorizationFilter` | Enforces access rules |

---

## 3.3 DelegatingFilterProxy

**What it is:**
- A standard Servlet filter registered in the web container (Tomcat).
- Delegates actual work to a Spring-managed bean.
- Bridges the gap between Servlet lifecycle and Spring's ApplicationContext.

**Why it exists:**
- Servlet container doesn't know about Spring beans.
- `DelegatingFilterProxy` acts as a bridge.

```
Tomcat
  └── DelegatingFilterProxy
            |
            ▼
     Spring ApplicationContext
            |
            ▼
      FilterChainProxy (Spring bean)
```

---

## 3.4 FilterChainProxy

**What it is:**
- The main Spring Security filter (a Spring bean).
- Contains a list of `SecurityFilterChain` instances.
- Routes each request to the correct chain.

**Key point:**
- Multiple filter chains can exist (e.g., one for `/api/**`, one for `/admin/**`).
- The first chain that matches the request URL is used.

---

## 3.5 SecurityFilterChain

**What it is:**
- Defines which filters apply to which URL patterns.
- Configured using `HttpSecurity`.

```java
@Bean
public SecurityFilterChain securityFilterChain(HttpSecurity http) throws Exception {
    http
        .authorizeHttpRequests(auth -> auth
            .requestMatchers("/api/public/**").permitAll()
            .anyRequest().authenticated()
        )
        .sessionManagement(session -> session
            .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
        )
        .addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class);

    return http.build();
}
```

---

## 3.6 HttpSecurity

**What it is:**
- A builder/DSL for configuring the `SecurityFilterChain`.
- Fluent API to configure auth rules, session policy, CSRF, headers, etc.

**Common configurations:**
```java
http
  .csrf(csrf -> csrf.disable())                   // Disable CSRF for REST APIs
  .cors(cors -> cors.configurationSource(...))    // Configure CORS
  .authorizeHttpRequests(auth -> auth             // Access rules
      .requestMatchers("/login").permitAll()
      .anyRequest().authenticated()
  )
  .sessionManagement(s -> s                       // Session policy
      .sessionCreationPolicy(SessionCreationPolicy.STATELESS)
  )
  .exceptionHandling(e -> e                       // Error handling
      .authenticationEntryPoint(...)
      .accessDeniedHandler(...)
  );
```

---

## 3.7 Request Flow (End to End)

```
HTTP Request
     |
     v
DelegatingFilterProxy (Tomcat)
     |
     v
FilterChainProxy (Spring)
     |
     v
Matching SecurityFilterChain
     |
     ├── CorsFilter
     ├── CsrfFilter
     ├── JwtAuthFilter (custom) ──> reads token ──> sets SecurityContext
     ├── ExceptionTranslationFilter
     └── AuthorizationFilter ──> checks roles
     |
     v
DispatcherServlet
     |
     v
Controller Method
```


---

# PART IV — CORE SPRING SECURITY CONCEPTS

---

## 4.1 SecurityContext

**Definition:** A holder that stores the `Authentication` object for the current request/thread.

**Why it exists:**
- Once a user is authenticated, their identity needs to be accessible throughout the request.
- `SecurityContext` makes it thread-local.

**Key class:** `SecurityContextHolder`

```java
// Get current authenticated user
Authentication auth = SecurityContextHolder.getContext().getAuthentication();
String username = auth.getName();
```

**How it's stored:**
- Default: `ThreadLocal` (one per thread, cleared after request).
- Other modes: `InheritableThreadLocal`, `Global`.

---

## 4.2 Authentication Object

**Definition:** Represents the authentication request or authenticated principal.

**Key fields:**
| Field | Description |
|-------|-------------|
| `principal` | The user (usually `UserDetails`) |
| `credentials` | Password or token (cleared after auth) |
| `authorities` | List of roles/permissions |
| `isAuthenticated()` | True after successful authentication |

**Common implementations:**
- `UsernamePasswordAuthenticationToken` — for form/basic login
- `JwtAuthenticationToken` — for JWT

---

## 4.3 UserDetails

**Definition:** Interface representing a user in Spring Security.

**Key methods:**
```java
public interface UserDetails {
    String getUsername();
    String getPassword();
    Collection<? extends GrantedAuthority> getAuthorities();
    boolean isAccountNonExpired();
    boolean isAccountNonLocked();
    boolean isCredentialsNonExpired();
    boolean isEnabled();
}
```

**Typical implementation:**
```java
@Entity
public class User implements UserDetails {
    private String username;
    private String password;
    private String role;

    @Override
    public Collection<? extends GrantedAuthority> getAuthorities() {
        return List.of(new SimpleGrantedAuthority(role));
    }
    // ... other methods return true
}
```

---

## 4.4 UserDetailsService

**Definition:** Interface to load user data from a data source (DB, LDAP, etc.).

```java
public interface UserDetailsService {
    UserDetails loadUserByUsername(String username) throws UsernameNotFoundException;
}
```

**Implementation:**
```java
@Service
public class CustomUserDetailsService implements UserDetailsService {
    @Autowired
    private UserRepository userRepo;

    @Override
    public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
        return userRepo.findByUsername(username)
            .orElseThrow(() -> new UsernameNotFoundException("User not found: " + username));
    }
}
```

**When it's called:**
- During login → `AuthenticationProvider` calls this to fetch user.
- Not called for JWT validation (you load user manually in the JWT filter).

---

## 4.5 Tokens

**What tokens are:**
- A piece of data that represents authenticated identity.
- Sent with each request (in header or cookie).

**Types used in Spring Security:**
| Token Type | Used For |
|------------|---------|
| Session ID (cookie) | Stateful session auth |
| JWT (Bearer token) | Stateless REST APIs |
| OAuth2 Access Token | Third-party auth |
| Remember-Me Token | Persistent login |

---

## 4.6 Authorities (GrantedAuthority)

**Definition:** A string representing a permission or role granted to a user.

```java
public interface GrantedAuthority {
    String getAuthority();
}
```

**Examples:**
- `ROLE_ADMIN`
- `ROLE_USER`
- `user:read`
- `product:delete`

**Usage in access rules:**
```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/admin/**").hasRole("ADMIN")         // checks ROLE_ADMIN
    .requestMatchers("/api/**").hasAuthority("user:read")  // exact match
    .anyRequest().authenticated()
)
```

---

# PART V — AUTHENTICATION IN SPRING SECURITY

---

## 5.1 AuthenticationManager

**Definition:** The main interface for processing authentication requests.

```java
public interface AuthenticationManager {
    Authentication authenticate(Authentication authentication) throws AuthenticationException;
}
```

**Default implementation:** `ProviderManager`
- Delegates to a list of `AuthenticationProvider` instances.
- First provider that supports the request type handles it.

**How to expose it as a bean:**
```java
@Bean
public AuthenticationManager authenticationManager(AuthenticationConfiguration config) throws Exception {
    return config.getAuthenticationManager();
}
```


---

## 5.2 AuthenticationProvider

**Definition:** Performs actual authentication logic for a specific authentication type.

```java
public interface AuthenticationProvider {
    Authentication authenticate(Authentication auth) throws AuthenticationException;
    boolean supports(Class<?> authentication);
}
```

**Built-in providers:**
| Provider | Use Case |
|----------|---------|
| `DaoAuthenticationProvider` | Username + password from DB |
| `JwtAuthenticationProvider` | JWT token validation |
| `LdapAuthenticationProvider` | LDAP directory |

**Custom `DaoAuthenticationProvider` setup:**
```java
@Bean
public DaoAuthenticationProvider authProvider() {
    DaoAuthenticationProvider provider = new DaoAuthenticationProvider();
    provider.setUserDetailsService(userDetailsService);
    provider.setPasswordEncoder(passwordEncoder());
    return provider;
}
```

---

## 5.3 PasswordEncoder

**Definition:** Interface for encoding and verifying passwords.

**Why:** Never store plain-text passwords. Always store hashed passwords.

**Recommended encoder:** `BCryptPasswordEncoder`
- Uses adaptive hashing (salted + slow by design).
- Resistant to brute force and rainbow tables.

```java
@Bean
public PasswordEncoder passwordEncoder() {
    return new BCryptPasswordEncoder();
}

// Encoding a password
String encoded = passwordEncoder.encode("mypassword");

// Verifying
boolean matches = passwordEncoder.matches("mypassword", encoded);
```

**Available encoders:**
| Encoder | Notes |
|---------|-------|
| `BCryptPasswordEncoder` | ✅ Recommended |
| `Argon2PasswordEncoder` | ✅ Modern, memory-hard |
| `SCryptPasswordEncoder` | ✅ Memory-hard |
| `NoOpPasswordEncoder` | ❌ Plain text — dev only |

---

## 5.4 Login Flow (Username + Password)

```
1. User submits login form (POST /login)
           |
2. UsernamePasswordAuthenticationFilter
   - Extracts username + password
   - Creates UsernamePasswordAuthenticationToken (unauthenticated)
           |
3. AuthenticationManager.authenticate(token)
           |
4. DaoAuthenticationProvider
   - Calls UserDetailsService.loadUserByUsername()
   - Verifies password with PasswordEncoder
           |
5. If valid → returns authenticated token
           |
6. Token stored in SecurityContext
           |
7. Success handler → redirect or return JWT
```

---

## 5.5 Sessions

**Default behavior:** Spring Security creates an HTTP session after login.

**Session creation policies:**
| Policy | Behavior |
|--------|---------|
| `ALWAYS` | Always create a session |
| `IF_REQUIRED` | Create if needed (default) |
| `NEVER` | Never create, but use if exists |
| `STATELESS` | Never create or use sessions ← **Use for REST APIs** |

```java
http.sessionManagement(session ->
    session.sessionCreationPolicy(SessionCreationPolicy.STATELESS)
);
```

---

## 5.6 Remember Me

**What:** Keeps user logged in after browser is closed.

**How it works:**
- A persistent cookie is set with a token.
- On next visit, the token is validated and user is re-authenticated.

**Types:**
| Type | Storage |
|------|---------|
| Hash-based | Token hashed from username + expiry + secret |
| Persistent | Token stored in DB for extra security |

```java
http.rememberMe(remember -> remember
    .key("uniqueSecretKey")
    .tokenValiditySeconds(7 * 24 * 60 * 60) // 7 days
    .userDetailsService(userDetailsService)
);
```

---

## 5.7 Logout

**Default behavior:** Spring Security provides `/logout` endpoint.

**What logout does:**
- Invalidates HTTP session.
- Clears `SecurityContext`.
- Deletes cookies.
- Redirects to login page.

**Custom logout config:**
```java
http.logout(logout -> logout
    .logoutUrl("/api/auth/logout")
    .logoutSuccessUrl("/login?logout")
    .invalidateHttpSession(true)
    .deleteCookies("JSESSIONID")
);
```

**For JWT (stateless):** Logout is client-side (delete the token). Optionally blacklist token in Redis.

---

# PART VI — JWT (JSON WEB TOKEN)

---

## 6.1 What and Why

**What JWT is:**
- A compact, self-contained token that holds user information.
- Digitally signed → cannot be tampered.
- Stateless → no server-side session needed.

**Why use JWT:**
- REST APIs need stateless authentication.
- Works across microservices.
- No shared session store needed.

---

## 6.2 JWT Structure

A JWT has 3 parts separated by dots: `header.payload.signature`

```
eyJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1c2VyMSIsInJvbGUiOiJBRE1JTiIsImV4cCI6MTcyMDAwMH0.SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c
```

**Header:**
```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```

**Payload (Claims):**
```json
{
  "sub": "user1",
  "role": "ADMIN",
  "iat": 1720000000,
  "exp": 1720003600
}
```

**Signature:**
```
HMACSHA256(base64(header) + "." + base64(payload), secretKey)
```

**Key points:**
- Header + Payload are **Base64 encoded** (not encrypted — visible!).
- Signature is **signed** with a secret key.
- Never put sensitive data (passwords, card numbers) in payload.


---

## 6.3 Token Flow

```
1. Client sends POST /login with credentials
              |
2. Server validates credentials
              |
3. Server generates JWT and returns it
              |
4. Client stores JWT (localStorage or httpOnly cookie)
              |
5. Client sends JWT in every request:
   Authorization: Bearer <token>
              |
6. Server validates JWT signature + expiry
              |
7. Server extracts user from token → sets SecurityContext
              |
8. Controller processes request
```

---

## 6.4 Access Token vs Refresh Token

| | Access Token | Refresh Token |
|-|-------------|---------------|
| **Purpose** | Authenticate API requests | Get new access token |
| **Lifetime** | Short (15 min – 1 hour) | Long (7–30 days) |
| **Sent with** | Every API request | Only to `/refresh` endpoint |
| **Storage** | Memory or httpOnly cookie | httpOnly cookie / DB |
| **If stolen** | Low damage (short-lived) | High damage → revoke in DB |

**Refresh flow:**
```
Access token expires (401)
         |
Client sends Refresh Token to POST /auth/refresh
         |
Server validates refresh token
         |
Server issues new Access Token (+ optionally new Refresh Token)
```

---

## 6.5 JWT Best Practices

- ✅ Use short expiry for access tokens (15–60 min).
- ✅ Use refresh tokens stored in `httpOnly` cookies.
- ✅ Sign with strong secret (256-bit minimum) or RSA keys.
- ✅ Validate `exp`, `iat`, and `sub` on every request.
- ✅ Never store sensitive data in payload.
- ❌ Don't use `localStorage` for tokens (XSS risk).
- ❌ Don't use `none` algorithm.
- ❌ Don't store JWT in session storage.

---

## 6.6 Spring JWT Implementation

**Dependency (jjwt):**
```xml
<dependency>
    <groupId>io.jsonwebtoken</groupId>
    <artifactId>jjwt-api</artifactId>
    <version>0.12.3</version>
</dependency>
```

**JwtService:**
```java
@Service
public class JwtService {

    @Value("${app.jwt.secret}")
    private String secretKey;

    public String generateToken(UserDetails user) {
        return Jwts.builder()
            .subject(user.getUsername())
            .issuedAt(new Date())
            .expiration(new Date(System.currentTimeMillis() + 1000 * 60 * 60)) // 1 hour
            .signWith(getSignKey())
            .compact();
    }

    public String extractUsername(String token) {
        return Jwts.parser()
            .verifyWith(getSignKey())
            .build()
            .parseSignedClaims(token)
            .getPayload()
            .getSubject();
    }

    public boolean isTokenValid(String token, UserDetails user) {
        String username = extractUsername(token);
        return username.equals(user.getUsername()) && !isTokenExpired(token);
    }

    private boolean isTokenExpired(String token) {
        return extractExpiration(token).before(new Date());
    }

    private Date extractExpiration(String token) {
        return Jwts.parser()
            .verifyWith(getSignKey())
            .build()
            .parseSignedClaims(token)
            .getPayload()
            .getExpiration();
    }

    private SecretKey getSignKey() {
        return Keys.hmacShaKeyFor(Decoders.BASE64.decode(secretKey));
    }
}
```

**JWT Filter:**
```java
@Component
public class JwtAuthFilter extends OncePerRequestFilter {

    @Autowired private JwtService jwtService;
    @Autowired private UserDetailsService userDetailsService;

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain filterChain) throws ServletException, IOException {
        String authHeader = request.getHeader("Authorization");

        if (authHeader == null || !authHeader.startsWith("Bearer ")) {
            filterChain.doFilter(request, response);
            return;
        }

        String token = authHeader.substring(7);
        String username = jwtService.extractUsername(token);

        if (username != null && SecurityContextHolder.getContext().getAuthentication() == null) {
            UserDetails user = userDetailsService.loadUserByUsername(username);

            if (jwtService.isTokenValid(token, user)) {
                UsernamePasswordAuthenticationToken authToken =
                    new UsernamePasswordAuthenticationToken(user, null, user.getAuthorities());
                authToken.setDetails(new WebAuthenticationDetailsSource().buildDetails(request));
                SecurityContextHolder.getContext().setAuthentication(authToken);
            }
        }

        filterChain.doFilter(request, response);
    }
}
```


---

# PART VII — OAUTH 2.0 & SOCIAL LOGIN

---

## 7.1 What is OAuth 2.0?

**Definition:** An authorization framework that lets users grant third-party apps access to their resources without sharing their password.

**Why it exists:**
- Users don't want to share passwords with every app.
- Apps don't need to manage passwords for third-party resources.

**Example:** "Login with Google" — you log in via Google, Google gives the app a token.

**Key roles:**
| Role | Description |
|------|-------------|
| **Resource Owner** | The user |
| **Client** | Your application |
| **Authorization Server** | Google / GitHub (issues tokens) |
| **Resource Server** | API that holds user data |

---

## 7.2 OAuth 2.0 Flows (Grant Types)

| Grant Type | Use Case |
|-----------|---------|
| **Authorization Code** | Web apps (most secure) ✅ |
| **Authorization Code + PKCE** | SPAs and mobile apps ✅ |
| **Client Credentials** | Machine-to-machine (no user) ✅ |
| **Implicit** | ❌ Deprecated |
| **Password** | ❌ Deprecated |

---

## 7.3 Authorization Code Flow

```
1. User clicks "Login with Google"
              |
2. App redirects user to Google authorization endpoint
   GET https://accounts.google.com/o/oauth2/auth?
       client_id=...&redirect_uri=...&scope=email&response_type=code
              |
3. User logs in at Google and approves access
              |
4. Google redirects back with Authorization Code
   GET https://yourapp.com/callback?code=AUTH_CODE
              |
5. App exchanges code for tokens (server-to-server)
   POST https://oauth2.googleapis.com/token
        { code, client_id, client_secret, redirect_uri }
              |
6. Google returns Access Token + Refresh Token
              |
7. App uses Access Token to call Google APIs
```

---

## 7.4 Google Login — Spring Config

**Dependency:**
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-oauth2-client</artifactId>
</dependency>
```

**application.yml:**
```yaml
spring:
  security:
    oauth2:
      client:
        registration:
          google:
            client-id: YOUR_GOOGLE_CLIENT_ID
            client-secret: YOUR_GOOGLE_CLIENT_SECRET
            scope: email, profile
          github:
            client-id: YOUR_GITHUB_CLIENT_ID
            client-secret: YOUR_GITHUB_CLIENT_SECRET
```

**Security config:**
```java
http
    .oauth2Login(oauth -> oauth
        .loginPage("/login")
        .defaultSuccessUrl("/dashboard")
        .userInfoEndpoint(info -> info
            .userService(customOAuth2UserService) // optional custom user handling
        )
    );
```

**Custom OAuth2 user service (save user to DB):**
```java
@Service
public class CustomOAuth2UserService extends DefaultOAuth2UserService {
    @Autowired private UserRepository userRepo;

    @Override
    public OAuth2User loadUser(OAuth2UserRequest request) throws OAuth2AuthenticationException {
        OAuth2User oAuth2User = super.loadUser(request);

        String email = oAuth2User.getAttribute("email");
        userRepo.findByEmail(email).orElseGet(() -> {
            User newUser = new User();
            newUser.setEmail(email);
            newUser.setProvider("GOOGLE");
            return userRepo.save(newUser);
        });

        return oAuth2User;
    }
}
```

---

# PART VIII — OPENID CONNECT (OIDC)

---

## 8.1 What is OpenID Connect?

**Definition:** An identity layer built on top of OAuth 2.0.

**OAuth 2.0 vs OIDC:**
| | OAuth 2.0 | OpenID Connect |
|-|----------|----------------|
| **Purpose** | Authorization (access to resources) | Authentication (who you are) |
| **Token** | Access Token | ID Token (JWT) |
| **User info** | Not standardized | Standardized (`sub`, `email`, `name`) |

**Why OIDC:**
- OAuth 2.0 doesn't tell you who the user is.
- OIDC adds the **ID Token** (JWT) that contains user identity.

---

## 8.2 ID Token

**Definition:** A JWT returned by the authorization server that contains claims about the user.

**Key claims in ID Token:**
| Claim | Description |
|-------|-------------|
| `sub` | Subject — unique user ID |
| `email` | User's email |
| `name` | Full name |
| `iat` | Issued at |
| `exp` | Expiry |
| `iss` | Issuer (e.g., accounts.google.com) |
| `aud` | Audience (your client_id) |

---

## 8.3 OIDC Flow

```
1–5: Same as OAuth 2.0 Authorization Code Flow
              |
6. Token endpoint returns:
   - Access Token (for API calls)
   - ID Token (JWT with user identity)  ← OIDC addition
   - Refresh Token (optional)
              |
7. App validates ID Token signature using Google's public keys
              |
8. App extracts user info from ID Token claims
```

**Spring Boot** handles OIDC automatically when `openid` scope is included:
```yaml
scope: openid, email, profile
```


---

# PART IX — METHOD SECURITY

---

## 9.1 What is Method Security?

**Definition:** Applying security rules directly on service/controller methods using annotations.

**Why use it:**
- Complements URL-based security.
- Enforces access control at the business logic layer.
- More granular and reusable.

**Enable method security:**
```java
@Configuration
@EnableMethodSecurity  // replaces @EnableGlobalMethodSecurity
public class SecurityConfig { }
```

---

## 9.2 Annotations

### `@PreAuthorize`
Evaluated **before** method executes.
```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }

@PreAuthorize("hasAuthority('user:read')")
public List<User> getAllUsers() { ... }

// Access method argument
@PreAuthorize("#username == authentication.name")
public UserProfile getProfile(String username) { ... }
```

### `@PostAuthorize`
Evaluated **after** method executes (can check return value).
```java
@PostAuthorize("returnObject.username == authentication.name")
public User getUser(Long id) { ... }
```

### `@Secured`
Simple role-based check (less powerful than `@PreAuthorize`).
```java
@Secured("ROLE_ADMIN")
public void adminTask() { ... }
```

### `@RolesAllowed`
JSR-250 standard annotation (similar to `@Secured`).
```java
@RolesAllowed({"ROLE_ADMIN", "ROLE_MANAGER"})
public void manageTask() { ... }
```

---

## 9.3 SpEL Expressions in Security

Spring Security uses Spring Expression Language (SpEL) in annotations.

| Expression | Meaning |
|-----------|---------|
| `hasRole('ADMIN')` | Has `ROLE_ADMIN` |
| `hasAuthority('user:read')` | Has exact authority |
| `hasAnyRole('ADMIN','USER')` | Has any of the roles |
| `isAuthenticated()` | User is logged in |
| `isAnonymous()` | User is not logged in |
| `principal.username` | Access principal field |
| `#param` | Access method parameter |
| `returnObject` | Access return value (PostAuthorize) |

---

## 9.4 Custom Authorization Logic

**Custom permission evaluator:**
```java
@Component
public class CustomPermissionEvaluator implements PermissionEvaluator {

    @Override
    public boolean hasPermission(Authentication auth, Object targetObject, Object permission) {
        // Custom logic
        if (targetObject instanceof Document doc) {
            return doc.getOwner().equals(auth.getName());
        }
        return false;
    }

    @Override
    public boolean hasPermission(Authentication auth, Serializable targetId,
                                  String targetType, Object permission) {
        return false;
    }
}
```

**Usage:**
```java
@PreAuthorize("hasPermission(#document, 'EDIT')")
public void editDocument(Document document) { ... }
```

---

# PART X — ADVANCED TOPICS

---

## 10.1 Custom Filters

**When to use:**
- Adding JWT authentication.
- Logging/auditing requests.
- IP allowlisting.
- API key authentication.

**Creating a custom filter:**
```java
@Component
public class ApiKeyFilter extends OncePerRequestFilter {

    @Override
    protected void doFilterInternal(HttpServletRequest request,
                                    HttpServletResponse response,
                                    FilterChain chain) throws ServletException, IOException {
        String apiKey = request.getHeader("X-API-KEY");

        if ("my-secret-api-key".equals(apiKey)) {
            // Set authentication
            UsernamePasswordAuthenticationToken auth =
                new UsernamePasswordAuthenticationToken("apiUser", null,
                    List.of(new SimpleGrantedAuthority("ROLE_API")));
            SecurityContextHolder.getContext().setAuthentication(auth);
        }

        chain.doFilter(request, response);
    }
}
```

**Register filter:**
```java
http.addFilterBefore(apiKeyFilter, UsernamePasswordAuthenticationFilter.class);
```

**Filter ordering:**
| Method | Position |
|--------|---------|
| `addFilterBefore(filter, X.class)` | Before filter X |
| `addFilterAfter(filter, X.class)` | After filter X |
| `addFilterAt(filter, X.class)` | Replace filter X |

---

## 10.2 Exception Handling

**Two key exceptions:**
| Exception | HTTP Status | Cause |
|-----------|------------|-------|
| `AuthenticationException` | 401 | Not authenticated |
| `AccessDeniedException` | 403 | Authenticated but not authorized |

**Custom handlers:**
```java
// 401 Handler
public class CustomAuthEntryPoint implements AuthenticationEntryPoint {
    @Override
    public void commence(HttpServletRequest req, HttpServletResponse res,
                         AuthenticationException ex) throws IOException {
        res.setContentType("application/json");
        res.setStatus(HttpServletResponse.SC_UNAUTHORIZED);
        res.getWriter().write("{\"error\": \"Unauthorized\"}");
    }
}

// 403 Handler
public class CustomAccessDeniedHandler implements AccessDeniedHandler {
    @Override
    public void handle(HttpServletRequest req, HttpServletResponse res,
                       AccessDeniedException ex) throws IOException {
        res.setContentType("application/json");
        res.setStatus(HttpServletResponse.SC_FORBIDDEN);
        res.getWriter().write("{\"error\": \"Access Denied\"}");
    }
}
```

**Register handlers:**
```java
http.exceptionHandling(ex -> ex
    .authenticationEntryPoint(new CustomAuthEntryPoint())
    .accessDeniedHandler(new CustomAccessDeniedHandler())
);
```


---

## 10.3 Multiple Authentication Providers

**When to use:**
- Support both username/password login AND API key auth.
- Support both local users and LDAP users.

```java
@Bean
public AuthenticationManager authenticationManager() {
    return new ProviderManager(
        List.of(
            daoAuthenticationProvider(),    // username + password
            apiKeyAuthenticationProvider()  // API key
        )
    );
}
```

**How it works:**
- `ProviderManager` tries each provider in order.
- Uses the first one that supports the given authentication type.
- If none succeed → throws `AuthenticationException`.

---

# PART XI — PRODUCTION SECURITY

---

## 11.1 Password Reset

**Flow:**
```
1. User requests password reset (POST /forgot-password with email)
            |
2. Generate secure random token (UUID or SecureRandom)
            |
3. Save token + expiry in DB linked to user
            |
4. Send reset link via email:
   https://yourapp.com/reset-password?token=XXXX
            |
5. User clicks link → frontend sends POST /reset-password
   { token, newPassword }
            |
6. Validate token (exists in DB + not expired)
            |
7. Update password (hashed) + delete/invalidate token
```

**Key points:**
- Tokens must be **single-use** and **time-limited** (15–60 min).
- Use `SecureRandom` for token generation, not `Math.random()`.
- Always hash the token in the DB for extra security.

---

## 11.2 Email Verification

**Flow:**
```
1. User registers → account created with isEnabled = false
            |
2. Generate verification token + save to DB
            |
3. Send verification email with link
            |
4. User clicks link → token validated
            |
5. Set isEnabled = true → user can now log in
```

**Spring:**
```java
// In UserDetails implementation
@Override
public boolean isEnabled() {
    return user.isVerified(); // false until email verified
}
```

---

## 11.3 Rate Limiting

**Why:** Prevent brute force, DDoS, and API abuse.

**Options:**
| Tool | Use |
|------|-----|
| **Bucket4j** | In-memory/Redis rate limiting in Spring |
| **Resilience4j** | Rate limiter + circuit breaker |
| **API Gateway** | Kong, AWS API Gateway |
| **Nginx** | `limit_req_zone` directive |

**Simple Bucket4j example:**
```java
// Allow 5 login attempts per minute per IP
Bandwidth limit = Bandwidth.classic(5, Refill.intervally(5, Duration.ofMinutes(1)));
Bucket bucket = Bucket.builder().addLimit(limit).build();

if (bucket.tryConsume(1)) {
    // proceed
} else {
    throw new TooManyRequestsException("Rate limit exceeded");
}
```

---

## 11.4 Brute Force Protection

**Strategy:**
- Track failed login attempts per username/IP.
- Lock account after N failed attempts (e.g., 5).
- Auto-unlock after time period OR require manual unlock.

```java
@Service
public class LoginAttemptService {
    private final Map<String, Integer> attempts = new ConcurrentHashMap<>();

    public void loginFailed(String username) {
        attempts.merge(username, 1, Integer::sum);
    }

    public boolean isBlocked(String username) {
        return attempts.getOrDefault(username, 0) >= 5;
    }

    public void loginSucceeded(String username) {
        attempts.remove(username);
    }
}
```

**In UserDetailsService:**
```java
if (loginAttemptService.isBlocked(username)) {
    throw new LockedException("Account is locked");
}
```

---

## 11.5 Security Best Practices

**Passwords:**
- ✅ Always hash with BCrypt/Argon2.
- ✅ Enforce minimum length (8+ chars).
- ❌ Never log passwords.

**Tokens:**
- ✅ Short-lived access tokens.
- ✅ Rotate refresh tokens on use.
- ✅ Store refresh tokens in httpOnly cookies.
- ✅ Maintain a token revocation list (Redis) for logout.

**API:**
- ✅ Validate all inputs.
- ✅ Use parameterized queries.
- ✅ Rate limit all public endpoints.
- ✅ Return generic error messages (don't leak internals).

**HTTPS & Headers:**
- ✅ Force HTTPS in production.
- ✅ Enable HSTS header.
- ✅ Set CSP headers.
- ✅ Disable X-Powered-By header.

**Dependencies:**
- ✅ Keep Spring Security updated.
- ✅ Use OWASP Dependency Check.
- ✅ Scan with tools like Snyk or Dependabot.

---

# PART XII — FINAL PROJECT SUMMARY NOTES

---

## Building a Secure Spring Boot App — Architecture Checklist

### 12.1 Registration

```
POST /api/auth/register
Body: { username, email, password }

Steps:
1. Validate input (not blank, email format, password strength)
2. Check if email already exists
3. Hash password with BCryptPasswordEncoder
4. Save user with isEnabled = false
5. Generate email verification token
6. Send verification email
7. Return 201 Created
```

---

### 12.2 Login

```
POST /api/auth/login
Body: { username, password }

Steps:
1. AuthenticationManager.authenticate()
2. If valid → generate Access Token (15 min) + Refresh Token (7 days)
3. Store refresh token hash in DB
4. Return access token in body
5. Set refresh token in httpOnly cookie
6. Reset failed login counter
```

---

### 12.3 JWT Setup

**Config:**
```yaml
app:
  jwt:
    secret: your-256-bit-base64-encoded-secret-key
    expiration: 900000          # 15 minutes in ms
    refresh-expiration: 604800000  # 7 days in ms
```

**Components needed:**
- `JwtService` — generate, validate, extract claims
- `JwtAuthFilter` — intercept requests, validate token, set context
- `SecurityConfig` — register filter, set STATELESS session

---

### 12.4 Refresh Tokens

```
POST /api/auth/refresh
Cookie: refreshToken=...

Steps:
1. Read refresh token from httpOnly cookie
2. Find token hash in DB
3. Check not expired + not revoked
4. Load user from DB
5. Generate new access token
6. Optionally rotate refresh token (delete old, create new)
7. Return new access token
```

---

### 12.5 Role-Based Access Control

**User roles:**
```java
public enum Role {
    ROLE_USER,
    ROLE_ADMIN,
    ROLE_MODERATOR
}
```

**URL-based rules:**
```java
.authorizeHttpRequests(auth -> auth
    .requestMatchers("/api/auth/**").permitAll()
    .requestMatchers("/api/admin/**").hasRole("ADMIN")
    .requestMatchers(HttpMethod.GET, "/api/products/**").hasAnyRole("USER", "ADMIN")
    .anyRequest().authenticated()
)
```

**Method-level:**
```java
@PreAuthorize("hasRole('ADMIN')")
public void deleteUser(Long id) { ... }
```

---

### 12.6 OAuth Login

**Flow:**
```
User clicks "Login with Google"
           |
Spring redirects to Google
           |
User authenticates at Google
           |
Google redirects back with code
           |
Spring exchanges code for tokens
           |
CustomOAuth2UserService.loadUser()
  → find or create user in DB
  → generate your own JWT
           |
Return JWT to client
```

---

### 12.7 Password Reset

```
POST /api/auth/forgot-password  { email }
 → generate token, save to DB, send email

POST /api/auth/reset-password   { token, newPassword }
 → validate token, hash new password, save, delete token
```

---

### 12.8 Deployment Security Checklist

| Item | Status |
|------|--------|
| HTTPS enforced | ✅ |
| HSTS header set | ✅ |
| CORS configured for production domains | ✅ |
| CSRF protection for non-JWT endpoints | ✅ |
| Security headers configured | ✅ |
| Rate limiting on auth endpoints | ✅ |
| Secrets in environment variables (not code) | ✅ |
| Logs don't contain passwords or tokens | ✅ |
| Dependencies scanned for vulnerabilities | ✅ |
| BCrypt password encoding | ✅ |
| httpOnly + Secure cookies | ✅ |
| Short-lived JWT access tokens | ✅ |
| Refresh token rotation enabled | ✅ |

---

# QUICK REFERENCE — INTERVIEW CHEAT SHEET

---

## Key Questions & Answers

**Q: What is the difference between authentication and authorization?**
- Authentication = who you are (identity check).
- Authorization = what you can do (access check).
- Authentication returns 401 on failure; authorization returns 403.

**Q: What is SecurityContext?**
- Thread-local holder for the authenticated user's `Authentication` object.
- Set during filter processing, cleared after request completes.

**Q: How does Spring Security's filter chain work?**
- Requests pass through a sequence of filters before reaching the controller.
- Each filter handles one security concern (CSRF, auth, authorization).
- `DelegatingFilterProxy` bridges Tomcat and Spring; `FilterChainProxy` routes to the correct `SecurityFilterChain`.

**Q: What is UserDetailsService?**
- Interface with one method: `loadUserByUsername(String username)`.
- Called during authentication to load user from DB.
- Returns `UserDetails` containing credentials and authorities.

**Q: Why use stateless session for REST APIs?**
- REST APIs are consumed by multiple clients (mobile, SPAs, microservices).
- No shared session store needed.
- Scales horizontally without sticky sessions.
- JWT carries all needed identity info.

**Q: What is the difference between JWT and Sessions?**
| | JWT | Session |
|-|-----|---------|
| Storage | Client-side | Server-side |
| Scalable | ✅ Yes | Harder |
| Revocable | Harder (need blacklist) | ✅ Easy (delete session) |
| Stateless | ✅ Yes | ❌ No |

**Q: What is CSRF and when do you disable it?**
- CSRF = Cross-Site Request Forgery.
- Disable for stateless REST APIs using JWT (no cookies for auth).
- Keep enabled for form-based apps using session cookies.

**Q: What is the difference between `@PreAuthorize` and `@Secured`?**
- `@Secured` — simple role check, no SpEL support.
- `@PreAuthorize` — full SpEL support, can check arguments, return values, custom logic.

**Q: How do you implement remember-me?**
- Configure `rememberMe()` in `HttpSecurity`.
- Hash-based: token derived from username + expiry + secret.
- Persistent: token stored in DB for better security and revocation.

**Q: How do you handle token revocation for JWT?**
- Maintain a token blacklist (Redis) with token ID (`jti` claim).
- On logout → add token to blacklist.
- On each request → check blacklist before accepting token.

---

*End of Spring Security Notes*

---

> **Document version:** Spring Security 6.x / Spring Boot 3.x
> **Last updated:** 2025
