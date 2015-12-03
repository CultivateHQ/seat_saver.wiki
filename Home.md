# Phoenix with Elm

Thank you to everyone who has read this wiki and responded with issues and feedback. It is very much appreciated. However I decided that it would be best now to make this into a proper series of blog posts on the Cultivate website. It was growing arms and legs! I've linked to each of the posts below for completeness.

Thank you for your patience. :)


## Tutorials

Each of the steps below has an associated commit so that you can just look at the diffs if you rather not read through each of the steps.

See below for gotchas.

[1. Creating a Phoenix project](http://www.cultivatehq.com/posts/phoenix-elm-1)

[2. Getting Phoenix and Elm to play together](http://www.cultivatehq.com/posts/phoenix-elm-2)

[3. Adding a simple View](http://www.cultivatehq.com/posts/phoenix-elm-3)

[4. Adding a Model and enhancing the View](http://www.cultivatehq.com/posts/phoenix-elm-4)

[5. Type annotations](http://www.cultivatehq.com/posts/phoenix-elm-5)

[6. Adding an Update](http://www.cultivatehq.com/posts/phoenix-elm-6)

[7. Signals](http://www.cultivatehq.com/posts/phoenix-elm-7)

[8. Introducing Effects](http://www.cultivatehq.com/posts/phoenix-elm-8)

[9. Creating a data API in Phoenix and then consuming in Elm over HTTP.](http://www.cultivatehq.com/posts/phoenix-elm-9)

[10. Upgrading to Elm 0.16.0](http://www.cultivatehq.com/posts/phoenix-elm-10)


## Upcoming ...

The following parts have yet to be written but they're hopefully not too far away.

* Getting data from Phoenix using Channels
* Interacting via Channels


### Gotchas

##### Help! My Elm file won't stop compiling! (Hat tip to @scrogson)

If you put your *elm* folder in the *web/static* folder it can cause a cascade compile when you run the Phoenix server (i.e. the first compile will trigger another compile, which will trigger another compile etc.). This is because the *web/static* folder is watched by Brunch by default (although you can change this if you want to). Sticking to using the *web* folder (i.e. *web/elm*) as we do in the tutorial for an easy life. See [part 2](http://www.cultivatehq.com/posts/phoenix-elm-2) for more info.

##### OSX El-Captian Phoenix 0.17 upgrade to 1.0.3 Postgres-ecto-create issue (submitted by @yeongsheng-tan)
Thought this might be useful for people following the tutorial attempting to get Phoenix 1.0.3 Postgresql 9.x up and running on OSX El-Captian hitting postgres-ecto-create permission related warnings/errors when upgrading from an existing Phoenix 0.17 install.

http://blog.jasonkim.ca/blog/2015/09/01/setting-up-phoenix-1-dot-0-on-mac-os-x-yosemite/

e.g. 
* (Mix) The database for SeatSaver.Repo couldn't be created, reason given: psql: FATAL:  role "postgres" does not exist
* (Mix) The database for SeatSaver.Repo couldn't be created, reason given: psql: FATAL:  role "postgres" is not permitted to log in

##### 'permission denied' when attempting to install elm core packages on El Capitan (submitted by @yeongsheng-tan)

@yeongsheng-tan was getting a 'permission denied' issue when attempting to install elm core packages in [embedding elm into phoenix steps](https://github.com/CultivateHQ/seat_saver/wiki/2.-Adding-Elm#embedding-elm-into-phoenix)
```shell
elm package install -y
elm-package: /usr/bin/git: fileAccess: permission denied (Operation not permitted)
```
Solution is provided [here](https://github.com/elm-lang/elm-package/issues/109)

* Updated OSX El-Capitan [Elm installer required](http://install.elm-lang.org/Elm-Platform-0.15.1-el-capitan.pkg)


## Feedback

Any feedback, questions, complaints, bribes etc. are appreciated (well the first two anyway). Please submit as [issues](https://github.com/CultivateHQ/seat_saver/issues).