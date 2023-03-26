
-	This is my own personal app I use to create a generic backup of things I keep in my Evernote account.
-	I use it happily all the time. It gives me piece of mind. It doesn’t crash or have any unexpected behavior for me. But my use cases are always wildly divergent from what a normal person may do. So it may actually not be to useful for you.
-	This code might be a good starting point to doing something more useful with ENEX exports. Feel free to use any of the code here for any reason.
-	Things that I don’t care about and should cause you to move along if you do care about them
o	It not being useful to you. 
o	To cumbersome to use.  
o	Someone else may have done it better
o	You may feel that the native export functionality  is just fine and you have no idea why anyone would want to do things this way
o	The code may seem idiotic and not use the one true bracket code formatting style you adhere to.

1.	I use the evernote legacy client to create .ENEX backups of everything in my account.
a.	Legacy allows you to export large numbers of notes where as the new electron client does not. 
b.	https://help.evernote.com/hc/en-us/articles/209005557-Export-notes-and-notebooks-as-ENEX-or-HTML
c.	https://evernote.com/blog/how-evernotes-xml-export-format-works/

2.	This is an XML format that keeps a lot of things in base 64, which is fine but not usable as a real useful backup. 
a.	I wanted a folder structure I could browse around in.
b.	 Even the HTML export options in the Evernote client don’t create a real good way to do this. They seem to put everything in one large html file. I can’t really remember why it wasn’t sufficient for me but it wasn’t. 
c.	 And most importantly, they don’t maintain any kind of folder structure.


3.	This rough code I use does this but requires tagging to accomplish it. 
a.	In every folder, every note must be tagged with the same notebook tag that is prefaced with “ZZ_” . Yeah this is a lot of initial overhead. I haven’t found a better way to do it. And now that I have, it’s easy to maintain as I create new notes. 
b.	For example, every note in the Quotes2 notebook needs the tag “ZZ_Quotes2”. This will be the cue the code needs to create a folder for the Quotes2 folder. All Notes with this tag will be stored under the Quotes2 Folder.
![image](https://user-images.githubusercontent.com/25037992/227803944-0a70d97c-7565-41ce-8627-3f74dd5b645d.png)
