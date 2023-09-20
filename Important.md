<h2> Not Included:</h2>

- Pawn Promotion (but you can do it manually however you like)

- En Passant

- Check and Checkmate (You have to take the King and Players in the area will be notified when you do)


<h2>Rules:</h2>


  1.  At their Turn a Player can move a Piece of their own Colour.

  2. When the Opponents King is taken by you, you have won.

  3.  The Rod of Rotation and Rod of Removal are banned during the Game.

Feel free to change the Rules as you like and maybe even come up with your own Boards :) \
The Aim of this Mod is to provide a Sandbox that can be used in different ways.

<h2>Castling:</h2>
Only the according Tower and the according King of the same Colour can castle and only when the Space required is unoccupied. Once one of the Pieces move they become a Normal Piece of their Kind and can't castle any more.

<h2>Torches:</h2>
There a 4 special Torches, one for each Colour. If you hold a Torch in your hand given that the gamerule "canUseChessTorches" is true, you see all possible Moves indicated using particles. Only the Player that is holding the Torch can see the Particles.

<h2> Commands: </h2>
/chess pos1 Select the first Corner <br />
/chess pos2: Select the Second Corner <br />
/chess addToPool: Add the Figure in the Mainhand to the Pool(with count) <br />
/chess removeFrompool: Remove the Figure in the Mainhand from the Pool(with count) <br />
/chess printpool: shows the current content of the pool <br />
/chess randomFigures: randomly place the Chess Figures from the Pool in the selected Area <br />
/chess clearFigures: clear all Figures from the selected Area <br />
/chess cube: generates a Chess-Colored Cuboid from the selected Positions <br/>
/chess toggleNotationVisibility: toggles the Visibility of the Chess Notation

<h2>Note:</h2>
The Rotation of the Figures can be ignored for the most part except for the Pawns. One might still Rotate the Figures accordingly for Aesthetic Reasons.

Figures can't move over Glass, Water or Lava.

You can craft all the important Items using the new Chess Core Item.

The Game has a Creative and Survival Mode:

The Creative Mode:
To change to Creative Mode set the Gamerule "isChessSurvivalOptimized" to false.
It is recommended to install some other Mod that allows Players to change size so they can fit into one block big Tunnels and move Figures there but Spectator Mode will also work just fine.

The Survival Mode:
This is the default. 
Only in this Mode can you obtain the Chess Core Item. It is dropped when you hit a Zombie that has 1 HP. Also you can easily break all the Itemframes and Blocks that have them (This only applies to Itemframes placed while the Gamerule was true).

<h2>Regarding Rotational Mechanics:</h2>
Also in two Dimensions there is no difference for example for the Knight whether it moves 2 forward and 1 right or 1 right and 2 forward, meaning the Definition of Moves is Symmetrical. 

In this Version of the Game this does not hold true any more, meaning a Piece that moves 2 forward and 1 right might not end up in the same Place as a Piece that moves 1 right and 2 forward. Therefore the Forward-Backward-Axis is always Prioritized while Moving. It's different for the Knight. The Knight prioritizes the longer Axis(The 2 first then the 1).

<strong>Because you can't move both ways(first forward then right or first right then forward as a definition for the diagonal) a Piece might not be able to move to its Origin-Location depending on what its path is.   </strong>