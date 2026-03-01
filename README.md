PassME - a password manager created by Sayantan Bhattacharya

Youtube Video Link : https://youtu.be/X2SUDquMxqc

Introduction :
I made this repository cs50-final containing the code for my CS50x 2025 final project "PassME" which is a password manager.
It’s a web application built around Flask’s framework and some software development/web programming languages covered by the course, such as Python, JavaScript, SQL, HTML and CSS. The application is designed for storing passwords.

The main central application of this interface includes a password vault where the user can store, retrieve, upload and delete their credentials from other sites or apps, which encompass domains, usernames, and passwords.

File Content in cs50 final :

1) Templates :
   a) index.html - contains code about the index
   b) layout.html - contains code about the layout
   c) login.html - contains code about the login interface
   d) register.html - contains code about the registering interface
   e) and other html for password management indexing

2) app.py - contains the entirity of the code including the logic , backend and implementation of the password manager i made.

3) Other root files include helpers.py and security.py which include code for the flask integration using SQLlite3

How is the encryption handled in this interface ??

When handling passwords, storing them directly in the database is not recommended. Instead, it's important to hash passwords using a strong hashing function. This process makes it nearly impossible to retrieve a password without knowing the actual password.

Passwords entered by the user during application registration are hashed with the Argon21 algorithm through a CFFI library.

For user credentials like domains, usernames, and passwords for other sites or applications, an encryption method is used to keep them safe in the database. The Fernet module from the cryptography library provides the encryption algorithm.

It uses symmetric encryption that needs a passphrase and a random salt to create a key. This key encrypts data and can only be decrypted with the same key. The uniqueness of the key is closely related to the salt. Therefore, it is crucial to never reuse a salt for generating other keys. This step is vital for maintaining the security and integrity of the encryption process.

However, this method requires storing the salt used during the key generation. This ensures the server can create the same key, allowing users consistent access to their data each time they log in.

To avoid reusing the salt and the same encryption key, a new key is generated each time a user logs in. The server does this by decrypting all of the user’s data with the old key during the login, creating a new key with a freshly generated salt, and then encrypting it with the new key. This improves the security of the process but makes the salt vulnerable if there's a database leak.

To prevent this, the salt is encrypted with the SERVER_KEY using the same method.

How is the Backend handled ?

--app.py

This file contains most of the server logic. The first lines of code (1-25) include the usual import statements, some server settings, the definition of the server Fernet key, which is a binary string used for encryption, and a function for closing the database connection when the application context is popped.

The next lines of code refer to different routes of the application:

- register
- login
- index
- import_file
- change_password
- change_master_password
- delete_account
- logout

The route names are straightforward, and some of them share similar code patterns. Instead of explaining each route in detail, I will describe the common patterns they follow and highlight any specific features.

User input validation

User input and behavior should never be trusted. This code pattern appears in all routes (except logout) and is meant to protect the system from harmful user inputs, particularly SQL injection attacks and incorrect or incomplete entry in HTML forms. This is done by using placeholders in SQL queries and implementing validation on the server side.

The SQL queries are handled by a function called query_db, which allows for the use of placeholders. You can find the implementation details on Flask’s website.

For the HTML forms, every route accessed via POST starts with a series of “if statements” that check if the forms have been submitted and if the values provided are valid. A specific validation at the register route is performed by a function called valid_password. A password and master password are considered valid by this function only if they contain at least twelve characters, one uppercase letter, one lowercase letter, one number, and one special character.

Another specific validation occurs at the import_file route. Here, the system must confirm whether the file selected by the user is in the correct format (only CSV files are allowed). The function allowed_extension manages this, and further implementation details can be found on Flask’s website.

User feedback

While server-side validation is critical for system integrity, offering users feedback when they make a mistake or when an error happens is equally important for a good user experience.

User feedback is handled using the native Flask functions flash and get_flashed_messages.

--security.py

This file holds all the functions related to security. It keeps them separate from the main file for better organization. These functions are simple, and their main purposes are explained above. For more details, refer to the Argon2 CFFI Library and cryptography.

Here’s the list:

    generate_hash
    check_password
    check_rehash
    derive_key
    encrypt
    decrypt

How is the frontend handled ?

The frontend is handled using this folder templates containing a bunch of HTML files like login.html and register.html for logging in and registering user data and inputs using the algorithm devised in the backend.



Future Enhancements:

1)There’s plenty of room to improve and expand PassMe. Here are some ideas I’m considering:
2)Adding two-factor authentication for extra login security.
3)Letting users categorize or tag credentials.
4)Adding an “undo” option for recently deleted entries.
5)Enabling secure import and export of credentials.
6)Adding a dark mode toggle for accessibility.

How to use this password manager:

1)Clone the repository to your computer.
2)Make sure Python and Flask are installed.
3)Navigate to the project folder and run flask run.
4)Open a browser and go to http://localhost:5000 or whatever the default gateway it assigns using flask run.


Conclusion:

CS50 - what a ride it was - this course literally broke me for how hard it was . Now that i have finally done it. I can tell , i can conquer it all. I'm really optimistic about my future. Morever i can probably get a entry level job or internship lol. I'm so glad im finally done with this though lol . Couldn't take it anymore.

Thanks again David J malan.

This is me Sayantan Bhattacharya, signing out.
