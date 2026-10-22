# 🕵️‍♂️ TryHackMe: Intro to Digital Forensics Write-up

## 📌 Case Overview: Saving Cat Jato
An investigation was conducted to analyze a ransom note and a suspicious image file left by an attacker who kidnapped the cat named **Jato**. 

---

## 🛠️ Tools Used
* **`pdfinfo`**: Used for gathering structural and metadata information from the PDF file.
* **`exiftool`**: Used for reading, writing, and altering meta information in image files.
* **Google Maps**: Used to resolve geographic coordinates.

---

## 🔍 Investigation Steps & Findings

### Task 1: Analyzing the Ransom Note
* **Command Executed:** `pdfinfo ransom-letter.pdf`
* **Finding:** Extracted the file's metadata which revealed the exact name of the attacker (Author).
* **Attacker's Name:** `Ann Gree Shepherd`

### Task 2: Analyzing the Ransom Image
* **Command Executed:** `exiftool letter-image.jpg`
* **Findings:**
  * **Camera Model:** `Canon EOS R6`
  * **GPS Coordinates Found:** `51 deg 30' 51.90" N, 0 deg 5' 38.73" W`

### Task 3: Pinpointing the Kidnappers' Location
* By inputting the extracted GPS coordinates into Google Maps, the precise street address in London, United Kingdom was discovered.
* **Location Found:** `Milk Street, City of London`

---

## 🎯 Conclusion
The digital forensic investigation successfully identified the criminal entity and tracked down the precise geographic location where cat **Jato** was being held. Case closed! 🟢


