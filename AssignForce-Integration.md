# AssignForce Integration

### What is AssignForce?
AssignForce is a REST service internal to Revature, which bears endpoints exposing information relevant to particular Revature batches. 

### How was it used?
By making a single call to the API's /batch endpoint, all batches were returned in JSON format. These batches were cycled through and parsed into DTOs, which were then assimilated into BAM Batch objects, and saved. 

### Link to Diagram:
https://drive.google.com/open?id=0B4saYsTJ2U_3M1JKSFJPNnpPMHM

### AssignForce API Address:
http://assignforce.revaturelabs.com/api/v2/(batch/trainer/curriculum/etc.)


