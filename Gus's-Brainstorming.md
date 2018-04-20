Inspirations:
* [TreeSheets.](https://github.com/aardappel/TreeSheets) I use TreeSheets for my note-taking/mind-mapping, and have found that its layout is perfect for how I actually think.

My goals in developing todo-tree are twofold:
1. __To replace my daily-driver todo list app (Wunderlist).__ This is key. Whatever we make here, I want it to be _good_; I don't need it to serve the entire world's needs, but I need it to serve my needs as well as Wunderlist does now, while also being just as reliable.
2. __To be a learning project for new languages.__ Namely Haskell, and possibly Rust. Just because it's a learning project, though, doesn't mean it shouldn't be good; this is why I emphasize the first point. 

If todo-tree is going to replace my daily-driver todo list, it will need to meet the following requirements:
* Accessible anywhere.
* Reliable, both in terms of uptime and in terms of the data not getting lost.
* Supports due dates/deadlines.
* Supports repeating tasks.
* Has a method of delivering timely notifications.
* Can integrate with Google Calendar.
** I would eventually like to have this implement its own calendar if possible
* Supports multiple task lists.
* Supports subtasks.
* Supports attached notes.
** Does this also include just a general notes taking functionality?

Here are the possible ways we might achieve these requirements.
1. For right now this implies
  * Runs on a "cloud" (i.e. a VPS)
  ** Should we use an existing http server? We could use CGI or some Haskell server.
  *** We could also write our own, I don't know how feasible this is though.
  * Has a webapp
  ** How should this be handled?