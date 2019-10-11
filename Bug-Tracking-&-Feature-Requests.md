# Feature Requests
_What I'd like to see added in the future_

* Sync data between devices - I'd like to use this on my phone as well, but need the storage to be cross platform.
  * I'm thinking this is because it's localStorage instead of storage on some server connected with a user.
  * Unsure how to add that functionality at this time.
* Offline storage - Considering how delicate my storage currently is, I'd like a way to get a "hard copy" as it were into a file that I can always put back up in case of "oops..."
* Desktop toast!
  * I liked waktu's toast and toggl's toask is okay. I need to match my rivals!!! 🤣 
* Allow editing of time entries (change time...not project) and update
* Allow creation of time entry for set time, not just _now_

# Known Bugs
_Bugs to track either due to severity, for future reference, or unsolved_

* Help/Docs - I attempted to use an icon and a fade-in popup...but it didn't work and it's later on Thursday. Therefore, ditching that for now, but it would be cool to add it in the future.
* Time Calc - During daily time calcs, I default to use a "final" time entry set to midnight. Basically, I don't allow a roll-over of time into the next day, which I should.
  * Initial thinking that this would break my "daily accumulation" paradigm.
* Project & Category - [none] item should be always available and undeletable

# Fixed Bugs
_Not an exhaustive list as many were fixed during normal development_
* Time Entry - Clicking [Select Project] or [Select Category] will submit the form
  * Fix was to indicate the button as type="button" to cause it to not be a "submit" type for the form. Strange.
* Time Entry - Should switch the time entry items back to being a form (I recall changing this during debugging)
* Time Entry - Should require project **and** category
* Time Entry - "<none>" didn't play well with html. Switch to "[none]"
* Time Entry - If no description entered, should not collapse column.
* Time Calc - If you are on the same day and not "<none>" is entered, I should select **now** instead of midnight.
  * previous days, midnight...see above.
* Tab Page - Data not currently filling in for pages
  * probably due to having removed the "on page load" function calls in switching to single page.
* Project List - Project Name w/o Project Id results in missing column (looks weird)

# Rejected
* Forms - If you are using forms, you can add a "focus" event at the end to re-focus back to the initial entry item.
  * Doable, yes, but doesn't currently mean anything to my Time Entry page and I've already got it