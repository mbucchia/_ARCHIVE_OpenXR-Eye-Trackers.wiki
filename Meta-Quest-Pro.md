**In addition to [downloading and installing](../wiki/#download--installation) the _OpenXR-Eye-Trackers_ program on your PC, you must complete all of the steps below in order to use eye tracking with your Meta Quest Pro!**

**THE INSTRUCTIONS BELOW ARE DIFFERENT FOR OCULUS LINK, STEAM LINK AND VIRTUAL DESKTOP - FOLLOW THE INSTRUCTIONS SPECIFIC TO YOUR USAGE**

- [Link Cable or Air Link](#with-link-cable-or-air-link)
- [Virtual Desktop](#with-virtual-desktop)
- [Steam Link](#with-steam-link)

# With Link Cable or Air Link

## On the PC

- You must use the Oculus OpenXR support. To make sure you are using the Oculus OpenXR runtime, open the _Oculus_ application on your PC, then under 'Settings' -> 'General' click 'Set Oculus as active'. The option may be greyed out/not visible if you are already using the Oculus OpenXR runtime.

  ![image](https://user-images.githubusercontent.com/69611560/246680881-f2b704c8-7915-413b-9398-1fa8f88faa8d.png)

- Meta chose to not expose the eye tracking features of the Quest Pro to end users at this time. As a result:
  - **You must create a [developer account](https://developer.oculus.com/sign-up/)**.
  - Open the _Oculus_ application on your PC, then under 'Settings' -> 'Beta' make sure both 'Developer Runtime Features' and 'Eye tracking over Oculus Link' are toggled on.

  ![image](https://user-images.githubusercontent.com/69611560/246680919-173a70f9-e511-43a6-86d9-7ba0a101771a.png)

## On the phone

- Open the _Meta Quest_ app on your phone, then under 'Headset Settings' -> 'Developer Mode' make sure to 'Developer Mode' is toggled on.

  ![image](https://user-images.githubusercontent.com/69611560/247054855-f694691f-456c-418f-a722-377d8f6fb4a2.png)

## On the Quest Pro

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://user-images.githubusercontent.com/69611560/247636558-7f58cd36-b8fe-4490-ac0f-a1aa7a142709.png)

You are now ready for [testing](#testing-that-it-works).

# With Virtual Desktop

IF YOU ARE USING VIRTUALDESKTOXR (VDXR) AS YOUR OPENXR RUNTIME INSTEAD OF STEAMVR - YOU DO NOT NEED TO USE OPENXR-EYE-TRACKERS.

## On the Quest Pro

**YOU MUST USE VIRTUAL DESKTOP 1.29.0 OR HIGHER**

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://user-images.githubusercontent.com/69611560/247636558-7f58cd36-b8fe-4490-ac0f-a1aa7a142709.png)

- Open the _Virtual Desktop_ app and navigate to the 'Streaming' settings. Enable 'Forward face/eye tracking to PC'.

  ![image](https://user-images.githubusercontent.com/69611560/271146131-2e17d0f8-3a96-44b8-b5da-402388780bbf.png)

You are now ready for [testing](#testing-that-it-works).

# With Steam Link

## On the Quest Pro

- Ensure that eye tracking is enabled on your Quest Pro, and you have performed calibration. These settings can be found under 'Settings' -> 'Movement tracking'.

  ![image](https://user-images.githubusercontent.com/69611560/247636558-7f58cd36-b8fe-4490-ac0f-a1aa7a142709.png)

## On the PC

- Open the SteamVR settings, make sure that 'Advanced Settings' is set to 'Show', then under 'Steam Link', turn on 'Enable OSC' and 'Share eye tracking data to other apps on this PC via OSC'. Then under 'OSC Output Port', select '9015 (Custom: VRCFT, ETC.)'.

  ![image](https://user-images.githubusercontent.com/69611560/287546279-93e498dd-e914-4a55-96e1-d86767863180.png)

You are now ready for [testing](#testing-that-it-works).

# Testing that it works

**NOTE: AS OF 12/2/2023, THE TEST APPLICATION IS BROKEN ON STEAM LINK**, this is due to a bug in Steam Link itself and that is unrelated to eye tracking. The eye tracking is working in other applications however.

You can now test the functionality of your eye trackers with the 'OpenXR Eye Trackers Test Application' from 'Start Menu'.

  ![image](https://user-images.githubusercontent.com/69611560/260256729-b6df24fb-05c3-4f10-863c-628dc0b3d1a7.png)
