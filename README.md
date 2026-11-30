# MinimumWage

**Project Premise:**
My idea for this project was to create a food truck simulator, where the player works as the sole worker in a food truck and must cook orders and receives payment for doing so. I chose this as I thought it suited the theme of simulators and I had a lot of ideas on how I can demonstrate what I have learned throughout this semester.  
Initially I wanted to create a game that put pressure on the player to complete orders quickly in order to get a higher score and avoid losing tips, however as I spent more time on the game I decided to focus on the create of the food and delivering orders to increase their score, due to time constraints.
For the gameplay loop, the player loads in, they see UI on front of the truck that gives an order of 1 main, 1 side and 1 drink and they must place these orders on the tray in front of them and hit the bell to submit the order. The truck has boxes that store all ingredients with labels so the player must cook, fry and assemble the order to increase their score displayed above the cash register.
![](VRImages/cookingwow.PNG)
 

**Scene Setup:**
The first thing I did was implement the XR Origin, which I got from the XR toolkit samples. I left the hands as controllers as I found them helpful during testing as I worked a lot using the XR interaction simulator when testing. I used pro builder to create a simple plain to test walking on before I imported the truck asset.

![](VRImages/burgervan.PNG)
 
I used a free low poly food truck asset I got off itch as a most food truck assets I found either lacked interiors or were paid. While I like the one I chose, it was all one mesh which made adding interactions with the things such as the grill, quite awkward. To resolve this, I placed box colliders roughly around the areas I needed and added some cubes to add variety to the colours in the truck. The cabinets in the asset couldn’t be opened either, so I had added boxes with colliders over them which would be used for dispensers later.

![](VRImages/burgervaninterior.PNG)
 
I added the bell and cash register to the front of the truck as is and added a box collider set to is trigger to the bell for implementation later. I added a pot that will be used to fry food later as I found the one that came with the truck to be too tall for the player, but unfortunately, I could not remove it, so the smaller pot must clip inside it awkwardly.

 ![](VRImages/Orderdemo.PNG)

**Technical Implementation:**
**Dispensers:**
For the dispensers I created a script called IngrediantCreation (I misspell ingredient a lot in my code, apologies in advance) to handle the instantiation of the ingredients. I wanted to instantiate the ingredients to allow the player to drop or burn ingredients without getting soft locked. 
The script works by calling an IEnumerator when the player uses the interact button on the box, by using on select enter. The IEnumerator gets the plays position and rotation and manually trigger select exit to prevent the player for creating additional objects. Once select exit triggers the ingredient is instantiated where the players hand is and it will check if the player is currently grabbing anything, and if it isn’t the player will grab the ingredient.

 ![](VRImages/ingredientcreation.PNG)
 
The script was used for each ingredient dispenser as I just had to add the ingredient object prefab to the object reference slot in the inspector. However, I had to add some additional code calling some register methods I created for my assembly classes I will talk about further down, as I ran into some issues with buns not registering as buns in ingredient enums that are used for assembling burgers and hot dogs. As a result, I had to add a reference to their respective food assembly managers.

 ![](VRImages/Inspectdispen.PNG) 

**Cooking:**
For cooking objects, I used sockets that you can place the food item in the socket and after a few seconds it would cook, and after a few more it would burn. For this to work I used a scriptable object called Food Cooking Data that stores the prefabs of the raw, cooked and burnt version of the objects and use a script called CookIngrediant to update the version in the socket.

  ![](VRImages/scriptable.PNG)
  
The script uses select enter and exit to determine if the food is in the socket and if it is it will either stop or start the coroutine the starts the cooking process, alongside the audio.

  ![](VRImages/startstopcook.PNG)
  
The IEnumerator checks if the object in the socket has the script FoodItem which stores the food cooking data for that object. If there’s none or there’s the script is empty the coroutine will stop. After this it will take the position of the object in the socket, destroy the object and replace it with the cooked version. 

  ![](VRImages/cooking1.PNG) 
  ![](VRImages/cooking2.PNG) 
  
This repeats again if the cooked object is not picked up, with the burnt object replacing the cooked object. If the object is burnt the coroutine stops automatically.

![](VRImages/endcooking.PNG) 


**Food Assembly:**
The food assembly scripts work by checking whether the correct ingredients have been placed into their designated sockets. Once all the required ingredients have been detected, the original objects are destroyed and replaced with a completed food prefab. I implemented this system for both the burger and hot dog, as I found it easier to check customer orders against a single completed prefab rather than having to check each individual ingredient.
Each ingredient has an ingredient script attached, which specifies its type. This allows the assembly manager to identify which ingredients have been placed into each socket and determine whether they are correct. The burger ingredient script also stores a reference to the top bun socket, as the burger requires three ingredients to be assembled, unlike the hot dog.

![](VRImages/burgeringred.PNG) 

The RegisterBottomBun() method is used when a bottom bun is instantiated. It retrieves the ingredient and socket components and ensures that they are correctly set up. It also adds an event listener to the socket so that the assembly manager can detect when an ingredient is placed inside it. I added this method because I repeatedly encountered issues with instantiated buns not being recognised correctly by the assembly system.

 ![](VRImages/registry.PNG) 
 
The OnPattyEntered() event checks whether the ingredient placed into the bottom bun socket is a patty. The CheckBurger() method then checks whether all three ingredients have been correctly placed by checking the socket attached to the patty for a top bun. If all three ingredients are in place it then calls CompleteBurger(). 

![](VRImages/checkburger.PNG) 

SetLastHoldingHand() stores which hand was holding the ingredient. I needed this because I couldn't determine the player's holding hand in the same way I had done with the dispenser system.
Finally, CompleteBurger() handles the assembly process. It checks the hand position and rotation and instantiates completed burger, destroys the original ingredient objects and automatically selects the new burger using the player's VR hand. 

 ![](VRImages/burgerassem.PNG) 
 
**Order System:**
Similarly to the food assembly systems, the order uses an OrderItem script which uses an enum which stores it’s type again and a string for the items name that will be used for the UI. This is given to each of the items that can be ordered. 

 ![](VRImages/orderitem.PNG) 
 
I used a script called OrderManager to manage the orders. It uses the GenerateOrder method to select a random order from 3 array; main, sides and drinks and is given 5 attempts to make sure it’s different from the previous order, to make sure there is variety in the orders the player receives. It then prints these orders on the UI for the player.

 ![](VRImages/genorder.PNG)
 
The SubmitOrder method checks that the items on the tray sockets match the corresponding required orders. If it is incorrect, it prints a message to the console and if it is correct the score is increased, audio clip is played and the items are destroyed. Then it calls generate order again to keep the game going. It calls the updateScore() method to update the score UI which is displayed above the cash register.

 ![](VRImages/submitorder.PNG) 
 
This method is called by pressing interact while pointing at the bell where the bell uses the on select enter event to trigger SubmitOrder().

**Challenges:**
I found the food assembly system particularly difficult to implement as I ran into many issues due to how my instantiated ingredients interacted with the assembly script. As a result, I spent a lot of time working on it which took away from the rest of the project, with the score system being an afterthought for example.
The food assembly system also discouraged me from adding additional ingredients into the mix, such as chopping vegetables to add to the burgers, due to fear of the complications it would cause. I think if I were to do this again, I would create an assembly machine or something that could simplify the process rather than assembly the food in my hands with sockets.
Another challenge I faced was with how mesh colliders interacted with the XR grab interactable and sockets. When imported the food assets into my game I got several errors and had weird physics interactions due to their mesh colliders being concave and not convex, which took me a while to figure out. Once I did it was easy to resolve but it took a little while for me to realise and was unexpected.
I think scripting with sockets in general proved to be a challenge as I was not used to a lot of the syntax for sockets and XR features in general, which I think lead to some awkward code and some awkward solutions to issues I was having.

**Reflection:**
Overall, I’m happy with the outcome of the project even if it wasn’t what I had initially expected. I think during the project I spent too much time on things like the dispenser and assembly systems which took away from other aspects of the game. While the game works and you can cook food, the options are limited and so is the gameplay loop, which I think is a result of that focus being misplaced.
If I had more time I would focus more on the gameplay loop and implement more features to challenge the player, such as a timer or more variety in the ingredients and dishes.
