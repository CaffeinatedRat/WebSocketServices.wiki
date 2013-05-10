This method queries the Minecraft WebSocketServer for plug-in information.

## Method Signature
The following is the method signature:

<pre>
CaffeinatedRat.Minecraft.WebSocketServices.prototype.getPluginInfo(parameters)
</pre>

## Parameters
The following parameters are available for this method:

### callback
This is a callback function that is called when the client-side library has successful received the plug-in information.

>  * **Value:** function(jsonDataStructure) { }
>  * **Default:** Do nothing special.

Please refer to the Json data structure documented for the [Plugins] (https://github.com/CaffeinatedRat/WebSocketServices/wiki/Plugins-Service#json-response-format) service.

### Example
The following is an example of how to use the method and its callback function.

<pre>
function callback(json) {
	
	if (json.Plugins.length &gt; 0) {
	
		for(var i = 0; i &lt; json.Plugins.length; i++) {
			
			var plugin = json.Plugins[i];
			
			console.log('Name: ' + plugin.name);
			console.log('Version: ' + plugin.version);
			
		}
		
	}
	
}

wss.getPluginInfo({

	callback: callback

});
</pre>

## Template Fields
The template fields feature allows a user to tag almost any HTML element with a class that will automatically be populated by the server information.  If no element is tagged then the client-side library will ignore this field.  Template fields do not require knowledge or use of javascript, just simply decorate an element with one of the following classes.

### Parent Container Field
The parent container field is a class that decorates an element that will be a parent container for a collection of items, such as a list of players.  Item fields **MUST** be within a parent container.

* wssPluginList (Renamed in Revision 1.2.0-R.6 to wssMinecraftPluginList).
* wssMinecraftPluginList 

### List Item Template Field
The list item template field is a class that decorates an element that describes how an item will be displayed to the user.  List item fields are then attached to elements or can stand-alone as content fields, that are populated with the details for a specific item.  For example, the online time of a player.  This template **MUST** be within a parent container.

* wssListItemTemplate

### Empty List Item Template Field
The empty list item template field is a class that decorates an element that describes what will be displayed if nothing is returned by the service.  For example, if no players are online, then the content of the empty list item template is shown.  This template **MUST** be within a parent container.

* wssEmptyListTemplate

**Item Fields**<br/>
These are fields that can be used as a class to an element and/or can be used as stand-alone content.  Item fields describe a property of an item, such as the name of player.  To use a item field as stand-alone content, simply surround the field with a set of pounds signs (#), as shown #wssPlayerName#.  These fields **MUST** be contained within a **wssListItemTemplate** container.

* wssPluginName
* wssPluginVersion
* wssPluginAuthor
* wssPluginDescription

### Example
The following is an example of how to use the template fields.

    <table class="wssMinecraftPluginList">
        <thead>
            <tr>
                <th>Name</th>
                <th>Version</th>
                <th>Author(s)</th>
                <th>Descriptions</th>
            </tr>
        </thead>
        <tbody class="wssListItemTemplate">
            <tr>
                <td>
                    #wssPluginName#
                </td>
                <td>
                    #wssPluginVersion#
                </td>
                <td>
                    #wssPluginAuthor#
                </td>
                <td>
                    #wssPluginDescription#
                </td>
            </tr>
        </tbody>
        <tbody class="wssEmptyListTemplate">
            <tr>
                <td colspan="4">
                    No plug-in info available.
                </td>
            </tr>
        </tbody>
    </table>