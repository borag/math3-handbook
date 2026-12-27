---
title: Alanı iki katına çıkan kare
source: content/S12-geometry-and-transformations/08-root-two/01-irr-doubled-square.md
source_hash: "c6c9c265"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yaklaşık 2400 yıl önce Yunan yazar Platon, *Menon* adlı bir diyalog yazdı. Bu diyalogda Sokrates, kumun üzerine kenarı 2 ayak olan bir kare çizer. Karenin alanı 4 kare ayaktır. Sokrates genç bir hizmetkâra sorar: alanı bunun iki katı olan, yani 8 kare ayak olan bir karenin kenarı kaç ayaktır? @fig:irr-meno diyalogdaki üç denemeyi gösteriyor.

::: figure fig:irr-meno {fig=s12-irr-meno width=0.95}
(a) Kenarı 2 olan bir karenin alanı 4'tür. (b) Kenarı iki katına çıkarırsanız alan 16 olur, yani dört katına çıkar. (c) Bu türden dört karenin köşegenleri üzerine kurulan kare, büyük karenin yarısıdır, bu yüzden alanı 8'dir.
:::

Hizmetkâr önce kenarı iki katına çıkarır. Ama kenarı 4 olan bir karenin alanı 16'dır, yani iki katına değil, dört katına çıkar. Sonra kenarı 3 olarak dener, ama $3^2 = 9$ yine çok büyüktür. Sokrates'in cevabı (c) içindeki karedir. Bu karenin kenarları, dört küçük karenin köşegenleridir. Her köşegen bir küçük kareyi iki eş üçgene ayırır ve eğik kare, her küçük karenin yarısını içerir. Böylece alanı $4 \cdot 2 = 8$ olur.

## Birim karenin köşegeni

Aynı şeyi kenarı 1 olan bir kareyle yapın. @fig:irr-diagonal bu türden dört kareyi ve onların köşegenleri üzerine kurulan kareyi gösteriyor.

::: figure fig:irr-diagonal {fig=s12-irr-diagonal width=0.45}
Kenarı 1 olan dört kare, alanı 4 olan bir kare oluşturur. Dört köşegen üzerine kurulan eğik kare dört yarım kare içerir, bu yüzden alanı 2'dir ve kenarı $d$, bir küçük karenin köşegenidir.
:::

::: proposition prop:irr-diagonal (Birim karenin köşegeni)
Kenarı 1 olan bir karenin köşegeninin uzunluğu $\sqrt{2}$'dir.
:::

::: proof
Köşegenin uzunluğuna $d$ deyin. @fig:irr-diagonal içindeki eğik karenin kenarı $d$'dir, bu yüzden alanı $d^2$'dir. Bu kare dört üçgen içerir ve her üçgen, alanı 1 olan bir karenin yarısıdır. Yani $d^2 = 4 \cdot \frac{1}{2} = 2$. Ayrıca $d > 0$'dır, çünkü $d$ bir uzunluktur. @thm:sqr-one-root uyarınca $d^2 = 2$ eşitliğini sağlayan tek $d \ge 0$ sayısı $\sqrt{2}$'dir. Demek ki $d = \sqrt{2}$.
:::

Aynı biçimde, kenarı $s$ olan bir karenin köşegeninin uzunluğu $\sqrt{2} \cdot s$'dir. İspat aynıdır: alanı $\frac{1}{2} s^2$ olan dört üçgen vardır, bu yüzden $d^2 = 2s^2$ olur ve @thm:sqr-product uyarınca $d = \sqrt{2s^2} = \sqrt{2} \cdot s$ bulunur.

## 2'nin karekökü ne kadar büyük?

$\sqrt{2}$ sayısını @sec:sqr-between içindeki gibi sıkıştırın. $1^2 = 1 < 2 < 4 = 2^2$ olduğundan karekök 1 ile 2 arasındadır. Sonra
$$
1.4^2 = 1.96 < 2 < 2.25 = 1.5^2, \qquad 1.41^2 = 1.9881 < 2 < 2.0164 = 1.42^2 .
$$
Böylece $1.41 < \sqrt{2} < 1.42$ olur, tıpkı yer karosunun cetvelinin gösterdiği gibi. Hesap makinesi $\sqrt{2} \approx 1.41421356$ verir.

::: example ex:irr-paper (Bir kâğıt tabakası)
Bir A4 kâğıdı 210 mm genişliğinde ve 297 mm uzunluğundadır ve $297 \div 210 \approx 1.414$'tür. Yani uzun kenar, kısa kenarın yaklaşık $\sqrt{2}$ katıdır. Kâğıdı @fig:irr-paper içindeki gibi, uzun kenarı iki eş parçaya ayrılacak biçimde ortadan katlayın. Yarısı, 148 mm × 210 mm boyutlarında bir A5 kâğıdıdır ve $210 \div 148 \approx 1.419$'dur. Biçimi neredeyse aynıdır. A boyutları bu nedenle $\sqrt{2}$ oranını kullanır. Uzun kenar kısa kenarın $\sqrt{2}$ katıysa, kısa kenarı 1 olan kâğıdın yarısının kenarları $\frac{\sqrt{2}}{2}$ ve $1$'dir. Oranı yine $1 \div \frac{\sqrt{2}}{2} = \frac{2}{\sqrt{2}} = \sqrt{2}$ olur.
:::

::: figure fig:irr-paper {fig=s12-irr-paper width=0.45}
Ortadan katlanan bir A4 kâğıdı iki A5 kâğıdı verir, ortadan katlanan bir A5 kâğıdı da iki A6 kâğıdı verir. Her kâğıdın biçimi aynıdır: uzun kenarı, kısa kenarının yaklaşık $\sqrt{2}$ katıdır.
:::

::: check chk:irr-diagonal
1. Kenarı 5 cm olan bir karenin köşegeni kaç santimetredir? Tam değeri ve onda birler basamağına yuvarlanmış değeri verin.
2. Bir karenin alanı 8'dir. Kenarı kaçtır? Sonucu @fig:irr-meno ile karşılaştırın.
3. $\sqrt{2}$ sayısını üç ondalık basamaklı iki sayı arasına sıkıştırın.
:::
