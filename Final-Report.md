# IAT 351 Final Project Report
### Bianca Pricop, Alex Mason, Erik Pomarede, Annie Ho, George Krutous

## Project Proposal
### The Opportunity 
In the fast-moving world of online media, video content has become ubiquitous. The current set of tools designed for editing video content is not suited for the nature of this new world. Non-linear editing systems (NLEs) are large, expensive pieces of software which require training and high-end hardware to use. Many editing software such as Adobe After Effects and Final Cut are difficult programs to use for new or casual users due to so many options and complicated interface you need to understand to do simple things. For social media where some might, for example, want to post a simple edit of an existing piece of content, these NLEs are too high-investment. Our team saw this as an opportunity to create a software that is cut-up into different, smaller, and easier interfaces that specialize in one editing feature that users can easily understand and use. 

### The Goal
Our vision for this project is to create a straightforward, efficient, and clean software that will allow beginner and casual content creators to have a platform in which they can quickly and easily make their ideas come to life. This will act as a go-to platform for our target users which will allow them to more easily transition to more complex software if they wish to do more sophisticated editing. We propose a modularized suite of software designed for non-professionals to create low-investment video content. The suite would take on the Unix philosophy of "do one job and do it well" and apply it to video production software. Individual programs might include, for example, a sequencer, a cropper, an audio mixer, or an effects applier. Many of these video tasks, such as cropping, do not require the computationally-expensive task of re-encoding. The software would integrate via multi-tasking features of the operating system, such as drag-and-drop. We believe the separation of tasks into dedicated applications would improve usability by reducing the number of potential actions presented to the user. 

## Preliminary Analysis
### The Method: Personal Interviews
Our idea for this project stemmed from our own experiences and people we know who have or had a desire to do simple video editing tasks that were difficult to do with current video editing softwares which are not beginner friendly. Instead of creating a questionnaire or survey, we decided on hosting interviews in order to get more in-depth answers for our preliminary analysis to better gauge what exactly users were looking for in an editing software. One of the advantages of using the personal interview for this project was the fact that we had the opportunity for feedback a we could provide direct feedback to our interviewees and answer any questions they had about ours. The most important part of the personal interview was using the probing technique in order to get the interviewee to answer our questions completely, freely, and relevantly. During the interviews we recorded the interviewees’ answers to questions, and extrapolated from their answers in order to come up with our design approach and development model. 

### Stakeholder Understanding Study
During the personal interviews, we wanted to ask questions that addressed how the respondents felt about previous editing software they used in the past. Our first objective was to gauge what each person’s individual age, education, and basic knowledge of technology was at that point in time. Secondly, we wanted to know what editing software, if any, they used in the past and asked various questions relating to their own interactions with them. These were some of the following questions we asked and answers we received from one of our respondents:

1. What is your age?
>23
2. What is your highest level of education?
>High School
3. Roughly how many hours a week do you use a computer/laptop?
>Around 30 hours
4. How frequently do you download videos/music?
>Every week
5. Have you previously used any video editing software (Ex. After Effects, Sony Vegas, etc.)? If so, which editing software(s) have you used?
>Yes, I have used Adobe Premiere Pro CS4/5/5.5/6
6. What did/do you use the software for (Ex. make music videos, crop videos, etc.)?
>Generally, I used them to edit my gameplay screen recordings. I put them up on Youtube for everyone to see so I spend a lot of time editing the videos, not so much for special effects but mostly quality control, cropping, audio adjustments, etc. 
7. On a scale from 1-10 how experienced are you with that software, with 1 being inexperienced and 10 being an expert?
>I would say I’m around a 7 due to the fact I’ve been using the software for a few years now.
8. Did you feel the software was beginner-friendly when you first started?
>In the beginning it was a bit challenging, but not too daunting for me personally. I’m more tech-savvy so I found it simple, but I know a couple friends who didn’t want to bother learning it.
9. Did you need to look up online tutorials in order to use the software(s)? If so roughly how many hours did you spend on them?
>Yes, around one hour approximately for more advanced effects
10. What did/do you like most about the previous software(s)?
>I liked that there was frequent autosaves integrated in the suite because sometimes I would forget and it prevented me from losing my progress. Another thing I like is the efficient use of hot-keys as they help make editing faster. The editing tools felt easy to use once I figured out how to utilize them.
11. What did/do you dislike the most about the previous software(s)?
>Some of the editing functions were hard to find initially. The software also crashed a lot so that was pretty annoying. 
12. What feature would you have liked the software(s) to have when you were using it?
>As beginner-friendly as it was, I think that some sort of tutorial or guide for using some of the more complicated tools would be helpful, rather than relying on outside resources.


Based on the responses from the interviews, we concluded that our software would be something new video editing users would benefit from. The majority of our respondents expressed how daunting video editing is currently due to the fact most software is not beginner-friendly and holds steep learning curves. The most beginner-friendly editing software (as mentioned in one of the interviews) was Adobe Premiere. The least beginner-friendly editing suite was the Adobe After Effects due to its overwhelming amount of options for users as well as its complexity in finding a basic tool or feature. One of the respondents previously used Adobe After Effects within the past year for a university project, but struggled greatly with the difficulty of the program which turned them off from future video editing roles. One possible application for the suite would be to introduce it in classes that require video editing as to get beginners accustomed to using this type of software and slowly transition to more complex ones such as Adobe After Effects or Sony Vegas.

## Design Approach

Our approach is iterative, undertaking the following steps:
* Outline subgoals which achieve the main end goal (ie. outputting an edited video)
* Outline the functionality required to complete the subgoals 
* Propose tasks that achieve that functionality 
* Sketch/storyboard the workflow 
* Implement tasks in code and interface 
* User test new features for efficiency and UX 
* Revise and re-iterate steps 3-6

We start by understanding the capabilities of our underlying video editing utility, ffmpeg. We initially implement the core variables we need to pass into its arguments as simple UI elements such as sliders and textboxes. From there, we evaluate how we can improve the interaction from a usability perspective. In the case of the Cropper tool, we looked at existing paradigms used for cropping images such as Photoshop and GIMP. We then applied those paradigms as new UI widgets which pass the corresponding variables into ffmpeg, resulting in a better user experience. Combining this process with our iterative design method above, we are able to quickly establish functionality and iteratively improve usability.

## Wireframing
The preliminary conceptualization of the features of the application in wireframe.
[[Images/EarlyWire1.jpg]]
[[Images/01 Starting window.jpg]]
[[Images/02 downloader.jpg]]
[[Images/03 Converter.jpg]]
[[Images/04 slice.jpg]]
[[Images/Wireframes-05.jpg]]
[[Images/Wireframes-06.jpg]]
[[Images/Wireframes-07.jpg]]


## Development Model
### Program Used: Visual Studio

The bulk of our video operations will be performed by the open source library FFMPEG, which has a command line interface. Operations will be queued up by the UI and performed when the user saves their output. To display the video previewer, we will need to use another library such as libmpv. An example of libmpv in use with C# language and WinForms can be found here. C# WinForms and WPF applications are quick to develop and have a native-look, which will be important for our usability as we intend for existing operating system applications such as the file explorer to be an integral part of our interoperability.

We intend to use the agile software engineering method to develop each individual application. Since functionality may be moved from one application to another, or to an entirely new application, an iterative approach is required. For example, the decision to separate video cutting and sequencing into two separate applications came out of the usability design of the sequencer interface.

We intend to implement the following components in our project:
* Sequencer
* Clipper
* Cropper
* Converter
* Colour Correct
* YouTube Downloader

## User Testing
### Method: Heuristic Evaluation

We are using Nielsen's heuristic evaluations to analyze usability in our interface. Nielsen's heuristics cover a broad range of concepts, such as "error prevention rather than error messages", and "information should appear in a natural and logical order". We used them to assess our overall interface, as well as more granular interactions within it. Heuristic evaluations are a flexible way to plan and reflect on our design process.

As designers, we run the danger of being biased by our familiarity to the project. We believe that heuristic evaluations will allow us to think about the interface more objectively. Comparing the UI against sets of criteria may reveal issues that otherwise wouldn't occur to us. To verify the strength of our implementation, we can incorporate heuristics as goals to be tested in user studies.

To test our software’s efficiency for individual tasks, we gave our users three objectives to fulfill in their own time to measure how they navigate and understand the video suite. All the time restrictions were made to measure the usability of the interface with no competition amongst the participants. The purpose of these tasks is to observe how users were able to navigate and utilize the suite in order to complete the following tasks:

**Task 1**
The user should open up the downloader and download the video from the following URL: https://www.youtube.com/watch?v=dQw4w9WgXcQ

The file should be saved to the desktop and name the video file “one.mp4”

**Task 2**
Following the previous task, the user now has a video file called “one.mp4” with a length of 00:03:32 save to the desktop. The next step is to have the user open up the slicer to cut out a fragment from 00:00:43 to 00:01:00 and save it to the desktop.

**Task 3**
The user will crop out the bottom right-side of the video using the crop tool and save the video to the desktop.


### Predictions

We believe our users will be able to easily navigate our software due to our UI having a simple UI so that users will feel less intimidated. Due to the fact our software divides the video editing features into its own components, the cognitive load the user will have to use to figure out how to achieve specific tasks will be heavily reduced as not every option available in the software will be visible. This makes sure that there is less clutter in the window that could possibly affect the users’ divided attention.

### Integration

We had two main issues that came up during our user testing phase. After we observed the user using all of the different tools our suite offered, we noticed a few potential problems that would arise unless we corrected them. To do this we utilized the list of Nielsen’s revised heuristics:


*  **H2-1** visibility of system status
*  **H2-2** match between system and real world
*  **H2-3** user control and freedom
*  **H2-4** consistency and standards
*  **H2-5** error prevention
*  **H2-6** recognition rather than recall
*  **H2-7** Flexibility and efficiency of use
*  **H2-8** Aesthetic and minimalist design
*  **H2-9** Help users recognize, diagnose and recover from errors
*  **H2-10** Help and documentation 


These are a couple heuristic reports we created from software issues which our users encountered:
### Heuristic Evaluation Report #1


| Task | Heuristic | Usability defect description| Severity Rating | Solution |
| ---- | --------- | --------------------------- | --------------- | -------- |
| Task 1 download the video | H2-1 visibility of system status | Progress bar shows only 0% and 100%, so progress is not visible. | 3 | Fix the progress bar |
| Task 1 download the video | H2-1 visibility of system status | User cannot see the output file size for each format | 1 | Add information about size of the video |
| Task 2 Slicer | H2-9 Help users recognize, diagnose and recover from errors | If the user types, the start point is bigger than the video length, leading to program crashes | 4 | Add some warning message about possible inputs |
| Task 3 Cropper | H2-10 Help and documentation | User cannot see some standard cutting options | 1 | Add some table with some popular Width-High ratio |
	

### Heuristic Evaluation Report #2
 
| Task | Heuristic | Usability defect description| Severity Rating | Solution |
| ---- | --------- | --------------------------- | --------------- | -------- |
| Task 1 download the video | H2-8 Aesthetic and minimalist design | Green colour of the button label is difficult to read | 2 | Change the text colour or button background to make it more easily readable |
| Task 2 Slicer | H2-3 user control and freedom | Slider does not always react on typed values on the text field | 3 | Fix the sliders to move according to the text fields input values |
| Task 2 Slicer | H2-1 visibility of system status | The user was confused to see frames values. They knew only about following format - HH:MM:SS | 1 | Add some more labels to make certain functionalities more clear |
| Task 3 Copper | H2-1 visibility of system status | User could not see some confirmation message when task was finished | 2 | Add a confirmation message to alert the user when task finishes |

## Interface Screenshots

| [[Images/usertesting2.png]] |
| :---: |
| Screenshot of the downloader tool during user testing |

| [[Images/usertesting3.png]] |
| :---: |
Screenshot of the slicer tool during user testing

| [[Images/usertesting1.png]] |
| :---: |
| Screenshot of the cropper tool during user testing |

## Other Screenshots

Visibility of status was particularly important in cases where we 1) asked the user to wait for a process, or 2) used modes. Two prominent examples of this were in the downloader tool, shown below.

1) When the user finishes inputting a URL, that URL is automatically checked and accessed by the interface. A "busy" indicator displays for when data about the video is being retrieved:
[[Images/downloadwaiting.png]]

2) The "Audio Only" mode. When this mode is ticked, Audio Formats appear, and Video Qualities become disabled, as they are mutually exclusive:
[[Images/videodownloaderaudio.png]]

### Work in Progress Features
The application launcher, as a window with all the individual applications as icons, has yet to be implemented. Nonetheless, the components are represented individually and meet our core idea of a modular application. The individual interfaces of the application were focused on. In addition, the ColourEffects was delayed due to it's relative priority to the application.

## Modifications


Based on our feedback from our user testing heuristics and group discussions we changed the following aspects of our video editing suite:

Early designs utilized a dark colour scheme similar to those seen in popular video editing suites such as Adobe Premiere. Below is an example of a wireframe exploring darker colours:

[[Images/Colour scheme-02.jpg]]

We shifted the design towards a native colour scheme and presentation for a few reasons. Firstly, our multi-tasking workflow design necessitates our users incorporating existing operating system applications such as the File Explorer into their workflow. Our UI should look as close to native as possible to encourage this behaviour. Secondly, we found that our users who were intimidated by existing video editing software associated that anxiety with the dark colour palettes those interfaces used. If our applications look similar to the ones they use every day in their operating system, our users should be less intimidated by the concept of video editing.