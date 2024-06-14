This is a description of the project and the codes contained in it
#  1.DataBase folder 
  ### 1.1.**greenthumb.sql**
 which contains tables, relationships, etc.
#  2.config folder
  ### 2.1.**dbconnection.js**
  Using the MySQL library, this code establishes a connection to a MySQL database. The module exports the ConnectToDB method that we used to establish the connection, and it uses console logs to report if the connection attempt succeeded or failed.
#  3.middleware folder
  ### 3.1.**authenticateToken.js**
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
  ### 3.2.**authorize.js**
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