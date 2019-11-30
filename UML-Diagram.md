[High Resolution Image](https://i.imgur.com/Gaq02Vl.png)
![](https://i.imgur.com/Gaq02Vl.png)

# Design Pattern notes
### Adapter Pattern
The adapter pattern is used in all the ArrayAdapters of the ListViews/RecyclerViews (eg. UserListAdapter, MoodEventAdapter). The intent is to convert the interface of a class into another interface that clients except. In the ArrayAdapters, the objects corresponding to the Adapter type (eg. User, MoodEvent) are converted to a ViewHolder that displays the object's info. The ViewHolder is used by the ListView or Recycler view. 

### Bridge Pattern
The bridge pattern is used in the MoodEventService and UserService and their corresponding interfaces IMoodEventServiceProvider and IUserServiceProvider. The abstraction is decoupled from its implementation. The component is decomposed into interface and implementation. The interface objects (IMoodEventServiceProvider and IUserServiceProvider) are the "handles" used by the clients, and the implementation (MoodEventService and UserService) is safely encapsulated so that it may continue to evolve or to even be entirely replaced. 

### Observer Pattern
The observer pattern is used in the MoodEventService and UserService and all of the activities and fragments that use them. These classes provide interfaces that other objects can implement in order to subscribe to updates from the MoodEventService and UserService. The interfaces are implemented in the MoodHistoryFragment, FeedFragment, SearchFragment, MapFragment, and FollowRequestActivity to automatically update their lists with new objects.