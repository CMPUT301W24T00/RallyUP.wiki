# Feb 6, 2024 (Kaye) [Start: Project Part 2]
Participants 
Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

Discussion  
* Project 1 done by everyone  
* All members submitted assignment 1  
* Repo made for Project Part 1  
* All questions about marking and etc. go to TA, can be reviewed if submitted before deadline (completed then get suggestions)  
* create a milestone for next week’s meeting: Feb 13

Project Part 2  
* Backlog: kanban and to do items, each card has a unique item that needs to be done/user function per version  
* UI mockups, use figma (suggested), design of app, appearance and functionality (resource links shared in chat) + make sure to add description. each screen of app must be displayed [changes can be made in the future, but should generally be the same/accurate to intended product]  
* storyboard sequence: stitching screenshots of the mockups and tell story of how to use the app and what to do [user stories must be put in project backlog]  → crc cards: only use for primary main classes (don't need to add views), still need to add adapter views and etc  → UML diagram: object oriented diagrams !! use GitHub and add good commit messages !!

To Dos  
* is it necessary to include UML and if students have learned user stories: TA  
* 50% of each task part should be done by each members  
* Chidinma, Isla, Kaye: UI mockup + storyboard sequence  
* Marcus (backup: Chih, Reimark): Backlog  
* Chih, Reimark: CRC


***

# Feb 08, 2024 (Chih-Hung)
Participants [Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

Discussion:
- Stories: User Stories was discussed with the team, with reference to Screen Layouts below, and determining functionalities that will be needed.
Result: Screen layouts and CRC cards were able to be planned
- Screen Layouts: Discussed major parts of the screens that will be needed for functionality of the application.
Result: Drawn out diagram of application screens and how they are accessed from a user's point of view, along with User Story tags with some of the diagrams.
- Colour Palette: Figma team played around with some colours and asked the team's opinion to decide on a colour palette.
Result: A colour palette was chosen for the project, until further notice.
- High Level Framework: CRC and User Story team discussed and sketched on how the database, controller, and views are connected with each other.
Result: CRC and User Story team has a better understanding on the general layout of how the code will be interacting with each other. Allowing the CRC team for better interpretation of how to set CRC card details.
- CRC Cards: CRC team discussed how and what the CRC cards would look like
Result: Plan was made on how to proceed with making CRC cards.

To Dos: 
1) User Stories to be prioritized and categorized for Product Backlog
2) Complete CRC Cards of objects and requirements


***


# Feb 13, 2024 (Reimark) [Last: Project Part 2]
Participants [Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

Discussion: 
- CRCs: Add adapters (Controller?), Change format into a diagram
- Fragments are contained within a page, but when you go into a new activity it must be passed through a bundle, and an activity is a page
- Figma: Checking the figma diagram, Mock up needs to be finished before the flow diagram, add blurbs for each screen
- Product Backlog: Done, looks amazing
- Assignment One returned by Friday, Project Part 2 is due Friday (4pm)


***


# Feb 19, 2024 (Chidinma) [Start: Project Part 3]
Participants
[Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- The halfway checkpoint Marcus created in the backlog for project part 2 was approved by Raquib as a good measure of things to be completed for project part 3, with a couple additions of the new part 3 user stories.
- Firebase: Chi created one, Marcus will be setting it up so it's fully prepared for us to connect it to our project.
- Figma: might need to be updated as we consider how to implement the new user stories, will wait for some answers to our clarifying questions before we start updating it so that we do not change more than we need to, the Figma team from part 2 will be responsible for those changes.
- Removing the login requirement for Administrators and Organizers means that we will now need to implement those two roles the same way we were planning to implement the attendee role: by generating a unique device ID for user's on their first visit to the app, and saving all their information under that unique ID.
- Phase 1: To be completed before our lab meeting on February 27, 2024. Focusing on getting the screens corresponding to each assigned user story functional but not connected to the firebase. Getting the buttons working, and a rough draft of the design running, but dummy variables being used for now.
- Phase 2: To be completed from February 27 - March 8: Hooking everything up to the firebase, finishing up the final version of the designs, getting the app fully functional, meeting all the user stories criteria, and hooked up to the firebase and updating information accordingly. 
- Data Setup: We need to make sure all 6 of us are on the same page about how we want to setup/configure our data and how we want the firebase to be formatted.
- QR Codes: The QR Codes should be connected to an event ID, and that event ID would be used to query the firebase for that event to pull up the event information.
- CRC cards: Take a look at the CRC cards relative to the new part 3 requirements so we can see if any of the objects can be reused/repurposed so that the CRC cards don't need to change too much, and can match up the UML required for this part as closely as possible.
- Check in with our TA/supervisor Raquib as much as possible throughout this part of the project to ensure we understand what the new user stories require from us, and that we have the best possible understanding of what is expected of us.
- 2 QR Codes are needed: One for checking into the event, and one for sharing the event info. The QR code for checking into the event is generated on event creation, the one for sharing the event is generated the first time the event organizer presses the share icon on the specific event details page.
- Efficiency: considering whether it would be more beneficial to have each user story tackled individually or by groups. Or whether we should split into three teams to tackle the three different sections (Organizer, Administrator, Attendee) or (Firebase, Design, QR Code, ...) and worry only about the user stories that correspond to our section. 
- UML Diagrams: Reimark open to doing them after everything is completed as long as we get everything done as early as possible so that he has time to work on it before the deadline.

**Questions:**
- Whether or not implementing the geolocation is one of the requirements Raquib is looking for for an "excellent" project?
- Whether the new part 3 user stories are just things we now have to consider as we complete part 3 or things that must be implemented and functional by the time we are submitting part 3?
- Can attendees access and share the event info QR codes as they are browsing events?
- How we should go about setting up the Administrator portion later on in the project with no required sign-in?
- Do organizers need to be able to attend events? Should the attendee and organizer interfaces be combined?

### **[Sprint Planning] To-Dos:**
**To-Do For Tuesday:**
- Modify the Figma
- Determine what we would like the milestones in the app to be
- **Complete peer review forms by Friday February 23, 4:00pm**

**Specific To-Do:**
- Marcus: Setting up/preparing the firebase and researching QR Codes so we can figure out how to implement them.
- Kaye: Attendance page and attendee list, the screens/xml of both pages and getting all the needed classes for those pages set up as well
- Reimark: Implementing the QR Code Scanner page.
- Chi: Tracking real time attendance (with a dummy firebase until we get the real one set up and integrated in phase 2).
- Isla: Figuring out how we can implement the designs from the Figma in android studio, specifically the backgrounds and the buttons. 
        Possibly creating a tutorial to show the rest of us how to do it.
- Chidinma: Getting started with the create events page, looking into the calendar and clock widgets android studio offers for input 
            selection, and looking into QR Codes along with Marcus.

***

# Feb 27, 2024 (Chih-Hung)

Participants
[Kaye Maranan](mailto:kayecryz@ualberta.ca)
[Marcus Kim](mailto:marcus5@ualberta.ca)
[Chih-Hung Wu](mailto:chihhung@ualberta.ca)
[Chidinma Amogu](mailto:amogu@ualberta.ca)
[Reimark Ronabio](mailto:ronabio@ualberta.ca)
[Isla Medina](mailto:ismedina@ualberta.ca)

### **Sprint Discussion:**
- Project Part 2 - Full points, Love the WIKI and that IT’S UPDATED
- PROJECT BACKLOG IS REALLY GOOD! - Stood out
- Everything else is REALLY GOOD!
- KEEP ASKING RAQUIB things and questions BEFORE THE DEADLINE
- Problem with doing a really good job is that you’ll have to follow up on it.
- Merging is going to be a major pain with our own branches with our own App projects.
- SUGGESTION: Have a main project then merge.
- Main branch has a project, and EVERYONE has a branch from this MAIN BRANCH.
- Some people do BRANCHES per USER STORY, and implement them, once the branch is merged into the MAIN it automatically deletes it.
- CRC can change - UML must be consistent (Use Draw.io since it’s one of the best ones)
- Don’t forget new User Stories to Figma.
- Will be more strict for Project Part 3 - THERE ARE A LOT OF DELIVERABLES
- IT’S THE RUBRIC THAT’S VERY SPECIFIC - SO continually ask Raquib for feedbacks

**Due Dates**
* MARCH 8TH - COMING UP SOON
* March 6th - REVIEW DEADLINE for Raquib to properly and thoroughly go through it.
* March 7th - 8th - LATEST *It’s ok if something’s incomplete, give a majority of it.

### **[Sprint Planning] To-Dos:**
- Add new User Stories to Figma Story Board.
- Do the Main Project merge and branching
- Update UI mockups
- Update Project Backlogs
- DO TEST CASES AHEAD OF TIME
- Documentation should have HEADER COMMENT for each Method and Class

***

# March 05, 2024 (Chidinma)

Participants
[Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- Project part 3 deadline is Friday, please try to get as much done as possible by wednesday so Raquib is able to check it over and give us feedback before the due date
- Marcus has made a controller object for the firebase, tutorials on how to use the controller can be readily found on stack overflow
- No need to get any administrator user stories done for part 3 because it is not part of our halfway checkpoint
- Marking is going to be a lot more particular on Raquib’s part for part 3 as per request of the professor, so make sure everything is clean and to the best standards
- Should be okay to not have the UI fully matching the figma for now, the UI should just at least have the same background colour as the figma
- After part 3 deadline Raquib will reach out to us all to find a good time for a meeting (either online or in person) that will be about 40 - 45 minutes where he asks about our product backlog and user stories and we demo exactly how each user story for our halfway checkpoint has been completed in the working application. 
- We need to make sure we have Unit and intent testing for part 3, UI testing will only be required for part 4
- Have intent testing for each user story required for the halfway checkpoint, have unit tests for every major class we created
- No need to update the CRC cards, for this part we just need to create a UML diagram that’s fully reflective of everything we have implemented in the code
- Make sure to give Raquib access to the UML diagram, screenshots and a link to the original document in Draw.io or wherever application we’re using to make it, and make sure we give him access from that link

### **[Sprint Planning] To-Dos:**
- Update Product backlog with part 3 user stories
- Update Figma to reflect the changes that were made to accommodate the new user stories
- Create UML Diagram for project
- Get the full functionality for all the user stories included in the halfway checkpoint done

***

# March 6, 2024 (Kaye) [Last: Project Part 3]

Participants
[Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- Figma and Project Backlog are updated and complete for this project part
- Solved the issues of uploading photos into Firebase in the correct orientation
- Milestones is in progress
- QRScanner works, just need to fix some appearance issues, sends a Toast message when scanned
- Testing and connecting activities to Firebase is in progress

### **[Sprint Planning] To-Dos:**
- Finish integration of Firebase into the app
- Complete the UI for organizers and attendees as soon as possible
- Keep working on the QRScanner, fix orientation on the scanning
- Create UML Diagram for project
- Start unit testing and javadocs as soon as possible

***

# March 12, 2024 (Reimark) [Start: Project Part 4]
Participants [Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- Admin: kaye/isla: ui layout + some admin user stories
- Attendee: Chih: auto generated image, upload profile. marcus/chidinma: profile details in firebase
- Organizer: chih: heatmap, geolocation
- Unit Testing: individuals shoud be responsible for creating unit tests for their classes,  reimark will create any intent related tests
- figure out unit testing for firestore (async issues)
- Firebase: marcus/chidinma doing general firebase implementation
- Notifcations: chih
- Documentation: reimark: java docs and html
- Clarifications: only two QR codes, the register QR code (event details) and the check in (attendance) QR code

### **[Sprint Planning] To-Dos:**
- marcus: finish the firebase related stuff from part three
- chidinma: qr scanner related stuff, tracking check ins
- chih: maybe gradle (push notification otherwise) + progress bar
- reimark: add javadocs and create the javadoc html
- kaye: admin xml's
- isla: fixing/tweaking ui + admin stuff

***

# March 19, 2024 (Marcus)
Participants
[Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- Finished most xml pages
- Test cases were created for existing code from project part 3
- Finished unfinished functionality from the Firebase
- Progress bar is updated
- Scanning QR codes leads to the event details page

### **[Sprint Planning] To-Dos:**
- Working on the admin functionality
- Finishing remaining admin xml pages
- Set next in-person work meeting

***

# March 26, 2024 (Kaye)

Participants
[Kaye Maranan] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio]

### **[Sprint Planning] To-Dos:**
- Actually be able to scan QR code
- @ Chih - use google api for heat map
- make sure profile pictures are there (just do default and not super detailed), can concat
- April 5th midnight for Raquib Review

## Demo information (demo marked heavily):
- make sure to bring hdmi port
- simultaneous organizer and admin users for the presentation
- presentation is 10 minutes in front of everyone
- all about the application

***

# March 2, 2024 (Isla)

Participants
[Kaye Maranan] [Marcus Kim] [Chih-Hung Wu] [Chidinma Amogu] [Reimark Ronabio] [Isla Medina]

### **Sprint Discussion:**
- heatmap, notifications and admin sections of the user stories still needed to be completed
- refresh button was sufficient for organizer's view of all attendees and updating the attendee's browse events
- QR codes only need to work in app
- sharing should be implemented for event details and check in QR code

### **[Sprint Planning] To-Dos:**
- work through the Admin tasks still unfinished (browsing images, delete profiles, delete images and delete events)
- finish working on the notifications and heatmaps
- solve any issues with firestore and delete all when able to
- plannng an in person meet up time to work on the app (thursday)
