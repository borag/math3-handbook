---
title: "Alıştırmalar"
source: content/N12-spectral-theory/05-stone-theorem/exercises.md
source_hash: "30ee477f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:ston-multiplication-generator {level=1}
$g$, σ-sonlu bir $(X, \mu)$ ölçü uzayı üzerinde gerçek ölçülebilir bir fonksiyon ve $U(t)$, $L^2(X, \mu)$ üzerinde $e^{itg}$ ile çarpma olsun. $U$'nun, üreteci maksimal $\{ u : g u \in L^2 \}$ tanım kümesi üzerindeki $M_g$ olan güçlü sürekli bir üniter grup olduğunu doğrudan gösterin.
:::

::: exercise exr:ston-weyl-relations {level=1}
$L^2(\mathbb{R})$'de maksimal tanım kümesi üzerinde $Q = M_x$ ve $H^1(\mathbb{R})$ üzerinde $P = -i \frac{d}{dx}$ olsun. $e^{itQ}$ ve $e^{isP}$'yi bulun ve bütün gerçek $s$ ve $t$ için $e^{isP} e^{itQ} = e^{ist} e^{itQ} e^{isP}$ Weyl bağıntısını ispatlayın. @eq:ubd-ccr içindeki $(P Q - Q P) u = -i u$ komütasyon bağıntısını yeniden elde etmek için, $u \in \mathcal{S}(\mathbb{R})$'ye uygulanan Weyl bağıntısının $s = t = 0$'da türevini alın.
:::

::: exercise exr:ston-oscillator-period {level=1}
$\bar H$, özdeğerleri $2\pi(2n + 1)$ ve Hermite fonksiyonları $e_n$ olan, @prop:spub-oscillator önermesinin salınıcısı olsun ve $(\Pi u)(x) = u(-x)$ olsun. $e_n(-x) = (-1)^n e_n(x)$ olduğunu gösterin ve $e^{-i\bar H/4} = -i \Pi$ ve $e^{-i\bar H/2} = -I$ olduğunu çıkarın. Demek ki $e^{-it\bar H}$ grubunun periyodu $1$'dir ve $-1$ fazı farkıyla $\frac12$'dir. $u(x) = e^{-\pi(x - a)^2}$ için $e^{-i\bar H/4} u$ nedir?
:::

::: exercise exr:ston-dilation-unitary {level=1}
$L^2(\mathbb{R}^n)$ üzerinde $(U(\theta) f)(x) = e^{n\theta/2} f(e^\theta x)$ olsun. $U(\theta)$'nın üniter olduğunu, $U(\theta + \varphi) = U(\theta) U(\varphi)$ olduğunu ve $U(\theta)^{-1} = U(-\theta)$ olduğunu gösterin. $g(x) = e^{-\pi |x|^2}$ için $\langle g, U(\theta) g \rangle / \lVert g \rVert^2 = (\cosh \theta)^{-n/2}$ olduğunu gösterin.
:::

::: exercise exr:ston-exp-multiplication {level=2}
$\mathcal{H}$ ayrılabilir olsun. @prop:ston-exp önermesini, @thm:spub-multiplication-form ve @exr:ston-multiplication-generator ile yeniden ispatlayın: $L^2(X, \mu)$ üzerinde $A = M_g$ durumuna indirgeyin ve üç maddenin her birinin üniter bir uzay değişikliği altında değişmez olduğunu kontrol edin.
:::

::: exercise exr:ston-spectral-mapping {level=2}
@prop:ston-spectral-mapping önermesini ispatlayın. $z$, $f$'nin $E$-esas görüntüsündeyse $\lVert (f(A) - z) x \rVert \le \varepsilon$ olan $x$ birim vektörleri bulun; değilse $f(A) - z$'nin tersini alın. Sürekli $f$ için @prop:spub-spectrum-support önermesini kullanın. $L^2(\mathbb{R})$ üzerinde $A = M_x$ için $\sigma(\chi_{\mathbb{Q}}(A))$'yı bulun.
:::

::: exercise exr:ston-fractional {level=2}
@prop:ston-fractional önermesini ispatlayın. $x \in D(A)$ için $\lVert x - e^{-tA} x \rVert \le \min(\lVert x \rVert, t \lVert A x \rVert)$ olduğunu ve $[a, b]$ üzerindeki integralin sınırlı bir $h_{a, b}$ fonksiyonu için $h_{a, b}(A) x$ olduğunu gösterin; @prop:ston-calculus-rules önermesinin 3. maddesiyle $a \to 0$ ve $b \to \infty$ alın.
:::

::: exercise exr:ston-weak-continuity {level=2}
$U$, @def:ston-unitary-group tanımının koşullarını şu farkla sağlasın: bütün $x$ ve $y$ için yalnızca $t \mapsto \langle y, U(t) x \rangle$'in sürekli olduğu varsayılsın. $\lVert U(t) x - x \rVert^2 = 2 \lVert x \rVert^2 - 2 \operatorname{Re} \langle x, U(t) x \rangle$ olduğunu gösterin ve $U$'nun güçlü sürekli olduğunu çıkarın. Aynı argüman büzülmelerden oluşan bir aile için de işler mi?
:::

::: exercise exr:ston-ac-decay {level=2}
@prop:ston-ac-decay önermesini ispatlayın. $y = x \in \mathcal{H}_{ac}$ için, @thm:radn-radon-nikodym gereğince $\rho \in L^1(\mathbb{R})$ ile $\mu_x = \rho \, d\lambda$ yazın ve dönüş genliğini $\hat \rho$ ile ifade edin. Genel $y$ için kutuplama kullanın. $-\frac{d^2}{dx^2}$ için $2^{1/4} e^{-\pi x^2}$ Gauss fonksiyonunun genliğinin $|2\pi t|^{-1/2}$ gibi azaldığını gösterin.
:::

::: exercise exr:ston-half-line {level=3}
$L^2(0, \infty)$ üzerinde, $t \ge 0$ olmak üzere, $(S(t) u)(x)$, $x > t$ için $u(x - t)$ ve $x < t$ için $0$ olsun. Her $S(t)$'nin bir izometri olduğunu ve üniter olmadığını, $S(s + t) = S(s) S(t)$ olduğunu ve $t \mapsto S(t) u$'nun sürekli olduğunu gösterin. $S(t)^*$'ı bulun. $\{ u \in H^1(0, \infty) : u(0) = 0 \}$ üzerinde $B = -i \frac{d}{dx}$ olsun. $u \in D(B)$ için $(S(t) u - u)/t \to -u'$ olduğunu, $B$'nin kapalı ve eksiklik indeksleri $(1, 0)$ olan simetrik bir operatör olduğunu (@def:sadj-deficiency-indices), $B$'nin öz-eşlenik genişlemesi olmadığını ve $L^2(0, \infty)$ üzerinde bütün $t \ge 0$ için $U(t) = S(t)$ olan bir $U$ üniter grubu bulunmadığını gösterin.
:::

::: exercise exr:ston-rage-pp {level=3}
@thm:ston-rage teoreminin 2. maddesini ispatlayın. $\mathcal{H}_{pp}$'nin, $A$'nın özvektörlerinin kapalı germesi olduğunu gösterin ve $x \in \mathcal{H}_{pp}$'yi, ortonormal $\varphi_k$ özvektörleri ve $\lambda_k$ özdeğerleriyle $\sum_k c_k \varphi_k$ olarak yazın. Yörüngenin, $|a_k| = |c_k|$ olan $\sum_k a_k \varphi_k$'lerin kümesinde bulunduğunu ve bu kümenin kompakt olduğunu gösterin. $L^2(\mathbb{R}^n)$ üzerinde $A = H$ için $R \to \infty$ iken $\sup_t \lVert \chi_{\{|x| > R\}} e^{-itH} x \rVert \to 0$ olduğunu çıkarın.
:::

::: exercise exr:ston-oscillator-core {level=3}
$\mathcal{S}(\mathbb{R}^n)$ üzerinde $H_n = -\Delta + 4\pi^2 |x|^2$ olsun. @prop:spub-oscillator önermesinin Hermite fonksiyonlarının $\Phi_k(x) = e_{k_1}(x_1) \cdots e_{k_n}(x_n)$ çarpımlarının $L^2(\mathbb{R}^n)$'nin bir ortonormal tabanını oluşturduğunu verilmiş kabul edin ve $\bar H_n$, $\Phi_k$ tabanında köşegen olan, maksimal tanım kümesi üzerinde $\bar H_n \Phi_k = 2\pi (2|k| + n) \Phi_k$ ile verilen öz-eşlenik operatör olsun. @thm:ston-core ile, $\mathcal{S}(\mathbb{R}^n)$'nin $\bar H_n$ için bir öz tanım kümesi olduğunu ve $\bar H_n$'nin $H_n$'yi genişlettiğini gösterin. Sonra $e^{2\theta} = 1/2\pi$ olan $U(\theta)$ genleşmesi ve @prop:ston-dilation ile, $\mathcal{S}(\mathbb{R}^n)$'nin $-\Delta + |x|^2$'nin, özdeğerleri $2|k| + n$ olan kapanışı için bir öz tanım kümesi olduğunu gösterin.
:::

::: exercise exr:ston-euler-rate {level=3}
@eq:ston-euler içindeki $\delta_n$ sayısının $\delta_n \le 1/n$ eşitsizliğini sağladığını, dolayısıyla her $A \ge 0$ ve $t \ge 0$ için $\lVert (1 + \frac tn A)^{-n} - e^{-tA} \rVert \le \frac1n$ olduğunu gösterin. $s = \sqrt n$'de ayırın: $s \le \sqrt n$ için $0 \le s - n \log(1 + \frac sn) \le \frac{s^2}{2n}$'yi kullanın, $s \ge \sqrt n$ için $(1 + \frac{1}{\sqrt n})^{-n} \le e^{1/2 - \sqrt n} \le \frac1n$ olduğunu gösterin. $n \delta_n \to 2 e^{-2}$ olduğunu gösterin.
:::

::: exercise exr:ston-strang-order {level=3}
$A$ ve $B$ sınırlı ve öz-eşlenik, $S(\tau) = e^{i\tau A/2} e^{i\tau B} e^{i\tau A/2}$ ve $V(\tau) = e^{i\tau(A + B)}$ olsun. $\tau^2$ mertebesindeki terimlere kadar açarak ve kalanı kuvvet serilerinin kuyruklarıyla sınırlayarak $S(\tau) - V(\tau) = O(\tau^3)$ olduğunu gösterin. $C$, $\lVert A \rVert + \lVert B \rVert$'ye bağlı olmak üzere $|t| \le 1$ için $\lVert S(t/n)^n - V(t) \rVert \le C |t|^3 / n^2$ olduğunu çıkarın. $S(\tau) S(-\tau) = I$ eşitliğinin, küçük $\tau$ için $\log S(\tau)$'nun $\tau$'ya göre neden tek fonksiyon olmasını sağladığını, dolayısıyla onda neden $\tau^4$ mertebesinde bir terim görünmediğini açıklayın.
:::

::: exercise exr:ston-stone-announcement {level=4 source=stone1932b}
Bu alıştırma, Stone'un makalesinin [@stone1932b] teoremini pozitif tanımlı fonksiyonlar yoluyla ispatlar. $\mathbb{R}$ üzerindeki bir $\varphi$ fonksiyonu, bütün sonlu $t_j$, $c_j$ aileleri için $\sum_{j, k} \overline{c_j} c_k \varphi(t_k - t_j) \ge 0$ ise pozitif tanımlıdır. Bochner teoremini verilmiş kabul edin: sürekli pozitif tanımlı bir $\varphi$, biricik bir sonlu pozitif $\mu$ ölçüsü için $\int e^{it\lambda} \, d\mu(\lambda)$'dır.

1. $U$ güçlü sürekli bir üniter grup olsun. $\varphi_x(t) = \langle x, U(t) x \rangle$'in sürekli ve pozitif tanımlı olduğunu gösterin ve $\mu_x(\mathbb{R}) = \lVert x \rVert^2$ olan $\mu_x$ ölçülerini elde edin.
2. Kutuplamayla, $\langle y, U(t) x \rangle = \int e^{it\lambda} \, d\mu_{y, x}$ olan karmaşık $\mu_{y, x}$ ölçülerini elde edin ve $E(\Omega)$'yı $\langle y, E(\Omega) x \rangle = \mu_{y, x}(\Omega)$ ile tanımlayın. $E(\Omega)$'nın sınırlı ve öz-eşlenik olduğunu gösterin.
3. Grup yasasından ve Bochner teoremindeki ölçünün biricikliğinden, $\mu_{y, U(s) x} = e^{is\lambda} \mu_{y, x}$ olduğunu, sonra $E(\Omega) U(s) = U(s) E(\Omega)$ ve $E(\Omega) E(\Omega') = E(\Omega \cap \Omega')$ olduğunu gösterin. Demek ki $E$ izdüşüm değerli bir ölçüdür.
4. $A = \int \lambda \, dE(\lambda)$ olsun. $U(t) = e^{itA}$ olduğunu gösterin.

@thm:ston-stone teoreminin ispatıyla karşılaştırın: iki yolun her biri $U$'nun sürekliliğini nerede kullanır?
:::

::: exercise exr:ston-ruelle {level=4 source=ruelle1969}
$H$, $L^2(\mathbb{R}^n)$'de öz-eşlenik, $\chi_R$, $\{ |x| \le R \}$ kümesinin gösterge fonksiyonu olsun ve her $R$ için $\chi_R (H + i)^{-1}$'in kompakt olduğunu varsayalım. Ruelle iki spektral alt uzayı durumlarının hareketiyle nitelendirdi [@ruelle1969]. Şunu ispatlayın:
$$ \begin{gathered} \mathcal{H}_c = \Big\{ x : \lim_{T \to \infty} \frac1T \int_0^T \lVert \chi_R e^{-itH} x \rVert^2 \, dt = 0 \text{, şu sayıların her biri için: } R \Big\} , \\ \mathcal{H}_{pp} = \Big\{ x : \lim_{R \to \infty} \sup_{t} \lVert (1 - \chi_R) e^{-itH} x \rVert = 0 \Big\} . \end{gathered} $$
$\subset$ için @ex:ston-sech-well örneğindeki gibi ilerleyin ve @exr:ston-rage-pp alıştırmasını kullanın. $\supset$ için $x = x_{pp} + x_c$ yazın ve $x$ üzerindeki koşulun $x_{pp}$'ye ya da $x_c$'ye geçtiğini gösterin.
:::

::: exercise exr:ston-harmonic-split {level=2 compute=true}
`examples/N12/stone` paketindeki `Evolve` fonksiyonuyla, $u(0, x) = e^{-\pi(x - 1)^2}$ ile $i u_t = -u_{xx} + 4\pi^2 x^2 u$ denklemini, uzunluğu $L = 8$ olan $N = 256$ noktalı bir kutuda çözün. @exr:ston-oscillator-period gereğince $t = \frac14$'deki kesin çözüm $-i e^{-\pi(x + 1)^2}$'dir. Lie ve Strang adımlarının göreli hatalarını, $t = \frac14$'de $n = 50, 100, 200, 400, 800$ adım için ve $t = \frac18$'de, $25600$ adımlı Strang adımına göre, $n = 50, 100, 200, 400$ için hesaplayın. Mertebeleri bulun ve Lie adımının mertebesinin neden $t = \frac14$'de $2$ ve $t = \frac18$'de $1$ olduğunu @eq:ston-lie-strang ile açıklayın.
:::

::: exercise exr:ston-exp-unitary {level=2 lean=true}
Karmaşık bir Hilbert uzayı üzerindeki sınırlı öz-eşlenik bir `a : H →L[ℂ] H` operatörü için, `NormedSpace.exp (Complex.I • a)`'nın üniter olduğunu, `selfAdjoint.expUnitary` ile, Mathlib kullanarak Lean'de ispatlayın. Sonra, $U(t)$, `selfAdjoint.expUnitary (t • ⟨a, ha⟩)` olmak üzere, $U(s + t) = U(s) U(t)$ grup yasasını `Commute.expUnitary_add` ile ispatlayın.
:::

## Konuşalım

- Üretecin neden $i$ çarpanıyla tanımlandığını ve $A$ üstten sınırsız iken $e^{tA}$ için neyin bozulduğunu açıklayın.
- @exr:ston-ruelle alıştırmasının iki tanımı, bir fizikçinin bağlı durumlar ve saçılma durumları ile kastettiğiyle uyuşur mu?
- Proje: `Evolve` ile, @fig:ston-split-step içindeki paketi engele $1$ ile $4$ arasındaki ortalama momentumlarla gönderin ve geçen kütleyi enerjiye karşı çizin.
