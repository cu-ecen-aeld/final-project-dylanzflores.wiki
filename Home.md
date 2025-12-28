# Welcome to the final-project-dylanzflores wiki! 
Translator OLED Project:

## Target Build System
This project uses Buildroot to generate a custom Linux image for the Raspberry Pi. 
Buildroot is used to cross-compile the Linux kernel, root filesystem, and required 
packages including Python and GPIO libraries.

## Hardware Platform
- Raspberry Pi (ARM64)
- USB Camera for text capture
- 1.51-inch OLED display
- Rotary encoder for language selection
- Network connection for cloud API access

## Open Source Projects Used
- Buildroot: https://buildroot.org/
- Linux Kernel: https://www.kernel.org/
- BusyBox: https://busybox.net/
- Waveshare OLED Python Library: https://github.com/waveshare
- Google Cloud Vision API: https://cloud.google.com/vision
- Google Cloud Translate API: https://cloud.google.com/translate

## Previously Discussed Course Content
This project builds on previous course material including:
- Buildroot configuration and package integration
- Linux networking concepts for cloud API communication
- Cross-compilation of Python applications
- Startup scripts and system initialization

## Shared Material
No code or material from previous coursework or prior semesters was reused in this project.
All work was developed specifically for this course.

## Sprint 1 Updates
For Sprint 1, this project was implemented individually.  
I accomplished:
- Translating words taken from a camera in real-time.
- Displaying the translated words onto an OLED lens device.
- Google Cloud Vision OCR and Translate APIs integrated and verified.

Functionality works well. The next step was planning a possible live video feed translator using the Tesseract library, adding more languages, and creating a main menu for optimal use.

## Sprint 2 Updates
- Language selection and OLED display functionality fully tested.
- Captured images are uploaded to the Google Cloud bucket and translated successfully.
- Error handling added for missing camera input or empty OCR results.
- Selecting languages interactively using a rotary encoder knob wired through GPIO pins.
- Project diagram (Translation_Diagram.pdf) updated to add the rotary encoder used for interacting the language selections on the device.

## Sprint 3 Updates
- Integrated project into Buildroot for a custom Raspberry Pi image successfully.
  Buildroot was used to generate a custom Raspberry Pi Linux image with our application included. The application exists in the Buildroot target filesystem and is part of the final rootfs image, proving successful integration
- Improved OLED scrolling for longer translations.
- Added more language selections.

Demo Video: https://www.youtube.com/watch?v=4uYdBXAYmuM
