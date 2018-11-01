## Data Enrichment
Goal is to enrich the current dataset with function names and symbols from javascript files known to track users.
* Extract API calls (symbols) related to fingerprinting/tracking.
* Return their position within the tree in addition to the parent function making these API calls.

1) [Obtaining a machine readable symbol list](https://github.com/ddobre/Overscripted-Data-Analysis-Challenge/wiki/Pt-1:-Obtaining-a-machine-readable-symbol-list)
2) [Traversing through javascript AST](https://github.com/ddobre/Overscripted-Data-Analysis-Challenge/wiki/Pt-2:-Traversing-through-a-javascript-AST)

## Log and Notes
(01.11.18)
* The basic symbol list generation was done last week (obtaining a machine readable symbol list). Now working on the actual symbol extraction from the JS AST.
* Quickly tested to see if running through ~500 (vs 1) visitors per node would be problematic in terms of computation time - it isn't (runs in a few seconds)

***
(23.10.18)
* Victor suggested to stick with [DOM Interfaces](https://developer.mozilla.org/en-US/docs/Web/API/Document_Object_Model), as everything else is likely not useful.
  * Start with `HTMLCanvasElement` and `Window` first.
* Grabbing JSON data from [Mozilla's Github](https://github.com/mdn/browser-compat-data/tree/master/api)
  * Trying to read through the JSON files and obtain a list of methods and properties. 

***
(18.10.18)
* Looking to use the [complete Mozilla web API list](https://developer.mozilla.org/en-US/docs/Web/API) (unable to find a nicer, more machine readable format of the API list as of yet).
* This does not include the actual specifications of each API, so I could look for a node within the JS AST which contains something on the list, and evaluate what is actually being called from each interface. 
  * i.e. if a `navigator` node is found, then I will need to look at subsequent child nodes such as `userAgent`, `geolocation`, etc.
* This can be changed if a complete API + specification list is compiled, but will proceed without this in the meantime. 