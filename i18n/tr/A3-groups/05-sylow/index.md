---
title: Sylow teoremleri
source: content/A3-groups/05-sylow/index.md
source_hash: "5f60cf9d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Düzgün bir dörtyüzlünün dönmeleri, mertebesi 12 olan bir grup oluşturur. Dörtyüzlüyü bir köşesinden ve karşı yüzün merkezinden tutun. Bu eksen etrafındaki üçte bir dönüşler, birim elemanla birlikte, mertebesi 3 olan bir alt grup oluşturur. Dört köşe olduğu için böyle dört alt grup vardır (@fig:syl-opening). Bu alt gruplar eşleniktir: bir köşeyi başka bir köşeye götüren bir dönme, bir ekseni de öbür eksene götürür.

::: figure fig:syl-opening {fig=a3-syl-opening width=0.95}
Bir dörtyüzlünün dönme grubundaki mertebesi 3 olan dört alt grup. Her biri bir köşeden ve karşı yüzün merkezinden geçen bir eksene karşılık gelir. Her biri, öbür üç köşenin bir 3-devriyle üretilir. 4 sayısı $12/3$'ü böler ve 3'e bölündüğünde kalan 1'dir.
:::

4 sayısı bir rastlantı değildir. Mertebesi $12 = 4 \cdot 3$ olan bir grupta, mertebesi 3 olan alt grupların sayısı 4'ü bölmeli ve 3'e bölündüğünde 1 kalanını vermelidir, yani 1 ya da 4'tür. Sylow teoremleri bunu her sonlu grup ve her asal sayı için söyler. $p^k$, bir $p$ asalının $|G|$'yi bölen en büyük kuvveti olsun. O zaman $G$'nin mertebesi $p^k$ olan bir alt grubu vardır ve bu tür bütün alt gruplar eşleniktir. Bunların sayısı $|G|/p^k$'yi böler ve $p$ modülünde 1'e denktir.

Bölüm, üç teoremi Bölüm 4'teki grup etkileriyle ispatlar. Birinci teorem, $G$'nin kendi alt kümeleri üzerindeki etkisinden ve $p$ modülünde bir binom katsayısından gelir. İkinci ve üçüncü teorem, bir $p$-grubunun $p$ modülünde sayılan sabit noktalarından gelir. Simetrik, dihedral ve matris gruplarının Sylow alt gruplarını buluruz ve mertebesi asal olmadıkça mertebesi 60'tan küçük hiçbir grubun basit olmadığını göstermek için bu sayımları kullanırız. İki kısa program, izin verilen sayıları ve bunların açık bıraktığı mertebeleri listeler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük grupların Sylow alt gruplarını bulmak ve üçüncü teoremin izin verdiği Sylow alt grubu sayılarını listelemek;
- üç Sylow teoremini grup etkilerinden ispatlamak;
- $\mathrm{GL}_n(\mathbb{F}_p)$ grubunun mertebesini ve onun bir Sylow $p$-alt grubunu bulmak;
- mertebesi $pq$ olan bazı grupların devirli olduğunu ispatlamak;
- Sylow alt gruplarını ve elemanlarını sayarak, verilen bir mertebedeki hiçbir grubun basit olmadığını göstermek;
- Frattini argümanını kullanmak.

## Ön koşullar

İspatlar üzerine eşlik eden ciltten [[binomial-coefficient|binom katsayıları]] (Bölüm 7) ile [[congruence|denklikler]] ve Öklid lemması (Bölüm 9) gerekir. A1'den [[basis|tabanlar]] ve tersinir matrisler gerekir. 1 ile 4 arasındaki bölümlerden [[subgroup|alt gruplar]], [[group-index|indeks]], Lagrange teoremi, [[general-linear-group|genel doğrusal gruplar]], [[normal-subgroup|normal alt gruplar]], [[conjugate-element|eşleme]], [[group-action|etkiler]], [[orbit|yörüngeler]] ve [[stabilizer|sabitleyenler]], [[normalizer|normalleyenler]], [[p-group|p-grupları]] ve Cauchy teoremi gerekir.
