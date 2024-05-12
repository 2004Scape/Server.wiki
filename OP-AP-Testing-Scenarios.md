NEW LINK: https://github.com/ultraviolet-jordan/testing-scenarios
THE REST OF THIS PAGE IS DEPRECATED INFORMATION

==================================================================================================================================================================

Goals:
* Remove the `p_aprange()` line for ranged/magic every time the trigger runs.
* `resetInteraction()` no longer clears walking queue.

Questions:
* When the fuck do you clear walking queue. (What are the conditions).

Obervations:
* `opheld` clears interactions.
* `invbutton` does not clear interactions.
* the draynor tree npc scenario, you still have walking queued.

# Equipping an item
* Cancels your interaction.

![idk 65](https://github.com/2004scape/Server/assets/76214316/485ee356-4bc9-48b3-bd5e-b2f396eee8d7)
* As you can see, actually equipping or not will cancel the interaction.

![idk 66](https://github.com/2004scape/Server/assets/76214316/a48793da-e6c4-4356-ab84-0b11c4a6178e)
* You will continue walking to your destination even though you no longer have an active interaction.

![idk 68](https://github.com/2004scape/Server/assets/76214316/da100b30-6550-45a6-9fe3-69961477da0b)
![idk 78](https://github.com/2004scape/Server/assets/76214316/e96ad918-ecd4-41a9-ab38-31f7dfc7a604)

# Unequipping an item
* Does not cancel your interaction.
* Converts your interaction from ap to op.

![idk 67](https://github.com/2004scape/Server/assets/76214316/716dc7ab-d4d0-4a4f-901c-53d56cbda46d)
* You keep your current interaction unlike equipping.

![idk 69](https://github.com/2004scape/Server/assets/76214316/068a660e-507c-4c51-bd99-248222ddb05b)
![idk 77](https://github.com/2004scape/Server/assets/76214316/c0eaf6a0-f9a0-4443-b2ff-5057508a92a3)
![idk 79](https://github.com/2004scape/Server/assets/76214316/b2c9d825-3167-417b-b477-e31f5ab5bbd9)


# Loc/Obj
* If you are map blocked from a loc and do not reach your destination.
* However if you are npc blocked and do not reach your destination, there is no message.

![idk 70](https://github.com/2004scape/Server/assets/76214316/d00f4fe7-671b-49f7-869a-8dca8b61a84a)
![idk 74](https://github.com/2004scape/Server/assets/76214316/aff9e369-e1e9-4ca5-ab57-cd6740d39eb4)

* You will always turn to your clicked loc or obj even if you don't reach.

![idk 71](https://github.com/2004scape/Server/assets/76214316/82f506a1-8901-4102-8abc-b928f02218dc)
![idk 72](https://github.com/2004scape/Server/assets/76214316/a7847c8c-c824-4f02-b7e7-75b578d4eefe)
* Even clicking a loc then clicking an npc.

![idk 73](https://github.com/2004scape/Server/assets/76214316/7e1ae33e-53ad-401d-923a-a9e17744041f)
![idk 75](https://github.com/2004scape/Server/assets/76214316/6370569e-77c0-414a-8bb3-df001cbb009c)
![idk 76](https://github.com/2004scape/Server/assets/76214316/b5a5ba3f-ebf6-48ba-bdbd-514fdd6fec66)

![idk 80](https://github.com/2004scape/Server/assets/76214316/d946372e-0f63-4770-a144-02e8339aa002)
![idk 83](https://github.com/2004scape/Server/assets/76214316/178076c7-4b1c-4404-a6bc-77812ba52b7a)
![idk 84](https://github.com/2004scape/Server/assets/76214316/b7cfb5d6-38e6-4a26-b33e-f8a72fcfd338)

- When you are trying to walk the same time an npc hits you, you should not retaliate and you should
move to your destination.
![idk 86](https://github.com/2004scape/Server/assets/76214316/67cc9054-c8ed-49f3-8c8d-5e338e20f1e7)

![idk 34](https://github.com/2004scape/Server/assets/76214316/98ce4548-6362-448d-a5a1-1fe8b476ec2b)

- The area around the drawers is blocked.
225:
![image](https://github.com/2004scape/Server/assets/76214316/5ccf984e-2487-42d3-a855-2e22198d6caa)
osrs:
![image](https://github.com/2004scape/Server/assets/76214316/fb66b964-6030-4403-9ff6-398bc58b39cd)
![idk 90](https://github.com/2004scape/Server/assets/76214316/b6ac1448-a43d-4c2c-913f-2d5e73804791)
![idk 100](https://github.com/2004scape/Server/assets/76214316/33beece3-5a70-465a-8bcd-2362c1bb1742)
![idk 101](https://github.com/2004scape/Server/assets/76214316/7b906557-7ea1-46cd-b887-835c88d25d79)
