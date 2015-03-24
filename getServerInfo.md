This method queries the Minecraft WebSocketServer for server information.

## Method Signature
The following is the method signature:

<pre>
CaffeinatedRat.Minecraft.WebSocketServices.prototype.getServerInfo(parameters)
</pre>

## Parameters
The following parameters are available for this method:

### callback
This is a callback function that is called when the client-side library has successful received the server information.

>  * **Value:** function(infoJsonDataStructure) { }
>  * **Default:** Do nothing special.

Please refer to the Json data structure documented for the [Info] (https://github.com/CaffeinatedRat/WebSocketServices/wiki/Info-Service#json-response-format) service.

### Example
The following is an example of how to use the method and its callback function.

<pre>
function callback(infoJsonDataStructure) {

	console.log("ServerName: " + infoJsonDataStructure.serverName);
	console.log("Version: " + infoJsonDataStructure.version);
	
}

//Get the server info.
wss.getServerInfo({

	callback: callback

});
</pre>

## Template Fields
The template fields feature allows a user to tag almost any HTML element with a class that will automatically be populated by the server information.  If no element is tagged then the client-side library will ignore this field.  Template fields do not require knowledge or use of javascript, just simply decorate an element with one of the following classes.

### Parent Container Field
The parent container field is a class that decorates an element that will be a parent container for a collection of items, such as a list of players.  Item fields **MUST** be within a parent container.

* wssMinecraftServerInfo

### Class Only Fields
These are template fields that only work as classes to an element.

* wssMinecraftServerName
* wssMinecraftServerType
* wssMinecraftVersion
* wssMinecraftBukkitVersion
* wssMinecraftMOTD
* wssMinecraftWorldType
* wssMinecraftGameMode
* wssMinecraftIsWhiteListed
* wssMinecraftAllowsNether
* wssMinecraftAllowsEnd
* wssMinecraftAllowsFlight
* wssMinecraftPort
* wssMinecraftIPAddress
* wssMinecraftTime
* wssMinecraftSeed

### Example
The following is an example of how to use the template fields.

	<div class="wssMinecraftServerInfo">
		<div>
			<strong>Minecraft Server Name:</strong>
			<span class="wssMinecraftServerName"></span>
		</div>
		<div>
			<strong>Name:</strong>
			<span class="wssMinecraftServerType"></span>
		</div>
		<div>
			<strong>Server Address:</strong>
			<span>minecraft.caffeinatedrat.com</span>
		</div>
		<div>
			<strong>Minecraft Version:</strong>
			<span class="wssMinecraftVersion"></span>
		</div>
	</div>