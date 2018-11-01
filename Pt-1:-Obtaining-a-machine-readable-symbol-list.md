# API Symbol extraction from JSON database:

_**NOTE: requires Mozilla's API list found on the [browser compatability data github](https://github.com/mdn/browser-compat-data/tree/master/api).** For this reference, I've downloaded all of the json files into a directory called `api/`._


Within the `esprima/api_list_processing/` directory, there is a `process_APIs.py` file. To run, you need to specify the path to the target .json file, OR a .txt file containing a list of all the .json files you wish to run through, as well as the directory to find all of the files. For example:

`$ python3.6 process_APIs.py api/Window.json api/`

OR 

`$ python3.6 process_APIs.py json_list.txt api/`

The program will run through the specified .json files, extracting methods/symbols, and then checking if these methods/symbols also exist as .json files in the json directory. If they do (and they haven't already been parsed), then program will also check through those files.

The program will output a JSON file called `symbol_list.json`, with keys corresponding to the original interface, and values containing the lists of the corresponding symbols and methods.





# Deprecated:

All that follows was exploratory work trying to find a machine-readable list to generate a list of symbols to search for in the next step of this project. 

### [Mozilla DOM API List](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model)

* List of APIs browser can work with.

***
### [Mozilla Github all API (in JSON format)](https://github.com/mdn/browser-compat-data/tree/master/api)

* All of the Interfaces and their relevant properties, methods

***
### [Browserleaks](https://browserleaks.com/canvas)

...

***
### [Princeton Web Census](https://webtransparency.cs.princeton.edu/webcensus/#)

...

***
### [Navigator API calls (Mozilla reference)](https://developer.mozilla.org/en-US/docs/Web/API/Navigator)
Used often in fingerprinting techniques; many of these are used to retrieve data to ID users:

* activeVRDisplays (Experimental)
* authentication
* battery (Deprecated)
* connection (Experimental)
* cookieEnabled	
* credentials (Experimental)
* deviceMemory (Experimental)
* doNotTrack (Experimental)
* geolocation
* getBattery (Deprecated)
* getGamepads Experimental
* getVRDisplays (Experimental)
* keyboard (Experimental)
* locks (Experimental)
* maxTouchPoints	
* mediaCapabilities (Experimental)
* mediaDevices	
* permissions (Experimental)
* presentation
* registerProtocolHandler
* requestMediaKeySystemAccess	
* sendBeacon
* serviceWorker
* share (Experimental)
* vibrate

**Non Standard APIs (Mozilla)**
* _buildID (Non-standard)_
* _getUserMedia (Deprecated, Non-standard)_
* _mediaSession (Experimental, Non-standard)_
* _oscpu (Non-standard)_
* _productSub (Non-standard)_
* _registerContentHandler (Deprecated, Non-standard)_
* _vendorSub (Deprecated, Non-standard)_

***

### [Mozilla Complete API List](https://developer.mozilla.org/en-US/docs/Web/API)
* ALL JavaScript APIs - too comprehensive. Not useful to use all of these. Limit scope to [DOM APIs](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model).

