---
title: Benzer terimleri toplamak
source: content/S11-expressions-and-equations/03-like-terms/02-collecting-like-terms.md
source_hash: "a274980d"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

@fig:lik-opening içindeki karolar, bir ifadeyi görmenin bir yoludur. Bu bölümün tamamında onları kullanacağız, bu yüzden onlara bir ad veriyoruz.

::: definition def:lik-tiles (Cebir karoları) {lean="none: a picture for expressions, not a statement"}
Bir ifadenin terimlerinin yerine geçen yassı parçalara **cebir karoları** denir. Küçük bir kare $1$'in yerine geçer. Uzun bir karo $x$'in yerine geçer: uzunluğu, küçük kare kenarının tam sayıda katı değildir, çünkü $x$ herhangi bir sayı olabilir. Büyük bir kare $x^2$'nin yerine geçer. Kesikli kenarlı beyaz bir karo, aynı biçimdeki renkli karonun tersinin yerine geçer.
:::

@fig:lik-tile-set her karo türünü gösteriyor. Bir **cebir karosu**, bir sayının resmidir. Karoları bir masanın üzerine dizebilir, çizebilir ya da kartondan kesebilirsiniz.

::: figure fig:lik-tile-set {fig=s11-lik-tile-set width=0.8}
Altı tür cebir karosu. Renkli karolar $1$, $x$ ve $x^2$'dir; kesikli beyaz karoların her biri, aynı biçimdeki renkli karonun tersidir.
:::

## Aynı türleri bir araya getirin

@fig:lik-collect içindeki gibi $2x + 3$ ve $3x + 1$ ifadelerinin karolarını dizin. Sonra uzun karoları bir araya, küçük kareleri de bir araya getirin. $5$ uzun karo ve $4$ küçük kare vardır, bu yüzden $2x + 3 + 3x + 1 = 5x + 4$.

::: figure fig:lik-collect {fig=s11-lik-collect width=0.9}
Biçimlerine göre ayrılmış $2x + 3$ ve $3x + 1$ karoları: beş $x$ karosu ve dört birim karosu, bu yüzden toplam $5x + 4$.
:::

Aynı türden oldukları için $2x$ ve $3x$ terimlerini bir araya getirebildik. $3$ ve $1$ terimleri de aynı türdendir.

::: definition def:lik-like-terms (Benzer terimler) {lean="none: a word of school algebra; Lean collects terms with ring_nf"}
Aynı harfleri aynı üslerle içeren iki terime **benzer terimler** denir. Yalnızca katsayıları farklı olabilir. Sabit terimler birbirleriyle benzer terimlerdir.
:::

::: example ex:lik-like (Benzer mi, değil mi)
- $3x$ ve $-5x$ benzer terimlerdir.
- $4ab$ ve $ba$, $ba = ab$ olduğu için benzer terimlerdir.
- $7$ ve $-2$ benzer terimlerdir: ikisi de sabit terimdir.
- $2x$ ve $2x^2$ benzer terimler değildir: $x$'in üsleri farklıdır.
- $3x$ ve $3y$ benzer terimler değildir: harfler farklıdır.
:::

Benzer terimleri toplamak, onların toplamını tek bir terim olarak yazmak demektir. Karoları sayın: iki $x$ karosuyla üç $x$ karosu beş $x$ karosu eder. Böylece katsayıları toplar, harfi aynen bırakırsınız: $2x + 3x = 5x$. Sözle söylersek, $x + x$ ve ardından $x + x + x$, birlikte $x + x + x + x + x$ eder. Bu da her $x$ sayısı için $5x$'tir. @fig:lik-value-table bazı sayılar için kontrol yapıyor.

::: figure fig:lik-value-table {fig=s11-lik-value-table width=0.65}
$2x + 3x$ ve $5x$ ifadelerinin değer tablosu. Karoların sayımının da gösterdiği gibi, her sütunda iki değer eşittir.
:::

## Sıfır çiftleri

Aynı biçimdeki renkli bir karo ile beyaz bir karo $x + (-x) = 0$ ya da $1 + (-1) = 0$ oluşturur. Bu iki karoya sıfır çifti deriz. Bir sıfır çiftini kaldırabilir ya da bir sıfır çifti ekleyebilirsiniz; değer değişmez.

::: example ex:lik-zero-pairs (Negatif terimleri toplayın)
$3x + 2 - x - 5$ ifadesindeki benzer terimleri toplayın.

Adım 1. İfadeyi bir toplam olarak okuyun: $3x + 2 + (-x) + (-5)$.

Adım 2. Karoları @fig:lik-zero-pairs içindeki gibi dizin: üç $x$ karosu, bir $-x$ karosu, iki birim karosu ve beş $-1$ karosu.

Adım 3. Sıfır çiftlerini halka içine alın: bir $x$ ve $-x$ çifti, iki $1$ ve $-1$ çifti.

Adım 4. Kalanları sayın: iki $x$ karosu ve üç $-1$ karosu.

Böylece $3x + 2 - x - 5 = 2x - 3$. Katsayılarla: $3 - 1 = 2$ ve $2 - 5 = -3$.
:::

::: figure fig:lik-zero-pairs {fig=s11-lik-zero-pairs width=0.6}
$3x + 2 - x - 5$ ifadesinin karoları. Her halka bir sıfır çifti içerir. Halka içine alınan karolar kaldırıldıktan sonra iki $x$ karosu ve üç $-1$ karosu kalır: $2x - 3$.
:::

Benzer olmayan terimler ayrı kalır. $2x + 3y$ ifadesi olabilecek en kısa hâldedir: bir $x$ karosuyla bir $y$ karosu farklı biçimlerdedir ve hiçbir karo onların toplamının yerine geçmez.

::: pitfall pit:lik-5xy (2x + 3y, 5xy değildir)
Benzer olmayan terimleri toplayamazsınız. $x = 2$ ve $y = 1$ için $2x + 3y$ ifadesinin değeri $4 + 3 = 7$ olur, $5xy$ ifadesinin değeri ise $5 \cdot 2 \cdot 1 = 10$ olur. Değerlerin farklı olduğu tek bir sayı ikilisi, iki ifadenin aynı olmadığını göstermek için yeterlidir.
:::

::: pitfall pit:lik-x-plus-x (x + x, 2x'tir; x'in karesi değildir)
$x$'e $x$ eklemek iki tane $x$ verir: $2x$. $x$'i $x$ ile çarpmak $x^2$ verir. @fig:lik-x-plus-x bunların farklı biçimlerde olduğunu gösterir. $x = 3$ için değerler $6$ ve $9$'dur, yani birbirinden farklıdır.
:::

::: figure fig:lik-x-plus-x {fig=s11-lik-x-plus-x width=0.5}
Yan yana iki $x$ karosu $2x$ eder. $x^2$ karesi farklı bir biçimdir ve çoğu sayı için farklı bir değer verir: $x = 3$ için değerler $6$ ve $9$'dur.
:::

::: check chk:lik-collect
1. Benzer terimleri toplayın: $4a + 7 + 2a - 3$.
2. Benzer terimleri toplayın: $5x - 8x + 1$.
3. $3m + 3n$ ifadesindeki terimleri toplayabilir misiniz? Nedenini açıklayın.
4. $y + y + y$ ifadesinin eşiti $3y$ mi, $y^3$ mü?
:::
