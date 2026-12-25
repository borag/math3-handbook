---
title: Bir doğru üzerindeki noktalar
source: content/S8-patterns-rules-and-data/06-drawing-a-rule/02-drw-in-a-line.md
source_hash: "78851bc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3n + 1$ ifadesinin noktaları neden bir doğru üzerindedir? Her noktadan bir sonrakine yürüyün. @fig:drw-stairs yürüyüşü gösteriyor. $(1, 4)$ noktasından $(2, 7)$ noktasına 1 birim sağa ve 3 birim yukarı gidersiniz. $(2, 7)$ noktasından $(3, 10)$ noktasına yine 1 birim sağa ve 3 birim yukarı gidersiniz. Yürüyüşün her adımı aynıdır.

::: figure fig:drw-stairs {fig=s8-drw-stairs width=0.8}
$3n + 1$ ifadesinin noktaları ve aralarındaki merdiven. Her basamak 1 birim sağa ve 3 birim yukarı gider, bu yüzden bütün basamaklar aynıdır ve noktalar tek bir doğru üzerinde durur.
:::

::: proposition prop:drw-stairs (Her seferinde aynı basamak)
“$\times d$, sonra $+ c$” kuralını alın. Kuralın noktalarını 0, 1, 2, 3 ve devamı girdileri için çizin. Her noktadan bir sonrakine 1 birim sağa ve $d$ birim yukarı gidersiniz. Böylece bütün basamaklar aynıdır ve noktalar tek bir doğru üzerinde durur.
:::

::: proof (Neden işe yarar)
Girdi 1 arttığında çıktı $d$ artar (@prop:iro-goes-up). Bu yüzden her noktada, bir noktadan sonrakine yürüyüş 1 birim sağa ve $d$ birim yukarıdır. Eşit basamaklar aynı eğiklikte yükselir, bu yüzden bir noktadan sonrakine giden çizgi hep aynı yöne bakar. Noktalar tek bir doğru üzerindedir.
:::

Daha büyük bir $d$ daha yüksek basamaklar verir, bu yüzden doğru daha diktir. $c$ sayısı, 0 girdisinin çıktısıdır. Doğrunun düşey ekseni nerede kestiğini söyler.

::: example ex:drw-where-start (Doğrunun düşey ekseni kestiği yer)
$2n + 5$ kuralında 0 için çıktı 5'tir. Yani doğru, düşey ekseni $(0, 5)$ noktasında keser. Her basamak 1 birim sağa ve 2 birim yukarı gider: sonraki noktalar $(1, 7)$ ve $(2, 9)$'dur.
:::

Her kural bir doğru vermez. Bölüm 2'deki 1, 4, 9, 16 kare sayıları önce 3, sonra 5, sonra 7 artar. Basamakları gittikçe yükselir, bu yüzden noktaları, @fig:drw-curve içinde görüldüğü gibi, yukarı doğru kıvrılır.

::: figure fig:drw-curve {fig=s8-drw-curve width=0.8}
$3n + 1$ ifadesinin noktaları (dolu noktalar) bir doğru üzerindedir. Kare sayıların noktaları (halkalar) 3, 5 ve 7 artar ve yukarı doğru kıvrılır.
:::

::: pitfall pit:drw-not-line (Bu biçimde olmayan bir kural)
Eren $(1, 1)$, $(2, 4)$, $(3, 9)$ ve $(4, 16)$ noktalarını işaretler ve ilk ikisinden geçen bir doğru çizer. Diğer noktalar bu doğru üzerinde değildir. Önce basamaklara bakın: hepsi aynı değilse noktalar bir doğru üzerinde değildir.
:::

::: check chk:drw-in-a-line
1. $2n + 1$ kuralının noktalarını 0'dan 4'e kadar girdiler için çizin. Her basamak ne kadar yüksektir?
2. $4n + 3$ kuralının doğrusu düşey ekseni nerede keser?
3. Bir tabloda 1, 2, 3, 4 girdileri için çıktılar 2, 5, 9, 14'tür. Noktaları bir doğru üzerinde mi? Açıklayın.
:::
