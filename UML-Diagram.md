[High Resolution Image](https://i.imgur.com/Gaq02Vl.png)
![](https://i.imgur.com/Gaq02Vl.png)

# Design Pattern notes
### Adapter Pattern
The adapter pattern is used in all the ArrayAdapters of the ListViews/RecyclerViews (eg. UserListAdapter, MoodEventAdapter). The intent is to convert the interface of a class into another interface that clients except. In the ArrayAdapters, the objects corresponding to the Adapter type (eg. User, MoodEvent) are converted to a ViewHolder that displays the object's info. The ViewHolder is used by the ListView or Recycler view. 