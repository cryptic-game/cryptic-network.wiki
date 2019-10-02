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

# User-Endpoints
The key `uuid` is always the uuid of a network.

## Get a network by uuid
Endpoint: `get`  

Input:
- `uuid: UUID`  

Output:  
- `Network`

Error:
- `network_not_found`

## Get network by name
Endpoint: `name`

Input:
- `name: String`

Output:
- `Network`

Error:
- `network_not_found`

## Get all networks by device
Endpoint: `member`  

Input: 
- `device: UUID`

Output:
- `networks: [Network]`

Error: `-/-`

## Get all public networks
Endpoint: `public`  

Input: `-/-`

Output:
- `networks: [Network]`

Error: `-/-`

## Get all networks of a device where the device is the owner
Endpoint: `owner`

Input:
- `device: UUID`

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

## Accept an invitation
Endpoint: `accept`

Input:
- `uuid: UUID`

Output:
- `result: Boolean`

Error:
- `invitation_not_found`
- `no_permissions`

## Deny an invitation
Endpoint: `deny`

Input:
- `uuid: UUID`

Output:
- `result: Boolean`

Error:
- `invitation_not_found`
- `no_permissions`

## Get all invitations
Endpoint: `invitations`

Input:
- `device: UUID`

Output:
`invitations: [Invitation]`

Error:
- `no_permissions`


## Revoke an invitation
Endpoint: `revoke`

Input:
- `uuid: UUID`

Output:
- `result: Boolean`

Error:
- `invitation_not_found`
- `no_permissions`

## Get all requests
Endpoint: `requests`

Input:
- `uuid: UUID`

Output:
`requests: [Invitation]`

Error:
- `no_permissions`

## Kick device out of network
Endpoint: `kick`

Input:
- `uuid: UUID`
- `device: UUID`

Output:
- `result: Boolean`

Error:
- `no_permissions`

## Leave a network
Endpoint: `leave`

Input:
- `uuid: UUID`
- `device: UUID`

Output:
- `result: Boolean`

Error:
- `no_permissions`

## Get members of a network
Endpoint: `members`

Input:
- `uuid: UUID`

Output:
- `members: [Member]`

Error:
- `network_not_found`


# Microservice-Endpoints

## Check if device is connected to another device
Endpoint: `check`

Input:
- `source: UUID`
- `destination: UUID`

Output:
- `connected: Boolean`

Error: `-/-`

## Delete all user related information
Endpoint: `delete_user`

Input:
- `user_uuid: UUID`

Output: `-/-`

Error: `-/-`