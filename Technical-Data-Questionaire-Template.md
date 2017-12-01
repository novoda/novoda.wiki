### Overview of the project. What are its technical capabilities compared to the industry standard?

> Development of a download system for our numerous applications that require download facilities, for example video files to be played offline. The project focuses on allowing downloads to be downloaded privately and also batched, so that a group of files can be downloaded and if one fails they all fail. This offers features not available currently on the market and performance to match.

### Roughly when did the work start & finish and range of Novodans working on it at any one time? 

> January 2014 - ongoing comprising between 4 and 12 Developers

### What platforms and tools did you use to make it? (encouraged to  namedrop components/languages/databases etc)
 
> AOSP, SQLite for offline caching, OkHttp, AndroidJob for queue handling, Android, Gradle for development, Git for version control

### Describe, in detail, the technical challenges faced (specifically what development required more than routine techniques) and what was engineered to overcome them? 

It is really important to discuss the iterative journey to explain at each stage of production what was engineered.

Write this as if you are explaining the challenges to a technical colleague.
 
Attempt to write at least four paragraphs that cover these points:
* Technical advances
* How uncertainties were overcome
* Any iterative approaches
* Final solution 

> Despite there being other download libraries in the technology space, the team couldn’t leverage any of them successfully to deliver download functionality that could batch downloads into a private folder due to limitations and features of what was available. Consequently, the team engineered, and open sourced, their own unique download manager that has functionality not available anywhere else. This technology now forms the core download system used in over 7.5 millions Android apps.

> The challenge with the download manager was remembering the state of a batch of downloads. This means each download can be started, paused, stopped or resuming as well as some other intermediate states. We then also can download as a batch meaning you download 3 files but if the 2nd file fails it will fail all three files. Remembering this state was very challenging and requires us to keep flags about the state of each file but then an overall flag with the state of the batch. If you have multiple separate downloads happening at once this becomes very challenging.

> Our DownloadManager has a big technical challenge in that we took a lot of inspiration and forked the code from the Android download manager. However this code is not to the same level we work to at Novoda. We are very proud to have tamed it and made it our own. We are very proud to have introduced batching downloads into this download manager and the technical challenges we had to overcome where; creating database tables that could remember the state of a batch of downloads even if the phone was turned off and on again, and making this seamless to the user (so that it appeared as one download). Included in this was making notifications that would show the downloads that were taking place, we had to create a system that allowed one download notification to be shown whilst there were many downloads happening in the background, using a state machine and having the notifications monitor the database tables (rather than the ongoing threaded download) allowed for this to happen.

> Offline capabilities were created by having our download backed by a database of all the metadata involved in that batch of downloads. Throughout our experimentations, trying in memory databases or hard file storage or keeping the state server-side, we found a local database cache worked best for all of the different scenarios on Android where the application can suddenly be killed and restarted and expected to behave just like it was before.

> When creating the download manager as an open source library we needed to create a demonstration application that would allow us to test and assure when we created new features the batching and offline features continued to work. Having this demo module is what allowed our team of 10 developers to all work on different features in the download manager simultaneously whilst ensuring there were no breaking changes.

