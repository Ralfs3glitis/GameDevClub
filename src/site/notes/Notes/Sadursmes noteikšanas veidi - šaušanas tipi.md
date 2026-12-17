---
{"dg-publish":true,"permalink":"/notes/sadursmes-noteiksanas-veidi-sausanas-tipi/","tags":["note"],"dg-note-properties":{"categories":["[[Categories/Projects]]"],"section":"[[Pulciņa nodarbības/4. Pulciņa nodarbība]]","tags":["note"],"created":"2026-09-29","cssclasses":null}}
---

[[Pulciņa nodarbības/4. Pulciņa nodarbība\|Atpakaļ]]

---
# Lode un siena
## Izklāsts
Pieņemsim, ka taisam [[Notes/Pulciņā izmantotās terminoloģijas vārdnīca\|FPS (First-Person Shooter)]] žanra spēli. Šajā žanrā, ieroči parasti ietilpst vienā no 2 kategorijām:
- **Šāviņa tipa** (Projectile)
- **Tūlītējs trāpījums** (Hitscan)
![Pasted image 20260929094215.png\|529](/img/user/Attachments/Images/Pasted%20image%2020260929094215.png)
#### Šāviņa tipa šaušana
- **Šāviņa tipa** ieroči atšķirās ar to, ka to šāviņam ir noteikts **lidojuma ātrums** un bieži arī **nelineāra trajektorija**. 
  Lai to realizētu, veidojam **reālu objektu**, kas lido ar noteiktu ātrumu un seko noteiktiem likumiem, un tas [[Notes/Collisions, layers and masks\|veido sadursmes]] ar sienām un objektiem.
#### Tūlītēja trāpījuma šaušana
- **Tūlītēja trāpījuma** kategorijas ieroči neveido reālu šāviņu, tiek [[Notes/Ray Casting\|raidīts taisns stars]], ar kuru uzreiz iespējams noteikt sadursmi, tās pozīciju, ietekmēto objektu un citas nepieciešamās īpašības. Pēc tam, lai vizuāli **izskatītos**, ka ierocis veido šāviņu, [lineāri interpolējam](https://docs.godotengine.org/en/stable/tutorials/math/interpolation.html) tā vizuālās daļas pozīciju no ieroča līdz sadursmes vietai. 
<img src="https://docs.godotengine.org/en/stable/_images/interpolation_vector.gif" style="border-radius: 4px;">

## Apvienošana
Paņēmieni lai realizētu šos ieroču tipus ir diezgan dažādi, taču bieži tiek izmantoti arī kopā.

- Šāviņi, kas lido pārāk ātri var neveidot sadursmes.
- Sadursmes ietilpst spēļu dziņu fizikas sistēmā, *Godot* pēc noklusējuma ir 60 fizikas kadri (physics ticks) sekundē.
![[Pasted image 20260929104338.png \| center]]
- Ja šāviens fizikas kadrā vispirms atrodas pirms sienas, un nākošajā aiz tās, sadursme **nav notikusi**.
![[collision-noraycast.png \| center]]
- Sadursmes veidojās tikai objektiem **fiziski saskaroties**.
- Ja vēlamies lai objekts saskartos ar sienu arī lielos ātrumos, varam:
	- Palielināt fizikas kadru biežumu
	- Izmantot tikai ļoti biezas sienas (nav vēlams)
	- Apvienot ar [[Notes/Ray Casting\|staru raidīšanu]]

- Ja apvienojam ar [[Notes/Ray Casting\|staru raidīšanu]], varam izmantot objekta atrašanās vietu **iepriekšējā kadrā** un **patreizējā kadrā** lai raidītu staru starp šīm pozīcijām, tādejādi nosakot sadursmes starp kadriem.
![[collision-raycast.png \| center]]
# Iztestē!
Ielādē [projektu](https://github.com/Ralfs3glitis/GameDevClubPhysicsTestBowGame) un pārbaudi šāviņus ar lielu ātrumu. Sameklē ar cik lielu ātrumu bultas lido cauri sienai!
![Pasted image 20261005092718.png\|676](/img/user/Attachments/Images/Pasted%20image%2020261005092718.png)