# Dependency injection

Tomoko does not depend on any DI container. However it is quite easy to make Tomoko objects injectable. Examples below will show how to achieve this in Guice assuming there is a single patcher.

```java
public class TomokoModule extends AbstractModule {
	
	protected void configure() {

	}

	// to parse HTTP requests
	@Provides
	@Singleton
	PatchFactory providesPatchFactory() {
		return PatchFactory.instance();
		// or PatchFactory.instance(new ObjectMapper()); if custom mapper is needed
		// or PatchFactory.instance(new Gson()); in case of tomoko-gson
	}

	// to create patcher objects, used in UserPatcherFactory class defined by the developer
	@Provides
	@Singleton
	PatcherFactory providesPatcherFactory() {
		return PatcherFactory.instance();
	}

	// bind patcher
	@Provides
	@Singleton
	Patcher providesPatcher(UserPatcherFactory userPatcherFactory) {
		// this custom class uses TreeSpecificationDSL and PatcherFactory to create a patcher
		return userPatcherFactory.create();
	}

}
```

In the system there can be multiple Patcher objects or just a single one containing all valid paths and handlers. It is up to the developer to choose which approach is the best.

If multiple Patcher instances are to be injected then @Named annotation is your friend.