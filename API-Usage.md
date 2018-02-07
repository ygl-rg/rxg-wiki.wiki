# HowTo

&nbsp; use any http client to send json encoded body to server and wait for response. Only POST method
is supported.

Examples: 

Python version:

    import requests
    
    resp = requests.post("service_host", json={"method": "Login", "params": ["test", "123"], "id": 1})
    res = resp.json()
    print res['result'], res['error']

JQuery version:
    
    $.ajax({
            type: "POST",
            url: "service_host",
            data: JSON.stringify({"method": "Login", "params": ["test", "123"], "id": 1}),
            success: function(resp) {
                        console.log(resp['result']);
                     },
            dataType: "json"
           });

client ought to check result['error']. If nothing happens, result['error'] will always be null otherwise 
there will be a json object which indicates what happened.

&nbsp;

#### &nbsp; Instructions:

> call Login and keep session id properly, session id usually is valid for one hour only.

> call GetGroupInfo to fetch relevant data such as groups & trackers. One user can join many groups. One group can have many trackers.

> call FindLastEvents to fetch the latest tracker events. 

> Note: when session expired, an error object {"declaredType: "SessionExpired"} will be returned and
> client should login again.




