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

You can now use wildcards (`*`) within the config list of host names. For example, you may have a cluster of test servers where the host name is similar to `COM-TESTWEB01`, `COM-TESTWEB02`, etc.. In this scenario your configuration file may look like this.

```
<appSettings>
    <add key="Foggle.NewFeature.Hostnames" value="COM-TESTWEB*" />
</appSettings>
```