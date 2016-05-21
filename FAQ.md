Frequently Asked Questions about the project, its usefulness and impact.

- [Who should use it?](#who-should-use-it)
- [What are the user stories?](#what-are-the-user-stories)
- [Why using the Band (100+ USD) rather than a much more affordable remote controller?](#why-using-the-band-100-usd-rather-than-a-much-more-affordable-remote-controller)
- [Why not using Kinect?](#why-not-using-kinect)

### Who should use it?
The system can be used by anyone! However, considering the requirements, the project basically targets these personas:
- **Business-men:** Usually these people are used to give presentations and they do this quite often. Band is a product they are likely to own.
- **Managers & PMs:** These categories include people who usually give presentations internally in their teams, or out there in the field during conferences or product meetings.
- **Professors & lecturers:** In academic environments, professors always give presentations to students. They are not likely to wear a Band, however the assumption here is that the watch can be an university asset, shared by many.
- **Teachers & students:** In schools. This is a scenario which is not very common, however it is 100% valid. Here as well, it is very unlikely for teachers (not so much for students) to own a Band, however it can be a school asset.

### What are the user stories?
User stories are deeply related to target personas. See [Who should use it?](#who-should-use-it).

### Why using the Band (100+ USD) rather than a much more affordable remote controller?
The deal is buying a band in order to get rid of the controller. From the functionality standpoint, both systems do the same thing: they change slide. However, _PlessPP_ will add extra benefit in the equation which is: freedom of movements.

From another perspective, the system can be thought as made for people who already have a Band. Sure it would be pointless to buy a Band just for changing slides of a presentation. However, since Band is a multi-functional device for doing many different things, it happens to be probable to find individuals already owning a Band who might benefit of the additional functionality offered by _PlessPP_.

### Why not using Kinect?
[Kinect](https://developer.microsoft.com/windows/kinect) is the wrong approach for many reasons:

- **Over-engineering:** Kinect is a system with a lot more functionalities than those required here. Also, Kinect will capture a lot more than required: the full body + a lot of noise consisting in the environment. Here we need to detect movements of the hand and fore-arm (at most).
- **Over-engineering (part II):** Kinect will capture an image flow on top of which movement detection is to be performed. The complexity of Motion Recognition over an image stream compared to Gesture Detection over a sequence of simple cinematic/dynamic data (acceleration, rotation, torsion, etc.) is much more (uselessly) challenging.
- **Noise handling:** Kinect will capture a whole environment exposing systems using it to constraints related to the room. If we adopted Kinect, then we would have issues if the room were dark and the subject not properly exposed. A lot of ambient-related issues would have to be handled.
- **Inconvenience:** A Band is a device used for everyday task handling like reading email, news, checking stuff and so on. People use the Band in everyday life scenarios, thus requiring a band is not requiring a device to be used only in specific cases. A Kinect does not have this characteristic and is used only in much fewer scenarios involving gaming at most, it is much more restrictive choice.
- **Limiting:** A Kinect needs to be deployed in the room and must be in front of the presenter. It complicates the presentation setting-up story.
- **Limiting (part II):** The presenter would have a limited space where he could perform as he needs to be located in the visual range of the Kinect. This might not be a big deal when the presenter is on a stage, but _PlessPP_ can serve many more scenarios potentially: meetings, briefings held in rooms, classrooms with students and teachers, presentations on the field. A Kinect would make all those scenarios impossible to consider.