# Sale App - APK banane ka tareeqa

1. GitHub par naya repository banayen (New repository).
2. Is zip ki saari files (src, scripts, .github, package.json, capacitor.config.json, .gitignore) repository mein upload karen.
3. GitHub par Actions tab kholen, "Build APK" chunen, "Run workflow" dabayein (push par apne aap bhi chalta hai).
4. 5-8 minute baad run mein neeche "Artifacts" mein "sale-app-apk" download karen, zip kholen, andar app-debug.apk hai.
5. APK phone mein install karen. Pehli dafa print par Bluetooth printer chunen; uske baad dobara nahi poochega.

Notes:
- Login DR List ke DR ID aur Password se hota hai. Super admin ID se login par Setup mein DR List nazar aati hai.
- Printer Bluetooth LE (BLE) hona chahiye. Aam classic Bluetooth printer is plugin se connect nahi hota.
- Bills (Paid/Pending/History, discount, outlet) SQLite database mein save hote hain. Brands, rates, outlets aur DR list phone ke storage mein hain. Bill save na ho to screen par laal error aur fix likha aata hai.
- Page mein tabdeeli ke liye src/index.html badlen aur repository mein update karen, APK dobara ban jayegi.
