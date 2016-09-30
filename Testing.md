There are two ways to check if your PATCH configuration works as expected. 

First is to just create a JSON string containing the whole request and pass it to the PatchFactory as always.

The other way is to use DirectTreeBuilder or OperationsDSL.

## DirectTreeBuilder / OperationsDSL

The main benefit of this approach is that it doesn't require creating a JSON request.

With DirectTreeBuilder you can specify a path and an object corresponding to that path that will act as "value" property found in JSON. Basically you bypass the parsing of JSON to objects.

```java
DirectTreeBuilder builder = DirectTree.builder();
builder.setValue("/tickets/1/title", "newTitle")
builder.setValue("/tickets/2/description", "newDescription");
JsonTree valueTree = builder.build();
```

OperationsDSL take this approach one step further where you can use AddDescriptor and RemoveDescriptor objects returned by TreeSpecificationDSL to generate full paths for you just by specifying values of path parameters. It is also typesafe so there is no way to create an invalid request using that approach.

```java
TreeSpecificationDSL root = TreeSpecificationDSL.root();
// register a handler and receive an object describing the path and the handler
UnaryAddDescriptor<Integer, String> titleChangeDescriptor = root.path().text("tickets").integer().text("title").add().string().handle(titleChangeHandler);
TreeSpecification tree = root.build();
String providedValue = "newTitle";
int ticketId = 1;
OperationDto titleChangeOperation = OperationsDSL.create(titleChangeDescriptor, ticketId, providedValue).build();
List<OperationDto> operations = new ArrayList<>();
operations.add(titleChangeOperation);
Patch patchToBeExecuted = Patch.of(operations);
```