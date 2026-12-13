# Desh Raj Modification

Ye ek personally modified Jetpack / WordPress Android app hai, jo **Right News** (rightnews.in) par tez Hindi news publishing ke liye banaya gaya hai.

Ye WordPress-Android **26.7** version par based hai. Saari modifications ek hi patch file — `Desh-Raj-Modification.patch` — se apply hoti hain, aur APK GitHub Actions se apne aap ban jata hai.

**Ye app sirf Right News par nahi, kisi bhi WordPress site par chalega.** Login karke jo site select karoge, saare features usi site par kaam karenge.

## Features

### 1. Desh Raj Meta

Article ke **end me** ye block lagao:

```
Desh Raj Meta
slug: shimla-barfbari-paryatak-bheed
tags: Shimla Snowfall, Tourism
categories: Himachal, National
```

- **slug:** chhote aksharon me, shabdon ke beech hyphen `-`
- **tags:** English me, comma `,` se alag
- **categories:** site me jo categories pehle se hain, unke exact naam. Jo category site me nahi hai, wo skip ho jayegi — nayi category nahi banegi

Publish karte hi slug, tags aur categories khud bhar jayenge. Ye block article se hat jayega, reader ko dikhega nahi.

### 2. Auto-attach featured image

Photo phone ke **Downloads folder** me honi chahiye. Do tareeke hain, jo pehle match ho jaye:

**Tareeka 1 — file ka naam** (slug ke shabd, beech me space):

```
Shimla Barfbari Paryatak Bheed.jpg
```

**Tareeka 2 — photo ke Comment me slug:**

```
shimla-barfbari-paryatak-bheed
```

Comment me hyphen ho ya space, dono chalega. Bade-chhote akshar se bhi fark nahi padta. Photo apne aap featured image ban jayegi.

### 3. Author Stats

Home screen par author-wise post counting dikhti hai — **Author Today, All Author Today, Current Month, Last Month**. Card par tap karne se poori stats screen khulti hai: author ke tabs, 7 din ka graph, pichhle din se comparison percentage (minus me red, plus me green) aur author ki post list.

Ye jis site me login ho, usi site ke data se chalta hai. Site ka data public hona chahiye, jaise Right News ka hai.

### 4. Smart publish sheet

Publish dabane par sheet me **Slug, Tags, Categories aur Image** — sab dikhta hai aur yahin se change bhi ho jata hai. Post Settings kholne ki zaroorat nahi padti. Photo centre me apne size ke hisaab se dikhti hai (1:1 square, 16:9 chaudi).

**Require all fields to publish** setting ON ho to publish button tabhi green hoga jab chaaro (slug, tags, categories, image) set honge. Kuch missing ho to button dim rahega aur publish nahi hoga.

### 5. Category picker

Category select karne par upar do tabs aate hain — **RECENT** aur **DEFAULT**. Recent me jo category sabse zyada use hoti hai wo sabse upar hoti hai, aur picker tumhara last select kiya hua tab yaad rakhta hai.

### 6. Editor improvements

- Toolbar me **Post Settings** button
- Slug likhte hi set ho jata hai, clear (×) button ke saath
- Tags clear (×) button
- Slug dialog ke saath keyboard khud khulta aur band hota hai
- Haal ki categories upar
- Khali paragraph apne aap saaf
- Debug Menu nahi hai

### 7. Halka APK

Sirf 64-bit (arm64) build — APK ka size chhota rehta hai.

## Settings

Saare features **Me → Desh Raj Modification** se ON/OFF hote hain. Sab default ON hain:

- **Desh Raj Meta** — Automatically fills slug, tags and categories from the Desh Raj Meta block in your article.
- **Auto-attach featured image** — Finds the featured image in Downloads by slug name, or by the slug in the photo's comment.
- **Author Stats** — Shows author-wise post counts, graph and post list on the home screen.
- **Require all fields to publish** — Slug, tags, categories and featured image must be set before publishing.

## Build ka tareeka

1. `Desh-Raj-Modification.patch` WordPress-Android tag **26.7** par apply hoti hai.
2. GitHub Actions workflow **Build Jetpack APK** debug APK banata hai.
3. `jetpack-debug-apk` artifact download karke APK install karo.

## Note

Ye Right News ke liye banaya gaya personal fork hai. Iska Automattic ya WordPress.com se koi sambandh nahi hai. Ye app official Jetpack app ke saath-saath install hota hai, ye Play Store update nahi hai.
