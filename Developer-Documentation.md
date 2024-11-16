# Valley View Daycare Website MVP Documentation

## Developer Documentation

The Developer Documentation provides essential information for developers working on the Valley View Daycare website. It includes details about the technology stack (HTML, CSS, JavaScript, PHP) and the database structure, which has two tables for event registrations and events. This section serves as a guide for installation, code organization, and contribution guidelines.

### Key Features:
- Information on daycare programs (Infants, Toddlers, Preschool, After-School).
- Event registration for program’s special events.
- Downloadable forms for enrollment and other daycare resources.
- Responsive design for both desktop and mobile use.
- Accessibility and usability considerations, tested with real users.

### Code Structure:
The project is organized into separate directories for HTML files, stylesheets, PHP, and assets like images and PDF files for forms.


### File Structure:

```
/vvdc
│
├── index.html                # Home page
├── about.html                # About Us page
├── programs.html             # Programs page
├── resources.html            # Parent Resources page
├── contact.html              # Contact page
│
├── css/
│   └── styles.css            # Main CSS file for styling
│
├
│   └── infants-form.php    # Main backend database conn
│
└── images/                   # All images files
└── pdf                   # enrollement form
└── pdf                   # Doctor authorization form
└── pdf                   # emergency evacuation form
└── pdf                   # allergy form

```
#### File Breakdown:
- **index.html**: Landing page with an introduction to the daycare, a call-to-action, and navigation to key areas of the site.
- **about.html**: Provides information about the daycare's mission, staff, and values.
- **programs.html**: Details each program offered by the daycare (Infants, Toddlers, Preschool, After-School), along with an event registration form for special activities.
- **resources.html**: Contains downloadable resources such as enrollment forms, FAQs.
- **contact.html**: Includes a contact form to get feedback and communication with parents.
- **css/styles.css**: Manages the site’s styling, including layout, color scheme, typography, and responsive design elements.
- **infants-form.php**: Backend functionality for database connection.
- **images/**: All images used in the website.
- **pdf/**: All forms that are downloadable from the Parent Resources page.

### Technology Stack:

#### Frontend:
- **HTML5**: For structuring the content of the web pages.
- **CSS3**: For styling the layout, including responsive design techniques like media queries, bootstrap library is used for designing.
- **JavaScript**: For adding interactivity, form validation, and handling the functionality of the carousel and FAQs.

#### Backend:
- **PHP**: For handling event registration forms. The backend is minimal and focuses on form submissions.

### Installation and Setup Instructions

#### Prerequisites:
- A code editor (e.g., Visual Studio Code, Sublime Text).
- A local server setup such as XAMPP, WAMP, for form submissions.

#### Database Design

##### Event Registrations Table:
This table records every parent's registration for specific daycare events. It stores key information such as:
- Parent name and email for identifying the registrant.
- Event ID, which links each registration to a specific event in the events table.

##### Event List Table:
This table manages all the events hosted by the daycare. It contains:
- Event details, including the name, date, and description of the event.
- Capacity limit, which specifies the maximum number of parents who can register for the event.
- Registered count, which dynamically tracks how many parents have already signed up for each event.

#### Local Setup:
1. **Download the Repository from GitHub**:
    - Go to the repository on GitHub: Valley View Daycare Repository.
    - Click on the green Code button.
    - Select **Download ZIP**.
    - Extract the downloaded ZIP file to your desired location on your computer.

2. **Navigate to the Project Directory**:
    - Open the folder where you extracted the files (the `vvdc` folder).

3. **Open the Website in Your Browser**:
    - Locate the `index.html` file in the `vvdc` folder.
    - Double-click on the `index.html` file to open it in your web browser.

4. **Setting Up PHP (if your project uses PHP)**:
    - Install **XAMPP** or **WAMP**: Download and install one of these tools to run a local server.
    - Place Your Project Files: Move the entire `vvdc` folder into the `htdocs` directory (for XAMPP) or the equivalent folder for WAMP.
    - Start the Local Server: Open the XAMPP or WAMP control panel and start the Apache server.
    - Access the Project in Your Browser: Open your web browser and type the following in the address bar:
      ```text
      http://localhost/vvdc/index.html
      ```

#### Using Visual Studio Code:
1. **Install Visual Studio Code**: If you haven't already, download and install Visual Studio Code from the official website.
2. **Open Visual Studio Code**:
    - Launch Visual Studio Code on your computer.
3. **Open Your Project**:
    - Click on File in the top menu.
    - Select **Open Folder....**
    - Navigate to the directory where you extracted the project (the `vvdc` folder) and select it.
    - Click **Select Folder** (or Open on Mac).
4. **Install Extensions (optional)**:
    - You may want to install useful extensions like **Live Server**, which allows you to run a local server directly from Visual Studio Code for easier development.
5. **Start Coding**:
    - You can now edit your HTML, CSS, and JavaScript files directly in Visual Studio Code.
    - To view your changes live, if you have the **Live Server** extension, right-click on `index.html` and select **Open with Live Server**.

#### Setup Database:
1. **Create the Database**:
    To set up the database, execute the following SQL commands to create a new database named 'daycare' and select it for use:
    ```sql
    CREATE DATABASE daycare;
    USE daycare;
    ```

2. **Create the registrationsform Table**:
    The `registrationsform` table stores information about parents registering their children for events. The table structure is as follows:
    ```sql
    CREATE TABLE IF NOT EXISTS registrationsform (
        id INT AUTO_INCREMENT PRIMARY KEY,
        parent_name VARCHAR(255),
        email VARCHAR(255),
        phone VARCHAR(20),
        child_name VARCHAR(255),
        child_age INT,
        event VARCHAR(255)
    );
    ```

3. **Create the limits_event Table**:
    The `limits_event` table manages event registration limits. Its structure is as follows:
    ```sql
    CREATE TABLE IF NOT EXISTS limits_event (
        event_name VARCHAR(255) PRIMARY KEY,
        max_limit INT DEFAULT 5,
        current_registrations INT DEFAULT 0
    );
    ```

4. **Insert Default Events**:
    To populate the `limits_event` table with default events, execute the following SQL command:
    ```sql
    INSERT INTO limits_event (event_name, max_limit, current_registrations) VALUES
    ('Sensory Play Day', 5, 0),
    ('Baby Music & Movement', 5, 0),
    ('Storytime & Tummy Time', 5, 0),
    ('Messy Art Day', 5, 0),
    ('Nature Walk & Discovery', 5, 0),
    ('Music & Dance Party', 5, 0),
    ('STEM Exploration Day', 5, 0),
    ('Cultural Celebration Week', 5, 0),
    ('Creative Arts Showcase', 5, 0),
    ('Homework & Study Support Hour', 5, 0),
    ('Sports & Fitness Challenge', 5, 0),
    ('Talent Show Night', 5, 0);
    ```

5. **Create a Trigger for Managing Registrations**:
    To automatically update the current number of registrations when a registration is deleted, create an 'AFTER DELETE' trigger:
    ```sql
    DELIMITER //

    CREATE TRIGGER after_registration_delete
    AFTER DELETE ON registrationsform
    FOR EACH ROW
    BEGIN
        UPDATE limits_event
        SET current_registrations = current_registrations - 1
        WHERE event_name = OLD.event;
    END; //

    DELIMITER ;
    ```

### Key Development Processes

#### Frontend Development:
- **Responsiveness**: The website is built using responsive design techniques (media queries) to ensure optimal viewing across devices (desktop, tablet, and mobile).
- **Form Validation**: The event registration form on the Programs page includes client-side validation to ensure required fields are filled before submission. JavaScript is used to check input values, ensuring user data is complete and correctly formatted.
- **Accessibility**: The site follows accessibility guidelines, including proper use of semantic HTML tags, alt text for images, and ARIA labels where needed. Ensuring good color contrast and readability was also a priority.

#### Backend Development:
- **Event Registration**: A minimal backend handles form submissions for events. The backend validates the input (name, email, event selection) and either stores the data or sends a confirmation message to the user.

# Known Issues and Enhancements

### Known Issues:
- **Form Validation**: The current form validation works but could be enhanced to provide more detailed error messages (e.g., "Invalid email format").
- **Mobile UI**: Some buttons on mobile devices are awkwardly positioned and require adjustment to improve usability based on feedback from usability tests.

### Resolved Issues and Enhancements:
- **Form Validation**: Enhanced form validation to provide detailed error messages (e.g., "Invalid email format") and ensure users are alerted to any missing or incorrect information before submission.
- **Mobile UI Improvements**: Adjusted button positions and layout for mobile responsiveness, addressing issues related to awkward button placements reported during usability testing.
- **Event Registration Confirmation**: Implemented a review and confirmation step for the event registration process. Parents now have the opportunity to review their details before submitting their registration, reducing the risk of incorrect registrations and enhancing the user experience.

---

# Testing and Debugging

### Testing Methods:
1. **Cross-Browser Compatibility**: The site has been tested on the following browsers:
   - Google Chrome
   - Mozilla Firefox
   - Safari
   - Microsoft Edge
2. **Responsive Testing**: The layout and functionality have been tested on various screen sizes, including:
   - Desktop (1920x1080)
   - Tablet (768x1024)
   - Mobile (375x667)
3. **Usability Testing**: Users (parents and daycare staff) were involved in testing the site to ensure ease of navigation, accessibility of features, and satisfaction with the user experience.

---

# Usability Testing Approach

As part of ongoing improvements to the Valley View Daycare website, a future usability testing approach will be implemented to ensure the site is user-friendly and meets the needs of parents and guardians. This approach focuses on real users interacting with the website, allowing us to identify areas where the user experience can be enhanced.

### Testing Process:
1. **Creating Test Scripts**: A set of scripted tasks has been designed to mimic common actions parents would take on the site. These tasks include:
   - Navigating to program pages.
   - Registering for an event.
   - Downloading a resource form.
   - Submitting inquiries via the Contact Us form.
2. **User Involvement**: Multiple users selected to participate in the test. Each user follows the steps outlined in the test script and complete the tasks independently.
3. **Screen Recording**: The entire process has been screen-recorded to capture user interactions in real time. The recording allows the identification of:
   - Points where users get stuck or confused.
   - Areas where users experience frustration.
   - Features that may be unclear or difficult to use.
4. **Result Analysis**: After testing, the screen recordings has been carefully analyzed to pinpoint areas where users encountered issues. Based on these insights, the website will be refined, focusing on:
   - Improving navigation.
   - Clarifying user interface elements.
   - Enhancing accessibility and responsiveness.

---




