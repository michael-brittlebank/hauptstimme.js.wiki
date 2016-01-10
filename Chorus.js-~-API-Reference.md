## API Reference

The following are the "recommended" public methods for interacting with the Chorus.js library.  Nearly all methods in Chorus.js are publicly accessible if desired though.

### Init

This function initializes Chorus.js on the page.  It can be called any number of times on a page.


#### Parameters
* containerName: [String] Required - HTML container class or id for where to insert generated HTML. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'.
* config: [Object] Required - object containing key:value pairs to replace the [default config settings](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Config). Example: {layoutInstrument: ['guitar'], chorusDebug:'console'}

```
var containerName = 'my-container-name',
config = ;
_chorus.init(containerName, config);
```

### Search (All Modules)
This function calls a search on all Chorus modules.

#### Parameters
* tones: [Array] Optional - Array of [tone ints](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Tones-&-Letters) to search for. Example: [1,3,5].
* container: [String] Optional - HTML container class or id where selected tone values are taken from if no tone array is passed in. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'
* callback: [function] Optional - Function which is called back after the search is complete
```
_chorus.search(tones, container, callback);
```

### Search Scales
This function searches for results in the scale module.

#### Parameters
* tones: [Array] Optional - Array of [tone ints](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Tones-&-Letters) to search for. Example: [1,3,5].
* container: [String] Optional - HTML container class or id where selected tone values are taken from if no tone array is passed in. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'
* callback: [function] Optional - Function which is called back after the search is complete
```
_chorus.searchScales(tones, container, callback);
```

### Search Chords
This function searches for results in the chord module.

#### Parameters
* tones: [Array] Optional - Array of [tone ints](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Tones-&-Letters) to search for. Example: [1,3,5].
* container: [String] Optional - HTML container class or id where selected tone values are taken from if no tone array is passed in. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'
* callback: [function] Optional - Function which is called back after the search is complete
```
_chorus.searchChords(tones, container, callback);
```

### Apply Results
This function applies tones to Chorus instruments in container.

#### Parameters
* tones: [Array] Required - Array of [tone ints](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Tones-&-Letters) to search for. Example: [1,3,5].
* container: [String] Required - HTML container class or id where selected tone values are to be applied to. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'
* callback: [function] Optional - Function which is called back after the search is complete
```
_chorus.applyResults(tones, container);
```

### Populate Lists

This function inserts the data from the latest Chorus search into the containers specified in the parameters

#### Parameters
* scaleResultContainer: [String] Optional - HTML container class or id for where to insert scale results. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'.
* chordResultContainer: [String] Optional - HTML container class or id for where to insert chord results. (Do not include CSS dot '.' or hash '#'.) Example: 'my-container-id'.
```
_chorus.populateLists(scaleResultContainer,chordResultContainer);
```