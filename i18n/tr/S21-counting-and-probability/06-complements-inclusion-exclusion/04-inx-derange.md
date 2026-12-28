---
title: "Kimse kendi adını çekmez"
source: content/S21-counting-and-probability/06-complements-inclusion-exclusion/04-inx-derange.md
source_hash: "fe9d71f9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şimdi yılbaşı çekilişine dönüyoruz. Beş arkadaşı 1'den 5'e kadar numaralandırın ve kartlardaki adları da aynı biçimde numaralandırın. Bir çekiliş, 5 kartın bir sıralamasıdır: 1 numaralı arkadaş bir kart alır, 2 numaralı arkadaş başka bir kart alır ve böyle devam eder. Bir $i$ numaralı arkadaş $i$ numaralı kartı alırsa çekiliş başarısız olur.

::: definition def:inx-derangement (Düzensiz sıralama)
$1, 2, \dots, n$ nesnelerinin $1, 2, \dots, n$ yerlerine, hiçbir nesne kendi yerine gelmeyecek biçimde dizilmesine bu nesnelerin bir **düzensiz sıralama**sı denir. $n$ nesnenin düzensiz sıralamalarının sayısını $D_n$ ile yazarız.
:::

Yılbaşı çekilişinde başarısız olmayan çekilişler, 5 nesnenin düzensiz sıralamalarıdır. Küçük durumlar listelenebilir. Tek nesnenin düzensiz sıralaması yoktur, çünkü nesne kendi yerine gitmek zorundadır. Bu yüzden $D_1 = 0$ olur. İki nesnenin bir düzensiz sıralaması vardır: 2 1. Bu yüzden $D_2 = 1$ olur. Üç nesne için sıralamayı 1, 2 ve 3 yerlerindeki nesnelerin listesi olarak yazın. $3! = 6$ sıralamadan yalnızca 2 3 1 ve 3 1 2 her nesneyi yerinden oynatır. Bu yüzden $D_3 = 2$ olur. Daha büyük $n$ için liste uzar ve işi içerme-dışlama görür.

## Düzensiz sıralamaların sayısı

::: theorem thm:inx-derange (Düzensiz sıralamaların sayısı)
Her $n \ge 1$ için şu eşitlik geçerlidir:
$$ D_n = n!\left(1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + (-1)^n \frac{1}{n!}\right). $$
:::

::: proof
$U$, $n!$ sıralamanın tümünün kümesi olsun. $A_i$ de $i$ nesnesinin kendi yerinde olduğu sıralamaların kümesi olsun. Bir sıralama, ancak ve ancak $A_1, \dots, A_n$ kümelerinin hiçbirinde değilse düzensiz sıralamadır. Bu yüzden @prop:inx-complement önermesine göre $D_n = n! - |A_1 \cup \dots \cup A_n|$ olur.

Kümelerden $k$ tanesini alın, örneğin $i_1, \dots, i_k$ nesnelerinin kümelerini. Bu $k$ kümenin hepsindeki bir sıralamada bu $k$ nesne kendi yerlerindedir. Öbür $n - k$ nesne, öbür $n - k$ yerde herhangi bir sırada durur. Böylece kesişimin $(n - k)!$ elemanı vardır ve bu sayı $k$ küme nasıl seçilirse seçilsin aynıdır. $\binom{n}{k}$ seçim vardır, bu yüzden şunu buluruz:
$$ S_k = \binom{n}{k}(n - k)! = \frac{n!}{k!\,(n - k)!}\,(n - k)! = \frac{n!}{k!}. $$
@thm:inx-principle teoremine göre $|A_1 \cup \dots \cup A_n| = \frac{n!}{1!} - \frac{n!}{2!} + \dots + (-1)^{n-1}\frac{n!}{n!}$ olur. Bunu $n! = \frac{n!}{0!}$ değerinden çıkarın ve $n!$ çarpanını dışarı alın.
:::

Beş arkadaş için şunu buluruz:
$$ D_5 = 120 - 120 + 60 - 20 + 5 - 1 = 44. $$
Yani bölümün başında söylediğimiz gibi, 120 çekilişten 44'ü başarısız olmaz. Öbür 76 çekiliş başarısız olur. Demek ki bir çekiliş başarılı olmaktan çok başarısız olur.

::: example ex:inx-d4 (Dört zarfta dört mektup)
Bir sekreter 4 mektubu, adresleri yazılı 4 zarfa rastgele koyuyor. Hiçbir mektubun kendi zarfına girmediği kaç durum vardır?

@thm:inx-derange teoremine göre $D_4 = 24 - 24 + 12 - 4 + 1 = 9$ olur. Bir liste bunu doğrular. 1 2 3 4 sıralamasının 2 ile başlayan düzensiz sıralamaları 2 1 4 3, 2 3 4 1 ve 2 4 1 3'tür. 3 ile başlayanlar 3 1 4 2, 3 4 1 2 ve 3 4 2 1'dir. 4 ile başlayanlar 4 1 2 3, 4 3 1 2 ve 4 3 2 1'dir.
:::

## Oranlar bir sayıya yaklaşır

Tablo, $D_n$ değerlerini ve sıralamaların düzensiz olanlarının oranı $\frac{D_n}{n!}$ değerlerini veriyor.

| $n$ | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 0 | 1 | 2 | 9 | 44 | 265 | 1854 | 14 833 |
| $\frac{D_n}{n!}$ | 0 | 0.5 | 0.3333 | 0.375 | 0.3667 | 0.3681 | 0.3679 | 0.3679 |

Oranlar inip çıkar ve @fig:inx-ratio ile gösterildiği gibi hızla 0.3679 değerine yaklaşır. @thm:inx-derange içindeki toplamın her yeni terimi bir öncekinden küçüktür ve işaretler dönüşümlü gelir. Bu yüzden toplamlar, giderek küçülen adımlarla bir limitin çevresinde salınır. Limit $\frac{1}{e} = 0.367879\ldots$ değeridir. Burada $e$, S18'de tanıtılan [[number-e]] olur. N1 Analiz bunu $e^x$ serisiyle ispatlar. Yani yılbaşı çekilişini 5 arkadaş da yapsa 500 arkadaş da yapsa, çekiliş yaklaşık 100 seferde 37 kez başarılı olur.

::: figure fig:inx-ratio {fig=s21-inx-ratio width=0.8}
$n$ nesnenin her nesneyi yerinden oynatan sıralamalarının oranı $\frac{D_n}{n!}$, $n = 1$'den 10'a kadar. Noktalar, $\frac{1}{e} \approx 0.3679$ düzeyindeki kesikli çizginin altında ve üstünde inip çıkar. $n = 6$'dan başlayarak noktalar çizgiye 0.0002'den daha yakındır.
:::

## Bazı nesneler kendi yerlerinde

Yılbaşı çekilişlerinden kaçı tam olarak bir arkadaşa kendi adını verir? Arkadaşı 5 yolla seçin. Öbür 4 arkadaşın hiçbiri kendi adını çekmemelidir. Bu, 4 nesnenin bir düzensiz sıralamasıdır ve $D_4 = 9$ yolla olur. Yani böyle $5 \cdot 9 = 45$ çekiliş vardır. Aynı düşünce bir sonraki kuralı ispatlar.

::: proposition prop:inx-fixed (Tam olarak $k$ nesne kendi yerinde)
$0 \le k \le n$ olsun. $n$ nesnenin tam olarak $k$ nesnesi kendi yerinde olan sıralamalarının sayısı $\binom{n}{k} D_{n-k}$ olur. Burada $D_0 = 1$ alınır.
:::

::: proof
Kendi yerlerinde kalan $k$ nesneyi $\binom{n}{k}$ yolla seçin. Öbür $n - k$ nesnenin hepsi yerlerinden ayrılmalıdır ve bu $D_{n-k}$ yolla olur. Tam olarak $k$ nesnesi kendi yerinde olan her sıralama, böyle bir seçimden ve yalnızca birinden gelir. Bu yüzden [[multiplication-principle]] sayıyı verir. $k = n$ için hiçbir nesneyi oynatmayan sıralama bir kez sayılır ve $D_0 = 1$ olmasının nedeni budur.
:::

5 arkadaş için tam olarak 0, 1, 2, 3, 4 ve 5 kendi adını çeken çekilişlerin sayıları 44, 45, 20, 10, 0 ve 1'dir. Toplamları 120'dir, olması gerektiği gibi. Hiçbir çekiliş tam olarak 4 arkadaşa kendi adını vermez: 4 arkadaşın kendi adı varsa son kart beşinci arkadaşın adıdır.

::: pitfall pit:inx-each-avoids (Her arkadaş bir karttan kaçınır)
Eren şöyle diyor: “5 arkadaşın her biri bir karttan kaçınmalı, yani her birinin 4 seçeneği var ve $4^5 = 1024$ iyi çekiliş var.” Bu sayı 120 çekilişin tümünden fazladır. Seçimler serbest değildir: arkadaşlar aynı beş karttan çeker ve her kart tam olarak bir arkadaşa gider. Çarpma yoluyla sayma ilkesi, öncesinde ne olursa olsun her adımda aynı sayıda seçenek ister. Burada ise kalan seçenekler, arkadaşların daha önce çektiği kartlara bağlıdır.
:::

::: check chk:inx-derange
1. @thm:inx-derange ile $D_6$ değerini bulun.
2. 1 2 3 nesnelerinin 6 sıralamasının hepsini yazın ve düzensiz olanları işaretleyin. $D_3 = 2$ olduğunu kontrol edin.
3. Altı öğrenci, puanlamak için sınav kâğıtlarını rastgele değiştiriyor. Tam olarak bir öğrencinin kendi kâğıdını aldığı kaç durum vardır?
4. Büyük $n$ için $D_n$ neden $\frac{n!}{e}$ değerine yakındır? $\frac{6!}{e}$ değerini hesaplayın ve $D_6$ ile karşılaştırın.
:::
