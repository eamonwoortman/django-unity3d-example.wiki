### Extending the backend

There will probably come a point in time where you want to extend the backend, this page describes those steps.
In this example we will be creating a method to get all the scores from the user which is logged in.

**Extending the API**

First of, you may want to start with creating a new API method. You can do this by using an existing APIView or creating a new one entirely. For the sake of this example, we will be creating a new APIView so you know where to start. Normally you would tweak the ScoreAPI to return a different queryset.

Let's begin with creating a new APIView. Open **api.py** and add the following class:



    
    class GetUserScores(GenericAPIView):
	    def get(self, request, format=None):
	        scores = Score.objects.all()
	        serializer = ScoreSerializer(scores, many=True)
	        return Response(serializer.data)



To make this new GetUserScores method work, let's add a new route.
Open **urls.py** and begin by adding  `, GetUserScores` an import for the new apiview;

        
    from unitybackendapp.api import ScoreAPI, UserAPI, GetAuthToken, SavegameAPI, GetUserScores


Now before this line: 

    url(r'^api/score', ScoreAPI.as_view()),
add:

    url(r'^api/scores', GetUserScores.as_view()),

Now open your browser and head to http://localhost:8000/api/scores/.
This should give you a list of all the scores of all users. Suppose we only want to list the scores of the logged in users, we would have to tweak the apiview a bit.

Let's open up **api.py** again and change this line from GetUserScores view : 

    scores = Score.objects.all()
to:

    scores = Score.objects.all().filter(owner=request.user)


Now logout from the admin panel if you haven't already done so. If we now run this it will result in the following error:

    int() argument must be a string or a number, not 'AnonymousUser'
This is because request.user is not set to a proper User object but an AnonymousUser object which has no valid pk(id).

To fix this we must make sure this method can only be called by authenticated users.

Add the following lines to the top of the GetUserScores class:

        authentication_classes = (authentication.TokenAuthentication, authentication.SessionAuthentication,)
        permission_classes = (permissions.IsAuthenticated,)
    
This will make sure only authenticated users can access this class by means of the token authentication.
If you run it again you will see a nice json object with the authentication error.

    {
        "detail": "Authentication credentials were not provided."
    }

Now if you log in again at the admin panel you will see that only the scores of that particular user is shown. Our API method is now done. 


**Simplifying the APIView**

We have established that our GetUserScores apiview can now list all the scores of the authenticated user. 
In the django-rest-framework alot of functionalities are already built and ready to use. Let's get rid of the custom query and find a more generic solution. 

Replace the GetUserScores class with the following code:
