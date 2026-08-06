# Rack — releases

This repository exists to hand out **builds and a version manifest**, and
nothing else. The source lives in a private repository.

## For testers

Download the newest `.dmg` from [Releases](../../releases), drag Rack into
Applications, then open **System Settings → Privacy & Security → Open Anyway**
the first time. Rack is ad-hoc signed but not notarised, so macOS will stop it
once; that is expected and the detour only happens on the first launch.

**You need an invite code.** Rack does not open without one. If you do not have
a code, this build is not usable — that is deliberate, not a fault.

Your existing code keeps working across updates. Redemption is stored on your
own Mac, not in the app, so a new build never asks you for it again.

## What `latest.json` is

The app fetches this one file, once a day, to find out whether a newer build
exists. It sends nothing about you — no version, no identifier, no query
string. It asks *"what is the latest version"*, never *"am I out of date"*, and
compares the answer on your own machine. It downloads and runs nothing; it
shows a version and a link, and you fetch the build yourself.

The check can be switched off in the app.
