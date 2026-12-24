---
title: Notlar
source: content/G17-geometric-group-theory/04-hyperbolic-groups/notes.md
source_hash: "eb4d0ef8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Dehn kelime problemini 1911'de ortaya koydu ve onu kapalı yüzeylerin temel grupları için hiperbolik geometriyle çözdü [@dehn1911]. 1912'de kelimelerle çalışan daha basit bir çözüm verdi: bu bölümün algoritması [@dehn1912]. 1924'te Morse, cinsi $1$'den büyük olan kapalı yüzeylerdeki jeodezikleri inceledi [@morse1924] ve @thm:hypg-morse onun adını taşır. 1984'te Cannon, hiperbolik uzayın kompakt bölümlü ayrık hareket gruplarının sonlu sayıda koni tipi olduğunu, dolayısıyla büyüme serilerinin rasyonel olduğunu gösterdi [@cannon1984].

Gromov hiperbolik grupları 1987'de tanımladı ve teorilerini geliştirdi [@gromov1987]. Bern'deki bir seminerin notları tam ispatlar verir [@ghysdelaharpe1990]. Papasoglu 1995'te, $n^2$'nin altındaki bir Dehn fonksiyonunun en çok doğrusal olduğunu ispatladı [@papasoglu1995]. Ollivier rastgele grupların teorisini anlatır [@ollivier2005].

## Buradan nereye

Bölüm 5 bir grubun uçlarını sayar; bu, grubun sonsuzdaki şeklinin daha kaba bir resmidir. Bölüm 9'da, düz düzlemlere izin verilen, pozitif olmayan eğrilikli uzaylar vardır. Bölüm 10'da, üzerinde bir dönüşüm sınıfları grubunun etki ettiği bir uzay hiperboliktir. A25 küçük sadeleşme, sınır ve küp kompleksleri ile devam eder. G2'de hiperbolik düzlemin izometrileri vardır.

## Başka kitaplar

Bridson ve Haefliger hiperbolik uzayları ve grupları [@bridsonhaefliger1999, Bölüm III.H ve III.$\Gamma$] içinde ele alır. Löh [@loh2017, Bölüm 7] içinde bir ilk ders verir. Druţu ve Kapovich'in kitabında hiperbolik uzaylar ve gruplar üzerine uzun bir bölüm vardır [@drutukapovich2018].

Mathlib'de pinpon lemması `FreeGroup.injective_lift_of_ping_pong` adıyla, serbest çarpımlar için ise `Monoid.CoprodI.lift_injective_of_ping_pong` adıyla vardır [@mathlib2026]. Orada hiperbolik uzay, Gromov çarpımı ya da Dehn sunumu bulamadık.
