
### Equipment

* [Zoom H5 Four-Track Portable Recorder](http://www.amazon.com/Zoom-H5-Four-Track-Portable-Recorder/dp/B00KCXMBES)  

[![Zoom H5 Four-Track Portable Recorder](https://images-na.ssl-images-amazon.com/images/I/71Efdq%2B6KrL._SY300_.jpg)](http://www.amazon.com/Zoom-H5-Four-Track-Portable-Recorder/dp/B00KCXMBES)  
* 3 of these [Giant Squid Audio Lab Omnidirectional Microphone](http://www.amazon.com/Giant-Squid-Audio-Lab-Omnidirectional/dp/B00HWMG44U)  

[![Giant Squid Audio Lab Omnidirectional Microphone](https://images-na.ssl-images-amazon.com/images/I/41nUpfYEjuL._SX300_.jpg)](http://www.amazon.com/Giant-Squid-Audio-Lab-Omnidirectional/dp/B00HWMG44U)  
* 2 of these [Rode VXLR Adapter for VideoMic Mini-Jack Female to XLR Male](http://www.amazon.com/Rode-VXLR-Adapter-VideoMic-Mini-Jack/dp/B000Y021NA)  

[![Rode VXLR Adapter for VideoMic Mini-Jack Female to XLR Male](https://images-na.ssl-images-amazon.com/images/I/510jfRwyToL._SY200_.jpg)](http://www.amazon.com/Rode-VXLR-Adapter-VideoMic-Mini-Jack/dp/B000Y021NA)  
* Spare AA batteries for the recorder, but probably best to power the recorder via USB cable to laptop or USB -> AC adapter (the recorder comes with the proper usb cable)
* [Higher performance SD cards](http://www.amazon.com/Transcend-Class-UHS-1-Memory-TS32GSDHC10U1E/dp/B008CVHLT2)
* Decent headphones or earbuds to monitor and check levels whenever you set up.

This is a fine setup for field recording (e.g., non-studio and where you're optimizing for maximum portability) for up to three people - you really need a dedicated microphone per person. The Zoom is 4 track but it only has three microphone inputs, so if you want four people, you either need to figure out how to let two of them share a mic, which you can maybe do with the zoom b/c it has built-in stereo mics, or get a recorder with 4 inputs. You could also try to place it between two people and the other two people would wear the lapel mics, but not sure how well this would work, could be awkward.

Another option is to look at a recorder with four mic inputs. I looked at the [TASCAM DR-70D 4-Channel DSLR Audio Recorder](http://www.amazon.com/TASCAM-DR-70D-4-Channel-Audio-Recorder/dp/B00OY6718K). It has 4 mic inputs and looks nice, though I haven't used it so I have no idea if it's suitable or not. If you got it, you would need to get 4 mics and 4 Rode VXLR adapters.

This portable [Zoom recorder](http://www.amazon.com/gp/product/B00DFU9BRK) has 6 channels and can take 5 mic inputs.

**Microphones**  
Audio people hate everything but especially any mic that costs less than $150 and I was strongly recommended to use the [Sanken Cos-11model# SACOS11DBPBK](http://www.bhphotovideo.com/c/product/621635-REG/Sanken_COS_11D_BP_BK_COS_11DBP_Omnidirectional_Lavalier_Microphone.html) but it's just way too expensive at $469 each. I think the giant squid mics are fine.

Microphones need to be powered and many can draw power from the recording devices they're plugged into. The giant squid mics use [plug-in power](https://en.wikipedia.org/wiki/Phantom_power#Other_microphone_powering_techniques) aka PiP aka bias power. The Zoom recorder can supply plug-in power through the mini stereo adapter on the existing built-in mic, but it only has plug-in power for one input. The other two inputs on the Zoom are [XLR](https://en.wikipedia.org/wiki/XLR_connector), which is why you need the Rode adapters. You'll have to set the Zoom to supply phantom power to both of those inputs, which the Rode adapters will convert to plug-in power. I was initially confused on this point because [Phantom Power](https://en.wikipedia.org/wiki/Phantom_power) (another way of powering microphones) is 48 Volts and plug-in power is 3 to 5 Volts, so powering a microphone meant to use plug-in power with phantom power would damage it. The Rode VXLR adapters, however, are built to convert phantom power to plug-in power, so I can confirm that everything is fine.

It's also helpful to use a [newsman's loop](http://blog.audio-technica.com/fred-ginsburgs-tips-rigging-lavalier-microphones/) also [maybe watch part of this video](https://www.youtube.com/watch?v=lJW0rvr8cY8) when attaching the mic to clothing to prevent the mic picking up the sound of the cord moving and banging around. 

If you're don't care about portability and are going to always be recording in the same space, you can get a conventional microphone like the [Shure SM58](http://www.amazon.com/gp/product/B000CZ0R42), along with [cable](http://www.amazon.com/gp/product/B001JI2KHS), [windscreens](http://www.amazon.com/gp/product/B005CERXFO), and [boom stands](http://www.amazon.com/Stage-Stands-MS7701B-Tripod-Microphone/dp/B000978D58/).  

**Placeholder for notes about levels when setting up microphones**  
And too high vs too low  

**Recording over Skype**  
Recording through Skype is a bit more involved. The approach described here creates separate recordings of each side of the conversation, which then have to be time-synced and combined in the editing process.  

To record your side of the conversation, use your normal hardware recorder (such as the Zoom) and the microphones you bought for it. Use headphones for the skype call so that you only end up recording your side of the conversation on your local recorder. You'll record your guest's voice via Skype on your computer. Yes, this setup seems insane to me too, but that's where we are.  

For your guest on the other end of the call, just ask them to do it in as quiet a place as possible and to use the Apple earbuds with built-in mic - it's not a fancy mic, but it's better than the mac built-in mic and should be an easier requirement than asking them to get a more expensive one. You can also ask them to use the voice memo on their phone to make a backup recording of just their side of the conversation (which is all it will hear if they're using the headphones), just in case.  

On the recording side, you need to redirect the audio output from Skype directly to the software you're using to record as well as to your speakers/headphones so you can hear your guest. One way to do this is with a tool called Soundflower, which appears to be abandoned but still worked for me on El Capitan. There may be other options but this was recommended to me by Ben, our sound engineer, and I haven't researched other options. The latest version, as of this writing, can be found here https://github.com/mattingalls/Soundflower/releases/tag/2.0b2 Download the Soundflower-2.0b2.dmg installer and, since it's not properly signed, you can only run it by control-clicking on it, choosing "Open" and then confirm by clicking "Open" in the dialog box. Soundflower doesn't have an interface or application to open, it installs a kernel extension which creates virtual audio devices which will show up in various applications. Yay, reboot.  

You'll also need the Audacity application to do the actual recording. It's free, you can grab it here http://www.audacityteam.org/.  

To configure the audio streams, in the Mac Finder, open the application "Audio MIDI Setup", which is in Applications -> Utilities. Click the "+" sign in the lower left-hand corner and choose "Create Multi-Output Device":  

![](https://s3.amazonaws.com/notationcapitalwiki/Create+Device.png)

And then make sure that "Built-in Output" and "Soundflower (2ch)" are both checked in the "Use" column:  

![](https://s3.amazonaws.com/notationcapitalwiki/Configure+Device.png)

Use the "2ch" device instead of the "6ch" device. "Drift Correction" seems to get automatically checked, I just left it that way and haven't really researched the implications, seemed to work fine.  

Control-click on "Multi-output Device" and select "Use this device for sound output" if there is not already a speaker symbol to the right of the Multi-output Device:

![](https://s3.amazonaws.com/notationcapitalwiki/SelectSoundOutput.png)  

Under "Multi-output Device" select "Soundflower (2ch)" and adjust the Master volume slider on the right to somewhere between 20-30% of maximum. Adjust this if the recorded audio from Skype is too soft or too loud:  

![](https://s3.amazonaws.com/notationcapitalwiki/MasterVolume.png)  

And make sure none of the boxes in the "Muted" column are checked.  

The final config should look like this:  

![](https://s3.amazonaws.com/notationcapitalwiki/FinalConfig.png)  

Option-click on the volume control in the finder to select output and input devices:  

![](https://s3.amazonaws.com/notationcapitalwiki/SystemSoundConfig.png)  

In Skype, go to Preferences -> Audio/Video and and change "Speakers" to "Multi-Output Device":  

![](https://s3.amazonaws.com/notationcapitalwiki/Configure+Skype.png)

In Audacity, go to Preferences -> Devices and in the "Recording" section, choose "Soundflower (2ch)" for the Device and set Channels to "1 (Mono)" for podcast recording:  

![](https://s3.amazonaws.com/notationcapitalwiki/Configure+Audacity.png)

Skype's audio will now be redirected directly to Audacity as well as output through the system's speakers so you can hear it. Use headphones (with our without a built-in mic) when you're using skype so your local recording setup doesn't pick up that audio.  

You can and should test your Skype recording setup ahead of time by either phoning a friend on Skype or by using an echo service. Skype provides an automated Skype account with the username "echo123" which you can call on Skype, it will speak some audio, let you record a message, and then play it back to you https://support.skype.com/en/faq/FA265/how-can-i-test-my-sound-is-working-properly. You can record yourself calling this contact, talking to it, and listening to the output. Through your headphones, everything should sound fine like a normal Skype call and you'll hear both sides of the conversation. When you play back your recording afterward, you should only hear the Skype side of the call and not what you said (until the service plays it back).  

This setup gets a bit more complicated if you have two people on one end of the Skype call. We had two people on the recording side and we got a headphone splitter, attached to the computer, so we could both use headphones to hear the guest, and then we both wore microphones attached to the local Zoom recorder.  

**Recording space**  
The short version is find the quietest possible space, a room with no windows and a door that closes and seals, and the fewest possible hard surfaces - carpeted floor, soft material on the walls and ceiling, etc. You probably won't find this room, but at a minimum, a room with no outside windows (especially facing the street), a door that closes, and as little foot traffic and conversation surrounding the room as possible.  

**Sound engineer**  
The best option is to find and hire a sound engineer who already has all the right gear, can come to each recording session and setup and mind the equipment, and then can also do the editing. They're not as hard to find as you might think, just ask people who create podcasts and feel free to avoid the advice of the macho ones who say you have to do everything yourself. You can do that, it's not that hard, but if you place any value on your time, it's worth it to pay someone to do it for you, it will save you many, many hours. There are excellent sound engineers out there who can record and edit a 60 minute podcast for ~ $300 - this would easily take us 6 to 10 hours.

**Editing**  
You really don't want to do this, it takes many hours and is the most time-consuming aspect. The best free audio editing software is probably [Audacity](http://www.audacityteam.org/), it's fine and widely used. [Adobe Audition](http://www.adobe.com/products/audition/features.html) is a commercial option and [Pro Tools](http://www.amazon.com/gp/product/B00VXO7WB2) is the pro shit. Find someone you can hire to do this part for you, it's worth the time saved and a good editor makes a huge difference - they can salvage poor quality recordings, get rid of all the "ums", fix levels, and export the proper quality and settings for podcast consumption.  

### Hosting  
Before you can submit to iTunes you need to get a podcast host. Hosting is kindof a pain in the ass. iTunes doesn't host any files, so you have to serve the files from somewhere else and you have to generate a valid RSS feed for iTunes to consume. I looked at [libsyn](http://www.libsyn.com/plans-pricing/), you could start with the 250Mb (of storage) plan for $15/month, but that's probably only adequate for around 6 podcasts of ~45 minutes each, so you'll exceed your storage relatively quickly. Libsyn is full-featured, but their interface is ... I ended up switching to [Simplecast](https://simplecast.com/) and so far like it much better. You can also host exclusively on [Soundcloud](https://soundcloud.com/) and [submit to itunes from there](https://on.soundcloud.com/creator-guide/podcasting), the podcasting tools just don't feel as developed/granular here. Some other hosting options are [listed on the Apple site](https://itunespartner.apple.com/en/podcasts/partnersearch).

### Distribution  

**iTunes**  
When planning for your podcast launch, you should know that Apple has to approve every podcast and it can take up to **14 days**. To submit a podcast, sign in to Apple's hilariously neglected [Podcast Connect site](https://podcastsconnect.apple.com/) using your AppleID. I was concerned about attribution - e.g., I wanted it to be attributed to "Notation Capital" in the iTunes store and not simply Alex Lines, so I wasn't sure whether I should use my personal AppleID or if I needed to create a new "Notation" AppleID, etc. Short version is that it doesn't matter, any AppleID is fine plus creating a new AppleID is the worst and it isn't even valid until you've associated it with a valid credit card and I think actually made a purchase in the iTunes store, so ... ugh.

The Apple Podcast Connect site is one of the least helpful sites you'll ever use, good luck. Give it the URL of the RSS feed that you get from Simplecast, Libsyn, etc. Ours looks like http://simplecast.com/podcasts/1998/rss and then they'll take some time to approve it.

When ours was finally approved (took about 3 days), no episodes showed up, even though I had uploaded one and it did appear in the RSS feed. I tweaked a bunch of things and waited a couple of days but they still didn't show up. At that point I decided to switch from libsyn to Simplecast and then the episode finally showed up. I don't think it was libsyn's fault, but maybe the RSS feed was cached or something, who knows! But maybe don't upload any episodes to your hosting provider until the podcast gets approved and shows up in iTunes and then upload a new episode.  

I was also concerned about episodes getting approved and showing up in the iTunes before I was ready to announce them, etc. Don't worry about it, iTunes podcast is a blackhole of content, the chances that it's going to be found by anyone without a crazy amount of promotion from you are very low. You are able to Hide/Unhide episodes in the Podcast Connect interface, but even that can take 24 hours to take effect.

iTunes ranking in search results is one of those topics people spend a lot of time whispering and speculating about. Current consensus seems to be that it's important to launch with 3 episodes, get lots of people to review and rate it (5 stars only), and to keep up a regular, preferably weekly schedule of publishing new episodes.

[iTunes Podcast docs](https://itunespartner.apple.com/en/podcasts/faq/Getting%20Started_Podcast%20Basics)  

**Other platforms**  
Obviously iTunes is the most important, but iTunes podcasts are not accessible to Android, and you may as well think about desktop web since it's easy enough to publish to.

**Google Play**  
Publishing to Google Play is straightforward and makes your content easily available for Android users. You just supply the RSS feed from your hosting platform. The approval process took a day or two for us. You can publish here https://play.google.com/music/podcasts/publish and the final product [looks like this](https://goo.gl/app/playmusic?ibi=com.google.PlayMusic&isi=691797987&ius=googleplaymusic&link=https://play.google.com/music/m/I4z2oewtdqy4i7tahrov3lxvd4y?t%3DOrigins_-_A_podcast_about_Limited_Partners,_created_by_Notation_Capital).

**Soundcloud**  
Publishing to [Soundcloud](https://soundcloud.com/) is straightforward and makes your content available on the web and easily embeddable.

**Other**  
There are a handful of other platforms, such as [Stitcher](http://www.stitcher.com/) and [Pocket Casts](http://www.pocketcasts.com/), which mostly power native apps, which you can publish to for people who are loyal to those apps, and also generally get you distribution on Android and iOS. I think they're probably too small to bother with, but publishing to them is easy enough.

You can submit to Stitcher [here](http://www.stitcher.com/content-providers.php) (there's a short approval process), final product [looks like this](http://www.stitcher.com/s?fid=90185&refid=stpr).

You can submit to Pocket Casts [here](http://www.pocketcasts.com/submit), no approval process, final product [looks like this](http://pca.st/h8y9).

I didn't look much into distributing via Audible. It's a real platform, though more focused on paid content http://www.audibletrial.com/Information.aspx