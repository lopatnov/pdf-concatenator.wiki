Supported localization:
- en (English)
- uk (Ukrainian)

Edit PdfConcatenator.exe.config

Yo will see the settings like:

```
<?xml version="1.0" encoding="utf-8" ?>
<configuration>  
  <startup>
    <supportedRuntime version="v4.0"/>
  </startup>
  <appSettings>
    <!-- en, uk -->
    <add key="AppCulture" value="" />
  </appSettings>
</configuration>
```

Change the value of AppCulture from
` <add key="AppCulture" value="" /> `
to Ukrainian
` <add key="AppCulture" value="uk" /> `

