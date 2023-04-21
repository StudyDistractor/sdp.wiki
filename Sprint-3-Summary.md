# Individual
## Orélian

During this sprint, I have worked on Friends and Distractions features. I had to add screen to show your list of friend and add the possibility to add and remove friend to it. Also for the Distraction part, I had to add the possibility for a logged User to add feedback (A commentary of the Distraction), like or dislike and to see all the other feedback/like/dislike of the Distraction and see all of that in a new Screen.

During development, I had issue with the real-time update of the list of friend and the tag when added to the database. I talked about it with Willy about a solution but I didn't achieve to make it instantaneous. We will need to talk about it and find a good solution for this kind of issues.

I also did the pull review of Adrien and Willy, and also small one of Athena and Yohan. With Willy and Adrien, we were able to find compromise between use due to some conflict in our implementation. And we needed to do some refactor to avoid name conflict.

## Athena
During the sprint, my focus was on improving the Distraction activity page. I had to consider the placement and alignment of various elements, source icons that complemented the design and change different parts of the code and database as needed.

Additionally, I was also supposed to work on adding tests for the DistractionList component and moving it to the screens folder. However, I ran into an unexpected issue when I found out that Willy was also working on the same task. He finished before me, leaving me with some free time. I decided to use that time to implement feedback we received from the TAs, which took longer than anticipated due to a test that kept failing in CI but not locally.

Since I realized that the DistractionList component did not need much testing, I shifted my focus to adding tests for other parts of the code to improve test coverage. In the future, I will make sure to coordinate better with my colleagues to avoid this kind of overlap and make better use of my time.

## Willy
I worked on the distraction list the whole sprint. I first did a refactor to screen and improved the design a little bit, then I implemented a filter panel for the list aswell. It took me way more time that expected, because the logic was not easy for me. But once I figured it out, it was easy to test. 

We had a some coordination problems. My tasks were colliding with Athena and Orelian which required compromises. 

For the next sprint I think we should communicate more to help each other.

## Adrien

First, I had to refactor my last commit because it was lacking tests and the code was inconsistent (name of classes, non logic function, etc). Then I had to create the UserData class which took me much longer than expected as I was gone in a wrong direction and I did not respect the modelview principle. Finally, I did not manage to finish the google authentication as I was not sure how to correctly implement it within our project architecture

## Yohan
Very bad timing for me this sprint, so much so that I didn't finish in time for a merged PR. I did have time to make a draft, and to make all the conceptual decisions that will lead to a quality PR. You can see the new clean file hierarchy in my draft PR description. I tried to follow as closely as possible the MVVM paradigm. I'm glad I at least have the conceptual precise idea of how to make our project very very clean.

# Team summary (Scrum Master)

During this sprint, we were caught short by the return from vacations and the midterm. Therefore, we had some gaps in communication with the whole group. We managed to do our tasks almost completely, but there was a lack of coherence between different points developed during this sprint between the whole group. We are aware of this lack and it will have to be corrected. However, a good communication during the pull review and many points were clarified with the help of different group members and there was a good communication thanks to Telegram to make the pull request go well and efficiently.