To test DearScholar on an emulated Android device, you can use ```Android Studio```, but there is another, disk-saving way that I will describe here using ```Cordova Command Line Tools```, ```Android Studio``` or ```Android SDK```, ```Android Command Line Tools```, and ```Gradle```.

#### I) Install ```Cordova Command Line Tools```

1) ```sudo npm install -g cordova```

##### Notes
* Before you can install these tools on a Macbook, you need to install ```X-code```, ```brew```, and ```NPM```.
* Check you have installed version ```10.0.0``` that ships with Android version ```9.0.0``` and iOS version ```6.1.0```, which are currently being used for DearScholar by running ```cordova -v```.

#### II) Install ```java8```
Thanks to [Mkyong](https://mkyong.com/java/how-to-install-java-on-mac-osx/).

1) ```brew install openjdk@8```

2) ```sudo ln -sfn /usr/local/opt/openjdk@8/libexec/openjdk.jdk /Library/Java/JavaVirtualMachines/openjdk-8.jdk```

3) ```echo 'export PATH="/usr/local/opt/openjdk@8/bin:$PATH"' >> ~/.zshrc```

4) ```source ~/.zshrc```

#### III) Install  ```Android SDK``` and ```Android Command Line Tools```
Thanks to [Kyru Cabading](https://medium.com/@kyrusri/how-to-install-android-sdk-for-flutter-without-android-studio-on-mac-ca7dfaf096ae).

1) ```brew install --cask android-sdk```

2) Open your bash_profile with ```open .bash_profile```, add the line ```export ANDROID_SDK_ROOT="/usr/local/share/android-sdk"```, and save these changes with ```source .bash_profile```. If the file bash_profile does not exist, create it by ```touch .bash_profile```.

3) ```mkdir -p .android && touch .android/repositories.cfg``` to create ```repositories.cfg```

4) ```sdkmanager --update```

5) ```sdkmanager "platform-tools" "platforms;android-29" "build-tools;29.0.2"```

#### IV) Install  ```Gradle```
1) On iOS: ```brew install gradle```

2) On Linux ```sdk install gradle 6.5.1```

#### IV) Install an Android emulator
Thanks to [@mrk-han](https://gist.github.com/mrk-han/66ac1a724456cadf1c93f4218c6060ae).

1) ```sdkmanager --install "system-images;android-29;default;x86"``` to download the emulator image;

2) ```echo "no" | avdmanager --verbose create avd --force --name "generic_10" --package "system-images;android-29;default;x86" --tag "default" --abi "x86"``` to create the image;

3) ```for f in ~/.android/avd/*.avd/config.ini; do echo 'hw.keyboard=yes' >> "$f"; done``` to enable keys from your laptop to be sent to the emulator.

##### Notes
* On [@mrk-han's Gist page](https://gist.github.com/mrk-han/66ac1a724456cadf1c93f4218c6060ae), you can find commands to install various other Android emulators.

#### V) Initiate the Android emulator
Navigate to the folder where the ```Android Command Line Tools``` have been installed (e.g., ```/usr/local/Caskroom/android-sdk/4333796/``` ) and run ```./emulator/emulator -avd generic_10```, and... the emulator should appear.

:children_crossing: The emulator acts slower than a real device and, also, has a bug with the keyboard appearance. Will fix this.

#### Notes
* On a Macbook, on first launch of the emulator, the operating system might display an error saying ```Emulator can not be opened because the Developer can not be verified```. To fix this choose Apple menu > System Preferences, click Security & Privacy, then click General. In this window, let Apple know that you trust the emulator.

* You can run ```./emulator/emulator -avd generic_10  -no-cache``` to start a fresh instance of the emulator.