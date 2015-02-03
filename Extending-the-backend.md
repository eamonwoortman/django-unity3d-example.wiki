### Extending the backend

There will probably come a point in time where you want to extend the backend, this page describes those steps.
In this example we will be creating a method to get all the scores by one person.

**Extending the API**
First of, you may want to start with creating a new API method. You can do this by using an existing APIView or creating a new one entirely. For the sake of this example, we will be creating a new APIView so you know where to start. Normally you would tweak the ScoreAPI to return a filtered queryset.
