---
title: "Yakınsak alt dizisi olmayan sınırlı diziler"
source: content/N7-functional-analysis/07-weak-topologies/01-wtop-examples.md
source_hash: "a022c97d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^m$ içinde her sınırlı dizinin yakınsak bir alt dizisi vardır (@prop:cpt-rm-sequential). Analizin büyük bir kısmı bu olguya dayanır: kapalı ve sınırlı bir küme üzerindeki sürekli bir fonksiyonun bir minimumu vardır ve bir denklemin yaklaşık bir çözümü limitte kesin bir çözüm verir. Sonsuz boyutlu bir normlu uzayda kapalı birim yuvar kompakt değildir (@cor:nsp-compact-ball) ve bu kısım geriye ne kaldığını gösterir.

## Ortonormal diziler

::: proposition prop:wtop-orthonormal (Ortonormal diziler)
$(e_n)$, bir $H$ Hilbert uzayında ortonormal bir dizi olsun.

1. $n \ne m$ için $\lVert e_n - e_m \rVert = \sqrt2$ olur, dolayısıyla $(e_n)$'nin hiçbir alt dizisi normda yakınsamaz.
2. Her $y \in H$ için $\langle e_n, y \rangle \to 0$ olur. Demek ki her $f \in H^*$ için $f(e_n) \to 0$'dır.
:::

::: proof
$n \ne m$ için Pisagor teoremi gereğince $\lVert e_n - e_m \rVert^2 = \lVert e_n \rVert^2 + \lVert e_m \rVert^2 = 2$'dir. Yakınsak bir alt dizi bir Cauchy dizisi olurdu, oysa terimlerinin birbirine uzaklığı $\sqrt2$'dir. Bessel eşitsizliği (@prop:hilb-bessel) gereğince $\sum_n |\langle e_n, y \rangle|^2 \le \lVert y \rVert^2$ olur. Yakınsak bir serinin terimleri $0$'a yakınsar, dolayısıyla $\langle e_n, y \rangle \to 0$'dır. Her $f \in H^*$, bir $y \in H$ için $f(x) = \langle y, x \rangle$'tir (@thm:hilb-riesz-frechet).
:::

::: lean prop:wtop-orthonormal
:::

$\langle e_n, y \rangle$ sayıları, $y$'nin ortonormal sistemdeki katsayılarıdır. 2\. madde, $H$'nin bir vektörünün katsayılarının $0$'a yakınsadığını söyler ve hız $y$'ye bağlıdır. $\ell^2$ içinde $y_k = 1/k$ için, @fig:wtop-opening içindeki gibi, $\langle e_n, y \rangle = 1/n$'dir. $y_k = 1/(\sqrt{k} \log(k + 1))$ için azalma daha yavaştır ve tek bir hız bütün $y$'ler için geçerli olmaz.

Bir bilgisayar yalnızca sonlu sayıda koordinat görür. Sıradaki algoritma, $\ell^2$ içindeki eşleşmeleri her vektörün ilk $N$ koordinatıyla hesaplar.

::: algorithm alg:wtop-pairings (Sabit bir vektörle eşleşmeler)
1. girdi: vektörlerin $m$ sayısı, koordinatların $N$ sayısı, $x_1, \dots, x_m$ vektörlerinin $x_n(k)$ koordinatları ve $y_1, \dots, y_N$
2. $n = 1, \dots, m$ için $p_n = \sum_{k=1}^{N} x_n(k) \, y_k$ değerini döndürün
:::

```go file=examples/N7/weak/weak.go region=pairings
p := make([]float64, m)
for n := 1; n <= m; n++ {
    s := 0.0
    for k := 1; k <= len(y); k++ {
        s += x(n, k) * y[k-1]
    }
    p[n-1] = s
}
```

$x_n = e_n$ ve $n \le N$ için algoritma kesin olarak $p_n = y_n$ döndürür. Kısım 7.3'ün $\frac1n (e_1 + \dots + e_n)$ ortalamaları için $\frac1n (y_1 + \dots + y_n)$ döndürür ve bu da $0$'a yakınsar.

::: example ex:wtop-sin (Hızlı salınımlar)
$L^2[0, 2\pi]$ içinde $\sin(n x)/\sqrt{\pi}$ fonksiyonları ortonormal bir dizi oluşturur. @prop:wtop-orthonormal gereğince her $g \in L^2[0, 2\pi]$ için $\int_0^{2\pi} g(x) \sin(n x) \, dx \to 0$ olur. $g(x) = x$ için kısmi integrasyon şunu verir:
$$ \int_0^{2\pi} x \sin(n x) \, dx = \Big[ -\frac{x \cos(n x)}{n} \Big]_0^{2\pi} + \frac1n \int_0^{2\pi} \cos(n x) \, dx = -\frac{2\pi}{n} . $$
@fig:wtop-sin içindeki resim bu fonksiyonların üçünü ve bu integralleri gösteriyor. Her $\sin(n x)$'in normu $\sqrt{\pi}$'dir. Büyük $n$ için, $g$ bir periyot boyunca az değiştiğinden, pozitif ve negatif parçaları sabit bir $g$'ye karşı neredeyse birbirini götürür.
:::

::: figure fig:wtop-sin {fig=n7-wtop-sin width=0.95}
Solda: $[0, 2\pi]$ üzerinde $n = 1$, $4$ ve $16$ için $\sin(n x)$. Sağda: $n = 1, \dots, 20$ için, $1/n$ gibi $0$'a yakınsayan $\int_0^{2\pi} x \sin(n x) \, dx$ integralleri.
:::

## $c_0$ içinde birim vektörlerin toplamları

$c_0$ içinde $s_n = e_1 + \dots + e_n = (1, \dots, 1, 0, 0, \ldots)$ olsun. Her $f \in c_0^*$, bir $a \in \ell^1$ için $f(x) = \sum_k a_k x_k$'dir (@sec:bop-dual). Demek ki şu geçerlidir:
$$ f(s_n) = a_1 + \dots + a_n \to \sum_{k = 1}^\infty a_k , $$ {#eq:wtop-sums-c0}
ve $f(s_n)$ sayıları her $f$ için yakınsar. Ama hiçbir $s \in c_0$ bütün $a \in \ell^1$ için $f(s) = \sum_k a_k$ eşitliğini sağlamaz. $a = e_k$ ile bu, her $k$ için $s_k = 1$ verirdi, oysa $(1, 1, \ldots) \notin c_0$'dır. Limit, $c_0^* = \ell^1$ üzerinde bir fonksiyonel olarak, yani $\ell^\infty$'un, $c_0$ içinde değil ikinci dual içinde olan $\mathbf{1} = (1, 1, \ldots)$ dizisi olarak vardır. Kısım 7.6 bu örneğe geri döner.

## Plan

Bu örnekler daha zayıf bir yakınsama önerir: her $f \in X^*$ için $f(x_n) \to f(x)$ ise $x_n$, $x$'e yakınsar. Kısım 7.2, $X$'in zayıf topolojisini, yani bu yakınsamanın topolojisini tanımlar. Açık kümeleri azdır, dolayısıyla bir dizinin yakınsama şansı ve bir kümenin kompakt olma şansı daha çoktur. Kısım 7.3, kapalı dışbükey kümelerin kapalılıklarını koruduğunu gösterir. Kısım 7.4, $X^*$'ın daha da kaba olan zayıf-yıldız topolojisini tanımlar ve Kısım 7.5 Banach-Alaoglu teoremini ispatlar: $X^*$'ın kapalı birim yuvarı bu topolojiye göre kompakttır. Kısım 7.6, $X$'in kapalı birim yuvarının kendisinin ne zaman zayıf kompakt olduğunu bulur ve Kısım 7.7 kompakt dışbükey kümelerin uç noktalarını inceler.

::: check chk:wtop-examples
1. $(e_n)$, $\ell^2$'nin birim vektörleri olsun. $y = (1, -\frac12, \frac14, -\frac18, \ldots)$ için $\langle e_n, y \rangle$ değerini bulun.
2. @ex:wtop-sin örneğinde $n \ge 1$ için $\int_0^{2\pi} \sin(n x) \, dx$ ve $\int_0^{2\pi} \sin(n x)^2 \, dx$ değerlerini bulun. $\sin(n x)$, $L^2[0, 2\pi]$ normunda $0$'a yakınsar mı?
3. $a_k = (-1)^{k+1}/k$ olsun. @eq:wtop-sums-c0 içindeki $f(s_n)$'nin limitini bulun.
:::
