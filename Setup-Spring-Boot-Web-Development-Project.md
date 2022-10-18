### 1. Generate project with [Spring Initializr](start.spring.io)
Generate project with following dependencies:
* Spring Web
* Spring Boot DevTools
* MySQL Driver
* Spring Data JPA

### 2. Download and install [Eclipse](https://www.eclipse.org/downloads/)
1. Run Eclipse installer
2. Select package `Eclipse IDE for Enterprise Java and Web Developers`

### 3. Prepare project for Eclipse development environment
Unzip the project. Import as existing Maven project into Eclipse development environment.

### 4. Add persistance configuration on application.properties
Create your database accordingly. For example, the database schema here is `abc_job_portal`. Since im using XAMPP, i will create a database scheme named `abc_job_portal` through `phpmyadmin` page.

**Ensure that your username and password for database are correct.**
```JavaScript
spring.datasource.url=jdbc:mysql://localhost:3306/abc_job_portal
spring.datasource.username=root
spring.datasource.password=
spring.datasource.driver=com.mysql.cj.jdbc.Driver
spring.jpa.properties.hibernate.dialect = org.hibernate.dialect.MySQLInnoDBDialect
 
spring.jpa.hibernate.ddl-auto=update
spring.jpa.properties.hibernate.format_sql=true
 
spring.mvc.view.prefix: /WEB-INF/jsp/
spring.mvc.view.suffix: .jsp
```
### 5. Create your Homepage, Login page, Signup page
Create a directories (`webapp`, `WEB-INF`, `jsp`) in main directory by following this project directory structure.
```
src > main > webapp > WEB-INF > jsp
```
Then copy all your frontend into the `jsp` (`webapp`> `WEB-INF` > `jsp`) directory. Rename your `.html` pages to `.jsp` pages.

### 6. Add JSTL and Custom Tag Library
JSP pages work with JSTL tag library. Add the following lines after `<!doctype html>` but before opening of `<html>` each of `.jsp` page:
```HTML+PHP
<%@ taglib prefix="spring" uri="http://www.springframework.org/tags"%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
```

### 7. Configure Servlet Dispatcher on main program
Make sure your `<Your Project>Application.java` is prepared for **SpringBootServletInitializer**. Have a look into the code below and setup yours.
```Java
@SpringBootApplication
public class AbcJobPortalApplication extends SpringBootServletInitializer {
	
	@Override
	protected SpringApplicationBuilder configure(SpringApplicationBuilder application) {
		return application.sources(AbcJobPortalApplication.class);
	}

	public static void main(String[] args) {
		SpringApplication.run(AbcJobPortalApplication.class, args);
	}
}
```
### 8. Create Controller package and a Controller Class for Routing setup
Create a package for Controller and setup a controller.
```Java
@Controller
	public class CommonController {

                        @GetMapping("/")
			public String getHomepage() {
				return "index";
			}
			@GetMapping("/login")
			public String getSignInPage() {
				return "login";
			}
			@GetMapping("/signup")
			public String getSignUpPage() {
				return "signup";
			}
			@GetMapping("/thank")
			public String getThankYouPage() {
				return "thank";
			}
}
```
### 9. Update Dependencies on pom.xml (Tomcat)
```XML
        <dependency>
    		<groupId>org.apache.tomcat.embed</groupId>
    		<artifactId>tomcat-embed-jasper</artifactId>
    		<version>9.0.44</version>
	</dependency>
	<dependency>
    		<groupId>javax.servlet</groupId>
    		<artifactId>jstl</artifactId>
    		<version>1.2</version>
	</dependency>
```
### 10. Run Your Application
Right-click on your main program, then `Run As` > **Java Application**.