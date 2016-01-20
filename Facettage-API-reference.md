## Facets management

<a name="newFacet" href="#newFacet">#</a> Facettage.**newFacet**(*id*, *options*)

Creates a facet and stores it in the *Facettage* object where it can be retrieved by its *id*.

Available options:
* *options.data*: sets data to a js/json object so that it can be <a href="#obtain-data-from-ram">obtained from RAM</a>
* *options.cached*: set to <code>true</code> so that data can be <a href="#obtain-data-from-cache">obtained from cache</a>. It requires to have the file in **data/cache/** (see how to obtain the right file in <a href="http://medialab.github.io/Facettage/examples/05.html">examples</a>).
* *options.dependencies*: you have to set it to an Array of facet ids (strings) when these facets are used in <code>compute()</code> method.
* *options.compute*: set to a function returning the data so that it can be <a href="#obtain-data-from-computation">obtained from computation</a>.
* *option.type*: default to <code>'json'</code>. Set to <code>'csv'</code>, <code>'tsv'</code> or <code>'text'</code> to use a specific serialization / unserialization method when generating and reading the **cache file**. Will generate an error if the data cannot be properly represented by the chosen format.
* *option.serialize*: method used to transform data into a cached file (before format serialization related to *option.type*)
* *option.unserialize*: method used to transform the cached file into data (after format unserialization related to *option.type*)
* *options.uncacheable*: set to <code>true</code> so that data are not downloaded on <code>Facettage.downloadCacheables()</code>
* *options.ephemeral*: set to <code>true</code> so that facet is cleared after use

Examples of 3 ways to create a facet:
<pre>// Facet from data
var facet = Facettage.newFacet('jedi', {
  data: {name: 'Anakin Skywalker'}
});</pre>

<pre>// Facet from file. This example requires the proper CSV file in the data cache.
var facet = Facettage.newFacet('jedi', {
  cached: true,
  type: 'csv'
});</pre>

<pre>// Facet from function
var facet = Facettage.newFacet('jedi', {
  compute: function(){ return {name: 'Anakin Skywalker'}; }
});</pre>

<a name="deleteFacet" href="#deleteFacet">#</a> Facettage.**deleteFacet**()

<a name="getFacet" href="#getFacet">#</a> Facettage.**getFacet**()

<a name="requireFacet" href="#requireFacet">#</a> Facettage.**requireFacet**()

<a name="getFacetList" href="#getFacetList">#</a> Facettage.**getFacetList**()

## Other *Facettage* methods

<a name="getFacetCacheURL" href="#getFacetCacheURL">#</a> Facettage.**getFacetCacheURL**()

<a name="getFacetCacheName" href="#getFacetCacheName">#</a> Facettage.**getFacetCacheName**()

<a name="downloadCacheables" href="#downloadCacheables">#</a> Facettage.**downloadCacheables**()

# Methods of facets

## Automatic

<a name="retrieveData" href="#retrieveData">#</a> facet.**retrieveData**(*callback*)

## Obtain data from RAM

<a name="isReady" href="#isReady">#</a> facet.**isReady**()

<a name="getData" href="#getData">#</a> facet.**getData**()

<a name="callData" href="#callData">#</a> facet.**callData**(*callback*)

## Obtain data from cache

<a name="isCached" href="#isCached">#</a> facet.**isCached**()

<a name="loadData" href="#loadData">#</a> facet.**loadData**(*callback*, *options*)

## Obtain data from computation

<a name="areDependenciesReady" href="#areDependenciesReady">#</a> facet.**areDependenciesReady**()

<a name="computeData" href="#computeData">#</a> facet.**computeData**(*callback*, *options*)

<a name="getDependencies" href="#getDependencies">#</a> facet.**getDependencies**()

## Data cache management

<a name="isUncacheable" href="#isUncacheable">#</a> facet.**isUncacheable**()

<a name="download" href="#download">#</a> facet.**download**()

## Clear facet

<a name="clear" href="#clear">#</a> facet.**clear**()

<a name="clearDependencies" href="#clearDependencies">#</a> facet.**clearDependencies**()

