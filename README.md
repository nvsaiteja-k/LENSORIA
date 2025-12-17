# LENSORIA
Project Title:
Lensoria – Eyewear Shop Management System	
Description:
Lensoria provides a complete eyewear shopping experience for customers who wish to buy lenses or glasses.
It allows users to choose from various lens and glass types, enter their details, and calculate the total bill.
Finally, it displays a thank-you message and confirms the purchase using threads.
Implementations:
List of Packages:
1.	billing – Handles billing, pricing, and payment validation.
2.	glasses – Manages various glass types and details.
3.	lenses – Handles lens selection, lens types, and related logic.
4.	interfaces – Contains interfaces used across the application for modular design.
5.	threads – Includes multithreading operations for final confirmation.
6.	user – Manages user details and custom input validations.
List of Interfaces Used:
•	Selectable – Defines methods for selecting items like lenses or glasses.
List of Classes Used:
•	Main – Entry point; controls program flow and user interaction.
•	BillingManager – Handles billing operations and total cost calculations.
•	NegativePriceException, InvalidPaymentException – Custom exception handling for invalid payments.
•	GlassesManager – Manages available glasses and their details.
•	GlassType, StandardGlass – Enumerations and implementations of glass options.
•	LensManager – Handles lens-related operations and selections.
•	LensType, StandardLens – Enumerations and implementations of lens options.
•	UserInfo – Stores and validates user data.
•	InvalidChoiceException, InvalidInputException – Custom user input validation exceptions.
•	ThankYouThread – A thread class used to display a thank-you message asynchronously.
Thread:
•	ThankYouThread – Displays the final thank-you message after purchase completion.
Collection Framework Used:
•	ArrayList – Used for storing and managing dynamic lists of available glasses and lenses.
Files:
•	Bill.txt or PurchaseReceipt.txt – Stores the final purchase summary and bill details.
Root Directory:
1.	Main.java - Main application entry point
user package (4 files):
2.	UserInfo.java - User information management
3.	InvalidInputException.java - Custom exception for invalid input
4.	InvalidChoiceException.java - Custom exception for invalid choices
interfaces package (1 file):
5.	Selectable.java - Interface for selectable items
lenses package (4 files):
6.	LensType.java - Abstract class for lens types
7.	StandardLens.java - Concrete lens implementation
8.	LensManager.java - Manages lens selection
9.	InvalidLensException.java - Custom exception for lens errors
glasses package (4 files):
10.	GlassType.java - Abstract class for glass types
11.	StandardGlass.java - Concrete glass implementation (final class)
12.	GlassesManager.java - Manages glasses selection
13.	InvalidGlassException.java - Custom exception for glass errors
billing package (3 files):
14.	BillingManager.java - Handles billing, GST, discounts
15.	NegativePriceException.java - Custom exception for negative prices
16.	InvalidPaymentException.java - Custom exception for payment errors
threads package (1 file):
17.	ThankYouThread.java - Thank you thread
Utils package (4 files):
18.	BillNumberGenerator.java – Functional Interface 
19.	DateTimeutil.java – Adding Date and Time
20.	FileHandler.java – saving the file data
21.	TextProcessor.java – collecting the customer and billing information



Project Structure
Packages:
1.	user - User information and input validation
2.	lenses - Lens types, features, and management
3.	glasses - Glasses types, frames, colors, features
4.	billing - Bill generation, GST, discounts, offers
5.	threads - Thank you thread
6.	interfaces - Common behavior interface
 Key Features Implemented:
OOP Concepts:
•	Classes, Objects, Constructors
•	this keyword usage
•	Method overloading (multiple constructors)
•	Inheritance (LensType, GlassType abstract classes)
•	super keyword
•	Method overriding (calculatePrice(), getItemDescription())
•	Abstract classes (LensType, GlassType)
•	final class (StandardGlass)
Interfaces:
•	Selectable interface with selectItem(), calculatePrice(), getItemDescription()
String Handling:
•	String parsing with split()
•	StringBuilder for dynamic string building
•	String formatting with printf()
Exception Handling:
•	Custom exceptions: InvalidInputException, InvalidChoiceException, InvalidLensException, InvalidGlassException, NegativePriceException, InvalidPaymentException
•	try-catch-finally blocks
•	Multiple catch blocks
•	throw and throws usage
Threading:
•	Separate ThankYouThread that displays animated thank you message
•	Thread sleep for animation effects
•	Thread join in main method

Structure to save :
Lensoria/
├── Main.java
│
├── user/
│   ├── UserInfo.java
│   ├── InvalidInputException.java
│   └── InvalidChoiceException.java
│
├── interfaces/
│   └── Selectable.java
│
├── lenses/
│   ├── LensType.java
│   ├── StandardLens.java
│   ├── LensManager.java
│   └── InvalidLensException.java
│
├── glasses/
│   ├── GlassType.java
│   ├── StandardGlass.java
│   ├── GlassesManager.java
│   └── InvalidGlassException.java
│
├── billing/
│   ├── BillingManager.java
│   ├── NegativePriceException.java
│   └── InvalidPaymentException.java
│
├── threads/
│   └── ThankYouThread.java
│
├── utils/  (NEW PACKAGE)
│   ├── BillNumberGenerator.java (Lambda Interface)
│   ├── DateTimeUtil.java (Lambda for Date/Time)
│   ├── TextProcessor.java (StringBuffer&StringTokenizer)
│   └── FileHandler.java (File Handling)
│
└── bills/  (NEW DIRECTORY - Auto-created for bill storage)
    ├── Bill_08_10_2025.txt
    ├── Bill_09_10_2025.txt
    └── ...
