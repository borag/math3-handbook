---
title: Alıştırmalar
source: content/N5-complex-analysis/02-complex-power-series/exercises.md
source_hash: "bbaea82c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cps-radii {level=1}
Her serinin yakınsaklık yarıçapını bulun.

1. $\sum_{n \ge 1} \dfrac{(1 + i)^n}{n} z^n$.
2. $\sum_{n \ge 1} \dfrac{n!}{n^n} z^n$.
3. $\sum_{n \ge 0} 2^n z^{3n}$.
4. $\sum_{n \ge 0} \dfrac{z^n}{2^n + i^n}$.
:::

::: exercise exr:cps-values {level=1}
Her sayıyı $x + iy$ biçiminde, hem tam değeriyle hem de üç ondalık basamakla yazın.

1. $e^{-1 + 3\pi i/4}$ ve $e^{i\pi/2} e^{-i\pi/6}$.
2. $\sin(i)$, $\cos(\pi + i)$ ve $\sin(\frac{\pi}{2} + i \ln 2)$.
3. $\operatorname{Log}(1 - i)$ ve $\operatorname{Log}(-3 - 4i)$.
:::

::: exercise exr:cps-all-values {level=1}
1. $i^i$ ifadesinin bütün değerlerini bulun ve hepsinin gerçek olduğunu gösterin.
2. $(-1)^{1/3}$ ifadesinin bütün değerlerini bulun ve esas değeri işaretleyin.
3. $(1 + i)^{1 + i}$ ifadesinin esas değerini üç ondalık basamakla bulun.
:::

::: exercise exr:cps-modulus-exp {level=2}
1. $|e^z| = e^{\operatorname{Re} z}$ ve $\overline{e^z} = e^{\bar z}$ olduğunu gösterin.
2. $|e^{z}| \le e^{|z|}$ olduğunu ve eşitliğin ancak ve ancak $z$, $z \ge 0$ olan bir gerçek sayı ise sağlandığını gösterin.
3. $|e^{iz}| > 1$ olan bütün $z$ sayılarını ve $|e^{z^2}| = 1$ olan bütün $z$ sayılarını bulun.
:::

::: exercise exr:cps-cos-zeros {level=2}
1. Üstel biçimden yola çıkarak, ancak ve ancak $z = \frac{\pi}{2} + k\pi$, $k \in \mathbb{Z}$ ise $\cos z = 0$ olduğunu gösterin.
2. $|\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y$ olduğunu gösterin.
3. $\cos z = -2$ denklemini çözün.
:::

::: exercise exr:cps-log-series {level=2}
1. $\sum_{n \ge 1} (-1)^{n-1} z^n/n$ serisinin yakınsaklık yarıçapının $1$ olduğunu ve birim çember üzerinde $z = -1$ dışında yakınsadığını gösterin.
2. $|z| < 1$ için $\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \ge 0} \frac{z^{2k+1}}{2k + 1}$ olduğunu gösterin.
3. Madde 2'yi $z = 1/3$ ile kullanarak $\ln 2$ değerini altı ondalık basamakla hesaplayın. Kaç terime ihtiyacınız var?
:::

::: exercise exr:cps-pythagoras {level=2}
1. @eq:cps-sin-cos serisini ve @thm:cauchy-product teoremini kullanarak $m \ge 1$ için $\cos^2 z + \sin^2 z$ ifadesindeki $z^{2m}$ katsayısının $\frac{(-1)^m}{(2m)!} \sum_{j=0}^{2m} (-1)^j \binom{2m}{j}$ olduğunu gösterin.
2. Buradan her $z \in \mathbb{C}$ için $\cos^2 z + \sin^2 z = 1$ olduğunu çıkarın.
3. @eq:cps-sin-cos-exp denkleminden ikinci bir ispat verin.
:::

::: exercise exr:cps-sqrt-continuity {level=2}
1. Esas karekökün $0$ dahil olmak üzere $\mathbb{C} \setminus (-\infty, 0)$ üzerinde sürekli olduğunu gösterin.
2. Esas karekökün $(-\infty, 0)$ aralığının hiçbir noktasında sürekli olmadığını gösterin.
3. $z \mapsto z^{1/2}$ esas kuvvetinin $0$ noktasında holomorf olmadığını gösterin.
:::

::: exercise exr:cps-exp-compute {level=2 compute=true}
1. `examples/N5/series` ile ya da kendi programınızla $z = 10i$, $100i$, $1000i$, $20 + 20i$ ve $-30$ için $e^z$ değerini @alg:cps-exp algoritmasıyla hesaplayın. Yarılama sayısını, terim sayısını, hata sınırını ve gerçek bağıl hatayı bildirin.
2. $z = 30i$, $100i$ ve $-30$ için düz $\sum z^n/n!$ serisini kayan noktalı sayılarla toplayın ve sonuçları karşılaştırın.
3. Sınırın neden $|z|$ gibi büyüdüğünü açıklayın.
:::

::: exercise exr:cps-lean {level=2 lean=true}
1. Lean ve Mathlib ile `Complex.exp_periodic` ve `Function.Periodic.int_mul` kullanarak her $n$ tam sayısı için $e^{z + 2\pi i n} = e^z$ önermesini yazın ve ispatlayın.
2. `Complex.exp_eq_one_iff` önermesini bulun ve @thm:cps-exp-periodic teoremiyle karşılaştırın.
3. `Complex.log_exp` önermesini bulun. Hangi varsayım @prop:cps-exp-strip önermesindeki şeride karşılık gelir?
:::

::: lean exr:cps-lean
:::

::: exercise exr:cps-holomorphic-recentering {level=3}
@thm:cps-holomorphic teoreminin @thm:cps-recentering teoreminden çıkan ikinci bir ispatı.

1. $|z - b| < \rho$ için $f(z) = \sum_k b_k (z - b)^k$ olsun. $|z - b| \le \rho/2$ için bir $C$ sabitiyle $|f(z) - b_0 - b_1(z - b)| \le C |z - b|^2$ olduğunu gösterin.
2. Buradan $f$ fonksiyonunun $b$ noktasında karmaşık türevlenebilir olduğunu ve $f'(b) = b_1$ olduğunu çıkarın.
3. $k = 1$ için @eq:cps-recentering denklemini kullanarak $f'(b) = \sum_n n a_n (b - c)^{n-1}$ olduğunu gösterin.
:::

::: exercise exr:cps-periods-subgroup {level=3}
@thm:cps-exp-periodic teoreminin ikinci iddiasının ikinci bir ispatı. $P = \{ w \in \mathbb{C} : e^{z + w} = e^z \text{ şu değerlerin her biri için: } z \}$ olsun.

1. $P = \{ w : e^w = 1 \}$ olduğunu ve $P$ kümesinin $(\mathbb{C}, +)$ grubunun bir alt grubu olduğunu gösterin.
2. $|w| \le 1/2$ için $|e^w - 1| \ge |w|/2$ olduğunu gösterin ve buradan $P \cap D(0, 1/2) = \{0\}$ sonucunu çıkarın.
3. $P \subseteq i\mathbb{R}$ olduğunu ve $D(0, 1/2)$ içindeki tek noktası $0$ olan her $i\mathbb{R}$ alt grubunun, bir $t \ge 0$ için $i t \mathbb{Z}$ biçiminde olduğunu gösterin. $t$ değerini bulun.
:::

::: exercise exr:cps-no-sqrt {level=3}
1. $g$ fonksiyonu $|z| = 1$ birim çemberi üzerinde sürekli olsun ve $g(z)^2 = z$ sağlansın. $h(t) = g(e^{it}) e^{-it/2}$ fonksiyonunun $[0, 2\pi]$ üzerinde sürekli olduğunu ve değerlerinin $\{1, -1\}$ kümesinde olduğunu gösterin.
2. Buradan $h$ fonksiyonunun sabit olduğunu çıkarın ve $h(0)$ ile $h(2\pi)$ değerlerinden bir çelişki türetin.
3. Bir açık küme üzerinde logaritmanın bir $L$ dalının $e^{L/2}$ karekökünü verdiğini gösterin. Böylece madde 2, @prop:cps-no-global-log önermesinin ikinci bir ispatını verir.
:::

::: exercise exr:cps-recentering-radius {level=3}
1. $f(z) = 1/(1 - z)$ fonksiyonunun $|b| < 1$ olan bir $b$ noktası çevresindeki serisini bulun ve yarıçapının $|1 - b|$ olduğunu gösterin. Hangi $b$ için bu yarıçap, @thm:cps-recentering teoreminin vaat ettiği $1 - |b|$ yarıçapına eşittir?
2. $f(z) = \sum_{n \ge 0} z^{2^n}$ olsun ve $\eta = e^{2\pi i j/2^m}$ alın. $t$ aşağıdan $1$'e giderken $f(t\eta) \to \infty$ olduğunu ve $f$ fonksiyonunun $b = r\eta$, $0 \le r < 1$ çevresindeki serisinin yarıçapının $1 - r$ olduğunu gösterin.
3. $c \in \mathbb{C}^-$ için $\operatorname{Log}$ fonksiyonunun $c$ çevresindeki serisinin yarıçapını bulun ve $\operatorname{Re} c < 0$ olduğunda serinin kesimin altında $\operatorname{Log}$ fonksiyonundan farklı olduğunu gösterin.
:::

::: exercise exr:cps-fejer {level=4 source=landau1929}
Yakınsaklık yarıçapı $1$ olan, birim çember üzerinde yakınsayan ama düzgün yakınsamayan bir kuvvet serisi kuracağız. $L_n(w) = \sum_{k=1}^{n} w^k / k$ ve $V_n(w) = (1 - w^n) L_n(w)$ alın. $V_n$, $2n$ dereceli bir polinomdur.

1. $|w| = 1$, $w \ne 1$ ve her $p$ için $\left| \sum_{k=1}^{p} w^k/k \right| \le 2/|1 - w|$ olduğunu gösterin. @ex:cps-boundary örneğini kullanın.
2. $V_n(w) = \sum_{m=1}^{2n} v_m w^m$ yazın. $|w| = 1$, $w \ne 1$ için her $\sum_{m \le p} v_m w^m$ kısmi toplamının modülünün en çok $\min(2 H_n, 4/|1 - w|)$ olduğunu gösterin. Burada $H_n = \sum_{k \le n} 1/k$.
3. $\varepsilon_j = 1/j^2$, $n_j = \lceil e^{j^2} \rceil$ ve $\alpha_j = j^{-1/2}$ alın. $m_1 = 0$, $m_{j+1} = m_j + 2n_j$ olsun ve $\sum c_m z^m$, derece aralıkları ayrık olan $\varepsilon_j z^{m_j} V_{n_j}(z e^{-i \alpha_j})$ terimlerinin toplamı olsun. Serinin yakınsaklık yarıçapının $1$ olduğunu ve çemberin her noktasında yakınsadığını gösterin.
4. Bir kısmi toplamı $z = e^{i \alpha_j}$ noktasında hesaplayarak yakınsamanın çember üzerinde düzgün olmadığını gösterin.
:::

::: exercise exr:cps-exp-unique {level=4 source=steinshakarchi2003}
1. $f$, $\mathbb{C}$ üzerinde holomorf olsun ve $f' = f$, $f(0) = 1$ sağlansın. $f(z) = e^z$ olduğunu gösterin. $f(z) e^{-z}$ ifadesinin türevini alın.
2. $p_n(z) = \sum_{k=0}^{n} z^k / k!$ polinomunun $|e^z - p_n(z)| \le \frac{|z|^{n+1}}{(n+1)!} e^{|z|}$ eşitsizliğini sağladığını gösterin.
3. $p_n$ polinomunun, küçük $|z|$ için $|e^z - p(z)| \le C |z|^{n+1}$ sağlayan, derecesi en çok $n$ olan tek $p$ polinomu olduğunu gösterin.
4. $g$, $\mathbb{C}$ üzerinde holomorf olsun, $g(z + w) = g(z) g(w)$ ve $g'(0) = a$ sağlansın ve $g$ özdeş olarak $0$ olmasın. $g(z) = e^{az}$ olduğunu gösterin.
:::
