# Chess Champions Backend API Documentation

## Quick Notes

* This API utilizes HTTP(S) to send JSON-encoded data between server and client.
* All requests from the client must use the POST method to pass the JSON to the server.
* All connections over the internet to the server should use HTTP over SSL/TLS (HTTPS) for security's sake. However for testing on a local network, regular HTTP will still work just fine.
* Logins are handled by PHP sessions, so cookies must be enabled.

## User actions

* ### check_login
    checks if the user is logged in or not

	* input JSON:
		```json
		{
		  	"action": "check_login"
		}
		```

	* output JSON (not logged in):
		```json
		{
			"logged_in": false
		}
		```

	* output JSON (is logged in):
		```json
		{
			"logged_in": true,
			"user_id": "4",
			"user_name": "sweylo"
		}
		```

	* output HTTP code: **200**
