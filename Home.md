# Motivation, idea and main functionality
copyCalendar is a tool for one-way synchronization of events from one Google Calendar to second Google Calendar. 

I created it because corporation I work for uses Google Apps and I wanted to have my work events (calendar) available/visible in my personal devices without using Mobile Device Management (https://en.wikipedia.org/wiki/Mobile_device_management) which is enforced with company policy. 
Second reason (not less important) was that I wanted to prove I could do it!

# Solution principle
The solution is based purely on Google Apps tools. The reason is clear: other sw tools are banned. Moreover I needed to use cloud friendly solution because I do not have or operate any permanently online hardware where I could deploy such solution.

# Craftsman’s alibi
The purpose of the publication is to inspire - not to publish the package with one button click installation wizard. copyCalendar can be reused by a programmer not by a common user.

Google Apps Script (GAS) is almost the same as Javascript. I have never written code in Javascript before. I think that Javascript is some kind of punishment and does not deserve its popularity...

Whoever programmed in GAS knows how non-friendly it is. TDD, OOP, debugging and other techniques are not supported or maybe even prohibited. :) I had to resign to CleanCode practices. Now it seems that Google Cloud Platform offers environment to write and deploy similar tool with Java but it was not ready when I started or maybe I did not search well.

# Description of components
## Synchronization management principle
GAS has user limit which determines how long can be one run of a script. This obviously prevents any script from exhausting cloud resources. Because I regularly exceeded this threshold, the solution is based on slicing the amount of work to little pieces and processing these pieces step by step sequentially(as a separate run of script) and planning next steps via time based triggers. Necessary persistence for such kind of work is solved again using just standard tools of GAS - using GoogleSheets.
## mainCopyCalendar
Main component managing high level process of algorithm.
If there is not any previously planned work, defines the size of interval, which will be synchronized. Clears triggers and potential orphan data left after previous unsuccessful iterations.
Synchronizes one day of the interval.
Finds events in source calendar and destination calendar, compares them and marks out the ones for synchronization.
Synchronizes events of processed day.
If whole extent of interval is finished, plans next run after 2 hours. In other case continues in two minutes processing next day after the day which was just finished.

Interval - only part of calendar is copied. Typically it is 2 days backward and 28 days forward. This can be set up with parameters (global variables). Events outside the interval are left untouched. It means -
In history - synchronized events remain synchronized. 
In future - events from source calendar will not be visible in destination calendar until the future days become part of synchronized interval
Program remembers the time of last successful synchronization to be able to synchronize time period which could be otherwise lost in case of troubles.
## Synchronization (eventActions)
Everything is managed with simple table (journal) where row is formed with source event (the original) and destination event (the copy). Relationship is realized via adding an user tag synchSourceID to destination event. Its value is ID of source event so it is some kind of foreign key technique.

After pairing three situations can happen

* only source event exists ➭ destination event will be created/inserted to destination calendar because new event was created
* only destination event exists ➭ destination event will be deleted because original event was deleted in source calendar
* both source and destination event exist ➭ destination event will be updated if source event was updated in the meantime

Some attributes of destination event can not be cloned because there are not setters for this attributes in API. For example the attribute color. What can be cloned is cloned with function copyEventToCalendar.

### Specialities:
Guests are added just to description of an event. Otherwise you would add your colleagues to your private meetings. 
Description has limited length. It can be shortened in some cases. 
Google stores just reminders which are different from default setting. Neither API returns any reminder in case of default setting. 
Reminders for destination event can be set only by owner of the destination calendar. That's why function copyNonDefaultReminders calls service hosted within context of destination account.

## Step-by-step processing (dynamicTriggers)
Here are the functions manipulating with triggers which manage next run of synchronization. There are two triggers to be set: executing and checking.
Executing trigger calls function mainCopyCalendar and there are three ways how it is planned. It is controlled with value of parameter when of function checkAndScheduleNextTrigger.

* continueAfterDelay ➭ synchronization of interval is in progress, start synchronization of next day in two minutes
* plusTwoHours ➭ interval was completely successfully synchronized, start new job in two hours
* nextDay ➭ an exception occurred - too many calls were done so have a rest and continue next day when the limits are fresh

Checking trigger that performs function checkAndScheduleNextTriggerAfterDelay can be set manually or with function setCheckingTrigger. Every four hours is then performed check and eventual resurrection of executing trigger. This handles the situations when program was interrupted without setting trigger for next start of executing trigger.
## Censorship of events (eventCopyRules)
Some of the events are not copied. For example it is useless to copy events which were created in destination calendar or the ones with response NO. These cases or rules are implemented as functions in eventCopyRules and can be relatively easily added. Wow - finally some good architecture approach found! :)
## Persistence layer (storageFilesOperations)
Persistence layer is formed with Google Sheets file. Rows represent days of interval which is synchronized. Each date has a label “not started” or “finished” describing if the day was or was not synchronized. Attribute Attempts informs how many attempts of synchronization were performed for particular day. Files are deleted and replaced with new ones. It is necessary to enable Drive API to really delete the files after their lifetime. Otherwise Google Drive files does not delete but removes them just to bin.
## Error handling
The code is written to be able to heal itself after crash with new start. An email is sent containing information about catched exception to destination email. In case of not-catched exception an email is automatically generated and sent to source email address.
Unfortunately GAS is not fully reliable environment. Sometimes an error happens without any cause and the same code will pass few hours later. Maybe some kind of weather dependency… :)
## Destination account code 
You have to deploy some code in context of destination account as well. You have to create web app - a service which will be called to set non-default reminders see Code.gs and eventActionsDestination.gs files.
## Hard-coded hacks not to overlook
My corporate account locale is Czech - so the error message I check is in Czech. Thus this string "Exception: V krátké době jste vytvořili nebo smazali příliš mnoho kalendářů nebo událostí. Zkuste to znovu později." should be replaced. Ask Google for help it should be something like "You have been creating or deleting too many calendars or calendar events in a short time. Please try again later.".

One user property is used. Probably you have to create it. And yes, google will annoy you with message about deprecated API `UserProperties.setProperty('copyCalendarDT_lastSuccesfulRun', currentDate);`
I will change it when it stops working. :)

Address of the web app on the destination side - web service, which is called to set non-default reminders. Function: copyNonDefaultReminders

## Authorizations
You have to set your accounts to be able to communicate. Source calendar must be able to fully access destination calendar. Otherwise you won’t be able create or change events. This can be simply done via browser: https://calendar.google.com/calendar/r/settings. Be sure to use Make changes and manage sharing option.

First you run the scripts - Google will ask you to grant privileges. For example to access Drive. Simply approve all - you can see in the source code, there is no harmful code. :)

You have to deploy web app in context of destination account. Setting of the web app parameters should be:

Execute the web app as: Me (youraccout@gmail.com)

Who has access to the app: Anyone even anonymous

## Warranty
None :)

