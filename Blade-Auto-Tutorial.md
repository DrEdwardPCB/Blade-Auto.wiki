# Tutorial
## Download
To Download this plugin please click the below link, download the latest version of the plugin.
* To download resources of the plugin click this [link](https://github.com/DrEdwardPCB/Blade-Auto/releases)
* Download the `Blade-Auto.jar` for installation
* Download the `Source Code(zip)` or `Source Code(tar.gz)` for your own modification to the plugin
## Installation
1. locate the server directory of your server
2. go to the plugins folder
3. put the `Blade-Auto.jar` into the plugins folder
4. restart or reload the server if the server is originally running. Or simply start the server if it is not running
## SetUp
### Prerequisite 
* make sure your server is a spigot server
* make sure you have downloaded correct plugin version
### Server SetUp
* In the `Spigot.yml` make sure it is having the setting of below<br>
[[/image/AutoBenchSpigot.PNG|alt=haha]]
### In-Game SetUp
The first thing of this plugin is to craft a Wrench, Wrench gives user all access to this plugin, including the followings
* Create Auto-bench
* config Auto-bench
* Lots of upcoming feature
<br>
The crafting recipe of a Wrench is like below
<br>
[[/image/Crafting Wrench.PNG|alt=haha]]
<br>

* To Create a auto-bench, simply holding a **Wrench**, and right click the Crafting Bench

* To access auto-bench menu to config or get info about the auto-bench later, just simply holding a **Wrench**, and right click the Crafting Bench<br>

---

For a auto-bench work, it must be setup like the followings<br>

[[/image/AutoBench-SetUp.PNG|alt=haha]]
<br>

* **There MUST be at least 2 hopper on top of the bench**.
* To insert item to the workbench, **item MUST be loaded to the hopper in red circle or container that the circled hopper drain item from**.
* optionally a hopper can place right below autobench to collect crafted item else item will be pop out in random direction from the bench<br>

---

Auto-bench menu are the menu that you can see after clicking a bench with **Wrench**

<br>
<br>
[[/image/AutoBench-Menu.PNG|alt=haha]]
<br>
<br>

For a simplier explanation, below shows a bench menu with recipe inside it

<br><br>
[[/image/AutoBench-Menu-2.PNG|alt=haha]]
<br><br>

* **Crafting Area**: area that corresponds to 3x3 crafting area of Crafting bench
* **Product**: If the server contains the recipe that you place, product will be show after reloading the menu by closing it and reopen it.
* **Confirm**: this is used to save the recipe inside the bench and the bench will start working after pressing this button.
* **Clear**: this is to clear the recipe saved by the Auto-bench and pop out all remaining item stored in the bench
* **Get All Item**: this is used to pop out all item stored inside the bench without clear the recipe saved by the bench
* **View All Item**: this is to view the item saved by the corresponding Auto-Bench

an example of view all item is shown
[[/image/AutoBench-List.PNG|alt=haha]]

---

FAQ:

* Removing Auto-Bench?<br> simply destroy it by breaking it
* Cannot access menu?<br> you must right click the bench with Wrench on your main hand
* can Auto-Bench work as normal bench?<br> yes, just right click without holding a bench
* Cannot access menu even if Wrench is on mainhand?<br> the bench will lock itself when it is accepting item, at this time no one can access the menu, not even the admin or creator of the plugin, it will unlock once finish accepting all item

## Usage

this is a working example of a bench being configure to craft a crafting bench

[[/image/Autobench-Work-1.PNG|alt=haha]]
[[/image/Autobench-Work-2.PNG|alt=haha]]