In this Developer Guide you can find the basic concepts to start using the Desktop Agent and creating your own Plugin Device. 
 

##  How to create a new Plugin
Create a new Plugin class is very simply you just need implement the Iplugin interface in one c# class, 
inside this interface are the properties that you should implement. 
* string Name { get; }: indicate the Name of the Plugin 
* string ImgSource { get; }indicate the path plugin Icon 
* string  InvokeAction (IPlugin Plugin, string Action, string ActionParams)This is the gateway of any call that is made to the plugin, the parameters provided in the method allows you to send parameters between the agent and any Ajax call.

![alttest](https://github.com/orellabac/WebMap.DesktopAgent/blob/master/docs/Plugin.PNG)


## Important Configuration Keys 
Normally the first time you run the Agent may some elements changing between a Computer and these elements are modifiable in the App.Config of your application,in case the Agent generates an error this will be logged in the DesktopAgentLog.txt inside the folder that contains the file .exe

*	AGENT_HOST: Provides us the host where we will be listening
*	AGENT_PORT: Port to use
*	PLUGIN_SEARCH_PATH: Location where you will find the available Dlls as Plugins





