# Who Is Breathing? · مَن يتنفّس؟

**Red Sea, 183 metres down** · Arabic survival horror by Jana Mufti  
`Three.js` `WebGL 2` `JavaScript` · Browser prototype 0.2

[![The predator approaches Layan in the sunken station](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/pursuit.jpg)](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/)

**[Watch gameplay · 23 seconds](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/)** &nbsp; / &nbsp; [استكشفي الغوصات بالعربي](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/?lang=ar) &nbsp; / &nbsp; [Direct MP4](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/media/preview.mp4)

Eight years after her sister vanished on a dive, Layan finds her helmet. It’s empty. Each time Layan exhales, a second breath clouds the glass from inside.

## What the sonar costs

A pulse lights up a recording behind the wreck. The creature heads for the point where you sent it. How far can you swim before it gets there?

![The predator heads toward the pulse origin while Layan can swim toward cover.](docs/sonar.svg)

Cut the torch, hold your breath and move behind the wreckage. A harpoon hit interrupts the charge. Watch the jaws as the creature backs away. They stay pointed at you until it turns into the dark.

## Six dives in the Red Sea

Light filters between the whale’s ribs at 307 metres. At 362 metres emergency lamps mark the edge of the pump gallery. Select a frame to inspect it at full size.

| 183 m · The empty helmet | 241 m · The wreck of Nour |
| --- | --- |
| [![Opening dive at the station](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/station.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/station.jpg) | [![Ship and crane in the current](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/wreck.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/wreck.jpg) |
| **307 m · The whale’s ribs** | **362 m · The lung room** |
| [![Light filtering through the ribs](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/ribs.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/ribs.jpg) | [![Warning lights in the pump gallery](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/lung.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/lung.jpg) |
| **419 m · Nursery of voices** | **501 m · One last breath** |
| [![Bioluminescence around voice sacs](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/voices.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/voices.jpg) | [![Final dive at 501 metres](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/throat.jpg)](https://raw.githubusercontent.com/jana12334d/jana123345d.github.io/main/projects/who-is-breathing/media/throat.jpg) |

## Inside the prototype

| System | Design |
| --- | --- |
| Visibility | The creature tracks light and sonar. The moving lure and articulated jaws help the player judge its position at close range. A gauge on the harpoon shows the air supply. |
| Rendering | High detail adds light shafts, moving caustics, shadows and depth effects. A lighter setting skips the extra processing. |
| Progression | Play as Layan, Nader and Hala. Each dive has nine main objectives and an optional recording. Evidence and choices shape four endings. |

<details>
<summary><b>Testing the hunt</b></summary>

Automated runs cover routes, interactions and ending logic on two difficulty settings. Human playtesting for difficulty and dive duration is pending.

A useful manual check is to send a pulse from the same spot twice with the torch off. Stay still on the first run and swim behind cover on the second. Compare where the predator investigates and when it first sees the diver.

</details>

<div dir="rtl" lang="ar">

## مَن يتنفّس؟

بعد ثماني سنين من اختفاء هالة، تلقى ليان خوذتها في قاع البحر الأحمر. الخوذة فاضية، بس زجاجها يتغبّش من جوّا. كل مرة تشغّلين السونار تدلّين المخلوق على مكانك. هل تلحقين تغيّرين مسارك قبل ما يوصلك؟

ست غوصات وثلاث شخصيات وأربع نهايات. النسخة قيد التطوير. المقطع فيه مطاردة وأصوات مفاجئة وومضة عند إطلاق الحربة.

[شاهدي المقطع واستكشفي الغوصات الست](https://jana12334d.github.io/jana123345d.github.io/projects/who-is-breathing/?lang=ar)

</div>

---

**Capture notes** · Scripted in-game encounters with sound effects synchronized in post. Contains sudden sounds and a flash. All stills come from the game. Source files, production assets and playable builds remain private.

[More projects by Jana Mufti](https://github.com/jana12334d) · [Before the Third Bell](https://github.com/jana12334d/before-the-third-bell-showcase)
