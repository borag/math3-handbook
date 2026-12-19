---
title: Çevremizdeki formüller
source: content/S11-expressions-and-equations/11-formulas/01-formulas-around-us.md
source_hash: "9a295328"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir dikdörtgenin uzunluğu $l$ ve genişliği $w$ ile gösteriliyor. Çevresini bir kez dolanmak için iki uzunluk ve iki genişlik boyunca ilerlersiniz. Bu yüzden çevresi $P = 2l + 2w$ olur. Birim karelerle kaplamak için her biri $w$ kareden oluşan $l$ sıra gerekir. Bu yüzden alanı $A = lw$ olur. @fig:for-rectangle, uzunluğu $l = 5$ cm ve genişliği $w = 3$ cm olan bir dikdörtgeni gösteriyor.

::: figure fig:for-rectangle {fig=s11-for-rectangle width=0.6}
$l = 5$ ve $w = 3$ olan bir dikdörtgen. Çevresini dolanırsanız $P = 2 \cdot 5 + 2 \cdot 3 = 16$ bulursunuz. Kareleri sayarsanız $A = 5 \cdot 3 = 15$ bulursunuz.
:::

Bu iki kural her dikdörtgen için geçerlidir. Her harf bir büyüklüğün yerine geçer: birimi olan bir sayının. $l$ ve $w$ bilindiğinde kurallar $P$ ve $A$ değerlerini verir.

::: definition def:for-formula (Formül) {lean="none: a word of school language for an equation that a user reads as a rule"}
Bir **formül**, bir büyüklüğü başka büyüklükler cinsinden veren bir denklemdir. Bir formüldeki her harf bir büyüklüğün, yani birimini adlandırdığımız bir sayının yerine geçer.
:::

Buna göre $P = 2l + 2w$ ve $A = lw$ birer formüldür. Bu formüller $l = 5$ cm ve $w = 3$ cm için $P = 16$ cm ve $A = 15$ santimetrekare verir. Birimler, harflerin birimlerinden gelir.

## Günlük hayattan formüller

Bir taksi şirketi yolculuğun başlangıcında 3 avro, her kilometre için de 2 avro ister. $k$ km'lik bir yolculuğun avro cinsinden tutarı

$$
C = 3 + 2k
$$

@fig:for-taxi, 6 km'lik bir yolculuğun tutarını bir şeritle gösteriyor.

::: figure fig:for-taxi {fig=s11-for-taxi width=0.8}
$6$ km'lik bir taksi yolculuğunun tutarı. Gri kısım başlangıç ücretidir: $3$ avro. Her renkli kısım bir kilometredir: $2$ avro. Şeridin tamamı $3 + 2 \cdot 6 = 15$ avrodur.
:::

Bir araba saatte $v = 60$ km'lik sabit bir hızla ilerliyor. $t$ saatte $d = vt$ kilometre yol alır. @fig:for-distance her saatin sonundaki mesafeyi gösteriyor: her saat $60$ km ekleniyor.

::: figure fig:for-distance {fig=s11-for-distance width=0.9}
$t = 0, 1, 2, 3, 4$ saat için bir yolda alınan $d = 60t$ mesafesi. Her saat aynı $60$ km eklenir.
:::

::: example ex:for-use-formula (Adım adım formül kullanımı)
Sıcaklık $C = 25$ santigrat derecedir. $F = 1.8C + 32$ formülüyle bunu derece Fahrenheit cinsinden bulun.

$$
\begin{aligned} F&=1.8 \cdot (25)+32&& \text{parantezle yerine koyma}\\ &=45+32&& \text{önce çarpma}\\ &=77&& \text{sonra toplama} \end{aligned}
$$

Böylece $25$ santigrat derece $77$ derece Fahrenheit olur. Sağ tarafı kapatın ve adımları $C = 10$ için yeniden yapın. $50$ bulursunuz.
:::

::: example ex:for-distance (Birimlerle mesafe)
Bir bisikletli saatte $v = 18$ km hızla $t = 2.5$ saat boyunca yol alıyor. O zaman $d = vt = 18 \cdot 2.5 = 45$ olur. Birim de saatte kilometre çarpı saat, yani km olur. Bisikletli $45$ km yol alır.
:::

Harf içeren her dizi formül değildir. $3n + 1$ ifadesi formül değildir, çünkü “$=$” işareti yoktur ve hiçbir büyüklüğe ad vermez. $2 + 3 = 5$ denklemi formül değildir, çünkü harf içermez. $x + 3 = 10$ denklemi de formül değildir. Bir büyüklüğü başka büyüklükler cinsinden vermez. Bir sayının bulunmasını ister: $x = 7$.

::: pitfall pit:for-units (Formülün birimlerini kullanın)
$d = vt$ formülünde $v$ saatte km cinsinden olduğunda $t$ de saat cinsinden olmalıdır. Saatte $60$ km hızla yapılan $30$ dakikalık bir yolculukta $d = 60 \cdot 0.5 = 30$ km olur, çünkü $30$ dakika $0.5$ saattir. $t = 30$ yazarsanız $1800$ km bulursunuz; bu çok fazladır. Yerine koymadan önce birimleri dönüştürün.
:::

::: check chk:for-formulas
1. Uzunluğu $l = 7$ m ve genişliği $w = 4$ m olan bir dikdörtgen için $P$ ve $A$ değerlerini bulun. Birimleri belirtin.
2. $C = 3 + 2k$ formülüne göre $10$ km'lik bir yolculuk kaç avro tutar?
3. $C = 0$ ve $C = 100$ için $F$ değerini bulun. @fig:for-opening ile karşılaştırın.
4. Bir yürüyüşçü saatte $5$ km hızla $90$ dakika yürüyor. Ne kadar yol alır?
:::
