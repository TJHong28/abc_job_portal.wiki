# Introduction to Spring Security
Spring Security is a highly customizable authentication, authorization and access-control framework for enterprise framework. It also protect against common attacks (DOS/DDOS, middle-man, etc)
## Include Spring Security Dependencies in `pom.xml`
```XML
                <dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```
## Hash your user password (during Registration)
Go to your controller and add the following code into your process registration method.
```Java
        // process sign_up (register)
	@PostMapping("/process_signup")
	public String register(Model model, @ModelAttribute("user") User user) {
			
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword()) ;
		user.setPassword(encodedPassword);
		
		userService.saveUser(user);
			
		return "signin";
        }
```
**This `BcryptPasswordEncoder` uses string hashing function to hash the string.**

## Allow access to your registration page
Create a package for security (in my case `com.example.abc_job_portal.security`). Then create a simple `SecurityConfig.java` class.
```Java
@Configuration
@EnableWebSecurity
public class SecurityConfig {

        @Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/login").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
				.antMatchers(HttpMethod.GET, "/profile").permitAll()
                                .antMatchers(HttpMethod.POST, "/dashboard").permitAll()
				.anyRequest().authenticated()
				.and()
			.formLogin()
				.loginPage("/login")
				.loginProcessingUrl("/login")
				.usernameParameter("email")
				.defaultSuccessUrl("/dashboard")
				.permitAll()
				.and()
			.logout()
				.invalidateHttpSession(true)
				.permitAll();
		
		
		return http.build();
	}

}
```
## Setup User Sign-in
Sample build of login form
```HTML
<form class="mt-5" action="/login" method="post">
            <input type="hidden" name="${_csrf.parameterName}"
                            value="${_csrf.token}" />
                            
            <div class="card" style="width: 20rem; margin: auto;">
                <div class="card-body text-center">
                    <h1 class="mb-4">Sign in</h1>
                    <div class="form-group mt-2">
                        <label for="email" class="visually-hidden">email</label>
                        <input type="email" name="email" class="form-control" placeholder="Email" required autofocus>
                    </div>
                    <div class="form-group mt-2">
                        <label for="password" class="visually-hidden">password</label>
                        <input type="password" name="password" class="form-control" placeholder="Password">
                    </div>
                    <div class="form-group mt-3 mb-4">
                        <label>
                            <input type="checkbox" id="remember-me"> Remember me
                        </lael>
                    </div>
                    <div class="form-group d-grid gap-2">
                        <button type="submit" class="btn btn-lg btn-primary"> Sign in</button>
                    </div>
                    
                    <c:if test="${error_string != null}">
                        <div class="alert alert-danger mt-3">
                            ${error_string}
                        </div>
                    </c:if>
                </div>
            </div>
        </form>
```
## Create your dashboard page
This is where we want user landing once sign-in process returns successful. In this navbar, we have current loggedin user and logout button.
`dashboard.jsp`
```HTML 
<!DOCTYPE HTML>
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<html>
<head>
    <title>ABC Job Portal</title>
    <meta charset="UTF-8" />
    <link rel="stylesheet" href="assets/css/bootstrap.css" />


</head>

<body>
    <!--Nav-->
    <nav class="navbar navbar-expand-lg navbar-dark bg-primary">
        <div class="container-fluid">
            <a class="navbar-brand" href="/">ABC Job Portal</a>
            <button class="navbar-toggler" type="button" data-bs-toggle="collapse" data-bs-target="#navbarColor02" aria-controls="navbarColor02" aria-expanded="false" aria-label="Toggle navigation">
                <span class="navbar-toggler-icon"></span>
            </button>

            <div class="collapse navbar-collapse" id="navbarColor02">
                <ul class="navbar-nav me-auto">
                    <li class="nav-item">
                        <a class="nav-link active" href="/">
                            Home
                            <span class="visually-hidden">(current)</span>
                        </a>
                    </li>
                    <li class="nav-item">
                        <a class="nav-link" href="/dashboard">Dashboard</a>
                      </li>
                </ul>
                    <section>
                        <div class="container mt-3">
                                <c:url var="search_url" value="/dashboard" />
                                <%@ taglib prefix="form" uri="http://www.springframework.org/tags/form" %>
                                <form:form role="search" action="${search_url}" method="post">
                                    <div class="input-group">
                                            <input class="form-control" name="keyword" type="search" placeholder="Search" aria-label="Search">
                                            <button class="btn btn-success me-2" type="submit">Search</button>
                                    </div>
                                </form:form>
                        </div>
                    </section>
                    <a class="btn btn-secondary my-2 my-sm-0" href="/profile?id=${person.id}">@<c:out value="${pageContext.request.remoteUser}" /></a>
                      <form action="/logout" method="post">
                          <input type="hidden" name="${_csrf.parameterName}"
                                      value="${_csrf.token}" />
                              <button type="submit" class="btn btn-danger">Logout</button>
                        </form> 
                    </div>
                  </nav>
                </ul>
            </div>
                </div>
            </div>
        </div>
    </nav>

    <!--main-->
    <main>
            <table class="table card-body text-center">
                <thead>
                  <tr>
                    <th scope="col">#</th>
                    <th scope="col">Username</th>
                    <th scope="col">Email</th>
                    <th scope="col">Password</th>
                  </tr>
                </thead>
                <tbody>
                  <c:if test="${not empty users}">
                  <c:forEach var="user" items="${users}">
                  <tr>
                    <th scope="row">${user.id}</th>
                    <td>${user.username}</td>
                    <td>${user.email}</td>
                    <td>${user.password}</td>
                  </tr>
                  </c:forEach>
                  </c:if>
                </tbody>
              </table>
            </div>
        

            <br>
            <br>
            <br>

            <!--footer-->
            <div class="footer"><h6> © 2022 All rights reserved by ABC Job Portal</h6></div>
        </div>
    </main>



    <!--script-->
    <script src="assets/js/bootstrap.min.js"></script>
</body>
</html>
```
Looking at this code below, we can retrieve current loggedin user:
```HTML
<a class="btn btn-secondary my-2 my-sm-0" href="/profile?id=${person.id}">
@<c:out value="${pageContext.request.remoteUser}" />
</a>
```
and we can perform default logout. This will allow current loggedin user to logout from the system.

```HTML
                        <form action="/logout" method="post">
                          <input type="hidden" name="${_csrf.parameterName}"
                                      value="${_csrf.token}" />
                              <button type="submit" class="btn btn-danger">Logout</button>
                        </form> 
```
## Create a custom UserDetails class to implement UserDetails
Spring Security requires an implementation of `UserDetails` interface in order to know about the authenticated user information. So here we created `CustomUserDetails` class in your service package.
```Java
public class CustomUserDetails implements UserDetails {
	
	private User user;
	
	public CustomUserDetails(User user) {
		this.user = user;
	}

	@Override
	public Collection<? extends GrantedAuthority> getAuthorities() {
		return null;
	}

	@Override
	public String getPassword() {
		return user.getPassword();
	}

	@Override
	public String getUsername() {
		return user.getUsername();
	}

	@Override
	public boolean isAccountNonExpired() {
		return true;
	}

	@Override
	public boolean isAccountNonLocked() {
		return true;
	}

	@Override
	public boolean isCredentialsNonExpired() {
		return true;
	}

	@Override
	public boolean isEnabled() {
		return true;
	}
}
```
## Create an implementation of `UserDetailsService` class
Here we code an implementation of `UserDetailsService` interface defined by Spring Security. This class make use an instance of `UserRepository` interface in the load `loadUserByUsername` method which will be invoked by Spring Security when authenticating the users.
```Java
public class UserDetailsServiceImp implements UserDetailsService {
	
	@Autowired
	private UserRepository userRepository;

	@Override
	public UserDetails loadUserByUsername(String username) throws UsernameNotFoundException {
		User user = userRepository.findUserByEmail(username);
		
		if(user == null) {
			throw new UsernameNotFoundException("user not found.");
		}
		
		return new CustomUserDetails(user);
	}
}
```
## Configure Spring Security Authentication and Authorization
we need to add some code for authentication and authorization in `SecurityConfig.java` class below is the change code of `SecurityConfig.java` class file.
```Java
@Configuration
@EnableWebSecurity
public class SecurityConfig {
	
	@Bean
	public UserDetailsService userDetailsService() {
		return new UserDetailsServiceImpl();
	}
	
	@Bean
	public BCryptPasswordEncoder passwordEncoder() {
		return new BCryptPasswordEncoder();
	}
	
	@Bean
	public DaoAuthenticationProvider authenticationProvider() {
		DaoAuthenticationProvider auth = new DaoAuthenticationProvider();
		
		auth.setUserDetailsService(userDetailsService());
		auth.setPasswordEncoder(passwordEncoder());
		
		return auth;
	}
	
	@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/login").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
				.antMatchers(HttpMethod.GET, "/profile").permitAll()
                                .antMatchers(HttpMethod.POST, "/dashboard").permitAll()
				.anyRequest().authenticated()
				.and()
			.formLogin()
				.loginPage("/login")
				.loginProcessingUrl("/login")
				.usernameParameter("email")
				.defaultSuccessUrl("/dashboard")
				.permitAll()
				.and()
			.logout()
				.invalidateHttpSession(true)
				.permitAll();
		
		
		return http.build();
	}

}
```
## Demo
![2022-11-01 21-25-09](https://user-images.githubusercontent.com/116070321/199244855-e1b9058a-c859-4c70-97bb-55714cf3c8f1.gif)
