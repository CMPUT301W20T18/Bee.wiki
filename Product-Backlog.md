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
| Retionale    | request ride given start and end positions                 |
| Story points | 1                                                          |
| Risk Level   | Middle                                                     |

|              | US 01.02.01                                            |
|--------------|--------------------------------------------------------|
| Description  | As a rider, I want to see current request I have open. |
| Retionale    | check current request                                  |
| Story points | 0.5                                                    |
| Risk Level   | Low                                                    |

|              | US 01.03.01                                                  |
|--------------|--------------------------------------------------------------|
| Description  | As a rider, I want to be notified if my request is accepted. |
| Retionale    | popup window for accepted request                            |
| Story points | 3                                                            |
| Risk Level   | middle                                                       |

|              | US 01.04.01                            |
|--------------|----------------------------------------|
| Description  | As a rider, I want to cancel requests. |
| Retionale    | delete current request                 |
| Story points | 2                                      |
| Risk Level   | middle                                 |

|              | US 01.05.01                                                                        |
|--------------|------------------------------------------------------------------------------------|
| Description  | As a rider, I want to be able to phone or email the driver who accepted a request. |
| Retionale    | provide driver's contact information                                               |
| Story points | 2-3                                                                                |
| Risk Level   | low                                                                                |

|              | US 01.06.01                                                                                           |
|--------------|-------------------------------------------------------------------------------------------------------|
| Description  | As a rider, I want an estimate of a fair fare to offer to drivers and I should be able to offer more. |
| Retionale    | provide price and enable to edit                                                                      |
| Story points | 2                                                                                                     |
| Risk Level   | low                                                                                                   |

|              | US 01.07.01                                                                   |
|--------------|-------------------------------------------------------------------------------|
| Description  | As a rider, I want to confirm the completion of a request and enable payment. |
| Retionale    | set current request to complete and prompt payment                            |
| Story points | 2                                                                             |
| Risk Level   | middle                                                                        |

|              | US 01.08.01                                                       |
|--------------|-------------------------------------------------------------------|
| Description  | As a rider, I want to cancel a ride before the rider picks me up. |
| Retionale    | delete an accepted request before pick up                         |
| Story points | 1                                                                 |
| Risk Level   | middle                                                            |

|              | US 1.10.01                                                  |
|--------------|-------------------------------------------------------------|
| Description  | As a rider, I want to see the driver's profile and ratings. |
| Retionale    | see driver's profile and rating                             |
| Story points | 2                                                           |
| Risk Level   | low                                                         |

|              | US 1.11.01                                                                        |
|--------------|-----------------------------------------------------------------------------------|
| Description  | As a rider, I want to rate a driver for his/her service thumbs up or thumbs down. |
| Retionale    | rate driver                                                                       |
| Story points | 1                                                                                 |
| Risk Level   | middle                                                                            |

## Status
|              | US 02.01.01                                                                       |
|--------------|-----------------------------------------------------------------------------------|
| Description  | As a rider or driver, I want to see the status of a request that I am involved in |
| Retionale    | check my request                                                                  |
| Story points | 3-5                                                                               |
| Risk Level   | middle                                                                            |

## User Profile
|              | US 03.01.01                                                                    |
|--------------|--------------------------------------------------------------------------------|
| Description  | As a user, I want a profile with a unique username and my contact information. |
| Retionale    | show my profile with unique name and contact info                              |
| Story points | 5                                                                              |
| Risk Level   | high                                                                           |

|              | US 03.02.01                                                      |
|--------------|------------------------------------------------------------------|
| Description  | As a user, I want to edit the contact information in my profile. |
| Retionale    | edit profile                                                     |
| Story points | 5-13                                                             |
| Risk Level   | high                                                             |

|              | US 03.03.01                                                                                                |
|--------------|------------------------------------------------------------------------------------------------------------|
| Description  | As a user, I want to, when a username is presented for a thing, retrieve and show its contact information. |
| Retionale    | retrieve a user's profile                                                                                  |
| Story points | 5                                                                                                        |
| Risk Level   | high                                                                                                       |

## Searching
|              | US 04.01.01                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Description  | As a driver, I want to browse and search for open requests by geo-location. |
| Retionale    | browse and redirect to target request                                       |
| Story points | 5                                                                           |
| Risk Level   | high                                                                        |

## Accepting
|              | US 05.01.01                                                                                            |
|--------------|--------------------------------------------------------------------------------------------------------|
| Description  | As a driver,  I want to accept a request I agree with and accept that offered payment upon completion. |
| Retionale    | accept offer/request                                                                                   |
| Story points | 1-2                                                                                                    |
| Risk Level   | middle                                                                                                 |

|              | US 05.02.01                                             |
|--------------|---------------------------------------------------------|
| Description  | As a driver, I want to view the current active request. |
| Retionale    | check current valid request                             |
| Story points | 1-2                                                     |
| Risk Level   | low                                                     |

|              | US 05.03.01                                                       |
|--------------|-------------------------------------------------------------------|
| Description  | As a driver, I want to be notified if my ride offer was accepted. |
| Retionale    | popup notice when offer accepted                                  |
| Story points | 1-2                                                               |
| Risk Level   | low                                                               |

## Offline behavior
|              | US 06.01.01                                                                 |
|--------------|-----------------------------------------------------------------------------|
| Description  | As an driver, I want to see requests that I already accepted while offline. |
| Retionale    | check accepted request offline                                              |
| Story points | 2-3                                                                         |
| Risk Level   | middle                                                                      |

|              | US 06.02.01                                                          |
|--------------|----------------------------------------------------------------------|
| Description  | As a rider, I want to see the current request, even if I am offline. |
| Retionale    | check request offline                                                |
| Story points | 1-2                                                                  |
| Risk Level   | middle                                                               |


## Location
|              | US 07.01.01                                                                         |
|--------------|-------------------------------------------------------------------------------------|
| Description  | As a rider, I want to specify a start and end geo locations on a map for a request. |
| Retionale    | show route on map                                                                   |
| Story points | 5                                                                                   |
| Risk Level   | high                                                                                |

|              | US 07.02.01                                                                     |
|--------------|---------------------------------------------------------------------------------|
| Description  | As a driver, I want to view start and end geo locations on a map for a request. |
| Retionale    | show route on map                                                               |
| Story points | 3                                                                               |
| Risk Level   | middle                                                                          |

## Payment
|              | US 08.01.01                                                                         |
|--------------|-------------------------------------------------------------------------------------|
| Description  | As a rider I wish to generate a QR-Bucks QR Code for my driver to scan to pay them. |
| Retionale    | generate QR code for payment                                                        |
| Story points | 2                                                                                   |
| Risk Level   | middle                                                                              |

|              | US 08.02.01                                                 |
|--------------|-------------------------------------------------------------|
| Description  | As a driver I want to scan my rider's QR-Bucks to get paid! |
| Retionale    | scan QR code                                                |
| Story points | 1                                                           |
| Risk Level   | low                                                         |
