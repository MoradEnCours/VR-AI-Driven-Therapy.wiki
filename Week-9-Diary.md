## Progress So Far
* Resolved the build manifest issue (hopefully forever) !
* Added a VR environment
* Tried out ElevenLabs voice
* Added animations and tried male gender also (potentially could include a toggle in the menu to select between the male/female and later ask people in a questionnaire if they would prefer to be able to choose their kind of therapist - eg. gender/age/voice/personality)
* Added a simple UI to activate voice (will include introductory text and possibly what I might do is have a separate practise demo scene to help participants familiarise with the system)
* Considered the potential to have pre-recorded audio cues to fill in time while the API is processing the request

## Next Steps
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
* After discussing with Mathieu, I also agree it's like worth going through the process to get ethical approval as it will help me to fully appreciate the study's nature more in depth and what sort of interactions will happen during it (for instance, what if in the rare chance ChatGPT says something sensitive that triggers an individual !)
* Part of the challenge is finding the right research questions to ask and it's a balance between reading literature and reforming the research questions until we arrive at something which is well-defined and testable
* It's important to be aware that adding more variables makes things more complicated and that's why researchers break down research to test specific aspects of a design; too many variables and it can be very hard to control
* A questionnaire could be a simpler way to get users thoughts on if they would prefer such a system to provide optionality to choose which gender or type of therapist they would like
* The audio queue idea could potentially be a factor to consider in and of itself - within-subject design is preferred for this kind of research but meanwhile the more complexity and variability that gets introduced the more participants are required to get a fair sample size
* For a student project like this, 7-10 participants is all right (though more would be nice !)
* Background of participants due to ethics should be noted - for example, there's certain individuals who should avoid participating in this sort of experiment (eg. those with significant anxiety, stress, depression)
* Approval process is around 2-3 weeks - no worries, can use the time to refine the project
* Recording health data about participants might be an idea (eg. Mathieu mentioned having a wrist sensor already)
* [ChatGPT-Vision](https://twitter.com/i/status/1721705524176257296) looks very interesting (out of scope though) !
* Mathieu recommended considering a PhD and to discuss about it, as well as to possibly submit a paper to a conference that happens around March-April (though the deadline for PhDs is around end of January but it should be all right !) 