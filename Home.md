## Description
A device the allows multiple users to set their preferred color on a device where the proximity of the device and the proximity of other registered users will influence the color of the LED 

## Roadmap
Stage 1:
Use Arduino with a multi color LED and a potentiometer to move through the light range

<img width="742" alt="Screenshot 2024-04-05 at 3 17 26 PM" src="https://github.com/thewordisbird/ProxiPalette/assets/66326100/9ad07263-74a6-43b0-afe6-8a1fbfddc50b">

Stage 2:
Add additional potentiometer to the setup. The LED will show the combined color between the potentiometers

<img width="742" alt="Screenshot 2024-04-05 at 3 19 17 PM" src="https://github.com/thewordisbird/ProxiPalette/assets/66326100/fcb68f7e-5878-4ffd-963e-b70e81918daa">

Stage 3a: 
Abstract color control from the circuitry to a web app. This will require:
- connecting the Arduino to the cloud
- building a web app to include a color picker
 
Stage 3b:
Have the LED show the combined colors of the web app instances.

<img width="734" alt="Screenshot 2024-04-05 at 3 24 25 PM" src="https://github.com/thewordisbird/ProxiPalette/assets/66326100/bb901b9b-6744-43bc-9c0a-aa19d9aabf2d">

Stage 4:
Include mock proximity controller to consider magnitude of users color based on proximity

<img width="731" alt="Screenshot 2024-04-05 at 3 26 11 PM" src="https://github.com/thewordisbird/ProxiPalette/assets/66326100/9b074e4a-5f7a-4824-9792-fe9334c3b0ee">

Stage N:
Use proximity api in device instead of mock controller in web app. This will probably require creating a native app to have access to the device proximity api.
