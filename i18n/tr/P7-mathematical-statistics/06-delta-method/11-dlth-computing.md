---
title: Hesaplama
source: content/P7-mathematical-statistics/06-delta-method/11-dlth-computing.md
source_hash: "ab74b2fd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program delta yöntemini türev için bir formül olmadan uygulayabilir. @thm:dlth-delta gereğince $\varphi(\bar X)$'in hatası neredeyse $\dot\varphi \, (X_i - \mu)$ sayılarının ortalamasıdır. $\mu$ yerine $\bar X$'i, türev yerine de bir fark bölümünü koyarız.

::: algorithm alg:dlth-delta (Sayısal türevle delta yöntemi)
Girdi: $x_1, \ldots, x_n \in \mathbb{R}^d$ satırları ve bir $\varphi$ fonksiyonu. Çıktı: kestirim ve standart hatası.

1. Satırların $m$ ortalamasını ve $\varphi(m)$ kestirimini hesaplayın.
2. Her $j$ için, küçük bir $h$ ile, $g_j = \big( \varphi(m + h e_j) - \varphi(m - h e_j) \big) / 2h$ olsun.
3. Standart hata $\frac1n \big( \sum_i (g \cdot (x_i - m))^2 \big)^{1/2}$'dir.
:::

```go file=examples/P7/asymp/asymp.go region=delta
g := make([]float64, len(m)) // the derivative of phi at the mean m
for j := range m {
    h := 1e-5 * (1 + math.Abs(m[j]))
    up, down := slices.Clone(m), slices.Clone(m)
    up[j] += h
    down[j] -= h
    g[j] = (phi(up) - phi(down)) / (2 * h)
}
sum := 0.0
for _, x := range rows {
    d := 0.0
    for j := range m {
        d += g[j] * (x[j] - m[j])
    }
    sum += d * d
}
return phi(m), math.Sqrt(sum) / float64(len(rows))
```

Hiçbir kovaryans matrisi saklanmaz. Adım 2'nin hatası, Taylor formülünden $h^2$ ve yuvarlamadan $10^{-16}/h$ mertebesindedir, dolayısıyla $10^{-5}$'e yakın bir $h$ iyidir.

## İki aralık daha

*Olabilirlik oranı.* $Q_n^L$ kestirimden önce azalıyor ve sonra artıyorsa $\{ t : Q_n^L(t) \le 3.841 \}$ kümesi bir aralıktır. `Ends` fonksiyonu bunun iki ucunu ikiye bölme yöntemiyle bulur.

*Bootstrap-t.* Veriden $B$ örneklem çekin ve her biri için, @alg:dlth-delta ile bulunan kendi standart hatasıyla $t^* = (\varphi(\bar X^*) - \varphi(\bar X))/\mathrm{se}^*$'ı hesaplayın. $\pm 1.96$'nın yerini $t^*$'ların kantilleri alır. Üst kantil alt ucu verir.

```go file=examples/P7/asymp/asymp.go region=bootstrap
t, star := make([]float64, B), make([][]float64, len(rows))
for i := range t {
    for j := range star {
        star[j] = rows[rng.IntN(len(rows))]
    }
    e, s := Delta(star, phi)
    t[i] = (e - est) / s
}
slices.Sort(t)
k := int(alpha / 2 * float64(B))
return est - t[B-1-k]*se, est - t[k]*se
```

::: example ex:dlth-three-intervals (Bir korelasyon için dört aralık)
Bir korelasyon için satırlar $(x, y, x^2, y^2, xy)$'dir ve $\varphi$, @ex:dlth-correlation örneğindekidir. Normal çiftler için, sabit bir $\rho$ için en iyi ortalamalar ve varyanslar elle bulunabilir ve $Q_n^L(\rho) = n \ln \frac{(1 - \rho r)^2}{(1 - \rho^2)(1 - r^2)}$'dir. $50$ normal çift simüle eder ve bunları, tam olarak $r = 0.6$ olacak biçimde, doğrusal bir dönüşümle düzeltiriz.

| Yöntem | Aralık | Normal çiftler gerekir mi? |
| --- | --- | --- |
| delta yöntemi, standart hata $0.0900$ | $(0.424, 0.776)$ | hayır |
| olabilirlik oranı | $(0.392, 0.750)$ | evet |
| bootstrap-t, $B = 4000$ | $(0.367, 0.782)$ | hayır |
| Fisher'in logaritması | $(0.386, 0.753)$ | evet |

Birinci aralık $0.6$ etrafında simetriktir, ama $r$'nin dağılımı çarpıktır (@fig:dlth-correlation). Öteki üçü sola doğru daha uzağa gider. Olabilirlik oranı, bir ölçek seçmeden Fisher'in aralığına yaklaşır. En geniş olan, bootstrap-t aralığıdır.
:::

Birinci ve üçüncü yöntem ölçeğe bağlıdır: $z(\varphi)$'den başlarsak başka aralıklar verirler. Olabilirlik oranı ölçeğe bağlı değildir (@exr:dlth-invariance).

::: check chk:dlth-computing
1. @alg:dlth-delta, $d = 1$ ve $\varphi(x) = x$ için ne döndürür?
2. $t^*$'ın üst kantili neden aralığın alt ucunu verir?
3. Bootstrap-t yöntemi $d = 5$ ve $B = 4000$ için $\varphi$'yi kaç kez hesaplar?
:::
