# Changes from Google Code

Here's a list of commit messages from when this project was on Google Code.

---

## Build date: 2010-10-28

Netbeans project file. If you just want to run the .jar file, go into
YSChat/dist and run YSChat.jar
STATUS: GUI almost finished. You may have some problems when first starting the
program up, since the file paths are set to my computer.

---

## Build date: 2010-10-29

Some updates:
    I have changed the player list to a table and added a [Server Info] button
to the right of the map label. With this, you just click the button and it opens
the server information (vince's php script) of the server you have selected (w/
combobox).
    I have also created the applet version of YSChat; this can be run by opening
up applet.htm in the YSChat folder of the zip. This is a client-only version of
YSChat, for use on web servers.
    I have created a config-file system to store all the YSChat settings in one
place. The file, named yschat.cfg, will be loaded if it is in the same directory
as the .class files. I will change this later so it will load the cfg that's in
the same directory as the jar file.

TODO:
    Start work on actual yschat client (i.e. connecting, logging in, etc.) ->
maybe you can help with this Vince? (if you know Java socket stuff)
    Complete testing of GUI and fix cfg loading methods

---

## Build date: 2010-10-30

More updates:
    YSChat now can connect to a server!!! It will login, get the map, and get
the number of players, then update the player-list with the # of rows as the #
of players. If you enter a message in the box below the output pane, the message
will be sent to the server. This is just plaintext for now, I will add the
handling of YSChat chat commands (/com, /exit, /refreshlog, etc.) and variables
later. Note that this only allows sending messages to server, no receiving of
messages yet.
    I have fixed the config generation script, so Options-> "change the YSF
path" will change the config file to reflect the change. Also, if no cfg file is
found, the "change the YSF path" dialog automatically comes up, and it will save
a new config file automatically. The config file will be stored in the same
directory as where the .jar or .class was ran from.
    I have converted ysc_colors.txt to a CSS file to be used with the new log
function and the JEditorPane.

TODO:
    work on player list function in YSChat class; actually list players, not how
many
    Create a listener Thread to listen for incoming packets, and a 30s Thread to
keep the connection active
    Work on parsing output (coloring, functions, etc.) and log output using HTML
and CSS; done with JEditorPane
    Fix importing the CSS file into StyleSheet (currently gives
java.lang.NullPointerException)

---

## Build date: 2010-10-31

Big updates!
    The chatbox(JEditorPane) in the GUI now works! When you send a message, or
yschat receives a message, it will print it to the chatbox. There is no color
support yet, this will be added later. On connecting and disconnecting to/from a
server, YSChat will output the same messages as the Python version. Currently
the JEditorPane is using plaintext, but later I will add HTML support, using CSS
for coloring.
    The YSChat client now listens for incoming packets, and acts accordingly to
them. If it is a playerlist, then it updates the playerlist with that data. If
it is a chat message, then it interprets it and acts accordingly; /listusers now
works because of this. It also keeps the connection alive by requesting the
userlist every 30s, preventing inactivity disconnections.
    The playerlist now gives the ID, username, and IFF of each player. This is
updated automatically every 30s (see above) and can be updated manually by
entering '/list'. If you find any bugs with the player list, let me know. It
should work, but maybe there is a problem if the user is disconnected by the
server, or a problem with updating the table.
    The interface is now even better. I have grouped it into 3 different panels;
each one has a specific part of the dialog. The top panel is all the buttons,
input boxes, etc. The left panel is the playerlist table, which can be resized
or hidden. The right panel is the chat input/output, which will resize
automatically when the window is scaled. The size of the left panel will also
resize automatically. The three checkboxes in the left panel do not work yet,
they are to be implemented after all the major functions are done.

TODO:
 - add colors and html to message output box (JEditorPane)
 - IP combobox gets values from serverlist RSS feed
 - "About YSChat" dialog box closes on pressing "OK"; currently closes on X

I HOPE YOU ENJOY YSCHAT [JAVA EDITION] VERSION 0.5!

---

## Build date: 2010-11-04

Version 0.6 released!

Changes:
    Now uses HTML and CSS to display the chat messages. To change the color
scheme, edit the ysc_colors.css file. Also, if you send a chat message like
"</span>[insert custom html here]<span class="">" YSChat will interpret that as
HTML, so this can be used to display server websites in IFrames with HTML.
    Along with the HTML part, it now saves the logfiles to the hard drive, and
loads up the one that YSChat was using on that day (or creates a new one) and
starts adding to that. For the applet, there is a logging feature as well. The
logs are saved to the directory the applet is in. This is so web-admins can
check to see if the applet is being abused, and who has used it, among other
info.
    YSChat now gets the IP addresses from the online YS serverlist by default.
If that is offline, or you are not connected to the internet (why you are using
YSChat I don't know), YSChat will try to load the ip address list from your YS
directory. Note that YSChat does not use the ".../My Documents/YSFLIGHT.COM/"
directory by default, but where YSFlight is installed in. However, since I
currently do not use any other folders besides the ./config folder, you can
change it to your My Documents/YSFLIGHT.COM folder, and it should accept that
(may change in future releases).

TODO:
    Add server support (autoserver, map voting, etc.) to YSChat; to be decided
if this feature should still be implemented
    Make sure all chat commands work, possibly add new ones?

To keep this project going, I need feedback with problems, solutions,
suggestions, or anything else that can make this better than the old YSChat. You
can report issues on the Google Code site for this project
(https://code.google.com/p/yschat-java/) or discuss the project in general in its
YSP topic: http://www.yspilots.com/yspf/viewtopic.php?f=7&t=3143

---
