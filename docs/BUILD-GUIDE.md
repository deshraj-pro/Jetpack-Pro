# Build Guide — Jetpack Pro

Ye guide batati hai ki Jetpack Pro ka APK GitHub par kaise banta hai.

## Pehle ye samajh lo

- Build **tag 26.7** ke code par hota hai, `trunk` par nahi.
- Workflow pehle `Desh-Raj-Modification.patch` ko repo ke root se uthata hai, phir tag 26.7 par jaakar patch lagata hai.
- Isliye **tag `26.7` aur root wali patch file kabhi delete mat karna** — build toot jayega.

## Build chalana

1. [Jetpack-Pro repo](https://github.com/deshraj-pro/Jetpack-Pro) kholo.
2. **Actions** tab kholo.
3. Left side me **Build Jetpack APK** chuno.
4. **Run workflow** dabao, branch `trunk` rakho, phir green **Run workflow** dabao.
5. Build pura hone par green tick aayega. Neeche **Artifacts** me `jetpack-debug-apk` milega.
6. Artifact download karke APK phone me install karo.

> **Dhyan do:** Patch badalne par hamesha naya **Run workflow** chalao. Purane failed run par "Re-run failed jobs" mat dabao.

## Secrets (ek baar ki setting)

WordPress.com login ke liye repo me do secrets hone chahiye:

**Settings → Secrets and variables → Actions**

| Secret | Value |
| --- | --- |
| `WP_OAUTH_APP_ID` | WordPress.com OAuth app ki Client ID |
| `WP_OAUTH_APP_SECRET` | Usi app ka Client Secret |

Secrets na hon to build ban jayega, lekin WordPress.com login kaam nahi karega. Secret kabhi code ya README me mat likho.

## Build fail ho to

1. Actions me fail wale run par tap karo.
2. Laal wale step ko kholo aur error ki aakhri lines ka screenshot lo.
3. Screenshot bhej do — error dekh kar fix ho jayega.

## Release

Taiyaar APK [Jetpack Pro v1.0 release](https://github.com/deshraj-pro/Jetpack-Pro/releases/tag/v1.0) par `jetpack-debug-apk.zip` naam se milta hai. Release wala APK hamesha sabse naye safal build ka hota hai.

## Build ka record

- **18 December 2026, Build #7 (final):** safal, 13 minute 52 second, APK 85.8 MB. Isi build ka APK v1.0 release par hai.
  https://github.com/deshraj-pro/Jetpack-Pro/actions/runs/50326617643
- **18 December 2026, Build #6:** safal, 13 minute 58 second, APK 85.8 MB.
  https://github.com/deshraj-pro/Jetpack-Pro/actions/runs/50315689477
- **18 December 2026, Build #3:** safal, 13 minute 1 second, APK 85.9 MB.
  https://github.com/deshraj-pro/Jetpack-Pro/actions/runs/50266542569
