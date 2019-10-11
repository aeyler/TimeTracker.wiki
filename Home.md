# TimeTracker Wiki Page

### Statement of Purpose
_At the end of the week, I would like to have an application I can use to enter my daily activities and that will be able to sum up my work week for entry into my time sheet at NI._

### The What and Why
* ☹️ Waktu is going away and I liked it.
* 😕 Toggl exists (and is the suggested replacement). I've tried it but it doesn't overly wow me.
* ❓  Did you know that NI has projects under way that use JavaScript with frameworks like Electron to create a desktop apps for customers? I found this out only recently and it made me re-think what NI does from a coding standpoint.
* 💡 _So..._ Let's use this as an opportunity to learn to make a basic web app (a "Hello World. What time is it?" if you will)

## Project Goals

### Basic Goals
* ✅ Be able to set up (and store) projects I could charge time against.
* ✅ Select which project I am currently working on and store the time.
* ✅ Save my time entries such that I can get a weekly report upon request.
* ✅ Have this data saved in such a way as I can close the app and access it again upon re-opening.

### Pie-in-the-Sky Goals
_These are things I would make this project more awesome, but are not necessary_
* ❌ Ability to edit time entries (such as changing time on an entry)
  * This is a feature I still want, but didn't have time really begin looking into it.
* ✅/⚠️ Some nice formatting with (or without) CSS
  * Nice is relative, I guess. I was able to spend a bit of time doing some layout and the w3.css from w3schools helped with the overall look & feel.
  * While I would love some slick controls & animations, that is a selling point, not a usability feature.
* ⚠️ Usable from my phone
  * Yes and no: It is on GitHub, so I can use it. _But_, the data storage is local to the device, so there is no sharing between my phone and my desktop.
* ❌ Toast in the menu bar for easy access
  * I opted to spend the last bits of time I have cleaning up code and documenting rather than adding _one more feature_

## Learning Objectives

* ✅ Introduction to GitHub (by no means "master")
  * In dealing with the DAQmx Python API last Tech Week, I found that NI had published the API online via [GitHub](https://github.com/ni/nidaqmx-python). While I didn't have to deal with it more than learning to download something, the paradigm is something worth knowing as MCAS moves more code into the AzDO monolith.
* ✅ Basics of JavaScript
  * While it may just be another coding language, I've seen it, but never used it. I'd like to add it to my list of things I can say I've worked with, even if it is just for a short period of time.
* ✅ Web page creation ("design" may be a bit far)
  * Last time I touched working with a web page was about two decades ago.
* ✅ Update my working knowledge for NI
  * There is an update to the VeriStand database viewer going on at NI. They're using JavaScript and creating a stand alone web app instead of using C/C++/C# or even Python.

## Lessons Learned

### Time up front is your _Friend_!
* GitHub setup. Basic JavaScript intro & How-to video. Basic "what do I want" project spec. Wireframes if you've got UI.
  * All told, I spent about **16 hours** last week (and weekend) prior to _starting_ this project.
  * If I had not put that work in, I would be scrambling for basic functionality right up to show-and-tell instead having reached all my basic milestones yesterday and had time to do documenting this morning.

### HTML + JavaScript
* Much like Python, if you try referencing an HTML tag's id prior to it being declared, errors occur.
  * Include your scripts at the bottom if you want them to run as things just get loaded.
* If you have two functions with the same name declared, JS will just pick one (I'm sure there is some arbitrary assignment). This really bit me attempting to deal with a cut & paste error over row removal.
* **Undeclared variables** are not a _compile time_ error, they're a _runtime_ error that you may or may not catch easily :/
* In JS, there are many, many ways to do things.
  * There are also many ways to do things without actually learning what you're doing with the power of _cut-and-paste_
* Everything is on _The Google_.
  * Yea, I ended up closing multiple instances of Chrome with dozens of tabs each as I implemented this project.
  * Witch brings us to...
* Tutorials and "how-to" videos are great for getting started.
  * Once you've done that, unless you need very specific help in learning a particular piece, you can search up most of it online.
* Debugging JS is not easy!
  * Some tools can help, such as the Developer Tools (F12) in Chrome. However, even they can be a bit of an overload

### GitHub
* GitHub itself doesn't have the nicest user experience around code changes. Basically, I ended up dragging in new files to overwrite old ones (a new index.html --over-> old index.html). But then diffing the files would show that *every* line changed!
  * Now trying GitHub desktop app.
    * And it has worked out very nicely :)
* Git/GitHub usage much different from P4. With P4, in a dev branch, you did a variety of changes, did some testing, and submitted to a dev branch, then integrated back into the main trunk. Git/GitHub makes creating a dev branch drop-dead easy and really makes you focus on minor changes to the whole, committing those changes, and continue working. Mental shift.
* GitHub really makes taking your work home with you easier...I spent more time this past week coding at home for this project than I have in quite a while.

### Where Did the Time Go? UX Edition
* Basic UI is easy. Good, thoughtful, interactive and user friend UX is not.
  * Waktu looks basic but has a lot of features that have to interact. It does them...viably.
  * Toggl is pretty slick with the UI and the UX isn't that bad either.
  * Developing it yourself can take 1) hours of planing and 2) many, many more hours of coding up minute things. My attempts at popup help are a good example.

### Where Did the Time Go? Tools Edition
* I want to do project X. Sure, that sounds easy.
  * What dev environment?
  * Which language? Do you need to learn the basics of GitHub, JavaScript, HTML, Console debugging on Chrome, etc.?

### Tech Week projects can help your child
* Repl.it is based off GitHub
  * Weird side note: My son is in a programming class and has a project in Java. One way he could do the work is using a web app called Repl.it. In attempting to help him get set up, I learned it is based out of GitHub and has very similar features (and probably uses GitHub on the back end to store user files)
* While his project is in Java, the similarities are enough that I was able to get a "Hello World!" program running for him based off the homework so he could begin working.

## Failures
Interestingly, I didn't really have any major failures or setbacks.
There were a few things I tried that didn't work, but I found workarounds (Ex: Help popup).
And there were things I didn't get to, but I'd not call those failures.
