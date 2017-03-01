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

## Error support and Trace information 
In case your client has a local problem, you can get the error log located in the same path where the application was installed. This file explains the place where the error occurred, the type of error, the time it happened and the error. 

####Stack Trace your code
For developers who need to add a log with the **Trace the code** should add this code in the app.config used by the application and look for the file TraceDesktopAgent.log in the same place where the .exe of the project is running.

~~~ xml
 <system.diagnostics>
    <trace autoflush="true" indentsize="4">
      <listeners>
        <add name="myListener" type="System.Diagnostics.TextWriterTraceListener" initializeData="TraceDesktopAgent.log" />
        <remove name="Default" />
      </listeners>
    </trace>
  </system.diagnostics>

~~~




