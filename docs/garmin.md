# Artemidos on a Garmin watch

[← back](../README.md)

A small, free app for the watch. Its own tools work with no phone near. With
Artemidos open on an Android phone, the watch can also be the phone's GPS
receiver.

It is made by Atavistic Concept. It is not made by Garmin, and is not connected
with or endorsed by Garmin.

## Which watches

| Family | Models |
|---|---|
| **fēnix 9** | 43 mm, 47 mm, 51 mm |
| **fēnix 9 Pro** | 43 mm, 47 mm, 51 mm, Solar 47 mm, Solar 51 mm |
| **fēnix 8** | 43 mm, 47 mm, 51 mm, Solar 47 mm, Solar 51 mm |
| **fēnix 8 Pro** | 47 mm, 51 mm, MicroLED |
| **fēnix E** | |
| **tactix 8, quatix 8** | the ones built on the fēnix 8: tactix 8 47 mm, 51 mm and Solar 51 mm, quatix 8 47 mm and 51 mm, quatix 8 Pro |
| **Enduro** | 3 and 4 |

Only the fēnix 9 Pro 47 mm has been worn and tried, with the test versions that
came before this one. The others have run in Garmin's simulator and not yet on a
wrist. If something is wrong on yours, write to
**atavisticconcept@gmail.com** and say which model.

## Getting it

**From Garmin's Connect IQ Store**, the easy way:
**[Artemidos in the Connect IQ Store](https://apps.garmin.com/apps/aa892d2e-618d-48d1-b511-127bdd4ddacd)**.
Open it on the phone that has your watch in Garmin Connect. Updates come through
the store too.

**By cable.** The [latest release](../../../releases/latest) has
`artemidos-garmin-0.4.0.zip`, with one file for each model and a sheet that says
which is yours. This way is for people used to it: the file goes into the folder
`GARMIN/Apps` on the watch, and it is not updated by itself.

There is nothing to pay and nothing to activate on the watch.

## What it does by itself

Everything is on the buttons, so gloves and rain do not matter. **START** opens
the menu, **DOWN** marks the point where you stand.

- **Dogleg.** Point where you will walk and press START. Press it again at each
  turn. The watch counts your paces and keeps the bearing and length of every
  leg, with no satellites needed. It can measure the legs by GPS instead where
  there is a fix. Set the length of your pace first, or walk a known distance
  and let the watch measure it.
- **Walk back.** The last track in reverse: an arrow, the distance left, and a
  buzz at each corner.
- **Mark point.** Keeps the position where you stand.
- **Flash to bang.** START at the flash, START at the sound, and it gives the
  distance, corrected for the air temperature you set.

The watch speaks twenty languages and follows its own language setting.

## With the phone

Needs an **Android** phone with **Artemidos 5.5.0 or newer** and Garmin's own
**Garmin Connect** app, with the watch already paired there. It does not work
with an iPhone.

1. Open Artemidos on the watch and leave it open.
2. On the phone: **Settings → External GPS receiver → Choose the receiver**, and
   choose the watch.

The phone then uses the watch's position in its maps and tools, its step count in
Dogleg, and its pressure in the altimeter when the phone has no barometer. Tracks
and marked points are kept on the watch until the phone confirms it has them.

The phone app's navigation pages need a [key](activation.md). The watch app does
not.

## Know its limits

This is the first public version and it has had little use outdoors. Bearings
come from the watch's compass and paces from its motion sensor, and both can be
wrong. Do not make it the only thing you navigate by.

## Privacy

Nothing is sent to us or to anyone else by this app. See
[Privacy](privacy.md#the-garmin-watch-app).

---

Garmin, fēnix, tactix, quatix, Enduro and Connect IQ are trademarks of Garmin
Ltd. or its subsidiaries, named here only to say what the app runs on.
