## Initial Setup
It is recommended to install Intellij IDEA to run this program, however it still runs through Eclipse.
Please make sure you have mySQL installed. 

## Setting Up the Program (Through Eclipse)
-> Head to the github master branch page of the project and download the zip file
<img width="1436" alt="Screenshot 2023-02-16 at 7 21 15 PM" src="https://user-images.githubusercontent.com/78936295/219519128-66b172f8-4482-44cc-86ca-b0360d62b753.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 21 22 PM" src="https://user-images.githubusercontent.com/78936295/219519131-266bc8d2-fe36-4a8c-a42f-f14e7e650aed.png">
-> Head to the location of the downloaded file and unzip it
<img width="1440" alt="Screenshot 2023-02-16 at 7 21 54 PM" src="https://user-images.githubusercontent.com/78936295/219519132-20d2b6f7-ca8c-40db-97a6-c0c5d31b6ba8.png">
<img width="1436" alt="Screenshot 2023-02-16 at 7 22 03 PM" src="https://user-images.githubusercontent.com/78936295/219519133-4d1fe1bc-8db3-4265-bc60-ea258f73b31c.png">

## Database setup
-> The database is automatically created when the project is run, or when the tests are run. 
-> In order to ensure that the database is created quickly, you need to head to src/main/Java/Business.Logic.Layer/Constants, and modify the USERNAME and PASSWORD variables to match your mysql setup's username and password. 
<img width="1676" alt="Screenshot 2023-03-10 at 9 38 54 AM" src="https://user-images.githubusercontent.com/78936295/224343986-84e9d987-1a70-4126-9932-6836136f31af.png">


-> Open Eclipse IDE, and select "Import Projects"
<img width="1440" alt="Screenshot 2023-02-16 at 7 50 48 PM" src="https://user-images.githubusercontent.com/78936295/219522217-a7363375-78de-475a-82ab-0f5f88026380.png">
-> Select the "Import Gradle Option"
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 07 PM" src="https://user-images.githubusercontent.com/78936295/219522219-75af0675-bdf0-4020-a8da-20b31a413346.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 14 PM" src="https://user-images.githubusercontent.com/78936295/219522220-8d6f52c2-e2de-4e74-a42b-7b86bc0c6ac7.png">
-> Follow the import wizard, and import the "Project" subfolder within the unzipped file.
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 21 PM" src="https://user-images.githubusercontent.com/78936295/219522222-5fe9725a-4aed-4947-96b6-d7c0dd3ce08c.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 29 PM" src="https://user-images.githubusercontent.com/78936295/219522223-75a5761b-2230-45d9-b68e-853e37b28521.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 41 PM" src="https://user-images.githubusercontent.com/78936295/219522227-65678e07-fbeb-44a0-8207-6a6d23f33b84.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 51 49 PM" src="https://user-images.githubusercontent.com/78936295/219522230-1124d6b6-2cfa-4175-b0e2-ecefb011f641.png">
-> Eclipse should have set up the Gradle dependencies by now.
-> Select the "Gradle Tasks" Menu, and head to YuLookUp>Application>run
<img width="1440" alt="Screenshot 2023-02-16 at 7 52 07 PM" src="https://user-images.githubusercontent.com/78936295/219522232-7c3bbe7d-a68d-464b-b9ea-17e86fdc6b73.png">
<img width="1439" alt="Screenshot 2023-02-16 at 7 52 14 PM" src="https://user-images.githubusercontent.com/78936295/219522234-483e9918-85e1-44f5-853b-6e54b29003ae.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 52 21 PM" src="https://user-images.githubusercontent.com/78936295/219522236-811b01af-a6b8-4760-ac39-a0a5845cf743.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 52 29 PM" src="https://user-images.githubusercontent.com/78936295/219522239-c9e5d097-7b83-4bfa-99a9-bde92c6426fc.png">


## Setting up the Program (Through Intellij)
-> Head to the github master branch page of the project and download the zip file
<img width="1436" alt="Screenshot 2023-02-16 at 7 21 15 PM" src="https://user-images.githubusercontent.com/78936295/219519128-66b172f8-4482-44cc-86ca-b0360d62b753.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 21 22 PM" src="https://user-images.githubusercontent.com/78936295/219519131-266bc8d2-fe36-4a8c-a42f-f14e7e650aed.png">
-> Head to the location of the downloaded file and unzip it
<img width="1440" alt="Screenshot 2023-02-16 at 7 21 54 PM" src="https://user-images.githubusercontent.com/78936295/219519132-20d2b6f7-ca8c-40db-97a6-c0c5d31b6ba8.png">
<img width="1436" alt="Screenshot 2023-02-16 at 7 22 03 PM" src="https://user-images.githubusercontent.com/78936295/219519133-4d1fe1bc-8db3-4265-bc60-ea258f73b31c.png">

->Run the Intellij IDE, and select open, and navigate to the "Project" folder within the unzipped file
<img width="1439" alt="Screenshot 2023-02-16 at 7 22 19 PM" src="https://user-images.githubusercontent.com/78936295/219519137-d6f9378b-3e34-4111-97a0-e39a6edc3e3c.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 22 34 PM" src="https://user-images.githubusercontent.com/78936295/219519139-f7d3fcd9-b754-4ae8-95c6-946b14636397.png">

-> Wait a few seconds until Intellij detects the gradle project and downloads the dependencies
-> Open the gradle menu found on the right hand side, and head to YuLookUp>Tasks>Application>Run
<img width="1440" alt="Screenshot 2023-02-16 at 7 23 07 PM" src="https://user-images.githubusercontent.com/78936295/219519142-26a3d551-722c-42bd-8262-0fd101381d87.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 23 15 PM" src="https://user-images.githubusercontent.com/78936295/219519143-ee23e166-a9b7-41c4-8cfd-2f165c8ab2cc.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 23 22 PM" src="https://user-images.githubusercontent.com/78936295/219519146-50e5b4a4-aec4-4818-91f6-406b7238a808.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 23 33 PM" src="https://user-images.githubusercontent.com/78936295/219519147-c5b9bab3-4024-4e0d-92f7-24ef5df6c6aa.png">

-> The program should start running
<img width="1439" alt="Screenshot 2023-02-16 at 7 23 43 PM" src="https://user-images.githubusercontent.com/78936295/219519149-ee68b462-953f-4464-b1da-78e25312b34a.png">

## Utilizing the Program
-> Search up any course name or code and click "Search", in this example we are searching up "EECS 1011"
<img width="1440" alt="Screenshot 2023-02-16 at 7 23 54 PM" src="https://user-images.githubusercontent.com/78936295/219519150-1581c9a3-a971-4a14-9a17-0e877890aa54.png">

-> A results menu should appear, on the left are results related to the search input we typed in. On the right, the course, matching the search input, should have its details such as Title, Code, and Description shown.
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 01 PM 2" src="https://user-images.githubusercontent.com/78936295/219519151-92875299-8551-4800-ad37-1f0da78ca1e7.png">
-> Clicking on any of the displayed options on the right, would display the corresponding course details
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 08 PM" src="https://user-images.githubusercontent.com/78936295/219519154-ee5f2cb4-018a-45dc-bf30-4eb54758a7cc.png">
-> Now, when the "Majors View" button is clicked. An overview of courses that can be taken per major is shown. When any of the courses in this overview are clicked, there details are shown, and their prerequisites light up.
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 01 PM" src="https://user-images.githubusercontent.com/78936295/219519152-a05640ad-e788-4e8e-ac26-030e2516f44a.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 15 PM" src="https://user-images.githubusercontent.com/78936295/219519157-0e7a3d3d-b983-4f81-ab74-0b36ddcf6e22.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 21 PM" src="https://user-images.githubusercontent.com/78936295/219519158-84b29b5a-dae1-43bc-9e5d-0735f827c39b.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 29 PM" src="https://user-images.githubusercontent.com/78936295/219519159-2bd15053-180c-43fd-9119-521d79f62f73.png">

-> Heading back to the main results page, when clicking "Back" button
-> Click on the "GPA Calculator" button
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 01 PM" src="https://user-images.githubusercontent.com/78936295/219521114-dcf3c046-1f3f-4f13-bd19-fef552c7cb0f.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 24 39 PM" src="https://user-images.githubusercontent.com/78936295/219519160-409dc452-d638-4a4d-b2d5-de0fa8cfb8fe.png">
-> Filling in the details, and clicking on "Calculate" button would calculate the GPA of the inputted courses/details.
<img width="1440" alt="Screenshot 2023-02-16 at 7 25 01 PM" src="https://user-images.githubusercontent.com/78936295/219519161-eb273510-2915-4e75-9b17-c0ee2c7739ad.png">
<img width="1440" alt="Screenshot 2023-02-16 at 7 25 13 PM" src="https://user-images.githubusercontent.com/78936295/219519162-7045eb7b-1505-48d0-86aa-8a4116e0f17d.png">
