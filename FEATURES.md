*-sprint1

# 1.REGISTRATION
* ## SIGH UP

| Description    | Who can      | After                          |
|---------|-----------|--------------------------------------|
| the action of enrolling for website.It requires to fill in the sign up form **once**.      | <p>_Status_:Guest</p>      |  <p>_Status_:User, Lawyer</p> |

```  POST ``` ``` /signup ```

### _ALgorithm_:
>1.Visit the Online Law Consulant site in your browser.<br>
>2.Click on "Sign Up"button in the top right corner of the site.<br>
>3.Fill out your information in the registration screen in all fields.<br>
>4.Click "Create Account." 
###  Fields:

#### _username_ *
It is **unique account name** that creates by user.This name is commonly an abbreviation of the user's full name or his or her alias.

Every User should create unique username and submit. It may consist of any words or numbers.
Later username will be used for log in option.
#### _password_ *
A password is a **word or string of characters used for user authentication** to prove identity or access approval to gain access to a resource, which is to be kept secret from those not allowed access.

Every User should create that password that they will memorize because password will be used for log in option.
Password may be changed, reset by user. It may consist of any words or numbers.
#### _name and surname_ 
First Name and Last Name of the User.
#### _email_ 
Email is short for 'electronic mail'. It is sent via the internet to a recipient. An email address is required to receive email, and that address is unique to the user. 

This address shoulb be submitted in e-mail field, so later it can be used by user for option to reset the password.


>#### _id_
>Every User will have **unique identifier** that generated after sign up.But it will be invisible for them.


* ## LOG IN

| Description    | Who can      | After                          |
|---------|-----------|--------------------------------------|
| the process by which an individual gains access to a system by identifying and authenticating themselves.       | <p>_Status_:User, Lawyer</p>      |  <p>_Status_:User, Lawyer</p> |

```  GET  ``` ``` /login ```

### _ALgorithm_:
>1.Visit the Online Law Consulant site in your browser.<br>
>2.Click on "Log In"button in the top right corner of the site.<br>
>3.Submit username(or email) and password to fields in log in form.<br>
>4.Click "Log In." 

###  Fields:
#### _username_
User should submit his username that was created after sign up.
#### _email_
If user does not remember the username, email may be used for authorization.
#### _password_
User should fill out with password that was created in pair with username. If user does not remember the password, he can reset it by email.

* ## RESET PASSWORD

| Description    | Who can      |                           
|---------|-----------|
| the action of invalidating the current password for an account on a website, requiring the user to enter and verify a new password.      | <p>_Status_:User, Lawyer</p>      |

### _ALgorithm_:
>1.Be registered.<br>
>2.Open Log In form.<br>
>3.Click on "Lost Password" button.<br>
>4.Confirm email.<br>
>5.Create new password.


* ## CHANGE PASSWORD

| Description    | Who can      | 
|---------|-----------|
| the process of removing existing password and setting new instead.      | <p>_Status_:User, Lawyer</p>      | 

### _ALgorithm_:
>1.Be registered.<br>
>2.Visit the Profile Page.<br>
>3.Click on "Change Password" button.<br>
>4.Confirm old.<br>
>5.Set new password.

* ## DELETE ACCOUNT

| Description    | Who can      | After                          |
|---------|-----------|--------------------------------------|
| the action of removing existing account from the site with the inability to restore it.      | <p>_Status_:User, Lawyer</p>      |  <p>_Status_:Guest</p> |

### _ALgorithm_:
>1.Be registered.<br>
>2.Visit the Profile Page.<br>
>3.Click on "Delete Account"button.<br>
>4.Confirm action.<br>


***

# 2.NAVIGATION ON THE SITE

## Website structure

### Pages: 
#### Main *
#### News *
#### Questions
#### Lawyers
#### Users *

* ## VISIT THE MAIN PAGE
| Description    | Who can      |                          
|---------|-----------|
| The main(or home) page is used to facilitate navigation to other pages on the site by providing links to prioritized and recent articles and pages.       | <p>_Status_:Guest, User, Lawyer</p>      |  


* ## VISIT THE NEWS PAGE 
| Description    | Who can      |                          
|---------|-----------|
| The news page is about last updates.     | <p>_Status_:Guest, User, Lawyer</p>      | 


* ## VISIT THE 'ABOUT US" PAGE

| Description    | Who can      |                          
|---------|-----------|
| Brief description about company.      | <p>_Status_:Guest, User, Lawyer</p>      | 

***


* ## SEE THE CATEGORIES OF QUESTIONS

```  GET ``` ``` /questions ```


| Description    | Who can      |                          
|---------|-----------|
|  structured list of quiestions topics   | <p>_Status_:Guest, User, Lawyer</p>      |
 
### Categories:



# 3.QUIESTIONS AND ANSWERS 



# 4.ACCOUNT 
* ## CREATE/ UPDATE/ DELETE ACCOUNT INFORMATION
| Description    | Who can      |                          
|---------|-----------|
| Change profile information/Customize it     | <p>_Status_:Guest, User, Lawyer</p>      | 

## Account details:

#### _avatar_
Avatar is the graphical representation of the user. User may change it anytime.
#### _password_
#### _full name_
#### _email_


