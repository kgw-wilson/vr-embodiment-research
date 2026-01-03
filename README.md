# Embodiment Research

During the Fall 2023 semester, I had the opportunity to work with the Wisconsin Institute for Discovery’s Virtual Environment Group, advised by Dr. Kevin Ponto and Ross Tredinnick. This project explored how minimal haptic feedback in a VR environment could influence users’ felt sense of body size — a topic situated within embodiment and perception research.

Technologies used in this project include:

• Unity 2021.3.24

• Oculus Integration Package

• Arduino Uno

• Bluetooth HC-05 module

• Custom glove hardware

## Technical Summary: 

The core deliverable is a Unity application designed for deployment on a Meta Quest 2 headset. The application establishes a Bluetooth connection to an Arduino Uno microcontroller outfitted on a glove using an HC-05 module. The glove includes a haptic motor and LED that are controlled in real time from the VR application.

<img src="./glove.jpg" alt="Haptic Glove" width="200"/>

Key Features

• Establishes Bluetooth communication between a Quest 2 application and an Arduino microcontroller.

• Allows the VR application to turn an onboard LED on/off, turn the haptic motor on/off for testing, establish bluetooth connections, and view the connected devices

![Bluetooth Connectivity Demo](./bluetooth_connectivity.gif)

• Haptic motor is activated when the a virtual ball collides with the left-hand model in the scene.

• Began exploring changes in felt body size when the user is provided with a 3D model of the body that grows or shrinks while they interact with the virtual environment

![Body Growing Demo](./body_growing.gif)

## Research Motivation

The project was motivated by questions in embodiment perception — specifically whether minimal haptic feedback can alter a user’s felt sense of body size in VR.

Early VR research showed that users tend to maintain a stable sense of their own body size even when the scale of the virtual environment changes. In other words, when the world shrinks or grows around them, users do not reliably update their perceived body size to match the environmental scale. Later works have shown that the size of the user's [virtual hands](https://pubmed.ncbi.nlm.nih.gov/23874681/) or their [avatar](https://www.sciencedirect.com/science/article/pii/S0022096522001473) can affect the felt sense of body size. 

This project sought to explore whether haptic feedback — even minimal — could change a user's internal body representation, potentially enabling new techniques for studying embodiment and perception in virtual environments.

## Implementation Challenges

The semester included numerous technical and research challenges:

• Bluetooth communication: Establishing reliable two-way communication between Quest 2 and Arduino via HC-05 proved more time-intensive than expected.

• Hardware constraints: Modifying the glove, managing power, and integrating the haptic motor introduced nontrivial hardware and mechanical challenges.

• Software/hardware debugging: Troubleshooting connectivity issues (e.g., unrecognized USB/Nano boards), unexpected hardware failures, and interaction timing between VR events and physical feedback required repeated iteration.

• Synchronization: Ensuring that haptic feedback corresponded meaningfully with virtual events (e.g., collisions) involved fine-tuning both physics and timing in Unity.

• Research grounding: Identifying and synthesizing relevant literature on embodiment and body-size perception took time early in the project.

## Results & Limitations

Although the application successfully delivered real-time haptic feedback from VR to a custom glove, it did not produce a measurable shift in users’ felt body size. In other words, minimal haptic feedback in the implemented form did not meaningfully alter embodiment or scale perception.

Key limitations include:

• Feedback specificity: A single binary motor feedback signal may be too low-resolution to influence body-size perception.

• Lack of controlled stimuli: The experiment did not systematically vary feedback parameters (e.g., intensity, duration, timing) in ways known to influence multisensory integration.

• Small sample and no formal user study: This iteration was an exploratory prototype rather than a controlled perceptual experiment.

• Research scope: The theoretical grounding in embodiment and perception wasn’t fully realized in the implementation, and the project did not generate quantitative perceptual data.

## Ethical and Research Considerations

• This work is exploratory and non-clinical — the intention was to build a system to study perception mechanisms, not to create therapeutic tools.

• Care was taken to avoid privacy or safety risks: no personal data was stored, and a few trusted participants (in informal testing) were aware of the experimental setup.

• Future controlled studies should adhere to institutional research ethics guidelines, including informed consent, IRB review where applicable, and careful risk assessment.

## Conclusion

This project was a technically rich exploration at the intersection of VR, hardware prototyping, and perceptual research. While it did not achieve its original goal of altering body-size perception through haptic feedback, it yielded deep learning in systems design, hardware integration, and the complexities of designing perceptual experiments in VR.

This semester of work strengthened my skills in Unity development, embedded communication, and iterative research practice.
