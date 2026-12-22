# Bench-AR

**Location-based AR for social and artistic engagement in public space.** Bachelor thesis in Expanded Realities, Hochschule Darmstadt, 2024.

Most benches in a city park already carry graffiti, names and old drawings. People want to leave a mark on the places they pass through. Bench-AR turns the public bench into a canvas that anyone can paint, write on or build on through their phone, without damaging it and without asking permission. What you make stays tied to that one bench.

<img src="https://static.wixstatic.com/media/c708a3_97954cc8ab9c41a5b2d7bacd3a48ec5b~mv2.png" width="280" alt="A real bench painted in yellow and orange through the app">

*A bench painted by a passer-by during a user test.*

## The idea

**Who gets to shape a city?** Michel de Certeau separates the strategies of institutions, which plan the space, from the tactics of ordinary people, who quietly make it their own. Augmented reality opens a new field for such tactics. It lets people without power over a place add their own layer to it.

**Why a bench.** It is one of the most ordinary objects in a city, and it is both solitary and social. People meet there, and people go there to be left alone. Walter Benjamin read the history of Paris through its arcades. This project looks for the layers of a place in something just as easy to overlook.

**From artwork to authorship.** The first idea came from David Engwicht, who unfolds a throne in the middle of traffic and invites passers-by to sit on it. I wanted to place digital thrones on benches, and later to invite artists to design them. Then the focus moved to the people in the park: they should be the authors.

**Private or public.** A bench can be a wall for graffiti or a place to be alone with your thoughts. The concept keeps both: a bench can be a diary only you can open, or a work that others see and answer.

**"This bench."** You can only see what you left by walking back to it. This restriction is the core of the project. It makes returning a small ritual, and it turns any bench into *this* bench.

## What the prototype does

- Paint directly on the bench through the phone screen
- Place 3D objects on its surface, then move, scale or delete them
- Add photos from your phone
- Hide the content behind people and objects in front of it (occlusion)
- Take a picture of the result
- Use a scanned bench as the anchor for the content (Niantic VPS)

## User study

**Can someone who has barely used AR paint on a real bench, outdoors?**

I tested the prototype with 10 park visitors in Frankfurt over two days in January 2024, with a survey before and after and direct observation.

[![Watch the user tests](https://i.ytimg.com/vi/IioWVWPDcFM/hqdefault.jpg)](https://www.youtube.com/watch?v=IioWVWPDcFM)

*Click to watch the user tests (50 seconds).*

| What I saw | What I did or would change |
|---|---|
| Occlusion made the painted surface flicker | Turned it off while painting for the second day, and kept it for photos |
| Most people had to be reminded to double-tap for the brush shapes | Next version: a long press or a second tap |
| The colour button overlapped the brush preview | Next version: a separate button with a clear icon |
| Most people stood still, as if the screen were flat. Seeing the view change as they moved was a pleasant surprise | Invite people to move around the bench |
| The closer the model sat on the real bench, the stronger the effect | Compared a 3D scan with a clean Blender model |

**Results:** 3.6 out of 5 for the feeling of really painting on the bench. 70% would come back to see their work.

Asked whether they would share their work or keep it private, half answered that it depends on what they paint or write. They were already imagining the bench as a place for something personal.

**Next steps:** saving a bench and returning to it, choosing between private and public, and painting together. These are part of the concept and not yet in the prototype.

More on the [project page](https://imadelkhechen.wixsite.com/portfolio/s-projects-side-by-side).

## Where to look in the code

| Path | Content |
|---|---|
| `Assets/Main scene/` | `Home` and `Draw` scenes |
| `Assets/Scripts/ObjectSpawner.cs` | Placing objects on the bench |
| `Assets/Scripts/TouchInputController.cs` | Selecting, scaling and deleting |
| `Assets/Scripts/FilePickerSystem.cs` | Loading photos from the phone |

## Setup

Unity 2021.3.29f1, AR Foundation 4.2, Niantic Lightship ARDK 3. You need your own Lightship API key and a supported phone.

## Credits

Built on top of Niantic's [ardk-samples](https://github.com/niantic-lightship/ardk-samples), which is why their sample scenes are also in this repository. Painting uses the XDPaint asset.
