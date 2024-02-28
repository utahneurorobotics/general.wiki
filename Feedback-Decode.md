**Note**: Order matters

## EMG Sleeve and NIP Setup
### Sleeve 
a.	Ground electrodes on ulna (on the bone) -unless indicated otherwise, put on the right arm
i.	Note: Wipe the patient’s arm with a wet paper towel before donning sleeve to be certain EMG signals will be accurately received within a short amount of wear-time.

b.	If it’s loose, wrap with Coband (found in medical drawer) after connecting the front-end
### Connect One-Up Cable and Front-End Amplifier to Sleeve 
a.	Align 1 (Front-End) to E (adapter), for most adapters there will be 3 extra pins
b.	Turn on Summit. Power button located on top; ON = green
c.	Green light near the port and on the front-end implies a good connection

UPDATES to get to save everything
3.	Restart the Summit.

Program Setup- PNI LabView
4.	Open Trellis
 
a.	Click on Explorer Summit under Instrument Network.
b.	Load Configuration (Micro2Stim_PortC or M2SC_M2SD) should load up settings, check saving to make sure the signals (normally only need LFP)
i.	sEMG_micro2+stim_R02006-0101 will function for one-up cable with SN R02006-0101
5.	Close Trellis, (FeedbackDecode will restart Trellis on startup). We don’t know why this step is necessary but do it if you want nsX files.
Start FeedbackDecode 
6.	Start the compiled version of FeedbackDecode, with options to run compiled ML and Aux, and start Recording, by clicking the play button on the top left of the opened FeedbackDecode window.
 
 
Common configuration of settings
7.	Let Trellis open, and double check the parameters that were loaded. 
a.	If no instrument found, close and restart Trellis before clicking OK on the FeedbackDecode side.
b.	Make sure only LFP, or other channels desired, are checked. Now click OK for FeedbackDecode to open the MATLAB compiled windows.
c.	After it records successfully the first time it appears to start recording correctly on subsequent runs.
d.	If you didn’t open Trellis and load parameters do so when FeedbackDecode starts is, and close and restart Trellis to verify saved parameters. 
e.	During these steps has proven to ensure successful startup and recording on the first attempt.
8.	The key is to restart trellis, at some point, before continuing with FeedbackDecode!
9.	Do not rush steps, on startup, or shut down!

Program Setup- PNI LabVIEW
10.	Open Trellis- 
 
a.	1st tab
Network status: 1 Active Device
-->Explorer Summit-->Saved Configurations: SEMG--> Load
b.	Check Settings
i.	Local Field Potential (LFP): 15 (HPF) -375 (LPF) Hz EMG
ii.	LFP Notch 60-120-180 Hz
iii.	Global Threshold (bottom left) --> method: absolute level--> apply: single only
				   --> slider: all to left
					     --> Re-apply

11.	LabVIEW- Yellow Icon
 
a.	Feedback Decode.lvproj
i.	-->“Feedbackdecode.vi”
b.	Decode Settings
i.	PNeural/ PEMG (P for passive)
ii.	Male right/left hand (must match the model loaded with MSMS)
iii.	3 buttons >Start ML (UNCHECKED, unless running a compiled version)
				    >Start Aux (UNCHECKED, unless running a compiled version)
				    > Start Record (CHECKED
		If using Myomo Check Arduino button.
		-->Run (top left corner arrow)

Program setup- 
12.	Start two instances of MATLAB (if running uncompiled)
a.	1st instance: Up key to (or Type) “FeedbackDecode('127.0.0.1')”-->enter
i.	Wait until the program displays “Start Auxiliary Loop Manually” before proceeding.
b.	2nd instance: Up key to (or Type) “FeedbackDecodeAux” -->enter
c.	FeebackDecode is up and running when the EMG display changes color when forearm muscles are flexed.

Training setup
13.	LabVIEW (FeedbackDecode program)
a.	Click load
i.	Select the training sequence you want to train on (e.g., “8 DOF _2Combos”)
 
*Often nothing appears to happen after a file is selected: look at movement list and check if movement types have loaded

b.	Set Block # (indicates # of trials per movement). 4 or more is generally enough.
c.	In the Trial Center (middle section, above the button panel) --> press “C” to clear trials before you begin
d.	Acquire Baseline
i.	Instruct Volunteer/Patient to rest elbow on table in a motionless, resting position.
ii.	Press-->Acquire Baseline. Stop (click Acquire Baseline a second time) when timer reaches about 400 seconds. Press-->Apply Baseline
e.	Remove Faulty Connections
i.	Faulty Connection= EMG signal that changes wildly without muscle constriction. Sometimes having the participant move their arm, without flexing forearm muscle can help identify these noisy channels. 
ii.	Throw-out bad channel using Alt+left mouse click.
Note: first 4*8 squares represent electrodes. All others are combinations of those electrodes. Remove one of the 4*8 faulty electrodes and all other bad channels of the same column will be “fixed”
iii.	Removed Wrong Electrode? Right-click-->Delete element

Open Virtual Hand
14.	MSMS
a.	Search “MSMS”-via windows search bar->open app-->open yellow folder
b.	-->Male Right (or Male Left if sleeve is on the left arm)
--> Running Guy-->ok
-->green arrow
c.	(CNC) It’s useful to have MSMS displayed a monitor for the participant to easily see. Change the monitor on the participant’s table to the HDMI1 connection:
i.	-->push middle side panel button-twice (change to HDMI1)

Patient/Volunteer Orientation
15.	Introduce the training hand movements so the volunteer is comfortable with the upcoming tasks
F=flexion E=extension Thumb ABd=thumb Abduction
... Familiarize yourself with each hand motion before working with a volunteer.
a.	Make sure that they understand that muscle constriction is more important than the actual placement of the finger (the algorithm correlates muscle action to the virtual arm position)

Program setup- PNI LabVIEW
16.	--> “Acquire Training” to begin test
17.	Talk the volunteer through movements, what is next, how many are left (as explained in part 8 in the video)
Program Saving
18.	Hand stops when test is over. Acquire Training pops out again
19.	Check on LabVIEW, “AutoPopType”: Gram 
--> “Auto Populate”: picks 48 best channels from test
a.	Check apply training: set as “mean” (bias term included in model) or “standard” (no bias term, relies wholly on the Baseline measurements above).
--> ”Apply Training”
20.	Analyzing Data:
a.	Apply “Latching Filter”: Computer Predictions and Actual data averaged to smooth out data
 









b.	Change Threshold (T) if needed:
i.	Example:  @0.2 automatically (everything <0.2 is assumed to be zero) 
1.	To change --> enter a number at “T”.--> “F” to fill and change all thresholds
2.	Each box can also be updated individually
 

21.	Optional: Target Test can be used to test how well the participant can control the virtual arm. 
a.	Inform Volunteer: Move fingers to match the moving targets, they turn green when the virtual arm is inside the target
b.	load--> Target training list (e.g., “8DOF Ext only”)
c.	Clear Trial Cnt(using the ‘C’ button as described above)
d.	Click Start trials for test to begin
(Note: Digits must go back to rest before it next trial begins)
e.	“Start Trial” button pops out when trial is complete

22.	End FeedbackDecode software when experiment is complete
1.	Click the Stop Task button
2.	Update the Experimenter and Patient details in the form.
3.	Add comments: Volunteer/Patient Number and Experimenter Initials and any significant details that may have affected the quality of data
a.	It is also useful to record what training you used and the number of trials. Record similar details for the target test if you did one.
4.	Finish: updating database (will take time) 
5.	To Keep data: Method 1:  “Copy to Raid” 
Method 2: “no” and manually click “file explorer”
6.	Locate File
--->Click “d(\\neurorobotsrv)(D:)”. 
-->Click Feedback decode, click folder modified at time of experiment, (naming convention uses the date and military time that FeedbackDecode was started)
 










7.	Move File

a.	Move file to directory of choice. 
Note 1: NEVER delete data off “PNILabview _R6” (unless it’s your data and you know it’s bad, not useful)

Note 2: View Comment in Access App:
 File→Code-> General→ Databases→ Patient Databases mdb→ double click “Main”

8.	Woohoo!! You did it! You may now close all of the programs!
You can change the monitor on the participant’s desk back to the “DSUB” port to view PNIMATLAB.






Combatting Issues: 
1.	Set up program in wrong order: Restart Program
2.	Grapevine cord unplugs? Restart Program

