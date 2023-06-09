This is the Wiki of Albi Ceci.

# **_Week 01_**

_[March 27th - April 2nd, 2023]_

Took part in deciding group name, and also deciding the user types and each of their responsibilties.

# **_Week 02_**

_[April 3rd - April 9th, 2023]_

Start working on the front-end of the application. Firstly, decided how we would handle routes, and since we requrie a user to login and a specific user type can’t have access to all of the routes, created a custom secureRoute component which which takes into account the user type and login status. Also create a login page and homepage, without styling, which will be added at a later time. Lastly, decided that for user authentication we would use cookies, namely the session_id cookie, which will be created at the time of login and terminated at the time of logout, and the access_token cookie, which will the the base64 of credentials. Both of these cookies will be used by the authenticateUser function which gets played at every page load, and return the user data, out of which the user type would be most important. If the access_token doesn’t match any of the users on the database, or the session_id has expired or doesn’t exist, the user will be redirected to the login page.

# **_Week 03_**

_[April 10th - April 16th, 2023]_

This week I work on setting up logic for different user roles. I decided we would do this by using another cookie called user, which will contain the user information in JSON format, where the main info would be the user role. I set it up in such a way that this cookie will get updated on every page load that goes through the secure route component. I also finished setting up logic for the main menu, which will be largely different depending on the user role.

# **_Week 04_**

_[April 17th - April 23rd, 2023]_

This week I focused on setting up common components that will be used in this WebApp, stuff like Hover Buttons or Container, and also making them easily editable.

# **_Week 05_**

_[April 24th - April 30th, 2023]_

This Week was off due to MidTerms.

# **_Week 06_**

_[May 1st - May 7th, 2023]_

This week I worked on creating a client listing page on the frontend and Data Flow Diagram Level 0.

# **_Week 07_**

_[May 8th - May 14th, 2023]_

This week I worked on DataBase Schema Diagram, Entity Relation Diagram and Class Diagram.

# **_Week 08_**

_[May 15th - May 21st, 2023]_

This week was off for all team members.

# **_Week 09_**

_[May 22nd - May 28th, 2023]_

I reviewed the worked I had done so far and also created Pet listing page and Doctor Listing page.

# **_Week 10_**

_[May 29th - June 4th, 2023]_

This week I provided the Idea Flow Diagram for the Client.

# **_Week 11_**

_[June 5th - June 11th, 2023]_

Presentation week...