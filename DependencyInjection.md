# Dependency injection

Tomoko does not depend on any DI container. However it is quite easy to make Tomoko objects injectable. Examples below will show how to achieve this in Guice.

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

	// to create patcher objects
	@Provides
	@Singleton
	PatcherFactory providesPatcherFactory() {
		return PatcherFactory.instance();
	}

	// bind patcher
	@Provides
	@Singleton
	// @Named is not needed if there is only one PATCH specification tree in the system
	@Named("userPatcher")
	Patcher providesPatcher(UserPatcherFactory userPatcherFactory) {
		return userPatcherFactory.create();
	}

}