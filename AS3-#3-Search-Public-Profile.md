## Update your `dashboard.jsp`
```HTML 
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
```
Here I introduce form taglib, Another way to write form in JSP (JSTL). In this dashboard, Im going to perform search (by keyword) on public profiles. By default, the dashboard page will performs:
1. List all user's public profile on dashboard
2. provide search (by keyword) user's public profile. The keyword provided retrieve relevant information (username, email, firstname, lastname, bio, company, city, country).

## Update your `UserRepository` to construct query for search by keyword
```Java
@Query(value = "SELECT s FROM User s WHERE s.username LIKE '%' || :keyword || '%'"
			+ " OR s.email LIKE '%' || :keyword || '%'"
			+ " OR s.firstname LIKE '%' || :keyword || '%'"
			+ " OR s.lastname LIKE '%' || :keyword || '%'"
			+ " OR s.company LIKE '%' || :keyword || '%'"
			+ " OR s.city LIKE '%' || :keyword || '%'"
			+ " OR s.country LIKE '%' || :keyword || '%'"
			)
	public List<User> search(@Param("keyword") String keyword);
```
This query will provide approx search by relevant information (username, email, firstname, lastname, bio, company, city, country).

## Update your `UserService` class
Our search function/method is very straight-forward, we just use previously defined query of search.
```Java
public List<User> search(String keyword) {
		return userRepository.search(keyword);
	}
```
## Update your `controller`
In the code below, you can clearly see that, we try to re-use dashboard page (see the uri `/dashboard` of method `POST`) to present the result of our search. Other than this solution, we can construct a separate search page to view the result of the search. Other than search result, we can also view he number of result returned from our search.
```Java
                        @PostMapping("/dashboard")
			public void search(Model model, HttpServletRequest request) {
				String keyword = request.getParameter("keyword");
				List<User> users = userService.search(keyword);
				Integer count = users.size();
				
				model.addAttribute("count", count);
				model.addAttribute("users", users);
			}
```

## Demo
![Search Profile](https://user-images.githubusercontent.com/116070321/199247967-f9fe191a-6cf0-4c68-a2a2-2fe69eabf9f7.gif)
