Introduced into v2.0 was the ability to send an "Off SMR" email to the customer (with their representative CC'd). When you click the button on the main screen (below the Google Maps button that looks like the text "SMR" slashed out) it will compose a new email with your default email client. The representative selected will be put into the CC field and their information will be put into the body of the email based on variables. (Note: if there are two reps for a region, you will be asked to select on via a dialog box).

In order to customize the email body that is sent out, click the settings button (the gear in the top right) and click "Edit Off SMR Email". The email body that will be used will populate in the textbox. Customize it however you like.

![Settings Dialog](http://i.imgur.com/E7l9QI5.png)

*NOTE: Keep in mind that the Off SMR Body and Off SMR Signature are in HTML*

The big advantage with being able to edit the email body here is that you can use variables. Wherever you place these in the email body, they will be replaced with the value when the Off SMR button is clicked. The available variables are as follows:
- `{SALESREPNAME}` : The name of the responsible sales rep
- `{SALESREPEMAIL}` : The email of the responsible sales rep
- `{SALESREPPHONE}` : The phone number of the responsible sales rep