## What's a pagination
A Pagination is a container of 1 or more menus , and we call these menus `pages` 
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
so for example, if I'm creating a tags plugin and want to display all tags created by the user
in a pagination menu, this will go as follows:

```java
class Tag implements PageComponent {
		
  private final String name;
		
  public Tag(String name) {
    this.name = name;
  }		
		
  @Override
  public ItemStack toItem() {
    var item =  new ItemStack(Material.NAME_TAG);
    ItemMeta meta = item.getItemMeta();
    meta.setDisplayName(name);
    item.setItemMeta(meta);
    return item;
  }
		
  @Override
  public void onClick(Page page, InventoryClickEvent event) {
    event.setCancelled(true);
    Player player = (Player) event.getWhoClicked();
    player.sendMessage("Clicked on tag '" + this.name + "' in page #" + page.getIndex());
  }
}
```

#### Next Step : Creating your page 
A page is an object that defines how pages are created and displayed
by allowing you to edit the data that these pages hold
example : 
```java
public final class PageExample extends Page {
	
	/**
	 * @param opener the player who is opening this menu
	 * @return the title for this menu
	 */
	@Override
	public @NotNull MenuTitle createTitle(DataRegistry data, Player opener) {
		int index = data.getData("index");
		return MenuTitles.createModern("<green>Page #" + (index+1));
	}
	
	/**
	 * @param opener the player who is opening this menu
	 * @return the capacity/size for this menu
	 */
	@Override
	public @NotNull Capacity createCapacity(DataRegistry data, Player opener) {
		return Capacity.ofRows(4);
	}
	
	/**
	 * Creates the content for the menu
	 *
	 * @param opener   the player opening this menu
	 * @param capacity the capacity set by the user above
	 * @return the content of the menu to add (this includes items)
	 */
	@Override
	public @NotNull Content createContent(DataRegistry data, Player opener, Capacity capacity) {
		return Content.builder(capacity)
		.setButton(0, Button.empty(new ItemStack(Material.APPLE))).build();
	}
	
	
	/**
	 * The number of buttons this page should have
	 *
	 * @param page   null if the pagination is automatic
	 * @param opener opener of this pagination
	 * @return The number of buttons this page should have
	 */
	@Override
	public int getPageButtonsCount(@Nullable Page page, Player opener) {
		return 20;
	}
	
	@Override
	public ItemStack nextPageItem(Player player) {
		ItemStack item = new ItemStack(Material.ARROW);
                ItemMeta meta = item.getItemMeta();
                meta.setDisplayName(ChatColor.GREEN + "Next page ->");
                item.setItemMeta(meta);
		return item;
	}
	
	@Override
	public ItemStack previousPageItem(Player player) {
		ItemStack item = new ItemStack(Material.ARROW);
                ItemMeta meta = item.getItemMeta();
                meta.setDisplayName(ChatColor.YELLOW + "<- Previous page");
                item.setItemMeta(meta);		
                return item;
	}
}
```

#### Next step : creating your pagination and opening it

```java
Pagination pagination = Pagination.auto(api)
  .creator(new PageExample())
  .componentProvider(()-> {
     List<PageComponent> tags = new ArrayList<>();
     for (int i = 0; i < 100; i++)
     tags.add(new Tag("tag" + i));
     return tags;
   })
.build();

try {
  pagination.open(player);
} catch (PageDoesntExistException e) {
  //Pagination is empty or something else happened
  player.sendMessage("There is no components or pages to display !!");
}
```


### Plain Pagination
A plain pagination is a pagination where the user manually adds his own pages , through 
creating a page-interface for displaying every single page
In the example below we will be creating 2 pages manually as follows : 

#### First page >>
```java
class FirstPage extends Page {
		
		/**
		 * @param opener the player who is opening this menu
		 * @return the title for this menu
		 */
		@Override
		public @NotNull MenuTitle createTitle(DataRegistry extraData, Player opener) {
			return MenuTitles.createModern("<green>First page");
		}
		
		/**
		 * @param opener the player who is opening this menu
		 * @return the capacity/size for this menu
		 */
		@Override
		public @NotNull Capacity createCapacity(DataRegistry extraData, Player opener) {
			return Capacity.ofRows(4);
		}
		
		/**
		 * Creates the content for the menu
		 *
		 * @param opener   the player opening this menu
		 * @param capacity the capacity set by the user above
		 * @return the content of the menu to add (this includes items)
		 */
		@Override
		public @NotNull Content createContent(DataRegistry extraData, Player opener, Capacity capacity) {
			return Content.builder(capacity)
				.setButton(0, Button.empty(new ItemStack(Material.APPLE))).build();
		}
		
		/**
		 * The number of buttons this page should have
		 *
		 * @param page   null if the pagination is automatic
		 * @param opener opener of this pagination
		 * @return The number of buttons this page should have
		 */
		@Override
		public int getPageButtonsCount(@Nullable Page page, Player opener) {
			return 20;
		}
		
		@Override
		public ItemStack nextPageItem(Player player) {
			ItemStack item = new ItemStack(Material.ARROW);
                        ItemMeta meta = item.getItemMeta();
                        meta.setDisplayName(ChatColor.GREEN + "Next page ->");
                        item.setItemMeta(meta);
			return item;
		}
		
		@Override
		public ItemStack previousPageItem(Player player) {
			ItemStack item = new ItemStack(Material.ARROW);
                        ItemMeta meta = item.getItemMeta();
                        meta.setDisplayName(ChatColor.YELLOW + "<- Previous page");
                        item.setItemMeta(meta);
			return item;
		}
	}
```

#### Second page >>
```java
class SecondPage extends Page {
		
		/**
		 * @param opener the player who is opening this menu
		 * @return the title for this menu
		 */
		@Override
		public @NotNull MenuTitle createTitle(DataRegistry data, Player opener) {
			return MenuTitles.createModern("<blue>Second page");
		}
		
		/**
		 * @param opener the player who is opening this menu
		 * @return the capacity/size for this menu
		 */
		@Override
		public @NotNull Capacity createCapacity(DataRegistry data, Player opener) {
			return Capacity.ofRows(3);
		}
		
		/**
		 * Creates the content for the menu
		 *
		 * @param opener   the player opening this menu
		 * @param capacity the capacity set by the user above
		 * @return the content of the menu to add (this includes items)
		 */
		@Override
		public @NotNull Content createContent(DataRegistry data, Player opener, Capacity capacity) {
			return Content.empty(capacity);
		}
		
		/**
		 * The number of buttons this page should have
		 *
		 * @param page   null if the pagination is automatic
		 * @param opener opener of this pagination
		 * @return The number of buttons this page should have
		 */
		@Override
		public int getPageButtonsCount(@Nullable Page page, Player opener) {
			return 20;
		}
		
		@Override
		public ItemStack nextPageItem(Player player) {
			ItemStack item = new ItemStack(Material.ARROW);
                        ItemMeta meta = item.getItemMeta();
                        meta.setDisplayName(ChatColor.GREEN + "Next page ->");
                        item.setItemMeta(meta);
			return item;
		}
		
		@Override
		public ItemStack previousPageItem(Player player) {
			ItemStack item = new ItemStack(Material.ARROW);
                        ItemMeta meta = item.getItemMeta();
                        meta.setDisplayName(ChatColor.YELLOW + "<- Previous page");
                        item.setItemMeta(meta);
			return item;
		}
}
```

#### Next step : creating and opening plain pagination
```java
	Pagination pagination = Pagination.plain(api)
	.page(0, new FirstPage())
	.page(1, new SecondPage())
	.build();
		
	try {
	  pagination.open(player);
	} catch (PageDoesntExistException e) {
	  //Pagination is empty
	  player.sendMessage("There is no components or pages to display !!");
	}
```