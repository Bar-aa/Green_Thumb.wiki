This is a description of the project and the codes contained in it
#  1. DataBase folder 
  ### 1.1. **greenthumb.sql**
 which contains tables, relationships, etc.
#  2. config folder
  ### 2.1. **dbconnection.js**
  Using the MySQL library, this code establishes a connection to a MySQL database. The module exports the ConnectToDB method that we used to establish the connection, and it uses console logs to report if the connection attempt succeeded or failed.
#  3. middleware folder
 ### **Verify-Token**
  ### 3.1. **authenticateToken.js**
This code makes sure that requests follow JWT authentication guidelines, determines whether the token may be revoked, and confirms the authenticity of the token before permitting access to restricted routes.
```const jwt = require('jsonwebtoken');
const { isBlacklisted} = require('../Services/logout');
const authenticateToken = (req, res, next) => {
    const token = req.header('Authorization');
    if (isBlacklisted(token)) {
        return res.status(401).json({ message: 'Token revoked' });
    }
    if (!token) {
        return res.status(401).json({ message: 'Access token required' });
    }
    try {
        const decoded = jwt.verify(token, process.env.JWT_SECRET);
        req.user = decoded;
        next();
    } catch (error) {
        res.status(403).json({ message: 'Invalid token' });
    }
};
module.exports = {
    authenticateToken,
};
````
  ### 3.2. **authorize.js**
An array of permitted roles is the parameter for the authorizeRoles
The request (req), response (res), and next (next) objects can be accessed by the middleware function that is returned.

````
const authorizeRoles = (roles) => (req, res, next)  => {
    if (!req.user || !roles.includes(req.user.role) ) {
        return res.status(403).json({ message: 'Access denied' });
    }
    next();
}

module.exports = {
    authorizeRoles
};
  ````
#  4. Validation folder
This folder was introduced, and it contains validation for every scenario conceivable.
By confirming that the system, procedure, or product operates as anticipated and satisfies user expectations
We used validation tools such as **joi and express-validator** to validate the incoming data and ensure it complies with the required formats and restrictions before processing.
###      4.1. VolunteerValidation.js
###      4.2. userValidation.js
###      4.3. UserSignUpValidation.js
###      4.4. SignInValidation.js
###      4.5. Resourcevalidation.js
###      4.6. plotValidator.js
###      4.7. partnersvalidation.js
###      4.8. KnowledgeValidation.js
###      4.9. gardenValidator.js
###      4.10. EmailValidation.js
###      4.11. authorValidator.js
###      4.12. cropValidator.js
###      4.13. cropRotationValidator.js
###      4.14. userValidator.js
#  5. Services folder 
This folder contains the server for all possible features, in which the process of receiving and processing the request takes place, as the status code, in the event of an error, calls for the persistance functions.
###      5.1. CropPlaningService.js
###      5.2. CropsService.js
###      5.3. gardenService.js
###      5.4. KnowledgeSharing.js
###      5.5. LocalPartnership.js
###      5.6. logout.js
###      5.7. plotService.js
###      5.8. resource.js
###      5.9. roleHandlers.js
###      5.10. token_generate.js
###      5.11. user.js
###      5.12. UserSignInServices.js
###      5.13. UserSignUpServices.js
###      5.14. verifictionEmailService.js
###      5.15. Volunteer.js
###      5.16. WeatherService.js
###      5.17. SoilInfoService.js
###      5.18. PestService.js
#  6. Persistence folder 
###      6.1. CropsConfig.js
###      6.2. CropsPlaningPersistence.js
###      6.3. EmailPresistance.js
###      6.4. gardenPersistence.js
###      6.5. KnowledgeConfig.js
###      6.6. partnerpersistance.js
###      6.7. plotPersistence.js
###      6.8. resourcepresistence.js
###      6.9. signinPersistence.js
###      6.10. userPersistence.js
###      6.11. UserSignUpPersistence.js
###      6.12. VolunteerPersistence.js
#  7. routes
###      7.1. CropPlaning.js
###      7.2. Crops.js
###      7.3. EmailRoute.js
###      7.4. gardensRouter.js
###      7.5. KnowledgeRoute.js
###      7.6. LocalPartnershipRoute.js
###      7.7. PestRoute.js
###      7.8. plotsRouter.js
###      7.9. resourceRoute.js
###      7.10. signRoute.js
###      7.11. SoilInfoRoute.js
###      7.12. userRoute.js
###      7.13. VolunteerRoutes.js
###      7.14. weatherRoute.js
#  8. index file 
The Express.js application that this code creates is configured with middleware to handle requests, routing, and error handling. It creates an API connection, specifies routes for managing user authentication requests, and does other necessary operations.
The code loads environment variables from a.env file into process.env using the dotenv module. This enables the safe storage and retrieval of private data within the application, including database credentials, API keys, and other parameters.
Require() calls are used in the code to import required modules, including body-parser, cors, and express. In order to enable cross-origin resource sharing (CORS), parse request bodies, and construct and configure the Express.js application, these modules are necessary.
Database Connection: From./config/dbconnection, a database connection configuration is imported by the code. It's possible that this file has code for using a library like sequelize or mongoose to connect to the database.
Express App Setup: The code calls express() and assigns the result to the variable app, initializing an Express.js application. App is then used to apply middleware functions to the application.CORS, URL-encoded body processing, and JSON parsing are handled via use().
Route Setup: The code mounts route handlers under the /APIS prefix using app.use() after importing them from./routes/userRoute. Accordingly, routes specified in userRoute will be reachable via the /APIS URL address.
middleware for handling errors: To capture errors that arise throughout the request-response cycle, a middleware function for handling errors is constructed using app.use(). This intermediateware

````
const express = require("express");
const cors = require("cors");
require('dotenv').config(); 
const bodyParser = require("body-parser");
const cropsRotations = require('./routes/CropPlaning');
const RouteKnowledge = require('./routes/KnowledgeRoute');
const gardensRouter = require('./routes/gardensRouter');
const plotsr = require('./routes/plotsRouter');
const signRoutes = require('./routes/signRoute');
const usersRoute=require('./routes/userRoute');
const resource=require('./routes/resourceRoute');
const localpartnerships=require('./routes/LocalPartnershipRoute');
const crops = require('./routes/Crops');
const RouteVolunteers=require('./routes/VolunteerRoutes');
const weather=require('./routes/weatherRoute');
const SoilInfo=require('./routes/SoilInfoRoute');
const PestInfo=require('./routes/PestRoute');
const RouteEmail=require('./routes/EmailRoute');
// Middleware
const app = express(); 
app.use(express.json());
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({extended:true}));
app.use(cors());
// Routes
app.use('/Green_Thumb/localpartner', localpartnerships);
app.use('/Green_Thumb/KnowledgeSharing', RouteKnowledge);
app.use('/Green_Thumb/user', usersRoute);
app.use('/Green_Thumb/', signRoutes);
app.use('/Green_Thumb/Gardens', gardensRouter);
app.use('/Green_Thumb/weather', weather);
app.use('/Green_Thumb/Crops', crops);
app.use('/Green_Thumb/Crop-rotations', cropsRotations);
app.use('/Green_Thumb/Plots', plotsr);
app.use('/Green_Thumb/Volunteer', RouteVolunteers);
app.use('/Green_Thumb/resource',resource);
app.use('/Green_Thumb/SoilInfo', SoilInfo);
app.use('/Green_Thumb/PestInfo', PestInfo);
app.use('/Green_Thumb/Email',RouteEmail);
// Error handling middleware
app.use((err, req, res, next) => {
    err.statusCode = err.statusCode || 500;
    err.message = err.message || "Internal Index Error";
    res.status(err.statusCode).json({
        message: err.message,
    });
});

// Start the server
const PORT = process.env.PORT || 4400; // Use the PORT environment variable or default to 4400
app.listen(PORT, () => {
    console.log(`Server started on Port ${PORT}`);
});    
 ````


