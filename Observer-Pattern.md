The Observer Pattern is a quite useful programming pattern that allows the implementation of detached code that is only run when it is really needed. The basic idea is that you have a [Subject](#subject) that can notify a number of registered [Observers](#observer) on a defined occasion. You can read more on the pattern [here](https://www.codeproject.com/Articles/328365/Understanding-and-Implementing-Observer-Pattern "Understanding and Implementing Observer Pattern in C++").

# Subject
In my implementation, all Subjects have to be derived from the `Subject` class defined in [Subject.h](../blob/master/ArduinoBoy/Subject.h).

## Member Variables
### protected
Member Variable | Meaning
-- | --
`static const byte MAX_OBSERVERS` | The max number of observers that can be registered to one subject. Because of the limited memory of the Arduino, I did not use a dynamically allocated list but a normal array instead.
`short m_lastObserver` | The index of the last registered Observer in the array. If there are no observers this is `-1`. Usually you don't need to touch this variable.
`Observer* m_observers[MAX_OBSERVERS]` | The list of registered observers that should get notified. Usually you donÄt have to touch this array directly.
`Message m_observerMessage` | The message that will be sent when the observers are notified. More on this under [Message](#message). This is the only variable you want to change regulary because it can be used to do different things in the Observer.

## Functions
### public
Function | Effect
-- | --
`void addObserver(Observer* ptrObserver)` | Registers the provided observer so it will be notified.
`void removeObserver(Observer* ptrObserver)` | If the provided observer was registered before, it will get removed from the observer list and will not be notified anymore

### protected
Function | Effect
-- | --
`virtual void notifyObservers() const` | Iterates through the list of observers and calles their `notify` function with the `m_observerMessage` passed in. Call it whenever you want to send the `m_observerMessage` to the registered Observers. You can override this function if you need to.







# Observer
In my implementation, all Observers have to be derived from the `Observer` class defined in [Observer.h](../blob/master/ArduinoBoy/Observer.h).

## Functions
Function | Effect
-- | --
`virtual void notify(const Message& rMessage) = 0` | This function is called by Subjects when the Observer should be notified. The Subject passes its `m_observerMessage` member variable into this function. Depending on the content of this message, you can do different things in the observer.




# Message
`Message` is a struct containing information that should be sent from a Subject to an Observer. It and everything concerning it is defined in [Observer.h](../blob/master/ArduinoBoy/Observer.h). You can add whatever you want to be sent to it, and because the variable of this type is only passed by reference it should be no problem if this struct cointains quite a bit of information. Currently it contains the following information:

Member Variable | Meaning
-- | --
`MessageType type` | The type of the message. This is an `enum class` defined in the same file and is basically a tag for the message. You can add your own types by simply adding to the `enum class MessageType`. By default it is `MessageType::STD`
`SecondaryMessageType secondaryType` | The secondary type of the message. This is an enum class defined in the same file and is like a second tag for the message. You can add your own types by simply adding to the `enum class SecondaryMessageType`. By default it is `SecondaryMessageType::STD`