---
title: "Tamagotchi"
github: "(https://github.com/ikota218-rgb/Tamagotchi.git)"
description: "Describe your project in a short sentence!"
created_at: "2026-12-16"
---

# December 17th: <setting up the schematic>

11:10 - 11:27 I had issues importing XIAO ESP32-C3 schematic. I had to figure out how to import the symbol library but I figured it out eventually. I ended up with this scematic:

<img width="551" height="568" alt="Screenshot 2026-12-17 111619" src="https://github.com/user-attachments/assets/40dbca2d-3f9a-4107-931a-6cb524cc88dd" />

What bugged me, however, was the fact that it didn't look like the same picture in the guide. There was no 5V to connect power to. I looked through all the other symbols in the library, and I couldn't find an exact match. I wasn't sure what to do so I decided to move on with the guide. 

11:26 - 12:21 I now needed to import the OLED display. It turns out the symbol is from Easy EDA. I needed to convert it to a KiCad file but I was having issues with converting it. Apparently you need Python3 to use the script so I did that and tried running "pip install easyeda2kicad" to install it in the OS terminal. It didn't work for some reason. I was thinking I was using the wrong terminal so I used the KiCad command prompt instead. I tried it and it worked. I'm a little frustrated that the guide didn't specify that still. I took a lunch break after this. 

1:43 - 2:21 I tried using the easyeda2kicad with "easyeda2kicad --symbol --lcsc_id=C5248080" however it said "'easyeda2kicad' is not recognized as an internal or external command,
operable program or batch file." so I think there was something wrong with the pathing. I was trying to figure out how to fix it but nothing worked. I had to add a directory to my path environmental variable. I tried it on the terminal and it actually worked! I'm so happy!!

7:00 - 7:35 Apparently there was an issue with the library symbol and the pcb library pathing because I did that before I added a directory to the path environmental variable. Anyway I reset the pathing and was able to finally import the OLED: 

<img width="797" height="612" alt="Screenshot 2026-12-17 190913" src="https://github.com/user-attachments/assets/5e78a6f7-a229-4c08-8c70-fd77877ad421" />

I connected the OLEDs GND to GND and the VCC to + 3V3. The SDA and SCL on the ESP32 weren't labeled so I had to reference the website a couple times. I kept following the guide and eventually I ended up with this:

<img width="901" height="536" alt="Screenshot 2026-12-17 234656" src="https://github.com/user-attachments/assets/cd9ebfcb-c918-4422-b7ce-a230ec013af2" />
