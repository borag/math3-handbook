---
title: Çözümler
source: content/P3-probability-theory/06-characteristic-functions/solutions.md
source_hash: "73627bc5"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:chf-why
1. $\mathbb{E}[e^{itX}] = \frac12 (1 + e^{it})$. $t = \pi$ için değer $\frac12 (1 - 1) = 0$, $t = 2\pi$ için değer $\frac12 (1 + 1) = 1$ olur.
2. $\mathbb{E}[Z] = \frac{1}{2\pi} \int_0^{2\pi} (\cos u + i \sin u) \, du = 0$ ve $\lvert e^{iU} \rvert = 1$ olduğundan $\mathbb{E}\lvert Z \rvert = 1$. Yani @lem:chf-modulus içindeki eşitsizlik kesin olabilir.
3. $\lvert e^{itX} \rvert = 1$ olduğundan gerçek ve sanal kısımlar sınırlı rastgele değişkenlerdir ve integrallenebilirdir. Gerçek $e^{tX}$ değişkeni sınırlı değildir ve beklenen değeri, Cauchy dağılımında olduğu gibi, sonsuz olabilir.
:::

::: answer chk:chf-definition
1. @prop:chf-basic önermesinin 4. maddesi gereğince $X + 1$ için $e^{it} e^{2(e^{it} - 1)}$, $3X$ için $e^{2(e^{3it} - 1)}$ bulunur.
2. İkisi için de evet. $\cos t = \frac12 e^{it} + \frac12 e^{-it}$, $\pm 1$ değerlerini alan hilesiz bir işaretin karakteristik fonksiyonudur. $\cos^2 t = \frac14 e^{-2it} + \frac12 + \frac14 e^{2it}$ ise $-2$, $0$, $2$ noktalarında $\frac14$, $\frac12$, $\frac14$ kütleleri olan dağılımın karakteristik fonksiyonudur. Bu, iki bağımsız hilesiz işaretin toplamının dağılımıdır.
3. @prop:chf-basic önermesinin 4. maddesi gereğince $\varphi_{2X - 1}(t) = e^{-it} e^{-2t^2}$. $t = \pi$ için değer $-e^{-2\pi^2}$ olur.
:::

::: answer chk:chf-inversion
1. $-1$ ve $1$ noktalarında $\frac12$ kütleleri olan hilesiz işaret: karakteristik fonksiyonu $\cos t$'dir ve @thm:chf-uniqueness gereğince başka hiçbir dağılımın karakteristik fonksiyonu bu değildir.
2. Hayır. $\lvert \varphi(t) \rvert = e^{\lambda(\cos t - 1)}$ fonksiyonunun periyodu $2\pi$'dir ve $2\pi$'nin her katında değeri $1$'dir, bu yüzden $\mathbb{R}$ üzerindeki integrali sonsuzdur. $a = 0$ için @prop:chf-atoms, $\lim \frac{1}{2T} \int_{-T}^{T} \varphi = e^{-\lambda}$ değerini verir. Bu, $0$ noktasındaki kütledir: $k \ne 0$ için her $e^{itk}$ teriminin $[-T, T]$ üzerindeki ortalaması $0$'a yakınsar.
3. Hayır. @prop:chf-density, bir yoğunluk için yeter bir koşul verir, gerekli bir koşul vermez.
:::

::: answer chk:chf-moments
1. Poisson dağılımının moment üreten fonksiyonu sonludur, bu yüzden bütün momentleri sonludur. $\varphi(t) = e^{\lambda(e^{it} - 1)}$ için $\varphi'(t) = i\lambda e^{it} \varphi(t)$, dolayısıyla $\varphi'(0) = i\lambda$ ve $\mathbb{E} X = \lambda$. Sonra $\varphi''(t) = i\lambda \big( i e^{it} \varphi(t) + e^{it} \varphi'(t) \big)$, yani $\varphi''(0) = i\lambda(i + i\lambda) = -\lambda(1 + \lambda)$ ve $\mathbb{E} X^2 = \lambda + \lambda^2$.
2. $x = 0.1$ için: $x^2/2 = 0.005$ ve $2x = 0.2$, yani ilk sınır daha küçüktür. $x = 8$ için: $x^2/2 = 32$ ve $2x = 16$, yani ikinci sınır daha küçüktür.
3. Hayır. Varyans sonluysa @thm:chf-moments, $\varphi(t) = 1 + imt - \frac12 \mathbb{E}[X^2] t^2 + o(t^2)$ verir. Bunu $1 - t^4$ ile karşılaştırınca $m = 0$ ve $\mathbb{E} X^2 = 0$ bulunur. O zaman hemen hemen kesin olarak $X = 0$ ve $\varphi = 1$ olur. Bu, $1 - t^4$ değildir.
:::

::: answer chk:chf-levy
1. $t \ne 0$ için $\varphi_n(t) = \sin(nt)/(nt)$ ve bu $0$'a yakınsar; $\varphi_n(0) = 1$. Limit $0$ noktasında sürekli değildir. $X_n$ dizisi bir $X$'e dağılımda yakınsasaydı, @thm:chf-levy-continuity teoreminin 1. maddesi gereğince bu limit $\varphi_X$ olurdu ve bu süreklidir. Demek ki $X_n$ dağılımda yakınsamaz.
2. Her $t$ için $\varphi_n(t) = e^{it/n} \to 1$. Limit süreklidir: $0$ noktasındaki nokta kütlesinin karakteristik fonksiyonudur ve $X_n \Rightarrow 0$.
3. $a \to \infty$ iken $\{ \lvert x \rvert > a \}$ kümeleri boş kümeye azalır, bu yüzden ölçülerin yukarıdan sürekliliği gereğince ölçüleri $0$'a yakınsar.
:::

::: answer chk:chf-mgf
1. $k! \le k^k$ olduğundan $e^{k^2/2}/k! \ge e^{k^2/2 - k \log k}$ ve $k^2/2 - k \log k \to \infty$.
2. İspat $p = s/\lvert t \rvert > 1$ ister. $\mathbb{E}[e^{tZ_n}]$ için $p = 1$ ile verilen bir sınır düzgün integrallenebilirliği vermez.
3. $h = 1$. $\lvert t \rvert < 1$ olan gerçek $t$ için $\frac{1}{1 - it} = \sum_k (it)^k$ olur ve $\lvert t \rvert \ge 1$ iken terimler $0$'a yakınsamaz. Yani yarıçap $1 = h$'dir.
:::

::: answer chk:chf-clt
1. $Y_k = (X_k - m)/\sigma$ tanımında. $\sigma = 0$ ise hemen hemen kesin olarak $X_k = m$ ve $S_n - nm = 0$ olur, bu yüzden oran tanımlı değildir.
2. $\varphi(t) = \cos t$, yani $\varphi_n(t) = \cos(t/\sqrt{n})^n$. $n > t^2$ için $\cos(t/\sqrt{n}) = 1 + c_n/n$ yazın; burada $c_n = n(\cos(t/\sqrt{n}) - 1) = -t^2/2 + O(1/n)$. @lem:clt-exp-limit gereğince $\varphi_n(t) \to e^{-t^2/2}$.
3. Öngörü $e^{-1/2} \big(1 - e^{-1/2000}\big) \approx e^{-1/2}/2000 = 0.00030$'dur. Tablo $0.60653 - 0.60623 = 0.00030$ verir.
:::

::: answer chk:chf-vectors
1. Hayır. $\varphi_{(X, X)}(s, t) = \mathbb{E} e^{i(s + t)X} = e^{-(s + t)^2/2}$, oysa $\varphi_X(s) \varphi_X(t) = e^{-(s^2 + t^2)/2}$. $st \ne 0$ iken bunlar farklıdır. Bu, @prop:chf-vector-uniqueness önermesinin 2. maddesiyle uyuşur, çünkü $X$ ile $X$ bağımsız değildir.
2. $t = (1, 1)$ için izdüşüm $(1 + (-1)^n) Z$ olur; bu çift $n$ için $2Z$, tek $n$ için $0$'dır. $N(0, 4)$ dağılımı ile $0$ noktasındaki nokta kütlesi farklıdır, bu yüzden izdüşümler dağılımda yakınsamaz ve @thm:chf-cramer-wold gereğince vektörler de yakınsamaz.
3. Bu, @prop:chf-polya içindeki $\nu = \frac12 \delta_1 + \frac12 \delta_3$ ile elde edilen karışımdır, dolayısıyla bir karakteristik fonksiyondur. $t = 2$ için değeri $\frac12 \cdot 0 + \frac12 \cdot \frac13 = \frac16$'dır. $\cos t$ fonksiyonu hilesiz bir işaretin karakteristik fonksiyonudur, bu yüzden @prop:chf-bochner ispatı gereğince pozitif tanımlıdır.
:::

## Alıştırmalar

::: solution exr:chf-die
1. $\varphi_X(t) = \frac16 \sum_{k=1}^{6} e^{ikt} = \frac{e^{it} (e^{6it} - 1)}{6 (e^{it} - 1)}$, bir geometrik toplamdır.
2. $\varphi_X(\pi) = \frac16 \sum_{k=1}^{6} (-1)^k = 0$. $\varphi_X(2\pi) = 1$, çünkü $X$ tam sayı değerleri alır ve her $k$ tam sayısı için $e^{2\pi i k} = 1$ olur.
3. $X$ sınırlıdır, bu yüzden $\mathbb{E} \lvert X \rvert < \infty$. $\varphi_X'(0) = \frac16 \sum_{k=1}^{6} ik = \frac{21}{6} i$, yani $\mathbb{E} X = 3.5$.
:::

::: solution exr:chf-poisson-sum
1. @prop:chf-sum gereğince $\varphi_{X+Y}(t) = e^{\lambda(e^{it} - 1)} e^{\kappa(e^{it} - 1)} = e^{(\lambda + \kappa)(e^{it} - 1)}$. Bu, ortalaması $\lambda + \kappa$ olan Poisson dağılımının karakteristik fonksiyonudur, bu yüzden @thm:chf-uniqueness gereğince $X + Y$ bu dağılıma sahiptir.
2. @prop:chf-basic önermesinin 2. maddesi gereğince $\varphi_{-Y}(t) = e^{\kappa(e^{-it} - 1)}$, dolayısıyla $\varphi_{X - Y}(t) = e^{\lambda(e^{it} - 1) + \kappa(e^{-it} - 1)}$. $\kappa > 0$ ise $X - Y$ Poisson değildir, çünkü $\mathbb{P}(X - Y = -1) \ge \mathbb{P}(X = 0) \mathbb{P}(Y = 1) > 0$.
:::

::: solution exr:chf-conjugate
1. $X$ ile $-X'$ bağımsızdır, bu yüzden @prop:chf-sum ve @prop:chf-basic önermesinin 2. maddesi gereğince $\varphi_{X - X'}(t) = \varphi(t) \overline{\varphi(t)} = \lvert \varphi(t) \rvert^2$.
2. $\lvert 1 - p + p e^{it} \rvert^2 = (1 - p)^2 + p^2 + 2p(1 - p) \cos t = 1 - 2p(1 - p)(1 - \cos t)$. Doğrudan bakınca, $X - X'$ değişkeni $1$ ve $-1$ değerlerinin her birini $p(1 - p)$ olasılıkla, $0$ değerini $p^2 + (1 - p)^2$ olasılıkla alır. Bunun karakteristik fonksiyonu $p^2 + (1 - p)^2 + 2p(1 - p) \cos t$ olur, yani aynıdır.
:::

::: solution exr:chf-normal-series
1. Üstel fonksiyonun serisine göre, bütün gerçek $t$ için $e^{-t^2/2} = \sum_{k=0}^{\infty} \frac{(-1)^k t^{2k}}{2^k k!}$.
2. Normal dağılımın moment üreten fonksiyonu sonludur, bu yüzden bütün momentleri sonludur ve @thm:chf-moments gereğince $\varphi^{(n)}(0) = i^n \mathbb{E} Z^n$. @cor:ps-smooth gereğince $\varphi^{(n)}(0)$, $t^n$ katsayısının $n!$ katıdır. Yani $\varphi^{(2k+1)}(0) = 0$ ve $\varphi^{(2k)}(0) = (2k)! (-1)^k / (2^k k!)$. $i^{2k} = (-1)^k$ olduğundan $\mathbb{E} Z^{2k} = (2k)!/(2^k k!)$ ve $\mathbb{E} Z^{2k+1} = 0$. $k = 1, 2, 3$ için: $2/2 = 1$, $24/8 = 3$ ve $720/48 = 15$.
:::

::: solution exr:chf-symmetric
1. $X$ ile $-X$ aynı dağılıma sahipse $\varphi_X(t) = \varphi_{-X}(t) = \overline{\varphi_X(t)}$, yani $\varphi_X(t)$ gerçektir. Tersine, $\varphi_X$ gerçekse $\varphi_{-X} = \overline{\varphi_X} = \varphi_X$ olur ve @thm:chf-uniqueness aynı dağılımı verir. O zaman $\varphi_X(t)$, gerçek kısmı olan $\mathbb{E}[\cos tX]$'e eşittir.
2. 1\. madde gereğince dağılım $-1$ ve $1$ noktalarına aynı $q$ kütlesini ($0 \le q \le \frac12$), $0$ noktasına $1 - 2q$ kütlesini vermelidir. Karakteristik fonksiyonu $1 - 2q + 2q \cos t$'dir.
:::

::: solution exr:chf-gamma
1. @prop:chf-table gereğince her terim için $\lambda/(\lambda - it)$ bulunur ve @prop:chf-sum, $r$'inci kuvveti verir.
2. $X$, ikinci momentleri sonlu olan $r$ değişkenin toplamı olduğundan ikinci momenti sonludur. Türev alma kuralları, gerçek ve sanal kısımlara uygulanarak, gerçek değişkenli karmaşık fonksiyonlar için geçerlidir. Yani $\varphi_X'(t) = ir\lambda^r (\lambda - it)^{-r-1}$ ve $\varphi_X''(t) = i^2 r(r + 1) \lambda^r (\lambda - it)^{-r-2}$. $t = 0$ için: $\varphi_X'(0) = ir/\lambda$ ve $\varphi_X''(0) = -r(r + 1)/\lambda^2$. @thm:chf-moments gereğince $\mathbb{E} X = r/\lambda$ ve $\mathbb{E} X^2 = r(r + 1)/\lambda^2$.
:::

::: solution exr:chf-cauchy-stable
1. @prop:chf-basic önermesinin 4. maddesi gereğince $a_k X_k$ değişkeninin karakteristik fonksiyonu $e^{-a_k \lvert t \rvert}$'dir. @prop:chf-sum gereğince toplamın karakteristik fonksiyonu $e^{-(a_1 + \cdots + a_n)\lvert t \rvert}$ olur; bu, $(a_1 + \cdots + a_n) X_1$ değişkeninin karakteristik fonksiyonudur. @thm:chf-uniqueness teoremini kullanın.
2. $a_k = 1/n$ alın; toplam $1$ olur. Yani $n$ değerin ortalaması, her $n$ için tek bir değerle aynı dağılıma sahiptir. @ex:slaw-cauchy-means örneğindeki birikimli ortalamalar, $10\,000$ değerden sonra da bir değerden sonra olduğu kadar yayılır ve bir değere yerleşmez.
:::

::: solution exr:chf-lattice
Hemen hemen kesin olarak $X \in a + \frac{2\pi}{t_0} \mathbb{Z}$ ise $t_0 X \in t_0 a + 2\pi \mathbb{Z}$, yani hemen hemen kesin olarak $e^{it_0 X} = e^{it_0 a}$ ve $\lvert \varphi_X(t_0) \rvert = 1$.

Tersine, $\varphi_X(t_0) = e^{i\theta}$ olsun. O zaman $\mathbb{E}[e^{i(t_0 X - \theta)}] = e^{-i\theta} \varphi_X(t_0) = 1$ olur ve gerçek kısım $\mathbb{E}[1 - \cos(t_0 X - \theta)] = 0$ verir. $1 - \cos(t_0 X - \theta)$ değişkeni en az $0$'dır, bu yüzden hemen hemen kesin olarak $0$'dır. O zaman hemen hemen kesin olarak $t_0 X - \theta \in 2\pi \mathbb{Z}$ ve $a = \theta / t_0$ ile $X \in a + \frac{2\pi}{t_0} \mathbb{Z}$ olur.
:::

::: solution exr:chf-not-cf
$g'(t) = -4t^3 e^{-t^4}$ ve $g''(t) = (16 t^6 - 12 t^2) e^{-t^4}$, yani $g''(0) = 0$. $g = \varphi_X$ olsaydı, @exr:chf-second-derivative gereğince $\mathbb{E} X^2 = -g''(0) = 0$ olurdu. O zaman hemen hemen kesin olarak $X = 0$ ve $\varphi_X = 1$ olurdu. Ama $g(1) = e^{-1} \ne 1$ olur.
:::

::: solution exr:chf-atoms-sum
1. $X'$, $X$'in bağımsız bir kopyası olsun. @exr:chf-conjugate gereğince $X - X'$ değişkeninin karakteristik fonksiyonu $\lvert \varphi \rvert^2$'dir. $a = 0$ için @prop:chf-atoms gereğince limit $\mathbb{P}(X - X' = 0) = \mathbb{P}(X = X')$ olur. $(X, X')$ çiftinin çarpım dağılımına Tonelli teoremi (@thm:fub-tonelli) uygulanınca şu bulunur:
$$ \mathbb{P}(X = X') = \int \mu(\{x\}) \, d\mu(x) = \sum_a \mu(\{a\})^2 , $$
çünkü sayılabilir atomlar kümesinin dışında $\mu(\{x\}) = 0$ olur.
2. Kareler toplamı ancak ve ancak atom yoksa $0$ olur. Bernoulli dağılımında $1 - 2p(1 - p)(1 - \cos t)$ fonksiyonunun $[-T, T]$ üzerindeki ortalaması $1 - 2p(1 - p) = p^2 + (1 - p)^2$'ye, yani iki kütlenin kareleri toplamına yakınsar. Standart normal dağılımda $\lvert \varphi \rvert^2 = e^{-t^2}$ fonksiyonunun integrali sonlu ve $\sqrt{\pi}$'dir, bu yüzden limit $0$'dır.
:::

::: solution exr:chf-levy-uniform
1. $\lvert \varphi_n(t) - \varphi_n(s) \rvert \le \mathbb{E} \lvert e^{i(t - s)X_n} - 1 \rvert$; burada $X_n$ değişkeninin dağılımı $\mu_n$'dir. $\{ \lvert X_n \rvert \le a \}$ üzerinde $\lvert e^{iy} - 1 \rvert \le \lvert y \rvert$ ($n = 0$ ile @prop:chf-taylor-bound) en çok $a \lvert t - s \rvert$ verir. Başka yerlerde fark en çok $2$'dir.
2. $\varepsilon > 0$ olsun. $\mu_n$ dizisi göreli kompakttır, bu yüzden @thm:wconv-prokhorov teoreminin 2. maddesi gereğince sıkıdır. Bütün $n$ için $\mu_n(\{ \lvert x \rvert > a \}) \le \varepsilon$ ve $\mu(\{ \lvert x \rvert > a \}) \le \varepsilon$ olacak biçimde $a$ seçin. $[-K, K]$ aralığında adımı $\varepsilon / a$ olan sonlu bir $s_1, \ldots, s_N$ ızgarası seçin. $t \in [-K, K]$ ve ona en yakın ızgara noktası $s$ için 1. maddeyi $\varphi_n$ ve $\varphi$ için uygulayınca şu bulunur:
$$ \lvert \varphi_n(t) - \varphi(t) \rvert \le 3\varepsilon + \lvert \varphi_n(s) - \varphi(s) \rvert + 3\varepsilon \le 6\varepsilon + \max_j \lvert \varphi_n(s_j) - \varphi(s_j) \rvert . $$
Sonlu ızgara üzerindeki maksimum, @thm:chf-levy-continuity teoreminin 1. maddesi gereğince $0$'a yakınsar. Yani büyük $n$ için $\sup_{[-K, K]} \lvert \varphi_n - \varphi \rvert \le 7\varepsilon$ olur.
:::

::: solution exr:chf-mgf-moments
1. $t_0$ ve $\lvert y \rvert < h$ olan $y$ sabitleyin. $x = yX$ ile @prop:chf-taylor-bound gereğince $\big\lvert e^{iyX} - \sum_{k \le n} (iyX)^k / k! \big\rvert \le \lvert yX \rvert^{n+1}/(n + 1)!$. Modülü $1$ olan $e^{it_0 X}$ ile çarpın ve beklenen değeri alın. @thm:chf-moments teoreminin 1. maddesi gereğince $\mathbb{E}[(iX)^k e^{it_0 X}] = \varphi_X^{(k)}(t_0)$ olur. Dolayısıyla şu eşitsizlik geçerlidir:
$$ \Big\lvert \varphi_X(t_0 + y) - \sum_{k=0}^{n} \frac{\varphi_X^{(k)}(t_0)}{k!} y^k \Big\rvert \le \frac{\lvert y \rvert^{n+1} m_{n+1}}{(n + 1)!} \le C \Big( \frac{\lvert y \rvert}{h} \Big)^{n+1} \to 0 . $$
2. $Y$ değişkeninin momentleri aynı biçimde bir koşulu sağlar. Çift $k$ için $\mathbb{E} \lvert Y \rvert^k = \mathbb{E} X^k \le m_k$. Tek $k$ için $\lvert y \rvert^k \le 1 + y^{k+1}$ eşitsizliği $\mathbb{E} \lvert Y \rvert^k \le 1 + m_{k+1} \le 1 + C (k + 1)! \, h^{-k-1}$ verir. Bunu $k!$'e bölünce, $(k + 1) 2^{-k}$ sınırlı olduğundan, bir $C'$ için en çok $C' (h/2)^{-k}$ olur. Yani 1. madde, $h$ yerine $h/2$ ile hem $X$ hem $Y$ için geçerlidir. İkisinde de $\varphi^{(k)}(0) = i^k \mathbb{E} X^k$ olduğundan $(-h/2, h/2)$ üzerinde $\varphi_X = \varphi_Y$ olur. @prop:chf-mgf-uniqueness önermesinin ispatındaki adımlar eşitliği $\mathbb{R}$'ye genişletir ve @thm:chf-uniqueness sonucu tamamlar.
3. Standart normal dağılım için $m_{2j} = (2j)!/(2^j j!)$ ve $m_{2j+1} = \sqrt{2/\pi} \, 2^j j!$. İki durumda da $m_k \le k!$ olur, bu yüzden $C = h = 1$ işe yarar. Lognormal dağılım için $m_k = e^{k^2/2}$ ve @chk:chf-mgf içinde olduğu gibi her $h > 0$ için $e^{k^2/2} h^k / k! \to \infty$. Yani böyle $C$ ve $h$ sabitleri yoktur.
:::

::: solution exr:chf-polya-general
1. İki taraf da $[0, \infty)$ üzerinde sürekli, çift ve parçalı doğrusaldır; köşeleri $s_j$ noktalarındadır ve ikisi de $[s_m, \infty)$ üzerinde $0$'dır. $\sum_j c_j (s_j - t)_+$ fonksiyonunun $(s_{j-1}, s_j)$ üzerindeki eğimi $-\sum_{l \ge j} c_l$'dir. $g$'nin oradaki eğimi aynıdır, çünkü $g$'nin eğimi $s_m$'den sonra $0$'dır ve her $s_l$ noktasında $c_l$ kadar artar. Yani iki fonksiyon eşittir ve $c_j (s_j - t)_+ = c_j s_j (1 - t/s_j)_+$ olur. $t = 0$ için $\sum_j c_j s_j = g(0) = 1$ bulunur. $g$ dışbükey olduğundan $c_j$ sayıları en az $0$'dır.
2. Dışbükey ve artmayan bir fonksiyonun artan noktalarda doğrusal interpolasyonu, azalmayan ve en çok $0$ olan eğimler verir. $g(m) > 0$ ise son eğim negatiftir: bir aralıkta $0$ eğim, dışbükeylik gereğince $g$'yi ondan sonra sabit ve pozitif tutardı ve bu $g(t) \to 0$ ile çelişir. Yani genişletme $0$'a ulaşır ve eğimin son $0$'a değişimi bir artıştır. Böylece $g_m$, 1. maddedeki gibidir. Sabit bir $t \ge 0$ ve büyük $m$ için $t$, $[0, m]$ içindeki $k/m$ ve $(k + 1)/m$ ızgara noktaları arasındadır ve $g_m(t)$, $g(k/m)$ ile $g((k + 1)/m)$ arasındadır. Süreklilik gereğince ikisi de $g(t)$'ye yakınsar.
3. 1\. madde ve @prop:chf-polya önermesinin 3. maddesi gereğince, $\nu = \sum_j c_j s_j \delta_{s_j}$ ile her $g_m$ bir karakteristik fonksiyondur. Bunlar her noktada, $0$'da sürekli olan $g$'ye yakınsar. @thm:chf-levy-continuity gereğince $g$ bir karakteristik fonksiyondur. $t > 0$ üzerinde $g(t) = e^{-t^a}$ için $g'(t) = -a t^{a-1} e^{-t^a} < 0$ ve $0 < a \le 1$ için $g''(t) = a t^{a-2} e^{-t^a} (a t^a + 1 - a) \ge 0$. Yani $g$ dışbükeydir ve azalandır, limiti $0$'dır.
:::

::: solution exr:chf-second-derivative
1. $\varphi(h) + \varphi(-h) = 2 \mathbb{E}[\cos hX]$, bu da özdeşliği verir. $\psi(h) = \varphi(h) + \varphi(-h) - 2$ olsun; bu, $\psi(0) = 0$ olan gerçek bir fonksiyondur ve $0$ yakınında $\psi'(h) = \varphi'(h) - \varphi'(-h)$ olur. Şu limit geçerlidir:
$$ \frac{\psi'(h)}{2h} = \frac12 \Big( \frac{\varphi'(h) - \varphi'(0)}{h} + \frac{\varphi'(-h) - \varphi'(0)}{-h} \Big) \to \varphi''(0) , $$
bu yüzden l'Hôpital kuralı $\psi(h)/h^2 \to \varphi''(0)$ verir.
2. $2(1 - \cos hX)/h^2$ değişkenleri en az $0$'dır ve $1 - \cos y = y^2/2 + o(y^2)$ olduğundan $h \to 0$ iken $X^2$'ye yakınsar. $h_n \to 0$ olan bir dizi boyunca Fatou lemması gereğince $\mathbb{E} X^2 \le \liminf \mathbb{E}[2(1 - \cos h_n X)/h_n^2] = -\varphi''(0)$ olur. Yani $\mathbb{E} X^2 < \infty$ olur ve @thm:chf-moments, $\varphi''(0) = -\mathbb{E} X^2$ verir.
:::

::: solution exr:chf-levy-1925
Okuma için bir rehber. Lévy'nin kitabı, @thm:chf-inversion biçiminde bir ters çevirme formülü verir; aralığın uçlarında yarım kütleler vardır. Bu kitaptaki süreklilik teoremi, karakteristik fonksiyonların her sınırlı aralıkta düzgün yakınsamasını ister ve dağılımların yakınsadığı sonucuna varır. Tam ifadeyi metinde kontrol edin. @thm:chf-levy-continuity biçimi yalnızca her noktada yakınsamayı ve limitin $0$'da sürekliliğini ister. Bu daha güçlüdür: $[-K, K]$ üzerinde sürekli fonksiyonların düzgün limiti süreklidir, bu yüzden onun koşulu buradaki koşulu gerektirir. @exr:chf-levy-uniform gereğince yakınsama zaten sınırlı aralıklarda düzgündür. Lévy daha güçlü biçimi sonraki çalışmasında ispatladı.
:::

::: solution exr:chf-cramer-wold-1936
Okuma için bir rehber. Makale, bütün $\langle t, X \rangle$ izdüşümlerinin dağılımlarının $\mathbb{R}^d$ üzerinde bir dağılımı belirlediğini ispatlar. Ayrıca bütün izdüşümlerin dağılımda yakınsamasının vektörlerin dağılımda yakınsamasını verdiğini ispatlar. İspat, @thm:chf-cramer-wold içindeki 2'den 3'e adımda olduğu gibi $\varphi_X(t) = \varphi_{\langle t, X \rangle}(1)$ özdeşliğinden ve $\mathbb{R}^d$ üzerindeki karakteristik fonksiyonlar için bir süreklilik teoreminden geçer. Bu bölümdeki ispat, o süreklilik teoremini koordinatların sıkılığı ve @thm:wconv-prokhorov ile değiştirir, bu yüzden yalnızca $\mathbb{R}^d$ içindeki teklik teoremi gerekir.
:::

::: solution exr:chf-three-uniforms
1. $U_1 + U_2 + U_3$ toplamının $f_3$ yoğunluğu $f_3(x) = \int_{x-1}^{x} f_2(y) \, dy$ ile verilir; burada $f_2$ üçgen yoğunluktur. $[0, 1]$ üzerinde $f_3(x) = \int_0^x y \, dy = x^2/2$. $[1, 2]$ üzerinde $f_3(x) = \int_{x-1}^{1} y \, dy + \int_1^x (2 - y) \, dy = -x^2 + 3x - \frac32$. $[2, 3]$ üzerinde $f_3(x) = \int_{x-1}^{2} (2 - y) \, dy = (3 - x)^2/2$.
2. Go programı $20\,000$ yamuk adımı ve $[-0.5, 3.5]$ içinde $61$ nokta kullanır. En büyük farklar $T = 5$ için $0.00842$, $T = 20$ için $0.00099$ ve $T = 100$ için $0.00002$'dir. $x = 0.5$, $1$ ve $1.5$ noktalarında $T = 100$, kesin değerler olan $0.125$, $0.5$ ve $0.75$'i verir.
3. $\lvert (e^{it} - 1)/(it) \rvert \le 2/\lvert t \rvert$, dolayısıyla $\lvert \varphi(t) \rvert \le 8/\lvert t \rvert^3$ ve kesmenin maliyeti en çok $\frac{1}{2\pi} \cdot 2 \int_T^\infty 8 t^{-3} \, dt = \frac{4}{\pi T^2}$'dir. Üç $T$ değeri için bu $0.0509$, $0.0032$ ve $0.00013$ eder; ölçülen farkların üstündedir. İki düzgün dağılım için farklar $0.10449$, $0.03320$ ve $0.00633$ idi. Üç düzgün dağılımın yoğunluğu sürekli ve türevi süreklidir; karakteristik fonksiyonu $1/t^2$ gibi değil, $1/t^3$ gibi azalır. Daha pürüzsüz bir yoğunluk daha hızlı azalma ve daha küçük bir kesme hatası verir.
:::

::: solution exr:chf-lean
İki parça şu lemmalarla gelir: `μ.real Set.univ` veren ve `probReal_univ` basitleştirme lemmasıyla $1$'e indirgenen `charFun_zero` ile `norm_charFun_le_one`:

```lean
open MeasureTheory

example (μ : Measure ℝ) [IsProbabilityMeasure μ] (t : ℝ) :
    charFun μ 0 = 1 ∧ ‖charFun μ t‖ ≤ 1 :=
  ⟨by simp [charFun_zero], norm_charFun_le_one t⟩
```
:::
