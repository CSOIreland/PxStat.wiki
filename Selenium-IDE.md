[Home](Home) / [Developer](Developer) / [Selenium IDE](Selenium IDE)

Selenium IDE is designed to record your interactions with websites to help you generate and maintain site automation, tests, and remove the need to manually step through repetitive takes. Features include:


* Recording and playing back tests on Firefox and Chrome.
* Organising tests into suites for easy management.
* Saving and loading scripts, for later playback.


 **Launch the IDE**:


![Selenium_APP_Icon](https://user-images.githubusercontent.com/44837351/187464158-a01d5d11-1171-4b46-8af2-64a164761310.png)


Once installed, launch it by clicking the Selenium IDE icon ( as shown above) from the menu bar in your browser.

![SeleniumLaunch](https://user-images.githubusercontent.com/44837351/187466805-ed809e2b-c1a6-4e89-8736-c5ac3ab37a8a.png)

**Step 1** : Project Name



First we must create a new project. Select the 'Create a new project' menu option. 

A pop up window will appear prompting you to name your project. /Enter your name and click OK to continue.

![Selenium](https://user-images.githubusercontent.com/44837351/187459567-51d08229-e5cb-4768-92d0-7b9b6ba2b088.png)


**Step 2** : URL

Your new project window will open. You will need to add the URL of the webpage you wish to begin recording from. This is entered where indicated by the red line in the screen shot below.



![Selenium_url](https://user-images.githubusercontent.com/44837351/187467914-66e617c7-7154-42c1-9eee-959282a638fa.png)


With your new project created and the URL details added save your project to a designated folder. You can use this folder to store your .side (Selenium IDE) project file and any other files you may want to use for automated testing (e.g. .px files, .CSV files etc.)


![Selenium_save](https://user-images.githubusercontent.com/44837351/187468325-a5b18079-6420-4aea-b57f-f921dba32fe9.png)


**Important** : Remember to Save your project whenever you update it with more tests to ensure you don't lose any information.



**Step 3** : Add a new Test

![Selenium_add_test](https://user-images.githubusercontent.com/44837351/187473668-1eb6ac15-cf87-4aff-b5be-1a5a1b1eeec3.png)

To Add a new test click on the + sign to the right of the Tests menu option as shown above.

![Selenium_test_case](https://user-images.githubusercontent.com/44837351/187473698-e8d9bfbf-37bb-4df0-888d-8dfba2af9550.png)

An 'Add new test case' pop up window will appears. Enter your test name and click on 'ADD' to continue. 

**Step 4** : Start Recording 


![Selenium_record](https://user-images.githubusercontent.com/44837351/187474819-25e65d63-ddaa-474c-8567-dfc437c1ddbc.png)

To begin recording click on the red 'REC' icon as shown above.

![Selenium_recording](https://user-images.githubusercontent.com/44837351/187474778-28d5191b-c181-422b-b22b-8d2c103fd574.png)

Selenium will open your default URL with a warning that you are now recording. Perform your desired test and selenium will save the steps you follow. 

![Selenium_stop](https://user-images.githubusercontent.com/44837351/187475799-1ad57ff2-47fa-4d65-892a-f6b3f02e02c0.png)

To finish recording your test click on the red stop icon on the far right as shown above. 

Once you have completed whatever steps you wish to record open the Selenium IDE window and click on the red square icon to Stop recording and complete your test. 
NB: Remember to save you project each time you add or remove a test to keep your changes.



**Step 5**: Playing back a test.

To play back a test I would amend the test application first. If you created a test to add a theme I would delete this theme from your test environment before running your recorded test. This way you can be sure your theme (or other test) is genuinely recreated. If  a test runs successfully it will be marked in green on the test list. If it fails it will be marked in red and the log window will indicate where it failed. If Selenium IDE can't recreate a step it will time out after a short time.


To run a test highlight the test you want and click on the play button indicated below. 


![Selenium_playback](https://user-images.githubusercontent.com/44837351/187476547-987e0b1e-e6d0-4c41-8ae1-8f297c958525.png)


**Step 6** : Create a test suite.

You can easily create a suite of test.  Select the drop down list for Tests and Select Test suites.

![Selenium_suites](https://user-images.githubusercontent.com/44837351/187477138-7359f360-922e-49f8-8744-2fdc563a144f.png)


Click on the + to add a new suite as below and give it a name.

![Selenium_add_Suite](https://user-images.githubusercontent.com/44837351/187477193-d047aa4b-a35a-415e-9929-d9233b34edd4.png)


Click on the three dots to the right of your newly created test suite and you will get the drop down menu shown below.  

![Selenium_suite_select](https://user-images.githubusercontent.com/44837351/187477224-dc42b781-ffc0-4c5b-9b48-be0bd3c669c3.png)

Selecting Add Tests  will bring up a list of all your tests and you simply choose the ones you want for your suite.


![Select_suite_tests](https://user-images.githubusercontent.com/44837351/187477716-4b2259df-61e1-45d8-b26d-69a4ca8aef60.png)


To run your suite of tests highlight the first test in your list and click on the run all tests icon indicated below


![Run_suite](https://user-images.githubusercontent.com/44837351/187477772-258c5093-d810-41d6-aee7-aa7cdcd971cb.png)


**Editing the .side file for use by a different URL** :

Each .side file needs a URL to run against. In order for one .side file to be used by another person against a separate test account or by the same person against a different URL ( e.g running the same tests against a test/live or development environment then the URL needs to be changed. I have not found a way to do this using the selenium IDE app. I have come up with a straightforward solution using notepad. 


1. If you open your existing Selenium file that you wish to test in a separate environment you will see that it has a default URL at the top and each individual test also shows this URL in its code as highlighted below :


Changing the default URL **WILL NOT** change the open command for each test.  Rather than having to do a global replace once the test were recorded I removed all references to the URL in the .side apart from the global one we declared initially. This means we can just change this line in our file and don't need to do a global replace in the .side file. 

