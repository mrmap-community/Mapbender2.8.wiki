# HTTP based access to mapbenders resources and services
## SearchInterface
https://documents.geoportal.rlp.de//mediawiki/index.php/SearchInterface
## Information about organizations
### List of all organizations
Used to generate Organization view. It also shows how many resources are published.
#### Path
https://github.com/mrmap-community/Mapbender2.8/blob/master/http/php/mod_showOrganizationList.php
#### parameters
* **name**: **orderBy**
> * **type**: codelist - ["rank","id","title"]
> * **default**: rank
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOrganizationList.php?orderBy=id
> * **description**: Used to generate Organization view. It also shows how many resources are published.
### Single organization
#### Path
https://github.com/mrmap-community/Mapbender2.8/blob/master/http/php/mod_showOrganizationInfo.php
#### parameters
* **name**: **id**
> * **type**: integer
> * **default**: 
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOrganizationInfo.php?id=61
* **name**: **uuid**
> * **type**: uuid
> * **default**: 
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOrganizationInfo.php?uuid=b3ec97ba-34ad-459f-96be-074a6a0641fe
* **name**: **outputFormat**
> * **type**: codelist - ["iso19139","ckan"]
> * **default**: "iso19139"
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOrganizationInfo.php?id=61&outputFormat=ckan
### List of all organizations which publish resources with opendata compatible licenses
#### Path
https://github.com/mrmap-community/Mapbender2.8/blob/master/http/php/mod_showOpenDataOrganizations.php
#### parameters
* **name**: **showOnlyDatasetMetadata**
> * **type**: boolean
> * **default**: true
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOpenDataOrganizations.php?showOnlyDatasetMetadata=true
> * **description**: Filter the resources to those that have real dataset metadata. Otherwise dataset metadata will also be synthesized from layer metadata.
* **name**: **showOnlyUnlinkedOrganizations**
> * **type**: boolean
> * **default**: false
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOpenDataOrganizations.php?showOnlyUnlinkedOrganizations=true
> * **description**: Filter the organizations to those that have no corresponding ckan orga. This otrganisations have to be created before the metadata can be synchronized.
## CKAN sync tools
## More

