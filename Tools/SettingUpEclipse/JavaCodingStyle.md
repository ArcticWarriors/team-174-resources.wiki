# FRC Team 174 Coding Standard

## Function Names
* Function names shall be named in lower camel case - Ex. controlShooter

## Variable Names
* Variable names shall be named as lower camel case - Ex myVariable
* Member variables shall start with an “m” - Ex mShooterMotor
* Function arguments shall start with an “a” - Ex aSpeed

## Class Names
* Class shall be named in upper camel case - Ex ShooterTilt

## Motor Control / Sensor Input

* The positive direction, i.e. shooter spinning to shoot, elevator moving up, drivetrain forward, shall be denoted by a positive number - Ex 0.0-1.0
* The negative direction shall be denoted by a negative number, -1.0-0.0
* Digital inputs, such as buttons, shall be 1 or true when the sensor is engaged, 0 when false.


#  Eclipse Formatting
Our formatting standard (spaces, newlines, brace location, etc.) should be located in `<git_directory>/coding_standard.xml`.  To load it into eclipse, do the following in Eclipse:

* Navigate to 'Window'->'Preferences'
* Expand the 'Java'->'Code Style'->Formatter
* Select the 'Import...' button
* Navigate to the coding standard XML document and hit 'Open'

You should now be set up with our formatting file, and whenever you do 'Source'->'Format', you will be doing it the Snobot way

# Eclipse User Dictionary
When coding and using domain specific (Robotics) language there are many words that are not understood by Eclipse.  These are identified with a red underline in Eclipse.  We have an Arctic Warriors user dictionary to help keep our terminology consistent.  To have Eclipse use this dictionary add it with the following steps.

* Navigate to 'Window'->'Preferences'
* Type 'dictionary' in the search box and select 'Spelling'
* Select the Browse...' button in the 'Dictionaries' panel
* Navigate to the ArcticWarriorDictionary.txt document in your git directory and hit 'Open'
* Apply the change

If you want to add a word to the dictionary please only enter appropriate domain specific terms, be sure it is the correct terminology/word, and is spelled correctly.
