##Signal R – Backend
Create a new Project in web
 

Then, in the New ASP.NET Project window select MVC and Change Authentication to No Authentication.  Click Create Project.  Now you need to get the nugget package from the Package Manager. 
Tools> Nuget Package Manager> Package Manager Console 
Then type:
PM> install-package Microsoft.AspNet.SignalR 
If you expand your Scripts folder you will see that the libraries for SignalR have been added. 

Now Right-Click the Hubs folder, and click Add | New Item, select the Visual C# | Web | SignalR node in the Installed pane, select SignalR Hub Class (v2) from the options. And Create a new hub called GameHub.cs. 
 
This Hub will be the host of your server and game logic. It will also be what all clients send their messages to. 

Under our project create a new class called Startup.cs, by right clicking the project Add > Class.

 

Add the following code:
     `using Microsoft.Owin;`
     `using Owin;`

     `[assembly: OwinStartupAttribute(typeof(SRHS2backend.Startup))]`
     `namespace SRHS2backend`
     `{`
         `public partial class Startup`
         `{`
             `public void Configuration(IAppBuilder app)`
             `{`
                 `app.MapSignalR();`
             `}`
         `}`
      `}`


Now go to HomeController.cs in your Controllers folder. 
 
Add the following code snippet:

`        public ActionResult Game()`
        `{`
            `return View();`
        `}`

Now this next part is mostly for seeing which messages are getting to the server and displaying them for the developers to see. We didn’t implement it in this code but there are sources online that show you the javascript and jQuery needed to print to the new view we just created her http://www.asp.net/signalr/overview/getting-started/tutorial-getting-started-with-signalr-and-mvc 

Now, your gamehub.cs class is derived from SignalR’s Hub class. This allows you to access all the currently connected clients and the methods within those clients. 

##Signal R – Front End
Now we will make the front end that links with Signal R. 
First we want to create a new blank Universal App. 
 


Next we install the SignalR Client NuGet package for both the phone and the windows 8.1 project.
 

Now the way that the client interacts with the server code that was written is by connecting with the hub and sending messages through that hub. 
For the SignalR portion of the client code create a new folder call SignalRCommunication, that contains the following classes: ISignalRHubs.cs, SignalREventArgs.cs, SignalRMessagingContainers.cs, and SignalRMessagingHub.cs. 


