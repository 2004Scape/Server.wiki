- Level up will cancel action cooking on a range.
- Level up will not cancel action when mining pure essence.
- Some npcs can try to retreat during combat when hit either a 0 or non 0 and their remaining health < half health. There is a 1 in x chance of retreating (playerescape)
![ezgif com-optimize (5)](https://github.com/2004scape/Server/assets/76214316/387a49ca-b5de-4495-8dc0-6cc59e52a604)
![idk 30](https://github.com/2004scape/Server/assets/76214316/04e0b34c-ac20-4405-951a-4744b2605196)
![idk 32](https://github.com/2004scape/Server/assets/76214316/75f7404a-9a0b-46f0-a144-815fe52b1d79)
- Level up will not cancel action when fishing. If a fishing spot moves while the dialogue is open, you will move to the fishing spot new tile after closing the level up dialogue.
- While fly fishing and running out of feathers:
![image](https://github.com/2004scape/Server/assets/76214316/509deb1f-b33e-47ba-b324-622b4dd42955)
- While not fly fishing and having 0 feathers:
![image](https://github.com/2004scape/Server/assets/76214316/89e8bdf0-a6b0-41c5-ab84-40c1ce599604)
- Using Cooking range and nothing to cook:
![image](https://github.com/2004scape/Server/assets/76214316/b0159994-f864-4aaa-b794-2c26ef7e748d)
- Npcs require `blockwalk` property for example npc trees to prevent players walking on them
- -65 magic attack bonus will 100% splash on rat/chicken/duck.
- All of levelup happens on the same tick:
![idk 33](https://github.com/2004scape/Server/assets/76214316/ab7b6d36-5768-4d38-8595-a7baad8db718)
![image](https://github.com/2004scape/Server/assets/76214316/042462bf-7e72-4600-befa-561cf3510073)
![image](https://github.com/2004scape/Server/assets/76214316/5c6aeddd-7bfa-4bc5-b74c-8b56b4b33709)
- walking next to the tree in the gif 1 tile forces `MovementType=Run`. this tree is one of those npc trees that attack you. the tree is not treated like a `loc` as seen in the firemaking gif.
![ezgif com-optimize (8)](https://github.com/2004scape/Server/assets/76214316/8b714bd3-a482-449b-af4e-14c3abd4f035)
![idk 43](https://github.com/2004scape/Server/assets/76214316/f3cf651c-e3e5-4a47-82e0-10ccf732e81a)
![idk 44](https://github.com/2004scape/Server/assets/76214316/2d346302-96fa-4771-99b1-00cb8b8c250e)
- the crate npc does act like a proper loc however.... and does not allow for diagonal walking like the tree/fly trap.
![idk 47](https://github.com/2004scape/Server/assets/76214316/d4ddab0b-b790-488f-85b2-87470e0ded5a)
- Tree/Fly trap/Brawler behave differently from the Crate where the Crate behaves like a normal loc and the others do not.
![idk 48](https://github.com/2004scape/Server/assets/76214316/32d77e1b-e64a-4dc5-942d-c46329144c86)
- When attacking at range, you will walk + 2 tiles even if you technically only needed to walk + 1 tile to be within approach distance when running. (this is with Accurate selected)
![idk 50](https://github.com/2004scape/Server/assets/76214316/7f8b8630-02af-4d44-b34e-3277fb1e8e43)
- You should be able to equip an item and the bonuses interface does not close.
- Obj `levelrequire` param:
![image](https://github.com/2004scape/Server/assets/76214316/9870868f-af72-4222-8da1-31785a660f51)
![image](https://github.com/2004scape/Server/assets/76214316/28000243-e6e5-4176-82ae-e749209171be)
- Accepting Genie lamp with a full inventory.
![image](https://github.com/2004scape/Server/assets/76214316/6e7c2b47-984d-4e9a-8555-31ab1173dcae)

- When the Axe head flys off you have this category:
![image](https://github.com/2004scape/Server/assets/76214316/c391b472-ee23-47dc-923a-d95c886534a0)
![image](https://github.com/2004scape/Server/assets/76214316/af7c4d5e-b342-4563-acad-dcdf6fd04212)

- Dr Ford random event:
![image](https://github.com/2004scape/Server/assets/76214316/ed0d2b33-5568-4473-b43d-dea113f0f418)

![image](https://github.com/2004scape/Server/assets/76214316/05d758c7-dd59-4220-8dd2-387c6cf650ec)

![image](https://github.com/2004scape/Server/assets/76214316/9241a03b-5a62-41f5-bffe-5c5e1fc3a28c)

![image](https://github.com/2004scape/Server/assets/76214316/8943e614-e9ad-423a-a87e-60dc3b88477f)

![image](https://github.com/2004scape/Server/assets/76214316/45b5b6ca-2f95-467a-972a-b92dfe47c1c4)

![image](https://github.com/2004scape/Server/assets/76214316/75f6d493-4e02-4e6e-bc05-7b25a12bf4b2)

![image](https://github.com/2004scape/Server/assets/76214316/fa5dc4b1-d86b-4ce3-b66d-0910c5de4982)

![image0](https://github.com/user-attachments/assets/155feae1-ed07-4bf4-b4db-7a9c1a033cc8)

![server](https://github.com/user-attachments/assets/bab43409-8365-43d8-a089-7ad48474e343)

![image](https://github.com/user-attachments/assets/6263c792-3e4f-4ea1-92e9-9ac3d29a92be)

![image](https://github.com/user-attachments/assets/b091cb51-db73-4cd4-81f1-04ade3a8a23b)

![image](https://github.com/user-attachments/assets/3a07ae72-f05c-48c8-98b5-5a7960f74ca7)
