# Introduction

The following transmissions where recorded during the ARISS SSTV broadcast [HUMANS IN SPACE](https://amsat-uk.org/2025/04/10/iss-sstv-april-11-16-humans-in-space/).

The ISS sent at 145.800 MHz FM (+/-3.5 kHz Doppler Shift)
SSTV Mode: PD120 (Transmission cycle 2 minutes on, 2 minutes off)

All transmissions shown here were recorded using radios connected to the internet. These receivers can be found via [WebSDR.org](http://websdr.org) or [rx-tx.info](https://rx-tx.info/map-sdr-points?freq_of=145.8&freq_to=145.8&bands=All&country=All&title=&qth=&url=&type%5B1%5D=1&type%5B3%5D=3&type%5B2%5D=2#close).

Some webSDRs allow to record the received signals to a .wav-file which allows to save the transmission and process it later. Some webSDRs allow to decode the image in the browser.

Decoded images can be uploaded to [ARISS-usa.org/ARISS_SSTV/](https://ariss-usa.org/ARISS_SSTV/) to receive an ARISS SSTV Award.

| Signal in Waterfall-Plot |  Decoded Image             |
:-------------------------:|:-------------------------:
![SSTV-signal](https://github.com/user-attachments/assets/56997e5c-51d1-4901-863a-46d131a5a98f)  |  ![websdr_recording_2025-04-15T14_14_34Z_145800 3kHz](https://github.com/user-attachments/assets/d765ebd1-0b16-445d-b8b9-366bfe39a76c)

# Locating the ISS
It takes the station 92 minutes to make a complete circuit of Earth. Receiving the signals needs to be planed in advance.  
[ESA](https://www.esa.int/Science_Exploration/Human_and_Robotic_Exploration/International_Space_Station/Where_is_the_International_Space_Station) provides a nice visualisation featuring current position, past and future trajectory and an estimate of the horizon which makes it easier to judge which stations might be able to receive the signal.  
Another very helpful service is provided via [iss.vierwandfrei.de](https://iss.vierwandfrei.de) because it allows to plot the path for a given interval.


| [ESA](https://www.esa.int/Science_Exploration/Human_and_Robotic_Exploration/International_Space_Station/Where_is_the_International_Space_Station)                     |  [iss.vierwandfrei.de](https://iss.vierwandfrei.de)             |
:-------------------------:|:-------------------------:
<img width="269" alt="ISShorizon" src="https://github.com/user-attachments/assets/210dccc0-b1bc-4c0a-aa5d-e79b3ca37961" />  |  <img width="306" alt="ISSpaths" src="https://github.com/user-attachments/assets/d0dc669e-61e0-490b-b1d5-438383811222" />

# Receiving and decoding the signals

## Example 1

| Station | [slc2meters.sdrutah.org](http://slc2meters.sdrutah.org:8901) |
| ----------- | ----------- |
| transmission |  [wav-file](https://github.com/che0815/SWL_ISS_SSTV/blob/e9f19c0f32fc88dcf46d2a2020e432d7e06161d4/websdr_recording_2025-04-14T19_58_10Z_145797.2kHz.wav)             |
| QSSTV on Raspberry Pi | ![EX1-raspi - QSSTV](https://github.com/user-attachments/assets/a76bdbbe-b4f4-4f83-900f-b188c7b74030)  |
| CQ SSTV on iOS | ![EX1-iOS - CQSSTV](https://github.com/user-attachments/assets/8178f938-4112-4784-8f24-4a49d6cebb48) |


## Example 2

| Station | [www.w5sat.com](https://www.w5sat.com/#freq=145800000,mod=nfm,secondary_mod=sstv,sql=-150) |
| ----------- | ----------- |
| transmission |  [wav-file](https://github.com/che0815/SWL_ISS_SSTV/blob/ce5f396f883b96bbd925ffe863d581cbc0d00d32/REC-250416-132757-145801.wav)            |
| SSTV-plugin on website | ![EX2 - via Browser](https://github.com/user-attachments/assets/ec893a0b-d457-499e-b2a1-bf47979ea4c0) |
| QSSTV on Raspberry Pi  | ![EX2 - QSSTV](https://github.com/user-attachments/assets/75346c18-1800-489d-9df0-eeb5af95c285) |


# Stations

| Station | QTH-locator | Station | 
| ----------- | ----------- |----------- |
| [slc2meters.sdrutah.org](http://slc2meters.sdrutah.org:8901) |  [DN40cq](https://www.levinecentral.com/ham/grid_square.php?&Grid=DN40cq&Zoom=10&sm=y)| M2 "Egg Beater" 2 meter antenna ("Space-to-Earth" receiver)
| [www.w5sat.com/](https://www.w5sat.com/) |  [DN41ct](https://www.levinecentral.com/ham/grid_square.php?&Grid=DN41ct&Zoom=10&sm=y)|  - 


# ToDo:
- incorporate the info from this [post](https://www.reddit.com/r/SSTV/comments/j6p7ht/sstv_via_websdr/)
- add the other links for position/transit calculation
- add Dates and time
- add specifics to the Pi setup

