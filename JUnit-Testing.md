## Using JUnit to insert/create data
```Java
	@Test //Create new user
	public void testCreateNewUser() {
		User user = new User(); //This will create a new user
		user.setUsername("junit-test"); //Insert data in column Username to junit-test
		user.setEmail("junit@example.com"); //Insert data in column Email to junit@example.com
		user.setPassword("password"); //Insert data in column Password to password
		user.setFirstname("ExampleFirst"); //Insert data in column Firstname to ExampleFirst
		user.setLastname("ExampeLast"); //Insert data in column Lastname to ExampleLast
		user.setCompany("ExampleCompany"); //Insert data in column Company to 
		user.setCity("ExampleCity"); //Insert data in column City to ExampleCity
		user.setCountry("ExampleCountry"); //Insert data in column Country to ExampleCountry
		user.setEnabled(true); //Account will be verified

		User savedUser = entityManager.persistAndFlush(user); 
		
		assertThat(savedUser.getEmail()).isEqualTo(user.getEmail());
	}
```

![2022-11-14 16-40-56](https://user-images.githubusercontent.com/116070321/201617154-3094ab40-e4e8-469a-882f-54b502068084.gif)

## Test number of registered users 
```Java
@Test
	public void testNumberRegisteredUsers() {
		long count = userRepo.count(); //count the registered users
		System.err.println("size: " + count); //To print out number of registered user (size: RegisteredUsers)
		assertThat(count).isEqualTo(userRepo.findAll().size());
	}
```

![2022-11-14 16-57-41](https://user-images.githubusercontent.com/116070321/201618705-e2501a34-26b3-4a77-a40d-2b1683433883.gif)

## Find User with Email
```Java
@Test
	public void testFindUserByEmail() {
		String email = "junit@example.com"; //Email to find
		User user = userRepo.findUserByEmail(email);
		
		assertThat(user.getEmail()).isEqualTo(email);
	}
```

![2022-11-14 17-00-10](https://user-images.githubusercontent.com/116070321/201620569-be6581bd-ae7c-4dda-8398-968b4b57bfb6.gif)

## Find User with Username
```Java
@Test
	public void testFindUserByUsername() {
		String username = "junit-test"; //username to find
		User user = userRepo.findUserByUsername(username);
		
		assertThat(user.getUsername()).isEqualTo(username);
	}
```

![2022-11-14 17-13-37](https://user-images.githubusercontent.com/116070321/201622715-09734b24-27e9-45b5-b6bf-92d38dddad3d.gif)

## Delete user with ID
```Java 
@Test
	public void testDeleteUserById() {
		User user = userRepo.findUserByUsername("junit-test"); //find username with username
		userRepo.deleteById(user.getId()); // delete the user by id
		
		User deletedUser = userRepo.findUserByUsername("junit-test"); // test retrieve it back
		
		assertThat(deletedUser).isEqualTo(null);
	} 
```

![2022-11-14 17-21-59](https://user-images.githubusercontent.com/116070321/201623835-79547561-fc27-4a1c-b9e4-5780f15007c7.gif)

