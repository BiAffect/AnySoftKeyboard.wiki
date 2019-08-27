When the user first lunch the app, the user needs to agree with the policy in order to move to the next step.

<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/consent%20page.png" height="333" width="162" ></a>

After the user agrees with the policy, the system will guide the user to the login page.

<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/login%20page.png" height="333" width="162" ></a>

In this wiki, I will illustrate the logic and the code structure of the login system.
First, I will illustrate the design logic, the logic will be illustrated by two parts: front-end and back-end.

Front-end:
Both the email and password textfield on the login page should not be empty. If one of the textfield is empty, when the user press the button ”Next”, the application toss the message "Email should not be empty" or “ Password should not be empty”, rather than jump to keyboard setting page. On the other hand, the input of email should fit the validated email pattern, if the input is not validated, then the application tosses the message “Not a valid email address”.  
The valid email address should have 4 parts, including local part, @ symbol, domain name, and top-level domain. Take “abc@gmail.com” as an example:
* Local part: abc
* @ symbol: @
* domain name: gmail
* top-level domain: com

Also, there are some limits for each part of the email:
Local part only allows the following character:
* uppercase and lowercase Latin letters A to Z and a to z;
* digits 0 to 9;
* printable characters !#$%&'*+-/=?^_`{|}~; 
* dot ., provided that it is not the first or last character, and shouldn’t be consecutive
* Isn’t longer than 64 characters
* Domain (including top-level domain) only can accept:
* uppercase and lowercase Latin letters A to Z and a to z
* digits 0 to 9;
* hyphen -, provided that it is not the first or last character.


Back-end:
After the format validation of the front-end, the system will use the Sage SDK to validate the user account and the password. Once the user clicks "next" button, the backend will send the information to Sage and get a validation message. According to these messages, there will be three ways of error handling.
1. Successful login: There is a match for the combination of the user's email address and the password, in this situation, the system logs the user in and guides the user to the setting page.

<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/successfully%20logined.png" height="333" width="162" ></a>

2. Internet error, in this situation, the system will remind the user to check with the internet.

<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/internet%20error.png" height="333" width="162" ></a>

3. Incorrect/Unregistered email or incorrect password. This situation includes two possibilities: 1 non-existing account, 2 existing account but the wrong password. To protect the privacy of the user, this will be handled as one situation. For example, if a friend of the user knows the personal, work, and University emails of the user, this person can try all 3 and see which one is the right email, and then try and brute force the password. However, if the system doesn't reveal the correct/incorrect username, then that person has to brute force passwords for all 3 emails. 

<a href="url"><img src="https://github.com/BiAffect/AnySoftKeyboard/blob/Development/wiki%20image/Incorrect:Unregistered%20email%20or%20incorrect%20password.png" height="333" width="162" ></a>

4. Unknown error, this situation is designed for unknown errors.