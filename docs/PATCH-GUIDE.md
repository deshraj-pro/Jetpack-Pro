# Patch Guide — Desh-Raj-Modification.patch

Jetpack Pro ki saari modifications ek hi file me hain: `Desh-Raj-Modification.patch` (repo ke root me).

## Patch kya karta hai

1. **Desh Raj Meta** — article ke end me lage meta block se slug, tags, categories aur number bhar jata hai. Block publish se pehle hat jata hai.
2. **Number se photo auto-attach** — Downloads folder ki photo jiske comment me `#N` ho, wo usi number wale post ki featured image ban jati hai. Ek hi number ki do photo hon to **sabse nayi download hui photo** select hoti hai. Number na mile to slug-naam, phir comment-slug try hota hai.
3. **Smart publish sheet** — Slug, Tags, Categories, Image, Sharing ek hi sheet me; Image wali jagah par **photo ka preview dikhta hai**; "Require all fields" ON ho to chaaro set hue bina publish nahi hota.
4. **Category picker** — RECENT / DEFAULT tabs. Recent me jo category abhi use ki gayi hai wahi sabse upar aati hai, aur last tab yaad rehta hai.
5. **Author Stats** — author-wise post count, graph, comparison aur post list.
6. **Jetpack Pro pehchan** — app naam "Jetpack Pro", package `deshraj.jetpack.pro`, version 26.7 (1). Naya D-bijli logo sab jagah (app icon, khulne wali screen, welcome screen, About, Help, Reader), safed khulne wali screen par "Jetpack Pro" aur "by Desh Raj", red theme (status aur graph ke rang waise hi).
7. **Me, About aur Help screens** — Share, About, GitHub aur Log out links; "My Profile" aur "Experimental Features" hataye gaye. About me "Desh Raj Family" ke do logo — Jetpack Pro aur CC Nyay And Services (original logo). Help me "Contact Desh Raj" (email app), "Jetpack Pro Guide" aur "Report a Problem".
8. **CC Nyay And Services** — Me screen par CCNS poster card (Log out ke neeche, tap par ccns.in khulta hai) aur Reader khulte hi ccns.in ki posts sabse pehle, Reader ke usi design me.
9. **Editor improvements** — Post Settings button, Post Settings me photo apne size ke hisaab se, slug clear-×, khali paragraph saaf, Debug Menu band.
10. **Halka APK** — sirf 64-bit (arm64), code aur resources sikude hue, debug symbols band.

## Settings

Patch me kul **4 settings** hain (Me → Desh Raj Modification), sab default ON:

1. Desh Raj Meta
2. Auto-attach featured image
3. Author Stats
4. Require all fields to publish

## Patch kaise lagta hai

Workflow khud lagata hai:

1. Patch file ko surakshit jagah copy karta hai.
2. `git checkout 26.7` — tag 26.7 ka code lata hai.
3. `git apply Desh-Raj-Modification.patch` — patch lagata hai.
4. Phir APK banata hai.

## Naye Jetpack version par patch lagana ho to

1. Naye version ke tag par patch apply karke dekho (`git apply --check`).
2. Jahan apply fail ho, wo hissa naye code ke hisaab se theek karo.
3. Saari jaanch dobara karo: settings ke naam, meta parser, photo matching, warnings zero.
4. Patch file repo root me badal kar naya **Run workflow** chalao.

> Abhi app jaan-boojh kar **26.7** par rakha hai. Naye version par jana ho to pehle bolna hoga — patch dobara jaanchna padega.
