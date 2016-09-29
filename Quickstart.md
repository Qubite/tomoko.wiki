# Quickstart

First add this dependency to your pom.xml. In case you are using Gson then tomoko-gson artifact is the way to go.

```xml
<dependency>
    <groupId>io.qubite.tomoko</groupId>
    <artifactId>tomoko-jackson</artifactId>
    <version>0.1.0</version>
</dependency>
```

Let's suppose we have a BookManager web application with the REST API.

GET /api/users/1 returns the following JSON object.

```json
{
	"id": 1,
	"username": "witcher",
	"firstName": "Geralt",
	"lastName": "of Rivia",
	"email": "geralt@kaermorh.en",
	"description": ""
}
```

We would like to update this users data using the endpoint PATCH /api/users/1. To do this we need create a request that is valid according to RFC 6902.


```json
[
	{ 
		"op": "add", "path": "/users/1/email", "value": "geralt@rivia.com"
	},
	{ 
		"op": "add", "path": "/users/1/description", "value": "Famous witcher"
	}
]
```

Or this one.

```json
[
	{ 
		"op": "add", "path": "/users/1", "value": {"email": "geralt@rivia.com", "description": "Famous witcher"}
	}
]
```

They will work the same way. It doesn't matter if the path is defined using the "path" parameter or in the structure of the "value" parameter. It can be even a combination of both.

Now we need to tell Tomoko what paths are valid, for each path what is the expected "value" parameter class and what handlers should be attached to these paths. This is done through TreeSpecificationDSL and PatcherFactory.

```java
public class UserPatcherFactory {

	private final UserRepository userRepository;

	public Patcher create() {
		// DSL start
		TreeSpecificationDSL root = TreeSpecificationDSL.root();
		// /users/(integer)/description handler
		root.path().text("users").integer().text("description").add(this::updateDescription);
		// /users/(integer)/email handler
		root.path().text("users").integer().text("email").add(this::updateEmail);
		TreeSpecification handlerSpec = root.build();
		return PatcherFactory.instance().create(tree);
	}

	private void updateDescription(int userId, String description) {
		User user = userRepository.findById(userId);
		user.setDescription(description);
	}

	private void updateEmail(int userId, String email) {
		User user = userRepository.findById(userId);
		user.setEmail(email);
	}

}
```

We have defined how our Patcher should behave. Now we have to use it to process the actual PATCH request.

```java
public class UserController {
	
	// Tomoko class for parsing RFC 6902 request
	private final PatchFactory patchFactory;
	// class defined above
	private final UserPatcherFactory userPatcherFactory;

	public void patchUser() {
		String requestJson = getRequestAsJson();
		Patch patch = patchFactory.parse(node);
		userPatcherFactory.create().execute(patch);
	}

}
```

That's it! The request will be validated by Tomoko. If it's not correct an exception will be thrown. If it's ok Tomoko will invoke the registered handlers according to paths present in the request.