# Listen and create your own events

## Creating events

1. Your class must implement `Event`

```java
public class SampleEvent implements Event {}
```

2. It can contain any type of data you need for your listeners

```java
public class SampleEvent implements Event {

  private final String string;

  public SampleEvent(String string) {
    this.string = string;
  }

  public String getString() {
    return this.string;
  }
}
```

3. As simple as that, you are done! Events do not require anything else as everything is processed by the listener manager, you can also create events which can be cancelled by the listeners

## Creating Cancellable events

1. Repeat the process from [creating events](#creating-events)

2. Implement the class Cancellable and its methods

```java
public class SampleCancellableEvent extends SampleEvent implements Cancellable {

  private boolean cancelled;

  public SampleCancellableEvent(String string) {
    super(string);
  }

  @Override
  public void setCancelled(boolean bol) {
    this.cancelled = bol;
  }

  @Override
  public boolean isCancelled() {
    return this.cancelled;
  }
}
```

> Please note that in this example the class SampleEvent is extended! This will cause the manager to call the listeners for SampleEvent too when SampleCancellableEvent is called!

4. Done! You can access the other manager method to get whether the event was cancelled for your coding needs!

## Creating listeners

To start listening to events you must create a ListenerManager instance first

```java
ListenerManager manager = new ListenerManager();
```

Once you have the manager you can start registering listeners. To register it you need the instance of an object, using reflection, the manager will detect the methods of the class from the object that are annotated with `Listener`. 

#### class EventsSample

```java
public class EventsSample {

  // This will be called too with SampleCancellableEvent as it extends SampleEvent
  @Listener(priority = ListenPriority.MEDIUM)
  public void onSample(SampleEvent event) {
    System.out.println("Received the next string from an event: `" + event.getString() + "`");
  }

  @Listener(priority = ListenPriority.LOWEST)
  public void onSampleCancellable(SampleCancellableEvent event) {
    event.setCancelled(true);
  }

  @Listener(priority = ListenPriority.HIGHEST)
  public void onSampleCancellableHighest(SampleCancellableEvent event) {
    if (event.getString().equalsIgnoreCase("Hello") && event.isCancelled()) {
      event.setCancelled(false);
      // Event is hello and was cancelled by another listener but I have a higher
      // priority so I will make it pass
    }
  }
}
```
Registering it to the manager

```java
manager.registerListeners(new EventsSample());
```

Once you have registered your listeners you will be able to call those with the event. 
```java
if (manager.call((Cancellable) new SampleCancellableEvent("Hello!"))) {
    // If it was cancelled call with another string
    Cancellable event = new SampleCancellableEvent("Dont cancel this one please!");
    System.out.println(
      "manager.call(event) = " + manager.call(event)); // True if event was cancelled
}
```

To learn how to make your own events check [Creating Events](#creating-events)