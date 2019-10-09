# Known Bugs
_Bugs to track either due to severity, for future reference, or unsolved_

* Forms - If you are using forms, you can add a "focus" event at the end to re-focus back to the initial entry item.
* Time Calc - During daily time calcs, I default to use a "final" time entry set to midnight. While this should be fine with "<none>" as last time entry, it could be weird if not.
* Time Entry - Should switch the time entry items back to being a form (I recall changing this during debugging)
* Time Entry - Should require project **and** category
* Time Entry - If no description entered, should not collapse column.

# Fixed Bugs
_Not an exhaustive list as many were fixed during normal development_
* Time Calc - If you are on the same day and not "<none>" is entered, I should select **now** instead of midnight.
  * previous days, midnight...see above.
* Tab Page - Data not currently filling in for pages
  * probably due to having removed the "on page load" function calls in switching to single page.
* Project List - Project Name w/o Project Id results in missing column (looks weird)
