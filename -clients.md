h2. *GET* /clients
Returns connected client Foundry Worlds

h3. Request
h4. Request URL
{panel}localhost:3010/clients?clientId=id
{panel}
h4. Request Headers
||Key||Value||Description||

h4. Request Parameters
||Parameter Type||Key||Value||Description||
|Query String Parameter|clientId|id|(Optional) Filter clients by their token/world|

h3. Response 
{code:title=200 OK|theme=FadeToGrey|linenumbers=true|language=xml|firstline=0001|collapse=true}{
    "total": 1,
    "clients": [
        {
            "id": "foundry-rQLkX9c1U2Tzkyh8",
            "token": "5e-faerun-map",
            "lastSeen": 1741126681381,
            "connectedSince": 1741126681381
        }
    ]
}{code}
