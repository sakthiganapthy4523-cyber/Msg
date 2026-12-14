# MSG: personal AI assistant for Android

## Install on your phone (easiest: laptop + Android Studio)
1. Install Android Studio from developer.android.com/studio.
2. Unzip this folder. Android Studio: **Open** > select the `MSG` folder. Wait for sync (needs internet, a few minutes).
3. On the phone: Settings > About phone > tap "OS version" 7 times. Then Additional settings > Developer options > turn on **USB debugging** and **Install via USB**.
4. Plug in the phone, accept the prompt, press **Run**.

## Or build the APK in the cloud (GitHub)
1. Create a **private** repository and upload the *contents* of this folder.
2. Make sure `.github/workflows/build-apk.yml` was uploaded (hidden folders are often skipped;
   if so, use Add file > Create new file, type that path, and paste its contents).
3. Actions tab > Build APK > when green, download **MSG-apk**, unzip, open the APK on your phone.

## Add the AI brain (once)
1. Go to huggingface.co/litert-community/Gemma3-1B-IT, sign in, accept the Gemma licence.
2. Download `gemma3-1b-it-int4.task` (about 530 MB) to the phone.
3. MSG > Settings > **Import .task model**.

## Voice
Phone Settings: download the offline speech language and offline text-to-speech voice for Speech Services by Google.

## New in 1.1
- Answers appear word by word.
- Chat > **File**: pick a text or Word (.docx) file from any folder, then ask about it. Only the first part of a long file is read.
- Say or type **sing a song** for a sing-song rhyme.

## Commands that work without a model
torch on/off, set a timer for 5 minutes, set an alarm for 6:30 am, call <number>, open <app>,
search for <topic>, open settings, what time is it, what's the date, battery.

## Limits of this version
- "Hey Jessy" works only while the app is on screen. No background wake word.
- English commands. No contact lookup, no sending messages.
- A reply that is being generated cannot be stopped midway.
- No image or video generation, and no laptop version.

`app/personal.keystore` is a throwaway key for your own installs. Do not use it to publish the app.
