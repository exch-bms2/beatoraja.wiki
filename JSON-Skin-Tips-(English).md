This page is an incomplete definition for beatoraja json skins, until a proper definition is made.<br>
I'll edit this page a lot; eventually it will look good I hope.<br>
I don't speak Japanese but I'll try to use mostly Google Translate-friendly English (after I've made the first draft).<br>

<h3>header</h3>
Skin type, resolution, and some other things are defined here.<br><br>

<pre><code>"type":0,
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
"op" probably stands for "option".<br>
op's are either true or false.<br>
Custom op's range from 900 to 999, below and above that are already in use by the game.<br>
op's are used to determine whether something should or should not be rendered in the "destination" section.<br>
It will also be possible to use them in the "image" section" in the future, but that's complicated so I'll write about it later.<br><br>

<pre><code>"property":[
	{"name":"fast/slow", "item":[
		{"name":"off", "op":901},
		{"name":"on" , "op":902}
	]},
	{"name":"bga", "item":[
		{"name":"on" , "op":905},
		{"name":"off", "op":906}
	]},
],</code></pre>

"name" - Name of the option that appears in skin select.<br>
"item" - inside the [] are the things that will appear in the drop down list.<br>
"name" (inside "item") - what you see in the dropdown list.<br>
"op" - which op gets set to true when that option is picked; all other op's in "item" are false.<br>
You can put as many things as you want in "property" and as many options as you want in "item". This example has only two but the possibilities are endless. Not really endless: the lowest op you can use is 900 and the highest is 999.<br>

<h3>filepath</h3>
Custom file options appear in skin select like property options.<br>
They allow the player to pick from a list of images. It's an easy way to have different optional textures, for example notes or lasers.<br><br>
<pre><code>"filepath":[
	{"name":"note", "id":"idlaser", "path":"notes/*.png"},
	{"name":"laser", "id":"idnote", "path":"laser/*.png"}
],</code></pre>
"name" - The name of the setting you see in skin select.<br>
"id" - The id of the "source" that this option is linked to. You can use numbers for id's but I think it's good to use words in parenthesis. I like to name my id's "idsomething", so that it's easy to recognize anywhere that it's an id and not for example an image. <br>
"path" - The path of the image file. For "filepath" always use wildcard ( * ), so it will list every file that matches in front of and after the * sign. You can use for example note_*.png, and it will list every file that starts with "note_" and ends with ".png".<br>
Always put "name" before "id" in "filepath"; Sometimes it doesn't matter but sometimes it crashes when you do it the wrong way around. At least in my experience.<br>

<h3>source</h3>
//explain what sources are in skinning<br>
//insert example here<br>
//explain example<br>
//list options you can enter in source definition, mention wildcard ("*.png"), recommend using "words in parenthesis" for "id"s<br>

