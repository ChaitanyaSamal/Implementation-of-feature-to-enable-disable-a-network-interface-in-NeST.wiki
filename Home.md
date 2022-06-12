## Welcome to the Implementation-of-feature-to-enable-disable-a-network-interface-in-NeST wiki!

### Project Allotment date :  25/04/2022

## Week 1 :
* Created Github repository and added README file
* Discussion with course instructor to get started 
* Set up a local github repo of Nest
* Analyze the implementation code for NeST
* Worked on Requirement Gathering for project

## Week 2 :
* Worked on design of the API
* Proposed the design to course instructor
* Discussed about the design with NeST developers
* Some changes suggested by NeST developers
* Made the changes in design accordingly
* The user facing API looks as : 
     
           interface_name.disable_enable_interface(timer1, timer2)

## Week 3 :
* After discussion with course instructor finalized the design of user facing API 
* Made the changes in code as per suggestions of NeST developers
* The user facing API was finalized as below: 
     
           interface_name.disable(timer1, timer2) // dynamically disable network interface from timer1 to timer2

           interface_name.enable(timer1, timer2)  // dynamically enable network interface from timer1 to timer2

* Opened up merge request in gitlab #MR254 
  

## Week 4 :
* New task is assigned by course instructor
* Required to design new API to toggle the mode of network interface after given period of time
* Discussed with course instructor about requirements
* Worked on design and implementation of API
* The user facing API was finalized as below: 
     
           toggle(self, timer1 , timer2, interval )    // dynamically toggle mode of network interface after every interval between timer1 to timer2


## Week 5 :
* Resolved the threads in merge request
* Resolved the conflicts in merge request
* Added negative unit test cases


## Week 6 :
* Merge request on gitlab is successfully merged
* Successfully completed the project