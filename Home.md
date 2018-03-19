# Frequently Asked Questions

### My Mote pHAT LEDs flicker randomly or change colour after I set them, what's going on?

The APA102 pixels that  make up the Mote LED strips are quite smart, but they're also quite dumb at the same time.

Each pixel understands a sequence of 32 1s and 0s which include data for global brightness, green, red and blue intensity. These are sent by setting a Data pin to either a high voltage (3.3v to equal 1) or low voltage (0v to equal 0). (The actual voltage ranges that are valid for high/low are actually a little more complex than this, which contributes to this problem). The Clock pin is then pulsed telling the pixel it's time to read the next 1 or 0 from the Data line.

Since Mote pHAT is an exposed PCB, environmental noise can really easily end up coupled into both the Clock/Data line, causing them to appear to be wiggling between 1/0 to the pixels. The pixels then understand this as a valid signal and diligently display the result.

The best way to fix this is to treat your pixels like a display, and keep them continuously updated.

----