# Final Year Project
For my final year project, I want to create a tool that will be used by writers to help when creating **narrative prose**. The most appropriate ways to do this would be to develop a _Google Docs plug-in (Google Workspace add-on)_ and a _Microsoft Word plug-in_.

My initial idea was to write something that detected **purple prose**. This is a vague place to start, however, so after talking with writer friends I've come up with a more concrete plan.

## Stage One
* Create a basic _Google Workspace add-on_
* **Structure tracking**
  * the user can enter a desired total wordcount
  * the user can choose from a list of pre-set novel structures (i.e. three-act structure, four-act structure, save the cat)
  * as they write, the plug-in will calculate the current word count / desired word count and display the corresponding section of the structure (i.e. 50% should be the midpoint etc.)
* **Integrate outlines** with the structure tracking (an outline is a plan for a novel)
  * once they've chosen a structure, the user will be able to add text to each structure section corresponding to the outline
  * the corresponding section of the outline will then be displayed along with the section of the structure
* Calculate a **pacing score**
  * initial thoughts are to do this by looking at sentence and paragraph length, sentence complexity and dialogue ratio
* **Integrate pacing score** with structure tracking
  * e.g. in the rising action leading up to the midpoint, the pacing score should be increasing, and flag this to the user
* Calculate a **readability score**, using a more advanced metric than the Automated Readability Index

## Stage Two
* Use **sentiment analysis** to approximate the mood of a scene
  * one issue will be whether the Twitter datasets will map onto narrative prose
  * if they don't map, will need to see if it's possible to get a new prose dataset
  * if it's possible to obtain a new dataset, it might be possible to expand the sentiment analysis to classify more moods than just positive and negative
* Create a _Microsoft Word_ version of the plug-in

At this stage I did consider writing detectors for _overuse of adjectives, adverbs and passive voice_, but software already exists that does this, so I believe it would be more appropriate to focus on calculating different scores about the prose.

## Stage Three
* 