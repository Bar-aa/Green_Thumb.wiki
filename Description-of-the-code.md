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
     



