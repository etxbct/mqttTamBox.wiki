# mqttTamBox
### Welcome to the mqttTamBox wiki!
Please use the GitHub Issues function to share feature requests, bugs, documentation gaps or errors, questions and other feedback.

### What is mqttTamBox?
It's a tool to do TAM (TågAnMälan) between neighboring stations.

TAM Box is used:

	on sending side: allocated a track between two stations and request to send a train.
	on receiving side: accept/reject incomming request.

The TAM Box has in total four exits, A-D.
The left side has A and C and the right side has B and D.
Left and right track are set from the incomming track view. Single track is always named left track.

	             Station Front side
	    +----------------------------------+
	----| A  right track     left track  B |----
	----| A  left track     right track  B |----
	    |                                  |
	    |                                  |
	----| C  left track                  D |
	    +----------------------------------+
	             Station Back side
