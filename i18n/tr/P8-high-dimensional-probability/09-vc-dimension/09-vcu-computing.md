---
title: Hesaplama
source: content/P8-high-dimensional-probability/09-vc-dimension/09-vcu-computing.md
source_hash: "c5c6cda6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{1, \ldots, n\}$ kümesinin alt kümelerinden oluşan sonlu bir sınıf için büyüme fonksiyonu ve VC boyutu sonlu sayımlardır.

::: algorithm alg:vcu-dimension (Sonlu bir sınıfın büyüme fonksiyonu ve VC boyutu)
1. girdi: $\{1, \ldots, n\}$ kümesinin alt kümelerinden oluşan, boş olmayan bir $\mathcal{A}$ sınıfı
2. $k = 0, \ldots, n$ için $\Pi(k) = 0$ olsun; ayrıca $d = 0$, $s = 0$ olsun
3. $\{1, \ldots, n\}$ kümesinin her $F$ alt kümesi için:
4. | $k = \lvert F \rvert$ olsun ve $A \in \mathcal{A}$ olmak üzere farklı $A \cap F$ kümelerini sayın; bu sayı $t$ olsun
5. | $t > \Pi(k)$ ise $\Pi(k) = t$ olsun
6. | $t = 2^k$ ise $s$'ye $1$ ekleyin ve $k > d$ ise $d = k$ olsun
7. $\Pi$'yi, $d$'yi ve parçalanan kümelerin sayısı $s$'yi döndürün
:::

Adım 4, sınıfın üzerinden $2^n$ kez geçer, bu yüzden maliyet $2^n \lvert \mathcal{A} \rvert$ mertebesindedir. Boyut için $2^{\lvert F \rvert} \le \lvert \mathcal{A} \rvert$ koşulunu sağlayan $F$ kümelerine bakmak yeterlidir, çünkü daha küçük bir sınıf $F$'yi parçalayamaz. Düzlemin genel konumdaki on noktası ve yarı düzlemlerin bunlardan kesip ayırdığı $92$ alt küme için program $d = 3$, $\Pi(4) = 14$ ve $s = 176$ bulur. Burada en çok üç noktası olan her küme parçalanır, bu yüzden $s$, @eq:vcu-sauer içindeki toplamın tamamıdır. @lem:vcu-pajor yalnızca $s \ge 92$ olmasını ister.

## En büyük hata

Yarı doğrular ve $[0, 1]$ üzerindeki düzgün dağılım için $F_N(t) - t$ fonksiyonu örneklem noktalarında yukarı sıçrar ve bu noktaların arasında azalır. Bu yüzden en büyük değeri bir örneklem noktasındadır, infimumu ise bir örneklem noktasındaki soldan limittir (ya da $0$'dır).

```go file=examples/P8/vc/vc.go region=halfline
// HalfLineError returns the supremum over t of |F_n(t) - t|, where F_n(t) is
// the share of the points xs of [0, 1] in (-infinity, t]. It sorts xs.
func HalfLineError(xs []float64) float64 {
    slices.Sort(xs)
    n, worst := float64(len(xs)), 0.0
    for i, x := range xs {
        worst = max(worst, float64(i+1)/n-x, x-float64(i)/n)
    }
    return worst
}
```

Yarı düzlemler ve $\mathbb{R}^2$ üzerindeki standart Gauss dağılımı için $\{x : \langle u, x \rangle > t\}$ kümesinin olasılığı, $\lvert u \rvert = 1$ olmak üzere, yalnızca $t$'ye bağlıdır. Örneklemin belirli bir alt kümesini sabit tutalım, onu kesip ayıran bütün yarı düzlemleri alalım ve en büyük ya da en küçük $t$'yi arayalım. $u$'yu sabit tutarsak en iyi doğru bir $p$ örneklem noktasından geçer, dolayısıyla $t = \langle u, p \rangle$ olur. Şimdi doğruyu $p$ etrafında döndürelim. En iyi yönde ya $u$, $p$'ye paraleldir ya da doğru ikinci bir örneklem noktasına rastlar. Bu yüzden iki örneklem noktasından geçen doğrulara ve bir $p$ noktasından geçip $p$'ye dik olan doğrulara bakmak yeterlidir. `HalfPlaneError` fonksiyonu bunu $N^2 \log N$ mertebesinde bir maliyetle yapar. @exr:vcu-table bir tablo ister.

## Bir örneklemden Rademacher ortalamaları

@def:vcu-rademacher içindeki $r(\mathcal{F}(X))$ sayısı yalnızca örneklemi ve işaretleri içerir. Bu yüzden bir program onu, işaretlerin birçok çekilişi üzerinden bir ortalama olarak kestirebilir. $\lvert f \rvert \le 1$ ise bir işaret supremumu en çok $\frac2N$ kadar değiştirir, dolayısıyla @prop:mart-azuma gereğince büyük $N$ için tek bir çekiliş bile ortalamaya yakındır. Düzlem üzerinde standart Gauss dağılımlı $100$ nokta ve bütün yarı düzlemler için, işaretlerin $1000$ çekilişi üzerinden ortalama $0.130$'dur. @eq:vcu-one-sided ile $c(100) = 9902$ alınarak elde edilen sınır $0.429$'dur.

Demek ki bir kullanıcı, hata için bir sınırı verilerden hesaplayabilir. Bu fikir Vladimir Koltchinskii'ye [@koltchinskii2001] ve Peter Bartlett ile Shahar Mendelson'a [@bartlettmendelson2002] aittir.

::: proposition prop:vcu-data (Verilerden bir sınır) {lean="none: Mathlib has no Rademacher complexity"}
$\mathcal{F}$ supremum kuralına uysun, $0 \le f \le 1$ koşulu her $f \in \mathcal{F}$ için sağlansın ve $0 < \delta < 1$ olsun. O zaman en az $1 - \delta$ olasılıkla şu geçerlidir:
$$ \sup_{f \in \mathcal{F}} (P_N f - Pf) \le 2 \, r(\mathcal{F}(X)) + 3 \sqrt{\frac{2 \log(2/\delta)}{N}} . $$ {#eq:vcu-data}
:::

::: proof
$t = \sqrt{2 \log(2/\delta)/N}$ koyalım, böylece $e^{-Nt^2/2} = \frac\delta2$ olur. @prop:vcu-tail ve @thm:vcu-symmetrization gereğince sol taraf, en çok $\frac\delta2$ olasılıklı bir durum dışında, $2R_N(\mathcal{F}) + t$'den küçüktür. Bir $X_i$ noktasının değişmesi $r(\mathcal{F}(X))$'i en çok $\frac1N$ kadar değiştirir. Bu yüzden @prop:mart-azuma, en çok $\frac\delta2$ olasılıklı bir durum dışında, $r(\mathcal{F}(X)) > R_N(\mathcal{F}) - t$ verir. Her iki olayın dışında sol taraf en çok $2r(\mathcal{F}(X)) + 3t$'dir.
:::

Bu sınır VC boyutuna gerek duymaz ve $P$ dağılımına uyum sağlar.

::: check chk:vcu-computing
1. @alg:vcu-dimension, $\{1, 2, 3\}$ kümesinin bütün alt kümelerinin sınıfı için ne döndürür?
2. $0.2$, $0.5$ ve $0.9$ noktaları için `HalfLineError` sonucunu hesaplayın.
3. @eq:vcu-data içindeki son terim $N = 10\,000$ ve $\delta = 0.05$ için ne kadar büyüktür?
:::
