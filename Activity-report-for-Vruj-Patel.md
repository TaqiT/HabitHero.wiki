Activity Report for Vruj Patel

Week of May 28 to June 3, 2024

Issues: Expo wasn't letting me interact with the app so to test things I had to manually change all the aspects in the code.

Activity Report:

App theme - theme palettes - In-Progress

120 minutes

-I went into into the appStyleProvider.js file and looked at all the color palettes and initally tested them all to see which ones needed to be changed so that they dont look the same. I decide that the pink mode and normal were fine but that the blue, light, and dark mode color palettes needed to be changed. To test all the colors I had to manually change all the components since my expo go wasn't letting me emulate the app correctly. I started by looking at the color palettes for the blue theme mode and seeing which components and aspects needed to be changed so that the colors look nice together whilst having a diffrent tone than the other palettes. I loooked online and changed the nav bar color so that it had more depth to it. I changed all the aspects in the appStyleProvider.js file to emulate the colors in the app correctly and saw that they palette/theme looked a lot better than it used to so I kept the color palette I changed it to. I then moved onto the dark and light theme palettes and changed the palette and tested new ones to see which palettes looked nice. After both the palettes looked nice, I changed the aspects and it looked good so the theme paletes were completed.

June 3 @ 11:17 moved to Review

Signed by: Leo Thomas, Evan Toomey
-------------------------------------------------------------------------------------------------

Activity Report for Vruj Patel

Week of May 21 to May 27, 2024

Issues: No issues to report.

Activity Report:

App theme - theme completion - In-Progress

120 minutes

-I first went into the AppThemeProvider.js file to first create a map of the different color paletes that will be used for each of the theme buttons in the settings page of the app. The map included the themes names and within them it sets the color of the navBarColor, backgroundColor, highlightColor, and containerColor to the four different colors of the color palettes that were chosen for each of the theme buttons. The theme of the app is originally set to the "normal" theme setting but upon a chnage of the switch in the settings page the app will figure out what theme is being activated such as "pink" and will set the components of the navBarColor, backgroundColor, highlightColor, and containerColor to the four different colors of the color palette of the theme. After the code was written in the AppThemeProvider.js file to make sure that the themes will update to the right theme, I went into the setting.js file to make sure that the clicking/activation will correctly change the theme to a different theme that the user chose and that the AppThemeProvider is given the correct description of the theme such as "normal", "pink", "blue" etc so that the AppTheme Provider can take the description and correctly update the app colors accordingly to the theme button chosen. After the theme buttons correctly worked at changing the themes, I had to make sure that only one of the theme buttons could be selected at a time so there is no problems with updating the screen with the correct theme colors. This was done within the settings.js file.

May 27 @ 9:06 moved to Review

Signed by: Evan Toomey, Leo Thomas, Taqi Tahmid
-------------------------------------------------------------------------------------------------

Activity Report for Vruj Patel

Week of May 13 to May 20, 2024

Issues: No issues to report.

Activity Report:

App theme - set up interface for app theme pages and choose color theme palettes for the themes - In-Progress

130 minutes

-I went into the settingsTab.js file and began to firstly work on the creation of the switch components that will be used to turn on the different themes from within the settings pages' theme page. I made it so that if the value for the tabbed navigation bar was set to 2 which is the index for the theme page within the settings page than the theme page will pop up. I populated the theme page with 5 general components for 5 basic theme mode the user can choose between. I styled each of the components rowWrapper, row, rowLabel, and rowSpacer so that the way its styled is similar to the other components on the other pages within the settingsTab.js file. After the components had been styled, I choose the 5 different themes that we would choose such as the basic app theme thats preset along with dark mode, light mode, blue mode, and pink mode. I assigned each of the 5 components text with these 5 theme names. After all the components were named and styled I had to add the switches to turn on and activate the different theme modes. I added the switches and into the 5 components for the themes and initally set the value for all of the themes except for the normal mode to false so that the switches arent activated. For each of the switches, I went and set the onValueChange so that the value for each of the switches changes to true when the switch is pressed. After the interface for the theme mode components had been created, I had to find and choose color palettes that would look nice on our app. So for dark mode, light mode, pink mode, and blue mode I found 3 color palettes for each and tested out which one would look the best on our app. I tested each of the 3 color palettes for each of the theme modes by taking the colors and changing the style of the settings page to see which color palette looked the nicest for each of the theme modes. I changed the background, component, profile, and navigation bar colors to see which plattes looked the best for each of the theme modes. After I had tested each of the palettes for every theme mode, I chose the ones that looked the best and embedded it within a comment under each of the corresponding theme mode components so that the colors can be refrenced and used later on during development.

May 20 @ 8:00 moved to Review

Signed by: Evan Toomey, Taqi Tahmid, Leo Thomas
-------------------------------------------------------------------------------------------------

Activity Report for Vruj Patel

Week of May 7 to May 13, 2024

Issues: My app would have glitches when emulating and I would have to restart the server and run it again every so often.

Activity Report:

Add or delete tasks - move task button - In Review

10 minutes

- I emulated the app and looked on the screen that the add button was moved and styled. I went into the components file and went into the AddTaskButton.js file to confirm that the add button was styled and moved to the right location in the code. Since the button was in the top right screen and worked the acceptance criteria for the task was met.
-
May 13 @ 6:09 moved to Done

Total points correctly display - when task is completed or not the points correctly accumulates

11 minutes

- I opened the program went into the PointsProvide.js file and App.js file to see the the components needed to display the points were added. The acceptance criteria for this task is that when the user confirms that they have completed a task then only does the points accumulate but If they select no from the prompt then the points will not accumulate. I opened the app and when the task is checked off the points are updated correctly according to the point values of the different tasks that each one is associated with and if the task completion is unpressed the points are reverted back to before the updated value.
-
May 13 @ 6:20 moved to Done

Add or delete tasks - delete button functionality - In-Review

15 minutes

-The acceptance criteria for this task was that when the user presses the delete button it removes the selected task from the task list. I went into the taskTab.js file and tracked the delete button component part of the code and ran the app to make sure that when the modal is up and the delete task button is pressed that it removes the task from the list of tasks displayed on the task tab page. I ran the app and saw that when in the edit modal and the delete button is pressed that the task is really deleted from the list of tasks of the user.

May 13 @ 9:18 moved to Done

Spend points - spend points - In-review

17 minutes

- the acceptance criteria for this task was that when the user presses "use reward" the appropriate amount of points is deducted from their point total. Firstly I went into the shopTab.js and looked at the code responsible for deducting the points from the total points via the redeem me touchable component. I ran the app and saw that the correct amount of points were deducted from the total points when the user redeemed the different rewards.

May 13 @ 9:34 moved to Done

Add or delete tasks - add task screen - In-Review

14 minutes

- the acceptance criteria for the task was that the user can enter info to the add task screen. I went into the taskTab.js file to look at where the modal screen was created that would allow the user to add new task with their corresponding name, points, and task color. I ran the app and pressed the add task button to see wether or not the screen where the user can add tasks would appear and if it would appear properly. I ran the app and when I pressed the add task button the modal correctly opened up with all the corresponding parts.

May 13 @ 9:47 moved to Done

App displays correctly - button updates points - In-Review

16 minutes

- The acceptance criteria for this task was that when the user uses the switch, it updates the points on the screen to the correct amount. For this I checked the pointsProvider.js file and saw that the global implementation of the points was established. I ran the app and saw that when the switches for the different tasks were switched on that the points were updated correctly only when the switch was flipped on.

May 13 @ 10:02 moved to Done

App displays correctly - UI for editing tasks displays correctly - In-Review

15 minutes

- the acceptance criteria for this task was that when the user clicks on a task they are promoted with a separate pop-up screen that will display the different options a user can use to edit a task. I went into the taskTab.js file to locate that the modal needed for this was created and established. I ran the app and clicked on a task to see whether or not it would pull up the modal to where I could edit the task. The edit task modal screen correctly popped up when the task was clicked on. Running the app during checking this task took longer than the rest since I had to restart the server more times than usual to check wether or not the edit task screen popped up correctly.

May 13 @ 10:17 moved to Done

Add or delete tasks - save new task button works - In-Review

13 minutes

-the acceptance criteria for this task was that when the user hits the save button, the edit screen disappears and the new task is at the top of the list of tasks. I went into the taskTab.js file and looked at the add task modal and checked the code to see the onpress event for adding a task in the task adding modal. I ran the server and pulled up the app. I entered the add task modal screen for the task and create a random task and clicked the add task button to see whether the new task would be added and at the top of all the tasks and if the task add modal screen would disappear. When I pressed the button the screen closed out and the new task was at the top of the screen.

May 13 @ 10:30 moved to Done

add or delete rewards - create new reward button - In-Review

10 minutes

- The acceptance criteria for this task was that when the user presses the "add reward" button, a screen will pop up for the user to enter data about the reward similar to the add task button in the task screen of the app. I went into the shopTab.js file and saw whether there was a button component linked to a modal screen that would pop up a page for creating a new reward. I ran the app and saw that the button firstly existed. I pressed the button an the modal to add a new reward popped up. 

May 13 @ 10:40 moved to Done

Signed by: Evan Toomey, Leo Thomas, Taqi Tahmid
-------------------------------------------------------------------------------------------------

Activity Report for Vruj Patel

Week of April 30 to May 6, 2024

Issues: No issues to report.

Activity Report:

App theme - choose a theme and apply it to the app - In-Progress

 140 minutes

- first I decided that I would test the different app theme palettes later on in the taskTab.js file. After I decided what file I would manipulate and test, I went to a theme color palette and chose around 15 options that I thought would suit the app. I began by choosing a blue, cool color palette and use it to change the colors of the components and screen to test wether it would be sutible for the app. The palette seemed to not be a good match for our app even after I changed the background color, task background color, text color, outline color, and navigation bar color, so I went and began to try other palettes in the taskTab.js file by doing the same thing with other color palettes such as with a beige, blue, purple, tan, dark, pink, navy, gold, pastel, and yellow color theme palette. I tried switching around what colors would look best on the components in the taskTab file, but even though some of the color palettes almost looked good, when I added another color for the palette for a different component it always tended to look off. After I went through the color palettes I listed before, I went on to a emerald/green color palette. I changed the background color, task background color, text color, outline color, and navigation bar color. After I had applied the palette to the app, I thought it was a good fit for our app, so I went into the other app screen pages and applied the theme. After I had applied the theme to the task tab page. I went into the shopTab.js file and applied the theme colors in the same way on the same components since the task tab and shop tab are basically identical. Then, I went into the calendarTab.js file and changed the backgrounf color, task container component color, and color of all the text to white so that it pops on the screen. Lastly, I went into the settingTab.js file and chnaged the profile background, general page background, and tabbed navigation background to the same color. Than I changed the color of the components under the different tabs to the same, but different color than the background. Afterwards, I changed the text color of the page to white so that all the text pops out. After I commited eerything.
-
May 6 @ 11:15 moved to Review

Signed by: Leo Thomas, Evan Toomey, Taqi Tahmid
-------------------------------------------------------------------------------------------------
Report for Vruj Patel

Week of April 23 to April 29, 2024

Issues: I wasn't able to emulate the app on my phone this week due to there being a problem with either my computer or my phone. The issue is still unresolved.

Activity Report:

App theme - nav bar icons - In-Progress

130 minutes

- I first went onto google and looked up image icons for the task, shop, calendar, and settings page icons for the navigation bar. It took a while to find the images since they had to be able to be downloaded as png and had to look nice. Once the image icons were all found I draged them from my folder to the assets file in the app. I first decided to used images found off google thinking it would look better for the app. I went into the APP.js file and modified the tab screen component which displays the navigation bar and added a options stack within it which held the image component which would get the icon associated with the screen from the assets file and would display it in the navigation bar as an icon. After this was done to all the tab screen components which display the navigation bar, I added basic styling to the images to make sure they dont display wonky. I tried to run the app but there seemed to be a problem with either my computer or app and so I created a branch called vrujs broken computer so i can code and push the code with the navigation bar icons. Once the brach was created I realized that instead of setting the icon as an image I could use the feather icons library thats already been created. I imported the feather icons library into the APP.js file and in the file I replaced the image component within the tab screen with a feather icon component. I looked at all the icons in the library and choose good icons for the task, shop, calendar, and settings navigation icons. I pushed the code. I asked my teamates to pull the changes and test if the icons displayed correctly. They showed me and it worked. Than the branch was merged.

April 29 @ 11:05 moved to Review

Signed by: Leo Thomas, Evan Toomey, Taqi Tahmid
-------------------------------------------------------------------------------------------------
Activity Report for Vruj Patel

Week of April 16 to April 22, 2024

Issues: There are no issues to report 

Activity Report:

Task Calendar - Creation of page and Calendar system - In-Progress

acceptance criteria - A calendar which has all the days of the year included into is is created and there is a navigation system between the days with a daily task calendar system space where tasks can be populated into the different days in the future.

160 minutes

- I first went into src/screens where all our different screens for the app are held and created a new file named CalendarTab within this folder. Within that folder I imported all the components I will need based on the concept of how the navigation between the different days, weeks, and months will occur on the page. Then within the CalendarTab I created a constant named CalendarTab which will be exported at the bottom and within it I created the map system on how the days will be stored in a weekly display system with which a scroll will be used go to next and prior weeks. After the map of how the layout for the calendar was created, I displayed the map in a swiper component and then styled the calander and to display the days as highlighted when the user clicks on that day. In Addition, after the day is clicked I added a sort of container which is empty for each of the days, but it can be populated later with the task assignment. I then went into the App.js file and within the navigation stack I created another tab.screen component which will create an additional navigation to the calendar page. After it showed it worked it was commited.

April 21 @ 9:05 moved to Review

Signed by: Evan Toomey, Leo Thomas
-------------------------------------------------------------------------------------------------
Activity Report for Vruj Patel

Week of April 8 to April 15, 2024

Issues: There are no issues to report 

Activity Report:

App Theme - a setting page with theme component - In-Progress

300 minutes

- For this task I looked at a tutorial on how to create a settings page with some of the most common features and created the page with a profile section along with some of the basics. I created a place where the themes can be stored for the future when they are implemented and was able to create a tabbed navigation bar within the settings page to go between different pages such as the help and prefrences pages. I commitied the changes to the settings file and was able to merge the settings branch I was working in with the main branch.

April 15 @ 11:15 moved to Review

Signed by: Taqi Tahmid, Evan Toomey, Leo Thomas
-------------------------------------------------------------------------------------------------
Week of April 1 to April 7, 2024

Issues: No issues to report 

Activity Report:

60 minutes

App Theme - a setting page with theme component - To-Do

- For this task even though its incomplete I watched a tutorial on youtube for the development of the settings page which included a thorough guidance on the create of the page and its components as well a profile page. I watched this video in preperation to design my own settings page which will be unique to our website. I have yet to fully finish the task but it has helped me understand how I will create the settings page with a theme button/dropdown.
- https://www.youtube.com/watch?v=p8nFX6V3nv4(the video I watched)

April 8 @ 10:28 moved to in progress

Signed by: Evan Toomey, Taqi Tahmid, Leo Thomas
-------------------------------------------------------------------------------------------------
Week of March 4 to March 10, 2024

Issues: No issues to report 

Activity Report:

640 minutes

Get navigation bar and splash screen working - To-Do

-The main point of this task was to get the navigation bar working. I looked up sample codes and tutorials to try and get a side navigation bar to display with buttons to different screens and a user profile page with the navigation bar. I got a bunch of errors with the version of expo and dependiences and there was a problem rendering the code so after hours of errors, I switched to a simpler version and was able to get the navigation bar working. As for the splash screen I got an AI to create the logo and I modified the colors and added a gradient and saved it as a png file and went on to repalce the oriiginal splash screen with this png file.

March 10 @ 11:30 moved to done

Signed by: Evan Toomey, Taqi Tahmid, Leo Thomas
-------------------------------------------------------------------------------------------------
Week of Feburary 26 to March 3, 2024

Issues: No issues to report 

Activity Report:

150 minutes

Vruj can run the app on his computer - To-Do

-The point of this task was to get my expo emulator working and to create a project file through the terminal so I can pull all the files for the project and start coding and working on the front end development for the project, but the npm wasn't working. I redownloaded the npm and even tried changing the version since people had trouble with the newer version. This didn't and it said that the npm wasn't installed correctly so I used the code suggested by the terminal to figure out what the problem was. Once the problem was found by the terminal for the npm, I looked online on how to fix it and typed in the code recommended. This allowed me to create a folder and pull the project files and I could finally emulate the app and start coding.

March 3 @ 11:30 moved to done

Signed by: Evan Toomey, Taqi Tahmid
-------------------------------------------------------------------------------------------------
February 19, 2024 - February 25, 2024

Issues: No issues to report.

Activity Report: 

60 mins

Learn elements of JS React Native and common syntax

I looked at common examples of elemets that we would most likely use and copied them to a google. it includes elements such as how to make buttons, get text input, paste images and text. After this I copied an link to react natives cookbook per say which has examples of more elements and more on syntax. After this was completed I looked into certian features that we would need to implement and looked online for code on such features and pasted links to it on the google doc.

February 125 at 5:34 moved to Review

Signed By: Leo Thomas, Evan Toomey, Taqi Tahmid
--------------------------------------------------------------------------------------------------
February 12, 2024 - February 18, 2024

Issues: No issues to report.

Activity Report: 

126 mins

watched the tutorial on how to create an app for beginners in native react and completed the tutorial getting a gist of how the syntax and such for react native works and how to implement certian features.

February 18 at 10:42 moved to Done

Signed By: Evan Toomey, Leo Thomas, 
--------------------------------------------------------------------------------------------------
Week of Feburary 5 to Feburary 11, 2024

Issues: No issues to report 

Activity Report Week 5

60 minutes

Learning Flutter Code - Learning flutter syntax - To-Do

I looked online at some of the most common codes that are used in flutter and typed an example of some of the most basic flutter codes along with a descriptor of the code so that we can reference the code examples in case we have errors. After I had searched online and found the most basic flutter codes, I searched for examples of certian features that we will need in our app such as a check box and copied examples of such code onto the doc along with a description of the code. These coding examples of flutter will come in handy when we start adding features to the code so we dont mess up the syntax of the code and are swamped with debugging. After I had successfuly typed all the examples for flutter coding syntax that I though we would need for our code, I pasted the doc with all the coding examples in the comment of the task. After this was done, I went online to the flutter website and found the 'cookbook' or the coding syntax examples for all the features in flutter and pasted a copy of that link to the task.

Feburary 9 @ 2:20 moved to review


60 minutes 

Individual research for project

For this portion since we don't have a task card for research I left out the proper formatting for it. I basically searched online to figure out how we could keep the app based on IOS systems. Since we thought we might have to switch to android platforms since we can't use an emulator without a mac device. I searched online and looked on the reddit pages to discover that there are apps that allow us to emulate the app without a mac device. This means that we don't have to switch from IOS to android

Feburary 10


Signed by: Taqi Tahmid, Evan Toomey, Leo Thomas
-------------------------------------------------------------------------------------------------

Week of March 29 to Feburary 4, 2024

Issues: No issues to report.
 
Activity Report Week 4

-On Monday I looked over all that we had completed and chronologically ordered the user stories depending on what needs to be completed first. After I had completed chronologically ordering the stories I reviewed the acceptance criteria and put all the criteria into questions that would result in a yes/no answer or a true/false response. In addition, broke down some of the acceptance criteria so they would be easier to check for if they were completed. Lastly, I looked at the kanban board and saw if there was anything I could work on but since the primary tasks were taken nothing for me to do at the moment. I reviewed others Activity reports and signed off.

7:00pm Monday - 8:30pm Monday

Signed of by: Evan Toomey, Leo Thomas, Taqi Tahmid