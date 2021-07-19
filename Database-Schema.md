## Users
|   Column Name   | Data Type |      Details      |
|:---------------:|:---------:|:-----------------:|
|        Id       |  integer  |     not null, PK  |
|       Name      |   string  |      not null     |
|     Username    |   string  |      not null     |
|      Email      |   string  |      not null     |
|     OwnerId     |  integer  |        null       |
|  HashedPassword |  integer  |      not null     |
* Username: unique
* Email : unique

## RentalUnits
|      Column Name      | Data Type  |    Details   |
|:---------------------:|:----------:|:------------:|
|           Id          |   integer  | not null, PK |
|         Title         |   string   |   not null   |
|         UserId        |   integer  |  not null,FK |
|         OwnerId       |   integer  |  not null,FK |
|        Address        |   string   |   not null   |
|         State         |   string   |   not null   |
|        ZipCode        |   integer  |   not null   |
|         Rooms         |   integer  |   not null   |
|       Bathrooms       |   integer  |   not null   |
|   DistanceFromBeach   |   integer  |   not null   |
|          lat          |   decimal  |   not null   |
|          lng          |   decimal  |   not null   |
|     RentalUnitType    |   string   |   not null   |
|          Pool         |   boolean  |   not null   |
|         Price         |   decimal  |   not null   |
| RentalUnitDescription |   string   |   not null   |
* Address : unique
* UserId references Users, OwnerId references Users

## Images
|  Column Name | Data Type |    Details    |
|:------------:|:---------:|:-------------:|
|      Id      |  integer  | not null , PK |
| rentalUnitId |  integer  |  not null, FK |
|      Url     |   string  |    not null   |
* rentalUnitId references RentalUnits

## LandLord
|  Column Name | Data Type  |    Details    |
|:------------:|:----------:|:-------------:|
|      Id      |   integer  | not null , PK |
|    UserId    |   integer  |   not null,FK |
|     Name     |   string   |    not null   |
| RentalUnitId |  integer   |  not null ,FK |
* UserId references Users , RentalUnitid references Rental Units

## Reviews ( Joins Table )
|  Column Name | Data Type  |    Details    |
|:------------:|:----------:|:-------------:|
|      Id      |   integer  | not null , PK |
|    Comment   |   string   |    not null   |
|    Rating    |   integer  |    not null   |
| RentalUnitId |   integer  | not null , FK |
|    UserId    |   integer  | not null , FK |
* RentalUnitId references RentalUnits , UserId references Users

## Bookings ( Joins Table )
| Column Name | Data Type |    Details    |
|:-----------:|:---------:|:-------------:|
|     Id      |  integer  | not null , PK |
|    UserId   |  integer  | not null , FK |
|  StartDate  |  dateTime |    not null   |
|   EndDate   |  dateTime |    not null   |
| RentalUnitId|  integer  | not null , FK |
* RentalUnitId references RentalUnit , UserId references Users
