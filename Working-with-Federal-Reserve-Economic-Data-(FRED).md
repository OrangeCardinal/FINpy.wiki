The methods in this class largely belong to two categories. The first, are direct mappings to api calls and convenience methods designed to allow people not as familiar with the data to use it quickly and easily. 
## Using core API methods

### Get a list of available sources
    fred = FederalReserveEconomicData()
    api_response = fred.sources()
    for source in api_response['sources']:
        print(source.keys())
        source_desc = "ID #{0} - {1}".format(source['id'], source['name'])
        print(source_desc)

### Next
