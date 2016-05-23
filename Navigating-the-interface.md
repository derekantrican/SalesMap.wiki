####Here is a in-depth document on navigating the interface of SalesMap.

######When you start the program, you will be presented with this screen:

![Main Screen](https://i.imgur.com/S7d4oOg.png)

*An overview of the buttons on the above screen:*
- Gear icon: Opens the settings dialog for the program (this is covered below in this article)
- Map icon: Opens the salesmap file from the directory defined in the settings dialog
- Google Maps icon: Opens Google Maps in the user's default browser for the region currently selected (helpful for determining if a customer is in the North or South part of a state handled by two sales reps)
- Off SMR icon: Opens a new compose window in your default email client that is prepopulated with a canned response (editable) and has the currently selected rep in the "cc" field
- State/Province dropdown: Allows you to search by region name (RESULT: will show sales rep(s) and their contact info along with a picture of that region)
- Sales Rep Name dropdown: Allows you to search by sales rep name (RESULT: will show that sales rep's contact info, their responsible regions, and a picture of them)

######Settings dialog:

![Settings Dialog](http://i.imgur.com/XRAcS38.png)

*An overview of the buttons on the above screen:*
- Map File Location textbox: Defines the location of the salesmap file (the location accessed when the Map icon is clicked on the main screen)
- Edit Off SMR Email Body/Signature: These tabs allow you to edit the canned response for Off SMR emails sent via this program (Body, Subject, and Signature are edited separately). (More information on that can be found here: https://github.com/derekantrican/SalesMap/wiki/Customizing-the-Off-SMR-Email-Body)
- `{V}` button: When clicked, will show an overview of the variables that can be used in an Off SMR canned email (More information on that can be found here: https://github.com/derekantrican/SalesMap/wiki/Customizing-the-Off-SMR-Email-Body)
- Magnifying Glass/Preview button: This will compose a "test email" for the purposes of previewing how your emails will look. It will open an Outlook compose window.
- Bugs/Feature Requests/Wiki link: When clicked will direct you to https://github.com/derekantrican/SalesMap/issues/
- Check for Update link: When clicked will check the version of the program you're running against the most recent release (located at https://github.com/derekantrican/SalesMap/releases)
- Check for update on startup? checkbox: When checked, the program will check for a new update every time it is started. If there is an update to the database files, those will be updated automatically. If there is an update to the whole program available, a dialog box will pop up notifying you.
- Send log file to developer? checkbox: When checked, the program will send a current copy of the log file to the developer when the program closes. These can be very helpful if you run into any bugs or other issues with the program (if you are worried about privacy issues, you can uncheck this box.)
- Save button: will save any changes made while on this screen