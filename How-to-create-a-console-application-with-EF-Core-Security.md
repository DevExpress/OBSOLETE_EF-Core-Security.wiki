This example illustrate how to create а simple console application with EF Core Security.  

The complete sample project is available at [EF-Core-Security/EFCoreSecurityDemos/EFCoreSecurityConsoleDemo](https://github.com/DevExpress/EF-Core-Security/tree/master/EFCoreSecurityDemos/EFCoreSecurityConsoleDemo)

## Prerequisites

The following prerequisites are needed to complete this tutorial: 
* MS Visual Studio 2013+ 

## Create a new project

* In Visual Studio, click File ‣ New ‣ Project... 
* Select the Templates ‣ Visual C# ‣ Windows category.
* Choose the Console Application project template.
* Ensure you are targeting .NET Framework 4.5.1 or later.
* Specify the project a name and click OK.

## Install EF Core Security
 
First, clone the [EF-Core-Security](https://github.com/DevExpress/EF-Core-Security) repository using any git client. After  cloning, add EF Core NuGet packages (Microsoft.EntityFrameworkCore, Microsoft.EntityFrameworkCore.SqlServer etc) to your project.

Note:   
Currently, you can use EF providers from our repository only. In the future updates, it will be possible to use any EF provider for data access.

## Create your model
 
Now you can define your data model - create a context and entity classes. 
* Create the DataModel folder 
* Add the context class (EFCoreDemoDbContext.cs)
* Add the entity classes (Contact.cs, Department.cs, DemoTask.cs, ContactTask.cs)

EFCoreDemoDbContext code:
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
For instance, you can use the following Contact class. 

Contact class code:
```csharp
        public class Contact : BaseSecurityEntity {
            public int Id { get; set; }
            public string Name { get; set; }
            public string Address { get; set; }
            public int DepartmentId { get; set; }
            public Department Department { get; set; }
            public List<ContactTask> ContactTasks { get; set; }
        }
```
The OnSecuredConfiguring method that is used to specify the provider and, optionally, other configuration settings. 

## Use the Data Model
 
Now you can use the data model to access data. 
* Open Program.cs 
* Add the following code.
```csharp    
        static void Main(string[] args) {
            Updater.UpdateDatabase();
            string enterResult = "";
            while(enterResult != "Exit") {
                Console.WriteLine("Choose an action: ");
                Console.WriteLine("1. LogIn");
                Console.WriteLine("2. Exit");
                switch(Console.ReadLine()) {
                    case "1":
                        Logon();
                        break;
                    case "2":
                        enterResult = "Exit";
                        break;
                    default:
                        break;
                }
            }
        }
```
Updater is a static class which used to supply the initial data to the database.  
```csharp
        public static void UpdateDatabase() {
            EFCoreDemoDbContext dbContext = new EFCoreDemoDbContext();
            CreateITDepartmentModel(dbContext);
            CreateSalesDepartmentModel(dbContext);
            CreateProductionDepartmentModel(dbContext);
            SecuritySetUp(dbContext);
            dbContext.SaveChanges();
        } 
```
The CreateITDepartmentModel, CreateSalesDepartmentModel, CreateProductionDepartmentModel methods create and add the initial data into the context.
The SecuritySetUp method configures the security rules. 
```csharp
        private static void SecuritySetUp(EFCoreDemoDbContext dbContext) {
            SecurityUser user = new SecurityUser() { Name = "John", Password = "John" };
            SecurityRole roleForUser = new SecurityRole();
            SecurityUser admin = new SecurityUser() { Name = "Admin", Password = "Admin" };
            SecurityRole roleForAdmin = new SecurityRole();

            ContactSecuritySetUp(roleForUser);
            DepartmentSecuritySetUp(roleForUser);
            TaskSecuritySetUp(roleForUser);

            UserRole userRole = new UserRole() { Role = roleForUser, User = user };
            UserRole adminRole = new UserRole() { Role = roleForAdmin, User = admin };

            dbContext.Add(userRole);
            dbContext.Add(adminRole);
        }

        private static void TaskSecuritySetUp(SecurityRole roleForUser) {
            
            // Access to the "Note" member of the "TopManagement", "Write" and "Draw" tasks will be denied
            roleForUser.AddMemberPermission<EFCoreDemoDbContext, DemoTask>(SecurityOperation.Read, 
                OperationState.Deny, "Note", (db, obj) => obj.PercentCompleted < 50);
            
            // Access to the "Hardcode" task will be denied
            roleForUser.AddObjectPermission<EFCoreDemoDbContext, DemoTask>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.ContactTasks.Any(p => p.Contact.Name == "John"));
        }

        private static void DepartmentSecuritySetUp(SecurityRole roleForUser) {
            
            // Access to the "Sales" Department will be denied
            roleForUser.AddMemberPermission<EFCoreDemoDbContext, Department>(SecurityOperation.Read, 
                OperationState.Deny, "Office", (db, obj) => obj.Title == "Sales");
            
            roleForUser.AddObjectPermission<EFCoreDemoDbContext, Department>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.Contacts.Any(c => c.Name == "Barry"));
        }

        private static void ContactSecuritySetUp(SecurityRole roleForUser) {
            
            // Access to the "Address" member of "Jack", "Barry" and "Mike" contacts will be denied
            roleForUser.AddMemberPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, "Address", (db, obj) => obj.Department != null && obj.Department.Office == "Texas");
            
            // Access to the "Zack", "Marina" and "Kate" contacts will be denied
            roleForUser.AddObjectPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.Department != null && obj.Department.Title == "Sales");
            
            // Access to the "Ezra" contact will be denied
            roleForUser.AddObjectPermission<EFCoreDemoDbContext, Contact>(SecurityOperation.Read, 
                OperationState.Deny, (db, obj) => obj.ContactTasks.Any(p => p.Task.Description == "Draw"));
        }
```
Then, defint the user authentication. You can use the Logon method of the context to authenticate the user by username and password, because EFCoreDemoDbContext is inherited from SecurityDbContextWithUsers. 
```csharp
        private static void Logon() {
            using(EFCoreDemoDbContext dbContext = new EFCoreDemoDbContext()) {
                Console.WriteLine("Username: ");
                string userName = Console.ReadLine();
                Console.WriteLine("Please enter password: ");
                string password = Console.ReadLine();
                try {
                    dbContext.Logon(userName, password);
                    ExecuteCRUDOperations(dbContext, userName);
                }
                catch(Exception exception) {
                    Console.WriteLine(exception.Message);
                }
            }
        }
```
If the user is logged in, then he/she can access to a data according with associated security permissions. The ExecuteCRUDOperations method is responsible for the data access and executing CRUD operations. 
```csharp
        private static void ExecuteCRUDOperations(EFCoreDemoDbContext dbContext, string userName) {
            string enterResult = "";
            while(enterResult != "LogOff") {
                Console.WriteLine("Choose an action:");
                Console.WriteLine(" 1. Create new data");
                Console.WriteLine(" 2. Read Data");
                Console.WriteLine(" 3. Write Data");
                Console.WriteLine(" 4. Delete Data");
                Console.WriteLine(" 5. LogOff");
                switch(Console.ReadLine()) {
                    case "1":
                        AddNewData(dbContext);
                        break;
                    case "2":
                        ReadData(dbContext);
                        break;
                    case "3":
                        WriteData(dbContext);
                        break;
                    case "4":
                        DeleteData(dbContext);
                        break;
                    case "5":
                        enterResult = "LogOff";
                        break;
                    default:
                        break;
                }
            }
        }
```
The implementations of each CRUD operation for the Contact objec are: 
    
- Create:
```csharp
        private static void AddNewData(EFCoreDemoDbContext dbContext) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Please choose what data you want to create:");
                Console.WriteLine(" 1. Create a new Contact");
                Console.WriteLine(" 2. Create a new Department");
                Console.WriteLine(" 3. Create a new Task");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        AddNewContact(dbContext);
                        break;
                    case "2":
                        AddNewDepartment(dbContext);
                        break;
                    case "3":
                        AddNewTask(dbContext);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void AddNewContact(EFCoreDemoDbContext dbContext) {
            Console.WriteLine("Enter a name:");
            Contact contact = new Contact() { Name = Console.ReadLine() };
            Console.WriteLine("Enter an address:");
            contact.Address = Console.ReadLine();
            dbContext.Contacts.Add(contact);
            dbContext.SaveChanges();
        }
```
- Read:
```csharp
        private static bool ReadData(EFCoreDemoDbContext dbContext) {
            Console.WriteLine("Please choose what data we need to watch:");
            Console.WriteLine(" 1. Contacts");
            Console.WriteLine(" 2. Departments");
            Console.WriteLine(" 3. Tasks");
            Console.WriteLine(" 4. LogOff");
            switch(Console.ReadLine()) {
                case "1":
                    Console.WriteLine("\nContacts which allow for {0}: ", dbContext.CurrentUser.Name);
                    ViewAllContacts(dbContext);
                    Console.WriteLine("Press any key to return to main menu...");
                    Console.ReadLine();
                    break;
                case "2":
                    Console.WriteLine("\nDepartments which allow for {0}: ", dbContext.CurrentUser.Name);
                    ViewAllDepartments(dbContext);
                    Console.WriteLine("Press any key to return to main menu...");
                    Console.ReadLine();
                    break;
                case "3":
                    Console.WriteLine("\nTasks which allow for {0}: ", dbContext.CurrentUser.Name);
                    ViewAllTasks(dbContext);
                    Console.WriteLine("Press any key to return to main menu...");
                    Console.ReadLine();
                    break;
                case "4":
                    return true;
                default:
                    break;
            }
            return false;
        }

        private static void ViewAllContacts(EFCoreDemoDbContext dbContext) {
            int i = 1;
            IEnumerable<Contact> contacts = dbContext.Contacts.Include(c => c.ContactTasks)
                .ThenInclude(ct => ct.Task).Include(c => c.Department);
            foreach(Contact contact in contacts) {
                if(i == 1) {
                    Console.WriteLine("Contacts:");
                }
                foreach(string blockedMember in contact.BlockedMembers) {
                    if(!(blockedMember == "Department" || blockedMember == "ContactTasks")) {
                        System.Reflection.PropertyInfo propertyInfo = contact.GetType().GetProperty(blockedMember);
                        propertyInfo.SetValue(contact, "Protected Content");
                    }
                }
                Console.WriteLine("\n{0}. Name: {1}\nAddress: {2}", i, contact.Name, contact.Address);
                if(contact.Department != null) {
                    Console.WriteLine("Department: {0}", contact.Department.Title);
                }
                else {
                    if(contact.BlockedMembers.Contains("Department")) {
                        Console.WriteLine("Department: Protected Content");
                    }
                    else {
                        Console.WriteLine("No department");
                    }
                }
                if(contact.ContactTasks != null) {
                    Console.WriteLine("Tasks:");
                    if(contact.ContactTasks.Count > 0) {
                        foreach(ContactTask contactTask in contact.ContactTasks) {
                            if(contactTask.Task != null) {
                                Console.WriteLine("   Description: {0}", contactTask.Task.Description);
                            }
                        }
                    }
                    else {
                        Console.WriteLine("   No tasks");
                    }
                }
                i++;
            }
        }
```
Note that all entities in our model are inherited from BaseSecurityEntity and expose the BlockedMembers property which contains a list of blocked members. So you can know which members are blocked and handle the program code to display protected content instead of a real values. 
 
- Write:
```csharp
        private static void WriteData(EFCoreDemoDbContext dbContext) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Choose a data you want to edit:");
                Console.WriteLine(" 1. Edit contacts");
                Console.WriteLine(" 2. Edit departments");
                Console.WriteLine(" 3. Edit tasks");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        EditContact(dbContext);
                        break;
                    case "2":
                        EditDepartment(dbContext);
                        break;
                    case "3":
                        EditTask(dbContext);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void EditContact(EFCoreDemoDbContext dbContext) {
            Console.WriteLine("Enter a name of the contact which you need to edit:");
            string name = Console.ReadLine();
            Contact contact = dbContext.Contacts.Where(c => c.Name == name).FirstOrDefault();
            if(contact != null) {
                Console.WriteLine("Enter a new name:");
                contact.Name = Console.ReadLine();
                Console.WriteLine("Enter a new address:");
                contact.Address = Console.ReadLine();
                dbContext.SaveChanges();
            }
            else {
                Console.WriteLine("Object is not found.");
            }
        }
```
- Delete:
```csharp
        private static void DeleteData(EFCoreDemoDbContext dbContext) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Choose a data you want to delete:");
                Console.WriteLine(" 1. Delete a contact");
                Console.WriteLine(" 2. Delete a department");
                Console.WriteLine(" 3. Delete a task");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        DeleteContact(dbContext);
                        break;
                    case "2":
                        DeleteDepartment(dbContext);
                        break;
                    case "3":
                        DeleteTask(dbContext);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void DeleteContact(EFCoreDemoDbContext dbContext) {
            Console.WriteLine("Enter a name of the contact which you need to delete:");
            string name = Console.ReadLine();
            Contact contact = dbContext.Contacts.Where(c => c.Name == name).FirstOrDefault();
            if(contact != null) {
                dbContext.Contacts.Remove(contact);
                dbContext.SaveChanges();
            }
            else {
                Console.WriteLine("Object is not found.");
            }
        }
 ```