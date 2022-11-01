## Retrieve User Profile Information in List (Bootstrap Table)
### Create your `dashboard.jsp` page
Create a table in `dashboard.jsp` to show the user info
```HTML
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
```
## Update your Service class to Retrieve User Profile Information
Update the `UserService` class and create a new method name `retrieveAllUserProfile`
```Java
                // return all user's information, but hey, we may want to retrieve all except password right?! think about it!
		public List<User> retrieveAllUserProfile() {
			return userRepository.findAll();
		}
```
## Update the controller class to retrieve user info
Write a method to use `UserService` class function `retrieveAllUserProfile()` to return user's information.
```Java
                // get dashboard page
		@GetMapping("/dashboard")
		public String getDashboardPage() {
		public String getDashboardPage(Model model) {
			List<User> users = Service.retrieveAllUserProfile();
			model.addAttribute("users", users);
			return "dashboard";
		}
```

## Demo
![image](https://user-images.githubusercontent.com/116070321/199244524-9c6bbd05-904c-4bc5-bf9d-7f5bad804114.png)
