# EarWig
##### A linux developed but multi platform music player, with a focus on easy ID3 tagging and editing, as well as file features like moving, copying and deleting. 

---

NOTE: There is additional information that complements this overview doc from a Claude chat that can be found here: /Users/paulhayes/code/AI/earwig_player/earwig/docs/earwig_handoff.md. This doc works alongside that and using the info here and the handover and from using the $grill-with-docs skill we will start to make a broad epic plan, with each epic being broken down further into detailed sprints. 

---

### Why EarWig?
I have recently moved over to Linux as my daily driver and have a windows partition with nothing but my Traktor dj software on and that is ONLY used for djing now. For organising playlists and going through tunes that means I have to boot into the windows side of things and do all my ogrganising on a partition with no internet and ONLY traktor as the means of doing this. Somtimes I want to keep working in Linux and also go through some tunes. Sometimes I want to just quickly blast through a folder of tunes I have just to trash the ones I know I dont need. Sometimes I need to juggle around the file locations of songs and put them in more relevant folders. Sometimes I need to bulk edit MP3's and change all of them to a set genre, or set album. For things like that I could use Mp3 Tag & Rename but I dont want to reinstall that on windows. 

I wanted to make one program that combined these features in a lightweight package. Tune auditioning, tag editing, and deleting/moving. Nothing more than this, no fancy visualisers, or unnecessary features. Lean and mean. Only things I need/use, and nothing else. This is a project primarily for me, but it will be FOSS and if anyone else finds it useful then great. But I will not be trying to cram features in this, or take feauture requests. I will happily squash bugs, but this project will have a specific focus, and it will do only that and do it well. So far I have found no project on linux that combines all these features in an attractive looking UI - so that is what I will do.

### What is EarWig?
EarWig is a simple, lightweight music player built primarily for the linux platform but will eventually be cross platform. It comprises of 3 main parts:

#### The Player
- A music player that opens on double click of any relevant audio file (MP3/4, AIFF, WAV etc). You can alos right-click an music folder and choose 'open in EarWig'. The UI will mainly Portrait (from top to bottom). However it WILL be resizable and at a certain breakpoint it will become more landscape oriented (left to right). The EXACT layout and breakpoints TBD.
- LAYOUT- From top to bottom (or l-r). It will show the track artwork (if there is any), a waveform of the track playing which will be clickable to jump to any part of that waveform, and then: Track Number / Artist / Track Title / Album / Comment underneath, all of which will be easily editable by clicking in the relevant field, changing the content and then pressing enter or clicking anywhere else. Any changes made here are made to actual ID3 tags of the file in qesions. Underneath this will be the usual controls: play/stop next track, previous track, volume, delete (Which will move the track playing to the trash and start playing the next one if multiple tracks have been loaded up).
- If a folder is dropped onto the player then the tracks will be loaded up to be played one after the other. These tracks will also appear in the library window (more on that later)
- Artwork inspirations will be stored in earwig/docs/ui_examples and the artwork/UI decisions will be delved into and finalised in Epic 01.
- Extra ID3 tag fields can be added in a preferences section. Initially it will be simple and will feature only the details above, but the user can add any editable ID3 tag field into the player that they want to. 

#### The Library
- EarWig is not trying to replace something like iTunes. It is not designed to be a massive library holder. Its designed to go through individual tracks or a folder of tracks. By default the library will be closed but can be opened to the right (if portrait mode) or underneath (landscape mode). Intially the library will only show the tracks that are currently loaded up to be played. If the user has double clicked one track only, then the library will show just that track. If the user has dropped a folder of tracks on the player than the tunes in that folder will appear, one after the other. If a user has dropped a folder with OTHER sub folders of tunes, then the library will ALSO show the folder tree window to the left of the files. The folder tree will behave like windows explorer with chevrons to expose the subfolder. Initially ALL tracks will be shown in one long list, but if a user clicks into a subfolder in the folder tree then only the tracks that appear in that subfolder will appear in the library screen.
- Clicking around the folder tree's will be good way of seeing what files are in each folder, auditioning files in certain folders to see if that fit there, and dragging and dropping them into other folders if they are better fit elsewhere. 
- When closing EarWig it will remember the current library set up and will reload it on next launch. Unless you switch this option off in preferences. Also if you click a file and open it that way then the library is cleared. 
- The file tree is off by default, but it can be opened via a toggle in the main library window. If you are viewing just one track then the library will just show the parent folder that contains that track. If that parent folder has a LOT of other tracks then clicking the parent folder will expose all the tracks in that folder into the library window. If that folder isnt clicked then only the currently loaded/playing track will be shown.
- When hovering over a track in the library window , two buttons will appear (exact placement of each TBD):
  - trash icon to delete the track, which will stop the track currently playing (if it is), bring a up modal confirming that this will move the track to the trash (the modal will have a checkbox to 'dont show this again'), will delete/move to trash that track from the libary window and the hard drive, and start to play the next track. Often times I have downloaded 100+ tracks and I want to really quickly pass through them and delete straightaway the ones I KNOW I am not going to want. I want this process to be quick and simple. 
  - chevron to open up a MUCH more detailed ID3 tag section underneath the track playing (earwig/docs/ui_examples/tag_view.png as an example). The user can add whatever extra information they want here, and the click the chevron to close it up again. 
- There should be an option to go a folder up within the folder tree panel. 
- More features to be settled / TBD

#### The ID3 Tag Editor
- This will live in the same screen as the library but will be accessed either as vertical tab (a sidebar on the library panel could have 2 options: library / tag editor) or another way yet to be decided. When the editor panel is available then you will have the option to bulk edit any files within the library that are SELECTED (by shit-clicking or any of the usual ways a load of files can be selected).
- Bulk actions include:
  - Write a certain ID3 tag to ALL selected files (eg: make all selected files have the same ARTIST name that is entered into the artist field)
  - Write ID3 tags to all the selected files extracted from their filename. 
  eg, if a load of files are called 
    01 - artist - album - track
    02 - artist - album - track
    03 - artist - album - track
  then using a wildcard matching pattern of $track_number - $artist - $album - $track, the ID3 tags will be written based on the matching pattern. Simlarly if they are all named 01_-_ARTIST-TRACK then that would be written $track_number_-_$artist-$track and that would end up with the track numbers, artist and track name written. Additional tags like Album would not be able to be extracted from that. Also if you want to IGNORE a field you use a flag 'null' (or something similar), so for 01 - artist - track if you dont need the track number you can just put $null - $artist - $track and that would write only Artist and Track to the ID3 tags.
  - Write filenames from the ID3 tags. I personally like ALL my tracks to follow {nn} - Artist - Title (when coming from a clearly marked album) or simply Artist - title when it is just a random tune that doesnt belong in any album. Most MP3's I download are rarely in this format. I want a feature that once I have finished going through a folder and all my ID3 tags are how I want them I can then choose to bulk rename them all based on the ID3 tag. So you can highlight the files, bulk rename and for the matching pattern put something like `$trackNumber - $artist - $title` and it will rename everything to `{nn} - artist - title`. If you dont like spaces then put `$track_number-$artist-$title` or underscores `$trackNumber_-_$artist_-_$title` or format it however you like. I want this to be quite versatile and powerful. 
- These are the ONLY 3 tagging features I want. Everything else is overkill. 

 
### What's wrong with existing solutions?
- Most music apps I have found on linux simply do not combine these features. Almost all are either WAY overboard in their feature set to the point of them being confusing, or too simple. Similarly with customization, either you can customize EVERYTHING a million different ways, or you cant change it at all. Also almost ALL of them look BAD. I want this to look modern and sleek, do the things I mentioned above and do them well. The user can customize which fields are shown in the player, but not change its layout or reorganise things. I want my app to clear in what it does, and not require any major handholding or explanations. 


### Your ideal workflow — walk me through a typical session, from opening the application to finishing.

- I have downloaded a massive disco folder from a friend. It has a bit of everything from old stuff, disco edits, modern house-disco and afro-disco. There is also a lot of junk in here. Within that folder I make 3 new ones: /old-classic-disco /modern-edits-house /eclectic-world.
- I now drag that folder into my open EarWig, (or just right click and choose open in EarWig). The folder loads, the first track starts playing.
- Because the last time I used EarWig I had both the library pane AND the file tree side panel open, these open again, and show me the complete list of files in the disco folder in filename a-z order, and it also shows me the parent folder that these are in along with my 3 new sub folders in the file tree panel. 
- All these disco tunes came from friend Si, so before I do any editing I select all the tracks, choose 'bulk edit tags' and make them all be from an album called 'Si's disco tunes'
- I now start to go through the songs one by one. The first one is naff, as is the next 5 so I click the delete button in the main player view and it just moves them to trash, removes them from the library view and loads the next one. 
- Track 6 is ok, but I am not sure, I click on the comment section in the main player and type 'potential - give it another listen', I then drag the file from library into the /old-classic-disco folder. Moving it might stop it playing, if so then thats fine, if it can keep playing then good. The key thing is that it DOESN'T upset the play order and the next track played is the next one in order from the original disco folder
- Track 7 is a banger. I write 'DEFINITELY KEEP' in the comments, click the rating up to 5 star (I have chosen to add a star rating section in the main player). I move the track into /modern-edits-house folder
- I repeat this process one by one through the tunes. Some of them I notice some typo's in the artist or the title, so I correct these in the music player id3 fields. 
- When it is all done I have kept about half, and these are all now in more specific sub folders. I will now - at some stage - load up traktor and go through them each folder more closely, write more detailed comments and put the individual tracks into specific playlists. 

### Must-have features
- the feature set described above is pretty comprehensive. There is not much more to add to that. 

### Must-have features
- _maybe_ file conversions (WAV to FLAC). But not sure I want to get into all that

### What EarWig will deliberately never do
- It will never be a major library player. It wont make you playlists. It wont export audio or burn you cd's. It wont make rekordbox exports for dj's. Its will have a light footprint and is designed purely for auditioning tracks quickly, adding tags, writing files from tags, quick deletion and easy moving. 


### Design philosophy — how it should look, feel and behave.
- I want it to have colour. ALL the linux players are SO dull! (Fooyin being a case in point). There are already some ideas in earwig/docs/ui_examples but if I had to pick one good example as a base to build on it would be earwig/docs/ui_examples/clean_example.png. This is early days though and we will deep dive into the UI with much clearer examples and direction during Epic 01

### Technical preferences and constraints
- This is for me on Linux so that is the original target. Multi-platform to come later. Take what we can from Fooyin (/earwig_player/fooyin) so we are not reinventing the wheel. However if we feel that we are better writing it from scratch in something like Rust then lets do so. This tech stack or way of developing is new to me (I am from a React/Frontend background) so I am not married to any particular language or way of approaching this. 
