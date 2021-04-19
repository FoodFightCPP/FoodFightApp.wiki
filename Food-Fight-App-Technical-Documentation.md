## Welcome
Welcome to the Food Fight APP technical documentation. This page is dedicated to showing you the basic steps required to create and collaborate on this project! In order to be successful, you will need to have a basic understanding of the technology and skills listed below in the next section. I have also included links to various documentation pages for the technologies that we are using to help give you a more in depth look at what you can do and how you can do it. 

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Login%20Screen.png)

## Technology Used/Required Skills
* Xamarin - [Xamarin Documentation](https://docs.microsoft.com/en-us/xamarin/)
* Prism - [Prism Dosumentation](https://prismlibrary.com/docs/)
* Dependency Injection/Constructor Injection - [Prism Dependency Injection Guide](https://prismlibrary.com/docs/dependency-injection/index.html)
* MVVM Framework - [MVVM Explanation](https://www.wintellect.com/model-view-viewmodel-mvvm-explained/)
* Git and GitHub - [Git Handbook/GitHub Guide](https://guides.github.com/introduction/git-handbook/)
* C# and ASP.NET Core (Web API) - [Web API Documentation](https://dotnet.microsoft.com/apps/aspnet/apis)
* JSON Serialize and Deserialize - [NewtonSoft Json.Net Documentation](https://www.newtonsoft.com/json/help/html/Introduction.htm)
* Syncfusion - [Syncfusion Documentation](https://help.syncfusion.com/xamarin/introduction/overview)

**IMPORTANT**

Make sure to download and install the Prism Template Pack in order to have the ability to use Prism Template pages when creating new Views and ViewModels. Without this pack, you will have to manually wire everything yourself, and while not difficult to do, this guide does NOT teach you all of the steps to do this. You can download the Prism Template Pack from here: [Prism Template Pack](https://marketplace.visualstudio.com/items?itemName=BrianLagunas.PrismTemplatePack)

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Prism%20Template%20Pack.png)

## Getting Started
The first step in working with FoodFight and creating more features is to download the code that you are going to be working with.
To download the code, head over to the FoodFightApp repository and download the code to your favorite IDE anyway that you would like

Next, open the FoodFight.sln file to load the project in the IDE
Make sure NOT to update any packages as they are set currently to what will work nicely together. If updates are available in the future, we will post them here on GitHub and what versions to update to inside of the NuGet Package Manager. For example, Prism 8 has a serious navigation bug with tabbed pages that has not had a fix released yet. This is why Prism 7 is currently in use, despite the NuGet Package Manager stating an update is available.

Current Package Versions

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Package%20Versions.png)

## Project Structure
The project structure for the FoodFightApp is as follows. There are 4 projects total inside of the solution file. 
* The first project titled "FoodFight" is the shared code used by Android and iOS. 
* The second project is called "FoodFight.Android". This is where the Android specific code lives and is the main startup project. 
* The next project is called "FoodFight.DAL". This is the Data Access Layer and is where the code lives for connecting to the Web API (mostly just services at this point). 
* The final project is named "FoodFight.Domain" and this is where the models for the web API live, along with the interfaces that the DAL layer uses to create implementations of these interfaces.

![Project Structure](https://github.com/petersteele111/FFTechDocImages/blob/main/Project%20Structure.png)

### Important Files/Folders
There are a few important files to keep in mind when working with this project and Xamarin Forms in general. 
* App.xaml and App.Xaml.cs - These are the root of the shared code and the entrance into the project. This is also where any Resource Dictionaries are merged along with the Dependency Injection Container and where the Services Registration occur. 
* Views - This is the folder that houses the front facing views for the application (We DO NOT use code behind on any of our views)
* ViewModels - This is the folder that houses the viewmodels that handles data binding and business logic for the application
* FoodFight.Android/MainActivity.cs - This is the Main Activity for the native Android code. DO NOT add anything to this file unless you know what you are doing
* FoodFight.Android/Resources - This is the folder that contains all of the assets used in the application such as images, splash screen icon, etc. 
* FoodFight.DAL/Services - This folder holds the implementations of the interfaces that are defined in the Domain Project
* FoodFight.Domain/Models - This folder holds the models needed to grab data from the various Web API's that we use
* FoodFight.Domain/Services - This folder holds the interfaces that we define for repo's, API calls, etc. 
That about covers the most important files and folders in the project, in the next section, lets dive in and start building new content!

## Creating a new View and ViewModel
**NOTE: You MUST download the Prism Template Pack in order for this part to work! Link above in Technology Used Section**

To create a new View and ViewModel, it is actually quite simple thanks to Prism! You will need to to right click and go to "new" on the views folder. 
Navigate to where you see "Prism" and select one of the predefined pages that Prism has available. In this instance, we will use a ContentPage.
Once you have named this page and added it, Visual Studio will create two files. One will be a View and the other will be a ViewModel. It should also auto-register your View and ViewModel in the Registry Container as well. This is all thanks to Prism and just takes some of the manual steps out of the process for us. 

Step 1:

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Add.png)

Step 2: 

![](https://github.com/petersteele111/FFTechDocImages/blob/main/new%20item.png)

Step 3: 

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Prism%20Page.png)
## Coding up your new View
In order to add anything to the view itself, we will need to work with XAML. There are plenty of great tutorials out there for XAML and Xamarin, so I won't go into too much detail here. Basically one caveat you need to be aware of is that with Xamarin, you can only have one root container for the entire page. This can be a Grid, StackLayout, Frame, etc. You can nest as many of these containers inside of one another as needed to get the layout you want, but you CANNOT just have multiple StackLayout's for example on one page without them being nest or inside of another root container. Now code the view how you want, adding in Data Binding and Commands as needed. 

XAML

![](https://github.com/petersteele111/FFTechDocImages/blob/main/xaml.png)

## Coding up your new View Model
So with the View Models, we are using an MVVM pattern and as such, you will not be using the code behind of the Views themselves to handle button Commands and the like. There are 5 major areas of a View Model that we utilize. These are as follows:
* Fields - backing fields used for properties for Data Binding 
* Properties - These are public properties for Data Binding and also implement the INotifyChanged interface
* Delegates - This is where you define your delegate commands for Commands and CommandParameters in Prism
* Constructor - This is the constructor used to initialize anything for the View Model such as repos, delegate commands, or any other service you might need with Constructor Injection
* Methods - This is where you create the logic for the view model with various methods. You may wish to split these out to a separate business logic layer, though we have not done that in this application to date. 

Fields

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Fields.png)

Properties

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Properties.png)

Delegates

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Delegate.png)

Constructor

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Constructor.png)

Methods

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Methods.png)

So a couple of important steps here with the View Models in order to get them working correctly with Prism. First, change the default inheritance from BindableBase to ViewModelBase. This means your constructor will also need to change to something like this: 

`public MyViewModel() : base(navigationService) 
{
//Stuff goes here
}`

Constructor

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Constructor.png)


Make sure to inject the NavigationService into the constructor. This also gives you access to four methods from the inherited ViewModelBase called:
* Initialize()
* OnNavigatedTo()
* OnNavigatedFrom()
* Destroy()

View Model Base

![](https://github.com/petersteele111/FFTechDocImages/blob/main/ViewModelBase.png)

You can read more about what these methods do and how they are triggered through the official Prism Documentation. Another thing to note with View Models is that you will want to use INotifyPropertyChanged and this is handled through Prism inside of your Properties as such:

`set => SetProperty(ref yourFieldName, value);`

Properties

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Properties.png)

## Creating a new Interface and Implementation for services

So to create new services for use with Dependency Injection you will need to create an interface in the FoodFight.Domain/Services folder and a new implementation of that interface in the FoodFight.DAL/Services folder. There are many great tutorials on how to do this, but feel free to look at some of the ones we have in the project to give you an idea of how they work. Make sure to register these with the Dependency Injection container in the App.Xaml.cs file located in the shared code inside of the FoodFight root project. Once this is done, you can now use constructor injection to utilize those services throughout the application. Some examples of usage include repositories, API services, account services, etc. 

Interface

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Interface.png)

Implementation

![](https://github.com/petersteele111/FFTechDocImages/blob/main/Service.png)

## Conclusion
That about wraps this technical document up. More will be added later as additional features or technologies are used. For now though, this should be more than enough to get you started developing with FoodFight. Thank you for your interest in working with us and we hope this guide was useful!

