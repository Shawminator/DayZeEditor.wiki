There Are Few tweaks we need to make to the vanilla files to allow the editor to serialize them correctly.
The first note is that the editor doesnt like any xml comments containing the -- characters.
so for example:-
<-- blah blah -->  this is ok and can be read in.
<-- -----blah blah----- -->  this is not ok, the editor will complain that you cant have -- within comments.

so you either have to remove the comment entirley(which in any case the editor doesnt save back comments anyway)
or just remove the - within the comments.

These may show up various of the mpmission xml files so just have a quick check over them with notepad++ and remove them.

The next issue is that in the contaminatedzones.json there is a value which equals true this need to be changed 1.

In the cfgeventgroup.xml there is a character error on line 198. the last number is 1.200l, this looks like 1 but is actually a letter l. 
Remove this from the number to leave 1.200 and save the file. this may have been fixed with the 1.19 update but its best to check just incase.

If using Namalsk missions, there may be two issues, first is within the weather file, this seems to have a comment on the first line, remove the comment or the editor will not be able to tell its a xml.
Second is the types in namalsk, there seems to be some hidden characters, maybe carraige return or end of lines that causes the editor to stop serializing them, when loading up the editor with a namalsk project you will get an error with a line number, ive found just recreating the type entry from the once above sorts this out, there may be 4-5 to fix so not many, think it starts arouns the fireplace class 

Once this is done, you should be able to load up your project.
