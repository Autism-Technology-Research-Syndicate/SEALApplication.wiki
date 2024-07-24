# Student learning issue alert solution:

## How do we alert the teacher whenever there is an issue with the student's learning process? Whether it is a software error or human interaction error, we need to be able to alert the teacher that there is an issue. 

### Proposed Solution: We give the teacher a managerial application which connects to all the student applications. It gets a ping in the following format, indicating exactly what the issue is. 
Format: "Priority,StudentID,Reason"

# Student and teacher device connection solution:
## We need the student device to be able to ping the teacher whenever there is an issue detected, but how can we do so without making a server each device connects to? 

### Proposed Solution: The teacher device listens on any default open port and creates a qr code which each student device can scan to be on the same port for sending messages. Typically, each classroom has its own router, though if there still aren't any open ports, the teacher will be directed to ask the school's IT team to configure the router to have an open port dedicated for this application. 


