---
title: En iyi yaklaşım
source: content/N3-real-analysis/14-stone-weierstrass/07-sw-chebyshev.md
source_hash: "1b792c0e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Weierstrass teoremi, polinomların her $f \in C[a, b]$ fonksiyonuna istenildiği kadar yaklaştığını söyler. Verilen bir dereceden bir polinomun ne kadar yaklaşabileceğini söylemez. Bu kısımda $P_n$, derecesi en çok $n$ olan gerçek polinomların uzayıdır. Bu uzay, $C[a, b]$ içinde $n + 1$ boyutlu bir doğrusal alt uzaydır ve $\lVert \cdot \rVert$, $[a, b]$ üzerindeki maksimum normudur.

## Varlık

::: definition def:sw-best-approximation (En iyi düzgün yaklaşım)
$f \in C[a, b]$ ve $n \ge 0$ olsun. Şu sayıya $n$ dereceli en iyi yaklaşımın hatası denir:
$$ E_n(f) = \inf_{p \in P_n} \lVert f - p \rVert $$
$\lVert f - p^* \rVert = E_n(f)$ koşulunu sağlayan bir $p^* \in P_n$ polinomuna $f$'ye $n$ dereceli bir **en iyi düzgün yaklaşım** (best uniform approximation) denir.
:::

::: lean def:sw-best-approximation
:::

$P_n \subseteq P_{n+1}$ olduğu için $E_n(f)$ sayıları $n$ büyüdükçe azalır ve Weierstrass teoremi gereğince $0$'a yakınsar.

::: proposition prop:sw-best-exists (En iyi yaklaşım vardır)
Her $f \in C[a, b]$ ve $n \ge 0$ için $f$'ye $n$ dereceli bir en iyi düzgün yaklaşım vardır.
:::

::: proof
$B = \{ p \in P_n : \lVert p \rVert \le 2 \lVert f \rVert \}$ olsun. $P_n$ sonlu boyutludur, bu yüzden kapalı ve sınırlı olan $B$ kümesi @cor:nsp-finite-dim gereğince kompakttır. $p \mapsto \lVert f - p \rVert$ dönüşümü süreklidir, bu yüzden $B$ üzerinde bir $p^*$ noktasında minimum değerini alır (@thm:mcont-extreme-value). $p \notin B$ için şu eşitsizlik geçerlidir:
$$ \lVert f - p \rVert \ge \lVert p \rVert - \lVert f \rVert > \lVert f \rVert = \lVert f - 0 \rVert \ge \lVert f - p^* \rVert , $$
çünkü $0 \in B$'dir. Dolayısıyla $p^*$, bütün $P_n$ üzerinde bir minimumdur.
:::

$n = 0$ için cevap açıktır. $M$ ve $m$, $f$'nin maksimumu ve minimumu olsun. En iyi sabit $c = (M + m)/2$ ve hata $E_0(f) = (M - m)/2$'dir. $f - c$ hatası, $f = M$ olan bir noktada $E_0(f)$, $f = m$ olan bir noktada $-E_0(f)$ değerini alır. Chebyshev teoremi, işaretlerin bu biçimde sırayla değişmesinin her $n$ için en iyi yaklaşımı karakterize ettiğini söyler.

## Eş salınım

::: proposition prop:sw-vallee-poussin (de la Vallée Poussin alt sınırı)
$f \in C[a, b]$ ve $p \in P_n$ olsun. $n + 2$ tane $a \le x_0 < x_1 < \dots < x_{n+1} \le b$ noktasında $f(x_i) - p(x_i)$ değerlerinin sıfırdan farklı olduğunu ve işaretlerinin sırayla değiştiğini varsayalım. O zaman şu eşitsizlik geçerlidir:
$$ E_n(f) \ge \min_{0 \le i \le n+1} |f(x_i) - p(x_i)| . $$
:::

::: proof
$\mu$ sağdaki minimum olsun ve bir $q \in P_n$ için $\lVert f - q \rVert < \mu$ olduğunu varsayalım. O zaman $r = q - p = (f - p) - (f - q)$ polinomu $P_n$ içindedir. Her $x_i$ noktasında $(f - p)(x_i)$ teriminin mutlak değeri en az $\mu$'dür ve $|(f - q)(x_i)| < \mu$'dür. Dolayısıyla $r(x_i)$, $(f - p)(x_i)$ ile aynı işaretlidir ve bu işaretler sırayla değişir. Ara değer teoremi (@thm:intermediate-value) gereğince $r$, $n + 1$ tane $(x_{i-1}, x_i)$ aralığının her birinde bir sıfırı vardır. Derecesi en çok $n$ olan ve $n + 1$ sıfırı bulunan bir polinom $0$'dır, ama $r(x_0) \ne 0$. Demek ki her $q \in P_n$ için $\lVert f - q \rVert \ge \mu$ olur.
:::

::: theorem thm:sw-equioscillation (Chebyshev eş salınım teoremi)
$f \in C[a, b]$ ve $p \in P_n$ olsun ve $E = \lVert f - p \rVert$ olsun. $p$, ancak ve ancak şu eşitlikleri sağlayan $n + 2$ tane $a \le x_0 < x_1 < \dots < x_{n+1} \le b$ noktası ve bir $\sigma \in \{1, -1\}$ işareti varsa $f$'ye $n$ dereceli bir en iyi düzgün yaklaşımdır:
$$ f(x_i) - p(x_i) = \sigma (-1)^i E \qquad (i = 0, 1, \dots, n + 1) . $$
:::

Koşul, hatanın en büyük mutlak değerini $n + 2$ kez, değişen işaretlerle aldığını söyler. Buna **eş salınım** (equioscillation) denir. @fig:sw-remez-error içindeki resim bunu $e^x$ ve $n = 3$ için gösterir.

::: proof
$E = 0$ ise $f = p$ olur ve iki taraf da herhangi noktalar için geçerlidir. $E > 0$ olsun ve $e = f - p$ olsun.

Önce noktaların var olduğunu varsayalım. @prop:sw-vallee-poussin gereğince $E_n(f) \ge E = \lVert f - p \rVert$, yani $p$ bir en iyi yaklaşımdır.

Tersine, $p$ bir en iyi yaklaşım olsun ve teoremdeki gibi $n + 2$ nokta bulunmadığını varsayalım. $\lVert e - \lambda q \rVert < E$ koşulunu sağlayan bir $q \in P_n$ ve bir $\lambda > 0$ kuracağız. O zaman $p + \lambda q$ daha iyi bir yaklaşım olur ve bu mümkün değildir.

@thm:mcont-heine-cantor gereğince, $|s - t| < \delta$ için $|e(s) - e(t)| < E/2$ olacak şekilde bir $\delta > 0$ vardır. $[a, b]$ aralığını uzunluğu $\delta$'dan küçük kapalı aralıklara bölün. İçinde $|e(t)| = E$ olan bir $t$ noktası bulunan her aralığı işaretleyin. İşaretlenmiş bir aralıkta $|e| > E/2$ olur, bu yüzden $e$ orada hep aynı işareti alır. $e$'nin zıt işaretler aldığı iki işaretlenmiş aralık bir uç noktayı paylaşamaz, çünkü orada $e$ hem $E/2$'nin üstünde hem $-E/2$'nin altında olurdu.

Soldan sağa ilerleyin; işaretlenmemiş aralıkları yok sayarak işaretlenmiş aralıkları, $e$'nin aynı işareti aldığı en büyük öbeklere ayırın. Öbeklere $G_1, \dots, G_k$ deyin. Öbeklerin işaretleri sırayla değişir ve $|e|$, $E$ değerini aldığı için $k \ge 1$'dir. $k \ge n + 2$ ise, ilk $n + 2$ öbeğin her birinden $|e| = E$ olan bir nokta almak teoremdeki gibi noktalar verir. Demek ki $k \le n + 1$ olur.

$G_j$'nin son aralığı ile $G_{j+1}$'in ilk aralığı arasında en az bir işaretlenmemiş aralık vardır. $j = 1, \dots, k - 1$ için bu aralığın içinde bir $z_j$ noktası seçin ve şu polinomu tanımlayın:
$$ q(t) = \sigma \prod_{j=1}^{k-1} (z_j - t) , $$
burada $\sigma = \pm 1$, $q$'nun $G_1$ üzerinde $e$ ile aynı işaretli olacağı biçimde seçilir. $k - 1 \le n$ olduğu için $q \in P_n$'dir. $q$'nun işareti $z_j$ noktalarında ve yalnızca bu noktalarda değişir, bu yüzden $q$ her işaretlenmiş aralıkta $e$ ile aynı işaretlidir ve orada $q \ne 0$'dır.

İşaretlenmemiş aralıklar, üzerinde $|e| < E$ olan kompakt bir küme oluşturur, bu yüzden orada bir $E' < E$ için $|e| \le E'$ olur. $\lambda \lVert q \rVert < E - E'$ ve $\lambda \lVert q \rVert < E/2$ olacak şekilde bir $\lambda > 0$ seçin. İşaretlenmemiş bir aralıkta $|e - \lambda q| \le E' + \lambda \lVert q \rVert < E$ olur. $e > 0$ olan işaretlenmiş bir aralıkta $q > 0$'dır, bu yüzden şu eşitsizlik geçerlidir:
$$ 0 < \frac E2 - \lambda \lVert q \rVert < e - \lambda q < e \le E , $$
$e < 0$ olan yerlerde de işaretler ters çevrilerek aynısı geçerlidir. Dolayısıyla her noktada $|e - \lambda q| < E$ olur. $|e - \lambda q|$ fonksiyonunun maksimumu bir noktada alınır (@thm:mcont-extreme-value), bu yüzden $\lVert e - \lambda q \rVert < E$ olur.
:::

$[-1, 1]$ üzerinde $f(x) = e^x$ ve $n = 1$ için, bir $c + sx$ doğrusunun hatası dışbükeydir. Bu yüzden hata yalnızca $-1$'de, bir iç $x_1$ noktasında ve $1$'de eş salınım yapabilir. $x_1$ noktasında hatanın minimumu vardır, yani $e^{x_1} = s$. $e(-1) = E$, $e(x_1) = -E$ ve $e(1) = E$ denklemleri şunu verir:
$$ s = \sinh 1 = 1.17520 , \qquad x_1 = \ln s = 0.16144 , \qquad E = \tfrac12 \big( e^{-1} + s x_1 \big) = 0.27880 , $$
ayrıca $c = e^{-1} + s - E = 1.26428$ olur. @exr:sw-unique alıştırması, en iyi yaklaşımın tek olduğunu gösterir.

## Chebyshev polinomları

::: definition def:sw-chebyshev-polynomial (Chebyshev polinomu)
$n \ge 0$ için $[-1, 1]$ üzerinde şu koşulu sağlayan $T_n$ fonksiyonuna **Chebyshev polinomu** (Chebyshev polynomial) denir:
$$ T_n(\cos \theta) = \cos n\theta \qquad (0 \le \theta \le \pi) . $$
:::

::: lean def:sw-chebyshev-polynomial
:::

$\cos (n + 1)\theta + \cos (n - 1)\theta = 2 \cos\theta \cos n\theta$ formülü şu özyinelemeyi verir:
$$ T_0(x) = 1 , \qquad T_1(x) = x , \qquad T_{n+1}(x) = 2x T_n(x) - T_{n-1}(x) . $$ {#eq:sw-chebyshev-recurrence}
Böylece $T_n$, $n$. dereceden bir polinomdur ve $n \ge 1$ için baş katsayısı $2^{n-1}$'dir. Örneğin $T_2(x) = 2x^2 - 1$ ve $T_3(x) = 4x^3 - 3x$ olur. $[-1, 1]$ üzerinde $|T_n| \le 1$ olur ve şu eşitlik geçerlidir:
$$ T_n\Big( \cos \frac{k\pi}{n} \Big) = (-1)^k \qquad (k = 0, 1, \dots, n) . $$
Dolayısıyla $T_n$, en büyük mutlak değeri olan $1$'i, değişen işaretlerle $n + 1$ noktada alır (@fig:sw-chebyshev). Sıfırları, $k = 1, \dots, n$ için $\cos\big( (2k - 1)\pi / (2n) \big)$ biçimindeki $n$ noktadır.

::: figure fig:sw-chebyshev {fig=n3-sw-chebyshev width=0.85}
$[-1, 1]$ üzerinde $T_5(x) = 16x^5 - 20x^3 + 5x$ Chebyshev polinomu. $\cos(k\pi/5)$ biçimindeki altı noktada değişen işaretlerle $\pm 1$ değerlerini alır (noktalar) ve beş sıfırı vardır. Noktalar $\pm 1$ yakınında sıklaşır.
:::

::: proposition prop:sw-chebyshev-minimal (Chebyshev polinomlarının normu en küçüktür)
$n \ge 1$ olsun. Baş katsayısı $1$ olan her $p(x) = x^n + \dots$ polinomu için $\max_{[-1, 1]} |p| \ge 2^{1-n}$ olur. $p = 2^{1-n} T_n$ için eşitlik sağlanır.
:::

::: proof
$p = x^n - r$ yazın; burada $r \in P_{n-1}$. O zaman $\max |p| = \lVert x^n - r \rVert \ge E_{n-1}(x^n)$. $r_0 = x^n - 2^{1-n} T_n$ polinomu $P_{n-1}$ içindedir, çünkü baş terimler birbirini götürür. $x^n - r_0 = 2^{1-n} T_n$ hatası, $\cos(k\pi/n)$ biçimindeki $n + 1 = (n - 1) + 2$ noktada değişen işaretlerle $\pm 2^{1-n}$ değerlerini alır. @thm:sw-equioscillation gereğince $r_0$, $x^n$'ye $n - 1$ dereceli bir en iyi yaklaşımdır ve $E_{n-1}(x^n) = 2^{1-n}$ olur.
:::

Demek ki $2^{1-n} T_n$, $[-1, 1]$ üzerinde $0$'a en yakın kalan $n$. dereceden monik polinomdur. $x_0, \dots, x_n$ noktalarındaki polinom interpolasyonunun hata formülünde $(x - x_0) \cdots (x - x_n)$ çarpımı görünür. Bu çarpım $(n + 1)$. dereceden monik bir polinomdur ve normu, $x_i$ noktaları $T_{n+1}$'in sıfırları olduğunda en küçüktür. Bu nedenle bu noktalardaki interpolasyon, aşağıdaki tablonun gösterdiği gibi en iyi yaklaşıma yakındır.

## Remez algoritması

$n \ge 2$ için $e^x$'in en iyi yaklaşımının kapalı bir biçimi yoktur. Evgeny Remez 1934'te, @thm:sw-equioscillation içindeki noktaları art arda yapılan değiş tokuşlarla bulan bir algoritma verdi. $x_0 < \dots < x_{n+1}$ biçimindeki $n + 2$ noktalık bir kümeye referans denir.

::: algorithm alg:sw-remez (Remez değiş tokuş algoritması)
Girdi: $f \in C[-1, 1]$, $n$ derecesi, $m + 1$ noktalık bir ızgara ve bir $\tau > 0$ toleransı. Çıktı: $p \in P_n$ ve $|E| \le E_n(f) \le \lVert f - p \rVert$ olacak şekilde iki sınır; norm ızgara üzerinde hesaplanır.

1. $j = 0, \dots, m$ için $-1 + 2j/m$ ızgarasını kullanın.
2. $x_i = -\cos\big( i\pi/(n + 1) \big)$ referansıyla, yani $T_{n+1} = \pm 1$ olan noktalarla başlayın.
3. $p(x_i) + (-1)^i E = f(x_i)$ biçimindeki $n + 2$ doğrusal denklemi, $p$'nin $n + 1$ katsayısı ve $E$ sayısı için çözün.
4. $e = f - p$ farkını ızgara üzerinde hesaplayın. Izgarayı $e$'nin işaretini koruduğu öbeklere bölün ve her öbekte $|e|$'nin en büyük olduğu bir nokta alın. $n + 2$'den fazla nokta olduğu sürece, $|e|$ değeri daha küçük olan uç noktayı atın.
5. $e$ referansta işaret değiştirdiği için @prop:sw-vallee-poussin gereğince $|E| \le E_n(f)$ olur. $\lVert f - p \rVert \le (1 + \tau)|E|$ olduğunda durun.
6. Yoksa 4. adımdaki noktalar yeni referansı oluşturur. 3. adıma gidin.
:::

```go file=examples/N3/approx/approx.go region=remez
for it := 1; it <= 50; it++ {
    c, level := levelled(f, ref) // step 3: the levelled equations
    worst := 0.0
    for i, x := range xs {
        e[i] = f(x) - ChebVal(c, x)
        worst = math.Max(worst, math.Abs(e[i]))
    }
    res = Result{c, math.Abs(level), worst, ref, it}
    if worst <= (1+tol)*math.Abs(level) { // step 5: |E| <= E(n)(f) <= worst
        break
    }
    next := extremes(e, xs, n) // step 4: one extreme in each run of one sign
    if len(next) < n+2 {
        break // the grid is too coarse to see n+2 runs
    }
    ref = next // step 6: the exchange
}
```

Program, $p$'yi $T_0, \dots, T_n$ tabanındaki katsayılarıyla saklar; bu, doğrusal sistemlerin iyi koşullu kalmasını sağlar. $f(x) = e^x$, $200\,001$ noktalık bir ızgara ve $\tau = 10^{-9}$ için test, bu tablodaki sayıları yazdırır. “İnterpolant” sütunu, $e^x$'i $T_{n+1}$'in sıfırlarında interpole eden polinomun hatasını verir.

| $n$ | en iyi hata | tur | interpolant | oran |
| --- | --- | --- | --- | --- |
| 1 | $2.7880 \cdot 10^{-1}$ | 2 | $3.7225 \cdot 10^{-1}$ | 1.335 |
| 2 | $4.5017 \cdot 10^{-2}$ | 3 | $5.6468 \cdot 10^{-2}$ | 1.254 |
| 3 | $5.5284 \cdot 10^{-3}$ | 3 | $6.6569 \cdot 10^{-3}$ | 1.204 |
| 4 | $5.4667 \cdot 10^{-4}$ | 3 | $6.3970 \cdot 10^{-4}$ | 1.170 |
| 5 | $4.5206 \cdot 10^{-5}$ | 3 | $5.1796 \cdot 10^{-5}$ | 1.146 |
| 6 | $3.2109 \cdot 10^{-6}$ | 3 | $3.6201 \cdot 10^{-6}$ | 1.127 |

Burada 3. adımın üç turu yeter, çünkü başlangıç referansı son referansa yakındır. $n = 1$ için en iyi hata, yukarıdaki $E = 0.27880$ ile uyuşur. $n = 3$ için son referans $-1$, $-0.6822$, $0.0495$, $0.7317$ ve $1$'dir ve @fig:sw-remez-error içindeki resim hatayı gösterir.

::: figure fig:sw-remez-error {fig=n3-sw-remez-error width=0.85}
$[-1, 1]$ üzerinde $e^x$'e $3$. dereceden en iyi yaklaşımın $e^x - p_3^*(x)$ hatası; burada $p_3^*(x) = 0.99458 + 0.99567x + 0.54297x^2 + 0.17953x^3$. $-1$, $-0.6822$, $0.0495$, $0.7317$ ve $1$ noktalarında, değişen işaretlerle $\pm 0.0055284$ değerlerini alır (kesikli çizgiler).
:::

Bu tabloda $T_{n+1}$'in sıfırlarındaki interpolantın hatası, en iyi yaklaşımın hatasının en çok $1.34$ katıdır ve interpolant yineleme gerektirmez. Uygulamada bu çoğu zaman yeterince iyidir.

::: check chk:sw-chebyshev
1. $[-1, 2]$ üzerinde $x^2$'ye $0$. dereceden en iyi yaklaşımı ve eş salınım noktalarını bulun.
2. $T_4$'ü hesaplamak için @eq:sw-chebyshev-recurrence bağıntısını kullanın ve $T_4(\cos(\pi/4)) = -1$ olduğunu kontrol edin.
3. $\max_{[-1, 1]} |x^3 + a x^2 + b x + c|$ ifadesinin en küçük değeri nedir?
:::
