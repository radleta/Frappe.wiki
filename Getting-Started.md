# Step 1: Understanding Scope

The project is currently starting a very narrow scope on it's intended audience. It's focused to get a working product live and stable as soon as possible for this niche. The below are the supported technologies:

* .NET Framework 4.0
* ASP.NET MVC 4

The bundling currently supports:

* Less
* JavaScript
* CSS

# Step 2: NuGet It

You will need the following NuGet packages installed:
```powershell
    Install-Package Frappe.Mvc4
```
This will automatically add **Frappe.MSBuild**, **Frappe.Sprites**, **Frappe** as well.

# Step 3: Define a Bundle

## Rules of the road:

* All bundles must be created under the **App_Bundles** folder at the root of your web project.
* All bundles must have the extension of **.css.bundle** or **.js.bundle**.
* All includes within a bundle must be relative physical paths to the referenced files.
* All includes within a bundle must existing within your web project.

## Steps:

1. Create a bundle by creating an file called **Site.css.bundle** within the **App_Bundles** folder
1. Add the xml contents
```xml
    <?xml version="1.0" encoding="utf-8" ?>
    <Bundle>
      <Include File="..\Content\Site.css" />
    </Bundle>
```
1. Add the bundle to your **.cshtml**
  1. For CSS bundle:
```c#
    @Html.CssBundle("~/App_Bundles/Site.css.bundle")
```
  1. For JavaScript bundle:
```c#
    @Html.JavaScriptBundle("~/App_Bundles/Site.js.bundle")
```
  1. **Note:** The **Frappe.Mvc** namespace must be in your using for your view (e.g. [example](http://stackoverflow.com/a/6023576/437934).)
1. Compile and run your app. You should now see the link element emitted to your page pointing at the Site.css file.
1. Turn on bundling by editing your Web.config file. See example below.
```xml
<configuration>
  <configSections>
    <sectionGroup name="applicationSettings" type="System.Configuration.ApplicationSettingsGroup, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089">
      <section name="Frappe.Settings" type="System.Configuration.ClientSettingsSection, System, Version=4.0.0.0, Culture=neutral, PublicKeyToken=b77a5c561934e089" requirePermission="false" />
    </sectionGroup>
  </configSections>
  <applicationSettings>
    <Frappe.Settings>
      <setting name="BundleOutput" serializeAs="String">
        <value>True</value>
      </setting>
      <setting name="CdnHostName" serializeAs="String">
        <value>www.mycdnnamegoeshere.com</value>
      </setting>
      <setting name="AbsolutePath" serializeAs="String">
        <value>False</value>
      </setting>
      <setting name="ProtocolRelativeUrl" serializeAs="String">
        <value>True</value>
      </setting>
      <setting name="ForceSecureUrl" serializeAs="String">
        <value>False</value>
      </setting>
      <setting name="CdnPathPrefix" serializeAs="String">
        <value />
      </setting>
      <setting name="CdnQueryVersion" serializeAs="String">
        <value>True</value>
      </setting>
    </Frappe.Settings>
  </applicationSettings>
</configuration>
```
1. Now compile and run your app. You should now see the link element emitted to your page pointing at the compiled bundle (e.g. **/App_Bundle/Site.min.css**.)