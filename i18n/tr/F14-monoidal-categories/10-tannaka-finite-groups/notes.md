---
title: Notlar
source: content/F14-monoidal-categories/10-tannaka-finite-groups/notes.md
source_hash: "c10db7b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Tannaka 1939'da, değişmeli olması gerekmeyen gruplar için bir dualite teoremi ispatladı [@tannaka1939]. [@etingof2015] kaynağına göre Cartier ve Grothendieck'in okulu bu dualiteyi sonradan cebirsel gruplara uyarladı ve bu, Tannaka kategorilerine götürdü. [@cartier1962] makalesinde, bir cisim üzerindeki değişmeli afin grup şemaları ile değişmeli formel gruplar arasında bir dualite vardır. Simetrik kategoriler üzerindeki lif funktörleri [@delignemilne1982] içindeki Kısım 3'ün konusudur. 1990'dan önce, rijit simetrik bir kategoriden uzaylara giden iki yandan tam, sadık, simetrik monoidal bir funktörün değişmeli bir Hopf cebiri verdiği biliniyordu. Ulbrich 1990'da, simetri olmadan da yine bir Hopf cebiri bulunduğunu gösterdi [@ulbrich1990]. @thm:tnfg-cocommutative, Cartier, Gabriel ve Kostant'ın bir teoreminin bir durumudur; [@etingof2015] bu teoremi Kısım 5.10'da ispatlar.

## Buradan nereye

Bölüm 11, $K^G$ cebirinin yerine değişmeli Hopf cebirlerini alır ve afin grup şemalarını elde eder. Onun son kısmı ve Bölüm 12, simetrik bir kategorinin ne zaman uzaylara ya da süper vektör uzaylarına giden bir lif funktörü olduğunu sorar.

## Mathlib

Mathlib'de [@mathlib2026] @thm:tnfg-tannaka, sonlu bir grup ve bir tamlık bölgesi için `RepresentationTheory/Tannaka.lean` içinde vardır. Oradaki ispat, $G$ üzerindeki fonksiyonları, @sec:tnfg-theorem kısmındaki ikinci ispatta kullanılan grup etkisiyle birlikte kullanır. Orada @thm:tnfg-recognition, @thm:tnfg-cocommutative ya da @prop:tnfg-twisted için hiçbir biçim bulamadık.

## Başka kitaplar

[@joyalstreet1991b] kompakt gruplarla başlar, Hopf cebirleri ve örgülü kategorilerle sürer. [@etingof2015] geri kurmayı Kısım 5.1 ile 5.4 arasında, önce sonlu boyutta ele alır.
