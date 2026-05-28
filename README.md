# PriLineSocialMedia
Set Up and Run the Project Using VS Code
Step 1 (installation):
-Download NodeJS (https://nodejs.org/en) – this is for running the localhost webpage.
-MySQL Server (https://dev.mysql.com/downloads/installer/) – Hosts data, processes SQL commands                                
-MySQL Workbench ( https://dev.mysql.com/downloads/workbench/) -- Design, query, and manage servers visually

Step 2 (move file):
-Move the .env file to the server file
First, go to the package file, there have a three file, press server file. 

Move the .env file to the server file. 
In the server package should be like this when added .env into the server file. 

The .env file need to change the highlighted line, which is line 13. Because the line 13 is the account password create on MySQL Workbench. Therefore, need to change the DB_PASS on line 13 that the user creates.


Step 3 (set up a monorepo project):                 
-Press “CTRL+ ` ” to open the terminal.
-Type the command as follows:
Coding Written in the terminal	Purpose                                                                              
npm i
	Install the root folder
cd .\packages\server
	Navigate to the server folder
npm i
	Install the server dependencies
cd ..	Return to the root
cd client                                                                                                                         	
npm i
	 (pic)
cd ..
	 (pic) 
cd .\server
	 (pic) 
npm run reset-db
	
cd ..
	(pic)
cd ..
	(pic)
npm run dev
	
            The above command MUST be written in the terminal step-by-step. 
https://drive.google.com/file/d/1DbcwSRfcjrp-t4TShoeOc2R6suKurK7k/view?usp=sharing 
(Video – step for implementing the command)
