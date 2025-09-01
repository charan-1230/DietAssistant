YADA - Yet Another Diet Assistant
=================================

### OVERVIEW
--------
YADA is a command-line diet management system implemented in C++ that helps users track their food consumption and manage caloric intake. The system provides comprehensive food tracking, calorie calculation, and progress monitoring features with an intuitive text-based interface.

### TECHNICAL DETAILS
-----------------
- **Language Used:** C++17
- **Database Format:** Plain text files (human-readable)

### OBJECT-ORIENTED PROGRAMMING (OOPS) USAGE
----------------------------------------
YADA is designed using core Object-Oriented Programming principles:

- **Encapsulation:** [`UserProfile`](include/profile/UserProfile.h), [`Food`](include/food/Food.h), and [`FoodLog`](include/log/FoodLog.h) classes manage their respective data and operations internally.
- **Abstraction:** Complex operations like calorie calculations and food management are abstracted into specialized classes, hiding implementation details.
- **Inheritance:** Food hierarchy with [`Food`](include/food/Food.h) as base class, [`BasicFood`](include/food/BasicFood.h) and [`CompositeFood`](include/food/CompositeFood.h) as derived classes.
- **Polymorphism:** The application handles different food types through virtual functions and common interfaces.

### BUILDING THE APPLICATION (Linux)
-----------------------

```bash
g++ -std=c++17 -o yada \
    src/main.cpp \
    src/food/Food.cpp \
    src/food/BasicFood.cpp \
    src/food/CompositeFood.cpp \
    src/log/FoodLog.cpp \
    src/profile/UserProfile.cpp \
    src/command/Command.cpp \
    src/ui/UserInterface.cpp \
    -I include
```

### Running the Program
```bash
./yada   
```


FEATURES AND HOW TO USE THEM
----------------------------

### 1. USER PROFILE MANAGEMENT
- **Create Profile:** Set gender, height, age, weight, and activity level
- **Update Profile:** Modify changeable attributes (age, weight, activity level)
- **Calorie Calculation:** Choose from three calculation methods:
  - Harris-Benedict Equation
  - Mifflin-St Jeor Equation  
  - Average of Both Methods

### 2. FOOD DATABASE MANAGEMENT
- **Basic Foods:** Add foods with name, calories per serving, and search keywords
- **Composite Foods:** Create recipes from existing foods with specified servings
- **Search Functionality:** Find foods by keywords with AND(all keywords)/OR(any keyword) search options
- **Browse Database:** View all available foods with calorie information

### 3. DAILY FOOD LOGGING
- **Add Food Entries:** Log food consumption with serving sizes for any date
- **Smart Combining:** Automatically combines multiple entries of the same food
- **Remove Entries:** Delete specific food entries from your log
- **Undo Operations:** Unlimited undo for recent food log changes
- **View Daily Logs:** See complete food consumption and calorie totals

### 4. NUTRITIONAL TRACKING
- **Daily Calorie Targets:** Automatic calculation based on your profile
- **Progress Monitoring:** Compare actual intake vs. target calories
- **Historical Tracking:** View logs for any past or future date


DATA STORAGE
-----------
The application stores data in three human-readable text files:

- **`food_database.txt`:** Food definitions (basic and composite foods)
- **`user_profile.txt`:** User profile information and preferences  
- **`food_log.txt`:** Daily food consumption records

These files are automatically created and managed by the application.

FILE FORMATS
-----------
All data files use pipe-delimited (|) format for easy parsing and manual editing:

```
# Food Database Format
type|name|calories|keyword_count|keyword1|keyword2|...|component_count|component1|servings1|...

# User Profile Format  
gender|height|age|weight|activity_level|calculation_method

# Food Log Format
date|food_name|servings|timestamp
```

MENU NAVIGATION
--------------

### Main Menu Options:
1. **Food Management** - Add, search, and manage foods
2. **Log Management** - Track daily food consumption  
3. **Profile Management** - View and update user profile
4. **Save All Data** - Manual save operation
5. **Exit** - Save and quit application

### Quick Start Guide:
1. Create your profile on first run
2. Add some basic foods to the database
3. Start logging your daily food consumption
4. Monitor your progress against calorie targets

TIPS FOR BEST EXPERIENCE
----------------------
1. **Save Regularly:** Use "Save All Data" option or data auto-saves on exit
2. **Descriptive Keywords:** Add relevant search terms when creating foods
3. **Consistent Dating:** Use YYYY-MM-DD format for dates or press Enter for today
4. **Composite Foods:** Break complex recipes into ingredients for accurate tracking

ERROR HANDLING
-------------
The application includes error handling:
- Input validation for all user entries
- Date format verification (YYYY-MM-DD)
- Numeric input validation
- File operation error handling
