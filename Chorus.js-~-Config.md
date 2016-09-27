## Config

These are the default configuration settings for [_chorus.init();](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-API-Reference).  All config settings are optionally replaceable. 

* **searchCallback**: [Function] - Function to call after searching is complete
* **flattenSearchResults**: [Boolean] - Whether to return a hierarchical results object based on scale or chord groups or return a results object with non-hierarchical results
* **layoutInstrument**: [Array/String] - What [instrument/s](https://github.com/mike-stumpf/chorus.js/wiki/Chorus.js-~-Instruments) to initialize within the container
* **layoutInstrumentTitles**: [Boolean] - Whether to display the names of the instruments in the layout
* **layoutInstrumentTitleElement**: [String] - If layoutInstrumentTitles is true, what HTML element to wrap around the instrument name
* **layoutInstrumentStringOrder**: [String] | ('desc' or 'asc') - Which order to display instrument strings
* **layoutContainerId**: [String] - String to prepend to the automatically generated unique id for each HTML instrument container (Useful for styling)
* **layoutContainerClass**: [String] - Custom class to add to instrument containers
* **searchButton**: [Boolean] - Whether to include a search button for the instrument container or not
* **searchText**: [String] - Search button text,
* **chorusDebug**: [String] | ('none', 'console', 'alert') - Method of issuing Chorus.js alerts and messages. "none" or "console" is recommended for production environments.

### Defaults
```
var config = {
searchCallback: '',
flattenSearchResults: false,
layoutInstrument: 'main',
layoutInstrumentTitles: false,
layoutInstrumentTitleElement: 'h2',
layoutInstrumentStringOrder: 'desc',
layoutContainerId: '',
layoutContainerClass: '',
searchButton: true,
searchText: 'Search Chorus',
chorusDebug: 'none'
};
```