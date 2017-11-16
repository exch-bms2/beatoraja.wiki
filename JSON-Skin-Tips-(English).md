This page is an incomplete definition for beatoraja json skins, until a proper definition is made.<br>
I'll edit this page a lot; eventually it will look good I hope.<br>
I don't speak Japanese but I'll try to use mostly Google Translate-friendly English (after I've made the first draft).<br>

<h3>header</h3>
Skin type, resolution, and some other things are defined here.<br><br>
<pre><code>"type":2,
"name":"example",
"w":1920,
"h":1080,
"playstart":1000,
"scene":3600000,
"input":500,
"close":1500,
"fadeout":1000,<code></pre>
"type" - What kind of skin it is. 0 is 7k, 1 is 5k, 2 is 14k, 3 is 10k, 4 is 9k, 5 is select, 6 is decide, 7 is result, 15 is course result, 16 is 24k, 17 is 24k double.<br> 
"name" - Name of the skin that's displayed in skin select.<br>
"w" and "h" - Width and height of the skin. What resolution monitor the skin was made for. For example Remi-S is 640x480, WMIX is 1280x720 and LITONE5 is 1920x1080.<br>
"playstart" - Waiting time before the song starts, after the bms is already loaded. This gives the player some time to prepare.
"scene" - I don't know, so I use 3600000 because that's what the default skin uses.<br>
"input" - I don't know, so I use 500 because that's what the default skin uses.<br>
"close" - Waiting time after quitting out of a song before it actually quits out of the song. Notes keep moving, Keys and lasers work, but judges don't show up during this waiting time.<br>
"fadeout" - I don't know, so I use 1000 because that's what the default skin uses.<br>

<h3>property</h3>
custom "op"s are defined here.<br>
//explain what an "op" is<br>
//insert example here<br>
//explain example<br>
//list all possible options that can be entered in a property definition

<h3>filepath</h3>
//explain what custom file options are for<br>
//insert example here<br>
//explain example<br>
//list options you can use in defining custom file options, note things that do and things that do not work

<h3>source</h3>
//explain what sources are in skinning<br>
//insert example here<br>
//explain example<br>
//list options you can enter in source definition, mention wildcard ("*.png"), recommend using "words in parenthesis" for "id"s<br>

