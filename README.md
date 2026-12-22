# Bench-AR

**Augmented reality for public benches. Leave something behind on the place where you sat.**

A public bench belongs to everyone and carries nobody's trace. Bench-AR lets you customise a real bench through your phone, with content that is intimate or meant for others. The idea draws on Michel de Certeau and the small ways people make a place their own.

A personalised bench can work like a box of secrets or memories. It can also work like a social platform, but one you can only open by physically going there.

<img src="https://static.wixstatic.com/media/c708a3_97954cc8ab9c41a5b2d7bacd3a48ec5b~mv2.png" width="280" alt="A real bench painted in yellow and orange through the app">

*A bench painted by a passer-by during a user test.*

My bachelor thesis in Expanded Realities at Hochschule Darmstadt, 2024.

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

**Next steps:** saving and sharing benches, and painting together.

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
