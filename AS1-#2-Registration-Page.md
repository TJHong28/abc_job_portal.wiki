## 1. Create an Entity class named as `User.java`
Create an entity class named `User.java` and put in under new package named `com.example.abc_job_portal.entity`. This is just a simple user object for now, but later we will further expand.
```Java
@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;
	
	private String username;
	private String email;
	private String password;
	private String firstname;
	private String lastname;
	private String company;
	private String city;
	private String country;
	
	// ... generate Getters and Setters
}
```
After generating Getters and Setters (Right Click on the code and select Getters and Setters)
```Java
@Entity
@Table(name = "user")
public class User {
	
	@Id
	@GeneratedValue(strategy = GenerationType.IDENTITY)
	private Integer id;

    private String username;
    private String email;
    private String password;
    private String firstname;
    private String lastname;
    private String company;
    private String city;
    private String country;
    public Integer getId() {
        return id;
    }
    public void setId(Integer id) {
        this.id = id;
    }
    public String getUsername() {
        return username;
    }
    public void setUsername(String username) {
        this.username = username;
    }
    public String getEmail() {
        return email;
    }
    public void setEmail(String email) {
        this.email = email;
    }
    public String getPassword() {
        return password;
    }
    public void setPassword(String password) {
        this.password = password;
    }
    public String getFirstname() {
        return firstname;
    }
    public void setFirstname(String firstname) {
        this.firstname = firstname;
    }
    public String getLastname() {
        return lastname;
    }
    public void setLastname(String lastname) {
        this.lastname = lastname;
    }
    public String getCompany() {
        return company;
    }
    public void setCompany(String company) {
        this.company = company;
    }
    public String getCity() {
        return city;
    }
    public void setCity(String city) {
        this.city = city;
    }
    public String getCountry() {
        return country;
    }
    public void setCountry(String country) {
        this.country = country;
    }
}
```
## 2. Create a table for user
```SQL
create table `user` (
    id int not null auto_increment,
    username varchar(255) not null,
    email varchar(255) not null,
    password varchar(64) not null,
    firstname varchar(255),
    lastname varchar(255),
    company varchar(255),
    city varchar(100),
    country varchar(100),
    primary key (id)
);
```
## 3. Create a Repository named `UserRepository.java`
A custom method to find user object by email.
```Java
@Repository
public interface UserRepository extends JpaRepository<User, Integer> {

	@Query("SELECT u FROM User u where u.email = :email")
	public User findUserByEmail(String email);
}
```
## 4. Create a Service class named `UserService`
```Java
@Service
@Transactional
public class UserService {

	@Autowired
	private UserRepository userRepostory;

    public void saveUser(User user) {
        userRepostory.save(user);
    }

}
```
## 5. Create your registration page (`signup.jsp`)
Element which accept input to process the registration on web. The post method triggered is `/process_signup`.
```HTML
<form class="mb-4" action="/process_signup" method="post" modelattribute="user">
                    <input type="hidden" name="${_csrf.parameterName}" value="${_csrf.token}" />
                    <h1 class="mb-4">Sign up</h1>
                    <div class="form-group mt-2">
                        <label for="username" class="visually-hidden">username</label>
                        <input type="text" name="username" id="username" class="form-control" placeholder="Username" required autofocus>
                    </div>
                    <div class="form-group mt-2">
                        <label for="email" class="visually-hidden">email</label>
                        <input type="email" name="email" id="email" class="form-control" placeholder="Email" required>
                    </div>
                    <div class="form-group mt-2 mb-5">
                        <label for="password" class="visually-hidden">password</label>
                        <input type="password" name="password" id="password" class="form-control" placeholder="Password">
                    </div>
                    <div class="form-group d-grid gap-2">
                        <button class="btn btn-success w-100">Sign up with email</button>
                    </div>
                </form>
```
## 6. Update your Controller class
```Java
@Controller
public class CommonController {
	
	@Autowired
	private UserService userService;
        
        ...
        ... 

        // post method to process registration
	@PostMapping("/process_signup")
	public String registerUser(Model model, @ModelAttribute("user") User user) {
		userService.saveUser(user); // we dont have any checking if user exist for now, but later
		return "thank";
	}
}
```
## 7. Run your App
Run your application. Try to perform signup (register) for a new user to create an account. If successful, you should be able to see new user created, and reflected on your database.

## Demo
![Registration](https://user-images.githubusercontent.com/116070321/199242666-5dfe8159-1dd0-4a38-a22b-7455874a0792.gif)

![image](https://user-images.githubusercontent.com/116070321/199242078-afe96343-1068-462f-bbf9-e133632f9bcc.png)
