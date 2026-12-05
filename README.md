# Rack — releases

### ▶ Try Rack in your browser: **https://ryankev.github.io/rackapp/**

No account, no download. Your profile and resume stay in your browser.

---

This repository exists to hand out **builds and a version manifest**, and
nothing else. The source lives in a private repository.

## Mac app

Download the newest `.dmg` from [Releases](../../releases), drag Rack into
Applications, then open **System Settings → Privacy & Security → Open Anyway**
the first time. Rack is ad-hoc signed but not notarised, so macOS will stop it
once; that is expected and the detour only happens on the first launch.

No invite code is needed. Anyone can download and use it.

## Problems or questions

[Open an issue](../../issues). Please don't attach your resume.

## What `latest.json` is

The app fetches this one file, once a day, to find out whether a newer build
exists. It sends nothing about you — no version, no identifier, no query
string. It asks *"what is the latest version"*, never *"am I out of date"*, and
compares the answer on your own machine. It downloads and runs nothing; it
shows a version and a link, and you fetch the build yourself.

The check can be switched off in the app.
