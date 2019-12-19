This how-to explains step by step how to define extension points.

# Define extension point

Create an extension point in through the *Extension Points* tab of the plugin.xml editor view.

![](https://cloud.githubusercontent.com/assets/11671748/11444725/164516e4-951e-11e5-9fc2-835e7ab84b6e.png)

Edit the Extension Point schema.

![](https://cloud.githubusercontent.com/assets/11671748/11444745/3dd4c182-951e-11e5-8b68-7e7207b98a9e.png)


Edit the Extension Point schema definition.

1. Create an element type ("item" in the example).

2. Create a sequence at the "extension" element, holding your element type (drag it to the sequence).

![](https://cloud.githubusercontent.com/assets/11671748/11444748/42cbc9a6-951e-11e5-9db2-bb5a74b5d301.png)



# Integrate Extensions
After having the Extension Point defined you need to integrate its Extensions by querying the platform.

Add a plugin dependency to:
``org.eclipse.core.runtime``

1.Obtain a reference to the Extension Registry (``org.eclipse.core.runtime.Platform``):

``IExtensionRegistry extRegistry = Platform.getExtensionRegistry();``

2.Obtain the relevant Extension Point using its unique id:

``IExtensionPoint extensionPoint = extRegistry.getExtensionPoint("pa.iscde.test.textext");``

3.Obtain the extensions relative to that Extension Point, and process their data in order to integrate with the base functionality:

```
IExtension[] extensions = extensionPoint.getExtensions();
for(IExtension e : extensions) {
	IConfigurationElement[] confElements = e.getConfigurationElements();
	for(IConfigurationElement c : confElements) {
		String s = c.getAttribute("name");
		try {
			Object o = c.createExecutableExtension("class");
		} catch (CoreException e1) {
			// TODO Auto-generated catch block
			e1.printStackTrace();
		}
	}
}

```

# Write a test Extension

In order to test your Extension Point, write an Extension in a separate plugin (although a plugin may contain Extensions to its Extension points). 

1.Add a dependency to the plugin that holds the Extension Point

2.Define an extension to the Extension Point

