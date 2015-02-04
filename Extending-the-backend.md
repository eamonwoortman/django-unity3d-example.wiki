### Extending the backend

There will probably come a point in time where you want to extend the backend, this page describes those steps.
In this example we will be creating a method to get all the scores by one person.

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


Now after this line: 

    url(r'^api/score', ScoreAPI.as_view()),
add:

    url(r'^api/scores', GetUserScores.as_view()),

Now open your browser and head to http://localhost:8000/api/scores/.
This should give you a list of all the scores of all users. Suppose we only want to list the scores of the logged in users, we would have to tweak the apiview a bit.

Let's open up **api.py** again and change this line from GetUserScores view : 

    scores = Score.objects.all()
to:

    scores = Score.objects.all().filter(owner=request.user)


