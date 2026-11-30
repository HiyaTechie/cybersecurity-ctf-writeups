
# picoCTF - NO FA

## 📌 Challenge Information

| Detail | Description |
|---|---|
| Platform | picoCTF |
| Challenge | NO FA |
| Category | Web Exploitation |
| Tools Used | Browser Developer Tools, CrackStation, Flask-Unsign |
| Difficulty | Easy |

## 🎯 Objective

The objective of this challenge was to investigate the web application's authentication mechanism, identify administrator credentials, analyze session cookies, retrieve the OTP, and ultimately gain access to the flag.

## 1. Inspecting the Database

I started by exploring the database information available in the challenge.

While inspecting the database, I found stored user information, including the administrator's username and password hash.

This provided the credentials needed for the next step.

**Screenshot - Database View**

![Database View](db-view.png)

## 2. Decoding the Password

After obtaining the administrator's password hash, I inspected the application code to understand how the password was stored.

From the code, I identified that the password was hashed using **SHA-256**.

Since SHA-256 is a one-way hashing algorithm, I used **CrackStation** to look up the hash and recover the original password.

After submitting the hash to CrackStation, I successfully obtained the administrator's password.

**Screenshot - Password Decoding**

![Password Decoding](password-decoding.png)

## 3. Logging In as Administrator

After obtaining the administrator's username and password, I navigated to the login page and entered the recovered credentials.

The login was successful, allowing me to access the application as the administrator.

**Screenshot - Admin Login**

![Admin Login](login.png)

## 4. Inspecting Session Cookies

After logging in, I inspected the browser's cookies using the browser's Developer Tools.

I located the session cookie associated with the application and copied its value for further analysis.

Since the application used Flask, the session cookie could be investigated using Flask-Unsign.

**Screenshot - Session Cookie**

![Get Cookies](get-cookies.png)

## 5. Retrieving the OTP Using Flask-Unsign

I used **Flask-Unsign** to analyze the Flask session cookie and retrieve the OTP information.

Flask-Unsign is a tool used to decode, sign, and manage Flask session cookies.

I used the extracted cookie for further inspection.

**Command:**

```bash
flask-unsign --decode --cookie '<SESSION_COOKIE>'
```

The decoded session information helped me obtain the OTP required to proceed with the authentication process.

**Screenshot - OTP Retrieval**

![OTP Retrieval](get-otp.png)

## 6. Retrieving the Flag

After obtaining the required OTP, I proceeded with the remaining authentication step.

This successfully granted access to the protected section of the application, where I retrieved the flag.

**Screenshot - Flag**

![Flag](flag.png)

**Flag:**

```text
picoCTF{...}
```

## 7. Key Takeaways

Through this challenge, I gained practical experience with:

- **Database Enumeration:** Inspecting database information to identify stored credentials.
- **Password Hash Cracking:** Using CrackStation to recover passwords from known hashes.
- **Authentication:** Understanding how administrator credentials are used to access protected applications.
- **Session Cookies:** Inspecting browser cookies and understanding their role in web authentication.
- **Flask-Unsign:** Decoding and analyzing Flask session cookies.
- **OTP Authentication:** Understanding how OTP verification adds an additional authentication step.
- **Web Exploitation:** Investigating authentication mechanisms to identify potential security weaknesses.

## 8. Security Recommendations

Authentication-related vulnerabilities can be reduced by:

- Storing passwords using strong, salted password hashing algorithms.
- Using secure session management practices.
- Protecting Flask applications with strong secret keys.
- Enforcing proper server-side OTP verification.
- Avoiding sensitive information in client-side session data.
- Implementing rate limiting and account lockout mechanisms where appropriate.

## 9. Conclusion

The NO FA challenge helped me understand how different authentication components work together in a web application.

By inspecting database information, recovering the administrator's password, analyzing Flask session cookies, and retrieving the OTP, I was able to access the protected application and retrieve the flag.

This challenge strengthened my understanding of password security, session management, Flask cookies, and web authentication vulnerabilities.

---

**Platform:** picoCTF | **Challenge:** NO FA | **Category:** Web Exploitation
