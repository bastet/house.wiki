## Routes available on bastet.house

 - GET / *
   - Redirects to the local IP of the bastet server for this house, with the given path/parameters/headers.
 - PUT /
   - Body: Contains public key of this instance
   - Register a new bastet local instance
 - PATCH /
   - Body: Signed local IP address
   - Change the binding for the given bastet server (ID by key)