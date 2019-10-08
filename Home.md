# TimeTracker Wiki Page

Waktu is going away. Toggl exists, but I want to use this as an opportunity to learn to make a basic web app (a "Hello World. What time is it?" if you will)

## Project Goals

### Basic Goals
* Be able to set up (and store) projects I could charge time against
* Select which project I am currently working on and store the time
* Save time data
* Get a report upon request

### Pie-in-the-Sky Goals
_These are things I would make this project more awesome, but are not necessary_
* Some nice formatting with (or without) CSS
* Toast in the menu bar for easy access
* Usable from my phone

## Learning Objectives

* Introduction to GitHub
  * In dealing with the DAQmx Python API last Tech Week, I found that NI had published the API online via [GitHub](https://github.com/ni/nidaqmx-python). While I didn't have to deal with it more than learning to download something, the paradigm is something worth knowing as MCAS moves more code into the AzDO monolith.
* Basics of JavaScript
  * While it may just be another coding language, I've seen it, but never used it. I'd like to add it to my list of things I can say I've worked with, even if it is just for a short period of time.
* Web page design
  * Last time I touched working with a web page was about two decades ago.
* Update my working knowledge for NI
  * There is an update to the VeriStand database viewer going on at NI. They're using JavaScript and creating a stand alone web app instead of using C/C++/C# or even Python.

## Status
* Added Test Data for projects and categories to enable quicker testing/debugging
* Can collect project and category entries, populate dropdowns, and allow users to "begin" a task (with display of task started)
* Able to create category entries, display and save in localStorage.
* Able to create project entries, show them to user, and save them in localStorage.

## Lessons Learned

### HTML + JavaScript
* Much like Python, if you try referencing an HTML tag's id prior to it being declared, errors occur.
  * Include your scripts at the bottom if you want them to run as things just get loaded.

### GitHub
* GitHub itself doesn't have the nicest user experience around code changes. Basically, I ended up dragging in new files to overwrite old ones (a new index.html --over-> old index.html). But then diffing the files would show that *every* line changed!
  * Now trying GitHub desktop app.
    * And it has worked out very nicely :)
* Git/GitHub usage much different from P4. With P4, in a dev branch, you did a variety of changes, did some testing, and submitted to a dev branch, then integrated back into the main trunk. Git/GitHub makes creating a dev branch drop-dead easy and really makes you focus on minor changes to the whole, committing those changes, and continue working. Mental shift.

## Failures

