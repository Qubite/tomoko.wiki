Tomoko DSL aims to allow the developer to easily define all valid paths in a patch request and handlers that will perform these updates.

## Add operation handler

In the first example you can find the simplest usage. It shows how to register a single handler for "/title" path that will accept a string value.

```java
public TreeSpecification create() {
	TreeSpecificationDSL root = TreeSpecificationDSL.root();
	root.path().text("title").add(this::updateTitle);
	return root.build();
}

private void updateTitle(String newtitle) {
	// handle update to the title property
}
```

The valid request for this configuration looks like this

```json
[
	{ 
		"op": "add", 
		"path": "/title", 
		"value": "new title value"
	}
]
```

## Remove operation handler

Registering "remove" operation handler looks very similar to "add". However it is a bit simpler as there is no "value" to be handled.

```java
public TreeSpecification create() {
	TreeSpecificationDSL root = TreeSpecificationDSL.root();
	root.path().text("tickets").integer().remove(this::removeTicket);
	return root.build();
}

private void removeTicket(long ticketId) {
	// remove a ticket with the provided id
}
```

This configuration will be able to process such a request.

```json
[
	{ 
		"op": "remove", 
		"path": "/tickets/1"
	}
]
```

## Paths

Paths usually contain static parts and path parameters. Static parts are defined through the text("stringRepresentingStaticPart") method. As for the parameters they are defined by specifying their type and restrictions if they apply. Only a subset of types is supported ie. integer, long and string.

* Static path.

```java
TreeSpecificationDSL root = TreeSpecificationDSL.root();
root.path().text("title");
```

* Collection end index for path "tickets/-".

```java
TreeSpecificationDSL root = TreeSpecificationDSL.root();
root.path().text("tickets").endIndex();
```

* With an integer parameter.

```java
TreeSpecificationDSL root = TreeSpecificationDSL.root();
root.path().text("tickets").integer()
```

* With an integer parameter and a string wildcard conforming to a regular expression.

```java
TreeSpecificationDSL root = TreeSpecificationDSL.root();
root.path().text("tickets").integer().regex(".+");
```

## Add handlers accepting complex types

Sometimes you need not a simple string value or an integer but a complex DTO to be passed as the new value. You can do it as long as Jackson/Gson is able to parse "value" subtree found in the request as your class.

```java
public class AssignToDto {
	private String type;
	private String name;

	// getters and setters omitted
}

public TreeSpecification create() {
	TreeSpecificationDSL root = TreeSpecificationDSL.root();
	root.path().text("tickets").integer().text("assigned").add(this::updateAssigned);
	return root.build();
}

private void updateAssigned(long ticketId, AssignToDto assignDto) {
	// handle update
}
```

Example of a request.

```json
[
	{ 
		"op": "add", 
		"path": "/ticket/1/assigned", 
		"value": {
			"type": "group",
			"name": "admins"
		}
	}
]
```

## Add handlers accepting generic types

There are two ways for registering "add" handlers.

```java
// implicit type
root.path().text("title").add(this::updateTitle);
// explicit type
root.path().text("title").add().string().handle(this::updateTitle);
```

The second line shows how to explicitly define the accepted value type. In case of collections and other generic types it is the only way to register such a handler.

The first line will work only if the provided handler accepts non-generic types like String, int or your custom DTO class. If you try to register a handler accepting List<String> this way then because of the limitations of Java Tomoko will throw an exception. It will know it is a List but the <String> part is not available.

Use the implicit form for handlers accepting simple types and the explicit form for all generic types.

## Descriptors

Each time a handler is registered an object containing information about the path and the handler is returned. You don't have to use them but thanks to them you can create a patch request in a typesafe manner without JSON.

```java
UnaryAddDescriptor<String> descriptor = root.path().text("title").add(this::updateTitle);
```

Descriptor usage is described [here](Testing).