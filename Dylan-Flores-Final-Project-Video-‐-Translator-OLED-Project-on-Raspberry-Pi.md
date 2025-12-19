## Translator OLED Display on Raspberry Pi

Video Demo Link: https://www.youtube.com/watch?v=4uYdBXAYmuM

Project Overview:
This project detects and translates written text, paragraphs, and signs, intended for tourists for quick and minimalistic guidance. For this course, the scope was narrowed to translating text from images captured by a camera and displaying the translations on an OLED device connected via SPI. A rotary knob allows the user to select from the available languages supported by the OLED system’s character library.

Challenges & Lessons Learned:

Image translation noise: The camera sometimes captured all text in a frame, not only the intended words, causing translation noise.

Rotary encoder sensitivity: The knob could skip multiple selections if turned too quickly, requiring careful handling.

Functionality:

Successfully captures text from images and translates it in real-time.

Displays translated text on an OLED screen, with scrolling for long text.

Language selection works via the rotary knob.