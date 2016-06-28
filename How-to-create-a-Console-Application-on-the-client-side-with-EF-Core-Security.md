In the previous [tutorial](https://github.com/DevExpress/EF-Core-Security/wiki/How-to-create-an-OData-service-on-the-server-side-with-EF-Core-Security), you created a basic OData service that supports CRUD operations. Now let's create a client for the service.

## Prerequisites

The following prerequisites are needed to complete this walkthrough: 
- MS Visual Studio 2015 
- An OData service, created in previous tutorial

## Create a new project

Start a new instance of Visual Studio and create a new console application project. In the New Project dialog, select Installed > Templates >Visual C# > Windows Desktop, and select the Console Application template. Name the project "EFCoreSecurityODataConsoleClient"

![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=6Tu6aHIGXsbhk1HVd%2b2alC75kTJaQULSms%2brZS1nEUY%3d&docid=18d405c3df08047cb8c4be3096e364047)

## Install the OData Client Code Generator

From the Tools menu, select Extensions and Updates. Select Online > Visual Studio Gallery. In the search box, search for "OData Client Code Generator". Click Download to install the VSIX. You might be prompted to restart Visual Studio.

![](http://media-www-asp.azureedge.net/media/4929312/odata07.png)

## Run the OData Service Locally

Run the EFCoreSecurityODataService project from Visual Studio. By default, Visual Studio launches a browser to the application root. Note the URI; you will need this in the next step. Leave the application running.

![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=js65y05oO13hDU7u7LP43o1%2bIb9NpEyGEEVzU0AAGM0%3d&docid=12ec048bde78043f896ee22c31301a12f)

## Generate the Service Proxy

The service proxy is a .NET class that defines methods for accessing the OData service. The proxy translates method calls into HTTP requests. You will create the proxy class by running a T4 template. 

Right-click the project. Select Add > New Item.

![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=B4P3fgOsxbP3t2%2bAGxDvcsxzlChurFXBLm6svMX9UtE%3d&docid=18fa0f5418b784edcaa067ced97affa0c)

In the Add New Item dialog, select Visual C# Items > Code > OData Client. Name the template "ProductClient.tt". Click Add and click through the security warning.

![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=24I9kWp9QgEDfseMg%2bRMA4P17cxeSCfITtqy4LNKO3o%3d&docid=129acd51e41f444e596e9b9316d18ab9e)

At this point, you’ll get an error, which you can ignore. Visual Studio automatically runs the template, but the template needs some configuration settings first. 

Open the file ContactClient.tt. In the Configuration static class, paste in the URI from the EFCoreSecurityODataService project. For example: 
```csharp
        public const string MetadataDocumentUri = http://localhost:54342/;
```
![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=NCIgiLrxgmPZiSgk%2bkjKzU8hX70yWJV7o%2bvqXP1x9qU%3d&docid=1255db8d032114171879b7aba76e1a994)

Run the template again. In Solution Explorer, right click the ContactClient.tt file and select Run Custom Tool. 

The template creates a code file named ContactClient.cs that defines the proxy. As you develop your app, if you change the OData endpoint, run the template again to update the proxy.

![](https://devexpress-my.sharepoint.com/personal/anton_shabunin_devexpress_com/_layouts/15/guestaccess.aspx?guestaccesstoken=4aet6rSPz97IbUrVz%2bwT49uSb1GBpLDSmJkY9dSeINs%3d&docid=157e4f85bb03e4e3fb07cd3adaa267b7c)

If in this stage the errors appear again then just copy a code from the [ContactClient.cs file] (https://github.com/DevExpress/EF-Core-Security/blob/master/EFCoreSecurityDemos/EFCoreSecurityODataConsoleClient/EFCoreSecurityODataConsoleClient/ContactClient.cs). 

## Use the Service Proxy to Call the OData Service

Now, we get a proxy in the Main method of the Program.cs file for further usage. In the Uri we also specify the uri from the EFCoreSecurityODataService project.
```csharp
        static void Main(string[] args) {
            Uri serviceUri = new Uri("http://localhost:54342/");
            Container container = new Container(serviceUri);
            container.MergeOption = MergeOption.OverwriteChanges;
            string enterResult = "";
            while(enterResult != "Exit") {
                Console.WriteLine("Choose an action: ");
                Console.WriteLine("1. LogIn");
                Console.WriteLine("2. Exit");
                switch(Console.ReadLine()) {
                    case "1":
                        Logon(container);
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
Next, In the Logon method we create the NetworkCredentials to send to the server inside the HTTP header of the request. Also we handle possible errors, received in server answers, such as the incorrect user credentials and an attempt of the entry without providing of the credentials.
```csharp
        private static void Logon(Container container) {
            Console.WriteLine("Username: ");
            string userName = Console.ReadLine();
            Console.WriteLine("Please enter password: ");
            string password = Console.ReadLine();
            container.Credentials = new NetworkCredential(userName, password);
            try {
                ExecuteCRUDOperations(container, userName);
            }
            catch(DataServiceQueryException exception) {
                if(exception.Response.StatusCode == 401 && exception.InnerException.Message.Contains("401.3 - 
                    Logon failed")) {
                    Console.WriteLine("Logon failed.");
                }
                if(exception.Response.StatusCode == 401 && exception.InnerException.Message.Contains("401.1 - 
                    Please provide Authorization headers with your request")) {
                    Console.WriteLine("Please provide Authorization headers with your request");
                }
            }
        }
```
If the user has logged in, then he can access to a data according with his security permissions. ExecuteCRUDOperations method is responsible for the data access and executing CRUD operations on the data. 
```csharp
        private static void ExecuteCRUDOperations(Container container, string userName) {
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
                        AddNewData(container);
                        break;
                    case "2":
                        ReadData(container, userName);
                        break;
                    case "3":
                        WriteData(container);
                        break;
                    case "4":
                        DeleteData(container);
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
Further we will see examples of the realization each from CRUD operations for the Contact object. 

Create:
```csharp
        private static void AddNewData(Container container) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Please choose what data you want to create:");
                Console.WriteLine(" 1. Create a new Contact");
                Console.WriteLine(" 2. Create a new Department");
                Console.WriteLine(" 3. Create a new Task");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        AddNewContact(container);
                        break;
                    case "2":
                        AddNewDepartment(container);
                        break;
                    case "3":
                        AddNewTask(container);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void AddNewContact(Container container) {
            Console.WriteLine("Enter a name:");
            Contact contact = new Contact() { Name = Console.ReadLine() };
            Console.WriteLine("Enter an address:");
            contact.Address = Console.ReadLine();
            container.AddToContacts(contact);
            var serviceResponse = container.SaveChanges();
            foreach(var operationResponse in serviceResponse) {
                Console.WriteLine("Response: {0}", operationResponse.StatusCode);
            }
        }
```
Read:
```csharp
        private static bool ReadData(Container container, string userName) {
            Console.WriteLine("Please choose what data we need to watch:");
            Console.WriteLine(" 1. Contacts");
            Console.WriteLine(" 2. Departments");
            Console.WriteLine(" 3. Tasks");
            Console.WriteLine(" 4. LogOff");
            switch(Console.ReadLine()) {
                case "1":
                    Console.WriteLine("\nContacts which allow for {0}: ", userName);
                    ViewAllContacts(container);
                    Console.WriteLine("Press any key to return to main menu...");
                    Console.ReadLine();
                    break;
                case "2":
                    Console.WriteLine("\nDepartments which allow for {0}: ", userName);
                    ViewAllDepartments(container);
                    Console.WriteLine("Press any key to return to main menu...");
                    Console.ReadLine();
                    break;
                case "3":
                    Console.WriteLine("\nTasks which allow for {0}: ", userName);
                    ViewAllTasks(container);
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

        private static void ViewAllContacts(Container container) {
            int i = 1;
            foreach(Contact contact in container.Contacts) {
                container.LoadProperty(contact, "Department");
                container.LoadProperty(contact, "ContactTasks");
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
                            container.LoadProperty(contactTask, "Task");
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
Write:
```csharp
        private static void WriteData(Container container) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Choose a data you want to edit:");
                Console.WriteLine(" 1. Edit contacts");
                Console.WriteLine(" 2. Edit departments");
                Console.WriteLine(" 3. Edit tasks");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        EditContact(container);
                        break;
                    case "2":
                        EditDepartment(container);
                        break;
                    case "3":
                        EditTask(container);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void EditContact(Container container) {
            Console.WriteLine("Enter a name of the contact which you need to edit:");
            string name = Console.ReadLine();
            Contact contact = container.Contacts.Where(c => c.Name == name).FirstOrDefault();
            if(contact != null) {
                Console.WriteLine("Enter a new name:");
                contact.Name = Console.ReadLine();
                Console.WriteLine("Enter a new address:");
                contact.Address = Console.ReadLine();
                container.UpdateObject(contact);
                var serviceResponse = container.SaveChanges();
                foreach(var operationResponse in serviceResponse) {
                    Console.WriteLine("Response: {0}", operationResponse.StatusCode);
                }
            }
            else {
                Console.WriteLine("Object is not found.");
            }
        }
```
Delete:
```csharp
        private static void DeleteData(Container container) {
            string enterResult = "";
            while(enterResult != "Back") {
                Console.WriteLine("Choose a data you want to delete:");
                Console.WriteLine(" 1. Delete a contact");
                Console.WriteLine(" 2. Delete a department");
                Console.WriteLine(" 3. Delete a task");
                Console.WriteLine(" 4. Back");
                switch(Console.ReadLine()) {
                    case "1":
                        DeleteContact(container);
                        break;
                    case "2":
                        DeleteDepartment(container);
                        break;
                    case "3":
                        DeleteTask(container);
                        break;
                    case "4":
                        enterResult = "Back";
                        break;
                    default:
                        break;
                }
            }
        }

        private static void DeleteContact(Container container) {
            Console.WriteLine("Enter a name of the contact which you need to delete:");
            string name = Console.ReadLine();
            Contact contact = container.Contacts.Where(c => c.Name == name).FirstOrDefault();
            if(contact != null) {
                container.DeleteObject(contact);
                var serviceResponse = container.SaveChanges();
                foreach(var operationResponse in serviceResponse) {
                    Console.WriteLine("Response: {0}", operationResponse.StatusCode);
                }
            }
            else {
                Console.WriteLine("Object is not found.");
            }
        }
```