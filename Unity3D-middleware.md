To communicate with the back-end we use the standard [WWW class](http://docs.unity3d.com/ScriptReference/WWW.html), provided by Unity. One of the disadvantages of this standard Unity class is that it doesn't support any other [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) then 200. Because we want our back-end and Unity to communicate according to HTTP(S) standards we need to somehow find a solution to this problem.

There are alternatives to the WWW class but for the purpose of this example we wanted to keep it simple and as portable as possible.

### Additional HTTP header
As a workaround we add another header to our HTTP requests and responses, called `X_UNITY_METHOD`. When Unity makes request to the back-end, it adds this custom header to its requests. Our **Unity3D middleware** will process this request and will use our custom HTTP status code header as the real status code. 

When the back-end responds, our **Unity3D middleware** will send change the HTTP status code to 200 and will add a custom header called `REAL_STATUS`, containing the actual status code of the response. Unity's WWW class therefor will always accept our response and by adding the custom header we can still have the original status code. 

