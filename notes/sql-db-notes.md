Server admin name: db-admin
Password: sqlDb101!@

Configure database
Select service tier
Choose the cheapest plan (Basic)

Networking
-----------
Connectivity method: Public endpoint

Allow Azure services and resources to access this server: Yes
# Allows web apps to connect to the DB

Add current client IP address: Yes
# this allows the ip address of your computer to connect to the db.


use appdb
GO

create table dbo.CourseOrders
(
    OrderId Int IDENTITY(1,1) PRIMARY KEY,
    CustomerName NVARCHAR(100) Not Null,
    CustomerEmail NVARCHAR(100) Not Null,
    CourseName NVARCHAR(100) Not Null,
    Amount DECIMAL(10,2) Not Null,
    OrderDateUtc DATETIME2(0) NOT NULL DEFAULT (SYSUTCDATETIME())
);

-- I mis-spelled Amount
--EXEC sp_rename 'CourseOrders.Amoount', 'Amount', 'COLUMN';

use appdb
GO

Insert into dbo.CourseOrders(CustomerName, CustomerEmail, CourseName, Amoount)
VALUES

( 'Customer 001', 'customer1@mail.com','Az-204: Developer', 49.00 ),
( 'Customer 002', 'customer2@mail.com','Az-204: Admin', 39.00 ),
( 'Customer 003', 'customer3@mail.com','Az-204: Architect', 59.00 ),
( 'Customer 004', 'customer4@mail.com','Az-204: AI', 69.00 ),
( 'Customer 005', 'customer5@mail.com','Az-204: Fundamentals', 39.00 )


In Razor project
Create Model
namespace WebApplication1
{
    public class CourseOrder
    {
        public int OrderId { get; set; }

        public string CustomerName { get; set; } = string.Empty;

        public string CustomerEmail { get; set; } = string.Empty;

        public string CourseName { get; set; } = string.Empty;

        public decimal Amount { get; set; }

        public DateTime OrderDateUtc { get; set; }
    }
}

In terminal, add Microsoft.Data.SqlClient
PS C:\Users\johnb\learning\az-204\applications\simple-app\WebApplication1> dotnet add package Microsoft.Data.SqlClient

In Index.cshtml.cs

using Microsoft.AspNetCore.Mvc;
using Microsoft.AspNetCore.Mvc.RazorPages;
using Microsoft.Extensions.Configuration;
using Microsoft.Data.SqlClient;    
using WebApplication1;   

namespace WebApplication1.Pages;

public class IndexModel : PageModel
{
    private readonly IConfiguration _configuration;

    public IndexModel(IConfiguration configuration)
    {
        _configuration = configuration;
    }

    public List<CourseOrder> CourseOrders { get; set; } = new List<CourseOrder>();


    public async Task OnGetAsync()
    {
        // Load course orders from configuration
        var courseOrdersSection = _configuration.GetSection("CourseOrders");

        string? connectionString = "";
        
        using var conn = new SqlConnection(connectionString);
        await conn.OpenAsync();

        string query = @"SELECT OrderId, CustomerName, CustomerEmail, CourseName, Amount, OrderDateUtc 
                        FROM CourseOrders
                        ORDER BY OrderDateUtc DESC";

        using var command = new SqlCommand(query, conn);
        using var reader = await command.ExecuteReaderAsync();

        while (await reader.ReadAsync())
        {
            CourseOrders.Add(new CourseOrder
            {
                OrderId = reader.GetInt32(0),
                CustomerName = reader.GetString(1),
                CustomerEmail = reader.GetString(2),
                CourseName = reader.GetString(3),
                Amount = reader.GetDecimal(4),
                OrderDateUtc = reader.GetDateTime(5)
            });
        }


    }

}


My IP Address: 70.24.136.39

Terminal commands
dotnet add package Microsoft.Data.SqlClient
dotnet build
dotnet run
ctrl + c # end/stop application running


## Creating a Staging DB for new Slot

Create the DB table
```
create table dbo.CourseOrders
(
    OrderId Int IDENTITY(1,1) PRIMARY KEY,
    CustomerName NVARCHAR(100) Not Null,
    CustomerEmail NVARCHAR(100) Not Null,
    CourseName NVARCHAR(100) Not Null,
    Amount DECIMAL(10,2) Not Null,
    OrderDateUtc DATETIME2(0) NOT NULL DEFAULT (SYSUTCDATETIME())
);
Go

Insert into dbo.CourseOrders(CustomerName, CustomerEmail, CourseName, Amount)
VALUES
( 'Customer 001', 'customer1@mail.com','Az-204: Developer', 49.00 ),
( 'Customer 002', 'customer2@mail.com','Az-204: Admin', 39.00 ),
( 'Customer 003', 'customer3@mail.com','Az-204: Architect', 59.00 ),
( 'Customer 004', 'customer4@mail.com','Az-204: AI', 69.00 ),
( 'Customer 005', 'customer5@mail.com','Az-204: Fundamentals', 39.00 )
Go

Select *
From dbo.CourseOrders
order  by OrderId desc
```

### Update Table
```
Alter Table dbo.CourseOrders Add Notes Nvarchar(200) Null;

--Add new data
Insert into dbo.CourseOrders(CustomerName, CustomerEmail, CourseName, Amount, Notes)
VALUES
( 'Customer 006', 'customer1@mail.com','Az-204: Developer Associate', 49.00, 'Expires 31st July' ),
( 'Customer 007', 'customer2@mail.com','Az-204: Admin Associate', 39.00, 'No expiry' ),
( 'Customer 008', 'customer3@mail.com','Az-204: Architect Associate', 59.00, 'End goal' )
```
### Add slot to app service
Go to web app (App-service).
Left menu select:  
    Deployment slots

Click [Add]  
*Deployment slots are only supported on S tier +*

Go to parent App service
Go to environment variables
Select connection strings  
Set: Deployment slot setting [&#x2714;]  
Click [Apply] -> [Confirm]  
*This ensures the connection string is specific to this deployment slot and not cloned to other slots.*

Complete form
Name: staging  
Clone settiings from: *Select parent app as clone*

Go to new slot. Change the Environment Variable connection string  

```Server=tcp:sql-az-204-test.database.windows.net,1433;Initial Catalog=appdb;Persist Security Info=False;User ID=db-admin;Password=sqlDb101!@;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;```

Change to Initial Catalog to staging Db: 

```Server=tcp:sql-az-204-test.database.windows.net,1433;Initial Catalog=appdb-staging;Persist Security Info=False;User ID=db-admin;Password=sqlDb101!@;MultipleActiveResultSets=False;Encrypt=True;TrustServerCertificate=False;Connection Timeout=30;```

Go to VS Code and deploy to slot
![Create VM screen 1](/CheatSheets/images/VsCode-deploy-to-slot.png)

Now we can navigate to the staging slot to see the new deployment.  

## Swapping Slots (Promoting to Production)
Go to either slot (App-service)  
Click [&#8644; Swap]
![Perform  swap](/CheatSheets/images/Slots-perform-swap.png)  

Once complete, we will have the Staging version running in our production environment and the (previous) Production version running in the Staging environment. Quitle litterally we have swapped the contect of each slot.

But.. This may error if we haven't promoted our DB changes (if any) to the production DB. It will (of course) depend on the type of DB changes. We won't necessarily see an error. But any changes must be promoted to ensure completeness and no defects are introduced.

This requires a manual SQL update to the production DB. **However, there may be a better way to promote Db changes in Azure?**

In this instance we need to go to the production DB [sql-az-204-test/appdb] and apply the update.

```Alter Table dbo.CourseOrders Add Notes Nvarchar(200) Null;```



























