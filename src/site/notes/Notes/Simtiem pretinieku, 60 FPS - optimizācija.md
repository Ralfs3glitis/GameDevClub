---
{"dg-publish":true,"permalink":"/notes/simtiem-pretinieku-60-fps-optimizacija/","tags":["note","journal"],"dg-note-properties":{"categories":["[[Categories/Projects]]"],"references":["[[Notes/Datorspēļu dizains un programmēšana]]"],"created":"2026-12-03T15:08","tags":["note","journal"],"cssclasses":null}}
---

# Simtiem pretinieku, 60 FPS

_Veiktspēja bullet heaven spēlē: mērīšana, kešošana un objektu pūls_

## Ievads

### Bullet heaven

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 840 330"> <text x="210" y="34" text-anchor="middle" font-size="28" fill="var(--text-muted, #8a8a8a)">bullet hell</text> <path d="M253 82a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M248 103a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M235 120a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M216 129a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M194 129a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M175 120a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M162 103a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M157 82a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M162 61a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M248 61a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M296 96a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M288 121a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M274 143a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M254 160a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M230 170a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M204 174a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M178 170a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M155 159a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M135 142a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M121 120a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M114 94a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M114 68a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M296 70a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M341 89a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M336 117a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M326 143a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M311 167a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M291 187a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M267 203a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M241 213a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M212 218a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M184 216a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M157 209a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M131 196a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M109 178a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M91 156a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M78 131a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M71 104a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M69 75a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M339 60a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M381 118a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M373 146a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M360 173a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M343 197a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M322 219a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M298 236a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M272 249a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M243 258a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M155 255a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M127 244a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M101 229a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M79 210a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M59 188a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M44 162a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M33 135a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M27 105a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M25 76a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M383 59a5 5 0 1 0 10 0a5 5 0 1 0 -10 0 M385 88a5 5 0 1 0 10 0a5 5 0 1 0 -10 0" fill="var(--color-red, #e93147)"/> <circle cx="210" cy="82" r="14" fill="var(--color-pink, #d53984)"/> <circle cx="210" cy="262" r="9" fill="var(--color-accent, #7f6df2)"/> <text x="210" y="318" text-anchor="middle" font-size="24">tev draud briesmas</text> <text x="630" y="34" text-anchor="middle" font-size="28" fill="var(--color-green, #08b94e)">bullet heaven</text> <path d="M587 220h10v10h-10z M580 116h10v10h-10z M520 145h10v10h-10z M739 195h10v10h-10z M737 183h10v10h-10z M697 188h10v10h-10z M487 215h10v10h-10z M691 211h10v10h-10z M508 74h10v10h-10z M527 125h10v10h-10z M699 155h10v10h-10z M688 106h10v10h-10z M676 211h10v10h-10z M570 269h10v10h-10z M680 250h10v10h-10z M555 101h10v10h-10z M552 146h10v10h-10z M710 188h10v10h-10z M577 86h10v10h-10z M574 252h10v10h-10z M528 185h10v10h-10z M664 62h10v10h-10z M630 259h10v10h-10z M467 144h10v10h-10z M612 90h10v10h-10z M707 155h10v10h-10z M496 217h10v10h-10z M695 236h10v10h-10z M760 188h10v10h-10z M637 68h10v10h-10z M698 110h10v10h-10z M581 72h10v10h-10z M522 121h10v10h-10z M715 58h10v10h-10z M488 180h10v10h-10z M757 202h10v10h-10z M521 61h10v10h-10z M668 97h10v10h-10z M520 231h10v10h-10z M741 175h10v10h-10z M665 216h10v10h-10z M764 203h10v10h-10z M691 214h10v10h-10z M501 238h10v10h-10z M727 205h10v10h-10z M472 127h10v10h-10z M692 56h10v10h-10z M605 245h10v10h-10z M523 255h10v10h-10z M708 146h10v10h-10z M667 225h10v10h-10z M638 251h10v10h-10z M543 125h10v10h-10z M738 165h10v10h-10z M538 233h10v10h-10z M760 133h10v10h-10z M492 153h10v10h-10z M591 113h10v10h-10z M746 97h10v10h-10z M732 83h10v10h-10z M538 215h10v10h-10z M733 224h10v10h-10z M696 185h10v10h-10z M647 225h10v10h-10z M584 210h10v10h-10z M711 163h10v10h-10z M711 210h10v10h-10z M783 182h10v10h-10z M561 121h10v10h-10z M623 241h10v10h-10z M571 209h10v10h-10z M725 59h10v10h-10z M508 182h10v10h-10z M694 194h10v10h-10z M571 223h10v10h-10z M666 106h10v10h-10z M791 181h10v10h-10z M541 152h10v10h-10z M555 149h10v10h-10z M457 141h10v10h-10z" fill="var(--color-red, #e93147)"/> <path d="M651 176a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M664 180a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M642 189a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M650 200a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M626 194a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M627 208a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M611 189a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M603 201a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M601 176a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M588 181a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M601 160a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M588 156a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M610 147a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M602 136a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M626 142a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M625 128a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M641 147a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M649 135a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M651 160a4 4 0 1 0 8 0a4 4 0 1 0 -8 0 M664 155a4 4 0 1 0 8 0a4 4 0 1 0 -8 0" fill="var(--color-yellow, #e0ac00)"/> <circle cx="630" cy="168" r="12" fill="var(--color-accent, #7f6df2)"/> <text x="630" y="318" text-anchor="middle" font-size="24">tu esi briesmas</text> </svg>

> bullet hell ir augstas spriedzes žanrs, kur tu izvairies no šāviņiem (Enter the Gungeon). Bullet heaven jeb survivors-like ir pretējais: tu pats veido tūkstošiem šāviņu un tiec vaļā no simtiem pretinieku (Vampire Survivors, Brotato). Abos žanros problēma ir kopīga: veiktspēja.

### Mūsu mērķis

|Kas ir uz ekrāna|Cik|
|---|--:|
|Pretinieki|500+|
|Šāviņi|150+|
|XP kristāli|300+|
|Damage skaitļi|40+|

Un tas viss **60 kadros sekundē**. Tas ir iespējams! [_Brotato_](godotengine.org/showcase/brotato) ir veidots Godot.
### Budžets

Pie 60 kadriem sekundē (FPS) katram kadram ir **16,6 ms**.

Tajā jāietilpst visam: ievadei, pretiniekiem, šāviņiem, fizikai, zīmēšanai.

Katra mikrosekunde, ko patērē viens pretinieks, tiek reizināta ar pretinieku skaitu:

1 µs × 1000 pretinieku = **1 ms**

### Šodien

1. Naivais veids: viens mezgls katram pretiniekam
2. Mērīšana: Monitors, Profiler, savi taimeri
3. Kas patiesībā maksā: mezgla tips un fizika
4. Kešošana (caching)
5. Objektu pūls (object pool)
6. Papildu: kad ar mezgliem nepietiek
7. Uzdevums: slodzes tests

## 1. daļa: Naivais veids

### Pretinieks

```text
Enemy (CharacterBody2D)     ← enemy.gd
├── Sprite2D
└── CollisionShape2D
```

```gdscript
extends CharacterBody2D

@export var speed := 80.0

func _physics_process(_delta: float) -> void:
	var player := get_tree().get_first_node_in_group("player") as Node2D
	var dir := global_position.direction_to(player.global_position)
	velocity = dir * speed
	move_and_slide()
```

### Ko maksā viens pretinieks

- `instantiate()` uzbūvē mezglu koku
- `add_child()` reģistrē to fizikas un zīmēšanas serveros
- viens `_physics_process` izsaukums **katrā kadrā**
- `move_and_slide()` intervē fizikas dzini par notiekošajām sadursmēm
- viens atsevišķs zīmējams elements (canvas item)
- `queue_free()` to visu atkal nojauc

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 800 320"> <g font-size="22"> <rect x="15" y="30" width="250" height="70" rx="10" fill="none" stroke="var(--color-accent, #7f6df2)" stroke-width="3"/> <text x="140" y="72" text-anchor="middle">skripta izsaukums</text> <rect x="275" y="30" width="250" height="70" rx="10" fill="none" stroke="var(--color-yellow, #e0ac00)" stroke-width="3"/> <text x="400" y="72" text-anchor="middle">fizikas ķermenis</text> <rect x="535" y="30" width="250" height="70" rx="10" fill="none" stroke="var(--color-pink, #d53984)" stroke-width="3"/> <text x="660" y="72" text-anchor="middle">zīmējams elements</text> </g> <text x="400" y="175" text-anchor="middle" font-size="40" fill="var(--color-red, #e93147)">× 1000 pretinieku</text> <text x="400" y="245" text-anchor="middle" font-size="30">katrā kadrā</text> <text x="400" y="295" text-anchor="middle" font-size="22" fill="var(--text-muted, #8a8a8a)">plus lēcieni, kad parādās 100 pretinieku vilnis</text> </svg>

### Pirmais mērījums

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 800 300"> <text x="400" y="52" text-anchor="middle" font-size="30">1000 pretinieki dzenas pakaļ spēlētājam</text> <text x="400" y="190" text-anchor="middle" font-size="130" fill="var(--color-red, #e93147)">13,6 ms</text> <text x="400" y="244" text-anchor="middle" font-size="32">no 16,6 ms budžeta</text> <text x="400" y="288" text-anchor="middle" font-size="22" fill="var(--text-muted, #8a8a8a)">un tas vēl bez zīmēšanas, šāviņiem un skaņām</text> </svg>

>Godot 4.7.2, tikai CPU (headless, bez zīmēšanas), ātrs galda dators (i7-14700KF). Pretinieks: CharacterBody2D + Sprite2D + CollisionShape2D + get_first_node_in_group + move_and_slide, mērīts 4 s pēc sākuma, kad visi jau sapulcējušies ap spēlētāju. Atkārtoti mērījumi: 12,9 līdz 13,6 ms. 
>Pulciņā datori ir lēnāki, tāpēc skaitļi var būt lielāki: **svarīgas ir attiecības** .

## 2. daļa: Mērīšana

### Mēri, nemini

> "Šis būs ātrāks" ir apgalvojums. Skaitlis ir pierādījums.

Mēri **pirms** optimizēšanas un **pēc** tās, ar **to pašu** testu.

### Optimizēšanas cikls

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 800 330"> <g font-size="22" text-anchor="middle"> <rect x="20" y="40" width="340" height="80" rx="12" fill="none" stroke="var(--color-accent, #7f6df2)" stroke-width="3"/> <text x="190" y="88" fill="var(--color-accent, #7f6df2)">1. Mēri</text> <rect x="440" y="40" width="340" height="80" rx="12" fill="none" stroke="var(--color-yellow, #e0ac00)" stroke-width="3"/> <text x="610" y="88" fill="var(--color-yellow, #e0ac00)">2. Atrodi problēmu cēloni</text> <rect x="440" y="210" width="340" height="80" rx="12" fill="none" stroke="var(--color-green, #08b94e)" stroke-width="3"/> <text x="610" y="258" fill="var(--color-green, #08b94e)">3. Labo VIENU lietu</text> <rect x="20" y="210" width="340" height="80" rx="12" fill="none" stroke="var(--color-pink, #d53984)" stroke-width="3"/> <text x="190" y="258" fill="var(--color-pink, #d53984)">4. Mēri vēlreiz</text> </g> <g stroke="var(--text-muted, #8a8a8a)" stroke-width="4" fill="none"> <path d="M368 80 L428 80" marker-end="url(#arrow1)"/> <path d="M610 126 L610 198" marker-end="url(#arrow1)"/> <path d="M432 250 L372 250" marker-end="url(#arrow1)"/> <path d="M190 204 L190 132" marker-end="url(#arrow1)"/> </g> <text x="400" y="178" text-anchor="middle" font-size="22" fill="var(--text-muted, #8a8a8a)">viena izmaiņa reizē</text> <defs><marker id="arrow1" markerUnits="userSpaceOnUse" markerWidth="22" markerHeight="22" refX="18" refY="11" orient="auto"><path d="M0 0 L22 11 L0 22 z" fill="var(--text-muted, #8a8a8a)"/></marker></defs> </svg>

>Ja skaitlis nemainījās vai kļuva sliktāks, atcel izmaiņu. Labo vienu lietu, citādi nezināsi, kas palīdzēja.

### Debugger => Monitors

Reāllaika grafiki, kamēr spēle darbojas:

- **Time**: FPS, Process, Physics Process
- **Object**: Mezgli
- **Raster**: Visi zīmēšanas izsaukumi
- **Physics 2D**: Sadursmju pāri

>Process rāda tikai `_process` koda laiku, nevis visu kadru. Fiziku un `_physics_process` rāda Physics Process.

### Debugger => Profiler

- Palaid spēli, spied **Start**, spēlē, tad **Stop**
- Rāda, cik ms aizņēma katra **funkcija**, katrā kadrā
- **Self** = tikai pašas funkcijas laiks, **Inclusive** = kopā ar tās izsauktajām funkcijām
- Uzklikšķini uz lēciena grafikā: redzi, kas notika tajā kadrā
- **Visual Profiler**: tikai zīmēšanas laiks (CPU un GPU), bez skriptiem un fizikas procesiem

> Profileris palēnina spēli, tāpēc tas pēc noklusējuma nav ieslēgts. Ja kadrs ir lēns, bet skripti un fizika ir ātri, vaina ir zīmēšanā: tad skaties Visual Profiler.

### Pielāgots grafiks _(custom monitor)_

```gdscript
extends Label

func _ready() -> void:
	Performance.add_custom_monitor("Swarm/enemies", _count_enemies)

func _count_enemies() -> int:
	return get_tree().get_node_count_in_group("enemy")
```

Parādās sadaļā **Debugger => Monitors** kā savs grafiks, kategorijā _Swarm_.

### Debug panelis spēlē

```gdscript
func _process(_delta: float) -> void:
	var idle := Performance.get_monitor(Performance.TIME_PROCESS)
	var phys := Performance.get_monitor(Performance.TIME_PHYSICS_PROCESS)
	text = "FPS: %d\n" % Engine.get_frames_per_second()
	text += "_process: %.1f ms\n" % (idle * 1000.0)
	text += "fizika: %.1f ms\n" % (phys * 1000.0)
	text += "pretinieki: %d" % _count_enemies()
```

**Process** ir tikai `_process`. `_physics_process` un fizika ir **Physics Process**.

>Ja visa slodze ir `_physics_process`, `TIME_PROCESS` rādīs gandrīz 0 ms un var šķist, ka viss kārtībā. Rādi abus. Šie monitori atjaunojas ne biežāk kā reizi sekundē, bet Profiler rāda katru kadru. Monitori ir sekundēs, tāpēc reizina ar 1000.

### Sava koda laika mērīšana

```gdscript
var t0 := Time.get_ticks_usec()
for i in 1000:
	_update_enemies()
var us := (Time.get_ticks_usec() - t0) / 1000.0
print("vidēji %.1f µs uz izsaukumu" % us)
```

- Mēri daudz un ņem **vidējo**
- Viens izsaukums nav pietiekams, mērījums var **svārstīties**

### Mēri godīgi

- Skaties uz **ms kadrā** un **sliktāko kadru**: vidējie FPS slēpj lēcienus (lag spikes)
- Testējot izslēdz **V-Sync**
- Editors un Debugger palēnina spēli: pārbaudi **gala versijā**
- Katru reizi **tas pats tests**: tas pats raksts, tā pati sēkla (seed)
- Testē uz **vājākā pieejamā datora**.

>Izlaides versija = Project => Export, noņem ķeksi Export With Debug.

## 3. daļa: Kas patiesībā maksā?

### Cik daudz prasi dzinim?

1. `CharacterBody2D` + `move_and_slide()`: dzinis dara visu
2. `Area2D` + `position +=`: dzinis atrod pārklāšanos
3. `Node2D` + matemātika: sadursmes pārbaudi pats
4. Masīvi: mezglu vispār nav

Kārtots pēc cenas. 4 - **vislētāk**, bet tu raksti vairāk pats.

### Mani mērījumi

(ar 1000 pretiniekiem)

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 900 380"> <text x="416" y="50" text-anchor="end" font-size="19">CharacterBody2D + move_and_slide()</text> <rect x="430" y="28" width="353.6" height="30" rx="3" fill="var(--color-red, #e93147)"/> <text x="771.6" y="50" text-anchor="end" font-size="20" fill="var(--background-primary, #1e1e1e)">13,6 ms</text> <text x="416" y="100" text-anchor="end" font-size="19">CharacterBody2D, tikai position +=</text> <rect x="430" y="78" width="85.8" height="30" rx="3" fill="var(--color-yellow, #e0ac00)"/> <text x="525.8" y="100" font-size="20" fill="var(--color-yellow, #e0ac00)">3,3 ms</text> <text x="416" y="150" text-anchor="end" font-size="19">Area2D, visi vienā punktā</text> <rect x="430" y="128" width="91.0" height="30" rx="3" fill="var(--color-yellow, #e0ac00)"/> <text x="531.0" y="150" font-size="20" fill="var(--color-yellow, #e0ac00)">3,5 ms</text> <text x="416" y="200" text-anchor="end" font-size="19">Area2D, izkaisīti</text> <rect x="430" y="178" width="18.2" height="30" rx="3" fill="var(--color-green, #08b94e)"/> <text x="458.2" y="200" font-size="20" fill="var(--color-green, #08b94e)">0,7 ms</text> <text x="416" y="250" text-anchor="end" font-size="19">Node2D</text> <rect x="430" y="228" width="5.5" height="30" rx="3" fill="var(--color-green, #08b94e)"/> <text x="445.5" y="250" font-size="20" fill="var(--color-green, #08b94e)">0,2 ms</text> <text x="416" y="300" text-anchor="end" font-size="19">Masīvi, bez mezgliem</text> <rect x="430" y="278" width="2.5" height="30" rx="3" fill="var(--color-accent, #7f6df2)"/> <text x="442.5" y="300" font-size="20" fill="var(--color-accent, #7f6df2)">0,03 ms</text> <line x1="861.6" y1="12" x2="861.6" y2="320" stroke="var(--color-red, #e93147)" stroke-width="3" stroke-dasharray="9 7"/> <text x="875.6" y="366" text-anchor="end" font-size="20" fill="var(--color-red, #e93147)">budžets 16,6 ms</text> </svg>

>Node2D un masīvi nav lēti tā pat vien - tie neko nedara tavā vietā, tāpēc trāpījumus jāpārbauda pašam. Area2D skaitlis ir bez trāpījumu signāliem, īstā spēlē tas būs nedaudz lielāks.

### Kaudze ir dārga

Pretinieki dzenas pakaļ vienam punktam un **sakrājas kaudzē**.

|Pretinieki|visi vienā punktā|katram sava nobīde|
|---|--:|--:|
|1000|3,5 ms|0,7 ms|
|2000|14,7 ms|1,7 ms|
|5000|104 ms|6,9 ms|

Pārklājoši `Area2D` mezgli maksā dārgi.

### Izkaisi pretiniekus

```gdscript
var offset := Vector2.ZERO

func _ready() -> void:
	var dir := Vector2.from_angle(randf() * TAU)
	offset = dir * randf_range(40.0, 400.0)

func _physics_process(delta: float) -> void:
	var target := Game.player_pos + offset
	position += position.direction_to(target) * speed * delta
```

Katrs pretinieks dzenas pakaļ **savam** punktam ap spēlētāju.

>Game ir Autoload ar spēlētāja pozīciju (skat. kešošanu). Nobīde maksā vienu Vector2 uz pretinieku un izskatās labāk: pretinieki ielenc spēlētāju, nevis saplūst vienā punktā. Tas pats attiecas uz sadursmēm ar pārklājošām Area2D: tās maksā, jo pārklājas.

### Slāņi un maskas

Noklusēti viss ir 1. slānī un redz 1. slāni, tāpēc **pretinieki veido sadursmes cits ar citu**.

|            | Layer (kas es esmu) | Mask (ko es redzu) |
| ---------- | :-----------------: | :----------------: |
| Spēlētājs  |          1          |         2          |
| Pretinieks |          2          |         1          |
| Šāviņš     |          3          |         2          |

300 pretinieki ar `move_and_slide()`: **3,5 => 1,0 ms**

**Sāc ar `Area2D`.** Optimizē tālāk tikai tad, ja to prasa mērījumi.

>ar 1000 pretiniekiem un move_and_slide() ieguvums ir mazāks (13,6 => 11,8 ms): kaudzē pats move_and_slide() jau ir dārgs.

## 4. daļa: Kešošana (caching)

### Kas ir kešošana?

Saglabā rezultātu, lai to **nerēķinātu vēlreiz**.

Spēlētāja pozīcija: viens ieraksts kadrā, nevis 1000 meklēšanas.

**Kešs ir kopija. Kopija var novecot.**

### Vienkāršie kešojumi

```gdscript
@onready var sprite: Sprite2D = $Sprite2D
const PROJECTILE := preload("res://projectile.tscn")
```

**Un viena kopīga vērtība visiem pretiniekiem:**

```gdscript
# game.gd (Autoload)
extends Node

var player_pos := Vector2.ZERO
```

Spēlētājs to raksta, visi pretinieki to **lasa**.

### Cik tas dod?

Cik ms ietaupa 1000 izsaukumi kadrā:

|Kešojums|Ietaupa|
|---|--:|
|`$Sprite2D` => `@onready`|~0,03 ms|
|grupas uzmeklēšana => kešs|~0,08 ms|

Dari to, jo kods kļūst tīrāks. Bet **negaidi brīnumus**.

> Tas ir tipisks "kešošanas" mīts. Profileris to neuzrādīs kā problēmu. Vienīgais kešojums, kas patiešām maksā, ir dārga rezultāta kešošana (nākamais slaids). Praktisks noteikums: neliec `load()`, `get_node()` vai grupu uzmeklēšanu ciklā, izvelc to ārpus cikla (Godot forumā kāds ielādēja 8 ainas 4000 reižu ciklā).

### Kešo atbildi, nevis jautājumu

200 šāviņi meklē tuvāko no 500 pretiniekiem:

|Variants|ms kadrā|
|---|--:|
|Katrā kadrā: `get_nodes_in_group()` + cikls|8,8|
|Saraksts kešots, cikls tomēr katrā kadrā|6,1|
|Kešots **mērķis**, pārmeklē ik pēc ~0,25 s|**0,6**|

**15× ātrāk.** Dārgais ir pats meklējums (šāviņi × pretinieki), nevis uzmeklēšana.

### Kešots mērķis

```gdscript
var target: Node2D
var _rescan_in := 0.0

func _physics_process(delta: float) -> void:
	_rescan_in -= delta
	if _rescan_in <= 0.0 or not is_instance_valid(target):
		target = _nearest_enemy()
		_rescan_in = randf_range(0.2, 0.3)
	if target:
		var dir := position.direction_to(target.position)
		position += dir * speed * delta
```

Nejaušs intervāls, lai **ne visi** šāviņi meklē vienā kadrā.

### Kešs noveco

Katram kešam jāatbild: **kad tas kļūst nederīgs?**

- mērķis nomira => `is_instance_valid(target)`
- rādītājs (stat) mainījās => izmet kešu (_dirty flag_)

```gdscript
var _damage_cache := -1.0

func damage() -> float:
	if _damage_cache < 0.0:
		_damage_cache = base_damage * (1.0 + might_bonus)       # atjauno
	return _damage_cache

func add_might(amount: float) -> void:
	might_bonus += amount
	_damage_cache = -1.0       # kešs novecojis
```

### Kešot vai nē?

|Kešo, ja…|Nekešo, ja…|
|---|---|
|to pašu rēķina **daudz** reižu|vērtība mainās katru kadru|
|rēķins ir **dārgs** (cikls pār visiem pretiniekiem)|profileris to neuzrāda kā problēmu|
|zini, **kad** kešs noveco|nezini, kad kešs noveco (kļūdas!)|

## 5. daļa: Objektu pūls (object pool)

### Kas ir objektu pūls?

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 800 300"> <text x="400" y="290" text-anchor="middle" font-size="24">Izveido iepriekš, izmanto atkārtoti.</text> <g font-size="26"> <rect x="40" y="70" width="230" height="160" rx="12" fill="none" stroke="var(--text-muted, #8a8a8a)" stroke-width="3"/> <text x="155" y="55" text-anchor="middle" fill="var(--text-muted, #8a8a8a)">pūls (neaktīvie)</text> <circle cx="100" cy="125" r="18" fill="var(--text-muted, #8a8a8a)"/> <circle cx="155" cy="125" r="18" fill="var(--text-muted, #8a8a8a)"/> <circle cx="210" cy="125" r="18" fill="var(--text-muted, #8a8a8a)"/> <circle cx="127" cy="180" r="18" fill="var(--text-muted, #8a8a8a)"/> <circle cx="182" cy="180" r="18" fill="var(--text-muted, #8a8a8a)"/> <rect x="530" y="70" width="230" height="160" rx="12" fill="none" stroke="var(--color-green, #08b94e)" stroke-width="3"/> <text x="645" y="55" text-anchor="middle" fill="var(--color-green, #08b94e)">spēlē</text> <circle cx="590" cy="125" r="18" fill="var(--color-green, #08b94e)"/> <circle cx="700" cy="160" r="18" fill="var(--color-green, #08b94e)"/> <circle cx="630" cy="195" r="18" fill="var(--color-green, #08b94e)"/> <path d="M285 120 L515 120" stroke="var(--color-accent, #7f6df2)" stroke-width="4" marker-end="url(#arrow2)"/> <text x="400" y="105" text-anchor="middle" fill="var(--color-accent, #7f6df2)">take()</text> <path d="M515 190 L285 190" stroke="var(--color-yellow, #e0ac00)" stroke-width="4" marker-end="url(#arrow3)"/> <text x="400" y="230" text-anchor="middle" fill="var(--color-yellow, #e0ac00)">give_back()</text> </g> <defs> <marker id="arrow2" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--color-accent, #7f6df2)"/></marker> <marker id="arrow3" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--color-yellow, #e0ac00)"/></marker> </defs> </svg>

### Kāpēc citi dzinēji to lieto

Unity (C#), Java, JavaScript: valodas ar **atkritumu savācēju** (garbage collector).

- Nevajadzīgie objekti krājas atmiņā
- Atkritumu savācējs tos satīra, _kad pats izlemj_
- Šī tīrīšana var uz brīdi apturēt spēli => redzama raustīšanās

Pūls: nekad neradīt atkritumus = nav negaidītu paužu.

### Kāpēc Godot to reti vajag

- GDScript **nav atkritumu savācēja**, tātad nav arī tādu paužu
- `queue_free()` ir **paredzams**: atbrīvo kadra beigās
- Nelielai ainai `instantiate()` un `queue_free()` ir ļoti ātrs
- Godot dokumentācija min pūlu kā ierastu risinājumu **C#**, kur atkritumu savācējs _ir_

>Godot dokumentācija, CPU optimization: "A common approach to workaround issues with garbage collection is to use object pooling". Catlike Coding (Many Clocks): nelielām mezglu hierarhijām instantiate un free ir ļoti ātri, pūls varētu būt noderīgs lielām hierarhijām; mezglu slēpšana vai izņemšana no koka dažreiz palīdz, bet tas jāpārbauda katrā gadījumā.

### Vai pūls palīdz? Izmērīts

20 šāviņi katrā kadrā, vienā kadrā vēl +500. Viegls = 3 mezgli, smags = 8 (daļiņas, taimeris, skaņa).

|                         | vidējais kadrs | lēciens |
| ----------------------- | -------------: | ------: |
| Viegls, `instantiate()` |         1,1 ms |  7,3 ms |
| Viegls, pūls            |         0,9 ms |  4,4 ms |
| Smags, `instantiate()`  |         2,3 ms | 14,8 ms |
| Smags, pūls             |         1,3 ms |  6,4 ms |

**Jo smagāka aina, jo vairāk pūls palīdz.** Pūls novērš **lēcienus**, nevis izmaksas katrā kadrā.

### Pūls: izveide

```gdscript
class_name Pool
extends Node

@export var scene: PackedScene
@export var prewarm := 200

var _free: Array[Node2D] = []

func _ready() -> void:
	for i in prewarm:
		_free.append(_make())
```

Objekti tiek izveidoti **iepriekš** (_prewarm_).

### Pūls: _make()

```gdscript
func _make() -> Node2D:
	var n := scene.instantiate() as Node2D
	n.process_mode = Node.PROCESS_MODE_DISABLED
	n.hide()
	n.connect("finished", give_back.bind(n))
	add_child(n)
	return n
```

Jauns objekts gaida **izslēgts un paslēpts**. Kad tas paziņo `finished`, pūls to ņem atpakaļ.

### Pūls: take() un give_back()

```gdscript
func take() -> Node2D:
	var n: Node2D = _free.pop_back() if not _free.is_empty() else _make()
	n.process_mode = Node.PROCESS_MODE_INHERIT
	n.show()
	return n

func give_back(n: Node2D) -> void:
	if n.process_mode == Node.PROCESS_MODE_DISABLED:
		return                                # jau ir pūlā
	n.process_mode = Node.PROCESS_MODE_DISABLED
	n.hide()
	_free.append(n)
```

`take()` ieslēdz un parāda. `give_back()` izslēdz, paslēpj un noliek atpakaļ.

### Šāviņš, kas der pūlam

```gdscript
class_name Projectile
extends Area2D

signal finished

var velocity := Vector2.ZERO
var _age := 0.0

func launch(from: Vector2, v: Vector2) -> void:
	position = from
	velocity = v
	_age = 0.0
```

`launch()` aizstāj `_ready()`: pēc `take()` **`_ready()` neizpildās**.

### Šāviņš: dzīves beigas

```gdscript
func _physics_process(delta: float) -> void:
	position += velocity * delta
	_age += delta
	if _age > 1.5:
		finished.emit()
```

Šāviņš pats sevi neiznīcina, tas tikai **paziņo** `finished`.

Bez pūla to noķer `queue_free()`, ar pūlu: `give_back()`.

### Pūla lietošana

```gdscript
# bez pūla
func shoot_naive(dir: Vector2) -> void:
	var p := PROJECTILE.instantiate() as Projectile
	p.finished.connect(p.queue_free)
	get_parent().add_child(p)
	p.launch(global_position, dir * 400.0)

# ar pūlu (projectiles ir Pool mezgls ar scene = projectile.tscn)
func shoot(dir: Vector2) -> void:
	var p := projectiles.take() as Projectile
	p.launch(global_position, dir * 400.0)
```

Tas pats šāviņš: atšķirība ir tikai tajā, **kas** to izsniedz.

### Pūla lamatas: stāvoklis

- Pūla objekts **nekad nav jauns**: visu atiestati ar `launch()` (ātrums, vecums, dzīvības, krāsa…)
- Aizmirsts stāvoklis: pirmajā reizē darbojas, piecdesmitajā sabojājas
- Divreiz atdots objekts nonāk pūlā divreiz, tāpēc `give_back()` to pārbauda
- Pūls tukšs? Izveido jaunu, **neatgriez `null`**
- **Sagatavo iepriekš** (_prewarm_), citādi pirmais vilnis raustās

### Pūla lamatas: fizika

- `process_mode = DISABLED` izņem `Area2D` no fizikas
- Fizikas signālā to **nedrīkst** darīt uzreiz: Godot izdrukā kļūdu
- Izmanto `call_deferred`:

```gdscript
func _on_area_entered(_other: Area2D) -> void:
	finished.emit.call_deferred()
```

>Kļūdas teksts: "Disabling a CollisionObject node during a physics callback is not allowed and will cause undesired behavior. Disable with `call_deferred()` instead." Testā pēc tiešas izsaukšanas šāviņš, ko pēc tam izmantoja atkārtoti, vairs nesaņēma `area_entered`. Ar call_deferred viss strādāja 4 lietošanas ciklos pēc kārtas. `CollisionObject2D.disable_mode` pēc noklusējuma izņem objektu no fizikas, kad `process_mode` ir DISABLED.

### Ko likt pūlā?

|✅ Liec pūlā|❌ Neliec pūlā|
|---|---|
|šāviņi|spēlētājs|
|XP kristāli|bosi|
|damage skaitļi|izvēlnes un ekrāni|
|trāpījumu efekti|kas rodas reti|
|skaņu atskaņotāji|kas nav izmērīts|
|pretinieki, kas bieži mirst||

**Liec pūlā to, kas bieži dzimst un mirst.**

> "Pāragra optimizēšana ir visu ļaunumu sakne." Donalds Knuts

Pirmais solis ir **mērījums**, nevis pūls.

## 6. daļa: Papildu: ja ar mezgliem nepietiek

### Pretinieki bez mezgliem

Pretinieks ir tikai **pozīcija, dzīvības un ātrums**.

Viens mezgls pārvalda **visus**: viens cikls, viens zīmēšanas izsaukums.

|1000 pretinieku|ms kadrā|
|---|--:|
|`Node2D`|0,21|
|Masīvi|0,03|

Pie 5000: `Node2D` 1,1 ms, masīvi 0,15 ms.

### Pūls ir tikai skaitītājs

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 800 360"> <g font-size="24" text-anchor="middle"> <g stroke-width="3" fill="none"> <rect x="60" y="80" width="100" height="70" stroke="var(--color-green, #08b94e)"/> <rect x="160" y="80" width="100" height="70" stroke="var(--color-red, #e93147)"/> <rect x="260" y="80" width="100" height="70" stroke="var(--color-green, #08b94e)"/> <rect x="360" y="80" width="100" height="70" stroke="var(--color-green, #08b94e)"/> <rect x="460" y="80" width="100" height="70" stroke="var(--color-accent, #7f6df2)"/> <rect x="560" y="80" width="100" height="70" stroke="var(--text-muted, #8a8a8a)"/> <rect x="660" y="80" width="100" height="70" stroke="var(--text-muted, #8a8a8a)"/> </g> <text x="110" y="125">A</text><text x="210" y="125" fill="var(--color-red, #e93147)">B</text><path d="M175 95 L245 135 M245 95 L175 135" stroke="var(--color-red, #e93147)" stroke-width="3"/><text x="310" y="125">C</text> <text x="410" y="125">D</text><text x="510" y="125" fill="var(--color-accent, #7f6df2)">E</text> <text x="610" y="125" fill="var(--text-muted, #8a8a8a)">·</text><text x="710" y="125" fill="var(--text-muted, #8a8a8a)">·</text> <path d="M510 160 Q360 250 215 160" fill="none" stroke="var(--color-accent, #7f6df2)" stroke-width="3" marker-end="url(#arrow4)"/> <text x="400" y="265" fill="var(--color-accent, #7f6df2)">iznīcina B: E pārkopē tās vietā, count -= 1</text> <text x="400" y="330" fill="var(--color-green, #08b94e)">radīšana: raksta indeksā count, count += 1</text> <text x="310" y="55">dzīvie: 0 … count-1</text> <text x="660" y="55" fill="var(--text-muted, #8a8a8a)">brīvās vietas</text> </g> <defs><marker id="arrow4" markerWidth="10" markerHeight="10" refX="8" refY="5" orient="auto"><path d="M0 0 L10 5 L0 10 z" fill="var(--color-accent, #7f6df2)"/></marker></defs> </svg>

### Iznīcināšana un viens cikls

```gdscript
func kill(i: int) -> void:
	count -= 1
	pos[i] = pos[count]
	hp[i] = hp[count]       # …katram masīvam!

func _physics_process(delta: float) -> void:
	for i in count:
		var dir := pos[i].direction_to(Game.player_pos)
		pos[i] += dir * speed * delta
```

Spēles laikā atmiņa netiek ne piešķirta, ne atbrīvota. Pretinieka indekss **mainās**, kad citi mirst.

> Masīvi jāizveido ar resize(MAX) pirms lietošanas. Radīšana: pos[count] = p; hp[count] = health; count += 1. Katrs jauns parametrs jāpievieno kill(), citādi pretinieki samainās rādītājiem. Ciklā neraidi signālus: ieraksti, raidi pēc cikla.

### Telpiskais režģis (spatial grid)

<svg xmlns="http://www.w3.org/2000/svg" width="100%" fill="var(--text-normal)" viewBox="0 0 748 372"> <rect x="266" y="20" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="266" y="92" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="266" y="164" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="338" y="20" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="338" y="92" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="338" y="164" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="410" y="20" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="410" y="92" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <rect x="410" y="164" width="72" height="72" fill="var(--color-accent, #7f6df2)" fill-opacity="0.22"/> <line x1="50" y1="20" x2="50" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="122" y1="20" x2="122" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="194" y1="20" x2="194" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="266" y1="20" x2="266" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="338" y1="20" x2="338" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="410" y1="20" x2="410" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="482" y1="20" x2="482" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="554" y1="20" x2="554" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="626" y1="20" x2="626" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="698" y1="20" x2="698" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="50" y1="20" x2="698" y2="20" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="50" y1="92" x2="698" y2="92" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="50" y1="164" x2="698" y2="164" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="50" y1="236" x2="698" y2="236" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <line x1="50" y1="308" x2="698" y2="308" stroke="var(--text-muted, #8a8a8a)" stroke-width="1.5"/> <circle cx="344" cy="180" r="6" fill="var(--color-red, #e93147)"/> <circle cx="642" cy="155" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="379" cy="188" r="6" fill="var(--color-red, #e93147)"/> <circle cx="175" cy="167" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="456" cy="244" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="117" cy="111" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="115" cy="248" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="496" cy="39" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="679" cy="290" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="471" cy="195" r="6" fill="var(--color-red, #e93147)"/> <circle cx="158" cy="32" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="392" cy="44" r="6" fill="var(--color-red, #e93147)"/> <circle cx="178" cy="94" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="77" cy="154" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="336" cy="257" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="386" cy="202" r="6" fill="var(--color-red, #e93147)"/> <circle cx="374" cy="208" r="6" fill="var(--color-red, #e93147)"/> <circle cx="347" cy="104" r="6" fill="var(--color-red, #e93147)"/> <circle cx="689" cy="299" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="589" cy="221" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="257" cy="90" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="241" cy="47" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="542" cy="137" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="593" cy="133" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="663" cy="258" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="58" cy="85" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="633" cy="156" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="678" cy="136" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="104" cy="199" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="550" cy="101" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="113" cy="118" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="667" cy="234" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="133" cy="95" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="122" cy="44" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="562" cy="76" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="411" cy="150" r="6" fill="var(--color-red, #e93147)"/> <circle cx="179" cy="227" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="141" cy="203" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="132" cy="142" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="193" cy="101" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="672" cy="247" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="250" cy="269" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="191" cy="135" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="598" cy="203" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="121" cy="297" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="193" cy="98" r="6" fill="var(--text-muted, #8a8a8a)"/> <circle cx="374" cy="128" r="9" fill="var(--color-yellow, #e0ac00)"/> <text x="374" y="352" text-anchor="middle" font-size="24">šāviņš pārbauda tikai savu šūnu un kaimiņus</text> </svg>

>Bez mezgliem nav Area2D, tāpēc sadursmes jāpārbauda pašam. Režģis sadala pretiniekus pa šūnām: šāviņš pārbauda tikai savu šūnu un kaimiņus, nevis visus 1000. Tas pats režģis der arī "tuvākā pretinieka" meklēšanai.

### Zīmēšana: MultiMesh

- Visi spraiti **vienā tekstūru atlantā**
- Viens `MultiMeshInstance2D` zīmē **visus** pretiniekus vienā zīmēšanas izsaukumā
- Katrā kadrā aizpilda vienu `PackedFloat32Array` (pozīcija, pagrieziens, kadrs)

Šī pakāpe ir **dārga izstrādei**: nav Inspektora, grūtāk atkļūdot.

Dari šo tikai tad, ja to prasa **mērījumi**.

> `Multimesh.buffer` atgriež KOPIJU. Glabā savu masīvu un sūti to caur `RenderingServer.multimesh_set_buffer()`.
## 7. Uzdevums

### Slodzes tests

1. Aina ar spēlētāju (WASD) un pretiniekiem, kas dzenas pakaļ
2. **↑ / ↓** pievieno vai noņem 100 pretinieku
3. Debug panelis: FPS, `_process`, fizika, pretinieku skaits
4. Atrodi skaitli, pie kura kadrs pārsniedz **16,6 ms**

### Uzlabo

5. Nomaini uz `Area2D` + `position +=` un slāņiem
6. Pievieno nobīdi (offset): nav kaudzes
7. Šāviņi: `instantiate()` pret `Pool`, mēri **lēcienu**
8. Šāviņi: kešots mērķis pret meklēšanu katrā kadrā

Katrā solī mēri vēlreiz.

### Mērījumu tabula

|Variants|100|300|500|1000|
|---|:-:|:-:|:-:|:-:|
|`CharacterBody2D` + `move_and_slide()`|||||
|`Area2D` + `position +=`|||||
|`Area2D` + nobīde|||||

Ieraksti to failā `RESULTS.md` savā zarā un nosūti: `git push`.

## Kopsavilkums

- **Mēri** pirms labo: Monitors, Profiler, savi taimeri
- Lielākais ieguvums: **kādu mezglu** izvēlies un cik fizikas prasi
- **Kaudze** ir dārga: izkaisi pretiniekus
- Kešo **dārgu rezultātu** (mērķi), ne tikai uzmeklēšanu
- Objektu pūls novērš **lēcienus**; jo smagāka aina, jo vairāk palīdz
- **Vispirms izmēri**, tad optimizē

## Kas tālāk?

1. ✅ Veiktspēja (šodien)
2. Spēlētājs un rādītāji (stats)
3. Pretinieki un viļņi
4. Spējas (abilities), 1. daļa
5. Spējas, 2. daļa
6. Pieredze un līmeņa kāpums
7. Varoņi
8. Sulīgums: skaņas, efekti, skaitļi
9. Spēles cikls un saglabāšana
10. Slīpēšana un demonstrācija

## Avoti

- Godot dokumentācija: _Debugger panel_, _The Profiler_, _Custom performance monitors_
- Godot dokumentācija: _Performance_ (klase), _CollisionObject2D_ (`disable_mode`)
- Godot dokumentācija: _CPU optimization_ (C# un atkritumu savākšana, SceneTree, fizika)
- Catlike Coding: _Many Clocks_ (Introduction to Godot 4), jautājums par objektu pūlu
- YouTube: _Object Pooling In Godot: Worth It?_
- Godot forums: _Performance drops when instantiating thousands of objects_
- Godot showcase: _Brotato_