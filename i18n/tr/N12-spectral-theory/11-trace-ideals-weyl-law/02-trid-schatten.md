---
title: "Schatten sınıfları"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/02-trid-schatten.md
source_hash: "a3ef6496"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{H}$ ayrılabilir bir Hilbert uzayı ve $A$ onun üzerinde kompakt bir operatör olsun. $A$'nın $s_1(A) \ge s_2(A) \ge \cdots$ tekil değerlerini @def:cst-singular-values tanımındaki gibi listeleriz ve $n$'den az sayıda varsa $s_n(A) = 0$ deriz. Rayleigh bölümü $\lVert Ax \rVert^2 / \lVert x \rVert^2$ olan $A^* A$ için @thm:cst-min-max gereğince şu geçerlidir:
$$ s_n(A) = \max_{\dim E = n} \; \min_{x \in E, \, \lVert x \rVert = 1} \lVert A x \rVert . $$ {#eq:trid-max-min}
$A^* A$'nın $n$'den az pozitif özdeğeri varsa, boyutu $n$ olan her $E$, $\ker A$ ile kesişir ve iki taraf da $0$'dır.

::: definition def:trid-schatten (Schatten sınıfı)
$1 \le p < \infty$ olsun. $\sum_n s_n(A)^p < \infty$ olan $A$ kompakt operatörlerinin $\mathcal{S}_p$ kümesine **Schatten sınıfı** (Schatten class) denir ve $\lVert A \rVert_{\mathcal{S}_p} = (\sum_n s_n(A)^p)^{1/p}$'dir.
:::

Demek ki $\mathcal{S}_1$ iz sınıfıdır (@def:cst-trace-class), $\mathcal{S}_2$ ise $\lVert A \rVert_{\mathcal{S}_2} = \lVert A \rVert_{HS}$ olan Hilbert-Schmidt sınıfıdır (@prop:cst-hs-compact). Operatör normuyla, yani $s_1$ ile, kompakt operatörler için $\mathcal{S}_\infty$ yazarız. $p < p'$ için $s_n^{p'} \le s_1^{p' - p} s_n^p$ ve $s_1 \le \lVert A \rVert_{\mathcal{S}_p}$ eşitsizlikleri $\lVert A \rVert_{\mathcal{S}_{p'}} \le \lVert A \rVert_{\mathcal{S}_p}$ verir, dolayısıyla $\mathcal{S}_p \subset \mathcal{S}_{p'}$ olur. Bu sınıflara **iz idealleri** (trace ideals) de denir (@thm:trid-ideal). Matrisler için $\lVert A \rVert_{\mathcal{S}_p}$, C3'ün Schatten normudur.

::: example ex:trid-volterra (Volterra operatörü)
$L^2[0, 1]$ üzerindeki $J f(x) = \int_0^x f(y) \, dy$ Volterra operatörünün tekil değerleri $s_k(J) = \frac{2}{(2k - 1)\pi}$'dir (@exr:trid-volterra). Demek ki $J \in \mathcal{S}_p$ olması, ancak ve ancak $p > 1$ ise geçerlidir: $J$, iz sınıfından olmayan bir Hilbert-Schmidt operatörüdür. Ayrıca $\lVert J \rVert_{\mathcal{S}_2}^2 = \frac{4}{\pi^2} \sum_k \frac{1}{(2k - 1)^2} = \frac12$'dir; bu, $\mathbf{1}_{y < x}$ çekirdeğinin karesinin integralidir. @fig:trid-singular-values onu iz sınıfından bir çekirdekle karşılaştırır.
:::

::: figure fig:trid-singular-values {fig=n12-trid-singular-values width=0.95}
Logaritmik ölçeklerde $k$'ye karşı $s_k$ tekil değerleri: kesin değerler (çizgiler) ve boyutu $400$ olan matrislerden elde edilenler (noktalar). (a) Volterra operatörü, eğim $-1$. (b) N7'nin $\min(x, y) - xy$ çekirdeği; $s_k = 1/(k^2 \pi^2)$ ve eğim $-2$.
:::

@eq:trid-max-min eşitliğinden iki kural çıkar. Sınırlı $B$ ve $C$ için şu geçerlidir:
$$ s_n(BAC) \le \lVert B \rVert \, s_n(A) \, \lVert C \rVert . $$ {#eq:trid-sn-ideal}
$B$ için $\lVert BAx \rVert \le \lVert B \rVert \lVert Ax \rVert$ olması yeter. $C$ için, $E$'nin boyutu $n$ olsun. $C$, $E$ üzerinde birebir değilse $AC$ için minimum $0$'dır. Aksi hâlde $CE$'nin boyutu $n$'dir ve $CE$'deki $\lVert Ay \rVert \le s_n(A)$ olan bir $y = Cx$ birim vektörü $\lVert ACx \rVert \le s_n(A) \lVert C \rVert \lVert x \rVert$ verir.

::: theorem thm:trid-ky-fan (Ky Fan eşitsizliği)
$A$ ve $B$ kompakt ve $k \ge 1$ olsun. O zaman, $(x_n)$ ve $(y_n)$, $k$ vektörden oluşan ortonormal aileleri dolaşmak üzere, şu geçerlidir:
$$ \sum_{n \le k} s_n(A) = \sup \Big| \sum_{n \le k} \langle y_n, A x_n \rangle \Big| , $$ {#eq:trid-ky-fan-sup}
ve ayrıca şu geçerlidir:
$$ \sum_{n \le k} s_n(A + B) \le \sum_{n \le k} s_n(A) + \sum_{n \le k} s_n(B) . $$ {#eq:trid-ky-fan}
:::

::: proof
@thm:cst-schmidt ile $Ax = \sum_m s_m \langle e_m, x \rangle \tilde e_m$ yazın. $x_n = e_n$, $y_n = \tilde e_n$ seçimi $\sum_{n \le k} s_n$ toplamını verir ($A$'nın rankı $r < k$ ise $n > r$ için $x_n \in \ker A$ alın). Tersine, $c_m = \sum_{n \le k} \langle e_m, x_n \rangle \langle y_n, \tilde e_m \rangle$ olmak üzere $\sum_{n \le k} \langle y_n, A x_n \rangle = \sum_m s_m c_m$'dir. $a_m = \sum_n |\langle e_m, x_n \rangle|^2$ ve $b_m = \sum_n |\langle \tilde e_m, y_n \rangle|^2$ olsun. Bessel eşitsizliği (@prop:hilb-bessel) $m$'ye göre $\sum_m a_m \le k$ ve $\sum_m b_m \le k$, $n$'ye göre ise $a_m \le 1$ ve $b_m \le 1$ verir. Cauchy-Schwarz eşitsizliğiyle $w_m = |c_m| \le \sqrt{a_m b_m} \le \frac12 (a_m + b_m)$ olur. Demek ki $0 \le w_m \le 1$ ve $\sum_m w_m \le k$'dir ve $s_m$'ler azaldığından şu geçerlidir:
$$ \sum_m s_m w_m - \sum_{m \le k} s_m = \sum_{m \le k} s_m (w_m - 1) + \sum_{m > k} s_m w_m \le s_k \Big( \sum_m w_m - k \Big) \le 0 . $$
Bu, @eq:trid-ky-fan-sup eşitliğini ispatlar. @eq:trid-ky-fan-sup eşitliğinin sağ tarafı $A$'ya göre alt toplamsaldır ve bu, @eq:trid-ky-fan eşitsizliğidir.
:::

C3'ün Ky Fan normları için bu eşitsizliğe **Ky Fan eşitsizliği** (Ky Fan inequality) denir [@fan1951] (@fig:trid-ky-fan). Kısmi toplamlardan $p$-inci kuvvetlere geçmek için diziler üzerine bir lemma kullanırız.

::: figure fig:trid-ky-fan {fig=n12-trid-ky-fan width=0.95}
İki rastgele gerçek $8 \times 8$ matris. (a) $A$, $B$ ve $A + B$'nin tekil değerleri. (b) $s_n(A + B)$'nin kısmi toplamları (düz çizgi), $s_n(A) + s_n(B)$'ninkilerin (kesikli) altında kalır.
:::

::: lemma lem:trid-majorization (Kısmi toplamlar ve dışbükey fonksiyonlar)
$x_1 \ge \cdots \ge x_N$ ve $y_1, \ldots, y_N$ gerçek olsun ve $k = 1, \ldots, N$ için $\sum_{n \le k} x_n \le \sum_{n \le k} y_n$ olsun. $\varphi$, bütün $x_n$ ve $y_n$'leri içeren ve en büyük noktası olmayan bir aralıkta dışbükey ve azalmayan olsun. O zaman $\sum_{n \le N} \varphi(x_n) \le \sum_{n \le N} \varphi(y_n)$'dir.
:::

::: proof
$g_n = \varphi'_+(x_n)$ sağdan türev olsun; bu, $\varphi$'nin $x_n$'deki bir destek doğrusunun eğimidir. O zaman $g_n \ge 0$'dır; $\varphi'_+$ azalmayan olduğundan ve $x_n$'ler azaldığından $g_1 \ge \cdots \ge g_N$'dir ve $\varphi(y_n) \ge \varphi(x_n) + g_n (y_n - x_n)$'dir. $D_k = \sum_{n \le k} (x_n - y_n) \le 0$ ve kısmi toplama ile şu elde edilir:
$$ \sum_{n \le N} \big( \varphi(x_n) - \varphi(y_n) \big) \le \sum_{n \le N} g_n (x_n - y_n) = \sum_{k < N} (g_k - g_{k + 1}) D_k + g_N D_N \le 0 . $$
:::

::: theorem thm:trid-ideal (Schatten sınıfları idealdir)
$1 \le p < \infty$ olsun. O zaman $\mathcal{S}_p$ bir vektör uzayıdır ve $\lVert \cdot \rVert_{\mathcal{S}_p}$ onun üzerinde bir normdur. $A \in \mathcal{S}_p$ ve $B, C$ sınırlı ise $BAC \in \mathcal{S}_p$ ve $\lVert BAC \rVert_{\mathcal{S}_p} \le \lVert B \rVert \lVert A \rVert_{\mathcal{S}_p} \lVert C \rVert$ olur.
:::

::: proof
İkinci iddia, @eq:trid-sn-ideal eşitsizliğinin $p$-inci kuvvetinin alınıp toplanmış hâlidir. @eq:trid-max-min gereğince $s_n(cA) = |c| s_n(A)$'dır ve $\lVert A \rVert_{\mathcal{S}_p} = 0$ yalnızca $A = 0$ için geçerlidir. $A, B \in \mathcal{S}_p$ olsun. @eq:trid-ky-fan gereğince @lem:trid-majorization, $[0, \infty)$ üzerinde $\varphi(s) = s^p$ ile $x_n = s_n(A + B)$ ve $y_n = s_n(A) + s_n(B)$'ye uygulanır. Diziler için Minkowski eşitsizliği (@thm:lsp-minkowski) gereğince şu geçerlidir:
$$ \Big( \sum_{n \le N} s_n(A + B)^p \Big)^{1/p} \le \Big( \sum_{n \le N} \big( s_n(A) + s_n(B) \big)^p \Big)^{1/p} \le \lVert A \rVert_{\mathcal{S}_p} + \lVert B \rVert_{\mathcal{S}_p} . $$
$N \to \infty$ alın. Demek ki $A + B \in \mathcal{S}_p$'dir ve üçgen eşitsizliği geçerlidir.
:::

::: lemma lem:trid-horn (Horn eşitsizliği)
Kompakt $A$, $B$ ve her $k$ için $\prod_{n \le k} s_n(AB) \le \prod_{n \le k} s_n(A) s_n(B)$'dir.
:::

::: proof
Önce, kompakt $C$ için, $(x_j)$, $(y_i)$ ortonormal aileleri üzerinden $M = (\langle y_i, C x_j \rangle)_{i, j \le k}$ olmak üzere $\prod_{n \le k} s_n(C) = \sup |\det M|$'dir. Schmidt çiftleri, determinantı bu olan köşegen bir $M$ verir. Herhangi aileler için, $X, Y \colon \mathbb{C}^k \to \mathcal{H}$ izometrileriyle $M = Y^* C X$'tir, dolayısıyla iki Hilbert uzayı arasındaki dönüşümler için de aynı ispatla geçerli olan @eq:trid-sn-ideal gereğince $s_n(M) \le s_n(C)$'dir ve kutupsal ayrışım (@thm:spec-polar) gereğince $|\det M| = \prod_n s_n(M)$'dir. Şimdi $C = AB$ olsun. Gerdiği uzay $B x_1, \ldots, B x_k$'yi içeren ortonormal bir $(z_l)_{l \le k}$ ailesi seçin. O zaman $\langle y_i, ABx_j \rangle = \sum_l \langle y_i, A z_l \rangle \langle z_l, B x_j \rangle$, iki $k \times k$ matrisin çarpımıdır ve şu geçerlidir:
$$ |\det (\langle y_i, AB x_j \rangle)| = |\det (\langle y_i, A z_l \rangle)| \, |\det (\langle z_l, B x_j \rangle)| \le \prod_{n \le k} s_n(A) \prod_{n \le k} s_n(B) . $$
Supremumu alın.
:::

::: theorem thm:trid-holder (Schatten sınıfları için Hölder eşitsizliği)
$\frac1r = \frac1p + \frac1q$ olmak üzere $1 \le p, q, r < \infty$ olsun. $A \in \mathcal{S}_p$ ve $B \in \mathcal{S}_q$ ise $AB \in \mathcal{S}_r$ ve $\lVert AB \rVert_{\mathcal{S}_r} \le \lVert A \rVert_{\mathcal{S}_p} \lVert B \rVert_{\mathcal{S}_q}$ olur.
:::

::: proof
$N$ için $s_N(AB) > 0$ olsun. @lem:trid-horn gereğince $n \le N$ olan bütün $s_n(A) s_n(B)$'ler pozitiftir ve @lem:trid-majorization, $x_n = \log s_n(AB)$, $y_n = \log (s_n(A) s_n(B))$ ve $\varphi(x) = e^{rx}$'e uygulanır. $p/r$ ve $q/r$ üsleri için Hölder eşitsizliğiyle (@thm:lsp-holder) şu elde edilir:
$$ \sum_{n \le N} s_n(AB)^r \le \sum_{n \le N} s_n(A)^r s_n(B)^r \le \Big( \sum_n s_n(A)^p \Big)^{r/p} \Big( \sum_n s_n(B)^q \Big)^{r/q} . $$
$N$'yi $AB$'nin rankına ya da sonsuza kadar büyütün.
:::

$p = q = 2$ için: iki Hilbert-Schmidt operatörünün çarpımı iz sınıfındandır.

::: check chk:trid-schatten
1. Elemanları $k^{-1/2}$ olan köşegen operatör hangi $p$'ler için $\mathcal{S}_p$'dedir?
2. Her $p$ için $\lVert A \rVert \le \lVert A \rVert_{\mathcal{S}_p}$ olduğunu gösterin.
:::
