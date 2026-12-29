---
title: Kutularla bir oyun
source: content/F13-proof-theory/03-ordinal-notations/01-onot-opening.md
source_hash: "9b45d9f4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Uzunluğu sabit bir oyun

@fig:onot-opening içindeki resme yeniden bakın. Kural iki şeyi belirler: Düzeyi 1 ya da 2 olan bir kutunun yerine tam olarak üç kutu konur ve bunların her biri tam olarak bir düzey aşağıdadır. Oyuncu yalnızca sırada hangi kutuyu kaldıracağını seçer.

Bu seçim uzunluğu değiştirmez. Bir kutu başka bir kutuyu hiçbir zaman etkilemez, bu yüzden her kutunun yol açtığı hamleleri sayabiliriz. Düzeyi 0 olan bir kutu bir hamleye yol açar. Düzeyi 1 olan bir kutu kendi hamlesine ve düzeyi 0 olan üç kutunun hamlelerine, yani $1 + 3 \cdot 1 = 4$ hamleye yol açar. Düzeyi 2 olan bir kutu $1 + 3 \cdot 4 = 13$ hamleye yol açar. Oyuncu ne yaparsa yapsın oyun 13 hamleden sonra biter.

Üç yerine $b$ yeni kutu konuyorsa, düzeyi $l$ olan bir kutunun yol açtığı hamle sayısı $M_b(l)$ olsun. O zaman
$$ M_b(0) = 1, \qquad M_b(l + 1) = 1 + b \cdot M_b(l) . $$ {#eq:onot-moves}
Demek ki $M_{10}(2) = 1 + 10 \cdot 11 = 111$. Sabit bir $b$ ve sabit bir başlangıç için, daha ilk hamleden önce bildiğimiz bir sayı oyunu sınırlar.

## Sınırı olmayan bir oyun

Şimdi kural serbest kalıyor. Bir hamle bir kutuyu kaldırır ve onun yerine, düzeyleri eski kutunun düzeyinin altında kalmak koşuluyla herhangi düzeylerde, herhangi sonlu sayıda kutu koyar. Kutuyu, yeni kutuların sayısını ve düzeylerini oyuncu seçer ve her hamlede yeniden seçer.

Düzeyi 1 olan bir kutuyla başlayın. Oyuncu her $n$ sayısı için $n + 1$ hamlelik bir oyun kurabilir: İlk hamle, düzeyi 0 olan $n$ kutu koyar. Demek ki ilk hamleden önce uzunluğu hiçbir sayı sınırlamaz. İlk hamleden sonra bir sayı sınırlar. Düzeyi 2 olan bir kutudan oyuncu, düzeyi 1 olan $n$ kutu koyabilir ve bunların her birinde yeni bir seçim yapabilir.

Her oyun biter mi? Her hamlede küçülen bir nicelik arıyoruz. Kutuların sayısı artabilir. En büyük düzey uzun süre aynı kalabilir. Ama hamlenin yapıldığı düzeydeki kutular azalır ve o düzeyin üstündeki kutular değişmez. Ordinaller böyle sayar. $i = 0, \dots, m$ için düzeyi $i$ olan $c_i$ kutusu bulunan bir durum şu ordinali alır:
$$ \omega^m \cdot c_m + \dots + \omega \cdot c_1 + c_0 . $$ {#eq:onot-state}

::: example ex:onot-game-ends (Her serbest oyun biter)
Bir hamle, düzeyi $i$ olan bir kutuyu kaldırır. $c_m, \dots, c_{i + 1}$ sayıları aynı kalır, $c_i$ bir azalır, $c_{i - 1}, \dots, c_0$ ise herhangi bir değer alabilir. $c_j = 0$ olan terimleri yazmayın. O zaman @eq:onot-state bir [[cantor-normal-form|Cantor normal biçimi]] olur ve @prop:oar-normal-compare gereğince böyle iki biçimden hangisinin küçük olduğunu ilk fark belirler. İlk fark $i$ düzeyindedir ve orada yeni durumda daha az kutu vardır. Bu yüzden yeni durumun ordinali daha küçüktür. Sonsuz azalan bir ordinal dizisi yoktur (@prop:wo-basic-facts içindeki madde 4), dolayısıyla oyun biter.
:::

İşte yine 13 hamlelik oyun; üç yeni kutu birer düzey aşağıdadır ve oyuncu hep en küçük düzeydeki bir kutuyu kaldırır:
$$ \begin{gathered} \omega^2 > \omega \cdot 3 > \omega \cdot 2 + 3 > \omega \cdot 2 + 2 > \omega \cdot 2 + 1 > \omega \cdot 2 > \omega + 3 \\ > \omega + 2 > \omega + 1 > \omega > 3 > 2 > 1 > 0 . \end{gathered} $$ {#eq:onot-thirteen}
Bunlar 14 ordinal ve 13 adımdır. İlk ordinal bir limittir ve oyunun ne kadar süreceğini söylemez. Bir limitten atılan adım, bir sayının seçilmesidir.

## Düzeylerden kodlara

Düzeyler doğal sayı olduğu için @eq:onot-state içindeki bütün ordinaller $\omega^\omega$'nın altındadır. Ama ispat yalnızca düzeylerin karşılaştırılabildiğini ve sonsuza kadar azalmadığını kullandı. Oyunun durumları da bu özelliği taşır, bu yüzden ikinci bir oyunda düzey olarak kullanılabilirler. İkinci oyunun bir kutusunun düzeyi $\omega^\omega$'nın altındaki bir ordinaldir ve bu oyunun bir durumu, $\omega^{\omega^\omega}$'nın altındaki bir ordinaldir. İkinci oyunun durumları üçüncü oyunun düzeyleridir ve bu böyle sürer. Bu oyun dizisinin en az bir oyununda ortaya çıkan ordinaller, $\varepsilon_0$'ın altındaki ordinallerdir.

Bu nesnelerin her biri sonludur: Bir kutu, kutulardan oluşan bir liste tutar; bu kutular da kutu listeleri tutar ve en içteki listeler boştur. Demek ki onları bir bilgisayara koyabiliriz. Bir sonraki kısım bunu yapar.

::: check chk:onot-opening

1. Bir düzey aşağıda iki yeni kutu gelirse, düzeyi 2 olan bir kutudan başlayan oyunda kaç hamle vardır?
2. Düzeyi 2 olan bir kutudan başlayan serbest oyunda oyuncu, tam olarak 100 hamlelik bir oyun kurabilir mi?
3. Serbest kuralı değiştirin: Yeni bir kutunun düzeyi eski kutununkiyle aynı da olabilsin. Her oyun yine biter mi ve @ex:onot-game-ends içindeki hangi adım geçersiz olur?
:::
