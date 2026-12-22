---
title: Alıştırmalar
source: content/P3-probability-theory/06-characteristic-functions/exercises.md
source_hash: "14b17853"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:chf-die {level=1}
$X$, hilesiz bir zar atışında gelen sayı olsun; yani $X$, $\{1, \ldots, 6\}$ üzerinde düzgün dağılsın.

1. $\varphi_X(t)$ ifadesini bir toplam olarak ve $e^{it} \ne 1$ için bir kesir olarak yazın.
2. $\varphi_X(\pi)$ ve $\varphi_X(2\pi)$ değerlerini hesaplayın ve ikinci değeri açıklayın.
3. @thm:chf-moments teoremini kullanarak $\varphi_X'(0)$ değerinden $\mathbb{E} X$ değerini bulun.
:::

::: exercise exr:chf-poisson-sum {level=1}
$X$ ve $Y$ bağımsız olsun ve ortalamaları $\lambda$ ve $\kappa$ olan Poisson dağılımlı olsun.

1. $X + Y$ toplamının ortalaması $\lambda + \kappa$ olan Poisson dağılımlı olduğunu ispatlayın.
2. $X - Y$ farkının karakteristik fonksiyonunu bulun. $X - Y$ Poisson dağılımlı mıdır?
:::

::: exercise exr:chf-conjugate {level=1}
$X$ ve $X'$ bağımsız olsun, aynı dağılıma ve $\varphi$ karakteristik fonksiyonuna sahip olsun.

1. $X - X'$ farkının karakteristik fonksiyonunun $\lvert \varphi \rvert^2$ olduğunu, bunun gerçek ve en az $0$ olduğunu gösterin.
2. $X$ Bernoulli($p$) dağılımına sahipse $\lvert \varphi(t) \rvert^2 = 1 - 2p(1 - p)(1 - \cos t)$ olduğunu gösterin ve $X - X'$ farkının dağılımını doğrudan bulun.
:::

::: exercise exr:chf-normal-series {level=2}
$Z$ standart normal olsun.

1. $e^{-t^2/2}$ ifadesini $t$ cinsinden bir kuvvet serisi olarak açın.
2. @thm:chf-moments teoremini kullanarak $k \ge 0$ için $\mathbb{E} Z^{2k} = \frac{(2k)!}{2^k k!}$ ve $\mathbb{E} Z^{2k+1} = 0$ olduğunu gösterin. $k = 1, 2, 3$ için $1$, $3$ ve $15$ değerlerini kontrol edin.
:::

::: exercise exr:chf-symmetric {level=2}
1. $\varphi_X$ fonksiyonunun ancak ve ancak $X$ ile $-X$'in dağılımları aynı ise gerçek olduğunu ve bu durumda $\varphi_X(t) = \mathbb{E}[\cos tX]$ olduğunu ispatlayın.
2. $\{-1, 0, 1\}$ üzerinde gerçek karakteristik fonksiyona sahip bütün dağılımları bulun ve karakteristik fonksiyonu yazın.
:::

::: exercise exr:chf-gamma {level=2}
$r \ge 1$ bir tam sayı ve $\lambda > 0$ olsun. $X$, hızı $\lambda$ olan $r$ tane bağımsız üstel değişkenin toplamı olsun.

1. $\varphi_X(t) = \big(\lambda / (\lambda - it)\big)^r$ olduğunu gösterin.
2. @thm:chf-moments teoremini kullanarak $\mathbb{E} X = r/\lambda$ ve $\mathbb{E} X^2 = r(r + 1)/\lambda^2$ olduğunu gösterin.
:::

::: exercise exr:chf-cauchy-stable {level=2}
$X_1, \ldots, X_n$ bağımsız ve standart Cauchy olsun, $a_1, \ldots, a_n > 0$ olsun.

1. $a_1 X_1 + \cdots + a_n X_n$ toplamının $(a_1 + \cdots + a_n) X_1$ ile aynı dağılıma sahip olduğunu gösterin.
2. Buradan $(X_1 + \cdots + X_n)/n$ ortalamasının her $n$ için standart Cauchy olduğunu çıkarın ve @ex:slaw-cauchy-means örneğini açıklayın.
:::

::: exercise exr:chf-lattice {level=2}
$t_0 \ne 0$ olsun. Şunu ispatlayın: $\lvert \varphi_X(t_0) \rvert = 1$ eşitliği ancak ve ancak hemen hemen kesin olarak $X \in a + \frac{2\pi}{t_0} \mathbb{Z}$ olacak şekilde bir gerçek $a$ sayısı varsa geçerlidir. $\varphi_X(t_0) = e^{i\theta}$ eşitliğini ve $1 - \cos(t_0 X - \theta)$ ifadesinin beklenen değerini kullanın.
:::

::: exercise exr:chf-not-cf {level=2}
@exr:chf-second-derivative alıştırmasının sonucunu kabul edin. $g$ sürekli olsa, $g(0) = 1$ ve $0 < g \le 1$ olsa da $g(t) = e^{-t^4}$ fonksiyonunun bir karakteristik fonksiyon olmadığını gösterin. Önce $g''(0)$ değerini bulun.
:::

::: exercise exr:chf-atoms-sum {level=3}
$X$'in dağılımı $\mu$ ve karakteristik fonksiyonu $\varphi$ olsun.

1. @exr:chf-conjugate ve @prop:chf-atoms sonuçlarını kullanarak şunu ispatlayın:
$$ \sum_{a} \mu(\{a\})^2 = \lim_{T \to \infty} \frac{1}{2T} \int_{-T}^{T} \lvert \varphi(t) \rvert^2 \, dt , $$
burada toplam $\mu$ dağılımının atomları üzerinden alınır.
2. Buradan $\mu$ dağılımının ancak ve ancak limit $0$ ise atomu olmadığını çıkarın. Bunu @exr:chf-conjugate alıştırmasındaki Bernoulli dağılımı ve standart normal dağılım için kontrol edin.
:::

::: exercise exr:chf-levy-uniform {level=3}
$\mathbb{R}$ üzerinde $\mu_n \Rightarrow \mu$ olsun ve karakteristik fonksiyonlar $\varphi_n$ ve $\varphi$ olsun. $\varphi_n \to \varphi$ yakınsamasının her $[-K, K]$ aralığında düzgün olduğunu ispatlayın.

1. $a > 0$ için $\lvert \varphi_n(t) - \varphi_n(s) \rvert \le a \lvert t - s \rvert + 2 \mu_n(\{ \lvert x \rvert > a \})$ olduğunu gösterin.
2. Dizinin sıkılığını (@thm:wconv-prokhorov teoreminin 2. maddesi) ve $[-K, K]$ aralığının sonlu bir ızgarasını kullanın.
:::

::: exercise exr:chf-mgf-moments {level=3}
$X$'in bütün momentleri sonlu olsun, $m_k = \mathbb{E} \lvert X \rvert^k$ olsun ve her $k$ için $m_k / k! \le C h^{-k}$ olsun; burada $C$ ve $h > 0$ sabitlerdir.

1. @prop:chf-taylor-bound önermesini $x = yX$ ile uygulayın, $e^{it_0 X}$ ile çarpın ve beklenen değeri alın. Böylece $\lvert y \rvert < h$ için $\varphi_X(t_0 + y) = \sum_k \varphi_X^{(k)}(t_0) y^k / k!$ olduğunu gösterin.
2. @prop:chf-mgf-uniqueness önermesindeki gibi, her $k$ için $\mathbb{E} Y^k = \mathbb{E} X^k$ olan her $Y$ rastgele değişkeninin $X$ ile aynı dağılıma sahip olduğunu çıkarın.
3. Koşulu standart normal dağılım için kontrol edin ve @ex:chf-lognormal-twins örneğindeki lognormal dağılım için sağlanmadığını gösterin.
:::

::: exercise exr:chf-polya-general {level=3}
Pólya ölçütü. $g$, $g(0) = 1$ olan çift ve sürekli bir fonksiyon olsun. $[0, \infty)$ üzerinde dışbükey ve artmayan olsun ve $t \to \infty$ iken $g(t) \to 0$ olsun.

1. Önce $g$ fonksiyonunun $0 = s_0 < s_1 < \cdots < s_m$ için her $[s_{j-1}, s_j]$ aralığında doğrusal, $[s_m, \infty)$ üzerinde $0$ olduğunu varsayın. $c_j \ge 0$, eğimin $s_j$ noktasındaki artışı olsun. $g(t) = \sum_j c_j s_j (1 - \lvert t \rvert / s_j)_+$ ve $\sum_j c_j s_j = 1$ olduğunu gösterin.
2. Genel $g$ için $g_m$, $0 \le k \le m^2$ olmak üzere $k/m$ noktalarında $g$ ile aynı değerleri alan, bu noktalar arasında doğrusal olan ve sonra son eğimiyle $0$ değerine ulaşana kadar devam eden fonksiyon olsun. $g_m$ fonksiyonunun 1. maddedeki biçimde olduğunu ve her noktada $g_m \to g$ olduğunu gösterin.
3. @prop:chf-polya ve @thm:chf-levy-continuity sonuçlarıyla $g$ fonksiyonunun bir karakteristik fonksiyon olduğunu sonuçlandırın. Bunu $0 < a \le 1$ için $e^{-\lvert t \rvert^a}$ fonksiyonuna uygulayın.
:::

::: exercise exr:chf-second-derivative {level=3}
$\varphi_X$ fonksiyonunun $0$ noktasında iki kez türevlenebilir olduğunu varsayın.

1. $\frac{2 - \varphi(h) - \varphi(-h)}{h^2} = \mathbb{E}\Big[ \frac{2(1 - \cos hX)}{h^2} \Big]$ olduğunu ve bunun $h \to 0$ için $-\varphi''(0)$ değerine yakınsadığını gösterin.
2. Fatou lemmasını (@thm:mct-fatou) kullanarak $\mathbb{E} X^2 \le -\varphi''(0) < \infty$ olduğunu, sonra da $\mathbb{E} X^2 = -\varphi''(0)$ olduğunu ispatlayın.
:::

::: exercise exr:chf-levy-1925 {level=4 source=levy1925}
Lévy'nin 1925 tarihli kitabında karakteristik fonksiyonlar bölümünü okuyun. Onun ters çevirme formülünü ve süreklilik teoreminin kendi biçimini bulun. Limitin $0$ noktasında sürekli olmasını mı, yoksa $0$ yakınında düzgün yakınsamayı mı istiyor? @thm:chf-inversion ve @thm:chf-levy-continuity ile karşılaştırın ve hangi biçimin daha güçlü olduğunu açıklayın.
:::

::: exercise exr:chf-cramer-wold-1936 {level=4 source=cramerwold1936}
Cramér ve Wold'un 1936 tarihli makalesini okuyun. Bugün Cramér-Wold yöntemi denen ifadeyi ve onları bu ifadeye götüren problemi bulun. Onların ispatını, sıkılığı ve @thm:wconv-prokhorov teoremini kullanan @thm:chf-cramer-wold teoreminin ispatıyla karşılaştırın.
:::

::: exercise exr:chf-three-uniforms {level=2 compute=true}
$U_1$, $U_2$ ve $U_3$ bağımsız olsun ve $[0, 1]$ üzerinde düzgün dağılsın.

1. $U_1 + U_2 + U_3$ toplamının yoğunluğunun parçalı ikinci dereceden olduğunu gösterin: $[0, 1]$ üzerinde $x^2/2$, $[1, 2]$ üzerinde $(-2x^2 + 6x - 3)/2$ ve $[2, 3]$ üzerinde $(3 - x)^2/2$.
2. @alg:chf-inversion algoritmasını $\varphi(t) = \big((e^{it} - 1)/(it)\big)^3$ ile kullanarak $T = 5$, $20$ ve $100$ için $[-0.5, 3.5]$ üzerinde bu yoğunluğa olan en büyük farkı hesaplayın.
3. Kesmenin bedelinin en çok $4/(\pi T^2)$ olduğunu ispatlayın ve farkları @sec:chf-inversion kısmındaki açılış örneğinin farklarıyla karşılaştırın. Neden daha hızlı azalıyorlar?
:::

::: exercise exr:chf-lean {level=2 lean=true}
Mathlib'de `MeasureTheory.charFun μ t`, gerçek bir iç çarpım uzayı üzerindeki bir $\mu$ ölçüsünün $\int e^{i \langle x, t \rangle} \, d\mu(x)$ karakteristik fonksiyonudur. @prop:chf-basic önermesinin 1. maddesini ispatlayın: $\mathbb{R}$ üzerindeki bir olasılık için $\varphi(0) = 1$ ve $\lvert \varphi(t) \rvert \le 1$. `charFun_zero` ve `norm_charFun_le_one` lemmalarına bakın.

```lean
open MeasureTheory

example (μ : Measure ℝ) [IsProbabilityMeasure μ] (t : ℝ) :
    charFun μ 0 = 1 ∧ ‖charFun μ t‖ ≤ 1 := by
  sorry
```
:::
