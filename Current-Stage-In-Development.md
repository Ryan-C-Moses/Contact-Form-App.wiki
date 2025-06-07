# Project Overview

    * Docker:
        * Database Container: _contact-form-mongo_
            docker run --name contact-form-mongo --network contact-form-network -e MONGO_INITDB_ROOT_USERNAME=root -e MONGO_INITDB_ROOT_PASSWORD=password -e MONGO_INITDB_DATABASE=contact-form -p 27017:27017 -d mongo
            docker run -it --rm --network contact-form-network mongo mongosh --host contact-form-mongo -u root -p password --authenticationDatabase admin contact-form
        * Backend App: **_is still local_**
        * Frontend App: **_is still local_**
        
    * Commands


### _**Current Step**_
- Finished app locally

### _**Next Steps**_
Get that app containerized. Frontend, Backend, and Database. Look into the steps of hosting. Organize any secrets and env variables and figure how to prepare the app.

### _**Future Goals**_
- Host app on AWS, Azure, or Google Cloud