# Event callbacks

To be able to react to an occuring event these two steps must be followed:

First a class derived from "ak_notifier.h" must be created and it must implement the pure virtual function notify().
Create an object of your class and register it as an receiver by calling:
ak::uiAPI::registerNotifier([sender], [notifier], [messageType]);
with:
- sender = The UID of the sender whoose messages shall be received
- notifier = A pointer to an object derived from the ak::notifier class
- messageType = The messageType that shall be received

Whenever an event occurs at the provided sender the provided notifier will be notified by calling its notify() function.

To learn more about the possible messages for an object see here: **https://github.com/alexk95/uiCore/wiki/Messages**