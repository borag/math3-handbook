---
title: "Ortonormal tabanlar"
source: content/N7-functional-analysis/02-hilbert-spaces/05-hilb-orthonormal.md
source_hash: "ccddbdc9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\ell^2$ içinde $e_1, e_2, \ldots$ birim vektörleri ortonormaldir ve her $x \in \ell^2$, $x_k = \langle e_k, x \rangle$ olmak üzere $\sum_k x_k e_k$ toplamıdır. $x = (2^{-k})_{k \ge 1}$ için $S_N = \sum_{k \le N} 2^{-k} e_k$ kısmi toplamının hatası şudur:
$$ \lVert x - S_N \rVert^2 = \sum_{k > N} 4^{-k} = \frac{4^{-N}}{3} , $$
ve bu $0$'a yakınsar. $e_1$ çıkarıldığında sistem yine ortonormaldir, ama $x$'in katsayılarının karelerinin toplamı $\frac{1}{12} < \lVert x \rVert^2$ değerine düşer. Bu kısım, hangi ortonormal sistemlerin her vektörü açtığını ve her Hilbert uzayının böyle bir sistemi olduğunu gösterir.

## Bessel eşitsizliği ve seriler

Bir iç çarpım uzayındaki bir $(e_i)_{i \in I}$ ailesi için $\langle e_i, e_j \rangle$, $i = j$ iken $1$ ve $i \ne j$ iken $0$ ise aile [[orthonormal|ortonormaldir]]. $t_i \ge 0$ sayıları için $\sum_{i \in I} t_i$ toplamı, $I$'nın sonlu alt kümeleri üzerinden alınan toplamların supremumudur. Bu toplam sonlu ise en çok sayılabilir sayıda $t_i$ sıfırdan farklıdır, çünkü her $n$ için yalnızca sonlu sayıda $t_i$, $\frac1n$'den büyüktür.

::: proposition prop:hilb-bessel (Aileler için Bessel eşitsizliği)
$(e_i)_{i \in I}$, bir $H$ iç çarpım uzayında ortonormal bir aile olsun. Her $x \in H$ için şu olur:
$$ \sum_{i \in I} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2 . $$
Demek ki $\langle e_i, x \rangle$ sayılarının en çok sayılabilir sayıda olanı sıfırdan farklıdır.
:::

::: proof
Her sonlu $F \subseteq I$ kümesi için $(e_i)_{i \in F}$ listesi ortonormaldir ve @prop:cip-bessel, $\sum_{i \in F} |\langle e_i, x \rangle|^2 \le \lVert x \rVert^2$ verir. @prop:cip-bessel ispatı gerçek skalerler için de geçerlidir. $F$ üzerinden supremum alın.
:::

::: lean prop:hilb-bessel
:::

Şimdi bir Hilbert uzayında $\sum c_k e_k$ serisinin toplamını inceliyoruz.

::: lemma lem:hilb-series (Ortogonal seriler)
$(e_k)_{k \ge 1}$, bir $H$ Hilbert uzayında ortonormal bir dizi ve $(c_k)$ bir skaler dizisi olsun. $\sum_k c_k e_k$ serisi $H$ içinde ancak ve ancak $\sum_k |c_k|^2 < \infty$ ise yakınsar. Bu durumda $\lVert \sum_k c_k e_k \rVert^2 = \sum_k |c_k|^2$ olur ve terimler başka bir sıraya konursa toplam değişmez.
:::

::: proof
$S_n = \sum_{k \le n} c_k e_k$ olsun. Pisagor teoremi gereğince $m < n$ için $\lVert S_n - S_m \rVert^2 = \sum_{m < k \le n} |c_k|^2$ olur. Demek ki $(S_n)$, ancak ve ancak $\sum |c_k|^2 < \infty$ ise bir Cauchy dizisidir. $H$ tam olduğundan bir Cauchy dizisi yakınsar. Toplamın normunun karesi, $\lVert S_n \rVert^2 = \sum_{k \le n} |c_k|^2$ değerlerinin limitidir.

$s$ ve $s'$, serinin iki farklı sıradaki toplamları olsun. İç çarpımın sürekliliği gereğince her $j$ için $\langle e_j, s \rangle = c_j = \langle e_j, s' \rangle$ olur. Demek ki her $j$ için $s - s' \perp e_j$ olur. $s$ ve $s'$ ikisi de $e_k$'lerin sonlu bileşimlerinin limitidir, dolayısıyla süreklilik gereğince $\langle s - s', s \rangle = \langle s - s', s' \rangle = 0$ olur. Böylece $\lVert s - s' \rVert^2 = \langle s - s', s \rangle - \langle s - s', s' \rangle = 0$ olur.
:::

::: lean lem:hilb-series
:::

Demek ki bir $(e_i)_{i \in I}$ ailesi ve $\sum_{i \in I} |c_i|^2 < \infty$ için, sıfırdan farklı sayılabilir sayıdaki $c_i$ üzerinden alınan $\sum_{i \in I} c_i e_i$ toplamının bir anlamı vardır.

## Tam ortonormal sistemler

::: definition def:hilb-complete-system (Tam ortonormal sistem)
Bir $H$ Hilbert uzayındaki ortonormal bir $(e_i)_{i \in I}$ ailesi için, her $e_i$'ye ortogonal olan tek vektör $0$ ise bu aileye **tam ortonormal sistem** (complete orthonormal system) denir.
:::

::: lean def:hilb-complete-system
:::

@prop:hilb-perp-perp gereğince aile, ancak ve ancak $e_i$'lerin sonlu bileşimleri $H$ içinde yoğun ise tamdır. Öteki adları ortonormal taban ve Hilbert tabanıdır; oysa vektörlerin çoğu, $e_i$'lerin sonsuz toplamlarıdır. $\ell^2$ içinde birim vektörler bir tam ortonormal sistem oluşturur: her $k$ için $\langle e_k, x \rangle = x_k = 0$ ise $x = 0$ olur. $e_2, e_3, \ldots$ ailesi tam değildir, çünkü $e_1$ ona ortogonaldir.

::: theorem thm:hilb-parseval (Parseval özdeşliği)
$(e_i)_{i \in I}$, bir $H$ Hilbert uzayında ortonormal bir aile olsun. Aşağıdakiler denktir.

1. Aile tamdır.
2. Her $x \in H$, $x = \sum_{i \in I} \langle e_i, x \rangle e_i$ toplamıdır.
3. Her $x \in H$ için $\lVert x \rVert^2 = \sum_{i \in I} |\langle e_i, x \rangle|^2$ olur.
4. Her $x, y \in H$ için $\langle x, y \rangle = \sum_{i \in I} \overline{\langle e_i, x \rangle} \, \langle e_i, y \rangle$ olur.
:::

::: proof
1'i varsayalım ve $x \in H$ olsun. @prop:hilb-bessel ve @lem:hilb-series gereğince $y = \sum_i \langle e_i, x \rangle e_i$ toplamı vardır. Her $j$ için iç çarpımın sürekliliği $\langle e_j, y \rangle = \langle e_j, x \rangle$ verir. Demek ki $x - y$ her $e_j$'ye ortogonaldir ve $x = y$ olur. Bu, 2'dir.

2'yi varsayalım. $S_n$ ve $T_n$, $x$ ve $y$'nin serilerinin, ikisinin de sıfırdan farklı katsayılarını içeren aynı büyüyen sonlu indis kümeleri üzerinden kısmi toplamları olsun. O zaman $\langle S_n, T_n \rangle$, $\overline{\langle e_i, x \rangle} \langle e_i, y \rangle$ çarpımlarının sonlu bir toplamıdır ve $\langle x, y \rangle$'ye yakınsar. Bu, 4'tür. İfade 3, $y = x$ alınmış 4'tür. Son olarak 3'ü varsayalım ve $x$ her $e_i$'ye ortogonal olsun. O zaman $\lVert x \rVert^2 = 0$ olur, dolayısıyla aile tamdır.
:::

::: lean thm:hilb-parseval
:::

Madde 3'teki eşitliğe ve onun madde 4'teki biçimine **Parseval özdeşliği** (Parseval's identity) denir. Madde 2, $x$'in A1'deki $\langle e_i, x \rangle$ Fourier katsayılarıyla açılımıdır.

Tam bir aile için teorem ve @lem:hilb-series birlikte, $x \mapsto (\langle e_i, x \rangle)_{i \in I}$ dönüşümünün $H$'den $\ell^2(I)$ üzerine doğrusal ve birebir örten bir dönüşüm olduğunu söyler; burada $\ell^2(I)$, $\sum |c_i|^2 < \infty$ olan $(c_i)_{i \in I}$ ailelerinin uzayıdır. Madde 4 gereğince bu dönüşüm iç çarpımları korur. Böyle bir dönüşüme, A2'deki gibi, üniter denir.

## Her Hilbert uzayının bir tam sistemi vardır

::: proposition prop:hilb-zorn (Tam sistemlerin varlığı)
Bir $H$ Hilbert uzayındaki her ortonormal aile, bir tam ortonormal sistemin parçasıdır. Özel olarak her $H \ne \{0\}$ Hilbert uzayının bir tam ortonormal sistemi vardır.
:::

::: proof
$\mathcal{E}$, $H$ içinde ortonormal bir küme olsun. $\mathcal{E}$'yi içeren ortonormal kümeleri kapsama ile sıralayın. Böyle kümelerden oluşan bir zincirin birleşimi ortonormaldir, çünkü birleşimin herhangi iki vektörü zincirin tek bir kümesinde birlikte bulunur. Zorn lemması gereğince (@thm:fld-zorn) maksimal bir ortonormal $\mathcal{B} \supseteq \mathcal{E}$ kümesi vardır. Bir $x \ne 0$ vektörü $\mathcal{B}$'nin tamamına ortogonal olsaydı $\mathcal{B} \cup \{ x / \lVert x \rVert \}$ daha büyük bir ortonormal küme olurdu. Demek ki $\mathcal{B}$ tamdır. $H \ne \{0\}$ için, bir $x \ne 0$ alıp $\mathcal{E} = \{ x / \lVert x \rVert \}$ ile başlayın.
:::

::: lean prop:hilb-zorn
:::

İspat bir formül vermez. Uygulamada tam bir sistem Gram-Schmidt yönteminden gelir. $x_1, x_2, \ldots$, sonlu bileşimleri $H$ içinde yoğun olan doğrusal bağımsız vektörler olsun. Gram-Schmidt yöntemi (@alg:cip-gram-schmidt), her $n$ için $\operatorname{span}\{e_1, \dots, e_n\} = \operatorname{span}\{x_1, \dots, x_n\}$ olan ortonormal bir $(e_n)$ dizisi verir. Demek ki $e_n$'lerin sonlu bileşimleri yoğundur ve $(e_n)$ tamdır.

## Legendre polinomları

$L^2[-1, 1]$ içinde $x^0, x^1, x^2, \ldots$ alın. Bölme yapılmayan Gram-Schmidt yöntemi ortogonal $v_0, v_1, v_2, \ldots$ polinomlarını verir; burada $v_n$, $x^n$ ile daha düşük dereceli terimlerin toplamıdır. Derecesi $n$'den küçük olan polinomlar $v_0, \dots, v_{n-1}$ polinomlarının germesidir, dolayısıyla $v_n$ bunların her birine ortogonaldir. Bu özellik $v_n$'yi bir skaler çarpan farkıyla belirler. $w$'nin derecesi en çok $n$ olsun, $w$ derecesi $n$'den küçük olan polinomlara ortogonal olsun ve $c$, $w$'nin $x^n$ katsayısı olsun. O zaman $w - c v_n$'nin derecesi $n$'den küçüktür ve bu polinom kendisine ortogonaldir, dolayısıyla $w = c v_n$ olur.

$v_n$ polinomu $(-1, 1)$ aralığının $n$ noktasında işaret değiştirir. $k < n$ olmak üzere yalnızca $t_1, \dots, t_k$ noktalarında işaret değiştirseydi, $v_n (x - t_1) \cdots (x - t_k)$ tek bir işarete ve sıfırdan farklı bir integrale sahip olurdu; bu, $v_n \perp (x - t_1) \cdots (x - t_k)$ ile çelişir. Demek ki $v_n$'nin bütün kökleri $(-1, 1)$ içindedir ve $v_n(1) > 0$ olur. $P_n$ Legendre polinomu $v_n / v_n(1)$'dir. @fig:hilb-legendre içindeki soldaki resim $P_0, \dots, P_5$ polinomlarını gösteriyor. Örneğin $v_2 = x^2 - \frac13$, $P_2 = \frac12 (3 x^2 - 1)$ verir; aşağıdaki Go fonksiyonu ise $P_4 = \frac18 (35 x^4 - 30 x^2 + 3)$ verir. Normlar $\lVert P_n \rVert^2 = \frac{2}{2n + 1}$ eşitliğini sağlar. N4 ve C1'e de bakın; orada Rodrigues formülü bu normları ve bir indirgeme bağıntısını verir (@thm:frob-legendre-orthogonal, @eq:frob-legendre-norm, @eq:bap-legendre).

::: algorithm alg:hilb-gram-schmidt (Tek terimlilerde Gram-Schmidt)
1. girdi: $n$
2. $k = 0, \dots, n$ için:
3. | $w = x^k$ olsun
4. | $j = 0, \dots, k - 1$ için:
5. | | $w = w - \frac{\langle v_j, w \rangle}{\langle v_j, v_j \rangle} v_j$ olsun
6. | $v_k = w$ olsun
7. $v_0, \dots, v_n$ polinomlarını döndürün
:::

$\langle x^i, x^j \rangle$ iç çarpımları kesirdir, bu yüzden Go fonksiyonu kesin kesirlerle çalışır. Bir polinom, sabit terimden başlayarak katsayılarının listesidir.

```go file=examples/N7/hilbert/hilbert.go region=gram-schmidt
for k := 0; k <= n; k++ {
    w := make([]*big.Rat, k+1) // w = x^k
    for i := range w {
        w[i] = new(big.Rat)
    }
    w[k].SetInt64(1)
    for _, u := range v {
        c := new(big.Rat).Quo(Inner(u, w), Inner(u, u))
        for i := range u { // w = w - c u
            w[i].Sub(w[i], new(big.Rat).Mul(c, u[i]))
        }
    }
    v = append(v, w)
}
```

::: proposition prop:hilb-legendre (Legendre sistemi tamdır)
$n \ge 0$ için $q_n = v_n / \lVert v_n \rVert$ fonksiyonları $L^2[-1, 1]$ uzayının bir tam ortonormal sistemini oluşturur.
:::

::: proof
$v_n$'ler ortogonaldir, dolayısıyla $q_n$'ler ortonormaldir. $q_0, \dots, q_n$ fonksiyonlarının germesi $1, x, \dots, x^n$ fonksiyonlarının germesidir, dolayısıyla $q_n$'lerin sonlu bileşimleri polinomlardır. $f \in L^2[-1, 1]$ ve $\varepsilon > 0$ olsun. @thm:lsp-dense gereğince $[-1, 1]$ üzerinde $\lVert f - g \rVert_2 < \varepsilon$ olan sürekli bir $g$ vardır. $\mathbb{R}$ içinde kompakt destekli bir $g$ alın ve onu $[-1, 1]$ aralığına kısıtlayın. Weierstrass teoremi gereğince (@thm:sw-weierstrass) $[-1, 1]$ üzerinde $|g - p| < \varepsilon$ olan bir $p$ polinomu vardır, dolayısıyla $\lVert g - p \rVert_2 \le \sqrt2 \, \varepsilon$ olur. Demek ki polinomlar yoğundur ve sistem tamdır.
:::

::: lean prop:hilb-legendre
:::

$P_n$'lerin normları gereğince $q_n = \sqrt{(2n + 1)/2} \, P_n$ olur.

::: example ex:hilb-legendre-abs ($|x|$ fonksiyonunun Legendre serisi)
$f(x) = |x|$ olsun. $P_n$ üzerindeki katsayısı $a_n = \langle P_n, f \rangle / \lVert P_n \rVert^2 = \frac{2n + 1}{2} \int_{-1}^{1} P_n f$'dir. $f$ çift olduğundan tek $n$ için $a_n = 0$ olur. Örneğin şunlar bulunur:
$$ a_0 = \frac12 \int_{-1}^{1} |x| \, dx = \frac12 , \qquad a_2 = \frac52 \cdot 2 \int_0^1 \frac{3 x^3 - x}{2} \, dx = \frac58 . $$
Demek ki derecesi en çok $2$ olan polinomlar üzerine izdüşüm $\frac12 + \frac58 \cdot \frac12 (3 x^2 - 1) = \frac{3}{16} + \frac{15}{16} x^2$'dir; bu, @ex:hilb-best-quadratic örneğindeki $p$'dir ve doğrusal denklem sistemi gerekmemiştir. Sonraki katsayılar $a_4 = -\frac{3}{16}$, $a_6 = \frac{13}{128}$, $a_8 = -\frac{17}{256}$ ve $a_{10} = \frac{49}{1024}$'tür.

Derecesi en çok $n$ olan polinomlar üzerine $p_n$ izdüşümü, @thm:hilb-decomposition gereğince $\lVert f - p_n \rVert^2 = \frac23 - \sum_{k \le n} a_k^2 \lVert P_k \rVert^2$ eşitliğini sağlar. Böylece şunlar elde edilir:
$$ \lVert f - p_0 \rVert^2 = \frac23 - \frac14 \cdot 2 = \frac16 , \qquad \lVert f - p_2 \rVert^2 = \frac16 - \frac{25}{64} \cdot \frac25 = \frac{1}{96} . $$
Aynı adımlar $n = 4$ için $\frac{1}{384}$ ve $n = 10$ için $\frac{147}{524288}$ verir, dolayısıyla $\lVert f - p_{10} \rVert \approx 0.0167$ olur. @thm:hilb-parseval gereğince hatalar $0$'a yakınsar.
:::

@fig:hilb-legendre içindeki öteki iki resim, $p_2$, $p_4$ ve $p_{10}$ izdüşümlerini ve $n = 0, 2, \dots, 10$ için hataları gösteriyor. Hata, $|x|$'in $0$'daki köşesinin yakınında en büyüktür.

::: figure fig:hilb-legendre {fig=n7-hilb-legendre width=0.95}
Solda: $[-1, 1]$ üzerinde $P_0, \dots, P_5$ Legendre polinomları. $P_n$ polinomunun $(-1, 1)$ içinde $n$ kökü vardır ve $P_n(1) = 1$ olur. Ortada: $|x|$ fonksiyonu (siyah) ve derecesi en çok $2$, $4$ ve $10$ olan polinomlar üzerine $p_2$, $p_4$ ve $p_{10}$ izdüşümleri. Sağda: $n = 0, 2, \dots, 10$ için $\lVert |x| - p_n \rVert_2$ hatası; $\frac{1}{\sqrt 6} \approx 0.408$'den $0.0167$'ye iner.
:::

## Ayrılabilir Hilbert uzayları

Sayılabilir yoğun bir alt kümesi olan (@def:mtop-separable) bir Hilbert uzayına **ayrılabilir Hilbert uzayı** (separable Hilbert space) denir. $\mathbb{K}^n$, $\ell^2$ ve $L^2[-1, 1]$ uzayları ayrılabilirdir.

::: theorem thm:hilb-separable (Ayrılabilir Hilbert uzayları)
$H$ bir Hilbert uzayı olsun. O zaman $H$, ancak ve ancak sayılabilir bir tam ortonormal sistemi varsa ayrılabilirdir. Bu durumda $H$'den bir $n$ için $\mathbb{K}^n$ üzerine ya da $\ell^2$ üzerine üniter bir dönüşüm vardır.
:::

::: lean thm:hilb-separable
:::

İspatı @exr:hilb-separable verir. Bir yön, Gram-Schmidt yöntemini yoğun bir diziye uygular. Öteki yön, $e_k$'lerin rasyonel katsayılı sonlu bileşimlerini kullanır.

Demek ki üniter bir dönüşüm farkıyla sonsuz boyutlu yalnızca bir ayrılabilir Hilbert uzayı vardır: $\ell^2$. $L^2[-1, 1]$, $L^2[0, 1]$ ve $H_0^1$ uzaylarının hepsi $\ell^2$'nin kopyalarıdır. $H_0^1$ için $f \mapsto f'$ dönüşümü $L^2[0, 1]$ içine bir izometridir, dolayısıyla $H_0^1$ ayrılabilirdir.

::: check chk:hilb-orthonormal
1. $\sum_k \frac1k e_k$ serisi $\ell^2$ içinde yakınsar mı? $\sum_k \frac{1}{\sqrt k} e_k$ yakınsar mı?
2. $[-1, 1]$ üzerinde $e^x$'in Legendre serisindeki $P_1$ katsayısını bulun.
3. $(e_k)$ bir tam ortonormal sistem ve $x = \sum_k c_k e_k$, $y = \sum_k d_k e_k$ olsun. $\lVert x - y \rVert^2$ için $c_k$ ve $d_k$ cinsinden bir formül verin.
:::
