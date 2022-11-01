## Update `User` Entity Class
Update the `User` entity class to ensure that it includes the 2 fields `verificationCode` and `enabled`, as shown below:
```Java
@Entity
@Table(name = "user")
public class User {
        ...
        @Column(name = "verification_code", length = 64)
	private String verificationCode;
	
	private boolean enabled;
}
       ...
       // Generate Getters and Setters
	public String getVerificationCode() {
		return verificationCode;
	}
	public void setVerificationCode(String verificationCode) {
		this.verificationCode = verificationCode;
	}
	public boolean isEnabled() {
		return enabled;
	}
	public void setEnabled(boolean enabled) {
		this.enabled = enabled;
	}
}
```
## Add Spring Security in `pom.xml`
Using `JavaMail` in Spring Boot

In order to send verification email, you need to declare the following dependency in the Maven project file (pom.xml), as follows:
```XML
                <dependency>
    		<groupId>org.springframework.boot</groupId>
    		<artifactId>spring-boot-starter-security</artifactId>
		</dependency>
```
## Add Spring `application.properties`
```properties
spring.mail.host=smtp.gmail.com
spring.mail.port=587
spring.mail.username=your_email_address
spring.mail.password=your_email_app_password
spring.mail.properties.mail.smtp.auth=true
spring.mail.properties.mail.smtp.starttls.enable=true
```
## Update `UserDetails` class
Update your custom `UserDetails` class that wraps a `User` object
```Java
@Service
@Transactional
public class UserService {
	
	@Autowired
	private UserRepository userRepository;
	
	@Autowired
	private JavaMailSender mailSender;

	public void register(User user, String siteURL)
			throws UnsupportedEncodingException, MessagingException {
		
		BCryptPasswordEncoder passwordEncoder = new BCryptPasswordEncoder();
		String encodedPassword = passwordEncoder.encode(user.getPassword());
	    user.setPassword(encodedPassword);
	     
	    String randomCode = RandomString.make(64);
	    user.setVerificationCode(randomCode);
	    user.setEnabled(false);
	     
	    userRepository.save(user);
	     
	    sendVerificationEmail(user, siteURL);
	}
	
	public void sendVerificationEmail(User user, String siteURL)
			throws UnsupportedEncodingException, MessagingException {
		
		String toAddress = user.getEmail();
	    String fromAddress = "linkedmein.project@gmail.com";
	    String senderName = "LinkedMeIn Team";
	    String subject = "Please verify your registration";
	    String content = "Dear [[name]],<br>"
	            + "Please click the link below to verify your registration:<br>"
	            + "<h3><a href=\"[[URL]]\" target=\"_self\">VERIFY</a></h3>"
	            + "Thank you,<br>"
	            + "LinkedMeIn Team.";
	    
	    MimeMessage message = mailSender.createMimeMessage();
	    MimeMessageHelper helper = new MimeMessageHelper(message);
	    
	    helper.setFrom(fromAddress, senderName);
	    helper.setTo(toAddress);
	    helper.setSubject(subject);
	    
	    content = content.replace("[[name]]", user.getUsername());
	    String verifyURL = siteURL + "/verify?code=" + user.getVerificationCode();
	     
	    content = content.replace("[[URL]]", verifyURL);
	     
	    helper.setText(content, true);
	     
	    mailSender.send(message);
	}
	
	public boolean verify(String verificationCode) {
	    User user = userRepository.findByVerificationCode(verificationCode);
	     
	    if (user == null || user.isEnabled()) {
	        return false;
	    } else {
	        user.setVerificationCode(null);
	        user.setEnabled(true);
	        userRepository.save(user);
	        return true;
	    }
	     
	}
}
```
we override the `isEnabled()` method that returns the user’s enabled status with value from database, so Spring Security will inject login if the user has not verified his account, i.e. the error message “User is disabled” in the login page.
## Update the Spring `Controller` class
```Java
@Controller
public class CommonController {
	
	@Autowired
	private UserService userService;

	@PostMapping("/process_signup")
	public String processRegister(User user, HttpServletRequest request)
	            throws UnsupportedEncodingException, MessagingException {
	   userService.register(user, getSiteURL(request));       
	   return "thank";
	}
	
	private String getSiteURL(HttpServletRequest request) {
        String siteURL = request.getRequestURL().toString();
        return siteURL.replace(request.getServletPath(), "");
    }
	
	@GetMapping("/verify")
	public String verifyUser(@Param("code") String code) {
	    if (userService.verify(code)) {
	        return "verify_success";
	    } else {
	        return "verify_fail";
	    }
	}
```
## Modify your Repository class
Add this query function in your `UserRepository` class.
```Java
	@Query("SELECT u FROM User u WHERE u.verificationCode = ?1")
        public User findByVerificationCode(String code);
```
## Build your pages
1. Thank You Page : [thank](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/thank.jsp)
2. Verify Success Page : [verify_success](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/verify_success.jsp)
3. Verify Fail Page : [verify_fail](https://github.com/TJHong28/abc_job_portal/blob/main/src/main/webapp/WEB-INF/jsp/verify_fail.jsp)

## Demo
Now, you can test the user registration function to see the verification email. Once registered, the user would see the following page:
![image](https://user-images.githubusercontent.com/116070321/199227024-0df0626b-bd65-4d76-871c-42e562abdd84.png)
Check email, and the content would look like this (in GMail):

![image](https://user-images.githubusercontent.com/116070321/199229830-1307371a-cd58-4af7-8e70-d96fadf75ae5.png)

Click the VERIFY link in the email, and you can see the URL has the following format:

http://siteURL/verify?code=verification_code

![image](https://user-images.githubusercontent.com/116070321/199230021-a353d26e-051c-48e8-b44f-3427937585f0.png)
