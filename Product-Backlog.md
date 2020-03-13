# Story Point
The story point is counted as Fibonacci-like format: 0, 0.5, 1, 2, 3, 5, 8, 13, 20, 40, 100. in hours

# Overview
* [Requests](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#requests)
* [Status](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#status)
* [User Profile](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#user-profile)
* [Searching](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#searching)
* [Accepting](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#accepting)
* [Offline Behavior](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#offline-behavior)
* [Location](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#location)
* [Payment](https://github.com/CMPUT301W20T18/Bee/wiki/Product-Backlog#payment)


## Requests

|              | US 01.01.01                                                |
|--------------|------------------------------------------------------------|
| Description  | As a rider, I want to request rides between two locations. |
| Rationale    | request ride given start and end positions                 |
| Story points | 5                                                          |
| Risk Level   | high                                                     |
| Exception    |                                                            |

|              | US 01.02.01                                                |
|--------------|------------------------------------------------------------|
| Description  | As a rider, I want to see the current request I have open. |
| Rationale    | check current request                                      |
| Story points | 1                                                        |
| Risk Level   | Low                                                        |
| Exception    |                                                            |


|              | US 01.03.01                                                  |
|--------------|--------------------------------------------------------------|
| Description  | As a rider, I want to be notified if my request is accepted. |
| Rationale    | popup window for accepted request                            |
| Story points | 2                                                            |
| Risk Level   | low                                                       |
| Exception    |                                                              |


|              | US 01.04.01                            |
|--------------|----------------------------------------|
| Description  | As a rider, I want to cancel requests. |
| Rationale    | delete current request                 |
| Story points | 2                                      |
| Risk Level   | middle                                 |
| Exception    |                                        |


|              | US 01.05.01                                                                        |
|--------------|------------------------------------------------------------------------------------|
| Description  | As a rider, I want to be able to phone or email the driver who accepted a request. |
| Rationale    | provide driver's contact information                                               |
| Story points | 2-3                                                                                |
| Risk Level   | low                                                                                |
| Exception    |                                                                                    |

|              | US 01.06.01                                                                                           |
|--------------|-------------------------------------------------------------------------------------------------------|
| Description  | As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more. |
| Rationale    | provide price and enable to edit                                                                      |
| Story points | 2                                                                                                     |
| Risk Level   | low                                                                                                   |
| Exception    |                                                                                    |

|              | US 01.07.01                                                                   |
|--------------|-------------------------------------------------------------------------------|
| Description  | As a rider, I want to confirm the completion of a request and enable payment. |
| Rationale    | set current request to complete and prompt payment                            |
| Story points | 2                                                                             |
| Risk Level   | middle                                                                        |
| Exception    |                                                                                    |

|              | US 01.08.01                                                       |
|--------------|-------------------------------------------------------------------|
| Description  | As a rider, I want to cancel a ride before the rider picks me up. |
| Rationale    | delete an accepted request before pick up                         |
| Story points | 2                                                                 |
| Risk Level   | middle                                                            |
| Exception    |                                                                                    |

|              | US 1.10.01                                                  |
|--------------|-------------------------------------------------------------|
| Description  | As a rider, I want to see the driver's profile and ratings. |
| Rationale    | see driver's profile and rating                             |
| Story points | 2                                                           |
| Risk Level   | low                                                         |
| Exception    |                                                                                    |

|              | US 1.11.01                                                                        |
|--------------|-----------------------------------------------------------------------------------|
| Description  | As a rider, I want to rate a driver for his/her service thumbs up or thumbs down. |
| Rationale    | rate driver                                                                       |
| Story points | 2                                                                                 |
| Risk Level   | middle                                                                            |
| Exception    |                                                                                    |

## Status
|              | US 02.01.01                                                                       |
|--------------|-----------------------------------------------------------------------------------|
| Description  | As a rider or driver, I want to see the status of a request that I am involved in |
| Rationale    | check my request                                                                  |
| Story points | 3                                                                               |
| Risk Level   | middle                                                                            |
| Exception    |                                                                                    |

## User Profile
|              | US 03.01.01                                                                      |
|--------------|----------------------------------------------------------------------------------|
| Description  | As a user, I want a profile with a unique username and my contact information.   |
| Rationale    | show my profile with a unique name and contact info                              |
| Story points | 5                                                                                |
| Risk Level   | high                                                                             |
| Exception    |not showing current user, username already taken
                                                                                    |

|              | US 03.02.01                                                      |
|--------------|------------------------------------------------------------------|
| Description  | As a user, I want to edit the contact information in my profile. |
| Rationale    | edit profile                                                     |
| Story points | 5-13                                                             |
| Risk Level   | high                                                             |
| Exception    | user inputs invalid email or phone number                                                                                  |

|              | US 03.03.01                                                                                                |
|--------------|------------------------------------------------------------------------------------------------------------|
| Description  | As a user, I want to, when a username is presented for a thing, retrieve and show its contact information. |
| Rationale    | retrieve a user's profile                                                                                  |
| Story points | 5                                                                                                        |
| Risk Level   | high                                                                                                       |
| Exception    |                                                                                    |

## Searching
|              | US 04.01.01                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Description  | As a driver, I want to browse and search for open requests by geo-location. |
| Rationale    | browse and redirect to target request                                       |
| Story points | 5                                                                           |
| Risk Level   | high                                                                        |
| Exception    |                                                                                    |

## Accepting
|              | US 05.01.01                                                                                            |
|--------------|--------------------------------------------------------------------------------------------------------|
| Description  | As a driver,  I want to accept a request I agree with and accept that offered payment upon completion. |
| Rationale    | accept offer/request                                                                                   |
| Story points | 1-2                                                                                                   |
| Risk Level   | middle                                                                                                 |
| Exception    |                                                                                    |

|              | US 05.02.01                                               |
|--------------|-----------------------------------------------------------|
| Description  | As a driver, I want to view the currently active request. |
| Rationale    | check current valid request                               |
| Story points | 1-2                                                       |
| Risk Level   | low                                                       |
| Exception    |                                                                                    |

|              | US 05.03.01                                                       |
|--------------|-------------------------------------------------------------------|
| Description  | As a driver, I want to be notified if my ride offer was accepted. |
| Rationale    | popup notice when offer accepted                                  |
| Story points | 1-2                                                               |
| Risk Level   | low                                                               |
| Exception    |                                                                                    |

## Offline behaviour
|              | US 06.01.01                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Description  | As a driver, I want to see requests that I already accepted while offline. |
| Rationale    | check accepted request offline                                              |
| Story points | 2-3                                                                         |
| Risk Level   | middle                                                                      |
| Exception    |                                                                                    |

|              | US 06.02.01                                                          |
|--------------|----------------------------------------------------------------------|
| Description  | As a rider, I want to see the current request, even if I am offline. |
| Rationale    | check request offline                                                |
| Story points | 1-2                                                                  |
| Risk Level   | middle                                                               |
| Exception    |                                                                                    |


## Location
|              | US 07.01.01                                                                         |
|--------------|-------------------------------------------------------------------------------------|
| Description  | As a rider, I want to specify a start and end geo-locations on a map for a request. |
| Rationale    | show route on map                                                                   |
| Story points | 5                                                                                   |
| Risk Level   | high                                                                                |
| Exception    |                                                                                    |

|              | US 07.02.01                                                                     |
|--------------|---------------------------------------------------------------------------------|
| Description  | As a driver, I want to view start and end geo-locations on a map for a request. |
| Rationale    | show route on map                                                               |
| Story points | 3                                                                               |
| Risk Level   | middle                                                                          |
| Exception    |                                                                                    |

## Payment
|              | US 08.01.01                                                                         |
|--------------|-------------------------------------------------------------------------------------|
| Description  | As a rider I wish to generate a QR-Bucks QR Code for my driver to scan to pay them. |
| Rationale    | generate QR code for payment                                                        |
| Story points | 4                                                                                   |
| Risk Level   | middle                                                                              |
| Exception    |                                                                                    |

|              | US 08.02.01                                                 |
|--------------|-------------------------------------------------------------|
| Description  | As a driver I want to scan my rider's QR-Bucks to get paid! |
| Rationale    | scan QR code                                                |
| Story points | 4                                                           |
| Risk Level   | low                                                         |
| Exception    | Rider's QR code is invalid                                   |
