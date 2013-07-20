This method queries the Minecraft WebSocketServer for a specific player's information.

## Method Signature
The following is the method signature:

<pre>
CaffeinatedRat.Minecraft.WebSocketServices.prototype.getSpecificPlayerInfo(name, parameters)
</pre>

## Name
The name of the player to query information about.

## Parameters
The following parameters are available for this method:

### updateTime
This value is the service update time in milliseconds.

>  * **Value:** 0 - 2147483647
>  * **Default:** 15000 (15 seconds)

### callback
This is a callback function that is called when the client-side library has successful received the specific player information.

>  * **Value:** function(jsonDataStructure) { }
>  * **Default:** Do nothing special.

Please refer to the Json data structure documented for the [Who] (https://github.com/CaffeinatedRat/WebSocketServices/wiki/Player-Service#json-response-format) service.

### Example
The following is an example of how to use the method and its callback function.

<pre>
function callback(name, json) {

	console.log("Player: " + name);
		
	console.log('Health: ' + player.health);
	console.log('Experience: ' + player.experience);
	console.log('IsOperator: ' + player.isOperator);
	console.log('Location: (x: ' + player.location.x + ' y: ' + player.location.y +  ' z: ' + player.location.z + ')');
	
}

wss.getSpecificPlayerInfo(playerName,
{
	updateTime: 15000, 
	callback: callback

});
</pre>

## Template Fields
The template fields feature allows a user to tag almost any HTML element with a class that will automatically be populated by the server information.  If no element is tagged then the client-side library will ignore this field.  Template fields do not require knowledge or use of javascript, just simply decorate an element with one of the following classes.

### Parent Container Field
The parent container field is a class that decorates an element that will be a parent container for a collection of items, such as a list of players.  Item fields **MUST** be within a parent container.

* wssMinecraftSpecificPlayer
* wssHealthContainer

### Class Only Fields
These are template fields that only work as classes to an element.

* wssLevel
* wssExperienceBar


### List Item Template Field
The list item template field is a class that decorates an element that describes how an item will be displayed to the user.  List item fields are then attached to elements or can stand-alone as content fields, that are populated with the details for a specific item.  For example, the online time of a player.  This template **MUST** be within a parent container.

* wssListItemTemplate

**Item Fields**<br/>
These are fields that can be used as a class to an element and/or can be used as stand-alone content.  Item fields describe a property of an item, such as the name of player.  To use a item field as stand-alone content, simply surround the field with a set of pounds signs (#), as shown #wssHealth#.  These fields **MUST** be contained within a **wssListItemTemplate** container.

* wssHealth

**Conditional List Item Fields**<br/>
These are item fields that work as conditional elements, where the element will only appear if one or the other condition is met.  This will only work if the element is decorated with these template fields as classes.  These fields **MUST** be contained within a **wssListItemTemplate** container.

* wssPlayerFullHeart
* wssPlayerHalfHeart
* wssPlayerEmptyHeart

**Conditional Item Fields**<br/>
These are item fields that work as conditional elements, where the element will only appear if one or the other condition is met.

* wssPlayerIsDead

### Example
The following is an example of how to use the template fields.

	<div id="parentOverlayContainer" class="wssMinecraftSpecificPlayer">
		<div id="elementOverlay" class="elementOverlay">
			<div class="statusIcons">
				<div class="wssHealthContainer">
					<div class="wssListItemTemplate">
						<div class="inline" style="vertical-align: top;">
							<div title="Health: #wssHealth#" class="tiles fullHeartTile wssPlayerFullHeart"></div>
							<div title="Health: #wssHealth#" class="tiles halfHeartTile wssPlayerHalfHeart"></div>
							<div title="Health: #wssHealth#" class="tiles emptyHeartTile wssPlayerEmptyHeart"></div>
						</div>
					</div>
				</div>
				<div class="wssExperienceContainer" style="padding-top:2px">
					<div class="experienceOverlay experienceBar experienceCenter experienceBackground">
					</div>
					<div class="experienceOverlay experienceBar experienceCenter experienceProgress wssExperienceBar" style="width:0%;">
					</div>
					<div class="experienceOverlay levelContainer">
						<strong>
							<span class="wssLevel"></span>
						</strong>
					</div>
				</div>
			</div>
		</div>
		<div class="wssPlayerIsDead" style="display:none;">
			<h2>
				Is Dead
			</h2>
		</div>
	</div>