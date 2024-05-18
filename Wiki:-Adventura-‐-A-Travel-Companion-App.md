**Introduction**

Adventura is a Java application designed to manage users and places. It allows users to add themselves, specify their preferences, add places they want to visit, and match with other users based on their preferences.

**Table of Contents**

**Getting Started**

**Usage**
•	Adding Users
•	Adding Places
•	Matching Users
•	Displaying Places

**Classes**
•	Place
•	Event
•	Sightseeing
•	MatchService
•	User
•	Adventura
•	AdventuraApp

**Getting Started**

To get started with Adventura, follow these steps:
•	Clone the repository to your local machine.
•	Open the project in your preferred Java IDE.
•	Compile and run the AdventuraApp class.

**Usage**

**Adding Users**

Users can be added to the system by following these steps:
•	Run the Adventura application.
•	Select the "Add User" option from the menu.
•	Enter the user's name, age, and preference when prompted.
The user will be added to the system.

**Adding Places**
Places can be added to the system as either events or sightseeing locations:
•	Run the Adventura application.
•	Select the "Add Place" option from the menu.
•	Choose whether the place is an event or a sightseeing location.
•	Enter the place's name, location, and date (for events) when prompted.
The place will be added to the system.

**Matching Users**

Users can be matched based on their preferences:
•	Run the Adventura application.
•	Select the "Match Users" option from the menu.
•	Enter the names of the two users you want to match.
The application will determine if they have matching preferences and display the result.
Displaying Places
All places stored in the system can be displayed:
•	Run the Adventura application.
•	Select the "Display All Places" option from the menu.
The application will list all available places along with their details.

**Classes**

**Place**
•	Represents a generic place with common attributes like name, location, and type.
•	Abstract class with subclasses Event and Sightseeing.
**Event**
•	Represents a specific event with a date attribute.
•	Subclass of Place.
**Sightseeing**
•	Represents a sightseeing location.
•	Subclass of Place.
**MatchService**
•	Interface for matching users based on preferences.
**User**

•	Represents a user with attributes like name, age, and preference.
**Adventura**

•	Manages users and places within the application.
•	Provides methods for adding users and places, matching users, and displaying places.

**AdventuraApp**

•	Main class for running the application.
•	Provides a menu-driven interface for user interaction.

This wiki provides an overview of the Adventura application, its functionality, and how to use it. For more detailed information, refer to the source code and comments within the project files.
