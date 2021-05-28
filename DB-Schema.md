**Vehicle**

VIN (Primary Key)  : String

Make  : String

Model  : String

Year  : Int

Color  : String

Milage  : Double

Status  : Enum

SellingPrice  : Double

VehicleImage

VehicleVIN (Foreign Key) : String

PhotoUrl   : String

**User**

Id (Primary Key)  : Long

Authorization  : Enum

Name (could be first+last) : String

Email  : String

PhoneNumber  : Int

**History (Not a model)**

UserID (foreign key) : Long

VehicleVIN (foreign key) : String

**Inventory**

VehicleVIN (foreign key) : String

Price  : Double