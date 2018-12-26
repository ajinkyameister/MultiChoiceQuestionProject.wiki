multichoice question test

what do you want to do?

----Input in CSV file format, Answer to be included in option as 1st Option 

user comes to the home page 
	
	Login Tab : drop down as a Student OR as a Admin or Tabs Display
		forgot password 
		confirmation mail

	Payment Option if tests are Paid

	Student Login:

			Options : Select Subject
					  	Select Time Duration 15 mins, 30 mins etc..
					  		Time Counter

					  	Number of questions per Test as per Duration

					  	Go Back Next Option
					  	
					  	One Question per Page Multiple Question per Page
					  	
					  	Number of Options 4,5 etc.

						Display score at the end of the test				  	

						send score by email

						store the student data for 1 year 

Admin Login:

			Options:	Select Subject
							Select Test Time Duration
								ask user to set number of options for entire test

								Opens Form
									Post question ( Image, Numbers , Text)
										Edit Question
										choose Question
									Post Options ( Image, Numbers , Text)
										Edit Options
										choose Options ( Drop down  Menu)
									Post Answer
										Edit Answer
										Choose Answer (Drop Down Menu)
									Set Test Select Automatically 
									
										Question, Options, answers selected automatically	

										Randomize the Option sequence 
	
	Question can have many answers 
	
	Question has many options 

	answer belongs to Many options 

	answer belongs to Many Questions


Tables & Relationships:

	1. Question y
	2. Choice  y
	3. Subject y
	4. Test y
	5. Choice User y 
	6. Exam y
	7. User y
	8. Standard y
	9. Standard User y
	10. Test User y
	11. Institutes y
	12. Institute User y ->This table is created so that One Reseller Can Have Many 	Institutes

	 Institute
		|
	   User
		|
	Standard
		|
	  Exam
	    |
	 Subject
	    |
	  Test
	    |
	Questions
	    |
	  Choice     

	One Users has Many Institutes
	One Institute belongs to Many Users   // User Type Reseller 

	One Institute has Many Standards 
	One Standard belongs to One Institute

	One Standard has Many Users-------- // User Type student
	One User belongs to Many Standard--> Controller to be created last	

	One Standard has Many Exams-------
	One Exam belongs to One Standard--------
			
	One Exam has many Subjects------------
	One Subject belongs to one Exam--------
	
	One Subject has Many Tests-------
	One Test belongs to One Subject-------
	
	One Test has many questions------
	One Question belongs to One Test----
	
	One User has many choices // User Type student
	One choice belongs to many Users

	One Question has many choices-------
	One choice belongs to one question---------

	One User has many tests------ // User Type student
	One Test belongs to Many Users-----


	
	

	Question -> Option Table ( Pool of Options: list of options)
					Select 3 options from the pool randomly
				Answer
					Select particular Answer to the particular question from answer Table ( Answer Tab in the form submission)

				- for each question Fetch 3 options and 1 answer	
					- Randomize the (option and Answer) order before displaying on the page

Capital of maharashtra,mumbai,pune,nashik,nagpur
Add 2 + 5,7,4,6,1



-------Question Table----- DONE
ID | TestID|Description | Marks
1  | 1|Cpital ... | 5
2  | 1|Add 2 + 7  | 1


-------Choices------------DONE
ID| QID|Value|Answer
1 | 1|Mumbai |True
2 | 1|pune   |false
4 | 1|Nagpur |false
3 | 1|Nashik |false
5 | 2|7      |true
6 | 2|4      |false
7 | 2|6		 |false
8 | 2|8		 |false

------Choice_User ----- DONE (User Choice)
UserID|CID|
888|4|
888|5|
123|1|
123|7|

-----Test_User ( Score will come from Choice Table)-------DONE
ID|Test_ID|User_ID|Result
1|1|888|0
1|1|123|4

------Test--------DONE
ID|SubjID|Name|Timing|Default_Question_Marks|Default_Negative_Marking
1|  1|    5th Math Final| 30 mins | 2 |0

----------Subject------DONE
ID|Exam_ID|Name
1	2		maths

-------Exam---------DONE
ID|Standard_ID|Name
1|1|CET
2|2|final
3|2|unit
4|1|prelim
5|1|SSC
	
---------User---------DONE
ID |Name|Email|PWD|Type
888	amruta	@	123|student
123|shruti		   |student
456|sarang		   |reseller
789|Teacher		   |InstituteAdmin
111|amod		   |SystemAdmin
222|ajinkya		   |SystemAdmin				


-------Standard_Users----DONE
ID|Standard_ID|User_ID
1|2|888
2|1|888
3|2|123
4|1|123
---------Standard------DONE
ID|Name
1|10th
2|5th

-------------------------------------------------------------------------------------------------------

---------------------------------------CONTROLLER------------------------------------------------------

	1. Question Table
	2. Option Table ( list of options)
	3. Answer Table
	4. Subject
	5. Test
	6. choice ( Student selected Option) 
	7. Exam
	8. User
	9. Standard


1. UserController/Model
		- Name
		- email
		- pwd
2. Auth Controller/Model
		- LoginController
		- RegistrationController		

3. 	QuestionController/Model	
		- create Question
		- Post Question
		- store Question

4.  OptionController/Model		
		- create 
		- Post 
		- store

5.	ChoiceController/Model	
		-Post
		-Store

6.  TestController/Model
		- Create
		- Post
		- Store

7.  SubjectController/Model
		- Create
		- Post
		- Store 		

8. 	ExamController/Model
		-Create
		-Post
		-Store

9. 	StandardController/Model
		-Create
		-Post
		-Store				
		--------------------------------

		when User clicks on the Reseller name , Modal Form Opens  -> modifyResller Vue Component to be used, which has "user" props which gets the entire User Model(or only reseller part), this User model is sent to "modifyResller.vue", where this User (reseller)data is processed and pre filled Modal Form with selected "user" data is displayed 

		---------------------------------