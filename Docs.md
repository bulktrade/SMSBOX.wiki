## Documentation of JWT authentication
### Receive new Access token using valid credentials  
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/authentication</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>POST</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td><strong>Required:</strong><code>{ "email" : [alphanumeric], "password" : [alphanumeric] }</code></td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  201 Created <br /> <strong>Content:</strong> <code>{ "accessToken" : [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name" : "NotAuthenticated","message" : "Error","code" : 401,"className" : "not-authenticated","errors" : {}}</code></td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl -H "Content-Type: application/json" -X POST -d '{"email" : "admin@smsc.io","password" : "admin"}' http://localhost:3030/authentication</code></td>
    </tr>
  </tbody>
</table>      
### Notes
1. secretKey=smsbox         

## Restful Mapping of Feathers Service Methods                    
### Find
#### Retrieves a list of all resources from the service
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>GET</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  200 OK <br /> <strong>Content:</strong> <code>{ "total" : [number], "limit" : [number], "skip": [number], "data" : [ { "id" : [number], "email" : [alphanumeric], "permissions": [string] } ] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"Error","code":401,"className":"not-authenticated","errors":{}}</code></td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl http://localhost:3030/users</code></td>
    </tr>
  </tbody>
</table> 
### Get
#### Retrieves a single resource with the given id from the service
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users/:id</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>GET</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td><strong>Required: </strong><code>id[number]</code></td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  200 OK <br /> <strong>Content:</strong> <code>{ "id" : [number], "email" : [alphanumeric], "permissions": [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"Error","code":401,"className":"not-authenticated","errors":{}}</code> <br/>OR<br/><strong>Code:</strong>  404 Not Found <br /> <strong>Content:</strong> <code>{ "name": "NotFound", "message": "No record found for id = [number]", "code": 404, "className": "not-found", "errors": {} }</code> </td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl http://localhost:3030/users/1</code></td>
    </tr>
  </tbody>
</table> 
### Create
#### Creates a new resource with data
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>POST</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td><strong>Optional: </strong> <code>"id" : [number], "email" : [alphanumeric], "permissions": [string]</code></td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  201 Created <br /> <strong>Content:</strong> <code>{ "id" : [number], "email" : [alphanumeric], "permissions": [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"No auth token","code":401,"className":"not-authenticated","errors":{}}</code> <br/> OR <br/> <strong>Code:</strong>  500 Internal Server Error <br /> <strong>Content:</strong> <code>{
  "name": "GeneralError",
  "message": "ER_BAD_FIELD_ERROR: Unknown column columnName = [string], "code": 500, "className": "general-error", "data": {}, "errors": {} }</code> </td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl -H "Content-Type: application/json" -X POST -d '{ "email": "smsbox@sms.io", "password": "smsbox" }' http://localhost:3030/users</code></td>
    </tr>
  </tbody>
</table> 
### Update
#### Replaces the resource identified by id with data
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users/:id</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>PUT</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td><strong>Required: </strong><code>id[number]</code></td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td><strong>Optional: </strong> <code>"id" : [number], "email" : [alphanumeric], "permissions": [string]</code></td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  200 OK <br /> <strong>Content:</strong> <code>{ "id" : [number], "email" : [alphanumeric], "permissions": [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"No auth token","code":401,"className":"not-authenticated","errors":{}}</code> <br/> OR <br/> <strong>Code:</strong>  404 Not Found <br /> <strong>Content:</strong> <code>{ "name": "NotFound", "message": "No record found for id = [number]", "code": 404, "className": "not-found", "errors": {} }</code></td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl -H "Content-Type: application/json" -X PUT -d '{ "email": "smsbox@sms.io", "password": "smsbox" }' http://localhost:3030/users/1</code></td>
    </tr>
  </tbody>
</table> 
### Patch
#### Merges the existing data of the resource identified by id with the new data
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users/:id</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>PATCH</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td><strong>Required: </strong><code>id[number]</code></td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td><strong>Optional: </strong> <code>"id" : [number], "email" : [alphanumeric], "permissions": [string]</code></td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  200 OK <br /> <strong>Content:</strong> <code>{ "id" : [number], "email" : [alphanumeric], "permissions": [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"No auth token","code":401,"className":"not-authenticated","errors":{}}</code> <br/> OR <br/> <strong>Code:</strong>  404 Not Found <br /> <strong>Content:</strong> <code>{ "name": "NotFound", "message": "No record found for id = [number]", "code": 404, "className": "not-found", "errors": {} }</code></td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl -H "Content-Type: application/json" -X PATCH -d '{ "email": "smsbox@sms.io" }' http://localhost:3030/users/1</code></td>
    </tr>
  </tbody>
</table> 
### Remove
#### Removes the resource with id
<table>
  <tbody>
    <tr>
      <td><strong>URL</strong></td>
      <td><code>/users/:id</code></td>
    </tr>
    <tr>
      <td><strong>Method</strong></td>
      <td><code>DELETE</code></td>
    </tr>
    <tr>
      <td><strong>URL Params</strong></td>
      <td><strong>Required: </strong><code>id[number]</code></td>
    </tr>
    <tr>
      <td><strong>Data Params</strong></td>
      <td>None</td>
    </tr>
    <tr>
      <td><strong>Success Response</strong></td>
      <td><strong>Code:</strong>  200 OK <br /> <strong>Content:</strong> <code>{ "id" : [number], "email" : [alphanumeric], "permissions": [string] }</code></td>
    </tr>
    <tr>
      <td><strong>Error Response</strong></td>
      <td><strong>Code:</strong>  401 UNAUTHORIZED <br /> <strong>Content:</strong> <code>{"name":"NotAuthenticated","message":"No auth token","code":401,"className":"not-authenticated","errors":{}}</code> <br/> OR <br/> <strong>Code:</strong>  404 Not Found <br /> <strong>Content:</strong> <code>{ "name": "NotFound", "message": "No record found for id = [number]", "code": 404, "className": "not-found", "errors": {} }</code></td>
    </tr>
    <tr>
      <td><strong>Sample Call</strong></td>
      <td><code>curl -X DELETE http://localhost:3030/users/1</code></td>
    </tr>
  </tbody>
</table> 