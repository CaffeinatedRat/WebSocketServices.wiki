This method queries Minecraft WebSocketServer for server information.

## Method Signature
The following is the method signature:

<pre>
CaffeinatedRat.Minecraft.WebSocketServices.prototype.getServerInfo(parameters)
</pre>

## Parameters
The following parameters are available for this method:

### callback
This is a callback function that is called when the client-side library has made successful received the server information.

>  * **Value:** function(infoJsonDataStructure) { }
>  * **Default:** Do nothing special.

Please refer to the Json data structure documented for the [Info] (https://github.com/CaffeinatedRat/WebSocketServices/wiki/Info-Service#json-response-format) service.

## Template Fields
The template fields feature allows a user to tag almost any HTML element with a class that will automatically be populated by the server information.  If no element is tagged then the client-side library will ignore this field.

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

## Example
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