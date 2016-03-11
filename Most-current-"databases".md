Because the list of sales representatives and their responsible regions changes so often, I have built into this program a way to update that base information easily. Pictures of salesmen/saleswomen, pictures of regions, feature implementation, or bug fixes *will* require a user to download the latest release from https://github.com/derekantrican/SalesMap/releases but changes to information such as a new salesman/saleswoman, their contact information, or the regions that they are in charge of, can be updated manually without the need to install a new release.

In order to do that, you need to open the SalesMap program, click the gear icon in the top right corner, and select which database you want to change ("Edit Regions" or "Edit Sales Reps"). The large textbox should populate. Copy one of the databases below into that textbox (overwriting the content inside) or change the already existing content manually. When the change has been made and the "Save" button is clicked, an updated version of this database file will be created in your `C:\Users\[UserName]\` folder that SalesMap will reference from now on (instead of its internal databases). Also, SalesMap will require a restart for this change to take effect- and it will tell you so when you click "Save". If you select "Yes" for restart, SalesMap will restart itself for you.

*[The databases below are built in to the latest release]*

Region Database:

    ,
    (AB) Alberta,0
    (AL) Alabama,0
    (AK) Alaska,0
    (AZ) Arizona,0
    (AR) Arkansas,0
    (BC) British Columbia,0
    (CA) California,1
    (CO) Colorado,0
    (CT) Connecticut,0
    (DE) Delaware,0
    (FL) Florida,0
    (GA) Georgia,0
    (HI) Hawaii,0
    (ID) Idaho,0
    (IL) Illinois,0
    (IN) Indiana,1
    (IA) Iowa,0
    (KS) Kansas,0
    (KY) Kentucky,0
    (LA) Louisiana,0
    (ME) Maine,0
    (MA) Massachusetts,0
    (MB) Manitoba,0
    (MD) Maryland,0
    (MI) Michigan,1
    (MN) Minnesota,0
    (MS) Mississippi,0
    (MO) Missouri,0
    (MT) Montana,0
    (NB) New Brunswick,0
    (NE) Nebraska,0
    (NV) Nevada,1
    (NH) New Hampshire,0
    (NJ) New Jersey,0
    (NL) Newfoundland and Labrador,0
    (NM) New Mexico,0
    (NS) Nova Scotia,0
    (NT) Northwest Territories,0
    (NY) New York,0
    (NC) North Carolina,0
    (ND) North Dakota,0
    (NU) Nunavut,0
    (OH) Ohio,1
    (OK) Oklahoma,0
    (ON) Ontario,1
    (OR) Oregon,0
    (PA) Pennsylvania,0
    (PE) Prince Edward Island,0
    (QC) Quebec,0
    (RI) Rhode Island,0
    (SC) South Carolina,0
    (SD) South Dakota,0
    (SK) Saskatchewan,0
    (TN) Tennessee,0
    (TX) Texas,1
    (UT) Utah,0
    (VT) Vermont,0
    (VA) Virginia,0
    (WA) Washington,0
    (WV) West Virginia,0
    (WI) Wisconsin,0
    (WY) Wyoming,0
    (YT) Yukon,0

SalesReps:

    ,,,
    Brian Blair,brianb@sigmanest.com,513-314-7422,BC:AB:WA:MT:AK
    Arie Brown,arieb@sigmanest.com,513-335-7432,GA:LA:TN:AL:MS
    Matt Brubaker,mattb@sigmanest.com,513-532-3544,IN (N):OH (N)
    Jason DeGraeve,jason.degraeve@sigmanest.com,519-831-5774,ON (N):SK:NT:YT:NU
    Donnie Dugger,donnie.dugger@sigmanest.com,816-454-0600,KS:MO
    Jim Elmore,jim.elmore@sigmanest.com,513-214-9269,CA (S):NV(S):AZ
    Faber Fields,faber.fields@sigmanest.com,513-430-2973,IN (S)
    Jennifer Gallagher,jennifer.gallagher@sigmanest.com,847-420-7235,TX (S)
    Joaquin Gonzales,joaquin.gonzales@sigmanest.com,513-507-7631,CA (N):NV (N)
    Andrew Hood,andrew.hood@sigmanest.com,513-415-9764,WI:MI (UP)
    Dan Jacobs,dan.jacobs@sigmanest.com,513-674-2141,HI
    Larsen Kjellman,larsen.kjellman@sigmanest.com,513-218-3570,DE:MD:WV:VA
    Scott Lindley,scott.lindley@sigmanest.com,513-309-1394,OR:ID:UT:CO:WY
    Ryan Lustig,ryan.lustig@sigmanest.com,513-508-4271,ME:VT:NH:MA:CT:RI:NY:PA:NJ
    Mike Mizak,mike.mizak@sigmanest.com,204-293-9418,MB
    Albert Otto,albert.otto@sigmanest.com,513-288-2262,MI
    Jonathan Padial,jonathan.padial@sigmanest.com,513-551-7212,KY:OH (S)
    Sylvain Robidoux,sylvain.robidoux@sigmanest.com,438-401-8686,QC:NB:NS:PE:NL
    Dave Shifo,david.shifo@sigmanest.com,513-316-4791,IA
    Scott Taylor,scott.taylor@sigmanest.com,513-218-9883,NC:SC
    Steve Ties,steve.ties@sigmanest.com,513-214-9831,ND:SD:NE:OK:AR:NM
    Charlie Vanderzwaag,charlie.vanderzwaag@sigmanest.com,226-971-1093,ON (S)
    Schalk van Niekerk,schalk.vanniekerk@sigmanest.com,513-317-7293,IL
    Ryan Weymouth,ryan.weymouth@sigmanest.com,513-673-6674,MN
    Brian Warburton,brian.warburton@sigmanest.com,513-903-7485,TX (N)
    Ethan Wyckoff,ethan.wyckoff@sigmanest.com,513-418-1755,FL