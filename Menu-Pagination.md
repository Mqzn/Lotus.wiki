## What's a pagination
A Pagination is a container of one or more menus , and we call these menus `pages` 
it's used for storing large number of items or may have other purposes.

## Types of pagination 
there are 2 main types of pagination : 
- Automatic
- Plain
The main difference is that the automatic one creates the pages automatically using the items/page-components provided 

### Automatic Pagination
It's simple, you just call some methods from Pagination class 
You also need to create a page component that will be displayed in pages,
The page component will define how your object will be displayed.
The content of each page is decided automatically by adding the components
you provide by using `Pagination#componentsProvider`. Moreover, you can even
set a default content for each page apart from the components content just as border panes
so for example:

```java
public class ExampleMenuComponent implements PageComponent {

    private final String name;
    public ExampleMenuComponent(String name) {
        this.name = name;
    }
    @Override
    public ItemStack toItem() {
        return ItemBuilder.modern(Material.GRASS)
                .setDisplay(Component.text(name, NamedTextColor.GRAY)).build();
    }
 
    @Override
    public void onClick(PageView pageView, InventoryClickEvent event) {
        event.setCancelled(true);
        Player player = (Player) event.getWhoClicked();
        player.sendMessage("Clicking on component '" + name + "'");
    }
}
```

#### Next Step : Creating your page 
A page is an object that defines how pages are created and displayed
by allowing you to edit the data that these pages hold
example : 
```java
public class ExampleAutoPage extends Page {


    /**
     * The range of button-filling of {@link PageComponent}
     * this page should have
     *
     * @param capacity the capacity for the page
     * @param opener   opener of this pagination
     * @return The range of button-filling of {@link PageComponent}
     * @see FillRange
     */
    @Override
    public FillRange getFillRange(Capacity capacity, Player opener) {
        return FillRange.start(capacity) //here, the start is 0 automatically
            .end(Slot.of(12))
            .except(Slot.of(0));
    }

    @Override
    public ItemStack nextPageItem(Player player) {
        return ItemBuilder.legacy(Material.PAPER)
                .setDisplay("&aNext page")
                .build();
    }
 
    @Override
    public ItemStack previousPageItem(Player player) {
        return ItemBuilder.legacy(Material.PAPER)
                .setDisplay("&ePrevious page")
                .build();
    }
 
    @Override
    public String getName() {
        return "Example auto-pagination";
    }
 
    @Override
    public @NotNull MenuTitle getTitle(DataRegistry dataRegistry, Player player) {
        int index = dataRegistry.getData("index");
        Pagination pagination = dataRegistry.getData("pagination");
        int max = pagination.getMaximumPages();
        return MenuTitles.createModern("<gold>Example Page " + (index+1) + "/" + max);
    }
 
    @Override
    public @NotNull Capacity getCapacity(DataRegistry dataRegistry, Player player) {
        return Capacity.ofRows(4);
    }
 
    @Override
    public @NotNull Content getContent(DataRegistry dataRegistry, Player player, Capacity capacity) {
        var builder = Content
                .builder(capacity);
        return builder.build();
    }
}
```

#### Next step : creating your pagination and opening it

```java
List<PageComponents> components = new ArrayList<>();
for (int i = 0; i < 50; i++) {
  islands.add(new ExampleMenuComponent(i + ""));
}

Pagination pagination = Pagination.auto(api)
  .creator(new PageExample())
  .componentProvider(()-> components)
.build();

try {
  pagination.open(player);
} catch (InvalidPageException ex) {
  //Pagination is empty or something else happened
  player.sendMessage("There is no components or pages to display !!");
}
```
#### Result
![example-auto-pagination-menu-ezgif com-resize](https://github.com/user-attachments/assets/53493c8b-977a-4653-80d7-d16ab123ce66)


### Plain Pagination
A plain pagination is a pagination where the user manually adds his own pages , through 
creating a page-interface for displaying every single page, this allows for
complete customizations on the pages using their methods directly.
In other words: The content of plain pages is decided per page in `Page#getContent` *NOT* automatically through page components
In the example below we will be creating 2 pages manually as follows : 

#### Creating 2 pages.
For this example, we will create only one class that extends Page
and that will decide the number of buttons/items inside of the page depending 
on the constructor parameter `amountOfItems`.

```java
public final class ExamplePlainPage extends Page {

    private final int amountOfItems;

    public ExamplePlainPage(int amountOfItems) {
        this.amountOfItems = amountOfItems;
    }


    /**
     * The number of buttons this pageView should have
     *
     * @param capacity the capacity for the page
     * @param opener   opener of this pagination
     * @return The number of buttons this pageView should have
     */
    @Override
    public FillRange getFillRange(Capacity capacity, Player opener) {
        return FillRange.start(capacity).end(Slot.of(amountOfItems));
    }

    @Override
    public ItemStack nextPageItem(Player player) {
        return ItemBuilder.legacy(Material.PAPER)
            .setDisplay("&aNext page")
            .build();
    }

    @Override
    public ItemStack previousPageItem(Player player) {
        return ItemBuilder.legacy(Material.PAPER)
            .setDisplay("&ePrevious page")
            .build();
    }

    @Override
    public String getName() {
        return "Example plain-pagination";
    }

    @Override
    public @NotNull MenuTitle getTitle(DataRegistry dataRegistry, Player player) {
        int index = dataRegistry.getData("index");
        return MenuTitles.createLegacy("&6Example Plain page #" + (index + 1));
    }

    @Override
    public @NotNull Capacity getCapacity(DataRegistry dataRegistry, Player player) {
        return Capacity.ofRows(3);
    }


    @Override
    public @NotNull Content getContent(DataRegistry extraData, Player opener, Capacity capacity) {
        var builder = Content.builder(capacity);
        for (int i = 0; i < amountOfItems; i++) {
            builder.setButton(i, new ExampleMenuComponent("" + i).toButton());
        }
        return builder.build();
    }
}
```

#### Next step : creating and opening plain pagination
```java
	Pagination pagination = Pagination.plain(api)
	  .page(0, new ExamplePlainPage(10)) //first page with 10 items
	  .page(1, new ExamplePlainPage(20)) //second page with 20 items
	.build();
		
	try {
	  pagination.open(player);
	} catch (PageDoesntExistException e) {
	  //Pagination is empty
	  player.sendMessage("There is no components or pages to display !!");
	}
```

#### Result 
![example-plain-pagination](https://github.com/user-attachments/assets/fb98634e-553b-46b8-ade3-9836f28335fd)
