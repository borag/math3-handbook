---
title: Dışbükey fonksiyonlar ve epigrafları
source: content/C4-optimization/02-convex-functions/01-cvxf-definition.md
source_hash: "012f10ea"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'den hatırlayın: dışbükey bir $C \subseteq \mathbb{R}^n$ kümesi üzerinde tanımlı $f \colon C \to \mathbb{R}$ fonksiyonu, şu koşul sağlandığında [[convex-function-rn|dışbükey]] olur:
$$ f((1 - t) x + t y) \le (1 - t) f(x) + t f(y) \qquad \text{şu değerlerin her biri için: } x, y \in C \text{ ve } 0 \le t \le 1 $$ {#eq:cvxf-convex}
(@def:convex-function-rn). Grafiğin iki noktası arasındaki kiriş, grafiğin üzerinde ya da üstünde kalır. $-f$ dışbükey ise $f$ içbükeydir. Tek değişkenli durumda bu, N1'deki [[convex-function|dışbükey fonksiyon]]dur ve N1 bunun için Jensen eşitsizliğini ispatlamıştı (@prop:jensen-finite).

## Genişletilmiş doğruda değerler

Bir optimizasyon probleminde sık sık kısıtlar vardır: dışbükey bir $C$ kümesinin $x$ noktaları üzerinde $f(x)$ değerini minimize edin. Böyle bir problemi, tüm $\mathbb{R}^n$ üzerinde tanımlı tek bir fonksiyon olarak yazmak yararlıdır. Bunun için $+\infty$ değerine izin veririz. Kurallar şunlardır: gerçek $a$ için $a + \infty = \infty$, $t > 0$ için $t \cdot \infty = \infty$ ve $0 \cdot \infty = 0$.

::: definition def:cvxf-extended (Genişletilmiş değerli dışbükey fonksiyon)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ fonksiyonu, @eq:cvxf-convex bütün $x, y \in \mathbb{R}^n$ için geçerliyse dışbükeydir. Tanım kümesi $\operatorname{dom} f = \{ x : f(x) < \infty \}$ kümesidir. Tanım kümesi boş değilse fonksiyona has denir.
:::

::: lean def:cvxf-extended
:::

Dışbükey bir fonksiyonun tanım kümesi dışbükey bir kümedir: $f(x)$ ve $f(y)$ sonluysa @eq:cvxf-convex eşitsizliğinin sağ tarafı sonludur. Dışbükey bir $C$ kümesi üzerindeki dışbükey bir $f$ fonksiyonu, $C$ dışında $+\infty$ değerini alarak $\mathbb{R}^n$ üzerinde bir fonksiyon olur. En basit durum, $C$ üzerinde 0 olan fonksiyondur.

::: definition def:cvxf-indicator (Kümenin gösterge fonksiyonu)
$C \subseteq \mathbb{R}^n$ olsun. Bu **kümenin gösterge fonksiyonu** (indicator function of a set), $x \in C$ için $\iota_C(x) = 0$ ve $x \notin C$ için $\iota_C(x) = +\infty$ olan $\iota_C$ fonksiyonudur.
:::

::: lean def:cvxf-indicator
:::

$\iota_C$ fonksiyonu ancak ve ancak $C$ dışbükeyse dışbükeydir. $f$ fonksiyonunu $C$ üzerinde minimize etme problemi, $f + \iota_C$ fonksiyonunu kısıt olmadan $\mathbb{R}^n$ üzerinde minimize etme problemidir. Bölüm 10 bu biçimi kullanır.

## Epigraf

::: definition def:cvxf-epigraph (Epigraf)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ fonksiyonunun **epigraf**ı (epigraph) şu kümedir:
$$ \operatorname{epi} f = \{ (x, s) \in \mathbb{R}^n \times \mathbb{R} : f(x) \le s \} . $$
:::

::: lean def:cvxf-epigraph
:::

::: proposition prop:cvxf-epigraph-convex (Bir fonksiyon, ancak ve ancak epigrafı dışbükeyse dışbükeydir)
$f \colon \mathbb{R}^n \to \mathbb{R} \cup \{ +\infty \}$ fonksiyonu ancak ve ancak $\operatorname{epi} f$ kümesi $\mathbb{R}^{n+1}$ uzayının dışbükey bir alt kümesiyse dışbükeydir.
:::

::: proof
$f$ dışbükey olsun ve $(x, s)$ ile $(y, r)$ noktaları $\operatorname{epi} f$ içinde olsun. $0 \le t \le 1$ için
$$ f((1 - t) x + t y) \le (1 - t) f(x) + t f(y) \le (1 - t) s + t r , $$
olduğundan $(1 - t)(x, s) + t (y, r)$ noktası $\operatorname{epi} f$ içindedir. Tersine, $\operatorname{epi} f$ dışbükey olsun, $x, y \in \operatorname{dom} f$ alalım ve $0 \le t \le 1$ olsun. $(x, f(x))$ ve $(y, f(y))$ noktaları $\operatorname{epi} f$ içindedir, bu yüzden bunların bileşimi olan $((1 - t) x + t y, (1 - t) f(x) + t f(y))$ noktası da içindedir. Bu, @eq:cvxf-convex eşitsizliğidir. $x$ ya da $y$ noktası $\operatorname{dom} f$ dışındaysa ve $0 < t < 1$ ise @eq:cvxf-convex eşitsizliğinin sağ tarafı $+\infty$ olur ve gösterilecek bir şey kalmaz. $t = 0$ ya da $t = 1$ için iki taraf eşittir.
:::

::: lean prop:cvxf-epigraph-convex
:::

@fig:cvxf-epigraph içindeki resim, dışbükey bir fonksiyonun epigrafını ve dışbükey olmayan bir fonksiyonun epigrafını gösterir. Epigraf sayesinde dışbükey kümeler hakkındaki her önerme, dışbükey fonksiyonlar hakkında bir önerme verir. Bunlardan ikisi hemen çıkar.

::: figure fig:cvxf-epigraph {fig=c4-cvxf-epigraph width=0.9}
(a) Dışbükey $f(x) = \frac12 x^2 + \frac12$ fonksiyonunun epigrafı, bir parabolün üstünde kalan dışbükey bir bölgedir. (b) $g(x) = (x^2 - 1)^2$ fonksiyonunun epigrafında $-1$ ile $1$ arasında bir çukur vardır: $(-1, 0)$ noktasından $(1, 0)$ noktasına giden doğru parçasının iki ucu epigraftadır, ama orta noktası $(0, 0)$ grafiğin altındadır, çünkü $g(0) = 1$.
:::

$\mathbb{R}^n$ içindeki Jensen eşitsizliği @lem:cvxs-combinations lemmasından çıkar. $f$ dışbükey olsun, $x_1, \dots, x_k \in \operatorname{dom} f$ alalım ve toplamı 1 olan $\lambda_1, \dots, \lambda_k \ge 0$ sayıları verilsin. $(x_i, f(x_i))$ noktaları dışbükey $\operatorname{epi} f$ kümesindedir, bu yüzden bunların dışbükey bileşimi de içindedir:
$$ f\Big( \sum_{i=1}^k \lambda_i x_i \Big) \le \sum_{i=1}^k \lambda_i f(x_i) . $$ {#eq:cvxf-jensen}

İkinci sonuç, $f$ fonksiyonunun küçük olduğu noktalarla ilgilidir.

::: definition def:cvxf-sublevel-set (Alt düzey kümesi)
$f$ fonksiyonunun $\alpha \in \mathbb{R}$ düzeyindeki **alt düzey kümesi** (sublevel set) $\{ x : f(x) \le \alpha \}$ kümesidir.
:::

::: lean def:cvxf-sublevel-set
:::

$f$ dışbükeyse ve $f(x), f(y) \le \alpha$ ise $f((1 - t) x + t y) \le (1 - t) \alpha + t \alpha = \alpha$ olur. Yani dışbükey bir fonksiyonun her alt düzey kümesi dışbükeydir. Karşıtı doğru değildir: $\mathbb{R}$ üzerinde $f(x) = x^3$ fonksiyonunun alt düzey kümeleri $(-\infty, \alpha^{1/3}]$ aralıklarıdır ve bunlar dışbükeydir, ama $f$ dışbükey değildir. @sec:cvxf-quasiconvex, alt düzey kümeleri dışbükey olan fonksiyonları inceler. Dışbükey bir $f$ fonksiyonunun minimum noktalarının kümesi $\min f$ düzeyindeki alt düzey kümesidir, bu yüzden o da dışbükeydir.

## Örnekler

Kitabın geri kalanında en çok kullanılan dışbükey fonksiyonlar şunlardır. İspatlar ya @eq:cvxf-convex koşulunu doğrudan kontrol eder ya da @sec:cvxf-first-order kısmındaki testleri kullanır.

1. Afin bir $f(x) = \langle a, x \rangle + b$ fonksiyonu hem dışbükey hem içbükeydir; @eq:cvxf-convex eşitsizliği eşitlik olarak sağlanır.
2. Her norm dışbükeydir. Üçgen eşitsizliğinden ve homojenlikten $\lVert (1 - t) x + t y \rVert \le (1 - t) \lVert x \rVert + t \lVert y \rVert$ bulunur.
3. Bir $A$ matrisi ve bir $b$ vektörü için $f(x) = \lVert Ax - b \rVert^2$ fonksiyonu dışbükeydir. Hesse matrisi $2 A^{\mathsf T} A$ pozitif yarı tanımlıdır, bu yüzden @prop:ext-convex-hessian uygulanır. Bu, en küçük kareler fonksiyonudur.
4. Afin fonksiyonların maksimumu olan $f(x) = \max_i \, (\langle a_i, x \rangle + b_i)$ fonksiyonu dışbükeydir. Epigrafı, $\{ (x, s) : \langle a_i, x \rangle + b_i \le s \}$ yarı uzaylarının kesişimidir ve bu bir çokyüzlüdür.
5. $(0, \infty)$ üzerinde $f(x) = -\log x$ fonksiyonu dışbükeydir, çünkü $f''(x) = 1/x^2 > 0$.
6. $x > 0$ üzerinde negatif entropi $f(x) = \sum_i x_i \log x_i$ dışbükeydir. Hesse matrisi, köşegen elemanları $1/x_i > 0$ olan köşegen matristir. $0 \log 0 = 0$ ile bu fonksiyon, $x \ge 0$ üzerinde sürekli bir dışbükey fonksiyona genişler.
7. $\mathbb{S}^n$ içindeki pozitif tanımlı matrisler üzerinde $f(X) = -\log \det X$ fonksiyonu dışbükeydir. Her doğru üzerindeki kısıtlamasının dışbükey olması yeter. $X$ pozitif tanımlı olsun, $V \in \mathbb{S}^n$ alalım ve $\mu_1, \dots, \mu_n$ sayıları, A1'deki pozitif tanımlı karekök ile $X^{-1/2} V X^{-1/2}$ matrisinin özdeğerleri olsun. O zaman $-\log \det (X + tV) = -\log \det X - \sum_i \log (1 + t \mu_i)$ olur ve bu, $t$'nin dışbükey fonksiyonlarının toplamıdır.

## Log-sum-exp

Bu fonksiyon istatistikte ve Bölüm 9'da karşımıza çıkar.

::: definition def:cvxf-log-sum-exp (Log-sum-exp)
$x \in \mathbb{R}^n$ için $\operatorname{lse}(x) = \log (e^{x_1} + \dots + e^{x_n})$ fonksiyonuna **log-sum-exp** fonksiyonu denir.
:::

::: lean def:cvxf-log-sum-exp
:::

$m = \max_i x_i$ olsun. $e^{x_1} + \dots + e^{x_n}$ toplamı $e^m$ ile $n e^m$ arasındadır, bu yüzden şu eşitsizlikler geçerlidir:
$$ \max_i x_i \le \operatorname{lse}(x) \le \max_i x_i + \log n . $$ {#eq:cvxf-lse-bounds}
Yani log-sum-exp, maksimumdan en çok $\log n$ kadar farklı olan pürüzsüz bir fonksiyondur. Programlar bunu $m + \log \sum_i e^{x_i - m}$ olarak hesaplar: her $e^{x_i - m}$ terimi en çok 1'dir ve toplam taşmaz.

::: proposition prop:cvxf-log-sum-exp (Log-sum-exp dışbükeydir)
$p = p(x)$, elemanları $p_i = e^{x_i} / \sum_j e^{x_j}$ olan vektör olsun. O zaman $\nabla \operatorname{lse}(x) = p$ ve $\nabla^2 \operatorname{lse}(x) = \operatorname{diag}(p) - p p^{\mathsf T}$ olur ve bu matris pozitif yarı tanımlıdır. Yani $\operatorname{lse}$ dışbükeydir.
:::

::: proof
İlk formül zincir kuralıdır, ikincisi $\partial p_i / \partial x_j = p_i \delta_{ij} - p_i p_j$ eşitliğinden çıkar. $v \in \mathbb{R}^n$ için şu eşitsizlik geçerlidir:
$$ v^{\mathsf T} (\operatorname{diag}(p) - p p^{\mathsf T}) v = \sum_i p_i v_i^2 - \Big( \sum_i p_i v_i \Big)^2 \ge 0 , $$
çünkü bu, toplamı 1 olan $p_i > 0$ ağırlıklarıyla dışbükey $u \mapsto u^2$ fonksiyonu için Jensen eşitsizliğidir (@eq:cvxf-jensen). @prop:ext-convex-hessian gereğince $\operatorname{lse}$ dışbükeydir.
:::

::: lean prop:cvxf-log-sum-exp
:::

$p(x)$ vektörü, $x$'in softmax'idir. İspattaki kuadratik form, $p_i$ olasılığıyla $v_i$ değerini alan bir rastgele değişkenin varyansıdır. Bu form ancak ve ancak $v$, $(1, \dots, 1)$ vektörünün bir katıysa 0'dır: bu doğru üzerinde $\operatorname{lse}(x + t \mathbf{1}) = \operatorname{lse}(x) + t$ olur, yani lse dışbükeydir ama kesin dışbükey değildir.

::: check chk:cvxf-definition
$f(x, y) = \max(x + y, \, 2x - y, \, 0)$ fonksiyonu dışbükey midir? 0 düzeyindeki alt düzey kümesini bulun ve neden dışbükey olduğunu söyleyin.
:::
