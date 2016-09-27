## Config

These are the default configuration settings for [_chorus.init();](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-API-Reference).  All config settings are optionally replaceable. 

* **chorusDebug**: [String] | ('none', 'console', 'alert') - Method of issuing Chorus.js alerts and messages. "none" or "console" is recommended for production environments.
* **flattenSearchResults**: [Boolean] - Whether to return a hierarchical results object based on scale or chord groups or return a results object with non-hierarchical results
* **layoutContainerClass**: [String] - Custom class to add to instrument containers
* **layoutContainerId**: [String] - String to prepend to the automatically generated unique id for each HTML instrument container (Useful for styling)
* **layoutInstrument**: [Array/String] - What [instrument/s](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Instruments) to initialize within the container
* **layoutInstrumentStringOrder**: [String] | ('desc' or 'asc') - Which order to display instrument strings
* **layoutInstrumentTitles**: [Boolean] - Whether to display the names of the instruments in the layout
* **layoutInstrumentTitleElement**: [String] - If layoutInstrumentTitles is true, what HTML element to wrap around the instrument name
* **multicolor**: [Boolean] - Whether to show standard colors for the notes in a scale or chord when applied or show individual colors for each note
* **searchButton**: [Boolean] - Whether to include a search button for the instrument container or not
* **searchCallback**: [Function] - Function to call after searching is complete
* **searchText**: [String] - Search button text,

### Defaults
```
var config = {
chorusDebug: 'none',
flattenSearchResults: false,
layoutContainerClass: '',
layoutContainerId: '',
layoutInstrument: 'main',
layoutInstrumentStringOrder: 'desc',
layoutInstrumentTitles: false,
layoutInstrumentTitleElement: 'h2',
multicolor: false,
searchButton: true,
searchCallback: '',
searchText: 'Search Chorus'
};
```