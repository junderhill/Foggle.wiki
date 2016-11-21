In order to toggle a feature by the host name of the computer running the application you need to add the `[FoggleByHostname]` attribute to your Foggle feature class, for example:

```
[FoggleByHostname]
public class NewFeature : FoggleFeature
{
}
```

Then within your configuration file for the project you can create an app settings entry containing a pipe delimited list of host names for which the feature should be enabled. For example this might be a list of your test environment web servers.

```
<appSettings>
    <add key="Foggle.NewFeature.Hostnames" value="TestWebServer1|TestWebServer2" />
</appSettings>
```