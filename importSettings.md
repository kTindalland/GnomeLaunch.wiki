# importSettings
## Purpose
This function's purpose is to retrieve settings from a defined file and return them as a list.

## Arguments
importSettings has one argument, filename (string), with the default value of 'settings.csv'. This is the name of the file it shall try to access. This file must follow a strict formatting, defined in the settings page.

## How it works
The entire functionality of this function is within one try statement that guarantees that if filename is invalid the function will not break the script. If there is no discrepancies with filename the function will run an open command in read mode. <br>
`file = open(filename, 'r')` <br> <br>
If there is an error the function will print "An error occured in importSettings" and return False. <br><br>
The rest of the function is quite streamlined, it creates a reader object and an empty settings list, then iterates through the reader object and appends each line into settings, creating a 2d list. Then closes the file and returns the settings list.

## What it returns
This function returns `False` if it fails to open a file. Otherwise it returns a 2d list of settings.

## Code
    def importSettings(filename='settings.csv'):
        try:
            file = open(filename, 'r')
        except:
            print('An error occured in importSettings.')
            return False
        else:
            reader = csv.reader(file)
            settings = []
            for row in reader:
                settings.append(row)
            file.close()
            return settings