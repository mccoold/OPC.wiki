*This version has the first set of compute functionality.  
    * This includes classes and methods to manage all of the security objects.  
*This version also has some significant refactoring of the core code, this was probably the most disruptive version upgrade to the code yet.
      * Merged DBCS and JCS (create, delete, list) into one
* The reason I moved the code up by so much is many of the object names called by other gems changed so back versions of the client gems will no longer work and they will need to move to the latest versions as well.


* The documentation has been updated, it will continue to improve now that the 0.2.0 version is ready.