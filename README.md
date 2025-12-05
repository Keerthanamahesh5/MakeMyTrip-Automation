Travel Site Automation Project

This repository captures a set of real‑world scenarios on travel sites (like [Makemytrip](https://www.makemytrip.com)) and shows how Selenium WebDriver can be used to handle dropdowns, date pickers from calendar, forms, navigation, data extraction in a clean and robust way.

---

## 🎯 What This Project Does

1. **Cab Booking (Delhi → Manali)**
   - Automates booking a one‑way outstation cab.  
   - Date & time: Choose it from the input MS excel file  
   - Car type: **SUV**.  
   - Script extracts all available fares and displays the **lowest charge**.

2. **Gift Card Validation**  
   - Navigates to **Gift Cards**.  
   - Fills in card details.  
   - Enters an **invalid email** deliberately.  
   - Captures and displays the **error message** shown by the site.

3. **Hotel Booking – Adult Count Extraction**  
   - Opens the **Guests & Rooms** dropdown on the hotel booking page.  
   - Extracts all numbers for **Adult persons**.  
   - Stores them and prints them out.

---

## 🛠️ Key Automation Scope 
- Filling forms and capturing warning messages  
- Scrolling through long web pages  
- Extracting dropdown items into collections  
- Navigating menus and returning to the home page  
- Robust exception handling and explicit waits for reliability
- Read data from an excel file

---

## ⚙️ Tech Stack
- **Language**: Java  
- **Automation Tool**: Selenium WebDriver  
- **Frameworks**: Hybrid Driven Framework, TestNG
- **Reporting and Utilities**: Allure Reports, Apache POI
- **Build Tool**: Maven  
- **Version Control**: GitHub  
