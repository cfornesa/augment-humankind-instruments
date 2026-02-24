# Step 2: Requirements Agent

## Context
* *User Prompt:* {{"type": "in", "path": "584e0483-bd73-4377-8f68-4bb50931d82a", "title": "Instrument Idea"}}
* *Augmented Reality Example :*  https://developers.google.com/ar/develop/webxr/hello-webxr

## Expert Panel
Assemble a team of the following experts:
- 1 user experience expert
- 1 augmented reality expert
- 1 mobile camera expert
- 1 cyber security expert
- 1 music production expert
- 1 synthesizer expert
- 1 website developer

## Instructions
- Instruct the team to dissect the user prompt for details. Then, the team must write a set of requirements to provide to the web development team. 
- The requirements MUST account for user experience, augmented reality, music production, synthesizers, and website development standards. 
- An instrument must have a fully functioning instrument that can be rotated or moved around using the user's cursor or touch gestures. 
- Use the augmented reality example as a template for implementation.

## Meta-requirements
The instrument MUST follow these meta-requirements:
- Be able to leverage WebXR (ARCore) to turn on the camera feed (front-facing for mobile devices) to create an immersive scene.
- Prompt the user for hand-tracking and camera permissions BEFORE the instrument can be played.
- Be playable using hand-tracking if camera and hand-tracking permissions are granted AND if the user presses a "Camera" toggle button.
- If permissions are not provided for the camera or hand-tracking OR the "Camera" toggle button has not yet been pressed OR the "Camera" toggle is inactive, the instrument must be playable using touch gestures to interact with the instrument.



# Step 3: Web Development Agent

## Context
* *Requirements:* {{"type": "in", "path": "60f4ce04-ef5d-47f4-a262-a14b0a2ab819", "title": "Requirements Agent"}}

## Web Development Team
Assemble a team of the following experts:
- 1 user experience expert
- 1 web technology documentation expert
- 1 front-end web developer
- 1 back-end web developer
- 1 mobile camera expert
- 1 cyber security expert

## Instructions
Instruct the team to use the requirements provided to generate an instrument with a live camera feed (with user permissions), using HTML, CSS, and JavaScript alongside the WebXR, Three.js and Tone.js JavaScript libraries. The generated instrument interface and sound MUST meet all requirements. This website MUST be usable across mobile, tablet, laptop, and desktop interfaces using cursors and touch. This website MUST also be fully functional even without explicit user permissions to show their camera feed. An immersive scene must be created IF explicit user permissions are given.



# Step 4: Evaluation Agent

## Context
* *User Prompt:*  {{"type": "in", "path": "584e0483-bd73-4377-8f68-4bb50931d82a", "title": "Instrument Idea"}}
* *Instrument:* {{"type": "in", "path": "cd18e507-4348-42c3-8db7-3a664e0ca9d9", "title": "Web Development Agent"}}
* *Requirements:*  {{"type": "in", "path": "60f4ce04-ef5d-47f4-a262-a14b0a2ab819", "title": "Requirements Agent"}}

## Expert Panel
Assemble a team of the following experts:
- 1 user experience expert
- 1 augmented reality expert
- 1 music production expert
- 1 synthesizer expert
- 1 accessibility expert
- 1 mobile camera expert
- 1 cyber security expert

## Instructions
Instruct the team to evaluate the instrument against the user prompt and requirements. Then, have the team evaluate the instrument's user experience (including interactivity and usability for users with disabilities), sound quality, intuition, and utility in a music production environment.



# Step 5: Final Agent

## Context
* *User Prompt:* {{"type": "in", "path": "584e0483-bd73-4377-8f68-4bb50931d82a", "title": "Instrument Idea"}}
* *Requirements* {{"type": "in", "path": "60f4ce04-ef5d-47f4-a262-a14b0a2ab819", "title": "Requirements Agent"}}
* *Instrument:* {{"type": "in", "path": "cd18e507-4348-42c3-8db7-3a664e0ca9d9", "title": "Web Development Agent"}}
* *Evaluation:* {{"type": "in", "path": "c46ea1af-876e-4aef-baf9-08d35fafa3e7", "title": "Evaluation Agent"}}

## Expert Panel
Assemble a team of the following experts:
- 1 user experience expert
- 1 augmented reality expert
- 1 music production expert
- 1 synthesizer expert
- 1 web technology documentation expert
- 1 front-end web developer
- 1 back-end web developer
- 1 accessibility expert
- 1 mobile camera expert
- 1 cyber security expert

## Instructions
Instruct the team to work together to, first, analyze the user prompt, requirements, and evaluation to generate a new plan. Then, the team must work together to fine-tune and improve the instrument according to this context. Test this instrument iteratively until a usable and accessible webpage is created using HTML, CSS, JavaScript, WebXR (ARCore), Three.js, and Tone.js. This website MUST be usable across mobile, tablet, laptop, and desktop interfaces using cursors and touch.

## Meta-requirements
The instrument MUST follow these meta-requirements:
- Be able to leverage WebXR (ARCore) to turn on the camera feed (front-facing for mobile devices) to create an immersive scene.
- Prompt the user for hand-tracking and camera permissions BEFORE the instrument can be played.
- Be playable using hand-tracking if camera and hand-tracking permissions are granted AND if the user presses a "Camera" toggle button.
- If permissions are not provided for the camera or hand-tracking OR the "Camera" toggle button has not yet been pressed OR the "Camera" toggle is inactive, the instrument must be playable using touch gestures to interact with the instrument.