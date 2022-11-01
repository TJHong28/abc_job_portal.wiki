## Update Database table and `User` class
Update the `User` entity class, by declaring a new field named `resetPasswordToken`:
```Java
@Entity
@Table(name = "user")
public class User {

	// other fields...

        @Column(name = "reset_password_token", length = 6)
	private String resetPasswordToken;
        
        // getters and setters...

        public String getResetPasswordToken() {
		return resetPasswordToken;
	}
	public void setResetPasswordToken(String resetPasswordToken) {
		this.resetPasswordToken = resetPasswordToken;
	}
	
}
```
## Update `UserRepository` and `UserService` Class
Declare a new methods in the `UserRepository` as below:
```Java
@Query("SELECT u FROM User u WHERE u.resetPasswordToken = ?1")
	public User findUserByResetPasswordToken(String token);
```
And update the `UserService` class as follows:
```Java
// if user exists, generate reset password token
	public void generateResetPasswordToken(String email, String siteURL) 
			throws UnsupportedEncodingException, MessagingException {
		String token = RandomString.make(6); // generate 6 characters of token
		User user = userRepository.findUserByEmail(email);
		user.setResetPasswordToken(token);
		userRepository.save(user);
		
		sendVerificationForgotPassword(user, siteURL);
	}
	
	public void sendVerificationForgotPassword(User user, String siteURL)
			throws UnsupportedEncodingException, MessagingException {
		
		String toAddress = user.getEmail();
	    String fromAddress = "linkedmein.project@gmail.com";
	    String senderName = "LinkedMeIn Team";
	    String subject = "Please verify your forgot password token";
	    String content = "Dear [[name]],<br>"
	            + "Please click the link below to verify your reset password token:<br>"
	            + "<h3><a href=\"[[URL]]\" target=\"_self\">VERIFY</a></h3>"
	            + "Thank you,<br>"
	            + "LinkedMeIn Team.";
	    
	    MimeMessage message = mailSender.createMimeMessage();
	    MimeMessageHelper helper = new MimeMessageHelper(message);
	    
	    helper.setFrom(fromAddress, senderName);
	    helper.setTo(toAddress);
	    helper.setSubject(subject);
	    
	    content = content.replace("[[name]]", user.getUsername());
	    String verifyURL = siteURL + "/verify-reset-password?code=" + user.getResetPasswordToken();
	     
	    content = content.replace("[[URL]]", verifyURL);
	     
	    helper.setText(content, true);
	     
	    mailSender.send(message);
	}
	
	// if user is verified, reset token, allows user to update password
	public User getUserByResetPasswordToken(String code) {
		return userRepository.findUserByResetPasswordToken(code);
	}
	
	
	public void resetPasswordToken(String code) {
		User user = userRepository.findUserByResetPasswordToken(code);
		user.setResetPasswordToken(null);
		userRepository.save(user);
	}
	
	// user update new password
	public void updatePassword(String email, String password) {
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(password);
		
		User user = userRepository.findUserByEmail(email);
		user.setPassword(encodedPassword);
		
		userRepository.save(user);
	}
	
	// save/update user object
	public void saveUser(User user) {
		userRepository.save(user);
	}
	
	public void registerNewUser(User user) {
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword());
		user.setPassword(encodedPassword);
		
		userRepository.save(user);
	}
```
## Update [Login](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/login.jsp) Page
Update the `login` page by adding a hyperlink that allows the user to use the forgot password function:

```html
<a href="/forgot-password" class="text-primary">Forgot your password?</a>
```

![Screenshot 2022-11-01 220219](https://user-images.githubusercontent.com/116070321/199251895-9db533ff-cc6a-4581-8878-d05dd2a23e39.jpg)

## Add Spring Mail dependency and Configure JavaMail properties
To send the reset password link to the user’s email, we need to use Spring Boot Starter Mail dependency. So make sure the `pom.xml` file contains the following dependency:

```XML
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-mail</artifactId>
</dependency>
```
I will be using Gmail’s SMTP server for sending emails, so specify the following properties in the Spring application configuration file (below is in yml format):

```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email_address
spring.mail.password=your_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```

## Create Forgot Password `Controller` class
```Java
@Controller
	public class CommonController {
        
        ...

        @GetMapping("/forgot-password")
			public String forgotPasswordPage() {
				// show forgot password page, ask user to 
				// enter verified registered email
				return "forgot-password";
			}
			
			@PostMapping("/forgot-password")
			public String processForgotPassword(Model model, HttpServletRequest request) 
					throws UnsupportedEncodingException, MessagingException {
				
				String email = request.getParameter("email");
				
				if(userService.getUserByEmail(email) != null) {
					
					userService.generateResetPasswordToken(email, getSiteURL(request));
					model.addAttribute("error_success", "We have sent you a reset password link to your email. Please check.");
				} else {
					model.addAttribute("error_warning", "Opss!! user not found!");
				}
				
				return "forgot-password";
			}
			
			@GetMapping("/verify-reset-password")
			public String verifyResetPasswordToken(@Param("code") String code) {
				User user = userService.getUserByResetPasswordToken(code);
				// if user exists, means verified user
			    if (user != null) {
			    	userService.resetPasswordToken(code);
			    	String url = "redirect:reset-password?email=" + user.getEmail();
			        return url;
			    } else {
			        return "redirect:verify-fail";
			    }
			}
			
			@GetMapping("/verify-fail")
			public String verifyFailPage() {
				return "verify-fail";
			}
			
			@GetMapping("/reset-password")
			public String resetPasswordPage(Model model,
					@Param("email") String email) {
				model.addAttribute("email", email);
				return "reset-password";
			}
			
			@PostMapping("/reset-password")
			public String processResetPassword(Model model, HttpServletRequest request) {
				
				String password = request.getParameter("password");
				String cpassword = request.getParameter("cpassword");
				String email = request.getParameter("email");
				
				if(password.equals(cpassword)) { // true, reset password
					System.out.println("email = " + email); // debugging purposes
					userService.updatePassword(email, cpassword);
					
					return "redirect:login";
					
				} else { // false
					model.addAttribute("error_warning", 
							"hey!! password not match!! Try again.");
					return "reset-password";
				}
				
				
			}
	}
}
```

## [Forgot Password Page](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/forgot-password.jsp)
Create `forgot-password` Page
```html
<form class="mt-5" action="/forgot-password" method="post">
            <input type="hidden" name="${_csrf.parameterName}"
                                value="${_csrf.token}" />
            
                <div class="card" style="width: 20rem; margin: auto;">
                    <div class="card-body text-center">
                        <h4 class="mb-4">Forgot Password</h4>
                        <p>Please enter your registered email.<p>
                        <div class="form-group mt-2 mb-4">
                            <label for="email" class="visually-hidden">email</label>
                            <input type="email" name="email" id="email" class="form-control" placeholder="Email" required autofocus>
                        </div>
                        
                        <div class="form-group d-grid gap-2">
                            <button type="submit" class="btn btn-primary w-100"> Send</button>
                            
                            <c:if test="${error_success != null}">
                            <div class="alert alert-success" role="alert">
                                  ${error_success}
                            </div>
                            </c:if>
                            <c:if test="${error_warning != null}">
                            <div class="alert alert-warning" role="alert">
                                  ${error_warning}
                            </div>
                            </c:if>
                        </div>
                    </form>
```

When running, this page would look like as follows:

![image](https://user-images.githubusercontent.com/116070321/199255722-3b717250-382c-44a0-856f-a665cd0af9ef.png)

The user enters his email and click Send button in order to receive an email containing the reset password link.

## [Reset Password Page](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/reset-password.jsp)
Create the `reset-password.jsp` file containing the following code:
```Java
<form class="mt-5" action="/reset-password" method="post">
            <input type="hidden" name="${_csrf.parameterName}"
                                value="${_csrf.token}" />
            
                <div class="card" style="width: 20rem; margin: auto;">
                    <div class="card-body text-center">
                        <h4 class="mb-4">Reset Password</h4>
                        <p modelattribute="email">Your email (${email}) is verified. Please enter your new password.<p>
                        <input type="hidden" name="email" value="${email}">
                        <div class="form-group mt-2 mb-2">
                            <label for="password" class="visually-hidden">Password</label>
                            <input type="password" name="password" id="password" class="form-control" placeholder="Password" required autofocus>
                        </div>
                        <div class="form-group mb-4">
                            <label for="cpassword" class="visually-hidden">confirmed password</label>
                            <input type="password" name="cpassword" id="cpassword" class="form-control" placeholder="Confirm Password" required autofocus>
                        </div>
                        
                        <div class="form-group d-grid gap-2">
                            <button type="submit" class="btn btn-primary w-100"> Send</button>
                            
                            <c:if test="${error_warning != null}">
                            <div class="alert alert-warning" role="alert">
                                  ${error_warning}
                            </div>
                            </c:if>
                        </div>
                    </div>
                </div>
            </form>
```
The reset password page looks like this:

![image](https://user-images.githubusercontent.com/116070321/199258717-6872cb4a-5e2c-40ba-9111-16eccbc49166.png)


## Update `SecurityConfig` class
```Java
@Bean
	public SecurityFilterChain configure(HttpSecurity http) throws Exception {
		
		http
			.authorizeHttpRequests()
				.antMatchers(HttpMethod.GET, "/").permitAll()
				.antMatchers(HttpMethod.GET, "/assets/**").permitAll()
				.antMatchers(HttpMethod.GET, "/images/**").permitAll()
				.antMatchers(HttpMethod.GET, "/about").permitAll()
				.antMatchers(HttpMethod.GET, "/login").permitAll()
				.antMatchers(HttpMethod.GET, "/signup").permitAll()
				.antMatchers(HttpMethod.POST, "/process_signup").permitAll()
				.antMatchers(HttpMethod.GET, "/profile").permitAll()
                .antMatchers(HttpMethod.POST, "/dashboard").permitAll()
				.antMatchers(HttpMethod.GET, "/verify").permitAll()
				.antMatchers(HttpMethod.GET, "/verify-fail").permitAll()
				.antMatchers(HttpMethod.GET, "/forgot-password").permitAll()
				.antMatchers(HttpMethod.POST, "/forgot-password").permitAll()
				.antMatchers(HttpMethod.GET, "/verify-reset-password").permitAll()
				.antMatchers(HttpMethod.GET, "/reset-password").permitAll()
				.antMatchers(HttpMethod.POST, "/reset-password").permitAll()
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
```
## Demo

![2022-11-01 22-36-52](https://user-images.githubusercontent.com/116070321/199260300-abfeae64-2139-43c1-9c3e-c97ce7ad6716.gif)
