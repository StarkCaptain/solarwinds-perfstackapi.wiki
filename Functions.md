Exported Functions

  - [Enable-TrustAllCertificates](#enable-TrustAllCertificates)
  - [New-SWBasicAuthCreds](#new-SWBasicAuthCreds)
  - [New-SWSession](#new-SWSession)
  - [Get-SWEntities](#get-SWEntities)
  - [Get-SWEntityMetrics](#get-SWEntityMetrics)
  - [Get-SWMeasurement](#get-SWMeasurement)
  - [Get-SWEntityRelationships](#get-SWEntityRelationships)

# Exported Functions

## Enable-TrustAllCertificates

### SYNOPSIS
Changes the Certificate Trust policy to Trust All Certificates
### DESCRIPTION
This is a well known function that allows you connect to any URL while ignoring any certificate trust.
### EXAMPLE
Enable-TrustAllCertificates

***

## New-SWBasicAuthCreds

### SYNOPSIS
Creates a Basic Authentication Credential
### DESCRIPTION
Builds a basic authentication crendential to use against the solarwinds API. This is required to connect to SolarWinds.
You must have basic authentication enable on your IIS website for all servers that host the solarwinds website. This is not enabled by default.
### PARAMETER Username
Your username in clear text
### PARAMETER Password
Your password in clear text
### EXAMPLE
Get-BasicAuthCreds -Username 'domain\username' -Password 'P@ssw0rd'

***

## New-SWSession

### SYNOPSIS
Creates a new SolarWinds rest API session
### DESCRIPTION
Uses the invoke-restmethod to create an API session the solarwinds APIv2 interface
### PARAMETER ServerName
The solarwinds FQDN servername
### PARAMETER Credential
Accepts a single Base64Encoded Credential. Use the New-SWBasicAuthCreds Function to generate a credential
### PARAMETER ServerPort
Only required if your solarwinds website is not running on the default port of 443

***

## Get-SWEntities

### SYNOPSIS
Gets a list of entities 
### DESCRIPTION
Gets a list of entities from the entities API endpoint. Please read the list of valid paramaters for filtering. 
### PARAMETER ServerName
The solarwinds FQDN servername. 
### PARAMETER WebSession
An existing Microsoft.PowerShell.Commands.WebRequestSession. Use the New-SWSession to generate a web session
### PARAMETER Endpoint
Specify the API Endpoint Path. (entities/states/, entities/types, entities, etc...). The default is entities.
### PARAMETER ServerPort
Only required if your solarwinds website is not running on the default port of 443
### PARAMETER Offset
The offset parameter controls the starting point within the collection of resource results. 
For example, if you have a collection of 15 items to be retrieved from a resource and you specify Length=5, 
you can retrieve the entire set of results in 3 successive requests by varying the offset value: offset=0, offset=5, and offset=10. 
Note that the first item in the collection is retrieved by setting a zero offset. The Default value is 0.
### PARAMETER Length
The Length parameter controls the maximum number of items that may be returned for a single request. 
The Default value is 10. A length value of 0 will return all entities (This will take a while to process). 
### PARAMETER OrderBy
The orderBy parameter can be used to order results based on a specific attribute
### PARAMETER Sort
The Sort parameter can be used to sort results based on a specific attribute
### PARAMETER DisplayName
The displayName parameter can be used to filter results basde on the displayname attribute. Wildcards can be represented by a % sign.
### PARAMETER status
The Status parameter can be used to sort results based on the status of an object
### PARAMETER type
The Type ot instanceType parameter can be used to sort results based on the type of an object. For example you can specifcy a type of nodes to only return node entities.
### PARAMETER ShowAttributes
Shows an example of the attributes you can filter on. This parameter cannot be used with any other filter parameters. 

***

## Get-SWEntityMetrics

### SYNOPSIS
Gets a list of Entity Metrics 
### DESCRIPTION
Gets a list of Entity Metrics from the entities/metrics API endpoint. You can also retrieve current measurements for each metric
### PARAMETER ServerName
The solarwinds FQDN servername. 
### PARAMETER WebSession
An existing Microsoft.PowerShell.Commands.WebRequestSession. Use the New-SWSession to generate a web session
### PARAMETER ServerPort
Only required if your solarwinds website is not running on the default port of 443
### PARAMETER EntityId
The unique entityID of the entity you want to get metrics from. 
### PARAMETER Count
When Count is specified this will return the available measurements from each metric of the entity. A count of 1 will return the most recent measurement.

***

## Get-SWMeasurement




### SYNOPSIS
Gets measurements from a specific metric entity id
### DESCRIPTION
Gets measurements from a specific metric entity id from the metrics/ API endpoint.
### PARAMETER ServerName
The solarwinds FQDN servername. 
### PARAMETER WebSession
An existing Microsoft.PowerShell.Commands.WebRequestSession. Use the New-SWSession to generate a web session
### PARAMETER ServerPort
Only required if your solarwinds website is not running on the default port of 443
### PARAMETER EntityId
The unique entityID of the entity you want to get metrics from. 
### PARAMETER MetricId
The unique entityID of the entity you want to get metrics from. 
### PARAMETER Count
When Count is specified this will return the available measurements from each metric of the entity. A count of 1 will return the most recent measurement.
### PARAMETER Resolution
Since there is no official documentation from SolarWinds, I beleive this parameter only applies to the perfstack UI when returning measurements.
### PARAMETER StartDate
Sepecify the start date and time range to retrieve measurements from. EndDate is required with this parameter. A valid date time is required.
### PARAMETER EndDate
Sepecify the end date and time range to retrieve measurements from. StartDate is required with this parameter. A valid date time is required.

***

## Get-SWEntityRelationships

### SYNOPSIS
Gets a list of Entity relationships 
### DESCRIPTION
Gets a list of relationships from an entity such as applications, groups, hosts, datacenters, volumes, etc.
### PARAMETER ServerName
The solarwinds FQDN servername. 
### PARAMETER WebSession
An existing Microsoft.PowerShell.Commands.WebRequestSession. Use the New-SWSession to generate a web session
### PARAMETER ServerPort
Only required if your solarwinds website is not running on the default port of 443
### PARAMETER EntityId
The unique entityID of the entity you want to get metrics from. 
