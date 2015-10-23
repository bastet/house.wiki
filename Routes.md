## Routes available on bastet.house

 - GET / *
   - Redirects (307) to the local IP of the bastet server for this house, with the given path/parameters/headers.
 - PUT /
   - Body: Contains public key of this instance
```
{
    key: "Public Key (SSH Key?)",
    invite: "Invite Key (Ask us nicely)",
    url: "URL of your bastet server (within the LAN)",
}
```
   - Register a new bastet local instance
 - GET /token
   - Returns a token string (see PATCH /)
 - PATCH /
   - Body: Signed local IP address
```
{
    url: "URL of your bastet server (within the LAN)",
    key: "Public Key (SSH Key?)",
    signature: "Signature of url field with key"
}
```
   - Change the binding for the given bastet server (ID by key)