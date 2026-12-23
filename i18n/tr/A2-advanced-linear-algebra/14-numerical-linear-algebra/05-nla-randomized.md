---
title: Rastgele yöntemler
source: content/A2-advanced-linear-algebra/14-numerical-linear-algebra/05-nla-randomized.md
source_hash: "2e3258de"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Eckart ve Young teoremi (@thm:eckart-young) gereğince, $m \times n$ boyutlu bir $A$ matrisine rankı $k$ olan en iyi yaklaşım onun SVD'sinden gelir ve 2-normundaki hatası $\sigma_{k + 1}$'dir. Tam bir SVD yaklaşık $mn^2$ işleme mal olur; $A$'nın milyonlarca satırı varsa ve yalnızca $k = 20$ terim istiyorsak bu çok fazladır. A1, @exr:svd-randomized alıştırmasında daha hızlı bir yolla karşılaşmıştı. Burada bu yolun neden işe yaradığını görüyoruz.

Fikir, $A$'nın görüntüsünden örnek almaktır. Elemanları bağımsız standart normal dağılımlı, $n \times \ell$ boyutlu bir $\Omega$ matrisi çekin; burada $p$ küçük bir fazla örnekleme sayısı olmak üzere $\ell = k + p$ olsun. Sonra $Y = A \Omega$ matrisini kurun. Bu matrisin sütunları, $A$'nın sütunlarının rastgele doğrusal bileşimleridir ve $A$'nın en çok uzattığı yönlere doğru eğilim gösterirler. $Q$, sütunları ortonormal olan ve sütun uzayı $Y$'ninkiyle aynı olan $m \times \ell$ boyutlu bir matris olsun. O zaman $A \approx Q Q^{\mathsf T} A$ olur ve küçük, $\ell \times n$ boyutlu $B = Q^{\mathsf T} A = \tilde{U} \Sigma V^{\mathsf T}$ matrisinin SVD'si $A \approx (Q \tilde{U}) \Sigma V^{\mathsf T}$ yaklaşımını verir. Maliyet, $A$ ile iki çarpım ve ek olarak $O((m + n) \ell^2)$ işlemdir.

```go file=examples/A2/rsvd/rsvd.go region=range
n := len(a[0])
omega := make(svd.Matrix, n) // n x l, independent N(0, 1) entries
for i := range omega {
    omega[i] = make([]float64, l)
    for j := range omega[i] {
        omega[i][j] = rng.NormFloat64()
    }
}
y := orth(mul(a, omega)) // l samples of the range of a
at := svd.Transpose(a)
for step := 0; step < q; step++ { // y = orth(a a^T y)
    y = orth(mul(a, orth(mul(at, y))))
}
```

::: proposition prop:nla-range-exact (Kesin rank) {lean="none: the statement uses a random matrix with independent standard normal entries, and Mathlib has no theorem on the rank of such a matrix"}
$A$'nın rankı $k$ ise ve $\Omega$, elemanları bağımsız standart normal dağılımlı $n \times k$ boyutlu bir matris ise, 1 olasılıkla $A \Omega$'nın sütun uzayı $A$'nın sütun uzayına eşittir ve $Q Q^{\mathsf T} A = A$ olur.
:::

::: proof
$U_k$ matrisi $m \times k$, $V_k$ matrisi $n \times k$ boyutlu olmak üzere $A = U_k \Sigma_k V_k^{\mathsf T}$ indirgenmiş SVD'sini yazın. O zaman $A \Omega = U_k \Sigma_k (V_k^{\mathsf T} \Omega)$ olur. $V_k$'nin sütunları ortonormal olduğundan, $k \times k$ boyutlu $V_k^{\mathsf T} \Omega$ matrisinin elemanları yine bağımsız standart normal dağılımlıdır. Bu matrisin determinantı, bu elemanların sıfır olmayan bir polinomudur, bu yüzden 0 olasılıkla sıfır olur. Yani $V_k^{\mathsf T} \Omega$ tersinirdir ve $A \Omega$ matrisinin sütun uzayı, $U_k$'nin sütun uzayına, yani $A$'nınkine eşittir. O zaman $QQ^{\mathsf T}$ bu uzay üzerine ortogonal izdüşümdür ve $A$'nın her sütununu sabit bırakır.
:::

Tam ranklı olup tekil değerleri hızla azalan bir matris, rankı $k$ olan bir matrise yakındır ve aynı örnekleme bu durumda da hemen hemen işe yarar. N. Halko, P.-G. Martinsson ve J. Tropp, [@halko2011], Teorem 10.6'da, $p \ge 2$ için rastgele $\Omega$ üzerinden alınan ortalama hatanın şu eşitsizliği sağladığını ispatladı:
$$ \mathbb{E} \, \lVert A - Q Q^{\mathsf T} A \rVert_2 \le \left( 1 + \sqrt{\frac{k}{p - 1}} \right) \sigma_{k + 1} + \frac{e \sqrt{k + p}}{p} \left( \sum_{j > k} \sigma_j^2 \right)^{1/2} . $$ {#eq:nla-halko}
Bu yüzden, $\sum_{j > k} \sigma_j^2$ kuyruğu büyük olmadıkça, birkaç fazladan örnek hatayı mümkün olan en iyi değer olan $\sigma_{k + 1}$'in ılımlı bir katı içine getirir. Tekil değerler yavaş azalıyorsa $q$ kuvvet adımı yardımcı olur: $A$ yerine $(A A^{\mathsf T})^q A$ matrisinden örnek alın. Bu matrisin tekil değerleri $\sigma_j^{2q + 1}$ olur, bu yüzden kuyruk çok daha hızlı küçülür. Her kuvvet adımı iki çarpım daha gerektirir ve kod, küçük tekil değerlerin yuvarlama yüzünden kaybolmaması için bu çarpımların arasında ortonormalleştirme yapar. @fig:nla-rsvd-error içindeki resim, $k = 10$ için hatayı $p$ büyürken gösteriyor.

::: figure fig:nla-rsvd-error {fig=a2-nla-rsvd-error width=0.95}
$\sigma_j = 0.85^{j - 1}$ olan $200 \times 150$ boyutlu bir matris, $k = 10$ hedef rankı ve $p$ fazla örneklemesi için $\lVert A - QQ^{\mathsf T} A \rVert_2$ hatasının $\sigma_{11}$'e oranı; $\Omega$'nın 20 çekilişi üzerinden ortalama. Noktalar: kuvvet adımı yok. Daireler: bir kuvvet adımı. Kesikli çizgi: @eq:nla-halko sınırı. Düz çizgi: $\sigma_{k + p + 1} / \sigma_{11}$, yani herhangi $k + p$ sütunla elde edilebilecek en küçük hata.
:::

Bu kısımdaki yöntemler, kesin olarak değil, yüksek olasılıkla doğru olan bir cevap verir. Hata, işlem bittikten sonra ucuz yoldan kestirilebilir: birkaç rastgele $\omega$ vektörü daha için $(I - QQ^{\mathsf T}) A \omega$ normlarına bakılır. Böylece bir program kendi cevabını kontrol edebilir ve gerekirse daha fazla örnek çekebilir.

::: check chk:nla-randomized
1. $10^6 \times 10^4$ boyutlu bir matrisin rankı 30'dur. @prop:nla-range-exact önermesi için kaç rastgele örnek gerekir?
2. $\ell$ sütunlu hiçbir $Q$ seçimi, neden $\lVert A - QQ^{\mathsf T} A \rVert_2$ değerini $\sigma_{\ell + 1}$'den küçük yapamaz?
3. $A$'nın tekil değerleri $1, 0.9, 0.8$ ise $(A A^{\mathsf T})^2 A$'nın tekil değerleri nelerdir?
:::
