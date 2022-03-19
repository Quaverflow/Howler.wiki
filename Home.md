## Getting Started

The first thing you'll want to do is register the service and the middleware:

![program](https://user-images.githubusercontent.com/81313844/159101980-855bec86-d25a-4de2-910f-aaff4cac9343.jpg)

## IMPORTANT
**DO NOT** manually register `IHowlerStructure` or `IHowlerWhisper`!

## Create a Whisper
Whisper allow to call methods on other services without having to pull them as dependencies, whilst being able to use the DI to fulfil the Whisper dependencies.
Create a class that implements `IHowlerWhisper` (remember, do not register it!):
![Whisper example](https://user-images.githubusercontent.com/81313844/159102083-534b6714-31cd-4363-b053-54e8dcd65537.jpg)

And to use the service, simply inject the IHowler in your services and call the `_howler.Whisper<T>` methods to invoke your whisper, where T is the type of the Whisper:

![ServiceUsingWhisper](https://user-images.githubusercontent.com/81313844/159102154-becdc4af-896c-431b-b830-81045816067a.jpg)


## Create a Structure
Structures add another level of abstraction on top of the Whispers, by entirely encapsulating the Structures, and retrieving them by passing an Id to the Howler.
Similarly to the Whisper, create a class that implements from `IHowlerStructure`. Implement the required method and inside, register your structures with a corresponding id (remember, do not register it!):
![structure example](https://user-images.githubusercontent.com/81313844/159102204-9d104602-4295-402b-ae2d-6fb3cede787c.jpg)

and then use it as so:

![ServiceWithHowler](https://user-images.githubusercontent.com/81313844/159102214-4413ddd1-bc4c-4c3c-9959-7e441f4e1473.jpg)

