## Facets management

<a name="newFacet" href="#newFacet">#</a> Facettage.**newFacet**(*id*, *options*)

Creates a facet and stores it in the *Facettage* object where it can be retrieved by its *id*. The object *options* has various avaliable settings:
* options.**data**: sets data to a js/json object so that it can be <a href="#obtain-data-from-ram">obtained from RAM</a>
* options.**cached**: set to ```true``` so that data can be <a href="#obtain-data-from-cache">obtained from cache</a>. It requires to have the file in ```data/cache/``` (see how to obtain the right file in <a href="http://medialab.github.io/Facettage/examples/05.html">examples</a>).
* options.**dependencies**: you have to set it to an Array of facet ids (strings) when these facets are used in ```compute()``` method.
* options.**compute**: set to a function returning the data so that it can be <a href="#obtain-data-from-computation">obtained from computation</a>.
* options.**type**: default to ```'json'```. Set to ```'csv'```, ```'tsv'``` or ```'text'``` to use a specific serialization / unserialization method when generating and reading the **cache file**. Will generate an error if the data cannot be properly represented by the chosen format.
* options.**serialize**: method used to transform data into a cached file (before format serialization related to *options.type*)
* options.**unserialize**: method used to transform the cached file into data (after format unserialization related to *options.type*)
* options.**uncacheable**: set to ```true``` so that data are not downloaded on ```Facettage.downloadCacheables()```
* options.**ephemeral**: set to ```true``` so that facet is cleared after use

Examples of 3 ways to create a facet:
```javascript
// Facet from data
var facet = Facettage.newFacet('jedi', {
  data: {name: 'Anakin Skywalker'}
});
```

```javascript
// Facet from file. This example requires the proper CSV file in the data cache.
var facet = Facettage.newFacet('jedi', {
  cached: true,
  type: 'csv'
});
```

```javascript
// Facet from function
var facet = Facettage.newFacet('jedi', {
  compute: function(){ return {name: 'Anakin Skywalker'}; }
});
```

<a name="deleteFacet" href="#deleteFacet">#</a> Facettage.**deleteFacet**(*id*)

Deletes the facet from *Facettage*'s memory based on its *id*.

<a name="getFacet" href="#getFacet">#</a> Facettage.**getFacet**(*id*)

Returns the facet based on its *id*.

<a name="requireFacet" href="#requireFacet">#</a> Facettage.**requireFacet**(*id*, *options*)

If the facet is known based on its *id*, returns it. If the facet is unknown, creates it with specified *options* and returns it.

<a name="getFacetList" href="#getFacetList">#</a> Facettage.**getFacetList**()

Returns an Array containing all known facets.

## Other *Facettage* methods

<a name="getFacetCacheURL" href="#getFacetCacheURL">#</a> Facettage.**getFacetCacheURL**(*id*)

Returns the cache file URL of a facet based on its *id*.

<a name="downloadCacheables" href="#downloadCacheables">#</a> Facettage.**downloadCacheables**()

Downloadq serialized data of cacheable facets and clears the others. Cacheable facets are those that are not already cached, are not set to ```uncacheable: true``` and are currently ready.

Use this function to download all facet that deserve to be cached, put the files in ```data/cache/``` and set those facets to ```cached: true``` to cache them.

# Methods of facets

## Automatic

<a name="retrieveData" href="#retrieveData">#</a> facet.**retrieveData**(*callback*)

Executes *callback* on facet's data whatever its situation in its "lifecycle":

1. If the data is ready (in RAM), uses ```callData()``` to execute *callback* on it.
2. Else, if the data is ```cached```, uses ```loadData()``` to execute *callback*.
3. Else, if the data has a ```compute()``` method and its dependencies are ready, executes the *callback* on the result of computations.
4. Else, if the data has a ```compute()``` method but its dependencies are NOT ready, calls ```retrieveData()``` on them first, then executes *callback*.
5. Else it fails, because it cannot be obtained by any means.

## Obtain data from RAM

<a name="isReady" href="#isReady">#</a> facet.**isReady**()

The facet is ready if its data is currently available, because it was previously set, downloaded from cache or computed.

<a name="getData" href="#getData">#</a> facet.**getData**()

Returns the data, assuming it is ready.

<a name="callData" href="#callData">#</a> facet.**callData**(*callback*)

Executes *callback* on the data, assuming it is ready.

## Obtain data from cache

<a name="isCached" href="#isCached">#</a> facet.**isCached**()

The facet is cached if it is notified so (```options.cache: true```). It does not check if the cached file is actually present.

<a name="loadData" href="#loadData">#</a> facet.**loadData**(*callback*, *options*)

Loads the cached file, assuming it is available, unserializes it using ```options.type``` and eventually ```options.unserialize()```, then executes *callback* on resulting data.

Note: The cached file must have the facet's *id* for name and be stored in ```data/cache/```. Use facet.**download**() or Facettage.**downloadCacheables**() to get it.

## Obtain data from computation

<a name="areDependenciesReady" href="#areDependenciesReady">#</a> facet.**areDependenciesReady**()

Uses ```isReady()``` on facets listed as dependencies. Returns true if all dependencies are ready.

<a name="computeData" href="#computeData">#</a> facet.**computeData**(*callback*, *options*)

Executes the facet's ```compute()``` method, assuming it exists and dependencies are ready, then executes *callback* on resulting data. Specify ```options.withDependencies: true``` to execute ```retrieveData()``` on dependencies first.

<a name="getDependencies" href="#getDependencies">#</a> facet.**getDependencies**()

Returns the list of dependencies' ids (not the objects).

## Data cache management

<a name="isUncacheable" href="#isUncacheable">#</a> facet.**isUncacheable**()

Tests for the ```uncacheable``` option.

<a name="download" href="#download">#</a> facet.**download**()

Assuming the facet is ready, serializes data using the eventual ```options.serialize()``` method and the ```options.type``` serialization, then downloads the file. You can then put the file in ```data/cache/``` and set the facet to ```cached: true```.

## Clear facet

<a name="clear" href="#clear">#</a> facet.**clear**()

Deletes the facet's data.

<a name="clearDependencies" href="#clearDependencies">#</a> facet.**clearDependencies**()

Delete the facet's dependencies' data.
