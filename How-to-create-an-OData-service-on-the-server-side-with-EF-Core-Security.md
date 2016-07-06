This tutorial demonstrates how to create an OData v4 Endpoint with EF Core Security Using Web Api 2.2.

The complete sample project is available at [EF-Core-Security/EFCoreSecurityDemos/EFCoreSecurityODataService](https://github.com/DevExpress/EF-Core-Security/tree/master/EFCoreSecurityDemos/EFCoreSecurityODataService).

## Prerequisites.

The following prerequisites are needed to follow this tutorial: 
- MS Visual Studio 2015 
- Web Api 2.2 
- OData v4 
- .Net 4.5

## Create a new project.

In Visual Studio, select File > New > Project. Expand Installed > Templates > Visual C# > Web, and select the ASP.NET Web Application template. 

![](http://media-www-asp.azureedge.net/media/4929282/odata01.png)

In the New Project dialog, select the Empty template. In the "Add folders and core references..." pane, select "Web API". Click OK.

![](http://media-www-asp.azureedge.net/media/4929288/odata02.png)

## Install the OData Packages. 
 
In the Tools menu, click NuGet Package Manager > Package Manager Console. In the Package Manager Console window, execute the following command to install the latest OData NuGet packages: 

<Install-Package Microsoft.AspNet.Odata> 

## Install EF Core Security
 
First, clone the [EF-Core-Security](https://github.com/DevExpress/EF-Core-Security) repository using any git client. After  cloning, add EF Core NuGet packages (Microsoft.EntityFrameworkCore, Microsoft.EntityFrameworkCore.SqlServer etc) to your project.

Note:   
Currently, you can use EF providers from our repository only. In the future updates, it will be possible to use any EF provider for data access.

## Add a Model Classes. 
 
Now you can define your data model - create a context and entity classes. 
- Add the context class (EFCoreDemoDbContext.cs) 
- Add entity classes (Contact.cs, Department.cs, DemoTask.cs, ContactTask.cs)
```csharp
        public class EFCoreDemoDbContext : SecurityDbContextWithUsers  {
            public DbSet<Contact> Contacts { get; set; }
            public DbSet<Department> Departments { get; set; }
            public DbSet<DemoTask> Tasks { get; set; }
            public DbSet<ContactTask> ContactTasks { get; set; }
            protected override void OnSecuredConfiguring(DbContextOptionsBuilder optionsBuilder) {
                base.OnSecuredConfiguring(optionsBuilder);
                optionsBuilder.UseInMemoryDatabase();
            }
            protected override void OnModelCreating(ModelBuilder modelBuilder) {
                base.OnModelCreating(modelBuilder);
                modelBuilder.Entity<Contact>().HasOne(p => p.Department).WithMany(p => p.Contacts).
                    HasForeignKey(p => p.DepartmentId);
                modelBuilder.Entity<Contact>().HasMany(p => p.ContactTasks).WithOne(p => p.Contact).
                    HasForeignKey(p => p.ContactId);
                modelBuilder.Entity<DemoTask>().HasMany(p => p.ContactTasks).WithOne(p => p.Task).
                    HasForeignKey(p => p.TaskId);
            }
        }
```
The OnSecuredConfiguring method is used to specify the provider and, optionally, other configuration settings. 

## Configure the OData Endpoint

Open the file App_Start/WebApiConfig.cs. Add the following code to the Register method: 
```csharp
        public static class WebApiConfig {
            public static void Register(HttpConfiguration config) {
                config.MapODataServiceRoute(
                    routeName: "ODataRoute",
                    routePrefix: null,
                    model: GetEdmModel());
            }
            private static IEdmModel GetEdmModel() {
                ODataConventionModelBuilder builder = new ODataConventionModelBuilder();
                builder.EntitySet<Contact>("Contacts");
                builder.EntitySet<DemoTask>("Tasks");
                builder.EntitySet<ContactTask>("ContactTasks");
                builder.EntitySet<Department>("Departments");

                foreach(var type in builder.StructuralTypes) {
                    if(typeof(ISecurityEntity).IsAssignableFrom(type.ClrType)) {
                        type.AddCollectionProperty(typeof(ISecurityEntity).GetProperty("BlockedMembers"));
                    }
                }

                IEdmModel edmModel = builder.GetEdmModel();
                return edmModel;
            }
        }
```
This code does the following: 
- Creates an Entity Data Model (EDM). 
- Adds a route.

An EDM is an abstract model of the data. The EDM is used to create the service metadata document. The ODataConventionModelBuilderclass creates an EDM  using default naming conventions. This approach requires less code. If you need more control over the EDM, you can use the ODataModelBuilder class to create the EDM by adding properties, keys, and navigation properties manually. 

The route tells Web API how to route HTTP requests to the endpoint. Call the MapODataServiceRoute extension method to create an OData v4 route. 

If your application has multiple OData endpoints, create a separate route for each of them. Specify a unique name and prefix for each route.

## Add the OData Controller. 
 
A controller is a class that handles HTTP requests. You create a separate controller for each entity set in your OData service. In this tutorial, you will create one controller, for the Contact entity. 

In the Solution Explorer, right-click the Controllers folder and select Add > Class. Add the ContactsController class. 

Replace the default code with the following.
```csharp
        public class ContactsController : ODataController {
            EFCoreDemoDbContext contactContext = new EFCoreDemoDbContext();
            private bool ContactExists(int key) {
                return contactContext.Contacts.Any(p => p.Id == key);
            }
            protected override void Dispose(bool disposing) {
                contactContext.Dispose();
                base.Dispose(disposing);
            }
        }
```
The controller uses the EFCoreDemoDbContext class to access the database using EF. Notice that the controller overrides the Dispose method to dispose of the EFCoreDemoDbContext. 

This is the starting point for the controller. Next, we'll add methods for all of the CRUD operations.

## Querying the Entity Set.

Add the following methods to ContactsController.
```csharp
        [EnableQuery]
        public IQueryable<Contact> Get() {
            IQueryable<Contact> result = contactContext.Contacts
                .Include(c => c.Department)
                .Include(c => c.ContactTasks)
                .ThenInclude(ct => ct.Task);
            return result;
        }
        [EnableQuery]
        public IQueryable<Contact> Get([FromODataUri] int key) {
            IQueryable<Contact> result = contactContext.Contacts
                .Where(p => p.Id == key)
                .Include(p => p.Department)
                .Include(c => c.ContactTasks)
                .ThenInclude(ct => ct.Task);
            return result;
        }
```
The parameterless overload of the Get method returns the entire Products collection. The Get method with a key parameter gets a product by its key (the Id property). 

The [EnableQuery] attribute enables clients to modify the query, by using query options such as $filter, $sort, and $page.

## Adding an Entity to the Entity Set.

To enable clients to add a new product to the database, add the following method to ContactController. 
```csharp
        public async Task<IHttpActionResult> Post(Contact contact) {
            if(!ModelState.IsValid) {
                return BadRequest(ModelState);
            }
            contactContext.Contacts.Add(contact);
            await contactContext.SaveChangesAsync();
            return Created(contact);
        }
```
## Updating an Entity.

OData supports two different semantics for updating an entity: PATCH and PUT. 
- PATCH performs a partial update. The client specifies just the properties to update. 
- PUT replaces the entire entity. 
The disadvantage of PUT is that the client must send values for all of the properties in the entity, including values that are not changing. 

In any case, here is the code for both PATCH and PUT methods:
```csharp
        public async Task<IHttpActionResult> Patch([FromODataUri] int key, Delta<Contact> contact) {
            if(!ModelState.IsValid) {
                return BadRequest(ModelState);
            }
            var entity = await contactContext.Contacts.FirstOrDefaultAsync(p => p.Id == key);
            if(entity == null) {
                return NotFound();
            }
            contact.Patch(entity);
            try {
                await contactContext.SaveChangesAsync();
            }
            catch(DbUpdateConcurrencyException) {
                if(!ContactExists(key)) {
                    return NotFound();
                }
                else {
                    throw;
                }
            }
            return Updated(contact);
        }
        public async Task<IHttpActionResult> Put([FromODataUri] int key, Contact contact) {
            if(!ModelState.IsValid) {
                return BadRequest(ModelState);
            }
            if(key != contact.Id) {
                return BadRequest();
            }
            contactContext.Entry(contact).State = EntityState.Modified;
            try {
                await contactContext.SaveChangesAsync();
            }
            catch(DbUpdateConcurrencyException) {
                if(!ContactExists(key)) {
                    return NotFound();
                }
                else {
                    throw;
                }
            }
            return Updated(contact);
        }
```
In the case of PATCH, the controller uses the Delta<T> type to track the changes.

## Deleting an Entity. 
 
To enable clients to delete a product from the database, add the following method to ContactsController.
```csharp
        public async Task<IHttpActionResult> Delete([FromODataUri] int key) {
            var contact = await contactContext.Contacts.FirstOrDefaultAsync(p => p.Id == key);
            if(contact == null) {
                return NotFound();
            }
            contactContext.Contacts.Remove(contact);
            await contactContext.SaveChangesAsync();
            return StatusCode(HttpStatusCode.NoContent);
        }
```
## Securing OData Services using Basic Authentication with Custom Credentials

If the username and password provided by the client are authenticated on the server side by querying a database, implement a custom HTTP module and register it for using by the IIS application.

## Creating a Custom HTTP Module for Basic Authentication

A Custom HTTP Module is used to pull out the username and password from the request headers. You can then perform whatever validation you need in order to authenticate these credentials. Typically, you define the class that performs the actual username/password authentication separately from the module which acquires the values, referred to as an authentication provider.  

Add a new class (BasicAuthModule.cs). An HTTP module is defined by implementing the IHttpModule interface which declares two methods: Init and Dispose. Within the Init method, subscribe to the AuthenticateRequest event. 
```csharp
        public class BasicAuthModule : IHttpModule {
            public void Init(HttpApplication app) {
                app.AuthenticateRequest += new EventHandler(app_AuthenticateRequest);
            }
            private void app_AuthenticateRequest(object sender, EventArgs args) {
                WebApiApplication app = (WebApiApplication)sender;
                if(!app.Request.Headers.AllKeys.Contains("Authorization")) {
                    CreateNotAuthorizedResponse(app, 401, 1,
                        "Please provide Authorization headers with your request.");
                    app.CompleteRequest();
                }
                else if(!BasicAuthProvider.Authenticate(app)) {
                    CreateNotAuthorizedResponse(app, 401, 3, "Logon failed.");
                    app.CompleteRequest();
                }
            }
            private static void CreateNotAuthorizedResponse(HttpApplication app, int code, int subCode, 
                string description) {
                HttpResponse response = app.Context.Response;
                response.StatusCode = code;
                response.SubStatusCode = subCode;
                response.StatusDescription = description;
                response.AppendHeader("WWW-Authenticate", "Basic");
            }
            public void Dispose() { }
        }
```
In the event handler, implement the required authentication logic. Ensure that an Authorization header was provided (send an HTTP error response again if it is not) and finally perform the actual validation of the username and password using your authentication provider.  

Note that a specific error response is created with standard HTTP error codes: 
- A 401.1 error is sent to challenge the client and prompt it to provide the required Authorization headers. 
- A 401.3 error is also sent when the username/password is not valid or a user not allowed to access the service. 

## Building a Custom Authentication Provider

In the code snippets above, a custom BasicAuthProvider provider is created. Its constructor takes the WebApiApplication object, so it has access to the headers. Also, WebApiApplication implements the ISecurityApplication interface which allows to store the user data to provide an access to user in controllers. At the higher level, the provider needs to extract the Authorization header, decode the value and split it into username and password strings and then actually authenticate the user.

To create an authentication provider such as this, a new class is added to the project and methods required for the authentication support are implemented. In this example,a single public static Authenticate  method is exposed for the HTTP module.

The first step is to acquire the value of the Authorization header, and then it is used for authentication. When authentication succeeds, the CurrentUser of the WebApiApplication is set. So, the user can be accessed from controllers.
```csharp
        public static bool Authenticate(WebApiApplication app) {
            HttpContext context = app.Context;
            string authHeader = context.Request.Headers["Authorization"];
            ISecurityUser user;
            if(TryGetPrincipal(authHeader, out user)) {
                app.CurrentUser = user;
                return true;
            }
            return false;
        }
```
Next, attempt to parse the header and authenticate the user. An authenticated user is wrepped to the ISecurityUser object.
```csharp
        private static bool TryGetPrincipal(string authHeader, out ISecurityUser user) {
            string userName;
            string password;
            if(TryParseAuthorizationHeader(authHeader, out userName, out password)) {
                return TryAuthenticate(userName, password, out user);
            }
            user = null;
            return false;
        }
```
To actually parse the authorization header string, get the Base64 encoded portion of it (the value looks like "Basic+YWRtaW46ZnNkYQ"), decode it and then split it into a username string and password string. These three steps are demonstrated below:
```csharp
        private static bool TryParseAuthorizationHeader(string authHeader, out string user, out string password) {
            user = "";
            password = "";
            if(string.IsNullOrEmpty(authHeader) || !authHeader.StartsWith("Basic")) {
                return false;
            }
            string base64EncodedCreds = authHeader.Substring(6);
            string[] creds = Encoding.ASCII.GetString(Convert.FromBase64String(base64EncodedCreds)).Split(new char[] 
                { ':' });
            if(creds.Length != 2 || string.IsNullOrEmpty(creds[0]) || string.IsNullOrEmpty(creds[1])) {
                return false;
            }
            user = creds[0];
            password = creds[1];
            return true;
        }
```
With the username and password, you can perform validation required for proper authentication. EFCoreDemoDbContext exposes the GetUserByCredentials method which gets the ISecurityUser object. If a user with the same name and password is found, the method indicates that the authentication is successful and returns the user. If the user was not found, the method returns false, causing the authentication error.
```csharp
        private static bool TryAuthenticate(string userName, string password, out ISecurityUser securityUser) {
            EFCoreDemoDbContext dbContext = new EFCoreDemoDbContext();
            ISecurityUser user = dbContext.GetUserByCredentials(userName, password);
            if(user != null) {
                securityUser = user;
                return true;
            }
            else {
                securityUser = null;
                return false;
            }
        }
```
## Registering the Module

The final step before being able to leverage the custom HTTP module is to add an entry in the Web.config file that tells the web server to use the module in the request processing pipeline leading to the OData Service.  Add the following line to the system.webServer\modules node:
```csharp
        public static class WebApiConfig
        {
            public static void Register(HttpConfiguration config)
            {
                config.MapODataServiceRoute(
                    routeName: "ODataRoute",
                    routePrefix: null,
                    model: GetEdmModel());
            }
            private static IEdmModel GetEdmModel() {
                ODataConventionModelBuilder builder = new ODataConventionModelBuilder();
                builder.EntitySet<Contact>("Contacts");
                builder.EntitySet<DemoTask>("Tasks");
                builder.EntitySet<ContactTask>("ContactTasks");
                builder.EntitySet<Department>("Departments");
 
                foreach(var type in builder.StructuralTypes) {
                    if(typeof(ISecurityEntity).IsAssignableFrom(type.ClrType)) {
                        type.AddCollectionProperty(typeof(ISecurityEntity).GetProperty("BlockedMembers"));
                    }
                }

                IEdmModel edmModel = builder.GetEdmModel();
                return edmModel;
            }
        }
```
## Access the user in the controllers

When a request arrives to the controller, there must be the user authentication in the context of the current controller before calling an appropriate method. Use the user instance from application.CurrentUser, which was initialized earlier, and the Logon method of the context, which takes the ISecurityUser user as parameter. 

Add the following code to the controller constructor:
```csharp
        public ContactsController() {
            ISecurityApplication application = HttpContext.Current.ApplicationInstance as ISecurityApplication;
            if(application != null) {
                ISecurityUser user = application.CurrentUser;
                if(user != null) {
                    contactContext.Logon(user);
                }
            }
        }
```
## Set the initial data and security rules

Create the initial data, call the UpdateDatabase method of the Updater static class, where happens the data initialization. 
```csharp
        protected void Application_Start()
        {
            GlobalConfiguration.Configure(WebApiConfig.Register);
            Updater.UpdateDatabase();
        }

        public static class Updater {
            public static void UpdateDatabase() {
                EFCoreDemoDbContext dbContext = new EFCoreDemoDbContext();
                CreateITDepartmentModel(dbContext);
                CreateSalesDepartmentModel(dbContext);
                CreateProductionDepartmentModel(dbContext);
                SecuritySetUp(dbContext);
                dbContext.SaveChanges();
           }
```
The CreateITDepartmentModel method supplies the initial data of the data model for each department.
```csharp
        private static void CreateITDepartmentModel(EFCoreDemoDbContext dbContext) {
            Department itDepartment = new Department() {
                Title = "IT",
                Office = "SiliconValley"
            };
            DemoTask itTask = new DemoTask() {
                Description = "HardCode",
                Note = "This must be perfect code",
                StartDate = new DateTime(2016, 01, 23),
                DateCompleted = new DateTime(2016, 06, 13),
                PercentCompleted = 52
            };
            DemoTask writeTask = new DemoTask() {
                Description = "Write",
                Note = "Write docs",
                StartDate = new DateTime(2015, 09, 14),
                DateCompleted = new DateTime(2018, 07, 18),
                PercentCompleted = 25
            };
            DemoTask designTask = new DemoTask() {
                Description = "Draw",
                Note = "Draw pictures like Picasso",
                StartDate = new DateTime(2016, 04, 03),
                DateCompleted = new DateTime(2020, 11, 04),
                PercentCompleted = 3
            };
            Contact developer = new Contact() {
                Name = "John",
                Address = "Boston"
            };
            Contact writer = new Contact() {
                Name = "Kevin",
                Address = "California",
                Department = itDepartment
            };
            Contact designer = new Contact() {
                Name = "Ezra",
                Address = "San Francisko",
                Department = itDepartment
            };
            ContactTask itContactTask = new ContactTask() {
                Contact = developer,
                Task = itTask
            };
            ContactTask writeContactTask = new ContactTask() {
                Contact = writer,
                Task = writeTask
            };
            ContactTask designContactTask = new ContactTask() {
                Contact = designer,
                Task = designTask
            };
            dbContext.ContactTasks.Add(itContactTask);
            dbContext.ContactTasks.Add(designContactTask);
            dbContext.ContactTasks.Add(writeContactTask);
            dbContext.Tasks.Add(itTask);
            dbContext.Tasks.Add(writeTask);
            dbContext.Tasks.Add(designTask);
            dbContext.Contacts.Add(designer);
            dbContext.Contacts.Add(writer);
            dbContext.Contacts.Add(developer);
            dbContext.Departments.Add(itDepartment);
        }
```
The SecuritySetUp method supplies the initial data of the security system. The method creates two users(administrator and simple user) with two roles, and add some security rules inside the methods, such as ContactSecuritySetUp, for each entity type.
```csharp
        private static void ContactSecuritySetUp(SecurityRole roleForUser) {
            roleForUser.AddMemberPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, "Address", (db, obj) => obj.Department != null && obj.Department.Office == "Texas");

            roleForUser.AddObjectPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.Department != null && obj.Department.Title == "Sales");

            roleForUser.AddObjectPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.ContactTasks.Any(p => p.Task.Description == "Draw"));
        }
```