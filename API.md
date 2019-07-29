# Models

## UUID
An normal uuid version 4.

## Network
- `uuid: UUID`
- `hidden: Boolean` whether the network is public or private
- `owner: UUID` the owner of the network
- `name: String` name of the network

## Member
- `uuid: UUID`
- `network: UUID` 
- `device: UUID`

## Invitation
- `uuid: UUID`
- `network: UUID`
- `device: UUID` 
- `request: Boolean` whether it is a join request or invitation

# Endpoints

## Get all networks by device
Endpoint: `member`  

Input: 
- `device: UUID`

Output:
- `networks: [Network]`

Error: `-/-`

## Get a specific network
Endpoint: `get`  

Input:
- `uuid: UUID`  

Output:  
- `Network`

Error: `-/-`

## Get all public networks
Endpoint: `public`  

Input: `-/-`

Output:
- `networks: [Network]`

Error: `-/-`

## Create a network
Endpoint: `create`

Input:
- `device: UUID`
- `name: String`
- `hidden: Boolean`

Output:
- `Network`

Error:
- `maximum_networks_reached`
- `no_permissions`

## Delete a network
Endpoint: `delete`

Input:
- `uuid: UUID`

Output:
- `result: Boolean`

Error:
- `network_not_found`

## Invite device to network
Endpoint: `invite`

Input:
- `uuid: UUID`
- `device: UUID`

Output:
- `Invitation`

Error:
- `network_not_found`
- `no_permissions`

## Join request to network
Endpoint: `request`

Input:
- `uuid: UUID`
- `device: UUID`

Output:
- `Invitation`

Error:
- `network_not_found`
- `no_permissions`

## WORK IN PROGRESS..
Wait for the upcoming documentation