# Individual
## Orélian
During this spring, I worked in coordination with Yohan to implement the offline mode of the application. We spent a lot of time together to find a good solution for this problem. Among other things, we tried out several libaries for the local storage, such as Kottage, before settling on Room after several unsuccessful attempts. Even after signing on to Room, we had many mysterious and incomprehensible problems due to conflicting versions of dependencies. Finally, we've managed to move towards implementing offline in the least intrusive way possible, so as not to disturb others on their own tasks. The best compromise solution was to implement middleware on the firebase services, which takes care of storage when the application is online. With this solution, we can implement each firebase service with a simple middleware without touching the existing code base and thanks to this, testing can be carried out only on the middleware, which provides very good code coverage solution.

In parallel, I reviewed Willy and Adrien, who did a great job on their tasks and only needed minor corrections. We also had to explain our offline plan so as not to create avoidable conflicts.

I also discussed with Athena adding feedback to the user when he's offline, but as discussed on my pr, this addition would have drastically lowered the code coverage that had to be kept as high as possible due to our inability to find a way to explain to the test to put the phone offline. Once again, with the time we had available, we tried to find the best compromise solution.

## Athena
During this sprint, my primary focus was on extending the tests of our app to achieve a target coverage of 80%. However, a significant challenge we encountered was the limited availability of time. The sprint's deadline was unexpectedly pushed forward by one week, creating time constraints that impacted our ability to dedicate sufficient time to testing.

## Willy
I mostly worked on improving the app overall, now it has a more modern feel to it with updated UI and a drawer. I also fixed some bugs that was impacting the user experience a lot for example the distraction history not showing up. Overall, I feel like more coule have been done to have a more finished product but I am satisfied with my work this week.

## Adrien
During this sprint, I maily worked on increasing the overall code coverage with Athena. It was very challenging as the more we tested the more difficult it was to get the percentage to grow. At the end, it was very close but we manage to have 80% of code coverage. We did not have enough time to properly do it and I have the feeling to have rushed it. To conclude, I would say that I am pretty happy with the work achieve during this sprint

## Yohan
During this sprint, I worked with Orélian on offline mode. He described our process very well, I don't have anything to add.

# Team summary (Scrum Master)
The team was split in 3 groups. Two person on offline mode, two on testing, and the last one did bugs fixes. All tasks were completed in time and the team was efficient, but there were a lot of work to do. In particular, the testing team needed to work a lot in order to achieve the 80% coverage. I believe that we are way more efficient as a team that at the beginning of the semester.
