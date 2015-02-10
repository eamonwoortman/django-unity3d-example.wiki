There will probably come a point in time where you want to extend the backend, this page describes those steps.
In this example we will be creating a method to get all the scores from the user which is logged in.

This will require three things;
* Extending the API in Django
* Creating Unit tests in Unity
* Extending the Backendmanager in Unity

----------


Extending the API
-----------------

First of, you may want to start with creating a new API method. You can do this by using an existing APIView or creating a new one entirely. For the sake of this example, we will be creating a new APIView so you know where to start. Normally you would tweak the ScoreAPI to return a different queryset.

Let's begin with creating a new APIView. Open **api.py** and add the following class:

```python
class GetUserScores(GenericAPIView):
    def get(self, request, format=None):
        scores = Score.objects.all()
        serializer = ScoreSerializer(scores, many=True)
        return Response(serializer.data)
```

So, what's going on here?
When the client does a GET request we get all the score objects, pass them on to a serializer and return the data.
You can implement any kind of sensable HTTP method, like GET, POST, PUT and DELETE.

To make this new GetUserScores method work, let's add a new route.
Open **urls.py** and begin by adding  `, GetUserScores` an import for the new apiview;
  
```python
from  unitybackendapp.api import ScoreAPI, UserAPI, GetAuthToken, SavegameAPI, GetUserScores
```


Now before this line: 
```python
url(r'^api/score', ScoreAPI.as_view()),
```
add:

```python 
url(r'^api/scores', GetUserScores.as_view()),
```

Now open your browser and head to [http://localhost:8000/api/scores/](http://localhost:8000/api/scores/), this should give you a list of all the scores of all users. 

Suppose we only want to list the scores of the logged-in user, we would have to tweak the APIView a bit.
Let's open up **api.py** again and change this line from GetUserScores view : 

```python
scores = Score.objects.all()
```
to:
```python 
scores = Score.objects.all().filter(owner=request.user)
```

Now logout from the admin panel if you haven't already done so. If we now run this it will result in the following error:

    int() argument must be a string or a number, not 'AnonymousUser'
This is because request.user is not set to a proper User object but an AnonymousUser object which has no valid pk(id).

To fix this we must make sure this method can only be called by authenticated users.

Add the following lines to the top of the GetUserScores class:
```python
authentication_classes = (authentication.TokenAuthentication, authentication.SessionAuthentication,)
permission_classes = (permissions.IsAuthenticated,)
```
This will make sure only authenticated users can access this class by means of the token authentication or session(cookie).
If you run it again you will see a nice json object with the authentication error.

```python
{
     "detail": "Authentication credentials were not provided."
}
```

Now if you log in again at the admin panel you will see that only the scores of that particular user is shown. Our API method is now done. 


----------


Simplifying the APIView (1/2)
-----------------------------

We have established that our GetUserScores apiview can now list all the scores of the authenticated user. 
In the django-rest-framework alot of functionalities are already built and ready to use. Let's get rid of the custom query and find a more generic solution. 

Replace the GetUserScores class with the following code:
```python
    class GetUserScores(ListAPIView):
	    authentication_classes = (authentication.TokenAuthentication, authentication.SessionAuthentication,)
	    permission_classes = (permissions.IsAuthenticated,)
	    queryset = Score.objects.all()
	    serializer_class = ScoreSerializer
```
If you run it again you will find out it still works but the results aren't filtered on user.
Regardless, if we take a look at our new class we see that we don't have to define any HTTP methods(get) or do a custom query on all the objects.
We only define a queryset and serializer, the ListAPIView uses these to create a list of objects and return them when a user does a GET request.

Anyway, let's fix the filter by implementing a filter_queryset method:
```python
    class GetUserScores(ListAPIView):
	    authentication_classes = (authentication.TokenAuthentication, authentication.SessionAuthentication,)
	    permission_classes = (permissions.IsAuthenticated,)
	    queryset = Score.objects.all()
	    serializer_class = ScoreSerializer
    
	    def filter_queryset(self, queryset):
	        return queryset.filter(owner=self.request.user)
```
Now whenever a request is done, the queryset used by the list method will be queried using an ```owner=self.request.user``` query

----------


Simplifying the APIView (2/2)
-----------------------------
In the beginning we decided to create a new APIView for this new score listing method. However, since we already have a ScoreAPI view, it would be more sensable to tweak that view instead.

To do this, first undo everything we've just done(including the routes and imports).
Now open up **api.py** and make sure ScoreAPI looks like this;

```python

class ScoreAPI(ListCreateAPIView):
    authentication_classes = (authentication.TokenAuthentication, authentication.SessionAuthentication,)
    permission_classes = (permissions.IsAuthenticatedOrReadOnly,)
    
    queryset = Score.objects.all()
    serializer_class = ScoreSerializer
    
    def filter_queryset(self, queryset):
        personal = self.request.QUERY_PARAMS.get('personal', None)
        if(personal is not None):
            queryset = queryset.filter(owner=self.request.user)
        return queryset.order_by('-score')[0:5]

    def perform_create(self, serializer):
        serializer.save(owner=self.request.user)

```
If you have paid any attention you will see we've added the following lines to the filter_queryset method:
```python
        personal = self.request.QUERY_PARAMS.get('personal', None)
        if(personal is not None):
            queryset = queryset.filter(owner=self.request.user)
        return queryset.order_by('-score')[0:5]

```
We have now used a query parameter to filter our queryset. If you were to open [http://localhost:8000/api/score](http://localhost:8000/api/score) in the browser, you will see the entire list like it supposed to. However, when you go to [http://localhost:8000/api/score?personal=1](http://localhost:8000/api/score?personal=1), it will show your personal list of scores.

----------

Resources
---------


For more information check out the Rest Framework documentation on [filtering](http://www.django-rest-framework.org/api-guide/filtering/).

Also, for more information about filtering querysets in general, visit the Django Documentation on [querysets](https://docs.djangoproject.com/en/1.7/ref/models/querysets/).

