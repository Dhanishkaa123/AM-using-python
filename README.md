Aim:

To implement and analyze amplitude modulation (AM) using Python's NumPy and Matplotlib libraries.

Apparatus Required:

Software: Python with NumPy and Matplotlib libraries

Hardware:
Personal Computer

Theory:

Amplitude Modulation (AM) is a technique used in electronic communication, primarily for transmitting information via a radio carrier wave. In AM, the amplitude of the carrier wave is varied in proportion to that of the message signal.

The general form of an AM signal is:

<img width="368" height="266" alt="image" src="https://github.com/user-attachments/assets/0cb8b6b0-f486-48a7-909d-9009c84844fc" />


Algorithm:

Initialize Parameters: Set the values for carrier frequency, message frequency, and sampling frequency.
Generate Time Axis: Create a time vector for the signal duration.
Generate Message Signal: Define the message signal as a cosine wave.
Generate Carrier Signal: Define the carrier signal as a cosine wave.
Modulate Signal: Apply the AM formula to obtain the modulated signal.
Plot the Signals: Use Matplotlib to plot the message signal, carrier signal, and modulated signal.

Python Code:

import numpy as np

import matplotlib.pyplot as plt

Am = 2.8

Ac = 5.6

Fm = 259

Fc = 2590

Fs = 25900

t=np.arange(0,2/Fm,1/Fs)

m=Am*np.cos(2*np.pi*Fm*t)

plt.subplot(3,1,1)

plt.plot(t,m)

c=Ac * np .cos(2* np.pi* Fc* t)

plt.subplot(3,1,2)

plt.plot(t,c)

s=(Ac+m)*np.cos(2*np.pi*Fc*t)

plt.subplot(3,1,3)

plt.plot(t,s)


Output

<img width="575" height="413" alt="image" src="https://github.com/user-attachments/assets/9bcd9061-2567-4357-a2af-32b9de49c71d" />

image 

<img width="960" height="1280" alt="image" src="https://github.com/user-attachments/assets/b1ac32e1-c033-4821-9996-86d04fd9d1aa" />

Manual Calculation

![WhatsApp Image 2025-10-28 at 10 34 33 AM](https://github.com/user-attachments/assets/d1ad6b9c-5283-4225-a49a-882a5414f4eb)

Result
The message signal, carrier signal, and amplitude modulated (AM) signal are displayed in separate plots. Thus, amplitude modulation is successfully implemented using NumPy and Matplotlib.
