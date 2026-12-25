---
title: Sihirli kareler
source: content/S8-patterns-rules-and-data/11-puzzles-with-rules/01-pzr-squares.md
source_hash: "f3d206f5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir karenin 8 çizgisi vardır: 3 satır, 3 sütun ve 2 köşegen. Kim, 8 çizginin hepsinde aynı toplamı istiyor. Bu toplam kaç olmalıdır?

::: proposition prop:pzr-fifteen (Her çizginin toplamı)
1'den 9'a kadar olan sayılar kareyi doldurduğunda ve bütün çizgilerin toplamı aynı olduğunda, her çizginin toplamı 15'tir ve ortadaki sayı 5'tir.
:::

::: proof
3 satır, 9 sayının hepsini birer kez içerir. Toplamları $1 + 2 + \dots + 9 = 45$ eder. Demek ki 3 satır 45'i eşit paylaşır ve her satırın toplamı $45 \div 3 = 15$ olur.

Şimdi ortadan geçen 4 çizgiyi alalım: ortadaki satır, ortadaki sütun ve 2 köşegen. Bunların toplamı $4 \times 15 = 60$ eder. Bu çizgiler her sayıyı bir kez içerir, ama ortadaki $m$ sayısını dört kez içerir, yani 3 kez fazla. Buradan $45 + 3 \times m = 60$ bulunur. Öyleyse $3 \times m = 15$ ve $m = 5$ olur.
:::

Ortada 5 varken, ortadan geçen her çizginin iki ucunun toplamı $15 - 5 = 10$ olur. Bu yüzden karşılıklı sayılar şunlardır: 1 ile 9, 2 ile 8, 3 ile 7, 4 ile 6. @fig:pzr-square içinde çözülmüş bir kare görülüyor.

::: figure fig:pzr-square {fig=s8-pzr-square width=0.9}
(a) Çözülmüş bir kare: 8 çizginin her birinin toplamı 15'tir. (b) Aynı renkteki hücreler, ortadan geçen bir çizginin iki ucudur. Toplamları 10'dur.
:::

::: example ex:pzr-complete (Kareyi tamamlayın)
Bir karenin sağ üstünde 2, sol üstünde 4, ortasında 5 var. Kareyi tamamlayın.

Üst satırın ortasına $15 - 4 - 2 = 9$ gerekir. Kenardaki her sayı ile ortadan geçerek karşısındaki sayının toplamı 10 eder. Bu yüzden sağ alta 6, sol alta 8, alt ortaya 1 gelir. Ortadaki satırda 3 ile 7 vardır: sol sütun $4 + 3 + 8$ ile 15 eder, bu yüzden 3 sola gider. Böylece @fig:pzr-square içindeki kare elde edilir.
:::

::: pitfall pit:pzr-diagonal (Köşegenleri unutmak)
Canan'ın karesinde her satırın ve her sütunun toplamı 15'tir. Ama bir köşegenin toplamı 12'dir. 8 çizginin hepsini kontrol edin ve 2 köşegeni unutmayın.
:::

::: check chk:pzr-squares
1. @fig:pzr-square içindeki karede her sayıya 10 ekleyin. Şimdi her çizginin toplamı kaçtır?
2. 2'den 10'a kadar olan sayılar bir kareyi dolduruyor ve bütün çizgilerin toplamı aynı. Bu toplam kaçtır? Ortadaki sayı kaçtır?
3. 1'den 9'a kadar sayıların olduğu bir karenin ortasına 1 gelebilir mi? Nedenini söyleyin.
:::
