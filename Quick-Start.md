# Main Features
* Define blocks that are Points of Interest (POI).
* Players can interact with POI.
* Players can access a list of all POI, and see the ones that they have already interact with.
* The list is accessible via a command, or via a book (that can be locked in inventory).

***

# Create a Point of Interest
To create a new point of interest, simply use the command `/poi set <name>`.  
> Example: `/poi set Magic Altar`  

After sending the command, right click on the block that you want to set as a POI, and voilà !
You should see an hologram above the block you just clicked.

&NewLine;
&NewLine;  
You can use `/poi setDesc \<name of poi\> ; \<description\>` to set the description of your POI. This description will be displayed in the POI List Book.  
> Example: `/poi setDesc Magic Altar ; A mysterious altar in the forest`


&NewLine;
&NewLine;  
You can also use `/poi setActivation \<name of poi\> ; \<message\>` to set the activation message of your POI. This message is send to players when they click the POI for the first time.  
> Example: `/poi setActivation Magic Altar ; Strange magic is now filling your body...`

***
# Show the list of POI

For opening the list of POI, use `/poi book`.  
The list is displayed in a book interface. The list display POI by using their description (or show their name if no description is set)  
A cross in front of a description means that you have not visited this POI.  
A checkmark means that you have already clicked on this POI.  