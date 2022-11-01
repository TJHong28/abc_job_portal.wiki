## Update Dashboard page
Here we have our `modelattribute` named `loggedinuser`:
```HTML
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
    </nav>
```
## Update your `UserRepository` to add new method to retrieve user by username
Now we should have a new method named `findUserByUsername()` to return user's information (ID).
```Java
@Query("SELECT u FROM User u WHERE u.username = :username")
	public User findUserByUsername(String username);
```
## Update your `UserService` class
```Java
public User getUserByUsername(String username) {
		return userRepository.findUserByUsername(username);
	}
```
## Update your controller (`"/dashboard"`)
```Java
                        @GetMapping("/dashboard")
			public String getDashboardPage(Model model, @CurrentSecurityContext(expression = "authentication?.name") String username) {
				List<User> users = userService.retrieveAllUserProfile();
				model.addAttribute("users", users);
				
				//retrieve loggedinuser id
				User loggedInUser = userService.getUserByUsername(username);
				model.addAttribute("person", loggedInUser);
				
				
				return "dashboard";
			}
```
Here we add a simple method to get loggedin user by its username. Here we use `@CurrentSecurityContext(expression = "authentication?.name")` to get current loggedin user. We then later pass the object to jsp dashboard page. Whenever user click `profile`, it shall go into profile page (`profile.jsp`) with specific id to edit profile.
## Update Spring Security to allow profile page
```Java
.antMatchers(HttpMethod.GET, "/profile").permitAll()
```
## Create your profile page
Create a simple edit page:
```HTML
<form class="form-group" action="/update-profile" method="post" modelAttribute="user">
      	<input type="hidden" name="${_csrf.parameterName}"
						value="${_csrf.token}" />
						
          <div class="mb-3">
            <label class="form-label">ID: </label>
            <input class="form-control" name="id" value="${user.id}" aria-label="Store ID" readonly="true" />
          </div>

          <div class="mb-3">
            <label class="form-label">*Username: </label>
            <input type="email" class="form-control" name="username" id="username" value="${user.username}" aria-label="username" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Email: </label>
            <input type="email" class="form-control" name="email" id="email" value="${user.email}" aria-label="email" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*First Name: </label>
            <input class="form-control" name="firstname" id="firstname" value="${user.firstname}" aria-label="first name" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Last Name: </label>
            <input class="form-control" name="lastname" id="lastname" value="${user.lastname}" aria-label="last name" required />
          </div>
  
          <div class="mb-3">
            <label class="form-label">*Company: </label>
            <input class="form-control" name="company" id="company" value="${user.company}" aria-label="company" required />
          </div>

          <div class="mb-3">
            <label class="form-label">*City: </label>
            <input class="form-control" name="city" id="city" value="${user.city}" aria-label="country" required />
          </div>

          <div class="mb-3">
            <label class="form-label">*Country: </label>
            <input class="form-control" name="country" id="country" value="${user.country}" aria-label="country" required />
          </div>
          
          <div class="mb-3">
            <label class="form-label" for="customFile">Profile photo</label>
            <input type="file" name="img" class="form-control" id="customFile" value="" />
          </div>
          
          <div class="py-5">
            <a href="#" class="btn btn-danger">Cancel</a>
            <button type="submit" class="btn btn-success">Update</button>
          </div>
        </form>
```
## Update your Service Class to add new method to return user by id
```Java
public User getUserById(Integer id) {
		return userRepository.findById(id).get();
	}
```
## Update your Controller class
```Java
                    @PostMapping("/update-profile")
		    public String updateUserProfile(Model model, @ModelAttribute("user") User tmp, @RequestParam("id") Integer user_id) {
		        User user = userService.getUserById(user_id);

		        user.setFirstname(tmp.getFirstname());
		        user.setLastname(tmp.getLastname());
		        user.setCompany(tmp.getCompany());
		        user.setCity(tmp.getCity());
		        user.setCountry(tmp.getCountry());

		        userService.saveUser(user);

		        return "redirect:dashboard";
			}
```

## Demo
![Edit Profile](https://user-images.githubusercontent.com/116070321/199246578-5a43b770-936e-43d1-a638-227632956af0.gif)
