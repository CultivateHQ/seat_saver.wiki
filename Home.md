# Putting an Elm in your Phoenixes

Alan gave [a talk at ElixirConf 2015](http://confreaks.tv/videos/elixirconf2015-phoenix-with-elm) on combining the [Phoenix web framework](http://www.phoenixframework.org/) with the [Elm programming language](http://elm-lang.org). This is the tutorial that is referred to in that talk.

The tutorial walks through the creation of a very basic seat saving application, like one you'd use when booking a flight for example. The application will do just enough to demonstrate the mechanisms for getting the two technologies talking to each other.

## Pre-requisites

You'll need to have the items below installed in order to follow along:

* [Erlang, Elixir and Phoenix](http://www.phoenixframework.org/docs/installation)
* [Elm](http://elm-lang.org/install)
* [Postgres](http://www.postgresql.org/download/) (or see [the Ecto guide](http://www.phoenixframework.org/docs/ecto-models) if you want to try using something else)

If you're brand new to Phoenix then I would suggest going through the [Guides on the Phoenix site](http://www.phoenixframework.org/docs/overview). That said, we will likely cover everything that you need to know as you need to know it here. There is also a [book](https://pragprog.com/book/phoenix/programming-phoenix) in beta on The Pragmatic Bookshelf.

If you're brand new to Elm then I would suggest the [Pragmatic Studio Elm course](https://pragmaticstudio.com/elm) as a great way to get into the language. Also, the [Elm Architecture Tutorial](https://github.com/evancz/elm-architecture-tutorial) is a great way to see how idiomatic Elm applications are constructed.

### Gotchas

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

## Versions used in this tutorial

* Erlang/OTP 18
* Elixir 1.1.1
* Phoenix 1.0.3
* Elm 0.15.1

## Tutorial

### TL;DR

Each of the steps below has an associated commit so that you can just look at the diffs if you rather not read through each of the steps.

### Feedback

Any feedback, questions, complaints, bribes etc. are appreciated (well the first two anyway). Please submit as [issues](https://github.com/CultivateHQ/seat_saver/issues).

### Steps

[1. Creating a Phoenix project](1.-Creating-a-Phoenix-project)

[2. Adding Elm](2.-Adding-Elm)

[3. Adding a simple View](3.-Adding-a-simple-View)

[4. Adding a Model](4.-Adding-a-Model)

[5. Type annotations](5.-Type-annotations)

[6. Adding an Update](6.-Adding-an-Update)

## Road Map

* Explain Elm Signals
* Upgrade to full StartApp
* Getting data from Phoenix over an HTTP data API
* Getting data from Phoenix using Channels
* Interacting via Channels