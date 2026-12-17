---
{"dg-publish":true,"permalink":"/notes/core-loop/","tags":["note"],"dg-note-properties":{"categories":["[[Categories/Projects]]"],"section":"[[Pulciņa nodarbības/1. Pulciņa nodarbība]]","tags":["note"],"created":"2026-09-14","cssclasses":null,"aliases":["Pamata cikls"]}}
---

[[Pulciņa nodarbības/1. Pulciņa nodarbība\|Atpakaļ]]

---
# Video materiāls

<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/clippings/andrew-chambers-you-re-making-game-development-too-hard/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">




<a href="https://www.youtube.com/watch?v=kJyvnMFYTQw">
  <div style="border: 1px solid var(--background-modifier-border); padding: 10px; border-radius: 8px; text-align: center;">
    <strong style="display: block; margin-bottom: 8px;">You're Making Game Development Too Hard</strong>
    <img src="https://i.ytimg.com/vi/kJyvnMFYTQw/maxresdefault.jpg" style="width: 100%; border-radius: 4px;">
  </div>
</a>

</div></div>


---

<div class="transclusion internal-embed is-loaded"><a class="markdown-embed-link" href="/clippings/roblox-learn-what-s-a-core-loop-on-roblox/" aria-label="Open link"><svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round" class="svg-icon lucide-link"><path d="M10 13a5 5 0 0 0 7.54.54l3-3a5 5 0 0 0-7.07-7.07l-1.72 1.71"></path><path d="M14 11a5 5 0 0 0-7.54-.54l-3 3a5 5 0 0 0 7.07 7.07l1.71-1.71"></path></svg></a><div class="markdown-embed">




<a href="https://www.youtube.com/watch?v=gkFKF9A-snY">
  <div style="border: 1px solid var(--background-modifier-border); padding: 10px; border-radius: 8px; text-align: center;">
    <strong style="display: block; margin-bottom: 8px;">What's a core loop on Roblox?</strong>
    <img src="https://i.ytimg.com/vi/gkFKF9A-snY/maxresdefault.jpg" style="width: 100%; border-radius: 4px;">
  </div>
</a>


</div></div>


---
# Definīcija
**Core Loop** jeb **Core Gameplay Loop** jeb **Pamata Cikls** ir spēles bāze.
Tas ir baudāmu darību cikls, kuru spēlētājs atkārtoti pilda, to var darīt atkal un atkal ar nelielām variācijām, **nenogurstot**. Tajā parasti ietilpst visas spēles mehānikas, vai to pildot spēlētājam ir pieejamas visas spēles mehānikas. 
# Piemērs
**MMORPG** gadījumā, tas būtu:
- Izpildīt misiju
- Iegūt atlīdzību
- Iegūt jaunas spējas / uzlabot savu tēlu
- Doties grūtākā misijā

![Pasted image 20260917150735.png](/img/user/Attachments/Images/Pasted%20image%2020260917150735.png)

Parasti ciklā ir kāda sarežģīta darbība, atalgojums par to, kuru iztērējot, iegūstam mazu variāciju atkal pildot darbību un turpinot ciklu. 