# Motivation, idea and main functionality
copyCalendar is a tool for one-way synchronization of events from one Google Calendar to second Google Calendar. 

I created it because corporation I work for uses Google Apps and I wanted to have my work events (calendar) available/visible in my personal devices without using [Mobile Device Management (MDM)](https://en.wikipedia.org/wiki/Mobile_device_management) which is enforced with company policy. 
Second reason (not less important) was that I wanted to prove I could do it!

# Solution principle
The solution is based purely on Google Apps tools. The reason is clear: other sw tools are banned. Moreover I needed to use cloud friendly solution because I do not have or operate any permanently online hardware where I could deploy such solution.

# Craftsman’s alibi
The purpose of the publication is to inspire - not to publish the package with one button click installation wizard. copyCalendar can be reused by a programmer not by a common user.

Google Apps Script (GAS) is almost the same as Javascript. I have never written code in Javascript before. I think that Javascript is some kind of punishment and does not deserve its popularity...

Whoever programmed in GAS knows how non-friendly it is. TDD, OOP, debugging and other techniques are not supported or maybe even prohibited. :) I had to resign to CleanCode practices. Now it seems that Google Cloud Platform offers environment to write and deploy similar tool with Java but it was not ready when I started or maybe I did not search well.
