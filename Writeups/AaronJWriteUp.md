# Aaron Jacobson Personal Write Up

Many things were changed from the initial spec document, mostly relating to the stretch goals. Some of the goals such as admin accounts were excluded to to the added complexity with not enough benefit. We also originally planned on having multiple queues, however after TA feedback we decided to condense everything into PatientDeque. We had also planned on adding specific doctors and proper patient routing, however we quickly realized that this would be way out of scope for a project of this scale. Overall these changes resulted in a much more straightforward program that was easier to build and debug. 

# Changes In Separation of Concerns

In week 10, separation of concerns didn't really mean much to me, but now I understand that it just means the separation of risk and the creation of modular and specialized code. By separating code into smaller specialized segments, the codebase becomes easier to test and maintain, as errors become contained within that specific segment, reducing risk. 

# MVC

The MVC initially got in the way, as adding simple features required changes across multiple classes as data had to be sent between the different classes. However as the project progressed, the separation of classes allowed the codebase to stay relatively organized. Furthermore, specific changes to the model, view, or controller, such as how things were outputted to the terminal, became easier. 
