| Use Case Name | Registration |
| --- | --- |
| Initiating Actor | User |
| Triggering Event | User desires to create an account on the platform |
| Preconditions | -The user must have access to an internet connection  <br/> -The user must have access to the platform |
| Postconditions | -The user&#39;s details will be stores in the database <br/>-The user will be able to login with these credentials. |

Brief Description

The user is prompted to create an account on the platform. They enter their details, it gets validated and the registration is successful

Basic Flow

1. User enters details into registration fields
2. The system validates and verifies the details
3. The system creates an account for the user
4. The user is able to login with these credentials

Exceptions:

1. The user enters invalid information
2. The user already has an account
3. The system is offline

Use Case Diagram:

![use-case diagram(Registration)](https://user-images.githubusercontent.com/70220746/117577250-554e5e80-b0e9-11eb-845e-6690f1e98a26.png)

***


| Use Case Name | Login |
| --- | --- |
| Initiating Actor | User |
| Triggering Event | User desires to log into platform |
| Preconditions | -The user must have access to an internet connection<br/>-The user must have access to the platform |
| Postconditions | -The user&#39;s will be redirected to the landing page<br/>-The user will be able to use the platforms services |

Brief Description

The user is prompted to enter their login credentials on the platform. They enter their details, it gets validated and the login is successful

Basic Flow

1. User enters details into login fields
2. The system validates and verifies the credentials
3. The user is redirected to the landing page

Exceptions:

1. The user enters invalid credentials
2. The system is offline

Use Case Diagram:

![use-case diagram(Login)](https://user-images.githubusercontent.com/70220746/117576940-0227dc00-b0e8-11eb-878d-99d6a785860e.png)


***

<table>
  <tr>
   <td><strong>Use Case Name</strong>
   </td>
   <td><strong>Landing Page</strong>
   </td>
  </tr>
  <tr>
   <td>Initiating Actor
   </td>
   <td>User
   </td>
  </tr>
  <tr>
   <td>Triggering Event
   </td>
   <td>User desires to use the services provided on the platform 
   </td>
  </tr>
  <tr>
   <td>Preconditions
   </td>
   <td>-The user must have access to an internet connection
<p>
-The user must have access to the platform
<p>
-The user must be logged in with their credentials 
   </td>
  </tr>
  <tr>
   <td>Postconditions
   </td>
   <td>-The user will be able to interact with the landing page i.e select a model, find out information about the platform, etc.
   </td>
  </tr>
</table>


Brief Description

The user is redirected to the landing page after successfully logging in. The user is able to browse and interact with the options available, such as viewing the models they would like to use, finding out more information, reading more about the application and finding out about the team that's developing the platform, etc. The user can select the options available and the user will be redirected to the relevant page.

Basic Flow



1. Browse options
2. Select options

Exceptions:



1. The user is not logged in
2. The system is offline

Use-Case Diagram:




![use-case diagram(landing page)(2)](https://user-images.githubusercontent.com/70220746/117576029-88422380-b0e4-11eb-8360-e6c5f7267417.png)
