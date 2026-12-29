# Face Emotion Detection (iOS)

An iOS app that detects faces in real time and predicts the emotion on each one, fully on the device. It started as my Master's graduation project in Computer Engineering (Üsküdar University, Istanbul).

> Screenshots: _to add_ (live feed with face box and emotion, still-image result)

## What it does
- **Live camera:** detects faces with Apple's Vision framework, draws a box (and optional face landmarks) on each face, and shows the predicted emotion with an emoji and a confidence bar
- **Stable results:** the label is smoothed over the last few frames, so it doesn't flicker
- **Still images:** pick a photo from the library and get the emotion for the face in it
- **Front and back camera** switch

## The model
A custom emotion classifier (`EmotionClassificationModel.mlmodel`) that I trained with **Create ML** on a labelled face-emotion dataset and run with **Core ML**. Everything runs on the iPhone: no server, and no image leaves the device.

## Tech stack
Swift · UIKit · Vision · Core ML · Create ML · AVFoundation · PhotosUI

## Run it
Open `Face Detection.xcodeproj` in Xcode and run it on a real iPhone (the live camera doesn't work in the simulator).

## Credits
The app started from Tomasz Baranowicz's MIT-licensed face-detection sample (see [LICENSE](LICENSE)). I added the emotion model and its training, the live emotion display and smoothing, still-image analysis and the new interface.
