# Why Tomoko exists

Here you can find a bit of information about the problems Tomoko tries to solve and what was the incentive for creating and sharing a new library.

## The beginning

At first you have a simple REST API. There are just a few entities with a relatively small number of properties. For each entity there is a GET endpoint and a POST one that look like this:

* GET	/api/tickets
* GET	/api/tickets/2
* POST	/api/tickets

Then you want to update these entities. If there just a single mutable property then you have to add a PUT endpoint.

* PUT 	/api/tickets/2/title

So far so good. But what happens if there is a lot of properties and they do not have to be updated all at once? Should we implement more PUT endpoints?

* PUT 	/api/tickets/2/title
* PUT 	/api/tickets/2/description
* PUT 	/api/tickets/2/state
* PUT 	/api/tickets/2/reporter
* PUT 	/api/tickets/2/assigned
* PUT 	/api/tickets/2/comments/1/message

This is an example of just one entity. In case of a real application it will quickly become a mess. A single PUT for the whole ticket won't do as you would have to transfer all properties of the ticket, not only the ones that were changed.

## RFC 6902

After digging through various blogs I found the solution. [RFC 6902](https://tools.ietf.org/html/rfc6902) - JavaScript Object Notation Patch. It defines a format for specifing various updates to the target JSON document.

It looks like this.

```json
[
     { "op": "test", "path": "/a/b/c", "value": "foo" },
     { "op": "remove", "path": "/a/b/c" },
     { "op": "add", "path": "/a/b/c", "value": [ "foo", "bar" ] },
     { "op": "replace", "path": "/a/b/c", "value": 42 },
     { "op": "move", "from": "/a/b/c", "path": "/a/b/d" },
     { "op": "copy", "from": "/a/b/d", "path": "/a/b/e" }
]
```

It is really great for transforming JSON documents and there are Java libraries out there fully implementing this standard. Hovewer it is not really useful in case of real web application. 

Normally a JSON document returned by GET endpoint is only a view of the underlying model. What we really want to change are the entities read from a database. And I have not found any library acting as a bridge between RFC 6902 and the object world.

## Tomoko

In the object world "test", "move" and "copy" operations are not really that needed. "Replace" semantics are very similar to "add". That leaves us with two important operations: "add" and "remove". Only these two are supported by Tomoko but it is enough for most use cases.

There is a "path" property specifying which part of the model should be changed. "Value" property says what is the final value. But the "value" is not required to be a simple string or a number. It can be a complex object.

According to the standard this request

```json
[
	{ 
		"op": "add", 
		"path": "/users/1/email", 
		"value": "geralt@rivia.com"
	},
	{ 
		"op": "add", 
		"path": "/users/1/description", 
		"value": "Famous witcher"
	}
]
```

and this one

```json
[
	{ 
		"op": "add", 
		"path": "/users/1", 
		"value": {
			"email": "geralt@rivia.com", 
			"description": "Famous witcher"
		}
	}
]
```

give exactly the same result. So it seems that the real final path is the concatenation of the "path" property and the paths found in the structure of the "value" property. What we end up with is a tree of paths and handlers attached to them.

What before had to be implemented using multiple endpoints

* PUT 	/api/tickets/2/title
* PUT 	/api/tickets/2/description
* PUT 	/api/tickets/2/state
* PUT 	/api/tickets/2/reporter
* PUT 	/api/tickets/2/assigned
* PUT 	/api/tickets/2/comments/1/message

will now be processed by a single one.

PATCH	/api/tickets/2

* /tickets/(ticketId)/title -> public void setTitle(long ticketId, String title);
* /tickets/(ticketId)/description -> public void setDescription(long ticketId, String description);
* /tickets/(ticketId)/state -> public void setState(long ticketId, String stateName);
* /tickets/(ticketId)/reporter -> public void setReporter(long ticketId, String username);
* /tickets/(ticketId)/assigned -> public void setAssignedTo(long ticketId, AssignedToDto assignedToDto);
* /tickets/(ticketId)/comments/(commentId)/message -> public void setMessage(long ticketId, long commentId, String message);

And it all can be done using a single remote call and a single transaction.