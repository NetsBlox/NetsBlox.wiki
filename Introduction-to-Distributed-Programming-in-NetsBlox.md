NetsBlox provides a few main abstractions to enable users to create distributed applications: *Remote Procedure Calls*, the *Room* and *Messaging*.

##Remote Procedure Calls (Services)
Services are provided by the NetsBlox server and allow the client to easily incorporate third party utilities (such as Google Maps, MovieDB, Weather, and Traffic data) as well as simplifies the creation of games which otherwise may be more complex (such as Battleship and ConnectN).

Using services is pretty easy; simply select the "Services" tab from the project menu:

![Services](./images/importServices.png)

Then select the desired Service to import from the dropdown:

![Select Map Service](./images/importMapService.png)

Now, the map rpc blocks are available under the "Custom" tab:

![Map Blocks under "custom" tab](./images/mapBlocks.png)

Then you can use the provided blocks to leverage the NetsBlox service:

![Setting stage background to map](./images/useMapBlock.png)

## Room
The NetsBlox Room defines the local network for a given application. A room can contain a number of different *roles* which are distinct NetsBlox clients running in their own window or machine. For example, a TicTacToe game may consist of two roles, *X* and *Y*, which represent the two players in the game of TicTacToe:

![TicTacToe Room](./images/room.png)

### Room Management
The owner of the TicTacToe game can use the room tab to add new roles to the room (using the "plus" button), add/remove roles, rename roles and invite other users to occupy different roles in the given room. This is done by clicking on the given role in the room tab:

![Edit Role](./images/editRoleDialog.png)

From this dialog, there are a number of supported actions:
- *cloning the role*: This will create a new role in the room which is a copy of the clicked role. This includes sprites, blocks, costumes, code blocks, etc.
- *moving to the role*: This option allows the owner to move from the currently occupied role to the clicked role.
- *inviting another user*: Inviting a user will allow the owner to invite other users to occupy the given role at the room. This allows the given user to run and edit the blocks running at the given role.
- *deleting the role*: This will remove the role and all it's blocks from the given room and project.

However, if a user is already occupying the given role, then the dialog also allows the owner to evict the user. This will remove the user from the owner's project:

![Evict User Dialog](./images/evictUser.png)

Roles can be renamed by clicking on the name of the role:

![Rename Role](./images/renameRole.png)

## Messaging
Remote messaging allows users to send messages over the internet between different instances of NetsBlox, enabling users to create distributed, online apps. Unlike events, messages can contain a structured data payload. That is, they can be used to send information between NetsBlox scripts and users. The structure of messages is defined in a *message type*. A message type contains the name of the message as well as the names of the expected fields of the message. For example, a message type may specify a type of message called "TicTacToe" that contains "role", "row" and "column" fields.

Message sending and receiving can be done using the following blocks:

![Messaging Blocks](./images/messages.png)

The top block (starting with `when I receive`) is used to receive messages from others and the bottom block (starting with `send msg`) can be used to send messages to other users.

## Receiving Messages
The message handling block contains a dropdown for setting the message type for which it listens:

![Setting message type for message hat](./images/setMsgTypeHat.png)

Selecting one of the message types will dynamically change the block and add variable blocks for each of the expected fields in the given message type:

![Message hat for TicTacToe](./images/msgHat.png)

Upon receiving a message, these variable blocks will be set to the values received in the given message.

