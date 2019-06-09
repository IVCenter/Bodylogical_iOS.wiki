This is the home page for the documentation of Bodylogical AR iOS.

# Overview

This app is intended to demonstrate the functionalities of PwC's Bodylogical simulator. Bodylogical is a health data simulator where, given a person's lifestyle data (food intake, exercise/workload, sleep, prescription adherence), calculates different data to predict his/her future life. This app's users will be PwC's clients, and the use cases will be meetings where PwC staff promote the simulator to their clients.

The main game logic is as follows: User finds a plane large enough to place a stage -- user chooses an archetype to simulate -- user observes the archetype's activities -- user discovers "surprises", such as an inability to keep jogging -- user goes to Internals to see the problem with the organs -- user goes to Line Chart to see the numbers -- user changes paths to observe the changes to numbers -- user switches back to Activity/Internals to see how the archetype becomes.

# Project Structure

All imported assets go to Assets/Imported, the only exception being modded assets, which goes into the regular directories. The main scene is Scenes/MainScene, and the others are for testing.

Assets/Resources store data to by dynamically loaded at runtime. However, some of those are expected to be downloaded and should be removed from Resources once the server is set up.
 
# Scripting Structure
- Localization
- Data Loading
- Tutorial
- Interaction
- Game Loop and States
- Stages
- Visualizations