# Github Wiki Tutorial

## Github

We are using Github to host this wiki. It provides a space that everyone can get to and is 
not hosted on a service that requires payment. Hopefully this will provide some resilience 
in case of people problems, natural disasters or nuclear war. 

## Git

Git is a version control system that allows us to see what changed in a document or code over time,
and see who made what changes. When working on a collaborative project this has multiple advantages. 
This allows a person to work on a document or code and check it back into the system. If two or more
people were working on the same document, but their changes don't affect one another, it will all commit
without issue. If however there is a "collision", then the last person to commit must review the changes
to select what gets committed. This is a much better approach than having the last person overwrite all 
the changes someone else made. 

A lot of information about Git and how it works is in this free book - https://git-scm.com/book/en/v2

## Wiki
Wiki is defined as:
a website that allows collaborative editing of its content and structure by its users.

Since this is a collaborative project and the documentation will potentially be changing on a regular
basis we decided this was the best format for it. 
Here is the documentation about the details of what can be done:
https://help.github.com/articles/documenting-your-project-with-wikis/

### Editing Locally
What if I'm on a camping trip in the middle of nowhere and I must edit the wiki NOW!!!?

Well, first put the tech down and enjoy the outdoors; if you need help with that call me!
Second, I hope you cloned the wiki before you left. Github provides a link to clone the 
wiki but don't use the one provided. Use this one `git@github.com:ProjectPomegranate/ProjectPomegranate.wiki.git`
it will allow for the use of SSH and generally makes things a lot easier. 

basic git commands

#### Checkout the stuffs
`git clone git@github.com:ProjectPomegranate/ProjectPomegranate.wiki.git`

This will create a local copy of everything in the wiki at the time

Make your edits and when you are happy with it 

`git add .`

This will add the files you changed to the local repository

`git commit -m "Some notes about what you did"` <== Please don't use that message 

`git push`

This will upload your edits to the github website

It's technological magic... 
