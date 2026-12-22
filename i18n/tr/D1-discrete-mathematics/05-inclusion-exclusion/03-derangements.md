---
title: Düzensiz sıralamalar
source: content/D1-discrete-mathematics/05-inclusion-exclusion/03-derangements.md
source_hash: "8f5ad0cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir partide $n$ konuk şapkalarını kapıda bırakır. Parti bitince şapkalar rastgele bir sırayla geri gelir. $n!$ sıranın kaçında hiç kimse kendi şapkasını almaz? Bu soruyu on sekizinci yüzyılın başında P. R. de Montmort ve N. Bernoulli sordu ve yanıtladı; soru, içerme ve dışlamanın ilk büyük başarısı oldu.

## Sabit noktası olmayan permütasyonlar

Konukları ve şapkalarını $1, \dots, n$ diye numaralandırın. Şapkaların geri verilişi, $[n]$'nin bir $\sigma$ permütasyonudur: $i$ numaralı konuk $\sigma(i)$ numaralı şapkayı alır. $i$ numaralı konuk, $\sigma(i) = i$ olduğunda kendi şapkasını alır.

::: definition def:derangement (Düzensiz sıralama)
$\sigma$, sonlu bir $A$ kümesinin bir permütasyonu olsun. $\sigma$'nın bir sabit noktası, $\sigma(a) = a$ olan bir $a \in A$ elemanıdır. $A$'nın sabit noktası olmayan bir permütasyonuna $A$'nın bir **düzensiz sıralama**sı (derangement) denir. $[n]$'nin düzensiz sıralamalarının sayısını $D_n$ ile yazarız.
:::

::: lean def:derangement
:::

$n \ge 1$ iken $[n]$'nin birim permütasyonu bir düzensiz sıralama değildir, çünkü her eleman bir sabit noktadır. $[4]$'ün $\sigma(1), \sigma(2), \sigma(3), \sigma(4) = 2, 1, 4, 3$ olan $\sigma$ permütasyonu, ki onu Bölüm 2'deki gibi 2143 kelimesi olarak yazarız, bir düzensiz sıralamadır. 2134 kelimesi düzensiz sıralama değildir, çünkü $\sigma(3) = 3$ olur. $\varnothing$ kümesinin tek permütasyonu boş fonksiyondur ve onun sabit noktası yoktur, bu yüzden $D_0 = 1$ olur. Ayrıca $D_1 = 0$, $D_2 = 1$ (21 kelimesi) ve $D_3 = 2$ (231 ve 312 kelimeleri) olur. $[4]$'ün düzensiz sıralamaları @fig:ie-hats içindeki resimde listelenmiştir.

::: figure fig:ie-hats {fig=d1-derangements-hats width=0.85}
$[4]$'ün dokuz düzensiz sıralaması. Her panelde bir çizgi, $i$ konuğunu (üstte) bu konuğun aldığı $\sigma(i)$ şapkasına (altta) bağlar ve hiçbir çizgi dümdüz aşağı inmez. Panellerin altındaki kelimeler sözlük sırasındadır.
:::

## Sayım

::: theorem thm:derangement-count (Düzensiz sıralamaları saymak)
Her $n \ge 0$ için,
$$ D_n = n! \sum_{k=0}^{n} \frac{(-1)^k}{k!} = n! \left( 1 - \frac{1}{1!} + \frac{1}{2!} - \frac{1}{3!} + \dots + \frac{(-1)^n}{n!} \right) . $$ {#eq:ie-derangements}
:::

::: proof
$U$, $[n]$'nin permütasyonlarının kümesi, $i \in [n]$ için $A_i$ de $\sigma(i) = i$ olan permütasyonların kümesi olsun. Düzensiz sıralamalar, $A_i$ kümelerinin hiçbirinde olmayan permütasyonlardır. $J \subseteq [n]$ için bir permütasyon, $J$'nin her elemanını sabit bıraktığında $A_J$ içindedir. Böyle bir permütasyon, $[n] \setminus J$ kümesini kendi üzerine göndermek zorunda olduğundan, geri kalan $n - \lvert J \rvert$ elemanın bir permütasyonu ile aynıdır. Bu yüzden @thm:count-permutations gereğince $\lvert A_J \rvert = (n - \lvert J \rvert)!$ olur ve bu yalnızca $\lvert J \rvert$ sayısına bağlıdır. @cor:ie-symmetric gereğince şu olur:
$$ D_n = \sum_{k=0}^{n} (-1)^k \binom{n}{k} (n - k)! = \sum_{k=0}^{n} (-1)^k \frac{n!}{k!} . $$
:::

::: lean thm:derangement-count
:::

$n = 4$ için formül $24 - 24 + 12 - 4 + 1 = 9$ verir; bu, @fig:ie-hats içindeki resimle uyuşur. İlk değerler aşağıdadır.

| $n$ | 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 | 8 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $D_n$ | 1 | 0 | 1 | 2 | 9 | 44 | 265 | 1854 | 14 833 |

Formül, bir değerden sonrakine geçmenin hızlı bir yolunu da verir.

::: proposition prop:ie-derangement-step (İlk indirgeme bağıntısı)
$n \ge 1$ için $D_n = n D_{n-1} + (-1)^n$.
:::

::: proof
@eq:ie-derangements gereğince $D_n$, $k = 0, \dots, n$ için $(-1)^k n!/k!$ terimlerinin toplamıdır. $k \le n - 1$ olan terimler, $D_{n-1}$'in terimlerinin $n$ katıdır, çünkü $n!/k! = n \cdot (n-1)!/k!$ olur. Son terim $(-1)^n n!/n! = (-1)^n$ olur.
:::

::: lean prop:ie-derangement-step
:::

Böylece $D_5 = 5 \cdot 9 - 1 = 44$ ve $D_6 = 6 \cdot 44 + 1 = 265$ olur. @exr:ie-derangement-recurrence alıştırması ikinci bir indirgeme bağıntısını formülü kullanmadan, sayarak ispatlar; Bölüm 7 de formülü bir üreteç fonksiyonla yeniden bulur.

::: example ex:ie-fixed-points (Tam $k$ sabit nokta)
$[n]$'nin kaç permütasyonunun tam $k$ sabit noktası vardır? Sabit noktaların $K$ kümesini $\binom{n}{k}$ yolla seçin. Bu durumda permütasyon $[n] \setminus K$'nin her elemanını yerinden oynatmalıdır ve bu kümeyi kendi üzerine gönderir, yani $n - k$ elemanlı bir kümenin bir düzensiz sıralamasıdır. Çarpma ilkesi gereğince böyle $\binom{n}{k} D_{n-k}$ permütasyon vardır. $n = 4$ için $k = 0, 1, 2, 3, 4$ değerlerine karşılık gelen sayılar $9$, $4 \cdot 2 = 8$, $6 \cdot 1 = 6$, $4 \cdot 0 = 0$ ve $1$ olur. Toplamları, olması gerektiği gibi, $24 = 4!$ eder ve hiçbir permütasyonun tam $n - 1$ sabit noktası yoktur.
:::

`examples/D1/sieve` testleri $D_n$'yi @prop:ie-derangement-step ile hesaplar ve $n \le 9$ için bunu tüm permütasyonların sayımıyla karşılaştırır. Aynı paketteki örnek, $D_1, \dots, D_{10}$ için şunu yazdırır:

```text
[0 1 2 9 44 265 1854 14833 133496 1334961]
```

::: check chk:ie-derangements
1. $[3]$'ün düzensiz sıralamalarını kelime olarak listeleyin.
2. $D_7$'yi tablodan ve @prop:ie-derangement-step önermesinden hesaplayın.
3. $[5]$'in kaç permütasyonunun tam iki sabit noktası vardır?
:::

## $1/e$ oranı {#sec:ie-derangement-limit link=N1}

Bu kısım $e$ sayısını ve N1'deki [[exponential-function|üstel fonksiyonu]] kullanır; bölümün sonraki hiçbir kısmı buna dayanmaz. @eq:ie-derangements eşitliğini $n!$'e bölün:
$$ \frac{D_n}{n!} = \sum_{k=0}^{n} \frac{(-1)^k}{k!} . $$
Sağ taraf, $\exp(-1) = 1/e$ serisinin bir kısmi toplamıdır (N1, @prop:elem-exp-one ve @thm:exp-add). Şapkalar, bütün sıraların eşit olasılıklı olduğu rastgele bir sırayla geri gelirse $D_n / n!$, hiç kimsenin kendi şapkasını almama olasılığıdır ve bu olasılık $1/e \approx 0.3679$ değerine yakınsar.

::: proposition prop:ie-derangement-limit (Düzensiz sıralamalar ve $1/e$)
Her $n \ge 1$ için,
$$ \left\lvert \frac{D_n}{n!} - \frac{1}{e} \right\rvert \le \frac{1}{(n+1)!} , $$
ve $D_n$, $n!/e$ değerine en yakın tam sayıdır.
:::

::: proof
$\sum_k (-1)^k / k!$ serisi, $1/k!$ terimleri azalarak 0'a yakınsayan bir [[alternating-series|alterne seridir]]. Alterne seri testi (N1, @thm:alternating-series-test) gereğince serinin $1/e$ toplamı ile $k = n$'ye kadarki kısmi toplam arasındaki uzaklık en çok bir sonraki terim, yani $1/(n+1)!$ olur. $n!$ ile çarpın: $\lvert D_n - n!/e \rvert \le 1/(n+1)$ olur ve bu, $n \ge 2$ için $1/2$'den küçüktür. $n = 1$ için $D_1 = 0$ ve $1/e < 1/2$ olur. Yani $D_n$ dışındaki hiçbir tam sayı $n!/e$'ye bu kadar yakın değildir.
:::

::: lean prop:ie-derangement-limit
:::

Oranın ne kadar hızlı yerine oturduğunu @fig:ie-ratio içindeki resim gösterir. Daha 6 konukta hiç kimsenin kendi şapkasını almama olasılığı $265/720 = 0.3681$ olur, yüz konukta ise bu olasılık $1/e$ ile yüzden çok ondalık basamağa kadar aynıdır. Yanıtın konuk sayısına neredeyse hiç bağlı olmaması, bununla ilk kez karşılaşan çoğu kişiyi şaşırtır.

::: figure fig:ie-ratio {fig=d1-derangement-ratio width=0.8}
$n = 1, \dots, 10$ için $D_n / n!$ oranı ve $1/e$ değerindeki kesikli çizgi. Oranlar sırayla çizginin üstünde ve altında kalır, uzaklıkları en çok $1/(n+1)!$ kadardır.
:::
