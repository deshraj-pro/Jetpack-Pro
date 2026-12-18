# Patch Guide — Desh-Raj-Modification.patch

Jetpack Pro ki saari modifications ek hi file me hain: `Desh-Raj-Modification.patch` (repo ke root me).

## Patch kya karta hai

1. **Desh Raj Meta** — article ke end me lage meta block se slug, tags, categories aur number bhar jata hai. Block publish se pehle hat jata hai.
2. **Number se photo auto-attach** — Downloads folder ki photo jiske comment me `#N` ho, wo usi number wale post ki featured image ban jati hai. Number na mile to slug-naam, phir comment-slug try hota hai.
3. **Bulk Publish** — har post ka alag box, number apne aap badhta hai, copy ki hui post Bulk screen par aate hi apne aap bhar jati hai aur dobara nahi judti. Ek baar me zyada se zyada 10 posts.
4. **"Agli post likho" card** — post publish hote hi Posts list ke upar card: agla number aur bada button, jisse khali naya editor khul jata hai.
5. **Smart publish sheet** — Slug, Tags, Categories, Image, Sharing ek hi sheet me; "Require all fields" ON ho to chaaro set hue bina publish nahi hota. Featured photo apne asal ratio me dikhti hai.
6. **Category picker** — RECENT / DEFAULT tabs. Recent me jo category abhi use ki gayi hai wahi sabse upar aati hai, aur last tab yaad rehta hai.
7. **Author Stats** — author-wise post count, graph, comparison aur post list.
8. **Jetpack Pro pehchan** — app naam "Jetpack Pro", package `deshraj.jetpack.pro`, version 26.7 (1). Naya D-bijli logo, safed khulne wali screen, red theme (graph ke rang waise hi).
9. **Me, About aur Help screens** — Share, About, GitHub aur Log out links; "My Profile" aur "Experimental Features" hataye gaye. About me "Desh Raj Family" ke teen original logo.
10. **CC Nyay And Services** — Me screen par CCNS poster card (tap par ccns.in khulta hai) aur Reader me ccns.in ki posts usi purane design me.
11. **Editor improvements** — Post Settings button, slug clear-×, khali paragraph saaf, Debug Menu band.
12. **Halka APK** — sirf 64-bit (arm64), code aur resources sikude hue, debug symbols band.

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
