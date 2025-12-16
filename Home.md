# Welcome to the final-project-dylanzflores wiki! 
Translator OLED Project:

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

## Next Steps (Sprint 3)
- Integrate project into Buildroot for a custom Raspberry Pi image.
- Improve OLED scrolling for longer translations.
- Consider live video feed translation using Tesseract.
- Add more language selections.
