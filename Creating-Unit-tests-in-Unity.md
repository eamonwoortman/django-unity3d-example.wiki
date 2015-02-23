Now we have got our new API method, it is time to create a unit test. We do this by adding another test and validation method to the BackendTester class in the Unity project.

Open up **BackendTester.cs** and add the following code:

```csharp
    /// <summary>
    /// Test 12
    /// this should pass if the response contains an array of scores, ONLY from the admin user
    /// </summary>
    private void Test_12() {
        backendManager.Send(RequestType.Get, "score?personal=1", null, OnBackendResponse, authToken);
    }
    private void Validate_12(ResponseType responseType, JToken responseData) {
        //first validate the status
        Assert(responseType == ResponseType.Success, "responseType != Success, it's: " + responseType + ", data=" + responseData);
        //now check if the response body is an array and conatins elements 
        JArray jArray = (JArray)responseData;
        Assert(jArray != null, "responseData was not a valid JArray");
        Assert(jArray.Count > 0, "jsonArray does not have any elements");
        //lastly get the first item and check if the owner_name equals admin
        JToken token = jArray.GetItem(0);
        ValidateField<string>(token, "owner_name", AdminUsername);
    }
```

> NOTE: to make this test a valid one, make sure you've got atleast one or more score entries for the admin user and another user.

As you can see this is a simple test, this is because the API method only has two possible outcomes. In this example we only test the successful outcome. 

You can add any number of unit tests by adding a Test_X and Validate_X method where X stands for an incremental number which is higher than the last test method.
