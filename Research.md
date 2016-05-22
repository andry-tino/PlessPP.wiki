This section is devoted to Research & Development.

## Challenges
The project poses a few engineering challenges in order to achieve the objective:

| Problem | Category | Description |
| :--- | :---: | :--- |
| [Gesture choosing](#gesture-choosing) | UX Design | Most natural gesture sequence + lowest risk of accidental slide change |
| [Gesture detection](#gesture-detection) | Machine Learning | Detecting slide-change gesture + lowest risk of gesture miss |
| [PowerPoint interop](#powerpoint-interoperability) | Development | Interfacing with PowerPoint and issuing slide-change command |
| [Band interop](#band-interoperability) | Development | Interfacing with MS Band watch + using sensors for gesture detection |

Here, we are going to describe them singularly, describing possible solutions technology-related aspects.

### Gesture choosing
Probably the most important part of the project which will determine its usability. Choosing the right gesture to advance to the next slide is crucial as it is what _PlessPP_ is all about! The gesture should be chosen by having these questions in mind:

- Is the gesture natural enough for the presenter to perform it in front of his audience?
- Will the gesture cause disruption in the final presenter's performance on stage?
- Will the audience recognize the gesture? (They probably should not, according to the _transparency_ requirement)
- What is the probability that the presenter will perform the gesture during the flow in a moment where he is not willing to change slide? Namely, does the `next-slide` gesture overload other gestures normally used by the presenter (not related to slide change).

### Gesture detection
Azure and Machine Learning services might be a good choice. To investigate.

### PowerPoint interoperability
In order to interface with the PowerPoint presentation, some solutions can be considered:

- [Office Remote](http://research.microsoft.com/en-us/projects/officeremote/)
- [Office Add-Ins](https://dev.office.com/getting-started/addins)
  - [Office Add-In platform overview](https://dev.office.com/docs/add-ins/overview/office-add-ins)
  - [PowerPoint Add-in API](http://dev.office.com/powerpoint)
  - [Office Napa](https://www.napacloudapp.com/) - Visual Studio Online playground for developing and publishing Office Add-Ins
  - [Office JS API on Git](https://github.com/OfficeDev/office-js-docs)
    - [Office JS API for PowerPoint on Git](https://github.com/OfficeDev/office-js-docs/blob/master/docs/powerpoint/powerpoint-add-ins.md)
  - [Code samples](http://dev.office.com/code-samples#?filters=powerpoint)
    - [PowerPoint Office Add-in Sample with Web API](http://dev.office.com/code-samples-detail/5784)
    - [Tutorial: Create a web service for an app for Office using the ASP.NET Web API](http://dev.office.com/docs/add-ins/overview/office-add-ins?product=powerpoint)

#### Other resources
Considering it is necessary to interface with Office, following are some useful links to development tools:

- [Office Development Tools for Visual Studio](https://www.visualstudio.com/en-us/features/office-tools-vs.aspx)

##### Contacting office add-in from external process
Following other resources to solve the problem of interoperating with powerPoint:

- [StackOverflow - Exposing a service endpoint from within an Office Add-In](http://stackoverflow.com/questions/37366652/exposing-a-service-endpoint-from-within-an-office-add-in)
- [OfficeDev on Git - Possibility to host a service within an Office Add-In](https://github.com/OfficeDev/office-js-docs/issues/236)
- [OfficeDev on Git - Can I use WebSocket or Socket.io in add-ins?](https://github.com/OfficeDev/office-js-docs/issues/70)

Communication technologies to be used inside Office Add-Ins:

- [WebSockets](https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API)
- [Microsoft SignalR](http://www.asp.net/signalr) and [SignalR on Git](https://github.com/SignalR/SignalR)

Office Add-Ins:

- [Office Add-In sideload testing](https://msdn.microsoft.com/en-us/library/office/mt657708.aspx)

### Band interoperability
We want to use Microsoft Band in order to have a final system all powered by Microsoft. The choice would be using [Band 2](https://www.microsoft.com/microsoft-band) as it is the latest version.

#### Detecting gestures
How can the Band help us detect gestures?

- [Features and functions](https://www.microsoft.com/microsoft-band/en-us/support/hardware/band-2-features-and-functions)
- [Sensors](https://www.microsoft.com/microsoft-band/en-us/support/hardware/sensors)

#### API
[Band's API](https://developer.microsoftband.com/) should be investigated in order to understand how to interface with it and what limitations we have.