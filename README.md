# Memorandum

Memorandum is a (yet another) note taking app. It does not seek to replace any other note taking apps, but it is a project for me to practice, explore, and learn building a full app, end-to-end. I would, however, like to make this app production ready, and able to support at least myself for my note taking needs. This will make it more fun to work on, stay engaged, figure out new features and improvements, find and fix bugs.

More specifically I want to learn, practice, and get exposure on these topics:
- Design, and making design decisions. 
- System Architecture.
- Development/programming of all the components (by hand first, AI assist to improve and learn after).
- End-to-end encryption.
- Monitoring and observability.
- Continued Integration and Deployment.
- Security scanning.
- Pen testing.

 I chose to create a note taking app because I think it will give me many learning opportunities across all of the above domains. Another benefit I found with this kind of application is that I do not need to initialize it with almost any data to begin (ex. products, inventory, etc.), and notes do not need to conform to a particular structure, so generating test data is much less complicated. 

 Easy as it seems, a modern note taking app can be quite complex. There are so many design and architectural questions to consider: Where are the notes stored? In what format? How are they synced between devices? How do you separate user's notes/data (security)? If there is a work off-line option, how do you implement that? How do you handle load? 

I got the idea of creating this app as a learning experience a few years ago. I was thinking of creating a simple REST API service and a WebUI. I was able to create an MVP REST API service pretty quickly, and then moved on to the UI. I am not a web designer, and I only have some web technology knowledge. At the time I decided to use Angular, and started learning it and at the same time implementing the app. I came to find out that Angular has a steep learning curve, and was taking too much of my time. I couldn't get the app to do anything useful, or look good, and I put the project to the side soon after.

Around March of 2026, I came across a post from someone I follow in LinkedIn, about how he used this new tool called Google Stitch and Google AI Studio to create web UIs using prompts. I immediately thought that this could be the solution to get me excited about working on this app again, create something useful, and focus on the things that interest me more. 



## Existing Solutions Research (How others are doing it)

### Joplin (Electron/JS)
    - Uses local file system to store notes, with several options, such as Dropbox and S3, to sync these files between devices. 
    - Offers its own cloud service for synching notes.￼


### DNote (Go)
    - Uses SQLite locally to store notes, and Postgres remotely.
    - Offers its own service for synching notes.

### Obsedian
    -   Local first. Notes are stored locally, and if the used want to sync them to other devices, the sync process is peer-to-peer.    


## How I am doing it

I will be listing the major areas of the app, and what I have considered for each, along with what I ended up using.

### Storage

DynamoDB: Spring Data does not natively support it, and the 3rd party lib does not seem to work any more.
Solution: migrate to another DB. 
I am thinking a document db. Documents with multimedia in them can have a reference to the media stored on disk? 
Or, use the Filesystem. 

1/18/24: Using Postgres for REST service.


### Backend

SpringBoot REST API service.


### UI

Use an open, or 3rd party, markup library/framework for formatting documents.

1/22/24: Started looking into Compose/Kotlin multi-platform. 

3/4/26: Using Google Stich and Google AI Studio to a create web UI. 

4/6/26 Added the Google AI Studio UI code to Antigravity and continue editing it there using the Agent.


### Authentication

AWS cognito



## To do:

- [] CI/CD
- [] Monitoring and observability.
- [] Encrypted data.
- [] Allow users to sign-up for an account in homepage.
- [] Limit how many users can sign-up.
- [] Limit how much storage each user takes.
- [] Security scans.
- [] Pen tests.