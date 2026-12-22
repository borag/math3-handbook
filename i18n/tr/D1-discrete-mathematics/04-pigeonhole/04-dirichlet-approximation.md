---
title: Dirichlet yaklaşım teoremi
source: content/D1-discrete-mathematics/04-pigeonhole/04-dirichlet-approximation.md
source_hash: "a1afbe44"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$22/7 = 3.142857\ldots$ kesri $\pi = 3.141592\ldots$ sayısına yakındır; hata yaklaşık $0.0013$'tür. Bir $q$ paydası için $p/q$ kesirleri aralarında $1/q$ uzaklık olacak biçimde dizilir, bu yüzden her gerçek sayıya en çok $1/(2q)$ uzaklıkta, paydası $q$ olan bir kesir vardır. $q = 7$ için bu, en çok $1/14 \approx 0.07$ hatayı güvence altına alır ve $22/7$ bundan elli kat daha iyisini yapar. Bu bir şans mı? Güvercin yuvası ilkesi, her gerçek sayı için bazı paydaların her zaman $1/(2q)$'dan çok daha iyi sonuç verdiğini gösterir.

Bir $\alpha$ gerçek sayısı ve bir $k$ tam sayısı için
$$ f_k = k\alpha - \lfloor k\alpha \rfloor $$
yazın. Bu, $k\alpha$ sayısının kesirli kısmıdır. $[0, 1)$ aralığında yer alır ve $k\alpha - f_k = \lfloor k\alpha \rfloor$ bir tam sayıdır.

::: theorem thm:dirichlet-approximation (Dirichlet yaklaşım teoremi)
$\alpha$ bir gerçek sayı ve $n \ge 1$ bir tam sayı olsun. O zaman $1 \le q \le n$ olan ve şu eşitsizliği sağlayan $p$ ve $q$ tam sayıları vardır:
$$ \lvert q\alpha - p \rvert \le \frac{1}{n + 1} . $$ {#eq:pig-dirichlet}
:::

::: lean thm:dirichlet-approximation
:::

Bu teoreme **Dirichlet yaklaşım teoremi** (Dirichlet's approximation theorem) denir. İspat, $n + 2$ sayıyı $n + 1$ kutuya koyar.

::: proof
Şu $n + 2$ sayıyı ele alın:
$$ 0 = f_0, \ f_1, \ f_2, \ \dots, \ f_n, \ 1 . $$
Bunların her biri, $0 \le k \le n$ olan bir $k$ tam sayısı ve bir $p_k$ tam sayısı için $k\alpha - p_k$ biçimindedir: $f_k$ sayısı $k\alpha - \lfloor k\alpha \rfloor$'dir ve $1 = 0 \cdot \alpha - (-1)$'dir. Hepsi $[0, 1]$ aralığındadır. $[0, 1]$ aralığını şu $n + 1$ kutuya bölün:
$$ \Bigl[0, \frac{1}{n+1}\Bigr), \ \Bigl[\frac{1}{n+1}, \frac{2}{n+1}\Bigr), \ \dots, \ \Bigl[\frac{n}{n+1}, 1\Bigr] , $$
her birinin uzunluğu $1/(n + 1)$'dir. @thm:pigeonhole gereğince $n + 2$ sayıdan ikisi aynı kutuda yer alır, bu yüzden aralarındaki uzaklık en çok $1/(n + 1)$'dir.

Bu iki sayı 0 ve 1 değildir, çünkü 0 ilk kutuda, 1 ise son kutudadır ve $n \ge 1$ olduğundan bu kutular farklıdır. Demek ki iki sayı $k \ne l$ olmak üzere $k\alpha - p_k$ ve $l\alpha - p_l$'dir. $k > l$ olsun ve $q = k - l$, $p = p_k - p_l$ yazın. O zaman $1 \le q \le n$ ve
$$ \lvert q\alpha - p \rvert = \bigl\lvert (k\alpha - p_k) - (l\alpha - p_l) \bigr\rvert \le \frac{1}{n + 1} . $$
:::

@eq:pig-dirichlet eşitsizliğini $q$'ya bölün: $p/q$ kesri $\lvert \alpha - p/q \rvert \le 1/(q(n + 1))$ eşitsizliğini sağlar. $q \le n < n + 1$ olduğundan bu değer $1/q^2$'den küçüktür. Yani hata, $1/q$ aralığının kendisi kadar değil, en çok kabaca onun karesi kadardır.

$\alpha = \pi$ ve $n = 7$ için sekiz sayı $f_0, \dots, f_7$ yaklaşık olarak $0, 0.14, 0.28, 0.42, 0.57, 0.71, 0.85, 0.99$ değerlerindedir. 1 ile birlikte bunlar, uzunluğu $1/8$ olan sekiz kutudaki dokuz sayıdır ve aynı kutuda bulunan iki sayı $f_7 \approx 0.991$ ve $1$'dir. Burada $f_7 = 7\pi - 21$ olduğundan ispat $q = 7$, $p = 22$ ve $\lvert 7\pi - 22 \rvert \approx 0.0088 \le 1/8$ sonucunu verir.

@fig:dirichlet-circle içindeki resim ispata ikinci bir bakış sunar. $[0, 1]$ aralığını uzunluğu 1 olan bir çembere bükün, böylece 0 ve 1 tek bir nokta olsun. $f_0, \dots, f_n$ olan $n + 1$ nokta çemberi toplam uzunluğu 1 olan $n + 1$ yaya böler, bu yüzden @prop:pig-average gereğince bir yayın uzunluğu en çok $1/(n + 1)$'dir. O yayın iki ucu daha önceki $p$ ve $q$ değerlerini verir.

::: figure fig:dirichlet-circle {fig=d1-dirichlet-circle width=0.5}
$k = 0, \dots, 7$ için $k\pi$ sayılarının kesirli kısımları $f_k$, uzunluğu 1 olan bir çember üzerinde, üstten başlayıp saat yönünde. Çentikler çemberi uzunluğu $1/8$ olan sekiz yaya böler. $k = 0$ ve $k = 7$ noktaları en yakın ikilidir ve aralarındaki uzaklık $\lvert 7\pi - 22 \rvert \approx 0.0088$'dir.
:::

İspat bir algoritma da verir: sayıları hesaplayın, her birini kutusuna koyun ve ikinci kez bir sayı düşen ilk kutuda durun. `examples/D1/lis` içindeki program bunu yapar; testi, birkaç $\alpha$ sayısı ve $n \le 300$ olan tüm $n$ değerleri için sınırı kontrol eder ve $\pi$ ile $n = 10$ için $22/7$'yi bulur.

```go file=examples/D1/lis/lis.go region=dirichlet
type point struct{ q, p int } // the number q*alpha - p in [0, 1]
box := make([]*point, n+1)
put := func(x float64, pt point) (int, int, bool) {
    b := min(int(x*float64(n+1)), n) // the box [b/(n+1), (b+1)/(n+1)), and 1 goes in the last box
    if old := box[b]; old != nil {
        dq, dp := pt.q-old.q, pt.p-old.p
        if dq < 0 {
            dq, dp = -dq, -dp
        }
        return dp, dq, true
    }
    box[b] = &pt
    return 0, 0, false
}
if p, q, ok := put(1, point{0, -1}); ok {
    return p, q
}
for k := 0; k <= n; k++ {
    fl := math.Floor(float64(k) * alpha)
    if p, q, ok := put(float64(k)*alpha-fl, point{k, int(fl)}); ok {
        return p, q
    }
}
panic("unreachable: n + 2 numbers in n + 1 boxes")
```

## Sonsuz sayıda iyi kesir

::: corollary cor:pig-dirichlet-infinite (Sonsuz sayıda iyi kesir)
$\alpha$ bir irrasyonel sayı olsun. O zaman $p$ ve $q \ge 1$ tam sayılar olmak üzere, şu eşitsizliği sağlayan sonsuz sayıda $p/q$ kesri vardır:
$$ \Bigl\lvert \alpha - \frac{p}{q} \Bigr\rvert < \frac{1}{q^2} . $$
:::

::: proof
Bu özelliğe sahip yalnızca sonlu sayıda $r_1, \dots, r_s$ rasyonel sayısı olduğunu varsayın. $\alpha$ irrasyonel olduğundan her $i$ için $\alpha \ne r_i$'dir, bu yüzden en küçük uzaklık $\delta = \min_i \lvert \alpha - r_i \rvert$ pozitiftir. (Hiç $r_i$ yoksa $\delta = 1$ alın.) $1/(n + 1) < \delta$ olacak şekilde bir $n$ seçin. @thm:dirichlet-approximation gereğince $\lvert \alpha - p/q \rvert \le 1/(q(n+1)) < 1/q^2$ olacak şekilde $p$ ve $1 \le q \le n$ vardır, yani $p/q$ bu özelliğe sahiptir. Ama $\lvert \alpha - p/q \rvert \le 1/(n + 1) < \delta$ olduğundan $p/q$ hiçbir $r_i$ değildir. Bu bir çelişkidir.
:::

::: lean cor:pig-dirichlet-infinite
:::

$\alpha = a/b$ rasyonel sayısı için sonuç bozulur: @exr:pig-rational-dirichlet alıştırmasının gösterdiği gibi, eşitsizliği yalnızca sonlu sayıda kesir sağlar. Böylece bu sonuç irrasyonellik için bir test verir ve sayı teorisi onu bu amaçla kullanır. Mathlib, @thm:dirichlet-approximation teoremini `Real.exists_int_int_abs_mul_sub_le` olarak ifade eder.

::: check chk:pig-dirichlet
1. $\alpha = \sqrt{2}$ ve $n = 5$ alın. $f_1, \dots, f_5$ sayılarını iki basamağa kadar hesaplayın ve ispattaki gibi $p$ ile $q$'yu bulun.
2. $\lvert \sqrt{2} - 7/5 \rvert < 1/25$ ve $\lvert \sqrt{2} - 17/12 \rvert < 1/144$ olduğunu kontrol edin.
3. İspat listede neden yalnızca $f_0, \dots, f_n$ sayılarına değil, 1 sayısına da ihtiyaç duyar?
:::
