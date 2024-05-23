## What is a SlotIterator
it's an object that iterates over the slots of a menu
it's used to repeat an execution occuring over more than one slots

## Creating and using an iterator
The fastest way to create an iterator is by using the method `Content#iterate`
you can specify the `direction`, the `start and end slot` and the `action` to be executed **while iterating**
in your menu creator class as following: 

```java
@Override
public @NotNull Content createContent(DataRegistry extraData, Player opener, Capacity capacity) {
  return Content.builder(capacity)
  .iterate(Slot.of(1), Direction.RIGHT, (content, currentSlot)-> {
    //TODO your stuff that will be repeated using the currentSlot input arg
  })
  .build();
}
```

You can also create an iterator using a more traditional way :

```java
//in your createContent method inside of your menu creator class

Content content = Content.empty(capacity);
SlotIterator iterator = SlotIterator.create(Slot.of(1), capacity, Direction.RIGHT);
while(iterator.hasNext()) {
  Slot next = iterator.next();
  //TODO your stuff here, example -> content.setButton(next, Button.empty(new ItemStack(Material.APPLE)));
}
return content;
```

## Iterator Drawing Canvas
You can draw inside the menus using the iterator internally without creating an iterator
by using and calling the method `Content#draw` with it's different variants

quick example below : 

```java
return Content.builder(capacity)
	.draw(Direction.RIGHT, new ItemStack(Material.APPLE))
	.build();
```
the example above will fill all the menu with apples