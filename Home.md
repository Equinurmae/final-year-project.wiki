# Final Year Project - _Plotter_
For my final year project, I want to create a tool that will be used by writers to help when creating **narrative prose**. The most appropriate ways to do this would be to develop a _Google Docs plug-in (Google Workspace add-on)_ and a _Microsoft Word plug-in_.

My initial idea was to write something that detected **purple prose**. This is a vague place to start, however, so after talking with writer friends I've come up with a more concrete plan. The main takeaway is that they want something _non-intrusive_, so all of the features should be configurable and turned off by default.

## Stage One
* ~~Create a basic _Google Workspace add-on_~~
* ~~**Structure tracking**~~
  * ~~the user can enter a desired total wordcount~~
  * ~~the user can choose from a list of pre-set novel structures (i.e. three-act structure, four-act structure, save the cat)~~
  * as they write, ~~the plug-in will calculate the current word count / desired word count and display the corresponding section of the structure (i.e. 50% should be the midpoint etc.)~~
* **Integrate outlines** with the structure tracking (an outline is a plan for a novel)
  * once they've chosen a structure, the user will be able to add text to each structure section corresponding to the outline
  * the corresponding section of the outline will then be displayed along with the section of the structure
* Calculate a **pacing score**
  * ~~initial thoughts are to do this by looking at sentence and paragraph length, sentence complexity~~ and dialogue ratio
* **Integrate pacing score** with structure tracking - NOT SURE IF THIS MAKES SENSE ANYMORE
  * e.g. in the rising action leading up to the midpoint, the pacing score should be increasing, and flag this to the user
* ~~Calculate a **readability score**, using a more advanced metric than the Automated Readability Index~~

## Stage Two
* Add **point of view (PoV) detection**
  * the simple version of this would have to work with _3rd person_, so the PoV character is named in the prose
  * one way this could work is a more supervised method, so the user selects a block of text or a section and manually inputs who the PoV character is, then the software highlights sentences that break PoV
  * detecting **breaking PoV** would probably involve looking at the subjects of sentences, deciding whether they're a character (i.e. a proper noun) and looking at the verb--so-called _'filtering' verbs_ filter the prose through a character's experience (e.g. seeing, thinking, realising), so these verbs are likely to indicate a change in PoV
  * an extension to this would be to make it work with 1st person and 3rd person where the character is unnamed, i.e. the PoV is a pronoun
* Add **graphs** for the various features
  * ~~e.g. pacing over the length of the document, readability over length,~~ PoV over length
* Add customisation to the graphs, as well as saving and exporting
* ~~Create a _Microsoft Word_ version of the plug-in~~

At this stage I did consider writing detectors for _overuse of adjectives, adverbs and passive voice_, but software already exists that does this, so I believe it would be more appropriate to focus on calculating different scores about the prose. A suggestion I could develop, however, is a button that just _highlights_ adverbs etc., leaving the user to manually check them.

## Stage Three
* Use **sentiment analysis** to approximate the mood of a scene
  * one issue will be whether the Twitter datasets will map onto narrative prose
  * if they don't map, will need to see if it's possible to get a new prose dataset
  * if it's possible to obtain a new dataset, it might be possible to expand the sentiment analysis to classify more moods than just positive and negative