# Individual WriteUp - Madison Le
Separation of Concerns: The organization of a program so that each individual class has one responsibility that is cohesive with other classes.

This applies to our group project when managing patient information and database functions. For example, the Patient class stores information about a patient and the PatientDeque manages the waiting lists with all the patient information. Our fundamental classes remained the same throughout the entire project, but the code inside them changed in accordance with project demands.

# Changes In Separation of Concerns
The separation of concerns during week 10 focused primarily on the implementation of classes and what role they played in the project. Separation of concerns evolved throughout the project in regards to division of code and code was moved around to classes that best fit the role of the class. 

For example, the PatientDeque wasn't being displayed the way my group wanted and we updated code in the EmergencyReadyView class because that class handles the UI of the project. This shows how even though one class handles the management of patients, the other class handles the way it's presented to the user.

MVC helped my group organized our project by designating roles to each part of the application. It made the role of each class easier to understand and how they all work together. Though, the MVC made development a little more complicated because we needed to determine which classes were best fit to handle all the tasks of our program. For example, separating input validation from the controller required us to think about how classes would communicate and exchange data. The MVC aided in the creation of an organized program and taught my team the importance of separation of responsibilities when developing large-scale projects.