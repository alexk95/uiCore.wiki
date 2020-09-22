# First steps

- Include the <ak_uiAPI.h> file to your code.
- First call the function: **ak::uiAPI::ini(true);** The parameter true will create a QApplication to enable the event handling when executing
- After the ini() function was called the UI can be created by using functions of the uiAPI

-------------

# Important include files

All files in the uiCore have the same naming syntax as their namespace where an underscore represents a new namespace.

- ak_uiAPI: the main entry point to the library.
- ak_globalDataTypes: The globally used dataTypes. The UID and ID types are declared here.
- ak_core: The main event handling types are declared here like the messageType and eventType types.
- ak_ui_core: Contains all UI related types like the dockLocation, textAlignment and objectType types.
- ak_notifier: This class is the base class to receive messages from the messaging system. To be able to receive a message a new notifier must be created for your purporse and the notify() function must be included.
- ak_exception: This is the only exception type thrown in this library. The exception contains the message of the error and the callStack as a string.
- ak_fastContainer: The fastContainer is used to collect information faster than a vector and convert it fast to std::vector, so the information can be accessed fast aswell.