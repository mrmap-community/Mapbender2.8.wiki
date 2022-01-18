# HTTP based access to mapbenders resources and services
## Mapbender client API
https://documents.geoportal.rlp.de/mediawiki/index.php/GET-Parameter
## Mobilemap API
https://documents.geoportal.rlp.de/mediawiki/index.php/Mobilemap2
## OL2 client API
https://documents.geoportal.rlp.de//mediawiki/index.php/Mod_wmc2ol.php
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
> * **description**: Filter the organizations to those that have no corresponding ckan orga. This organizations have to be created before the metadata can be synchronized.
## CKAN sync tools
### Synchronize organizations & resources
Used to sync organizations and resources from mapbender to connected ckan-instance. Is also invoked from webinterface (Admin Metadata). The synchronization maybe started by the owner of the metadata or by mapbenders root user. Syncing organizations is only possible logged in as root. Normally only the synchronization of organizations is invoked by simple http-requests. Therefor only this parameter is described bellow. If the organization does not exists in the ckan-instance, it will be created. Also an editor account will be created. The metadata, which will be exchanged later, will be owned by this editor account ("spatial data editor"). 
#### Path
https://github.com/mrmap-community/Mapbender2.8/blob/master/http/php/mod_syncCkan_server.php
#### parameters
* **name**: **operation**
> * **type**: codelist - ["syncCkanOrganizations","..."]
> * **default**: false
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_syncCkan_server.php?operation=syncCkanOrganizations
> * **description**: 
#### Path
https://github.com/mrmap-community/Mapbender2.8/blob/master/http/php/syncCkanRoot.php
#### parameters
* **name**: **syncDepartment**
> * **type**: integer
> * **default**: false
> * **example**: https://www.geoportal.rlp.de/mapbender/php/syncCkanRoot.php?syncDepartment=1458
> * **description**: Webservice to start a synchronisation between mapbender metadata and coupled ckan metadata for one organization. The webservice must be invoked by the root user (login before to get session)
## More

