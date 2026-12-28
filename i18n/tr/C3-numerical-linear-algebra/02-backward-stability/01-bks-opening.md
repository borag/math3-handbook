---
title: Bir varyansı hesaplamanın iki yolu
source: content/C3-numerical-linear-algebra/02-backward-stability/01-bks-opening.md
source_hash: "175a2b6c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$10^8 + 4$, $10^8 + 7$, $10^8 + 13$ ve $10^8 + 16$ sayılarının aritmetik ortalaması $m = 10^8 + 10$, sapmaları ise $-6$, $-3$, $3$ ve $6$'dır. Buna göre örneklem varyansı $s^2 = (36 + 9 + 9 + 36)/3 = 30$ olur. İki ders kitabı formülü bu değeri verir:
$$ s^2 = \frac{1}{n - 1} \sum_{i = 1}^{n} (x_i - m)^2 = \frac{1}{n - 1} \Bigl( \sum_{i = 1}^{n} x_i^2 - n m^2 \Bigr) . $$ {#eq:bks-variance}
İlk formül veriler üzerinden iki geçiş ister: biri $m$ için, biri sapmalar için. İkinci formül tek geçiş ister, çünkü $x_i$ ile $x_i^2$ değerlerini aynı anda toplayabilir. Çift duyarlıkta iki geçiş 30 verir. Tek geçiş $29.333\ldots$ verir ve veriler $10^9$ değerine kaydırılınca $-170.67$ verir, yani negatif bir varyans. C1 bu örnekle @sec:flp-cancellation içinde karşılaştı ve nedeni yıkıcı sadeleşme olarak gösterdi: $\sum x_i^2$ ile $n m^2$ ilk 15 basamakta aynıdır.

Formül aynıdır ama algoritma aynı değildir. Bu bölüm farkı anlatır. Bir algoritmanın hangi hataları yaptığını, bunların nasıl ölçüleceğini ve verinin hangilerini açıklayabileceğini sorar. İkinci formülün cevabı, $x$'e yakın hiçbir verinin varyansı değildir, çünkü hiçbir verinin varyansı negatif olamaz. Verilen veriye yakın bir verinin kesin sonucu olan cevaba geriye doğru kararlı denir ve bu fikir sayısal doğrusal cebirin ana aracıdır. İlk formül bu katı anlamda geriye doğru kararlı değildir ama bu veriler için bağıl hatası küçüktür [@chan1983].

## Üçüncü bir algoritma

Veriyi bir akış olarak yalnızca bir kez gören bir program iki geçişi kullanamaz. B. Welford, bağıl hatası aşağıdaki @eq:bks-variance-kappa koşul sayısının yaklaşık $u$ katı olan tek geçişli bir güncelleme buldu [@welford1962]. $m_k$, $x_1, \dots, x_k$ değerlerinin aritmetik ortalaması olsun ve $S_k = \sum_{i \le k} (x_i - m_k)^2$ olsun; böylece $s^2 = S_n/(n - 1)$ olur.

::: proposition prop:bks-welford (Welford güncellemesi)
$m_1 = x_1$ ve $S_1 = 0$ olsun. $k = 2, \dots, n$ için $d_k = x_k - m_{k - 1}$ olsun. O zaman
$$ m_k = m_{k - 1} + \frac{d_k}{k} , \qquad S_k = S_{k - 1} + d_k (x_k - m_k) = S_{k - 1} + \frac{k - 1}{k} d_k^2 . $$ {#eq:bks-welford}
:::

::: proof
$m_k$ formülü $k m_k = (k - 1) m_{k - 1} + x_k$ eşitliğinden çıkar. Sonra $x_k - m_k = d_k - d_k/k = \frac{k - 1}{k} d_k$ olur ve bu, $S_k$'nin ikinci biçimini verir. Her $a$ sayısı ve aritmetik ortalaması $m_k$ olan her $k$ sayı için $\sum_{i \le k} (x_i - a)^2 = S_k + k (m_k - a)^2$ olur, çünkü $2 (m_k - a) \sum_{i \le k} (x_i - m_k)$ çapraz terimi 0'dır. $a = m_{k - 1}$ alın. Sol taraf $S_{k - 1} + d_k^2$ olur, çünkü ilk $k - 1$ terimin aritmetik ortalaması $m_{k - 1}$'dir. Böylece $S_k = S_{k - 1} + d_k^2 - k (d_k/k)^2 = S_{k - 1} + \frac{k - 1}{k} d_k^2$ bulunur.
:::

::: lean prop:bks-welford
:::

Güncelleme, veriler aritmetik ortalamalarına yakınken küçük olan $d_k$ sapmalarıyla çalışır. $x_i^2$ gibi büyük sayıları hiç oluşturmaz. Üç algoritma `fpa` paketindedir ve `TestVariance` testi yukarıdaki sayıları yeniden üretir: tek geçiş için 30, $29.333\ldots$ ve $-170.67$; iki geçiş ve Welford güncellemesi için 30.

::: algorithm alg:bks-variance (Varyans için Welford güncellemesi)
1. $m \leftarrow 0$, $S \leftarrow 0$
2. $k = 1, \dots, n$ için:
3. | $d \leftarrow x_k - m$
4. | $m \leftarrow m + d/k$
5. | $S \leftarrow S + d (x_k - m)$
6. $m$ ve $s^2 = S/(n - 1)$ değerlerini döndürün
:::

```go file=examples/C3/fpa/fpa.go region=welford
m, s := 0.0, 0.0 // the mean and the sum of squared deviations so far
for k, xk := range x {
    d := xk - m
    m += d / float64(k+1)
    s += float64(d * (xk - m))
}
return m, s / float64(len(x)-1)
```

## Varyansın koşulu

Problemin kendisi ne kadar zordur? T. Chan, G. Golub ve R. LeVeque bunu şu koşul sayısıyla ölçtü:
$$ \kappa = \frac{\lVert x \rVert_2}{\sqrt{S_n}} = \sqrt{1 + \frac{n m^2}{S_n}} , $$ {#eq:bks-variance-kappa}
[@chan1983]. $\partial S_n / \partial x_i = 2 (x_i - m)$ olduğundan, Cauchy-Schwarz eşitsizliği verinin $\varepsilon$ bağıl değişiminin, birinci mertebeden, $S_n$'yi en çok $2 \kappa \varepsilon$ bağıl miktarda değiştirdiğini gösterir. Aritmetik ortalama yayılımın yanında büyükse bu sayı büyüktür. Yukarıdaki dört sayı için $\kappa \approx 2 \cdot 10^7$ olur. Aynı yazarlar üç algoritmanın bağıl hatalarını, $n$ ile büyüyen çarpanlar farkıyla, tek geçiş için yaklaşık $\kappa^2 u$, Welford güncellemesi için $\kappa u$, iki geçiş için $u + \kappa^2 u^2$ ile sınırladı [@chan1983]. @fig:bks-variance bunları karşılaştırır.

::: figure fig:bks-variance {fig=c3-bks-variance width=0.95}
$c + z_i$ biçimindeki 1000 sayının hesaplanan varyansının bağıl hatası. Burada $z_i$ sabit rastgele sayılardır ve $c$ kayması 1'den $10^9$'a büyür. Koşul sayısı $\kappa$ yaklaşık 5'ten yaklaşık $3.5 \cdot 10^9$'a büyür. Tek geçiş kesikli $\kappa^2 u$ çizgisini izler ve $c = 10^7$'den itibaren bütün basamakları kaybeder. Welford güncellemesi noktalı $\kappa u$ çizgisinin yakınında kalır ve iki geçiş $c = 10^7$'ye kadar $u$ yakınında kalır.
:::

@fig:bks-variance bu hızları gösterir. Tek geçişin sınırı, koşul sayısının izin verdiği sınırın karesidir. Bu yüzden tek geçiş, küçük geri hatalı bir algoritmanın kaybedeceği basamakların iki katını kaybeder. Welford güncellemesi koşul sayısının söylediği kadar basamak kaybeder, fazlasını kaybetmez. İki geçiş daha az kaybeder, çünkü ilk geçiş $m$'yi neredeyse tam doğrulukla hesaplar ve ikinci geçiş küçük sapmalarla çalışır.

Bölümün geri kalanı bu sözleri kesinleştirir. @sec:bks-model aritmetik modelini ve donanım biçimlerini belirler. @sec:bks-products iç çarpımların ve matris çarpımlarının hatalarını sınırlar. @sec:bks-stability ileri, geriye doğru ve karma kararlılığı tanımlar, @sec:bks-backward-error ise $Ax = b$ sisteminin yaklaşık bir çözümünün geri hatasını hesaplar. Son iki kısım üçgen sistemleri ve düşük duyarlığı ele alır.

::: check chk:bks-opening
1. Welford güncellemesini $4$, $7$, $13$ ve $16$ sayılarına elle uygulayın ve $S_4 = 90$ olduğunu kontrol edin.
2. $10^8 + 4$, $10^8 + 7$, $10^8 + 13$ ve $10^8 + 16$ sayıları için @eq:bks-variance-kappa içindeki $\kappa$ değerini hesaplayın.
3. Bütün verilerin aynı sayıyla kaydırılması neden $s^2$'yi değiştirmez ama $\kappa$'yı değiştirir?
:::
