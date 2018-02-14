# Chess Champions Backend API Documentation

## Quick Notes

* This API utilizes HTTP(S) to send JSON-encoded data between server and client.
* All requests from the client must use the POST method to pass the JSON to the server.
* All connections over the internet to the server should use HTTP over SSL/TLS (HTTPS) for security's sake. However for testing on a local network, regular HTTP will still work just fine.

## Actions

    returns data that defines the layout and dimensions of boards

    * input JSON:
        ```json
        {
            "action": "get_board_by_id",
            "board_id": 1
        }
        ```

    * output JSON:
        ```json
        {
            "board_name": "standard",
    		"row_count": "8",
    		"col_count": "8",
    		"home_col": "1",
    		"coords": [
                {
                    "row": 1,
					"col": 1,
					"class": 4
				},
				...
				{
				    "row": 8,
					"col": 8,
					"class": 4
				}
    		]
		}
      	```

    * output HTTP code: **200**

    * ### search_matches
        Checks if there are available matches and if so outputs them, if not, creates an entry in the database to indicate the user is looking for a game. Also only allows users who are logged in (have a valid user_token) to access this feature.

    * input JSON:
        ```json
        {
            "action": "search_matches",
            "user_id": 3,
            "user_token": "72772be4e1029796375f392839faec85"
        }
        ```

    * output JSON (there are available matches):
        ```json
      	{   
    		"results": [
    	        {
    	            "match_id": 1,
    	            "match_name": null,
    	            "board_id": 1,
    	            "match_turn_count": 1,
    	            "match_status": 1
    	        },
    	        {
    	            "match_id": 2,
    	            "match_name": null,
    	            "board_id": 1,
    	            "match_turn_count": 1,
    	            "match_status": 1
    	        }
    	    ]
    	}
      	```

    * output JSON (new match):
      	```json
      	{
            "new_match": {
    			"match_id": 1,
    			"match_name": null,
    			"board_id": 1,
    			"match_turn_count": 1,
    			"match_status": 1
    		}
    	}
    	```

    * output HTTP code (list matches): **200**
    * output HTTP code (new match): **201**
    * output HTTP code (token mismatch): **401**

    * ### check_login
    Checks if the user is logged in. Uses PHP sessions to distinguish users (needs cookies enabled).

    * input JSON:
        ```json
        {
            "action": "check_login"
        }
        ```

    * output JSON (not logged in):
        ```json
        {
            "logged_in": false,
            "user_id": null,
            "user_name": null
        }
        ```

    * output JSON (logged in):
        ```json
        {
            "logged_in": true,
            "user_id": 4,
            "user_name": "sweylo"
        }
        ```

    * output HTTP code: **200**

    * ### login
        Logs a user in and returns a token (to validate requests by the user) if credentials are correct. Currently sent in plain text (hence the necessity for an encrypted connection). Will be hashed in future revisions.

    * input JSON:
        ```json
        {
            "action": "login",
            "user_id": 4,
            "user_name": "sweylo",
            "user_password": "password goes here"
        }
        ```

    * output JSON (if not validated):
        ```json
        {
            "login_error_code": 1
        }
        ```

    * output JSON (if validated):
        ```json
        {
            "user_token": "hash goes here"
        }
        ```

    * output HTTP code (if not validated): **401**
    * output HTTP code (if validated): **202**

* ### logout
    Logs out the user. This resets the token.

    * input JSON:
        ```json
        {
            "action": "logout"
        }
        ```

    * output JSON:
        ```
        nothing
        ```

    * output HTTP code: **204**
* ### get_board_by_id
