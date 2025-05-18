Because the database could change often, especially during the early development phase I have decided to include a .sql file with all of the code deeded to create the empty database required to run the game mode instead of updating the empty db file constantly.

## Download & Install
First of all you will need to download and install the DB Browser. You can download it from their site: https://sqlitebrowser.org/dl/ (assuming you haven't already downloaded and installed it)

## Creating The Empty Database
Open DB Browser and select "New Database", this will then open the file explorer to select a filename and location to save.

Find the scriptfiles directory for where you will be running the server from, and save the file as below.

![{F1EC7634-2305-4626-9422-8D937F3235F1}](https://github.com/user-attachments/assets/54033f92-d47c-46cb-90a7-5f2e289eafdf)

It will then pop up with a window to create your first table, simply close this window.

## Creating The Database Structure
Select the "Execute SQL" tab, and then copy and paste the contents of db_creation_code.sql file.

![{6CC779ED-908D-4C92-A37D-E89A8DFBD920}](https://github.com/user-attachments/assets/ea5ea2f3-e451-4992-8fd3-45a5ba0673f1)

Now press "F5" and it should run the queries. You should then see the following message below the pasted queries.

![{A719CD7E-99BC-4653-9D4D-FAAC2A2BF33A}](https://github.com/user-attachments/assets/7f696067-dfae-4563-b9d5-4efefc38e7c9)

The database is now ready for use, and you can load up the server and go in game. Once you have registered your account you can set yourself as an admin by following the these instructions: https://github.com/zombie-outbreak/ZO-RP-OMP/wiki/Accessing-&-Editing-the-Database-File