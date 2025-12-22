# CS-360

Josef Zoucha

Briefly summarize the requirements and goals of the app you developed. What user needs was this app designed to address?
What screens and features were necessary to support user needs and produce a user-centered UI for the app? How did your UI designs keep users in mind? Why were your designs successful?
How did you approach the process of coding your app? What techniques or strategies did you use? How could those techniques or strategies be applied in the future?
How did you test to ensure your code was functional? Why is this process important, and what did it reveal?
Consider the full app design and development process from initial planning to finalization. Where did you have to innovate to overcome a challenge?
In what specific component of your mobile app were you particularly successful in demonstrating your knowledge, skills, and experience?


For this project, I developed an Inventory Management Mobile App designed to help users efficiently track inventory, manage quantities, and receive optional SMS notifications when stock is low. The app addresses the needs of individuals and small business owners who want a simple, organized way to monitor items and stay informed of low inventory.

The app includes a login screen, an inventory grid for viewing items, and features to add, update, or delete inventory entries. Optional SMS notifications provide alerts for low-stock items. The UI was built with the user in mind: clear input fields, intuitive buttons, and logical layouts make it easy to complete tasks quickly and efficiently. These design choices resulted in an interface that is accessible, visually clear, and easy to navigate.

In developing the app, I implemented a DatabaseHelper class for SQLite management, an InventoryActivity for CRUD operations, and a RecyclerView to dynamically display inventory items. I followed best practices such as modular coding, input validation, and frequent testing using the Android Emulator. Testing was critical for verifying database operations, ensuring real-time UI updates, and confirming correct SMS permission handling. This process also revealed minor bugs and helped improve overall app reliability.

One challenge I faced was keeping the database updates synchronized with the UI. I solved this through careful event handling and adapter updates. I am particularly proud of the inventory grid, which highlights my abilities in database management, dynamic UI design, and user-centered development. Overall, this project strengthened my mobile app development skills, reinforced the importance of usability and testing, and demonstrated my ability to deliver a functional, user-focused application.
