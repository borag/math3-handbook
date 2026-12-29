---
title: "Kendisini kullanan bir küme"
source: content/F13-proof-theory/12-beyond-predicativity/01-impd-opening.md
source_hash: "ee7a8dd4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$I$, söylentiyi duyan kişilerin kümesi olsun. 28, $I$'da mıdır? Evet: 1, 2'yi arar, 2 numaralı kişi 7'yi arar, 7 numaralı kişi 14'ü arar, 14 de 28'i arar. 10, $I$'da mıdır? 10'u yalnızca 5 ve 3 arar, 3'ü ya da 5'i ise kimse aramaz. Demek ki topluluktan kimse 10'u aramaz ve cevap hayırdır.

## Bilmenin iki yolu

28 için 1'den başlayan bir arama zinciri kullandık. Bu, bir elemanı *içeriden* gösterir. 10 için *dışarıdan* da akıl yürütebiliriz. 3, 5 ve 10 dışındaki bütün pozitif tam sayıların kümesi kapalıdır: 1'i içerir ve $n$ ile birlikte $2n$ ile $3n + 1$'i de içerir. Demek ki 10'u içermeyen kapalı bir küme vardır ve 10 en küçük kapalı kümede değildir.

Bir adımı, kümelerden kümelere bir $\Phi$ dönüşümü olarak yazarsak iki yol birbirine uyar:
$$ \Phi(X) = \{ 1 \} \cup \{ 2n : n \in X \} \cup \{ 3n + 1 : n \in X \} . $$ {#eq:impd-rumor}

$\Phi(X) \subseteq X$ ise bir $X$ kümesi kapalıdır. İçeriden bakınca boş kümeyle başlar ve $\Phi$'yi tekrar tekrar uygularız. $x$ tur $n$'de giriyorsa $x$'in *aşaması* $n$'dir deriz. Demek ki 1'in aşaması 0, 28'in aşaması 4'tür. Dışarıdan bakınca $I$, bütün kapalı kümelerin kesişimidir:
$$ x \in I \quad \Longleftrightarrow \quad \forall X \, \bigl( \Phi(X) \subseteq X \rightarrow x \in X \bigr) . $$ {#eq:impd-outside}

Sağ taraf bütün sayı kümelerinden söz eder ve $I$ bunlardan biridir. Kümeleri @sec:pdic-ramified kısmındaki gibi düzey düzey, birbiri ardına yapan bir kişi için bu bir döngüdür. Bu kişi *daha düşük düzeylerdeki* bütün kapalı kümelerin kesişimini alabilir ve sonucun düzeyi daha yüksektir. Bu sonucun, *kendi* düzeyindeki her kapalı kümeden küçük olduğu tanımdan çıkmaz.

Burada döngü zarar vermez, çünkü içeriden bakış aynı kümeyi verir. Her sayı sonlu sayıda tur gerektirir ve “1'den $x$'e sonlu bir arama zinciri vardır” ifadesi bir aritmetik formülüdür. Ama bu şansın bir nedeni vardır: Bir kişinin içeride olması için yalnızca *bir* arama yeter. Bir şey ancak sonsuz sayıda başka şeyden sonra giriyorsa ne olur?

## Sınırı olmayan bir oyun

İki oyuncu sırayla hamle yapar. Hamle yapamayan oyuncu kaybeder ve kimin kazandığıyla ilgilenmiyoruz. Yalnızca şunu soruyoruz: Ne oynanırsa oynansın, oyun sonlu sayıda hamleden sonra biter mi? Biterse bir konuma *güvenli* diyelim.

::: example ex:impd-game (Bir sayı söyle)
$k$ doğal sayısı için $k$ konumunun tek bir hamlesi vardır, $k - 1$'e; 0 konumunun ise hiç hamlesi yoktur. *Söyle* konumunda oyuncu herhangi bir $k$ doğal sayısını söyler ve sıradaki konum bu olur. *Başla* konumunda tek hamle *söyle*'yedir. Bir konum daha vardır: Tek hamlesi yine *pas*'a olan *pas*.

Bir konumdan yapılan her hamle güvenli bir konuma götürüyorsa o konum güvenlidir. Demek ki güvenli konumlar yine tur tur girer. Tur 0'da 0 konumu girer, çünkü hamlesi yoktur. 1 konumu tur 1'de, $k$ ise tur $k$'de girer. *Söyle* ne zaman girer? Bütün $0, 1, 2, \dots$ konumları daha önce girmiş olmalıdır. Bu, bütün sonlu turlardan sonra gerçekleşir, daha erken değil. Demek ki *söyle*'nin aşaması $\omega$, *başla*'nın aşaması $\omega + 1$'dir (@fig:impd-game). *Pas* konumu hiç girmez.
:::

::: figure fig:impd-game {fig=f13-impd-game width=0.9}
Oyunun konumları, aşamalarıyla. Her hamle, aşaması daha küçük olan bir konuma gider, dolayısıyla *başla*'dan başlayan hiçbir oyun sonsuz değildir. *Pas* konumunun aşaması yoktur.
:::

*Başla*'dan her oyun biter, ama ilk sayı söylenmeden kimse uzunluğu için bir sınır veremez. $\omega + 1$ aşaması, oyunun ne kadar sürebileceği sorusunun kesin cevabıdır. Başka oyunlarda aşamalar çok daha ileri gider. Bu bölümde böyle tanımlar hakkında üç soru soruyoruz. İki bakış her zaman uyuşur mu? Böyle kümeleri kullanabilirsek ne ispatlayabiliriz? Bir teorinin denetleyebildiği aşamalar ne kadar ileri gider?

::: check chk:impd-opening

1. 85, $I$'da mıdır? Evet ise aşaması nedir?
2. 3'ün katı olmayan bütün pozitif tam sayıların kümesi neden kapalıdır?
3. Oyuna, *başla*'ya ve 5'e hamleleri olan bir *yeni* konumu ekleyin. Aşaması nedir?
:::
