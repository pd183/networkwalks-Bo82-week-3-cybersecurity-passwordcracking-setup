# networkwalks-Bo82-week-3-cybersecurity-passwordcracking-setup
# 🔐 NetworkWalks Week 3 – Password Cracking Lab

> **Cybersecurity & Ethical Hacking Internship | Week 3**

This repository contains my **Week 3 practical work** completed during my **Cybersecurity & Ethical Hacking internship at NetworkWalks**, under the guidance of **Waqas Karim, CCIE**.

The week's activities focused on understanding **password security, password hashing, password recovery, and the practical use of password-cracking tools** in a controlled laboratory environment.

---

## 📌 Week 3 Overview

During Week 3, I completed two practical modules:

### Module 1 – Password Cracking with John the Ripper

The first module focused on using **John the Ripper (JTR)** and **Johnny GUI** to recover the password of a protected PDF provided for the lab.

The workflow included:

1. Setting up John the Ripper / Johnny.
2. Obtaining the hash of the protected PDF.
3. Saving the extracted hash in a text file.
4. Loading the hash into Johnny.
5. Starting the password-recovery process.
6. Using the recovered password to verify access to the lab PDF.

John the Ripper is described in the task as a password-cracking tool used by security professionals to test password strength and work with different types of password hashes and protected files.

---

## 🛠️ Module 1 – John the Ripper

### Tools Used

* **John the Ripper**
* **Johnny GUI**
* Windows PC
* Protected PDF
* Text editor for storing the extracted hash

### Methodology

```text
Protected PDF
     ↓
Extract PDF Hash
     ↓
Save Hash in Text File
     ↓
Load Hash into Johnny
     ↓
Start Password-Recovery Process
     ↓
Recover Password
     ↓
Verify PDF Access
```

The lab instructions specifically use a hash file named `hash1.txt`, which is loaded into Johnny before starting the attack.

### Learning Outcome

Through this exercise, I gained practical exposure to:

* Password hashing concepts
* Hash extraction
* John the Ripper
* Johnny GUI
* Password-recovery workflows
* Password complexity and cracking time
* The importance of strong passwords

---

# 🌐 Module 2 – Password Cracking with NetworkWalks Tools

The second module introduced the **NetworkWalks Hash Calculator** and **NetworkWalks Password Cracker**.

The task involved recovering the password of the provided protected PDF using NetworkWalks' browser-based tools.

### Tools Used

* NetworkWalks Hash Calculator
* NetworkWalks Password Cracker
* Web Browser
* Protected PDF

### Methodology

```text
Protected PDF
     ↓
NetworkWalks Hash Calculator
     ↓
Extract PDF Hash
     ↓
Copy Complete Hash
     ↓
NetworkWalks Password Cracker
     ↓
Start Password-Recovery Process
     ↓
Recover Password
     ↓
Verify PDF
```

The task instructions explain that the Hash Calculator extracts a hash beginning with `$pdf$`, which is then supplied to the Password Cracker.

---

## 🔎 Hashing vs Encryption

One important concept covered during the task was the difference between **hashing and encryption**.

| Hashing                                                | Encryption                                        |
| ------------------------------------------------------ | ------------------------------------------------- |
| One-way process                                        | Two-way process                                   |
| Produces a hash/message digest                         | Produces encrypted data                           |
| Designed to represent data in a transformed form       | Designed to protect data from unauthorized access |
| Original value is not directly recovered from the hash | Data can be decrypted using the proper key        |

The NetworkWalks material specifically explains hashing as a one-way function and encryption as a two-way function.

---

# 📸 Screenshots

Screenshots from the practical implementation can be added below.

### Module 1 – John the Ripper

**1. John the Ripper / Johnny Setup**

<img width="1600" height="843" alt="image" src="https://github.com/user-attachments/assets/2c754dbe-4b3f-4ef7-9c2f-8427a812b617" />


**2. PDF Hash Extraction**
<img width="1600" height="805" alt="image" src="https://github.com/user-attachments/assets/ba70e6fa-110f-4f31-a3f7-ba16b75c0e9a" />


**3. Hash File**

<img width="1600" height="761" alt="image" src="https://github.com/user-attachments/assets/caae93eb-80c4-49ad-93d3-6f89ae836017" />



**4. Johnny Password-Recovery Process**

<img width="1600" height="848" alt="image" src="https://github.com/user-attachments/assets/23c0882a-32e5-471c-b4ab-eeb41b07e449" />


**5. Lab PDF Verification**

<img width="1287" height="841" alt="image" src="https://github.com/user-attachments/assets/b4fc9c2b-94a9-4e07-bba1-8e74301b34cd" />
<img width="1292" height="878" alt="image" src="https://github.com/user-attachments/assets/896fe9c5-6735-4fc6-8c9f-1d7caf24e3d5" />

---

### Module 2 – NetworkWalks Tools

**1. NetworkWalks Hash Calculator**
<img width="1600" height="802" alt="image" src="https://github.com/user-attachments/assets/7af798ed-c066-4101-af74-1bceb1ffad09" />

**2. Password-Recovery Result**

<img width="1600" height="809" alt="image" src="https://github.com/user-attachments/assets/06cf99ee-d8a1-4f93-a339-75b50a08f0ca" />


**3. PDF Verification**

*A<img width="1287" height="841" alt="image" src="https://github.com/user-attachments/assets/8a8ead18-88df-4eef-9ac1-0542511c7ac9" />


---

# 🧠 Key Learning Outcomes

By completing these practical exercises, I strengthened my understanding of:

* 🔐 Password security
* 🔑 Password hashing
* 🧩 Hash extraction
* 🛠️ John the Ripper
* 🖥️ Johnny GUI
* 🌐 Browser-based security tools
* 🔍 Password-recovery techniques
* 📄 PDF password protection
* ⏱️ Relationship between password complexity and cracking time
* 🛡️ The importance of strong passwords

The lab also demonstrated why short or commonly used passwords can present security risks.

---

# 💡 Key Takeaway

The most important takeaway from this week's practical work was that **password security is not only about creating a password—it is about understanding how attackers can test password strength and how defenders can reduce that risk.**

Hands-on exercises with tools such as John the Ripper helped me connect theoretical cybersecurity concepts with an actual security-testing workflow.

---

# ⚖️ Ethical Use & Disclaimer

This repository documents work completed as part of a **controlled cybersecurity and ethical-hacking internship laboratory exercise**.

The techniques demonstrated here were performed against the **provided lab file/environment for educational and security-testing purposes**.

> ⚠️ Password-cracking techniques should only be used on systems, files, accounts, or data for which you have explicit authorization.

No unauthorized systems or accounts were targeted as part of this exercise.

---

# 👨‍💻 Internship Details

**Internship:** Cybersecurity & Ethical Hacking Internship
**Organization:** NetworkWalks
**Week:** 3
**Focus:** Password Security & Password Cracking
**Mentor/Instructor:** Waqas Karim, CCIE

---

# 📚 References

* NetworkWalks – Password Cracking with JTR lab material
* NetworkWalks – Password Cracking with NetworkWalks Tools lab material
* John the Ripper documentation/reference as provided in the internship task

---

# 🚀 What's Next?

Continuing to build practical cybersecurity skills through hands-on labs, security tools, and ethical hacking exercises.

**Learning → Practicing → Understanding → Improving 🔐**

---

### ⭐ If you find this repository useful, feel free to star it!
