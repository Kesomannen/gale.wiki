## Overview

Profile sync is a new beta feature in Gale. Similarly to Thunderstore's codes, it allows you to easily share profiles with others. However, Gale's profile sync also has automatic updates and persistent profiles.

> [!IMPORTANT]
> Profile sync is currently in beta. **Profile uploading and updating is only available to select test users!**

## Tutorial

Each synced profile has one owner, who is allowed to push updates to other users. While the owner must log in using Discord, the subscribers don't and can remain anonymous.

You can access the synced profile controls from the sync button next to the profile dropdown:

![bild](https://github.com/user-attachments/assets/273a3718-29d4-4dd9-aa0a-2adac3044b4c)

### Create a profile

To create a synced profile, you need to be logged in with Discord. Note that this is currently limited to select users.

After logging in, hit `Connect` to upload your profile and assign it a unique ID. Share this ID with friends to let them subscribe to your profile.

After making changes to your profile, hit `Push update` in the sync dialog to upload your changes and notify subscribers. Note that this requires you to be logged in and the owner of the profile.

### Subscribe to a profile

To subscribe to a synced profile, go to `Import > ...profile from code` and paste the profile ID. When imported, the profile will be locked from modification. This is to avoid desyncs from the owner's version of the profile.

When the owner pushes a change, click the `Pull update` button to sync your profile. This is also done whenever you launch the game (can be turned off in settings).

> [!NOTE]
> If a change was pushed while you had the profile open, Gale might not register it immediately. To manually refresh the profile's state, hit the `Refresh` button.

### Disconnect a profile

Hit `Disconnect` to remove a profile's connection to the server. If you are the owner, this will also prompt you whether to remove the profile from the database. Removing a profile from the database disconnects all the current clients. Keeping it means you can resume pushing updates by importing the profile with the same ID at a later time.

## API

The sync API is open-source and documented to allow other apps to interface with the system. See more in the [dedicated repository](https://github.com/Kesomannen/gale-sync).
