---
title: "Hesaplama"
source: content/N13-harmonic-analysis/12-kakeya/09-hkk-computing.md
source_hash: "6a39e99e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$2^k$ üçgenin birleşiminin birçok köşesi olan bir sınırı vardır. Ama alanının basit bir formülü vardır. Bir bölgenin çevresini, bölge solda kalacak biçimde dolaşırsak alan $\frac12 \oint (x \, dy - y \, dx)$'tir. Birleşimin sınırı, kenarların başka bir üçgenin içinde olmayan parçalarından oluşur ve her kenar bir konveks kümeyle tek bir aralıkta kesişir.

::: algorithm alg:hkk-union-area (Üçgenlerin birleşiminin alanı)
Girdi: köşeleri saat yönünün tersi sırada verilen üçgenler.

1. $q$'dan $q'$'ne her kenar ve öteki her üçgen için, $q + t(q' - q)$'nun bu üçgenin içinde olduğu $t \in [0, 1]$'lerin aralığını bulun. İki üçgenin aynı doğru üzerinde, aynı yönde kenar parçaları varsa ortak parçayı yalnızca birinci üçgen tutar.
2. Kenarın aralıklarını sol uçlarına göre sıralayın ve sırayla üzerlerinden geçin. Bu, $[0, 1]$'in hiçbir aralığın örtmediği parçalarını verir.
3. Uç noktaları düzlemde $a$ ve $b$ olan her serbest parça için alana $\frac12 (a_1 b_2 - a_2 b_1)$ ekleyin.
:::

```go file=examples/N13/kakeya/kakeya.go region=union
cuts = cuts[:0]
for j, other := range ts {
    if lo, hi := covered(p, d, other, j < i); j != i && lo < hi {
        cuts = append(cuts, [2]float64{lo, hi})
    }
}
sort.Slice(cuts, func(a, b int) bool { return cuts[a][0] < cuts[b][0] })
end := 0.0
for _, c := range append(cuts, [2]float64{1, 1}) {
    if c[0] > end { // the part from end to c[0] is on the boundary
        area += cross(along(p, d, end), along(p, d, c[0])) / 2
    }
    end = math.Max(end, c[1])
}
```

::: example ex:hkk-union (Elle iki üçgen)
$T_1$'in köşeleri $(0, 0)$, $(2, 0)$, $(0, 2)$ olsun ve $T_2$, $T_1$'in sola doğru $1$ birim taşınmışı olsun. Kesişimin köşeleri $(0, 0)$, $(1, 0)$, $(0, 1)$'dir, dolayısıyla birleşimin alanı $2 + 2 - \frac12 = \frac72$'dir. Şimdi algoritmayı izleyin.

$y = 0$ doğrusu üzerindeki kenarlar $0$ ekler, çünkü $0$'dan geçen bir doğru üzerindeki noktalar için $a_1 b_2 - a_2 b_1 = 0$'dır. Aynısı $T_1$'in $x = 0$ doğrusu üzerindeki kenarı için de doğrudur. $T_1$'in $(2, 0)$'dan $(0, 2)$'ye kenarı $T_2$ ile kesişmez ve $\frac12 (2 \cdot 2 - 0) = 2$ ekler. $T_2$'nin $(1, 0)$'dan $(-1, 2)$'ye kenarı $t \in [0, \frac12]$ için $T_1$'in içindedir. Serbest parçası $(0, 1)$'den $(-1, 2)$'ye gider ve $\frac12 (0 \cdot 2 - 1 \cdot (-1)) = \frac12$ ekler. $T_2$'nin $(-1, 2)$'den $(-1, 0)$'a kenarı serbesttir ve $\frac12 (0 + 2) = 1$ ekler. Toplam $2 + \frac12 + 1 = \frac72$'dir.
:::

Sonuç, yuvarlama hataları dışında kesindir. $N$ üçgen için maliyet $O(N^2 \log N)$'dir ve $1024$ üçgenli $k = 10$ durumu birkaç saniye sürer. Ağacın kendisi, @thm:hkk-perron teoreminin adımları üzerinde kısa bir döngüdür.

::: algorithm alg:hkk-tree (Perron'un ağacı)
Girdi: bir üçgen ve $[\frac12, 1)$'de $\alpha_1, \dots, \alpha_k$ oranları. Uzunluklar tabanın katlarıdır.

1. Tabanı $2^k$ parçaya kesin. Her ince üçgen, kalbinin tabanı $\beta = 2^{-k}$ olan bir gruptur. Bütün ötelemeler $0$'dır.
2. $i = 1, \dots, k$ için: grupları ikişer ikişer birleştirin. Sağ grubun her üçgenini, kalbinin tabanı sol kalbin başlangıcının $\beta - 2(1 - \alpha_i)\beta$ sağında başlayacak biçimde öteleyin. Sonra $\beta$'nın yerine $2\alpha_i\beta$ koyun.
3. İnce üçgenleri ötelemeleriyle birlikte döndürün.
:::

@fig:hkk-area alanları sınırlarla karşılaştırır. Eşit $\alpha_k$ oranları için alan, ispatın sınırının biraz altındadır, çünkü bazı kulaklar örtüşür. @exr:hkk-best-ratio alıştırmasının $\alpha_i = \frac{k + 2 - i}{k + 3 - i}$ oranları kalbin yüksekliğini her adımda aynı $\frac{1}{k+2}$ uzunluğunda alçaltır. Onlar için hesaplanan alan, yuvarlama hataları dışında, $\frac{2}{k+2} |T|$'dir, dolayısıyla burada kulaklar örtüşmez. $\frac{2}{k+2}$ sayısı sınırın en küçük değeridir, ama alanın en küçük değeri değildir. Başka oranlar biraz daha küçük bir alan verir, çünkü bazı kulaklar örtüşür. $k = 3$ ve $\frac23$, $\frac78$, $\frac23$ oranları için alan $\frac{1553}{3888} |T| = 0.3994 \, |T|$'dir ve bu $\frac25 |T|$'den küçüktür (@exr:hkk-search).

::: figure fig:hkk-area {fig=n13-hkk-area width=0.85}
$2 \le k \le 10$ için ağacın alanı, $|T|$'nin katları olarak. Halkalar $\alpha = \alpha_k$ ile @eq:hkk-perron sınırıdır, koyu noktalar bu oran için hesaplanan alandır. Açık renkli noktalar, @exr:hkk-best-ratio alıştırmasının oranlarıyla hesaplanan alandır. Bunlar $\frac{2}{k+2}$ eğrisinin (kesikli) üzerindedir.
:::

::: check chk:hkk-computing
1. Bir üçgenin, başka bir üçgenin içinde kalan bir kenarı alana neden hiçbir şey eklemez?
2. $k = 10$ olan ağacın kaç kenarı vardır ve 1. adım en çok kaç aralık hesaplar?
:::
