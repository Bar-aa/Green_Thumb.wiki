#  1. Crops.js
### 1.1. **Get Requst**
 ### **Test1**  if User admin
***

**API**
 http://localhost:4400/Green_Thumb/crops    
***
 
 
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MTQzOSwiZXhwIjoxNzE4MzY1MDM5fQ.zN_K9d8WOUwY8UhTF7D-wNsqqXaZo6QH6EtvOzluMiY
````
**Response**
````
[
    {
        "crop_id": 1,
        "plot_id": 1,
        "name": "Tomato",
        "planting_date": "2024-02-29T22:00:00.000Z",
        "expected_harvest_date": "2024-05-31T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 2,
        "plot_id": 2,
        "name": "Cucumber",
        "planting_date": "2024-04-14T21:00:00.000Z",
        "expected_harvest_date": "2024-07-14T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 3,
        "plot_id": 3,
        "name": "Lettuce",
        "planting_date": "2024-05-09T21:00:00.000Z",
        "expected_harvest_date": "2024-08-09T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 4,
        "plot_id": 4,
        "name": "Pepper",
        "planting_date": "2024-03-19T22:00:00.000Z",
        "expected_harvest_date": "2024-06-19T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 5,
        "plot_id": 5,
        "name": "Carrot",
        "planting_date": "2024-03-31T22:00:00.000Z",
        "expected_harvest_date": "2024-06-30T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 6,
        "plot_id": 6,
        "name": "Onion",
        "planting_date": "2024-05-04T21:00:00.000Z",
        "expected_harvest_date": "2024-08-04T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 7,
        "plot_id": 7,
        "name": "Potato",
        "planting_date": "2024-03-24T22:00:00.000Z",
        "expected_harvest_date": "2024-06-24T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 8,
        "plot_id": 8,
        "name": "Spinach",
        "planting_date": "2024-04-09T22:00:00.000Z",
        "expected_harvest_date": "2024-07-09T21:00:00.000Z",
        "activity": "active"
    },
    {
        "crop_id": 9,
        "plot_id": 9,
        "name": "Broccoli",
        "planting_date": "2024-05-14T21:00:00.000Z",
        "expected_harvest_date": "2024-08-14T21:00:00.000Z",
        "activity": "active"
    }
]
````

 ### **Test2** if User volunteer
***

**API**
 http://localhost:4400/Green_Thumb/crops     
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjE1NDcsImV4cCI6MTcxODM2NTE0N30.DyY5LioGjYNZN6GQhw4Rs7j0769xKZbX7wZFtngJSBQ
````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test3** Without Token
***

**API**
 http://localhost:4400/Green_Thumb/crops     
***
  
**Header**
````
Empty    
````
**Response**
````
{
    "message": "Access token required"
}
````
### 1.2. **Get Requst By name item**
 ### **Test1** if User admin
***

**API**
 http://localhost:4400/Green_Thumb/Crops/Tomato   
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MTc1MCwiZXhwIjoxNzE4MzY1MzUwfQ.614dKKTuFnWvyM1ec5dD-dFQxpImIQY5phmi9sNp8ko
````
**Response**
````
{
    "crop_id": 1,
    "plot_id": 1,
    "name": "Tomato",
    "planting_date": "2024-02-29T22:00:00.000Z",
    "expected_harvest_date": "2024-05-31T21:00:00.000Z",
    "activity": "active"
}
````
### **Test2** if User admin but item not found
***

**API**
 http://localhost:4400/Green_Thumb/Crops/Tomato   
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MTc1MCwiZXhwIjoxNzE4MzY1MzUwfQ.614dKKTuFnWvyM1ec5dD-dFQxpImIQY5phmi9sNp8ko
````
**Response**
````
{
    "message": "Crop not found"
}
````
### **Test3** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crops/Tomato  
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjE5MTUsImV4cCI6MTcxODM2NTUxNX0.wdzYVFXjdDLy6b_TnFOn5lrSMSC_fqvs98CqM0ZO7O0
````
**Response**
````
{
    "crop_id": 1,
    "plot_id": 1,
    "name": "Tomato",
    "planting_date": "2024-02-29T22:00:00.000Z",
    "expected_harvest_date": "2024-05-31T21:00:00.000Z",
    "activity": "active"
}
````
### **Test4** if invalid param
***

**API**
http://localhost:4400/Green_Thumb/Crops/1  
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
{
    "message": "Crop not found"
}
````
### 1.3. **POST Requst**
###  **Test1** if User admin
***

**API**
 http://localhost:4400/Green_Thumb/Crops 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2Mjc5NywiZXhwIjoxNzE4MzY2Mzk3fQ.TKtBe6yPxFcX-ca9Sb0NAAviE1CqcOzj0_Dfn4Mh9xg
````
**Body**
````
{
    "plot_id": 2,
    "name": "Hamza",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
**Response**
````
{
    "plot_id": 2,
    "name": "Hamza",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crops 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjI4ODAsImV4cCI6MTcxODM2NjQ4MH0.110wyHTfMrPkYKI1h9Ds6cvVwFXYxlyfIp2jBmYx0hk
````
**Body**
````
{
    "plot_id": 2,
    "name": "sali",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
**Response**
````
{
    "plot_id": 2,
    "name": "sali",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
### **Test3** if User volunteer
***

**API**
 http://localhost:4400/Green_Thumb/Crops 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjI5NjcsImV4cCI6MTcxODM2NjU2N30.iYglvLYVumOmavDsp5cm33iFH2jEEEp_2MKX5soSuac
````
**Body**
````
{
    "plot_id": 2,
    "name": "sali",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
**Response**
````
{
    "message": "Access denied"
}
````
### **Test4** if Foregn key validation
***

**API**
 http://localhost:4400/Green_Thumb/Crops 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MzAyNCwiZXhwIjoxNzE4MzY2NjI0fQ.OImsAGjM7rVsZQbDBeF7S2myOCEVoiFdfsTCC35uOeY
````
**Body**
````
{
    "plot_id": 15,
    "name": "sali",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
}
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 15,
            "msg": "Plot ID does not exist in the database",
            "path": "plot_id",
            "location": "body"
        }
    ]
}
````
### **Test5** if name validation
***

**API**
 http://localhost:4400/Green_Thumb/Crops 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MzAyNCwiZXhwIjoxNzE4MzY2NjI0fQ.OImsAGjM7rVsZQbDBeF7S2myOCEVoiFdfsTCC35uOeY
````
**Body**
````

    {
    "plot_id": 1,
    "name": 1,
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": "water"
   }

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 1,
            "msg": "Name must be a string",
            "path": "name",
            "location": "body"
        }
    ]
}
````
### 1.4. **PUT Requst**
 ### **Test1** if User admin
***

**API**
 http://localhost:4400/Green_Thumb/Crops/3
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2MzAyNCwiZXhwIjoxNzE4MzY2NjI0fQ.OImsAGjM7rVsZQbDBeF7S2myOCEVoiFdfsTCC35uOeY
````
**Body**
````
{
    "plot_id": 2,
    "name": "HI",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
true
````
 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crops/3
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM2NjMsImV4cCI6MTcxODM2NzI2M30.YXV1ycIhR2wP3VMwWWi4bCfsZbuINX8nIQx1Rx9KUIs
````
**Body**
````
{
    "plot_id": 2,
    "name": "lamaa",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
true
````
###  **Test3** if User volunteer
***

**API**
 http://localhost:4400/Green_Thumb/Crops/3
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Body**
````
{
    "plot_id": 2,
    "name": "lamaa",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if name and foregn key validation 
***

**API**
 http://localhost:4400/Green_Thumb/Crops/3
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM5MjMsImV4cCI6MTcxODM2NzUyM30.TlGuUaHk_x_R-dLugdiXf8HD2oECq7jSfw_x0mz3eg4
````
**Body**
````
{
    "plot_id": 20,
    "name": 5,
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 20,
            "msg": "Plot ID does not exist in the database",
            "path": "plot_id",
            "location": "body"
        },
        {
            "type": "field",
            "value": 5,
            "msg": "Name must be a string",
            "path": "name",
            "location": "body"
        }
    ]
}
````

### **Test5** not found item 
***

**API**
 http://localhost:4400/Green_Thumb/Crops/20
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM5MjMsImV4cCI6MTcxODM2NzUyM30.TlGuUaHk_x_R-dLugdiXf8HD2oECq7jSfw_x0mz3eg4
````
**Body**
````
{
    "plot_id": 20,
    "name": 5,
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "20",
            "msg": "Crop ID does not exist in the database",
            "path": "cropID",
            "location": "params"
        }
    ]
}
````
### **Test6** if invalid param
***

**API**
 http://localhost:4400/Green_Thumb/Crops/k
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM5MjMsImV4cCI6MTcxODM2NzUyM30.TlGuUaHk_x_R-dLugdiXf8HD2oECq7jSfw_x0mz3eg4
````
**Body**
````
{
    "plot_id": 1,
    "name": "Onion",
    "planting_date": "2024-03-31T21:00:00.000Z",
    "expected_harvest_date": "2024-06-14T21:00:00.000Z",
    "activity": ""
}
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "k",
            "msg": "Crop ID must be an integer",
            "path": "cropID",
            "location": "params"
        },
        {
            "type": "field",
            "value": "k",
            "msg": "Crop ID does not exist in the database",
            "path": "cropID",
            "location": "params"
        }
    ]
}
````
### 1.5. **DELETE Requst**
 ### **Test1** if User admin
***

**API**
http://localhost:4400/Green_Thumb/Crops/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````

**Response**
````
{
    "message": "Crop deleted successfully"
}
````
 ### **Test2** if User member
***

**API**
http://localhost:4400/Green_Thumb/Crops/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjQzNzgsImV4cCI6MTcxODM2Nzk3OH0.ikLKh1mkl8rlOC6D_r_M87CpBe1Z19kP-JM9VTMthFQ
````

**Response**
````
{
    "message": "Crop deleted successfully"
}
````
### **Test3** if User volunteer
***

**API**
http://localhost:4400/Green_Thumb/Crops/9
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjQ0OTIsImV4cCI6MTcxODM2ODA5Mn0.oMsC9PHpClmYjvaizV9ymqfj_dcx3wlEAWQS4n56gsE
````

**Response**
````
{
    "message": "Access denied"
}
````
### **Test4** if item not found
***

**API**
http://localhost:4400/Green_Thumb/Crops/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjQzNzgsImV4cCI6MTcxODM2Nzk3OH0.ikLKh1mkl8rlOC6D_r_M87CpBe1Z19kP-JM9VTMthFQ
````

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "10",
            "msg": "Crop ID does not exist in the database",
            "path": "cropID",
            "location": "params"
        }
    ]
}
````
 # 2. VolunteerRoutes.js
### 2.1. **Get Requst**
 ### **Test1** without token
***

**API**
 localhost:4400/Green_Thumb/Volunteer    
***
  
**Header**
````
empty       

````
**Response**
````
{
    "message": "Access token required"
}
````


 ### **Test2** if User admin
***

**API**
 localhost:4400/Green_Thumb/Volunteer 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NTEwOCwiZXhwIjoxNzE4MzY4NzA4fQ.mfO98rT_ijhdhGAy_AxwXzTk3R_HPeDNkpgzrjzutLc
````
**Response**
````
[
    {
        "volunteer_id": 1,
        "user_id": 3,
        "garden_id": 1,
        "event_date": "2024-06-19T21:00:00.000Z",
        "team": "Team A",
        "email": "khaled_vol@example.com",
        "name": "khaled",
        "phone_number": "123-456-7890"
    },
    {
        "volunteer_id": 2,
        "user_id": 9,
        "garden_id": 2,
        "event_date": "2024-06-20T21:00:00.000Z",
        "team": "Team B",
        "email": "mona_vol@example.com",
        "name": "mona",
        "phone_number": "098-765-4321"
    },
    {
        "volunteer_id": 3,
        "user_id": 10,
        "garden_id": 4,
        "event_date": "2024-06-23T21:00:00.000Z",
        "team": "Team E",
        "email": "Samaa_vol@example.com",
        "name": "Samaa",
        "phone_number": "555-666-7777"
    },
    {
        "volunteer_id": 4,
        "user_id": 11,
        "garden_id": 5,
        "event_date": "2024-06-24T21:00:00.000Z",
        "team": "Team F",
        "email": "Noor_vol@example.com",
        "name": "Noor",
        "phone_number": "888-999-0000"
    }
]
````
 ### **Test3** if user volunteer 
***

**API**
 localhost:4400/Green_Thumb/Volunteer   
***
  
**Header**
````
Authorization      
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjUxNzksImV4cCI6MTcxODM2ODc3OX0.T4Wsea_Qtq7A2ADc3pdUcMPpw7MAzt-XVq6KzRKBDnI
````
**Response**
````
[
    {
        "volunteer_id": 1,
        "user_id": 3,
        "garden_id": 1,
        "event_date": "2024-06-19T21:00:00.000Z",
        "team": "Team A",
        "email": "khaled_vol@example.com",
        "name": "khaled",
        "phone_number": "123-456-7890"
    },
    {
        "volunteer_id": 2,
        "user_id": 9,
        "garden_id": 2,
        "event_date": "2024-06-20T21:00:00.000Z",
        "team": "Team B",
        "email": "mona_vol@example.com",
        "name": "mona",
        "phone_number": "098-765-4321"
    },
    {
        "volunteer_id": 3,
        "user_id": 10,
        "garden_id": 4,
        "event_date": "2024-06-23T21:00:00.000Z",
        "team": "Team E",
        "email": "Samaa_vol@example.com",
        "name": "Samaa",
        "phone_number": "555-666-7777"
    },
    {
        "volunteer_id": 4,
        "user_id": 11,
        "garden_id": 5,
        "event_date": "2024-06-24T21:00:00.000Z",
        "team": "Team F",
        "email": "Noor_vol@example.com",
        "name": "Noor",
        "phone_number": "888-999-0000"
    }
]
````
 ### **Test4** if user member
***

**API**
 localhost:4400/Green_Thumb/Volunteer    Get All Volunteer
***
  
**Header**
````
 Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM2NjMsImV4cCI6MTcxODM2NzI2M30.YXV1ycIhR2wP3VMwWWi4bCfsZbuINX8nIQx1Rx9KUIs
````
**Response**
````
{
    "message": "Access denied"
}
````

 ### **Test5** if User author 
***

**API**
 localhost:4400/Green_Thumb/Volunteer   
***
  
**Header**
````
 Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM2NjMsImV4cCI6MTcxODM2NzI2M30.YXV1ycIhR2wP3VMwWWi4bCfsZbuINX8nIQx1Rx9KUIs      

````
**Response**
````
{
    "message": "Access denied"
}
````
### 2.2. **Get Requst by date**
 ### **Test1** if User admin
***

**API**
 localhost:4400/Green_Thumb/Volunteer/date/2024-06-20   
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
[
    {
        "volunteer_id": 1,
        "user_id": 3,
        "garden_id": 1,
        "event_date": "2024-06-19T21:00:00.000Z",
        "team": "Team A",
        "email": "khaled_vol@example.com",
        "name": "khaled",
        "phone_number": "123-456-7890"
    }
]
````
 ### **Test2** if User volunteer
***

**API**
 localhost:4400/Green_Thumb/Volunteer/date/2024-06-20  
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Response**
````
[
    {
        "volunteer_id": 1,
        "user_id": 3,
        "garden_id": 1,
        "event_date": "2024-06-19T21:00:00.000Z",
        "team": "Team A",
        "email": "khaled_vol@example.com",
        "name": "khaled",
        "phone_number": "123-456-7890"
    }
]
````

### **Test3** if User partenr
***

**API**
 localhost:4400/Green_Thumb/Volunteer/date/2024-06-20  
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzNjU3MzYsImV4cCI6MTcxODM2OTMzNn0.qMAm0rwkgEz7ztpAbsXLTRvf0pT42y-MgUDrHVl2JGI
````
**Response**
````
{
    "message": "Access denied"
}
````

### **Test4** if date not found
***

**API**
 localhost:4400/Green_Thumb/Volunteer/date/2024-06-01
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
{
    "message": "Volunteer not found"
}
````

### **Test5** if invalid param
***

**API**
 localhost:4400/Green_Thumb/Volunteer/date/h 
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "h",
            "msg": "Date must be a valid ISO 8601 date",
            "path": "Date",
            "location": "params"
        }
    ]
}
````

### 2.3. **Get Requst get volunteer by id**
 ### **Test1** if User admin
***

**API**
 localhost:4400/Green_Thumb/Volunteer/2  
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
{
    "volunteer_id": 2,
    "user_id": 9,
    "garden_id": 2,
    "event_date": "2024-06-20T21:00:00.000Z",
    "team": "Team B",
    "email": "mona_vol@example.com",
    "name": "mona",
    "phone_number": "098-765-4321"
}
````
 ### **Test2** if User volunteer
***

**API**
 localhost:4400/Green_Thumb/Volunteer/2
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Response**
````
{
    "volunteer_id": 2,
    "user_id": 9,
    "garden_id": 2,
    "event_date": "2024-06-20T21:00:00.000Z",
    "team": "Team B",
    "email": "mona_vol@example.com",
    "name": "mona",
    "phone_number": "098-765-4321"
}
````

### **Test3** if User member
***

**API**
localhost:4400/Green_Thumb/Volunteer/1 
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM2NjMsImV4cCI6MTcxODM2NzI2M30.YXV1ycIhR2wP3VMwWWi4bCfsZbuINX8nIQx1Rx9KUIs
````
**Response**
````
{
    "message": "Access denied"
}
````

### **Test4** not found volunteer
***

**API**
 localhost:4400/Green_Thumb/Volunteer/10
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Response**
````
{
    "message": "Volunteer not found"
}
````

### **Test5** if invalid param
***

**API**
localhost:4400/Green_Thumb/Volunteer/hh
***
  
**Header**
````
Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "hh",
            "msg": "Volunteer ID must be an integer",
            "path": "id",
            "location": "params"
        }
    ]
}
````

### 2.4. **Get Requst --get vlolunteer by name**

 ### **Test1** if User admin
***

**API**
localhost:4400/Green_Thumb/Volunteer/name/Samaa
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````
[
    {
        "volunteer_id": 3,
        "user_id": 10,
        "garden_id": 4,
        "event_date": "2024-06-23T21:00:00.000Z",
        "team": "Team E",
        "email": "Samaa_vol@example.com",
        "name": "Samaa",
        "phone_number": "555-666-7777"
    }
]
````
 ### **Test2** if user volunteer 
***

**API**
 localhost:4400/Green_Thumb/Volunteer/name/Samaa
***
  
**Header**
````
Authorization      
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Response**
````
[
    {
        "volunteer_id": 3,
        "user_id": 10,
        "garden_id": 4,
        "event_date": "2024-06-23T21:00:00.000Z",
        "team": "Team E",
        "email": "Samaa_vol@example.com",
        "name": "Samaa",
        "phone_number": "555-666-7777"
    }
]
````
 ### **Test3** if user partener 
***

**API**
 localhost:4400/Green_Thumb/Volunteer/name/Samaa
***
  
**Header**
````
 Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzNjU3MzYsImV4cCI6MTcxODM2OTMzNn0.qMAm0rwkgEz7ztpAbsXLTRvf0pT42y-MgUDrHVl2JGI
````
**Response**
````
{
    "message": "Access denied"
}
````

 ### **Test4** if not found volunteer 
***

**API**
 localhost:4400/Green_Thumb/Volunteer/name/salma
***
  
**Header**
````
 Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo     

````
**Response**
````
{
    "message": "Volunteer not found"
}
````
 ### **Test5** invalid param
***

**API**
localhost:4400/Green_Thumb/Volunteer/name/1
***
  
**Header**
````
 Authorization    
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo     

````
**Response**
````
{
    "message": "Volunteer not found"
}
````

### 2.5. **DELETE Requst**
 ### **Test1** if User admin
***

**API**
localhost:4400/Green_Thumb/Volunteer/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MDk0MSwiZXhwIjoxNzE4Mzc0NTQxfQ.VGhPeyFRkJHscHSj125_BPQ51Hy3_7xfj9DyamrggWI
````

**Response**
````
{
    "message": "Volunteer deleted successfully"
}
````
 ### **Test2** if User volunteer
***

**API**
localhost:4400/Green_Thumb/Volunteer/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzEwMDMsImV4cCI6MTcxODM3NDYwM30.9cj-bI-RW2xi7UuKNrRbTT3GlrOPZrWuFs-EnNNntaQ
````

**Response**
````
{
    "message": "Access denied"
}
````
### **Test3** if volunteer not found
***

**API**
localhost:4400/Green_Thumb/Volunteer/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MTA3MywiZXhwIjoxNzE4Mzc0NjczfQ.xn1FOAHEf20oYrG8p8_ZYqNJU6TMskz_emFJM3P8PmI
````

**Response**
````
{
    "message": "Volunteer not found"
}
````
### **Test4** if invaled param
***

**API**
localhost:4400/Green_Thumb/Volunteer/hh
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MTA3MywiZXhwIjoxNzE4Mzc0NjczfQ.xn1FOAHEf20oYrG8p8_ZYqNJU6TMskz_emFJM3P8PmI
````

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "hh",
            "msg": "Volunteer ID must be an integer",
            "path": "id",
            "location": "params"
        }
    ]
}
````

 ### 2.6. **PUT Requst**
 ### **Test1** if User admin
***

**API**
localhost:4400/Green_Thumb/Volunteer/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MDU0NSwiZXhwIjoxNzE4Mzc0MTQ1fQ.U0v-82Jixzknz61gLxeuKdoDjOq_vHL_J9pdncFBBkA
````
**Body**
````
{
  "user_id": 2,
  "garden_id": 1,
  "event_date": "2024-06-14",
  "team": "Harvesting Team",
  "email": "areej@gmail.com",
  "name": "nancy",
  "phone_number": "1234567890"
}

````
**Response**
````
{
    "message": "Volunteer updated successfully"
}
````
 ### **Test2** if User partener
***

**API**
 localhost:4400/Green_Thumb/Volunteer/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzNzA2MTQsImV4cCI6MTcxODM3NDIxNH0.u3OVJIxUPbOUWCVD6ipDA2xa9PUKla_CRpnJE-GeWbI
````
**Body**
````
{
  "user_id": 2,
  "garden_id": 1,
  "event_date": "2024-06-14",
  "team": "Harvesting Team",
  "email": "areej@gmail.com",
  "name": "nancy",
  "phone_number": "1234567890"
}

````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test3** if foregn key validation
***

**API**
 localhost:4400/Green_Thumb/Volunteer/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MDcwMSwiZXhwIjoxNzE4Mzc0MzAxfQ.HnwJaYvuBleVureeujFr_blrlryt8H2mEaYTVJ-lHfo
````
**Body**
````
{
  "user_id": 30,
  "garden_id": 1,
  "event_date": "2024-06-14",
  "team": "Harvesting Team",
  "email": "areej@gmail.com",
  "name": "nancy",
  "phone_number": "1234567890"
}

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 30,
            "msg": "User ID does not exist in the database",
            "path": "user_id",
            "location": "body"
        }
    ]
}
````
###  **Test4** if invalid email and name
***

**API**
 localhost:4400/Green_Thumb/Volunteer/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MDcwMSwiZXhwIjoxNzE4Mzc0MzAxfQ.HnwJaYvuBleVureeujFr_blrlryt8H2mEaYTVJ-lHfo
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-14",
  "team": "Harvesting Team",
  "email": "nancygmail.com",
  "name": 5,
  "phone_number": "1234567890"
}

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "nancygmail.com",
            "msg": "Email must be a valid email address",
            "path": "email",
            "location": "body"
        },
        {
            "type": "field",
            "value": 5,
            "msg": "Name must be a string",
            "path": "name",
            "location": "body"
        }
    ]
}
````


### 2.7. **POST Requst**
 ### **Test1** if invalid token
***

**API**
localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaa@gmail.com",
  "name": "alaa",
  "phone_number": "0599799160"
}


````
**Response**
````
{
    "message": "Invalid token"
}
````
 ### **Test2** if User admain
***

**API**
localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaa@gmail.com",
  "name": "alaa",
  "phone_number": "0599799160"
}


````
**Response**
````
{
    "id": 7,
    "user_id": 1,
    "garden_id": 1,
    "event_date": "2024-06-10T00:00:00.000Z",
    "team": "Harvesting Team",
    "email": "alaa@gmail.com",
    "name": "alaa",
    "phone_number": "0599799160"
}
````
###  **Test3** if User Volunteer
***

**API**
localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzQzMDUsImV4cCI6MTcxODM3NzkwNX0.4WNAvfuq3abO9VM5OJritRw9ufPeZwnTjeSr1TNRK6A
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaa@gmail.com",
  "name": "alaa",
  "phone_number": "0599799160"
}


````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if foregn key validation
***

**API**
 localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2ODUxMiwiZXhwIjoxNzE4MzcyMTEyfQ.ou_UyPSBVYQBUShjoJRMXMj5skKoz-k4kIguUhpZVkw
````
**Body**
````
{
  "user_id": 30,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaa@gmail.com",
  "name": "alaa",
  "phone_number": "0599799160"
}


````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 30,
            "msg": "User ID does not exist in the database",
            "path": "user_id",
            "location": "body"
        }
    ]
}
````
###  **Test5** invalid email
***

**API**
 localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2ODUxMiwiZXhwIjoxNzE4MzcyMTEyfQ.ou_UyPSBVYQBUShjoJRMXMj5skKoz-k4kIguUhpZVkw
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaagmail.com",
  "name": "alaa",
  "phone_number": "0599799160"
}


````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "alaagmail.com",
            "msg": "Email must be a valid email address",
            "path": "email",
            "location": "body"
        }
    ]
}
````
###  **Test6** if invalid name
***

**API**
 localhost:4400/Green_Thumb/Volunteer
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2ODUxMiwiZXhwIjoxNzE4MzcyMTEyfQ.ou_UyPSBVYQBUShjoJRMXMj5skKoz-k4kIguUhpZVkw
````
**Body**
````
{
  "user_id": 1,
  "garden_id": 1,
  "event_date": "2024-06-10",
  "team": "Harvesting Team",
  "email": "alaa@gmail.com",
  "name": 5,
  "phone_number": "0599799160"
}



````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 5,
            "msg": "Name must be a string",
            "path": "name",
            "location": "body"
        }
    ]
}
````

 # 3. KnowledgeRoute.js
### 3.1. **Get Requst**
 ### **Test1** if User admin 
***

**API**
 localhost:4400/Green_Thumb/knowledgeSharing   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MzI5OSwiZXhwIjoxNzE4Mzc2ODk5fQ.sxrKmhge6KOYyr_GBBKwucTyzW5Ym1ZLUJ8IHjn-7Xs     

````
**Response**
````
[
    {
        "article_id": 1,
        "title": "How to Grow Tomatoes",
        "content": "Tomatoes need full sun and regular watering.",
        "author_id": 5,
        "created_at": "2024-06-14T06:00:00.000Z",
        "updated_at": "2024-06-14T09:09:33.000Z"
    },
    {
        "article_id": 2,
        "title": "Cucumber Growing Tips",
        "content": "Cucumbers thrive in warm weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:10:00.000Z",
        "updated_at": "2024-06-14T09:09:38.000Z"
    },
    {
        "article_id": 3,
        "title": "Lettuce Care Guide",
        "content": "Lettuce prefers cool weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:20:00.000Z",
        "updated_at": "2024-06-14T09:09:41.000Z"
    },
    {
        "article_id": 4,
        "title": "Pepper Growing Tips",
        "content": "Peppers need a lot of sunlight.",
        "author_id": 13,
        "created_at": "2024-06-14T06:30:00.000Z",
        "updated_at": "2024-06-14T09:24:21.000Z"
    },
    {
        "article_id": 5,
        "title": "Carrot Cultivation",
        "content": "Carrots grow best in loose soil.",
        "author_id": 5,
        "created_at": "2024-06-14T06:40:00.000Z",
        "updated_at": "2024-06-14T06:40:00.000Z"
    },
    {
        "article_id": 6,
        "title": "Onion Growing Guide",
        "content": "Onions require well-drained soil.",
        "author_id": 14,
        "created_at": "2024-06-14T06:50:00.000Z",
        "updated_at": "2024-06-14T09:24:15.000Z"
    },
    {
        "article_id": 7,
        "title": "Potato Growing Tips",
        "content": "Potatoes need well-drained soil.",
        "author_id": 15,
        "created_at": "2024-06-14T07:00:00.000Z",
        "updated_at": "2024-06-14T09:23:44.000Z"
    },
    {
        "article_id": 8,
        "title": "Spinach Care Guide",
        "content": "Spinach prefers cooler temperatures.",
        "author_id": 18,
        "created_at": "2024-06-14T07:10:00.000Z",
        "updated_at": "2024-06-14T09:15:40.000Z"
    },
    {
        "article_id": 9,
        "title": "Broccoli Cultivation",
        "content": "Broccoli requires rich, moist soil.",
        "author_id": 19,
        "created_at": "2024-06-14T07:20:00.000Z",
        "updated_at": "2024-06-14T09:15:33.000Z"
    }
]
````
### **Test2** if User author 
***

**API**
 localhost:4400/Green_Thumb/knowledgeSharing   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4MzczMzY0LCJleHAiOjE3MTgzNzY5NjR9.fZdUBNKXF1M8MyDz2iJK0wFyYYRzvyeRLqm7LNQzoRE

````
**Response**
````
[
    {
        "article_id": 1,
        "title": "How to Grow Tomatoes",
        "content": "Tomatoes need full sun and regular watering.",
        "author_id": 5,
        "created_at": "2024-06-14T06:00:00.000Z",
        "updated_at": "2024-06-14T09:09:33.000Z"
    },
    {
        "article_id": 2,
        "title": "Cucumber Growing Tips",
        "content": "Cucumbers thrive in warm weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:10:00.000Z",
        "updated_at": "2024-06-14T09:09:38.000Z"
    },
    {
        "article_id": 3,
        "title": "Lettuce Care Guide",
        "content": "Lettuce prefers cool weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:20:00.000Z",
        "updated_at": "2024-06-14T09:09:41.000Z"
    },
    {
        "article_id": 4,
        "title": "Pepper Growing Tips",
        "content": "Peppers need a lot of sunlight.",
        "author_id": 13,
        "created_at": "2024-06-14T06:30:00.000Z",
        "updated_at": "2024-06-14T09:24:21.000Z"
    },
    {
        "article_id": 5,
        "title": "Carrot Cultivation",
        "content": "Carrots grow best in loose soil.",
        "author_id": 5,
        "created_at": "2024-06-14T06:40:00.000Z",
        "updated_at": "2024-06-14T06:40:00.000Z"
    },
    {
        "article_id": 6,
        "title": "Onion Growing Guide",
        "content": "Onions require well-drained soil.",
        "author_id": 14,
        "created_at": "2024-06-14T06:50:00.000Z",
        "updated_at": "2024-06-14T09:24:15.000Z"
    },
    {
        "article_id": 7,
        "title": "Potato Growing Tips",
        "content": "Potatoes need well-drained soil.",
        "author_id": 15,
        "created_at": "2024-06-14T07:00:00.000Z",
        "updated_at": "2024-06-14T09:23:44.000Z"
    },
    {
        "article_id": 8,
        "title": "Spinach Care Guide",
        "content": "Spinach prefers cooler temperatures.",
        "author_id": 18,
        "created_at": "2024-06-14T07:10:00.000Z",
        "updated_at": "2024-06-14T09:15:40.000Z"
    },
    {
        "article_id": 9,
        "title": "Broccoli Cultivation",
        "content": "Broccoli requires rich, moist soil.",
        "author_id": 19,
        "created_at": "2024-06-14T07:20:00.000Z",
        "updated_at": "2024-06-14T09:15:33.000Z"
    }
]
````
### **Test3** if User partner
***

**API**
 localhost:4400/Green_Thumb/knowledgeSharing   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzNzM0MzUsImV4cCI6MTcxODM3NzAzNX0.iII-EOYVR3nT8HMioGCgZFx1BUg6OKqcRFcSLZzoUfw     

````
**Response**
````
[
    {
        "article_id": 1,
        "title": "How to Grow Tomatoes",
        "content": "Tomatoes need full sun and regular watering.",
        "author_id": 5,
        "created_at": "2024-06-14T06:00:00.000Z",
        "updated_at": "2024-06-14T09:09:33.000Z"
    },
    {
        "article_id": 2,
        "title": "Cucumber Growing Tips",
        "content": "Cucumbers thrive in warm weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:10:00.000Z",
        "updated_at": "2024-06-14T09:09:38.000Z"
    },
    {
        "article_id": 3,
        "title": "Lettuce Care Guide",
        "content": "Lettuce prefers cool weather.",
        "author_id": 5,
        "created_at": "2024-06-14T06:20:00.000Z",
        "updated_at": "2024-06-14T09:09:41.000Z"
    },
    {
        "article_id": 4,
        "title": "Pepper Growing Tips",
        "content": "Peppers need a lot of sunlight.",
        "author_id": 13,
        "created_at": "2024-06-14T06:30:00.000Z",
        "updated_at": "2024-06-14T09:24:21.000Z"
    },
    {
        "article_id": 5,
        "title": "Carrot Cultivation",
        "content": "Carrots grow best in loose soil.",
        "author_id": 5,
        "created_at": "2024-06-14T06:40:00.000Z",
        "updated_at": "2024-06-14T06:40:00.000Z"
    },
    {
        "article_id": 6,
        "title": "Onion Growing Guide",
        "content": "Onions require well-drained soil.",
        "author_id": 14,
        "created_at": "2024-06-14T06:50:00.000Z",
        "updated_at": "2024-06-14T09:24:15.000Z"
    },
    {
        "article_id": 7,
        "title": "Potato Growing Tips",
        "content": "Potatoes need well-drained soil.",
        "author_id": 15,
        "created_at": "2024-06-14T07:00:00.000Z",
        "updated_at": "2024-06-14T09:23:44.000Z"
    },
    {
        "article_id": 8,
        "title": "Spinach Care Guide",
        "content": "Spinach prefers cooler temperatures.",
        "author_id": 18,
        "created_at": "2024-06-14T07:10:00.000Z",
        "updated_at": "2024-06-14T09:15:40.000Z"
    },
    {
        "article_id": 9,
        "title": "Broccoli Cultivation",
        "content": "Broccoli requires rich, moist soil.",
        "author_id": 19,
        "created_at": "2024-06-14T07:20:00.000Z",
        "updated_at": "2024-06-14T09:15:33.000Z"
    }
]
````
### **Test4** if without token 
***

**API**
 localhost:4400/Green_Thumb/knowledgeSharing   
***
  
**Header**
````
empty  

````
**Response**
````
{
    "message": "Access token required"
}
````


### 3.2. **Get Requst --Get Knowledge by id**
 ### **Test1** if User admin 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/2 
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MzI5OSwiZXhwIjoxNzE4Mzc2ODk5fQ.sxrKmhge6KOYyr_GBBKwucTyzW5Ym1ZLUJ8IHjn-7Xs  

````
**Response**
````
{
    "article_id": 2,
    "title": "Cucumber Growing Tips",
    "content": "Cucumbers thrive in warm weather.",
    "author_id": 5,
    "created_at": "2024-06-14T06:10:00.000Z",
    "updated_at": "2024-06-14T09:09:38.000Z"
}
````
### **Test2** if  invaled id 
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/h   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MzI5OSwiZXhwIjoxNzE4Mzc2ODk5fQ.sxrKmhge6KOYyr_GBBKwucTyzW5Ym1ZLUJ8IHjn-7Xs

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "h",
            "msg": "ID must be an integer",
            "path": "id",
            "location": "params"
        }
    ]
}
````
### **Test3** if without token 
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/2  
***
  
**Header**
````
empty    
````
**Response**
````
{
    "message": "Access token required"
}
````
### **Test4** if User member  
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/2   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzM3OTEsImV4cCI6MTcxODM3NzM5MX0.hUUfAmD_quDIoZPESrSILlOf4sGIzd6b0L3NN6sOvzI 

````
**Response**
````
{
    "article_id": 2,
    "title": "Cucumber Growing Tips",
    "content": "Cucumbers thrive in warm weather.",
    "author_id": 5,
    "created_at": "2024-06-14T06:10:00.000Z",
    "updated_at": "2024-06-14T09:09:38.000Z"
}
````
### **Test5** if not found
***

**API**
 localhost:4400/Green_Thumb/knowledgeSharing/20  
***
  
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzM3OTEsImV4cCI6MTcxODM3NzM5MX0.hUUfAmD_quDIoZPESrSILlOf4sGIzd6b0L3NN6sOvzI
````
**Response**
````
{
    "message": "Knowledge item not found"
}
````
### 3.3. **Get Requst --Get Knowledge by title**
 ### **Test1** if User admin 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/title/Onion Growing Guide
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3MzkwOCwiZXhwIjoxNzE4Mzc3NTA4fQ.z56hJAyYTjtG-FVwJGtndHvjgNSbNnOG9L6x9RRpo7U

````
**Response**
````
[
    {
        "article_id": 6,
        "title": "Onion Growing Guide",
        "content": "Onions require well-drained soil.",
        "author_id": 14,
        "created_at": "2024-06-14T06:50:00.000Z",
        "updated_at": "2024-06-14T09:24:15.000Z"
    }
]
````
### **Test2** if  invaled title
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/title/5   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzQwMjAsImV4cCI6MTcxODM3NzYyMH0.uGFDTd9f6IHO7DaHrrjFjNb60dufv6-2NIEuPLpVSH8

````
**Response**
````
{
    "message": "Knowledge item not found"
}
````
### **Test3** if not found 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/title/Onion Growing 
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzQwMjAsImV4cCI6MTcxODM3NzYyMH0.uGFDTd9f6IHO7DaHrrjFjNb60dufv6-2NIEuPLpVSH8   
````
**Response**
````
{
    "message": "Knowledge item not found"
}
````
### **Test4** if User volunteer 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/title/Onion Growing Guide   
***
  
**Header**
````
Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzQwMjAsImV4cCI6MTcxODM3NzYyMH0.uGFDTd9f6IHO7DaHrrjFjNb60dufv6-2NIEuPLpVSH8

````
**Response**
````
[
    {
        "article_id": 6,
        "title": "Onion Growing Guide",
        "content": "Onions require well-drained soil.",
        "author_id": 14,
        "created_at": "2024-06-14T06:50:00.000Z",
        "updated_at": "2024-06-14T09:24:15.000Z"
    }
]
````

### 3.4. **PUT Requst**
 ### **Test1** if User admin
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/2
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3NTIzMywiZXhwIjoxNzE4Mzc4ODMzfQ.ql6F7aJb_GqYGwPEfor9xbMSljussWttMUSQj9e2S3Q
````
**Body**
````
{
  "title": "Onion grow",
  "content": "onion",
  "author_id": 4
}

````
**Response**
````
{
    "message": "Knowledge updated successfully"
}
````
 ### **Test2** if User author 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/2
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc1MzUzLCJleHAiOjE3MTgzNzg5NTN9.9gFY1f_thbsBbDuea0bnknsTaKQoILAq63XXRd-JNYA
````
**Body**
````
{
  "title": "Onion grow",
  "content": "onion",
  "author_id": 4
}
````
**Response**
````
{
    "message": "Knowledge updated successfully"
}
````
###  **Test3** if User volunteer
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/2
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzU1MjgsImV4cCI6MTcxODM3OTEyOH0.s5VddlaiiF9kAjZy8uWwymsEyha8CqfFagDP5clHsiY
````
**Body**
````
{
  "title": "Onion grow",
  "content": "onion",
  "author_id": 4
}
````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if foregn key validation 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/2
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc1MzUzLCJleHAiOjE3MTgzNzg5NTN9.9gFY1f_thbsBbDuea0bnknsTaKQoILAq63XXRd-JNYA
````
**Body**
````
{
  "title": "Onion grow",
  "content": "onion",
  "author_id": 20
}

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 20,
            "msg": "Author ID does not exist in the database",
            "path": "author_id",
            "location": "body"
        }
    ]
}
````

### **Test5** invalid title and content
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/2
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc1MzUzLCJleHAiOjE3MTgzNzg5NTN9.9gFY1f_thbsBbDuea0bnknsTaKQoILAq63XXRd-JNYA
````
**Body**
````
{
  "title": 5,
  "content": 5,
  "author_id": 4
}

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 5,
            "msg": "Title must be a string",
            "path": "title",
            "location": "body"
        },
        {
            "type": "field",
            "value": 5,
            "msg": "Content must be a string",
            "path": "content",
            "location": "body"
        }
    ]
}
````
### 3.5. **POST Requst**
 ### **Test1** if User admin
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3NDQ0NiwiZXhwIjoxNzE4Mzc4MDQ2fQ.jvDrXvWv781vkXs5wChTkvJ9BRfrqGI7sNMPCi0bybc
````
**Body**
````
   {
        "title": "Composting Basics",
        "content": "Composting is a great way to recycle...",
        "author_id": 2
    }

````
**Response**
````
{
    "id": 10,
    "title": "Composting Basics",
    "content": "Composting is a great way to recycle...",
    "author_id": 2
}
````
 ### **Test2** if User author 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc0NTgyLCJleHAiOjE3MTgzNzgxODJ9.PP7f5QbmvzBGJhVWJ6_XUT-3dSYCZJLYy4S9l_QRc-Q
````
**Body**
````
   {
        "title": "Composting Basics",
        "content": "Composting is a great way to recycle...",
        "author_id": 4
    }
````
**Response**
````
{
    "id": 11,
    "title": "Composting Basics",
    "content": "Composting is a great way to recycle...",
    "author_id": 4
}
````
###  **Test3** if User member
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzQ2MjUsImV4cCI6MTcxODM3ODIyNX0.LW-X6e5cBwhrgjb2jMoAjHUcyxaZHu9XckHV6ERWTtU
````
**Body**
````
{
        "title": "Composting Basics",
        "content": "Composting is a great way to recycle...",
        "author_id": 4
    }

````
**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if foregn key validation 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Body**
````
    {
        "title": "Composting Basics",
        "content": "Composting is a great way to recycle...",
        "author_id": 20
    }

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 20,
            "msg": "Author ID does not exist in the database",
            "path": "author_id",
            "location": "body"
        }
    ]
}
````

### **Test5** invalid title 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Body**
````
{
        "title": 1,
        "content": "Composting is a great way to recycle...",
        "author_id": 1
    }

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": 1,
            "msg": "Title must be a string",
            "path": "title",
            "location": "body"
        }
    ]
}
````
### 3.6. **DELETE Requst**
 ### **Test1** if User admin
***

**API**
 localhost:4400/Green_Thumb/KnowledgeSharing/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3NDkyNSwiZXhwIjoxNzE4Mzc4NTI1fQ.W9yRQovGa6gu9PFSLCqxuekXzqPOytS0G2W7uHfLMuo
````

**Response**
````
{
    "message": "Knowledge deleted successfully"
}
````
 ### **Test2** if User author 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc0OTgxLCJleHAiOjE3MTgzNzg1ODF9.itvemnzwFc4aLUr6ccu27CmaGnYlegj5FRbmjE1EQyY
````

**Response**
````
{
    "message": "Knowledge deleted successfully"
}
````
###  **Test3** if User member
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/9
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzUxMDMsImV4cCI6MTcxODM3ODcwM30.6FtR3sXUQJO4pNsJ7QBg_7Cwxld-MS1Rckz-rrprfoo
````

**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if not found
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc0OTgxLCJleHAiOjE3MTgzNzg1ODF9.itvemnzwFc4aLUr6ccu27CmaGnYlegj5FRbmjE1EQyY
````

**Response**
````
{
    "message": "Knowledge not found"
}
````

### **Test5** invalid ID 
***

**API**
localhost:4400/Green_Thumb/KnowledgeSharing/gh
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc0OTgxLCJleHAiOjE3MTgzNzg1ODF9.itvemnzwFc4aLUr6ccu27CmaGnYlegj5FRbmjE1EQyY
````

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "gh",
            "msg": "ID must be an integer",
            "path": "id",
            "location": "params"
        }
    ]
}
````
# 4. CropPlaning.js
### 4.1. **Get Requst**
 ### **Test1** if User admin
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations    
***
  
**Header**
````
Authorization     
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3ODY3MSwiZXhwIjoxNzE4MzgyMjcxfQ.3tCwqlBs_Pxm1ZDzPfwbU02TXPHDG26DNvVbeGTi3IU
````
**Response**
````
[
    {
        "rotation_id": 1,
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": null,
        "rotation_date": "2024-05-31T21:00:00.000Z"
    },
    {
        "rotation_id": 2,
        "plot_id": 2,
        "current_crop_id": 2,
        "previous_crop_id": null,
        "rotation_date": "2024-07-14T21:00:00.000Z"
    },
    {
        "rotation_id": 3,
        "plot_id": 3,
        "current_crop_id": 3,
        "previous_crop_id": null,
        "rotation_date": "2024-08-09T21:00:00.000Z"
    },
    {
        "rotation_id": 4,
        "plot_id": 4,
        "current_crop_id": 4,
        "previous_crop_id": null,
        "rotation_date": "2024-06-19T21:00:00.000Z"
    },
    {
        "rotation_id": 5,
        "plot_id": 5,
        "current_crop_id": 5,
        "previous_crop_id": null,
        "rotation_date": "2024-06-30T21:00:00.000Z"
    },
    {
        "rotation_id": 6,
        "plot_id": 6,
        "current_crop_id": 6,
        "previous_crop_id": null,
        "rotation_date": "2024-08-04T21:00:00.000Z"
    },
    {
        "rotation_id": 7,
        "plot_id": 7,
        "current_crop_id": 7,
        "previous_crop_id": null,
        "rotation_date": "2024-06-24T21:00:00.000Z"
    },
    {
        "rotation_id": 8,
        "plot_id": 8,
        "current_crop_id": 8,
        "previous_crop_id": null,
        "rotation_date": "2024-07-09T21:00:00.000Z"
    },
    {
        "rotation_id": 9,
        "plot_id": 9,
        "current_crop_id": 9,
        "previous_crop_id": null,
        "rotation_date": "2024-08-14T21:00:00.000Z"
    }
]
````


 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations 
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzg3NDksImV4cCI6MTcxODM4MjM0OX0.0mhB9S-GO5hm5tcUsOMg87SSbRUJ47_yipLJQuRPI_Q
````
**Response**
````
{
    "message": "Access denied"
}
````
 ### **Test3** if without Token 
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations  
***
  
**Header**
````
empty 
````
**Response**
````
{
    "message": "Access token required"
}
````
///////////////////////////////////////////////////////////////////
### 4.2. **Get Requst--get CropRotationByID**
 ### **Test1** if User admin
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/4 
***
  
**Header**
````
Authorization     
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3ODg1NSwiZXhwIjoxNzE4MzgyNDU1fQ.INrgZGCmamrIOidZJdN1NYa8J3KQjhUiwSuwO4sUAuY
````
**Response**
````
{
    "rotation_id": 4,
    "plot_id": 4,
    "current_crop_id": 4,
    "previous_crop_id": null,
    "rotation_date": "2024-06-19T21:00:00.000Z"
}
````


 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/4
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzg5MTUsImV4cCI6MTcxODM4MjUxNX0.FV_xQYd5G1p2rtrcE2xaxTg8ub1nU12Fm9M5TmXh1eQ
````
**Response**
````
{
    "rotation_id": 4,
    "plot_id": 4,
    "current_crop_id": 4,
    "previous_crop_id": null,
    "rotation_date": "2024-06-19T21:00:00.000Z"
}
````
 ### **Test3** if invalid id
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/hh 
***
  
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzg5MTUsImV4cCI6MTcxODM4MjUxNX0.FV_xQYd5G1p2rtrcE2xaxTg8ub1nU12Fm9M5TmXh1eQ
````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "hh",
            "msg": "Crop rotation ID must be an integer",
            "path": "id",
            "location": "params"
        },
        {
            "type": "field",
            "value": "hh",
            "msg": "Crop Rotation ID does not exist in the database",
            "path": "id",
            "location": "params"
        }
    ]
}
````
 ### **Test4** if User volunteer
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/1
***
  
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNzkwMjMsImV4cCI6MTcxODM4MjYyM30.VZzWeF1pocj1h4LUcZ2sdKr8sKQCHlWpPdsPU8QRwaw
````
**Response**
````
{
    "message": "Access denied"
}
````

 ### **Test5** if invalid token
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/1
***
  
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Response**
````

    {
    "message": "Invalid token"
    }

````
 ### 4.3. **POST Requst**
 ### **Test1** if User admin
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3OTQ2NSwiZXhwIjoxNzE4MzgzMDY1fQ.GcthKaent52D5b3bY2dP8LMzgxuv0fh5K-k4pSUUHtE
````
**Body**
````
{
        "plot_id": 2,
        "current_crop_id": 2,
        "previous_crop_id": 2,
        "rotation_date": "2024-05-31T21:00:00.000Z"
}

````
**Response**
````
{
    "id": 10,
    "plot_id": 2,
    "current_crop_id": 2,
    "previous_crop_id": 2,
    "rotation_date": "2024-05-31T21:00:00.000Z"
}
````
 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk1MTYsImV4cCI6MTcxODM4MzExNn0.t3gC92UfGynaky4A0WElIbbqciIEId-iiIKkmK8S9dA
````
**Body**
````
{
         "plot_id": 2,
        "current_crop_id": 2,
        "previous_crop_id": 2,
        "rotation_date": "2024-05-31T21:00:00.000Z"
}

````
**Response**
````
{
    "id": 11,
    "plot_id": 2,
    "current_crop_id": 2,
    "previous_crop_id": 2,
    "rotation_date": "2024-05-31T21:00:00.000Z"
}
````
###  **Test3** if foregn key validation
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk1MTYsImV4cCI6MTcxODM4MzExNn0.t3gC92UfGynaky4A0WElIbbqciIEId-iiIKkmK8S9dA
````
**Body**
````
{
       "plot_id": 30,
        "current_crop_id": 20,
        "previous_crop_id": 20,
        "rotation_date": "2024-05-31T21:00:00.000Z"
}

````
**Response**
````
{
   {
    "errors": [
        {
            "type": "field",
            "value": 30,
            "msg": "Plot ID does not exist in the database",
            "path": "plot_id",
            "location": "body"
        },
        {
            "type": "field",
            "value": 20,
            "msg": "Crop ID does not exist in the database",
            "path": "current_crop_id",
            "location": "body"
        },
        {
            "type": "field",
            "value": 20,
            "msg": "Crop ID does not exist in the database",
            "path": "previous_crop_id",
            "location": "body"
        }
    ]
} 
}
````
###  **Test4** if invalid date
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk1MTYsImV4cCI6MTcxODM4MzExNn0.t3gC92UfGynaky4A0WElIbbqciIEId-iiIKkmK8S9dA
````
**Body**
````
{
        "plot_id": 2,
        "current_crop_id": 2,
        "previous_crop_id": 2,
        "rotation_date": "fff"
}

````
**Response**
````
{
 "errors": [
        {
            "type": "field",
            "value": "fff",
            "msg": "Rotation date must be a valid date",
            "path": "rotation_date",
            "location": "body"
        }
    ] 
}
````
###  **Test4** if User auther
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4Mzc5NjgwLCJleHAiOjE3MTgzODMyODB9.slR6lUYH8rsj1WbINLhbUFOlOKJOoa1ga-F868HZEe4
````
**Body**
````
{
       "plot_id": 2,
        "current_crop_id": 2,
        "previous_crop_id": 2,
        "rotation_date": "2024-05-31T21:00:00.000Z"
}

````
**Response**
````

 {
    "message": "Access denied"
}

````
 ### 4.4. **PUT Requst**
 ### **Test1** if User admin
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/5
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3OTg3OSwiZXhwIjoxNzE4MzgzNDc5fQ.rR7VfSK_FMLCPX4zrJfAAo23nzcRSQ4VKXj2WnLRQMs
````
**Body**
````
    {
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": 2,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }

````
**Response**
````
{
    "id": "5",
    "plot_id": 1,
    "current_crop_id": 1,
    "previous_crop_id": 2,
    "rotation_date": "2024-07-01T21:00:00.000Z"
}
````
 ### **Test2** if User member
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/5
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk5NjQsImV4cCI6MTcxODM4MzU2NH0.vSgegfOnRDdf8k88zdRnQHydvcFiZPTf_mDyt3F0wPg
````
**Body**
````
{
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": 2,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }
````
**Response**
````
{
    "id": "5",
    "plot_id": 1,
    "current_crop_id": 1,
    "previous_crop_id": 2,
    "rotation_date": "2024-07-01T21:00:00.000Z"
}
````
###  **Test3** if foregn key validation
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk5NjQsImV4cCI6MTcxODM4MzU2NH0.vSgegfOnRDdf8k88zdRnQHydvcFiZPTf_mDyt3F0wPg
````
**Body**
````
{
        "plot_id": 10,
        "current_crop_id": 20,
        "previous_crop_id": 30,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }

````
**Response**
````
{
   {
    "errors": [
        {
            "type": "field",
            "value": 10,
            "msg": "Plot ID does not exist in the database",
            "path": "plot_id",
            "location": "body"
        },
        {
            "type": "field",
            "value": 20,
            "msg": "Crop ID does not exist in the database",
            "path": "current_crop_id",
            "location": "body"
        },
        {
            "type": "field",
            "value": 30,
            "msg": "Crop ID does not exist in the database",
            "path": "previous_crop_id",
            "location": "body"
        }
    ]
}
}
````
###  **Test4** if invalid id
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/LL
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNzk5NjQsImV4cCI6MTcxODM4MzU2NH0.vSgegfOnRDdf8k88zdRnQHydvcFiZPTf_mDyt3F0wPg
````
**Body**
````
{
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": 2,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }
````
**Response**
````
{
{
    "errors": [
        {
            "type": "field",
            "value": "LL",
            "msg": "Crop rotation ID must be an integer",
            "path": "id",
            "location": "params"
        },
        {
            "type": "field",
            "value": "LL",
            "msg": "Crop Rotation ID does not exist in the database",
            "path": "id",
            "location": "params"
        }
    ]
}
}
````
###  **Test5** if User partner
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzODAzNjYsImV4cCI6MTcxODM4Mzk2Nn0.zxzeJlcJ9gackEU1TU4wPFoYKah3CZNB7ZbbQWW12z4
````
**Body**
````
{
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": 2,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }

````
**Response**
````

{
    "message": "Access denied"
}
````
###  **Test6** if invalid token
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/1
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````
**Body**
````
{
        "plot_id": 1,
        "current_crop_id": 1,
        "previous_crop_id": 2,
        "rotation_date": "2024-06-31T21:00:00.000Z"
    }

````
**Response**
````

{
    "message": "Invalid token"
}
````
### 4.5. **DELETE Requst**
 ### **Test1** if User admin
***

**API**
 http://localhost:4400/Green_Thumb/Crop-rotations/11
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM4MDY4OSwiZXhwIjoxNzE4Mzg0Mjg5fQ.EeHjtKIpJ-5__0Y9HkRqu1M9diSEasnoDUyLLB0t4yE
````

**Response**
````
{
    "message": "Crop rotation deleted successfully"
}
````
 ### **Test2** if User member
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzODA3ODMsImV4cCI6MTcxODM4NDM4M30.-30pxKlu2KdYFwJkjuVn-FH5sQ9vQuUWezjAPt-XeJE
````

**Response**
````
{
    "message": "Crop rotation deleted successfully"
}
````
###  **Test3** if User volunteer
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/9
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzODA5MDQsImV4cCI6MTcxODM4NDUwNH0.iLlCvl3hdCXGIyTcKpL4nEkFOec3yEuQId_6q0UwG90
````

**Response**
````
{
    "message": "Access denied"
}
````
###  **Test4** if not found
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/10
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzODA3ODMsImV4cCI6MTcxODM4NDM4M30.-30pxKlu2KdYFwJkjuVn-FH5sQ9vQuUWezjAPt-XeJE
````

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "10",
            "msg": "Crop Rotation ID does not exist in the database",
            "path": "id",
            "location": "params"
        }
    ]
}
````

### **Test5** invalid ID 
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/D
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzODA3ODMsImV4cCI6MTcxODM4NDM4M30.-30pxKlu2KdYFwJkjuVn-FH5sQ9vQuUWezjAPt-XeJE
````

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "D",
            "msg": "Crop rotation ID must be an integer",
            "path": "id",
            "location": "params"
        },
        {
            "type": "field",
            "value": "D",
            "msg": "Crop Rotation ID does not exist in the database",
            "path": "id",
            "location": "params"
        }
    ]
}
````
### **Test6** invalid token 
***

**API**
http://localhost:4400/Green_Thumb/Crop-rotations/9
***
  
**Header**
````
Authorization       
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8
````

**Response**
````
{
    "message": "Invalid token"
}
````
 # 5. Sign.js
### 5.1. **POST Requst SignIn**
 ### **Test1** if User admin 
***

**API**
localhost:4400/Green_Thumb/signin  
***
  
**Body**
````
{
    "usernameOrEmail": "Areej",
    "password": "baraashel"
}

````
**Response**
````
{
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM2NDI2MywiZXhwIjoxNzE4MzY3ODYzfQ.0L5ms-cZv-zJVMugOg-UnX7Kl4K6GgcoFHKcc_qv9u8"
}
````

### **Test2** if User member
***

**API**
localhost:4400/Green_Thumb/signin  
***
  
**Body**
````

    {
    "usernameOrEmail": "ahmad",
    "password": "baraashel"
}


````
**Response**
````
{
 
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImFobWFkIiwiZW1haWwiOiJhaG1hZEBleGFtcGxlLmNvbSIsInJvbGUiOiJtZW1iZXIiLCJpYXQiOjE3MTgzNjM2NjMsImV4cCI6MTcxODM2NzI2M30.YXV1ycIhR2wP3VMwWWi4bCfsZbuINX8nIQx1Rx9KUIs"
 
}
````
### **Test3** if User volunteer
***

**API**
localhost:4400/Green_Thumb/signin  
***
  
**Body**
````

  {
    "usernameOrEmail": "Samaa",
    "password": "baraashel"
}


````
**Response**
````

   {
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IlNhbWFhIiwiZW1haWwiOiJTYW1hYUBleGFtcGxlLmNvbSIsInJvbGUiOiJ2b2x1bnRlZXIiLCJpYXQiOjE3MTgzNjM4NDIsImV4cCI6MTcxODM2NzQ0Mn0.a7RY7oxTpDghImbBg1apcKJ4kyBpawv3vpPjUDKPjpo"
 
}  

````
### **Test4** if User Parteners
***

**API**
localhost:4400/Green_Thumb/signin  
***
  
**Body**
````
{
    "usernameOrEmail": "fatima",
    "password": "baraashel"
}

````
**Response**
````

 {
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImZhdGltYSIsImVtYWlsIjoiZmF0aW1hQGV4YW1wbGUuY29tIiwicm9sZSI6InBhcnRuZXIiLCJpYXQiOjE3MTgzNjU3MzYsImV4cCI6MTcxODM2OTMzNn0.qMAm0rwkgEz7ztpAbsXLTRvf0pT42y-MgUDrHVl2JGI"
}

````
### **Test5** if User auther
***

**API**
localhost:4400/Green_Thumb/signin  
***
  
**Body**
````

    {
    "usernameOrEmail": "Omar",
    "password": "baraashel"
}


````
**Response**
````

 {
    "message": "Login successful",
    "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im9tYXIiLCJlbWFpbCI6Im9tYXJAZXhhbXBsZS5jb20iLCJyb2xlIjoiYXV0aG9yIiwiaWF0IjoxNzE4MzY1MzEyLCJleHAiOjE3MTgzNjg5MTJ9.kshx73dFJr3a5f0iZeHXbnUYGjF0mfstMJ99sDezRhI"
}

````

### 5.2. **POST Requst SignUP**
 ### **Test1** if User member 
***

**API**
localhost:4400/Green_Thumb/SignUp  
***
  
**Body**
````
{
    "username": "Tala",
    "password": "12345678",
    "email": "t@gmail.com",
    "firstName": "Tala",
    "lastName": "sawalha",
    "role": "member"
}


````
**Response**
````
{
    "message": "User created successfully",
    "userId": 20
}
````

### **Test2** if User member
***

**API**
localhost:4400/Green_Thumb/SignUp 
***
  
**Body**
````
{
    "username": "Hala",
    "password": "12345678",
    "email": "h@gmail.com",
    "firstName": "Hala",
    "lastName": "sawalha",
    "role": "author"
}

````
**Response**
````
{
    "message": "User created successfully",
    "userId": 21
}
````
### **Test3** if User volunteer
***

**API**
localhost:4400/Green_Thumb/SignUp
***
  
**Body**
````
{
    "username": "Ali",
    "password": "12345678",
    "email": "Ali@gmail.com",
    "firstName": "Ali",
    "lastName": "Yaseen",
    "role": "volunteer",
    "garden_id": 1,
    "event_date": "2024-06-10T00:00:00.000Z",
    "team": "Harvesting Team",
    "name": "Ali",
    "phone_number": "0599799160"
}



````
**Response**
````
{
    "message": "User created successfully",
    "userId": 23
}

````
### **Test4** if User Parteners
***

**API**
localhost:4400/Green_Thumb/SignUp  
***
  
**Body**
````
{
    "username": "Seema",
    "password": "12345678",
    "email": "Seema@gmail.com",
    "firstName": "seema",
    "lastName": "Yaseen",
    "role": "partner",
    "name":"seema",
    "description": "A local nursery offering a variety of plants and gardening supplies.",
    "contact_info":"Seema@gmail.com"
}


````
**Response**
````
{
    "message": "User created successfully",
    "userId": 24
}

````
### **Test5** if Used email or username
***

**API**
localhost:4400/Green_Thumb/SignUp 
***
  
**Body**
````
{
    "username": "Ali",
    "password": "12345678",
    "email": "w@gmail.com",
    "firstName": "Ali",
    "lastName": "Yaseen",
    "role": "volunteer",
    "garden_id": 1,
    "event_date": "2024-06-10T00:00:00.000Z",
    "team": "Harvesting Team",
    "name": "Ali",
    "phone_number": "0599799160"
}

````
**Response**
````

 {
    "message": "Username or email already exists"
}

````
### **Test6** if Invalid Role
***

**API**
localhost:4400/Green_Thumb/SignUp 
***
  
**Body**
````
{
    "username": "Seema",
    "password": "12345678",
    "email": "Seema@gmail.com",
    "firstName": "seema",
    "lastName": "Yaseen",
    "role": "Admin"
}

````
**Response**
````

 {
    "errors": [
        {
            "type": "field",
            "value": "Admin",
            "msg": "Role must be one of partner, member, author, or volunteer",
            "path": "role",
            "location": "body"
        }
    ]
}

````
### 5.3. **POST Requst Logout**
 ### **Test1** success 
***

**API**
localhost:4400/Green_Thumb/logout
***
  
**Header**
````
Authorization eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM4ODU5MSwiZXhwIjoxNzE4MzkyMTkxfQ.dPx8TOX-ISaIsxJf6c_E1XeD5IrlymKi9dFUDp5CzF8
````
**Response**
````
{
    "message": "Logout successful"
}
````
 ### **Test2**  fail Token revoked 
***

**API**
localhost:4400/Green_Thumb/logout
***
  
**Header**
````
Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM4ODU5MSwiZXhwIjoxNzE4MzkyMTkxfQ.dPx8TOX-ISaIsxJf6c_E1XeD5IrlymKi9dFUDp5CzF8
````
**Response**
````
{
    "message": "Token revoked"
}
````
 # 6. Verification_EmailRoute.js
### 6.1. **Get Requst verify-email** 


**API**
localhost:4400/Green_Thumb/Email/verify-email
***
  
**Body**
````
{
  "email": "talamyaseen@gmail.com"
 
}


````
**Header**
````
{
 Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM5MjE3MywiZXhwIjoxNzE4Mzk1NzczfQ.ef2uwEY9te8_2MYo0lmlTujwWfTuroRoIYfFa8RNhPc
 
}


````
**Response**
````
{

    "msg": "Email verified successfully! "

}
````

### 6.1. **Get Requst reset-password**

**API**
localhost:4400/Green_Thumb/Email/reset-password 
***
  
**Body**
````

  {
  "newPassword":"123456789"
}



````
**Header**
````
{
 Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6IkFyZWVqIiwiZW1haWwiOiJzMTIwMjg5NThAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM5MjE3MywiZXhwIjoxNzE4Mzk1NzczfQ.ef2uwEY9te8_2MYo0lmlTujwWfTuroRoIYfFa8RNhPc
 
}


````
**Response**
````
{
 

    "msg": "New password sent successfully"

 
}
````

 # 7. PloteRoute.js
### 7.1. **Get Requst**
 ### **Test1** get all plots (200 OK)
***

**API**
localhost:4400/Green_Thumb/Plots
***
  
**Header**
````
 Authorization eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg  
````
**Response**
````
{
  [
    {
        "plot_id": 1,
        "garden_id": 1,
        "user_id": 1,
        "plot_number": 1,
        "size": "10*10",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 2,
        "garden_id": 1,
        "user_id": 2,
        "plot_number": 2,
        "size": "15*15",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 3,
        "garden_id": 2,
        "user_id": 3,
        "plot_number": 1,
        "size": "20*20",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 4,
        "garden_id": 2,
        "user_id": 4,
        "plot_number": 2,
        "size": "25*25",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 5,
        "garden_id": 3,
        "user_id": 5,
        "plot_number": 1,
        "size": "30*30",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 6,
        "garden_id": 3,
        "user_id": 6,
        "plot_number": 2,
        "size": "35*35",
        "created_at": "2024-06-14T05:14:52.000Z",
        "updated_at": "2024-06-14T05:14:52.000Z"
    },
    {
        "plot_id": 7,
        "garden_id": 4,
        "user_id": 7,
        "plot_number": 1,
        "size": "40*40",
        "created_at": "2024-06-14T05:20:52.000Z",
        "updated_at": "2024-06-14T05:20:52.000Z"
    },
    {
        "plot_id": 8,
        "garden_id": 4,
        "user_id": 8,
        "plot_number": 2,
        "size": "45*45",
        "created_at": "2024-06-14T05:21:52.000Z",
        "updated_at": "2024-06-14T05:21:52.000Z"
    },
    {
        "plot_id": 9,
        "garden_id": 5,
        "user_id": 9,
        "plot_number": 1,
        "size": "50*50",
        "created_at": "2024-06-14T05:22:52.000Z",
        "updated_at": "2024-06-14T05:22:52.000Z"
    }
]
}
````

### **Test2** get all plots (401 Unauthorized)
***

**API**
localhost:4400/Green_Thumb/Plots
***
 **Header**
````
 Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg
```` 

**Response**
````
{
 
 
    "message": "Access token required"

}
````
### 7.2. **Get Requst by id**
 ### **Test1** get plot without token(401 Unauthorized)
***

**API**
localhost:4400/Green_Thumb/Plots/1
***
  
**Header**
````
empty
````
**Response**
````
{
    "message": "Access token required"
}
````

### **Test2** get a specific  plot by it's id (200OK)
***

**API**
localhost:4400/Green_Thumb/Plots/1
***
 **Header**
````
 Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg
```` 

**Response**
````
{
    "plot_id": 1,
    "garden_id": 1,
    "user_id": 1,
    "plot_number": 1,
    "size": "10*10",
    "created_at": "2024-06-14T05:14:52.000Z",
    "updated_at": "2024-06-14T05:14:52.000Z"
}
````
### **Test3** get Plot by ID that does not exist (404 Not Found)
***

**API**
localhost:4400/Green_Thumb/Plots/20
***
 **Header**
````
 Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg

```` 

**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "20",
            "msg": "Plot ID does not exist in the database",
            "path": "id",
            "location": "params"
        }
    ]
}
````

### 7.3. **POST Requst**
 ### **Test1** adding plot by volunteer (403Forbidden)
***

**API**
localhost:4400/Green_Thumb/Plots
***
  
**Header**
````

Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg
````
**Body**
````

{
    "garden_id": 1,
    "user_id": 1,
    "plot_number": 5,
    "size": "10*10"
  }

````
**Response**
````
{
    "message": "Access denied"
}
````

### **Test2** create a new plot (201Created)
***

**API**
localhost:4400/Green_Thumb/Plots
***
 **Header**
````
 Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImJhcmFhX2FkbWluIiwiZW1haWwiOiJzMTIwMjgxNjlAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3NTA3MywiZXhwIjoxNzE4Mzc4NjczfQ.63k0AwRdMRVpPoCIQJyoWd-RzGKxW6sBqmLinD_CfKE

```` 
**Body**
````

{
    "garden_id": 1,
    "user_id": 1,
    "plot_number": 5,
    "size": "10*10"
  }

````
**Response**
````
{
    "message": "Plot created successfully",
    "plotId": 10
}
````
### **Test3** adding new plots with wrong format of size (400 Bad Request )
***

**API**
localhost:4400/Green_Thumb/Plots
***
 **Header**
````
{
 Authorization 
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6Im1vbmEiLCJlbWFpbCI6Im1vbmFAZXhhbXBsZS5jb20iLCJyb2xlIjoidm9sdW50ZWVyIiwiaWF0IjoxNzE4MzcyNzg4LCJleHAiOjE3MTgzNzYzODh9.hGZv_ZTNURgWqNyrg1hQTUkPO5mH4ZjHrVB9Q_0Scsg
}

```` 
**Body**
````

{
    "garden_id": 1,
    "user_id": 1,
    "plot_number": 5,
    "size": "10x10"
  }

````
**Response**
````
{
    "errors": [
        {
            "type": "field",
            "value": "10x10",
            "msg": "Size must be in the format \"width*height\"",
            "path": "size",
            "location": "body"
        }
    ]
}
````
### 7.3. **PUT Requst**
 ### **Test1** update a plot by id (200 OK)
***

**API**
localhost:4400/Green_Thumb/Plots/1
***
  
**Header**
````

Authorization
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1c2VybmFtZSI6ImJhcmFhX2FkbWluIiwiZW1haWwiOiJzMTIwMjgxNjlAc3R1Lm5hamFoLmVkdSIsInJvbGUiOiJhZG1pbiIsImlhdCI6MTcxODM3NTA3MywiZXhwIjoxNzE4Mzc4NjczfQ.63k0AwRdMRVpPoCIQJyoWd-RzGKxW6sBqmLinD_CfKE
````
**Body**
````
{
   
    "garden_id": 1,
    "user_id": 1,
    "plot_number": 7,
    "size": "10*20"
}
````
**Response**
````
{
    "message": "Plot updated successfully"
}
````
### 7.4. **DELETE Requst**
 ### **Test1** delete plot by it's id without token  (401Unauthorized)
***

**API**
localhost:4400/Green_Thumb/Plots/9
***
  
**Header**
````
empty
````
**Response**
````
{
    "message": "Access token required"
}
````
 # 8.ResourceRoute.js
### 8.1. **Get Requst**
**API** localhost:4400/Green_thumb/resource

### 8.2. **Get Requst resource_ByIdOwner**
**API** localhost:4400/Green_Thumb/resource/1

### 8.3. **DELETE Requst**
**API** localhost:4400/Green_Thumb/resource/2

### 8.4. **PUT Requst**
**API** localhost:4400/Green_thumb/resource/3

### 8.5. **POST Requst**
**API** localhost:4400/Green_Thumb/resource

 # 9.PartenersRoute.js
### 9.1. **Get Requst**
**API** localhost:4400/Green_Thumb/localpartner
### 9.2. **Get Requst ById**
**API** localhost:4400/Green_Thumb/localpartner/20
### 9.3. **Get Requst By name**
**API** localhost:4400/Green_Thumb/localpartner/name/Healthy Harvest
### 9.4. **DELETE Requst**
**API** localhost:4400/Green_Thumb/localpartner/4
### 9.5. **PUT Requst**
**API** localhost:4400/Green_Thumb/localpartner/8
### 9.6. **POST Requst**
**API** localhost:4400/Green_Thumb/localpartner
 # 10.UsersRoute.js
### 10.1. **Get Requst**
**API** localhost:4400/Green_Thumb/user
### 10.2. **Get Requst By name**
**API** localhost:4400/Green_Thumb/user/Name/samaa
### 10.3. **Get Requst By ID**
**API** localhost:4400/Green_Thumb/user/6
### 10.4. **DELETE Requst**
**API** localhost:4400/Green_Thumb/user/1
### 10.5. **PUT Requst**
**API** localhost:4400/Green_Thumb/user/5
### 10.6. **POST Requst**
**API** localhost:4400/Green_Thumb/user






