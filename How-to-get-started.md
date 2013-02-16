## Welcome

This page describes how you can get yourself involved with the development of HPX. Here are some easy things to do.
 
The basic approach is to find something fun you want to fix, hack it up, and send a 'git diff' as a mail attachment to gopx@cct.lsu.edu with a Subject prefixed with 'PATCH', as well as: "made available under the Boost Software License V1" license statement. It should be easy! We also need a real name for the git commit logs if you usually use an alias.
 
If you create new files, please use our License Header:

    //  Copyright (c) <year> <your name>
    //
    //  Distributed under the Boost Software License, Version 1.0. (See accompanying
    //  file LICENSE_1_0.txt or copy at http://www.boost.org/LICENSE_1_0.txt)

Please avoid larger reformatting of the code for the time being (except for the tasks listed below).
 
If the task is really quick and easy, 'just do it'. However, if you think it will take you some time, and/or need partitioning (eg. some big, scalable cleanup that many people can help out with), then please:
* add a comment to the ticket that you're starting work on it
* please provide updates each week or so, otherwise someone else may take the issue
* please take only one part of the task at a time.
 
If a task has an owner without an update in a week, feel free to notify them that you're taking that on yourself, and of course if you realize you can't complete a task - please update it in the [ticket system](https://github.com/STEllAR-GROUP/hpx/issues).
 
Even if you are deeply skilled, please consider doing one little easy hack, to get used to the process. After that, you are invited to move on up to the more difficult tasks, leaving some of the easy tasks to others so they can get involved and achieve change themselves. The quicker you move up the pile, the more quickly you can be making large scale, user-visible changes and improvements to HPX - of which these easy hacks are just the tip of a very interesting iceberg.

Before we get to the list of possible tasks, here is some additional information to get you started.
 
## Getting Started
 
### Get a login on Github [here](https://github.com/) and fork the HPX repository to your Github account. 
 
All new and old bugs in HPX can be found in [our ticket system](https://github.com/STEllAR-GROUP/hpx/issues). Especially with new incoming bugs, it is helpful to test the bug on your own computer/operating system and comment in the bug entry whether you can or cannot confirm the bug and under what circumstances it affects you.
 
### Getting a build - if necessary
 
Some but not all tasks require you to have built HPX. Even if that is not required, your feedback can be helpful to us - so - please try. The master build instructions are [here](http://stellar.cct.lsu.edu/files/hpx_0.9.5/html/hpx/tutorial/getting_started.html) with more stuff under development.
 
### Hacking help
 
If you need to search constructs in the code, there is a code search engine at the [Ohloh HPX page](http://code.ohloh.net/project?pid=&ipid=309791).