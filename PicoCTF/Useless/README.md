
# picoCTF - Useless

## 📌 Challenge Information

| Detail | Description |
|---|---|
| Platform | picoCTF |
| Challenge | Useless |
| Category | General Skills |
| Tools Used | SSH, Linux Commands, Man Pages |
| Difficulty | Easy |

## 🎯 Objective

The objective of this challenge was to connect to a remote Linux machine, inspect the provided file, understand its purpose, and retrieve the hidden flag using Linux manual pages.

## 1. Initial Connection

I started by connecting to the remote machine using SSH with the hostname, username, and port provided by picoCTF.

**Command:**

```bash
ssh -p <PORT> picoplayer@saturn.picoctf.net
```

After successfully establishing the connection, I accessed the remote Linux environment and explored the available files.

**Screenshot - Initial Connection**

![Initial Connection](images/initial-connection.png)

## 2. Inspecting the Useless File

After connecting to the machine, I located the file named `useless`.

I used the `cat` command to view its contents.

**Command:**

```bash
cat useless
```

The output provided a hint suggesting that I should check the manual page associated with the file.

This indicated that the solution involved exploring Linux manual documentation.

**Screenshot - File Contents**

![File View](images/file-view.png)

## 3. Retrieving the Flag Using the Manual Page

Based on the hint, I used the Linux `man` command to open the manual page for `useless`.

**Command:**

```bash
man useless
```

The manual page contained additional information about the command, including the hidden flag.

After examining its contents, I successfully retrieved the flag.

**Screenshot - Manual Page and Flag**

![Manual Page and Flag](images/man-useless.png)

**Flag:**

```text
picoCTF{...}
```


## 4. Key Takeaways

Through this challenge, I gained practical experience with:

- **SSH:** Connecting to and interacting with remote Linux machines.
- **Linux File Operations:** Exploring and inspecting files using basic Linux commands.
- **cat Command:** Displaying the contents of files to identify useful information.
- **Manual Pages:** Using the `man` command to access documentation for Linux commands and utilities.
- **Linux Documentation:** Understanding how manual pages can contain useful hints and information.
- **Command-Line Exploration:** Investigating unfamiliar files and commands to identify the correct approach to solving a challenge.


## 5. Conclusion

The Useless challenge helped me understand the importance of exploring files and using Linux documentation when working in an unfamiliar environment.

The key to solving this challenge was recognizing the hint inside the file and using the `man` command to access its manual page and retrieve the flag.

This challenge strengthened my understanding of basic Linux commands, SSH connections, and manual pages.

---

**Platform:** picoCTF | **Challenge:** Useless | **Category:** General Skills
