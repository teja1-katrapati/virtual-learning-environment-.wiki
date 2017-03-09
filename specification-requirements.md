3.1 Functional Requirements:
    3.1.1 Functional requirement 1:
	Course Registration
        3.1.1.1 Introduction:
		User has to register for a particular course inorder to view the course syllabus, course details, appear for test and to view the results.
	3.1.1.2 Input:
		The user has to fill all the details of the user in the registration form. The necessary fields are contact number, Aadhaar no, phone number, E-mail id and so on.
	3.1.1.3 Processing:
		Validations checks are performed on the input data by the user/administrator like:
       1 Mandatory fields should not be kept empty.
       2 All the entries in database should be as per syntax.
After entering the details the user clicks on submit button, then the information is stored in database.
3.1.1.4 Output:
A dialog box containing “Registration Sucessful” will be displayed, otherwise displays an error message.

3.1.2 Functional requirement 2:
	Login
	3.1.2.1 Introduction:
		The login page is required for the user to access the details about the courses available.
	3.1.2.2 Input:
		User name along with password should be given.
	3.1.2.3 Processing:
		User has to provide unique userid and password to get into the homepage to access his account. These names are checked in the database. If the given username and password are matched the they can view the homepage otherwise they need to enter the details again.
        3.1.2.4 Output:
	The user is redirected into his account, otherwise an alert message will be given to the user “please enter valid username or password”.

3.1.3 Functional requirement 3:
	Change password
	3.1.3.1 Introduction:
		This is required for the users who forget their password then the user can change the password with the help of this page.
	3.1.3.2 Input:
		User should enter his username and the last password he remembers.
	3.1.3.3 Processing:
		User initiates the password change command. User is prompted for the old password, new password and confirm new password. After filling all the fields he clicks on the submit button, then the user password will be stored in the database. User gets a message to his E-mail that password was changed.
       3.1.3.4 Output:
	If the new password and confirm password are matched then new password will be updated, otherwise an error message containing “password mismatch” will be displayed on the screen.

3.1.4 Functional requirement 4:
	Search Course
	3.1.4.1 Introduction:
		This is used to display the details of the particular course asked/requested by the user.
	3.1.4.2 Input:
		After the user login, then the user should searches for a particular course in the search box.
	3.1.4.3 Processing:
		User clicks on the search box. System asks for the user to enter a course name. User enters by the course name and lick on search icon. If the given course exists in the database then the details of the course will be displayed.
3.1.4.4 Output:
	The output will be the content regarding the course entered by the user. If the course name does not exist then it displays “course does not exists”.

3.1.5 Functional requirement 5:
	View Profile
	3.1.5.1 Introduction:
		If the user wants to view/edit his profile then there is an edit button, on clicking the edit button user can edit his profile.
	
        3.1.5.2 Input:
		First the user must be logged in using the username.
	3.1.5.3 Processing:
		The user on clicking on the edit button, then the user can be able to edit all his details like e-mail id, contact number and so on.
        3.1.5.4 Output:
	After making all the required changes then the user clicks on “save changes” button, then the corresponding changes will be made to the database.

3.1.2 Functional requirement 2:
	View notices 
	3.1.6.1 Introduction:
		View notices module is used to view day to day news and events.  It displays the list of events scheduled according to the date. 
	3.1.6.2 Input:
		The user must be logged in with corresponding username and password.
User initiates My diary icon.  
	3.1.6.3 Processing:
		When user initiates My diary icon the corresponding list of events from the database are displayed on the screen according to the date modified.  It displays curriculum events and list of my events.
        3.1.6.4 Output:
	My dairy displays list of curriculum events according to the date i.e., list of assignments scheduled for the user and list of my events i.e., list of assignments submitted by the user.


3.1.7 Functional requirement 7:
	View Report
	3.1.7.1 Introduction:
		When user clicks on the Assignment Grades, it displays the grades assigned to the assignment submitted by the user.
	3.1.7.2 Input:
		User must be logged in and should submit at least one of the assignment to the date given.
	3.1.7.3 Processing:
		As the user initiates Grades icon, it displays the list of grades assigned to the assignments submitted by the user.It displays only the grades but not percentage or rank. 
        3.1.7.4 Output:
	The output will be the grades, if the user does not submit any assignment by default “only grades are visible” will be displayed.
3.1.8 Functional requirement 8:
	Add a course
	3.1.8.1 Introduction:
		This icon is for the administration to add a course to make it accessible for the users.
	3.1.8.2 Input:
		It takes course name and course title as input and there is a check box enable viewing.
	3.1.8.3 Processing:
		After all the input values are given administrator creates the course by clicking on create button. Here the course name and course title are mandatory columns. These courses can also be modified by the tutors.
        3.1.8.4	Output:
	The output will be the course is created with the given name and title and if the course name already exists then it displays a message “course already exists”.
