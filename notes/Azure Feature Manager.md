# App Configuration - Feature Management

### Feature flag types 
*What will you be using your feature flag for?*  
**Switch**: Simply flag is on or off (enable or disable feature).  
**Rollout**:  
**Experiment**: Use for A | B testing.  

### Add a feature flag
Basics
Details  
Name: ShowDiscountBanner  
Key: *.appconfig.featureflag/* [ShowDiscountBanner]  
Label: *Leave as is*  
[Next]

Telemetry  
Leav as is

Review and Create  
[Create]

### Update application 
Add packages:  
```dotnet add package Microsoft.FeatureManagement.AspNetCore```
If not already added:   
``` dotnet add package Microsoft.Azure.AppConfiguration.AspNetCore ```

Update progam.cs  
```
using Microsoft.FeatureManagement;

\\ Update to use feature flags
\\ Note. Not sure if we need to add .UseFeatureFlags explicitely as we've already loaded all keys?
builder.Configuration.AddAzureAppConfiguration(options =>
{
    options.Connect(builder.Configuration.GetConnectionString("AppConfig"))
           .Select("*") // load all keys from Azure App Configuration
           .UseFeatureFlags(); // load feature flags
});

// Add services to the container.
builder.Services.AddRazorPages();

// Add feature flag services to container
builder.Services.AddAzureAppConfiguration();
builder.Services.AddFeatureManagement();
```
Update Index.cshtml  
```
@using Microsoft.FeatureManagement
@inject IFeatureManager FeatureManager


@if(await FeatureManager.IsEnabledAsync("ShowDiscountBanner"))
{
    <p>The "ShowCourseOrders" feature is enabled.</p>
}
```

Deploy changes to web app (app service).  
We also need to enable the feature flag. Interesting. We need to re-deploy for config and feature flag settings to update in app. There must be an easier way, e.g. restart site (IIS) or app pool?
