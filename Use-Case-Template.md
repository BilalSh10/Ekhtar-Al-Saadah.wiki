| Name | Edit information about association  |
| --- | --- |
| Brief Description | This operation allows the admin to change the information about the association, he can add or remove texts and images.(The “About” tab in the navigation bar).|
| Actors | Admin |
| Pre-conditions | The admin must have successfully logged in the system. |
| Basic flow |  **1**. The admin enters the “About” page via the navigation bar in the homepage. <br /> **2**. He presses the “Edit page” button. <br /> **3**. The system represents the current textual information appearing in a TextBox. <br /> **4**. The system represents the current picture appearing in a specific section. <br /> **5**. The admin can edit the textual information, either delete, add, or replace parts of the current text. <br /> **6**. The admin can modify the picture, either by replacing it or deleting it. <br /> **7**. In order to save the modifications to the “About” page, the admin has to press the “Save changes” button. <br /> **8**. The system receives the new information and updates the current information to it.
| Exception flow | **1**. An internet problem from the admin’s side, information can not be sent to the server, the admin gets an alert: “no internet connection”. <br /> **2**. Server problem, there is a problem on the server side, the admin receives a message: “Please retry this operation in a few minutes”. <br /> **3**. The image is of incorrect format, the image can be of format jpeg only.<br /> **4**. The image’s size exceeds the size defined in the requirements.
| Post conditions | Modifications to the text and image appearing in the “About” page are saved on the server.

| Name | Manage articles  |
| --- | --- |
| Brief Description | This operation allows the admin to modify information about events shown in the articles section, he can enter textual and photographic descriptions of an event, replace or delete them to one already existing in the gallery.|
| Actors | Admin |
| Pre-conditions | The admin must have successfully logged in the system. |
| Basic flow |  **1**. The admin enters the “articles” page via the navigation bar in the homepage. <br /> **2**. He presses the “Edit page” button. <br /> **3**. The page reloads into a new one that contains “add article button”, and “modify article” buttons appearing next to each event in the gallery. <br /> **4**. In order to add a new article the admin presses the “add article” button. <br /> **5**. A new section appears on the page that contains a textbox, and a button called “load image” and the “save button”. <br /> **6**. The admin fills the textbox and loads an image, then presses the “save” button. <br /> **7**. In order to modify an existing article the admin presses the “modify article” button appearing next to it. <br /> **8**. The current textual information appears in a textbox, he can make changes to them, or to the image by pressing “delete image” or “replace image”, also there is a “delete article” button which deletes the article from the gallery, to save modifications the admin presses the “save” button. <br /> **9**. A request with the relevant information is sent to the server. <br /> **10**. Server saves them in the database.
| Exception flow | **1**. An internet problem from the admin’s side, information can not be sent to the server, the admin gets an alert: “no internet connection”. <br /> **2**. Server problem, there is a problem on the server side, the admin receives a message: “Please retry this operation in a few minutes”. <br /> **3**. An added image is of incorrect format, the image can be of format jpeg only.<br /> **4**. The image’s size exceeds the size defined in the requirements. <br /> 
| Post conditions | Modifications to the “gallery” page are saved on the server.

| Name | Join mailing list  |
| --- | --- |
| Brief Description | This operation registers the visitor’s email in a list, whose members are emails that get notifications when there is an upcoming event with information about it.|
| Actors | Visitor |
| Pre-conditions | The visitor must be on the subscribe page. |
| Basic flow |  **1**. The visitor presses “Subscribe to mailing list”. <br /> **2**. A window shows asking him to enter his first name, last name, and email address. <br /> **3**. The user presses the “done” button. <br /> **4**. A request is sent to the server, the information is saved in the database.
| Exception flow | **1**. An internet problem from the visitor’s side, information can not be sent to the server, the visitor gets an alert: “no internet connection”. <br /> **2**. Server problem, there is a problem on the server side, the admin receives a message: “Please retry this operation in a few minutes”. <br /> **3**. Invalid email, the user enters an invalid email address, and receives the message “The email address is invalid”. <br /> **4**. Email already registered in the mailing list, the visitor receives the message “This email address is already registered in our mailing list”.
| Post conditions | The visitor’s email is registered in the database, he receives an email confirming this.

 
               
