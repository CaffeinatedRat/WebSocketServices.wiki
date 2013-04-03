This method returns the image for the user based on his or her name in minecraft.

## Method Signature
The following is the method signature:

<pre>
CaffeinatedRat.Minecraft.WebSocketServices.prototype.getImage(key)
</pre>

## Parameters
The following parameters are available for this method:

### key

> The minecraft player's name.

## Example

<pre>
wss = new CaffeinatedRat.Minecraft.WebSocketServices({
	websocketAddress: 'ws://localhost:25564'
});

var image = wss.getImage('caffeinatedrat');

</pre>
