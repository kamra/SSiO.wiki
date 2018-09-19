### Drop all the databases 

### Use Case

### Using Context Broker

* There are five basic operations (verbs): **POST**, **PUT**, **PATCH**, **GET**, and **DELETE**

1. **POST:**
`curl localhost:1026/<operation_url> -s -S [headers]' -d @- <<EOF
 [payload]
 EOF`

2. **PUT:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X PUT -d @- <<EOF
[payload]
EOF`

3. **PATCH:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X PATCH -d @- <<EOF
[payload]
EOF`

4. **GET:** 
`curl localhost:1026/<operation_url> -s -S [headers]`

5. **DELETE:** 
`curl localhost:1026/<operation_url> -s -S [headers] -X DELETE`

**Headers for request and response**

1. **Request header **
`curl ... --header 'Accept: application/json' ...` **(Only JSON supported?)**

2.** Response header**
`curl ... --header 'Content-Type: application/json' ...`**(Only JSON supported?)**