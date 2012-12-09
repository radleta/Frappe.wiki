# Step 1: Understanding Scope

The project is currently starting a very narrow scope on it's intended audience. It's focused to get a working product live and stable as soon as possible for this niche. The below are the supported technologies:

* .NET Framework 4.5
* ASP.NET MVC 4

The bundling currently supports:

* Less
* JavaScript
* CSS

# Step 2: NuGet It

You will need the following NuGet packages installed:

`
    Install-Package Frappe.Mvc4
`

This will automatically add **Frappe.MSBuild** as well.

# Step 3: Define a Bundle

## Rules of the road:

* All bundles must be created under the **App_Bundles** folder at the root of your web project.
* All bundles must have the extension of **.css.bundle** or **.js.bundle**.
* All includes within a bundle must be relative physical paths to the referenced files.
* All includes within a bundle must existing within your web project.

## Steps:

1. Create a bundle by creating an file called **Example.css.bundle** within the **App_Bundles** folder
2. Add the xml contents 

`
    <?xml version="1.0" encoding="utf-8" ?>
    <Bundle>
      <Include File="..\Content\Site.css" />
    </Bundle>
`

