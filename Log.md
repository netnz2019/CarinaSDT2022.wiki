
***


## Stakeholder Feedback/Meeting
### **First Initial Meeting with Stakeholder**
This was my first meeting with my stakeholder (our librarian). As this was our first meeting they gave me what they wanted in the program. they wanted a way to get the ISBN No on there as a way to easily get the individual book information like the Author, Title, and MHC Barcode. Also, a way to record what's on the spine like the Organizational Number (Where it is physically), and if it's Fiction or Non-Fiction. Who is borrowing the book and how many books does that particular individual have out. each student has their own student number they've been allocated. it would need to record their Name, Mannaki, and Yr Level.

## Feedback/Advice from a teacher
### **Date** _15/06/2022_

**Meeting with Trevor:**

_on the [teaching2022](https://github.com/tstorrnetnz/teaching2022) GitHub page_
- The pens repl project [Github page](https://github.com/tstorrnetnz/teaching2022/wiki/Files:---reading-and-writing-to-files) has stuff on it that could help / stuff I could base it on
- I can make a books class and a people class
- Intertwining the two classes with book ISBN N° being with the person and vice versa
- To focus on the base of the program instead of focusing on the GUI

### **Date** _27/06/2022_
**Meeting With Trevor:**

_Quick Notes:_ date of birth, last name first name, lend books, look at a person and see what books they have, vice versa, a thing that goes lend, two records ( one is in a book, id number) and vice versa, person class an ArrayList id number of the books, book id number, one field whos got the book at the moment, boolean field in the book if its lent out or not. get it so I know who has a book, which book they've got. third class, do something to lend the books, see which people have got them. read from a text file, and make it so you can edit it.

- For the people class I also have to include things like their Date of Birth, Last Name and First Name
- A way to Lend Books, look at a person and see what books they have, and vice versa
- Possibly a thing that goes lend (like a button perhaps)
- two records (one is in a book, id number) and vice versa
- in the Person Class an [Arraylist](https://github.com/tstorrnetnz/teaching2022/wiki/Arrays-&-Arraylists) of id numbers for the books
- One field for who has the book at the moment (Boolean - if it is lent out or not)
- to Get it so I know who has a book and which book they've got
- Possibly a third class which does something to lend the books, see who has it, etc
- also add a read from a text file (make it so you can edit it)

### Date _07/07/2022_
_Quick Notes:_ what the class does, boundary testing - has to allow for incorrect testing, what's the minimum length of a book of an author and mx, where am I going to do this boundary testing...


## Relevant Implications

**functionality** -
Functionality refers to whether a design works and helps the users meet their goals and needs. When a design is highly functional, it does what it's expected to do and does it well. A functional design assures that every part of a device works with the least effects on other parts. As a method, it's used to look at any given system from a functional point of view, making it easier to modify, study or reuse.

* 

**aesthetics** - 
Aesthetics is also associated with affect, our mood, emotion, and feeling. It is this perception and affective/emotional connection that make aesthetic concerns that much more important. Aesthetics essentially act as the bridge between a product and the user's emotions and feelings. Aesthetic design matters not only to make the first impression, but also to keep strengthening the bond with the user.

* aesthetics make a product look good, and having it look good makes someone want to use it for longer
* good looking code also makes it easier to read and see where you're at.

**end-user considerations** - 
An end-user is a person or other entity that consumes or makes use of the goods or services produced by businesses. End-user development is important because it helps ensure that programs are actually used by the people who need them. It also helps ensure that those programs are easy to use and meet the needs of the end-users.

* 

## Trialling/Improvements
N/A
## Testing
N/A
## Bug Fixes
N/A

## Regular work updates
### **Date** _17/06/2022_
I started working on adapting the _pens_ example into a library management type system. I didn't do that much as today was a pretty busy day for me already. But I was able to get quite a decent bit of the code over. Netbeans is still foreign to me so I will have to learn the layout of the program and how to navigate through it.

### **Date** _20/06/2022_
I worked on my books class today and was unsure of how many details to put in so I added a TBA and NA string for when I decided what to exchange them with. I also worked on my people class, where I have the student name, manaaki, and student N°. I also added a TBA and Na string for when I needed to add more later on.

_A snippet of the Books Class code I've been working on_

[[https://user-images.githubusercontent.com/104952542/174544236-5c583e2b-153d-44ad-90f4-d8ed09468f9d.png|width=500px]]


### **Date** _23/06/2022_
Today I worked on my main class. it looked at your 'pens' example as well as my 'cats' example. it was pretty easy to translate it into my Library program as I only had to copy down and replace some of the code.

_A snip of what I worked on_

[[https://user-images.githubusercontent.com/104952542/175142190-81aa3f67-5e19-4813-a844-4dc4f61f9d19.png|width=500px]]


### Date _28/06/2022_
Here I started working on putting a menu in and utilizing the sterilization technique for reading and writing to files. I had a little hiccup as a got sick and was stuck with bed rest for the following days and couldn't really do much in terms of work. So far I haven't had any major errors in my data only little ones like spelling mistakes or forgetting to put ";" at the end of each line.

[[https://user-images.githubusercontent.com/104952542/177061221-48e7ac18-2dc8-4c80-9c9c-2d6fa88b91dd.png|width=400px]]

### Date _03/07/2022_
here I started working on the boolean data type that has one of two possible values for example "true" and "false". this was for determining if a current book has been issued or not and with which person it is, as well as having a way to know what books a person has out. so a vice versa situation. I also went through and replaced some strings so it would instead read firstname, lastname, dateofbirth, studentno, and manaaki.

### Date _04/07/2022_
I have replaced the ISBN N° for the personal school number given for each book, as the ISBN was originally a way to get the required information to store the book. I am continuing to work on the information transfer bit of code.

### Date _06/07/2022_
I instead added an extra class for lending the books and vice versa code so it wouldn't be in my main class ad would be easier accessible. I've also been busy with adding a read from a text file so it would be able to keep track of all books and people who are interested in borrowing them.

### Date _11/07/2022_
I started working a bit on the GUI for my program. the NetBeans design function is a little confusing still but I'm starting to get it.

### Date _24/07/2022_
All of my code was saved to my PC's one drive so I thought it would be fine before I reset my computer as everything looked in order before I did. but when I tried opening it, it was unloadable and the files that were loadable had nothing in them. Because I didn't think to put it on GitHub before I completely wiped my computer I had to restart work on my code from what was previously left on my GitHub code. I got rid of the original files as when I tried loading the individual code nothing came up. I am a little bummed but I could probably catch up if I work hard since I've done most of the code now before.

### Date _26/07/2022_
I worked some more on the program and added some made-up books to start off the program, ill need to add some made-up people as well and then I should be able to have a quicker start to get the base of my program finished. I am currently only focusing on the code part of the program and will do the GUI when I'm mostly finished with the program. I am currently working off of a small checklist to work more efficiently through the program.

[[https://user-images.githubusercontent.com/104952542/181640079-7a86c36e-50c4-4684-89b0-9bde21de7297.png|width=500px]]

↑ Above I have taken a screenshot of the made-up books and their information.

↓ Here is the Screenshot of the Checklist As well as the progress thingy.

[[https://user-images.githubusercontent.com/104952542/184248175-e3a96146-049c-4929-839c-3044b2cacda8.png|width=800px]]

I've started working on storing the students into the program as well as the books, though the program resets the number of students and books every time I load the program anew, ill have to work on storing them permanently.


### Date _29/07/2022_
I started work on seeing what person has what book though currently I made it so you can only see who has the book when you're returning the book. as seen in my example below, you can see that I entered the student registration number, and it shows what books this student has out.

[[https://user-images.githubusercontent.com/104952542/187304876-b926b37f-a7b5-4d67-be7f-51ca5e543817.png|width=500px]]

I currently have it so that there is more than one type of book...


### Date _06/08/2022_
The 

### Date _12/08/2022_
here I have started working on the GUI of my program through Netbeans. I have realized that my GUI needs to be a lot more simple than I originally thought as we only have a short amount of time left and I still need to do quite a bit. currently, it looks like this: 

[[https://user-images.githubusercontent.com/104952542/187099725-2ae738c9-763b-4645-bc85-8935d57ff166.png|width=300px]]

which is still relatively simple but I have decided to redraw my GUI idea so now it roughly looks like this:

[[https://user-images.githubusercontent.com/104952542/187100354-3b825195-3764-4505-a719-1bb2ed81acdd.png|height=150px]]
[[https://user-images.githubusercontent.com/104952542/187100378-5b26ce0e-5814-420b-808d-d8ec42e1896a.png|height=150px]]
[[https://user-images.githubusercontent.com/104952542/187100393-716eac4b-8a0c-449b-8e15-90df0dc96c2c.png|height=150px]]

with the first one being my idea for a homepage, which has buttons on the bottom for all of them to navigate between tabs. and on the homepage, there will be buttons like return book and lend book and I might add some others. on the books page, the books would either be organized by type, alphabetical, or by issued school number. and the last image is of the people who lend books, it would be organized by year level and would either have their names or a picture of them and their names. the one not coloured in would signify which page you're on.

### Date _29/08/2022_
this is what the GUI looks like at current.

### Date _00/08/2022_

### Date _00/08/2022_

### Date _00/08/2022_