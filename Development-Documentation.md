React Native Expo.
Our project uses [EXPO](https://expo.dev/accounts/angelauq) to build our react-native application into iOS and Android. To run [xCode](https://developer.apple.com/xcode/) (only for iOS) or [Android SDK](https://developer.android.com/studio) is required. We chose this as it seemed the easiest way to develop polarity between the two platforms and hopefully eventually web.
![Expo](https://github.com/user-attachments/assets/0791fbe0-40eb-4e0d-8a9c-1a14dc004ac2)

The following is our project root, and below the structures are explain for components  
![ProjectRoot](https://github.com/user-attachments/assets/5d91066f-0975-40ac-8219-85e3b10df7f6)  

├── app/  
All page files to render in routing    

├── components/  
TSX components to render into root  

├── interfaces/  
TS database interfaces and mockdata  

├── styles/  
Stylesheets to style rendered components  

We use JSON style variables to store a mock-database. All the components of which can be seen in the following image.  
![Database](https://github.com/user-attachments/assets/7a584961-017a-481c-a241-c048d16dbcb3)

The login page verifies users with the mock-database. There are four logins hard-coded in mockdata. "StarAngela", "StarYuki", "StarGrace" and "StarShirley" with all passwords being set to "password123".  
![Login](https://github.com/user-attachments/assets/c8ac5e69-2446-44d0-ae69-aaa50adf88cb)

Components are rendered via "renderItem" function that passes in props data to the component including style sheets which get merged. This allocated self rendering to the component while maintaining the ability to define style sheets outwards. A list-style react component function then takes the renderItem function and generates lists of components.  
![RenderComponents](https://github.com/user-attachments/assets/337ba8bd-422e-47f5-9dd2-b8dc402bc83e)
