# Known Bugs
_Bugs to track either due to severity, for future reference, or unsolved_

* Help/Docs - I attempted to use an icon and a fade-in popup...but it didn't work and it's later on Thursday. Therefore, ditching that for now, but it would be cool to add it in the future.
* Time Calc - During daily time calcs, I default to use a "final" time entry set to midnight. While this should be fine with "<none>" as last time entry, it could be weird if not.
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