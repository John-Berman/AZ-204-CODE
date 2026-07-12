# Azure App Config Service

The Azure app config service allows you to store global configuration settings that can be shared among deployments, e.g. Virtual Machines and App-Services.

```
Basics:
Subscription: Azure subscription 1   
Resource group: az-web-app-free  
Location: Canada Central  
Resource name: az-web-app-free-appconfig
Pricing tier: Free

Access settings:
Authentication mode: Local

Advanced: (Leave as is)

Networking:
Access options: Automatic

Encyption: (Not supported for free tier)

Tags: (Leave as is)

[Review and Create]
```

```
Basics

Subscription: Azure subscription 1
Resource group: az-web-app-free
Resource name: az-web-app-free-appconfig
Location: Canada Central
Pricing tier: Free
Geo-replication: None
Access settings

Access keys: Disabled
Authentication mode: Local
Advanced

Soft-delete: Disabled
Purge protection: Disabled
Days to retain deleted store: 0 days
Days to retain revisions: 7 days
Networking

Access options: Automatic
Private endpoint: None
Azure Resource Manager Private Network Access: Disabled
Encryption

Customer Managed Key: Disabled

Tags
```

When I tried to add key value pairs, there was a warning message:    
```
You don't have access to the az-web-app-free-appconfig configuration store data using Microsoft Entra ID or Access Keys
```

![Fix appconfig access](/CheatSheets/images/app-configuration-permission-gotchya.png)

It takes up to 15 minutes to apply permissions (pain in the arse).  
### Create key-value pair
Click [+ Create]    
Key: Orders:BannerMessage  
Value: Welcome to Jarvis Lawn Care  
Label: *Leave as is*  
Content type: *Leave as is*  
[Apply]

### Update application to utilize config
Add pacages:  
dotnet add package Microsoft.Extentions.Configuration.AzureAppConfiguration
dotnet add package Azure.Data.AppConfiguration  
dotnet add package Microsoft.Azure.AppConfiguration.AspNetCore *(This was missing and causing a compile time error.)*  

Update program.cs
```
builder.Configuration.AddAzureAppConfiguration(options =>
{
    options.Connect(builder.Configuration.GetConnectionString("AppConfig"))
           .Select("*"); // load all keys from Azure App Configuration
});
```

Update Index.cshtml.cs
```
// This property will hold the banner message retrieved from Azure App Configuration
public string? BannerMessage { get; private set; } = string.Empty;

// This property will hold the connection string retrieved from Azure App Configuration
private readonly IConfiguration _configuration;

// This constructor receives the IConfiguration instance via dependency injection
public IndexModel(IConfiguration configuration)
{
    _configuration = configuration;
}
```
Update Index.cshtml.cs OnGetAsync()
```
BannerMessage = _configuration["Orders:BannerMessage"];
```
Add to top of  Index.cshtml
```
@if (!string.IsNullOrEmpty(Model.BannerMessage))
{
    <p>@Model.BannerMessage</p>
}
```

---  

**Now it gets complicated...**  
You need to go the app config instance. Got Enviroment variables. You may need to enable Access Keys.  
Go to **Read-only keys** tab.  
Find **Connection string**  
Copy the connection string. We will need this to setup the configuration.  

Go to the app registraion (az-204-test-app), Settings, Environment variables, Connection strings.  
Click [+ Add]  
Name: AppConfig *(This must be the same as the name in program.cs)*  
Value: *Past in the connection string*  
Type: Custom  
[Apply] 

Missing this step caused a 500 error in the deployed application.  

---










