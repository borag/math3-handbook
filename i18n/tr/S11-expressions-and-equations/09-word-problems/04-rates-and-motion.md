---
title: Oranlar ve hareket
source: content/S11-expressions-and-equations/09-word-problems/04-rates-and-motion.md
source_hash: "b97e5361"
translator: agent:tr-kimi-k3.1-pro-2026-12
reviewed_by: "Bora Gonul"
---

Bir araba 60 km/sa sabit hızla gidiyor. 1 saatte 60 km, 2 saatte 120 km, 2.5 saatte de $60 \cdot 2.5 = 150$ km yol alır. Alınan yol, hız ile zamanın çarpımıdır:

$$
\text{yol} = \text{hız} \cdot \text{zaman}, \qquad d = v \cdot t.
$$

Birimler uyuşmalıdır. km/sa cinsinden bir hızın saat cinsinden bir zamanla çarpımı, km cinsinden bir yol verir. Bu kural, hareketle ilgili birçok problemde denklemi verir.

## İki bisikletli karşılaşıyor

İki kasabanın arası 60 km'dir. Öğlen A bisikletlisi ilk kasabadan 18 km/sa, B bisikletlisi ikinci kasabadan 12 km/sa hızla yola çıkar. Aynı yol üzerinde birbirlerine doğru ilerlerler. Ne zaman ve nerede karşılaşırlar? @fig:wor-cyclists yolun 0, 1 ve 2 saat sonraki durumunu gösterir.

::: figure fig:wor-cyclists {fig=s11-wor-cyclists width=0.9}
İlk kasabadan itibaren km cinsinden bir sayı doğrusu olarak yol. A daire, B kare ile gösterilmiştir. (a) Başlangıçta aralarında 60 km vardır. (b) 1 saat sonra aralarında 30 km vardır. (c) 2 saat sonra aynı yerdedirler ve ilk kasabaya uzaklıkları 36 km'dir.
:::

::: example ex:wor-cyclists (Bisikletliler ne zaman karşılaşır?)
Adım 1. Öğleden bu yana geçen süreye, saat cinsinden, $t$ deyin.

Adım 2. $t$ saatte A, $18t$ km; B, $12t$ km yol alır. Karşılaştıklarında bu iki yolun toplamı bütün yolu verir, bu yüzden $18t + 12t = 60$.

Adım 3. Toplayın: $30t = 60$. 30'a bölün: $t = 2$.

Adım 4. Öğleden sonra 2'de karşılaşırlar. Bu sırada A, $18 \cdot 2 = 36$ km yol almıştır, bu yüzden ilk kasabadan 36 km uzakta karşılaşırlar. Kontrol: B, $12 \cdot 2 = 24$ km yol almıştır ve $36 + 24 = 60$.
:::

Şekilde A ile B arasındaki uzaklık her saat 30 km azalır. Bu, iki hızın toplamıdır. Aynı gerekçe, herhangi bir uzaklık ve herhangi iki hız için de geçerlidir.

::: proposition prop:wor-meet (Karşılaşma süresi)
İki kişi aynı anda yola çıksın. Aralarındaki uzaklık $d$ olsun ve $v + w > 0$ olmak üzere, $v$ ve $w$ sabit hızlarıyla birbirlerine doğru ilerlesinler. Bu kişiler $t = \frac{d}{v + w}$ süre sonra karşılaşır.
:::

::: proof
$t$ süre sonunda birinci kişi $vt$, ikinci kişi $wt$ yol almıştır. Bu iki yolun toplamı $d$ uzaklığının tamamına eşit olduğunda, yani $vt + wt = d$ olduğunda karşılaşırlar. [[distributive-law|dağılma özelliği]] kullanılarak sol taraf $(v + w)t$ biçiminde yazılır. İki tarafı da sıfırdan farklı $v + w$ toplamına böleriz: $t = \frac{d}{v + w}$. Bisikletliler için $t = \frac{60}{18 + 12} = 2$ saat olur.
:::

::: lean prop:wor-meet
:::

## Konumların grafiği

Her bisikletlinin konumunu zamana göre de çizebiliriz. Konumu ilk kasabadan itibaren km cinsinden ölçelim. $t$ saat sonra A, $18t$ konumundadır; B ise $60 - 12t$ konumundadır. Çünkü B, 60 noktasından başlar ve her saat ilk kasabaya 12 km yaklaşır. @fig:wor-meet-graph bu iki doğruyu gösterir.

::: figure fig:wor-meet-graph {fig=s11-wor-meet-graph width=0.7}
İki bisikletlinin km cinsinden konumlarının saat cinsinden zamana göre grafiği. İki doğru, bisikletlilerin karşılaştığı $t = 2$ ve 36 km noktasında kesişir.
:::

Bisikletliler aynı yerde olduklarında, yani $18t = 60 - 12t$ olduğunda karşılaşır. Bu, aynı hikâyenin ikinci modelidir. İki tarafa da $12t$ ekleyin: $30t = 60$, buradan önceki gibi $t = 2$ bulunur. Doğruların kesiştiği nokta, Bölüm 7'deki gibi aynı cevabı verir.

$18t = 12t$ denklemi karşılaşmanın bir modeli değildir. Bu denklem, A ile B'nin aynı uzunlukta yol aldığını söyler. Tek çözümü, başlangıcı gösteren $t = 0$ değeridir. Bu anda ikisi de henüz hareket etmemiştir.

::: pitfall pit:wor-units (Tek bir zaman birimi kullanın)
Sam, 20 dakika boyunca 12 km/sa hızla bisiklet sürer. $12 \cdot 20 = 240$ çarpımı yanlıştır, çünkü hız saatte km, zaman ise dakika cinsindendir. Önce zamanı saate çevirin: 20 dakika, bir saatin $\frac{20}{60} = \frac{1}{3}$ kadarıdır. Böylece Sam, $12 \cdot \frac{1}{3} = 4$ km yol alır. Bir model yazmadan önce bütün süreleri tek bir birime, bütün uzunlukları da tek bir birime çevirin.
:::

::: check chk:wor-rates
1. Bir tren 40 dakika boyunca 90 km/sa hızla gidiyor. Ne kadar yol alır?
2. İki yürüyüşçünün arasında 15 km var. Birbirlerine doğru 4 km/sa ve 6 km/sa hızlarla yürüyorlar. Ne kadar süre sonra karşılaşırlar?
3. Bir koşucu 10 km'yi 50 dakikada koşuyor. Hızı km/sa cinsinden nedir?
:::
