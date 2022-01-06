# HTTP based access to mapbenders resources and services
## SearchInterface
https://documents.geoportal.rlp.de//mediawiki/index.php/SearchInterface
## Information about organizations
### List
Used to generate Organization view. It also shows how many resources are published.
#### Path
/php/mod_showOrganizationList.php
#### parameters
* **name**: **orderBy**
> * **type**: codelist - ["rank","id","title"]
> * **default**: rank
> * **example**: https://www.geoportal.rlp.de/mapbender/php/mod_showOrganizationList.php?orderBy=id
> * **description**: Used to generate Organization view. It also shows how many resources are published.
### Single organization
#### Path
/php/mod_showOrganizationInfo.php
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
## CKAN sync tools
## More

