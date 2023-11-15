## Progress So Far
* Resolved the build manifest issue (hopefully forever) !
* Added a VR environment
* Tried out ElevenLabs voice
* Added animations and tried male gender also (potentially could include a toggle in the menu to select between the male/female and later ask people in a questionnaire if they would prefer to be able to choose their kind of therapist - eg. gender/age/voice/personality)
* Added a simple UI to activate voice (will include introductory text and possibly what I might do is have a separate practise demo scene to help participants familiarise with the system)
* Considered the potential to have pre-recorded audio cues to fill in time while the API is processing the request

## Next Steps []
* Refine the project and make sure it can run and perform as expected as the API sometimes bugs out (no response after transcription for example)
* Start looking into getting ethical approval
* Review literature notes and research questions
* Start considering experimental design and what data to capture
* Ensure the the headset can connect to the university's Wi-Fi

## Questions or Blockers
* The ethical approval sheet looks fine overall
* How long might be reasonable to have an experimental session run for?
* Noticed that sometimes the credentials need to be added in again as the config seems to forget - wondering what might be causing it, possibly a versioning issue? (Update - so far I haven't noticed this issue since updating the version of the API but this remains to be seen)
* Since the API can take a while to respond, I'm thinking about having a mix between pre-recorded audio which get triggered to play if Wit AI's transcription detects it (eg. "Did you hear what I said?" -> "Sorry, can you repeat that again?" | Basically keep people aware of progress status)
* Also, I am thinking of displaying the response text as well in the UI (usually, it appears quicker than ElevenLabs' audio gets transmitted) - this makes me wonder about a possible scenario if individuals might not want an embodied therapist so much as to just be immersed a VR world and use the generated voice to help as part of a mindfulness exercise - like how would that affect perception of the delay since there's no frozen individual waiting for a response from but instead the individual spends time meditating (so possible RQ here could be preference between therapist and no therapist)?
* One possible metric to measure for is frustration with the system !
* Graphics on standalone looks okay; not the best but performance-wise it's fine and aligns with most other apps on the Quest 2
* Due to considering to allow the option to choose preference of therapist in the menu, I'll likely download audio files for the pre-recorded samples and store them in separate folders

* Also looked a bit at Nvidia Omniverse due to interest in what character rigging is like (I don't think it's feasible with this project considering it was challenging to run it on desktop even)
* Wondering about the idea before to submit to a conference (courses like RMT, PH make me interested to consider a PhD in this sort of domain !)


## Meeting Notes
