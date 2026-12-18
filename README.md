# Jetpack Pro

**Desh Raj Modification — Jetpack Android app, tez Hindi news publishing ke liye personally modified.**

![Jetpack 26.7](https://img.shields.io/badge/Jetpack-26.7-blue)
![Version 26.7 (1)](https://img.shields.io/badge/Version-26.7%20(1)-purple)
![Android arm64](https://img.shields.io/badge/Android-arm64-green)
![Debug APK](https://img.shields.io/badge/APK-Debug-orange)
![GitHub Actions](https://img.shields.io/badge/Build-GitHub%20Actions-black)

---

## Table of Contents

- [Parichay](#parichay)
- [Features](#features)
  - [1. Desh Raj Meta](#1-desh-raj-meta)
  - [2. Number se Photo Auto-attach](#2-number-se-photo-auto-attach)
  - [3. Smart Publish Sheet](#3-smart-publish-sheet)
  - [4. Category Picker](#4-category-picker)
  - [5. Author Stats](#5-author-stats)
  - [6. Nayi Pehchan — Logo, Theme, Screens](#6-nayi-pehchan--logo-theme-screens)
  - [7. CC Nyay And Services](#7-cc-nyay-and-services)
  - [8. Editor Improvements](#8-editor-improvements)
- [Settings](#settings)
- [Build ka Tareeka](#build-ka-tareeka)
- [WordPress.com Login (OAuth)](#wordpresscom-login-oauth)
- [Note](#note)

---

## Parichay

Ye ek personally modified Jetpack / WordPress Android app hai, jo **Right News** (rightnews.in) par tez Hindi news publishing ke liye banaya gaya hai.

Ye WordPress-Android **26.7** version par based hai. App ka naam **Jetpack Pro** hai, package `deshraj.jetpack.pro` hai aur version **26.7 (1)** hai. Saari modifications ek hi patch file — `Desh-Raj-Modification.patch` — se apply hoti hain, aur APK GitHub Actions se apne aap ban jata hai. Build sirf **64-bit (arm64)** ka hota hai, isliye APK ka size chhota rehta hai. Ye official Jetpack app ke saath-saath install hota hai — ye Play Store update nahi hai.

**Current release: [Jetpack Pro v1.0](https://github.com/deshraj-pro/Jetpack-Pro/releases/tag/v1.0)** — final Build #7 ka APK (`jetpack-debug-apk.zip`, 85.8 MB) release page se download hota hai.

> **Ye app sirf Right News par nahi, kisi bhi WordPress site par chalega.** Login karke jo site select karoge, saare features usi site par kaam karenge.

---

## Features

### 1. Desh Raj Meta

Article ke **end me** ye block lagao:

```text
Desh Raj Meta
number: 1
slug: shimla-barfbari-paryatak-bheed
tags: Shimla Snowfall, Tourism
categories: Himachal, National
```

| Field | Kaam |
| --- | --- |
| `number:` | Post ka number — photo jodne ke kaam aata hai |
| `slug:` | Chhote aksharon me, shabdon ke beech hyphen `-` |
| `tags:` | English me, comma `,` se alag |
| `categories:` | Site me pehle se maujood categories ke exact naam |

Article paste karte hi slug, tags aur categories khud bhar jayenge. Ye block article se hat jayega — reader ko dikhega nahi, aur number bhi post me kabhi nahi dikhta. Jo category site me nahi hai, wo skip ho jayegi — nayi category nahi banegi.

### 2. Number se Photo Auto-attach

Photo phone ke **Downloads folder** me honi chahiye. Photo dhoondhne ka order ye hai — jo pehle match ho jaye:

1. **Number (pehle):** Photo ke comment me sirf `#1`, `#2` is tarah number ho, aur article ke meta me wahi `number: 1` ho, to photo khud usi post ki featured image ban jayegi. Isse galat photo lagne ki galti nahi hoti.
2. **File ka naam:** Slug ke shabd, beech me space — jaise `Shimla Barfbari Paryatak Bheed.jpg`
3. **Photo ke comment me slug:** Jaise `shimla-barfbari-paryatak-bheed`

**Ek hi number ki do photo hon to sabse nayi download hui photo select hogi** — purani photo Downloads me padi reh gayi ho to bhi nayi wali hi lagegi.

Comment me hyphen ho ya space, dono chalega. Bade-chhote akshar se bhi fark nahi padta. Photo jaisi hai waisi hi lagegi, size kam nahi hota.

### 3. Smart Publish Sheet

Publish dabane par sheet me **Slug, Tags, Categories, Image aur Sharing** — sab ek jagah dikhta hai aur yahin se change bhi ho jata hai. **Image wali jagah par photo ka preview dikhta hai**, taaki publish se pehle sahi photo lagi hai ya nahi, ye turant pata chal jaye.

**Require all fields to publish** setting ON ho to publish button tabhi chalega jab slug, tags, categories aur image — chaaro set honge. Kuch missing ho to publish nahi hoga.

### 4. Category Picker

Category select karne par upar do tabs aate hain — **RECENT** aur **DEFAULT**. Recent me **jo category abhi use ki gayi hai, wahi sabse upar** aati hai (last-used-first), aur picker tumhara last select kiya hua tab yaad rakhta hai.

### 5. Author Stats

Home screen par author-wise post counting dikhti hai — **Author Today, All Author Today, Current Month, Last Month**. Card par tap karne se poori stats screen khulti hai:

- Author ke tabs
- Din / hafta / mahina / saal ke hisaab se graph
- Pichhle samay se comparison percentage
- Author ki post list

Ye jis site me login ho, usi site ke data se chalta hai. Site ka data public hona chahiye, jaise Right News ka hai.

### 6. Nayi Pehchan — Logo, Theme, Screens

- **Logo:** safed par kaala **D** aur laal bijli — app icon, khulne wali screen, welcome screen, About, Help aur Reader, sab jagah yahi ek logo.
- **Khulne wali screen:** safed screen par logo, "Jetpack Pro" aur "by Desh Raj".
- **Red theme:** buttons aur publish button laal. Stats ke graph ke rang waise hi hain — graph ka rang nahi badla gaya.
- **Me screen:** "Share Jetpack Pro with a friend", "About Jetpack Pro", "Jetpack Pro on GitHub" aur "Log out of Jetpack Pro" links. "My Profile" aur "Experimental Features" hata diye gaye hain.
- **About Jetpack Pro:** logo, Version 26.7 (1), "by Desh Raj", aur "Desh Raj Family" me do gol logo — Jetpack Pro aur CC Nyay And Services (original logo). Neeche "BY DESH RAJ".
- **Help screen:** "Contact Desh Raj" dabane par email app khulta hai aur email pehle se bhari hoti hai. "Jetpack Pro Guide" GitHub kholta hai, "Report a Problem" GitHub issues kholta hai.

### 7. CC Nyay And Services

- **Me screen par CCNS poster card** (Log out ke neeche) — tap karne par https://www.ccns.in khulta hai.
- **Reader by default CCNS par** — Reader khulte hi CC Nyay And Services ki posts sabse pehle dikhti hain, Reader ke usi design me, nayi post sabse upar. Dusri feed chunna ho to dropdown se badal sakte ho. Post tap karne par poori post khulti hai. Internet na ho to Retry dikhta hai, khali screen nahi.

### 8. Editor Improvements

- PUBLISH ke paas **Post Settings** button, hamesha dikhta hai
- Post Settings khulte hi sabse upar Slug, Tags, Category wala card
- Post Settings me featured photo apne size ke hisaab se dikhti hai
- Slug likhte hi set ho jata hai, clear (×) button ke saath
- Khali paragraph apne aap saaf
- Debug Menu nahi hai

---

## Settings

Saare features **Me → Desh Raj Modification** se ON/OFF hote hain. Kul **4 settings** hain, sab default ON:

| Setting | Kaam | Default |
| --- | --- | --- |
| Desh Raj Meta | Automatically fills slug, tags and categories from the Desh Raj Meta block in your article. | ON |
| Auto-attach featured image | Finds the featured image in Downloads by the number in the photo's comment, or by slug name. | ON |
| Author Stats | Shows author-wise post counts, graph and post list on the home screen. | ON |
| Require all fields to publish | Slug, tags, categories and featured image must be set before publishing. | ON |

---

## Build ka Tareeka

1. GitHub par [Build Jetpack APK workflow](https://github.com/deshraj-pro/Jetpack-Pro/actions/workflows/build-jetpack.yml) kholo.
2. **Run workflow** dabao, branch `trunk` rakho.
3. Build khatm hone par `jetpack-debug-apk` artifact download karke APK install karo.

Workflow khud tag **26.7** par jaakar `Desh-Raj-Modification.patch` lagata hai. Poori jaankari ke liye [Build Guide](docs/BUILD-GUIDE.md) aur [Patch Guide](docs/PATCH-GUIDE.md) dekho.

> **Dhyan do:** Patch badalne par hamesha naya **Run workflow** chalao, purana failed run dobara mat chalao. Tag `26.7` aur root wali patch file kabhi delete mat karo — build unhi par chalta hai.

---

## WordPress.com Login (OAuth)

WordPress.com login ke liye apni khud ki OAuth app chahiye:

1. [WordPress.com Developer](https://developer.wordpress.com/apps/) par ek nayi app banao.
2. Uske Client ID aur Client Secret ko GitHub repo me **Settings → Secrets and variables → Actions** me in naamon se rakho:
   - `WP_OAUTH_APP_ID`
   - `WP_OAUTH_APP_SECRET`
3. Build ke samay workflow in secrets ko app me laga deta hai.

> **Secret kabhi code ya README me mat likho.** Bina secrets ke build to ban jayega, lekin WordPress.com login kaam nahi karega.

---

## Note

Ye Right News ke liye banaya gaya personal modification hai. Iska Automattic ya WordPress.com se koi sambandh nahi hai. Ye app official Jetpack app ke saath-saath install hota hai — ye Play Store update nahi hai. Har version me kya badla, ye [Release Notes](docs/RELEASE-NOTES.md) me hai.

**by Desh Raj**
