To communicate with the back-end we use the standard [WWW class](http://docs.unity3d.com/ScriptReference/WWW.html), provided by Unity. One of the disadvantages of this standard Unity class is that it doesn't support any other [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes) then 200. Because we want our back-end and Unity to communicate according to HTTP(S) standards we need to somehow find a solution to this problem.

There are alternatives to the WWW class but for the purpose of this example we wanted to keep it simple and as portable as possible.

