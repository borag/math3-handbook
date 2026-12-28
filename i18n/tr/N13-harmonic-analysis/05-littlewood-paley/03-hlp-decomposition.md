---
title: "Pürüzsüz ayrışım"
source: content/N13-harmonic-analysis/05-littlewood-paley/03-hlp-decomposition.md
source_hash: "a74106b7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi $\mathbb{R}^n$ üzerindeki bir fonksiyonu, frekansların her oktavı için bir tane olmak üzere, parçalara ayırıyoruz. Keskin bir $1_{\{2^j \le |\xi| < 2^{j+1}\}}$ kesiminin yavaş azalan bir çekirdeği vardır ve yüksek boyutlarda bu kesim $p \ne 2$ için $L^p$ üzerinde sınırlı bile değildir (Bölüm 12). Bu yüzden örtüşen pürüzsüz fonksiyonlarla keseriz.

$s > 0$ için $\eta(s) = e^{-1/s}$ ve $s \le 0$ için $\eta(s) = 0$ olsun. $\mathbb{R}^n$ üzerinde, dönüşümü şu olan $\Phi$ Schwartz fonksiyonunu sabit tutarız:
$$ \hat\Phi(\xi) = \frac{\eta(2 - |\xi|)}{\eta(2 - |\xi|) + \eta(|\xi| - 1)} , \qquad \text{ve} \quad \hat\psi(\xi) = \hat\Phi(\xi) - \hat\Phi(2\xi) . $$ {#eq:hlp-cutoff}
Demek ki $\hat\Phi$ pürüzsüz ve radyaldir ve değerleri $[0, 1]$'dedir. $|\xi| \le 1$ için $1$, $|\xi| \ge 2$ için $0$'dır ve $\hat\psi \ge 0$, $\frac12 \le |\xi| \le 2$ dışında $0$'dır. $\Phi$ de $\psi$ de gerçektir ve çift fonksiyondur. Yalnızca bu özellikleri kullanırız, dolayısıyla bunları taşıyan başka her seçim, başka sabitlerle aynı teoremleri verir.

::: definition def:hlp-pieces (Parçalar) {lean="none: Mathlib has no Littlewood-Paley decomposition"}
$1 \le p \le \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ ve $j \in \mathbb{Z}$ için şunlar tanımlansın:
$$ \Delta_j f = f * \psi_{2^{-j}} , \qquad \Delta_{<j} f = f * \Phi_{2^{1-j}} . $$ {#eq:hlp-pieces}
$(\Delta_j f)_{j \in \mathbb{Z}}$ ailesi $f$'nin **Littlewood-Paley ayrışımı**dır (Littlewood-Paley decomposition).
:::

$\Delta_j$'nin sembolü, $2^{j-1} \le |\xi| \le 2^{j+1}$'de yaşayan $\hat\psi(2^{-j} \xi)$'dir. $\Delta_{<j}$'nin sembolü $\hat\Phi(2^{1-j} \xi)$'dir. $|\xi| \le 2^{j-1}$ için $1$, $|\xi| \ge 2^j$ için $0$'dır. İlk sembollerin $i \le k < j$ üzerinden toplamı teleskopik olarak sadeleşir:
$$ \sum_{k=i}^{j-1} \hat\psi(2^{-k} \xi) = \hat\Phi(2^{1-j} \xi) - \hat\Phi(2^{1-i} \xi) . $$ {#eq:hlp-telescope}
$\xi \ne 0$ için sağ taraf, $j \to \infty$ ve $i \to -\infty$ iken $1 - 0$'a yakınsar (@fig:hlp-partition).

::: figure fig:hlp-partition {fig=n13-hlp-partition width=0.95}
Logaritmik bir ölçekte $j = 0, \dots, 4$ için $\hat\psi(2^{-j} \xi)$ sembolleri ve $\Delta_{<0}$'ın sembolü (kesikli). Her $\xi \ne 0$ noktasında sembollerin en çok ikisi $0$'dan farklıdır ve bütün sembollerin toplamı $1$'dir.
:::

$\psi_t$ ve $\Phi_t$ ile evrişimler her $x$'te tanımlıdır ve pürüzsüzdür. Çekirdekler Schwartz fonksiyonlarıdır, dolayısıyla @thm:hmx-majorant, yalnızca $n$'ye bağlı bir $C$ sabitiyle şunu verir:
$$ |\Delta_j f(x)| + |\Delta_{<j} f(x)| \le C \, Mf(x) \qquad \text{şunların hepsi için: } j \text{ ve } x . $$ {#eq:hlp-pieces-maximal}

::: proposition prop:hlp-decomposition (Parçaların toplamı) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
$1 \le p \le \infty$ olmak üzere $f \in L^p(\mathbb{R}^n)$ olsun.

1. $i < j$ için her yerde $\Delta_{<j} f - \Delta_{<i} f = \sum_{k=i}^{j-1} \Delta_k f$'dir.
2. $j \to \infty$ için hemen her yerde ve $p < \infty$ ise $L^p$'de $\Delta_{<j} f \to f$'dir. Demek ki hemen her yerde $f = \Delta_{<0} f + \sum_{j \ge 0} \Delta_j f$'dir.
3. $p < \infty$ ise $j \to -\infty$ için her yerde ve $1 < p < \infty$ ise $L^p$'de $\Delta_{<j} f \to 0$'dır. Demek ki $f = \sum_{j \in \mathbb{Z}} \Delta_j f$, $p < \infty$ için hemen her yerde ve $1 < p < \infty$ için $L^p$'de geçerlidir.
:::

::: proof
*Madde 1.* @eq:hlp-telescope ve @thm:ftr-inversion gereğince $\Phi_{2^{1-j}} - \Phi_{2^{1-i}} = \sum_k \psi_{2^{-k}}$'dir. $f$ ile evrişimini alın.

*Madde 2.* $\int \Phi \, dx = \hat\Phi(0) = 1$ ve $P_1$ Poisson çekirdeğiyle $|\Phi| \le C P_1$ olduğundan
$$ |f * \Phi_t(x) - f(x)| \le \int |\Phi_t(x - z)| \, |f(z) - f(x)| \, dz \le C \int P_t(x - z) \, |f(z) - f(x)| \, dz . $$
@thm:hmx-fatou teoreminin 2. maddesinin ispatı, son integralin $t \to 0$ için $f$'nin her Lebesgue noktasında $0$'a yakınsadığını gösterir. $p < \infty$ için Minkowski'nin integral eşitsizliği $\lVert f * \Phi_t - f \rVert_p \le \int |\Phi(y)| \, \lVert f(\cdot - ty) - f \rVert_p \, dy$ verir. Bu, @prop:lsp-translation ve baskın yakınsaklık gereğince $0$'a yakınsar.

*Madde 3.* Şimdi $t = 2^{1-j} \to \infty$'dur. Hölder eşitsizliği gereğince $|f * \Phi_t(x)| \le \lVert f \rVert_p \lVert \Phi_t \rVert_{p'} = t^{-n/p} \lVert f \rVert_p \lVert \Phi \rVert_{p'} \to 0$'dır. $1 < p < \infty$ olsun. $g \in C_c(\mathbb{R}^n)$ için @cor:hip-young, $\lVert g * \Phi_t \rVert_p \le \lVert g \rVert_1 \lVert \Phi_t \rVert_p = t^{-n/p'} \lVert g \rVert_1 \lVert \Phi \rVert_p \to 0$ verir. $C_c(\mathbb{R}^n)$, $L^p$'de yoğun olduğundan ve bütün $t$ için $\lVert f * \Phi_t \rVert_p \le \lVert \Phi \rVert_1 \lVert f \rVert_p$ olduğundan aynı limit her $f \in L^p$ için geçerlidir.
:::

3\. maddenin limitleri uç noktalarda geçersiz olabilir. $f = 1$ için bütün $\Delta_j f$'ler $0$'dır, çünkü $\int \psi \, dx = \hat\psi(0) = 0$'dır. Demek ki sınırlı fonksiyonlar için $\Delta_{<0} f$ alçak frekans parçası gerekir. $f \in L^1$ için her $\Delta_j f$'nin integrali $0$'dır, dolayısıyla $\int f \, dx \ne 0$ ise $\mathbb{Z}$ üzerinden toplam $L^1$'de $f$'ye yakınsayamaz.

::: example ex:hlp-sign (Bir sıçramanın parçaları)
$n = 1$ ve $f = \operatorname{sgn}$ olsun. $\int \psi \, dx = 0$ olduğundan
$$ \Delta_j \operatorname{sgn}(x) = G(2^j x) , \qquad G(x) = \int \operatorname{sgn}(x - y) \psi(y) \, dy = 2 \int_{-\infty}^x \psi(y) \, dy . $$ {#eq:hlp-sign}
Bütün parçaların biçimi ve supremumu aynıdır; supremum bizim $\psi$'miz için $0.4149$'dur. $G$ tek fonksiyondur ve bir Schwartz fonksiyonudur. Demek ki $\Delta_j \operatorname{sgn}$, $0$'ın yakınında $2^{-j}$ ölçeğinde yaşar ve sabit tutulan bir $x \ne 0$'da parçalar $2^{-j}$'nin her kuvvetinden daha hızlı azalır.
:::

Demek ki parçalar $f$'nin nerede pürüzsüz olmadığını gösterir. @fig:hlp-pieces, köşesi de olan bir fonksiyonu gösteriyor. Orada parçaların büyüklüğü $2^{-j}$'dir.

::: figure fig:hlp-pieces {fig=n13-hlp-pieces width=0.95}
$x = \frac14$'te bir köşesi ve $x = \frac34$'te bir sıçraması olan, periyodu $1$ olan bir fonksiyon (solda) ve $j = 2, \dots, 6$ için parçaları (sağda), her biri kendi doğrusu üzerinde ve aynı ölçekle. Bir doğrudan sonrakine geçerken sıçramadaki parça incelir, ama yüksekliği $0.21$'e yakın kalır.
:::

## Kare fonksiyonu

Parçalar ortogonal değildir, ama $p = 2$ için bu pek fark etmez. Her $\xi \ne 0$'da en çok iki sembol $0$'dan farklıdır ve bunlar $s \in [0, 1]$ ile $s$ ve $1 - s$'dir. Demek ki
$$ \frac12 \le \sum_{j \in \mathbb{Z}} \hat\psi(2^{-j} \xi)^2 \le 1 \qquad (\xi \ne 0) . $$ {#eq:hlp-sum-of-squares}

::: definition def:hlp-square-function (Kare fonksiyonu) {lean="none: Mathlib has no Littlewood-Paley decomposition"}
$f \in L^p(\mathbb{R}^n)$, $1 \le p \le \infty$, fonksiyonunun **kare fonksiyonu** (square function) $Sf(x) = \big( \sum_{j \in \mathbb{Z}} |\Delta_j f(x)|^2 \big)^{1/2} \in [0, \infty]$'dur.
:::

Bu bir Borel fonksiyonudur, çünkü parçalar süreklidir. Plancherel teoremi ve @eq:hlp-sum-of-squares gereğince
$$ \frac12 \lVert f \rVert_2^2 \le \lVert Sf \rVert_2^2 \le \lVert f \rVert_2^2 . $$ {#eq:hlp-l2}

::: theorem thm:hlp-littlewood-paley (Littlewood-Paley teoremi) {lean="none: new; Mathlib has no Littlewood-Paley decomposition"}
$1 < p < \infty$ olsun. $C$ sabiti yalnızca $n$'ye bağlıdır.

1. $f \in L^p(\mathbb{R}^n)$ için $\lVert Sf \rVert_p \le C \max(p, p') \lVert f \rVert_p$ ve $f \in L^1(\mathbb{R}^n)$ ve $\alpha > 0$ için $|\{Sf > \alpha\}| \le \frac C\alpha \lVert f \rVert_1$'dir.
2. $f_j \in L^p(\mathbb{R}^n)$ ise ve yalnızca sonlu sayıda $f_j$, $0$'dan farklıysa
$$ \Big\lVert \sum_j \Delta_j f_j \Big\rVert_p \le C \max(p, p') \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$ {#eq:hlp-dual}
3. $f \in L^p(\mathbb{R}^n)$ için $\lVert f \rVert_p \le C \max(p, p') \lVert Sf \rVert_p$'dir.
:::

Bu, **Littlewood-Paley teoremi**dir (Littlewood-Paley theorem). $f$'yi $(\Delta_j f)_j$ listesine götüren dönüşüm, değerleri bir Hilbert uzayında olan tek bir tekil integraldir. 1. madde onun sınırıdır, 2. madde eşlenik operatörünün sınırıdır ve 3. madde, parçaların toplamı $f$ olduğundan çıkar.

::: lemma lem:hlp-vector (Bir çekirdek listesi) {lean="none: new; Mathlib has no singular integrals"}
$K_1, \dots, K_N \in C^1(\mathbb{R}^n)$ sınırlı ve integrallenebilir olsun ve $\xi \in \mathbb{R}^n$ ve $x \ne 0$ için şunu varsayalım:
$$ \sum_{i=1}^N |\hat{K_i}(\xi)|^2 \le A^2 , \qquad \Big( \sum_{i=1}^N |\nabla K_i(x)|^2 \Big)^{1/2} \le A \, |x|^{-n-1} . $$ {#eq:hlp-vector-hypothesis}
O zaman $T f = (f * K_1, \dots, f * K_N)$, $f \in L^p(\mathbb{R}^n)$, $1 < p < \infty$, için $\lVert \, |Tf| \, \rVert_p \le C A \max(p, p') \lVert f \rVert_p$'yi ve $f \in L^1(\mathbb{R}^n)$ için $|\{|Tf| > \alpha\}| \le \frac{CA}{\alpha} \lVert f \rVert_1$'i sağlar. Burada $C$ yalnızca $n$'ye bağlıdır, $N$'ye bağlı değildir.
:::

::: proof
$\mathcal{H}_1 = \mathbb{C}$, $\mathcal{H}_2 = \mathbb{C}^N$ ve $K = (K_1, \dots, K_N)$ olsun. Plancherel teoremi gereğince $\lVert Tf \rVert_2 \le A \lVert f \rVert_2$'dir. $|x| > 2|y|$ ise $0 \le s \le 1$ için $|x - sy| \ge \frac12 |x|$'tir ve
$$ |K(x - y) - K(x)| \le |y| \sup_{0 \le s \le 1} \Big( \sum_i |\nabla K_i(x - sy)|^2 \Big)^{1/2} \le 2^{n+1} A \, |y| \, |x|^{-n-1} . $$
$|x| > 2|y|$ üzerindeki integral @prop:cvar-power-integrable gereğince en çok $2^n n \omega_n A$'dır. $K(-x)$ çekirdeği aynı sınırları sağlar. Demek ki Hörmander koşulu $K(x - y)$ ve $K(y - x)$ için geçerlidir ve @thm:hcz-vector iki iddiayı da $f \in L^2 \cap L^p$ ya da $f \in L^1 \cap L^2$ için verir.

$1 \le p < \infty$ olmak üzere $f \in L^p$ olsun ve $|x| \le m$ ve $|f(x)| \le m$ olan yerde $f_m = f$, başka yerlerde $f_m = 0$ olsun. O zaman $f_m \in L^1 \cap L^\infty$'dur ve $L^p$'de $f_m \to f$'dir. $K_i \in L^{p'}$ olduğundan Hölder eşitsizliği gereğince her $x$ için $Tf_m(x) \to Tf(x)$'tir. $p > 1$ için Fatou lemması $f$ için sınırı verir. $p = 1$ için $1_{\{|Tf| > \alpha\}} \le \liminf_m 1_{\{|Tf_m| > \alpha\}}$ olduğuna dikkat edin ve Fatou lemmasını yeniden kullanın.
:::

::: proof (@thm:hlp-littlewood-paley teoreminin ispatı)
*Madde 1.* Lemmayı $|j| \le J$ olan $\psi_{2^{-j}}$ çekirdeklerine uygularız. Birinci koşul $A = 1$ ile @eq:hlp-sum-of-squares eşitsizliğidir. İkincisi için $\nabla \psi_{2^{-j}}(x) = 2^{j(n+1)} (\nabla \psi)(2^j x)$ ve $|\nabla \psi(y)| \le c \min(1, |y|^{-n-2})$'dir. Karelerin bir toplamının karekökü toplamı aşmadığından @eq:hlp-vector-hypothesis içindeki kök en çok şudur:
$$ c \sum_{2^j \le 1/|x|} 2^{j(n+1)} + c \sum_{2^j > 1/|x|} 2^{-j} |x|^{-n-2} \le 4c \, |x|^{-n-1} . $$ {#eq:hlp-gradient-sum}
Demek ki iddialar $|j| \le J$ sonlu toplamları için, $J$'ye bağlı olmayan bir sabitle geçerlidir. $J \to \infty$ için toplamlar $(Sf)^2$'ye büyür ve monoton yakınsaklık 1. maddeyi ispatlar.

*Madde 2.* Sol taraf $L^p$'dedir. $h$, ölçüsü sonlu bir kümenin dışında $0$ olan ve $\lVert h \rVert_{p'} \le 1$ olan bir basit fonksiyon olsun. $\psi$ çift fonksiyon olduğundan Fubini teoremi $\int (\Delta_j f_j) h \, dx = \int f_j \, \Delta_j h \, dx$ verir. $j$ üzerinden toplam için Cauchy-Schwarz eşitsizliği, Hölder eşitsizliği ve $p'$ için 1. madde gereğince
$$ \Big| \int \sum_j (\Delta_j f_j) \, h \, dx \Big| \le \int \Big( \sum_j |f_j|^2 \Big)^{1/2} Sh \, dx \le C \max(p, p') \Big\lVert \Big( \sum_j |f_j|^2 \Big)^{1/2} \Big\rVert_p . $$
Şimdi @lem:hip-converse, @eq:hlp-dual eşitsizliğini ispatlar.

*Madde 3.* $\tilde\Delta_j = \Delta_{j-1} + \Delta_j + \Delta_{j+1}$ olsun. $\tilde\Delta_j$'nin sembolü $\hat\psi(2^{-j} \xi)$'nin desteği üzerinde $1$'dir, çünkü orada yalnızca bu üç sembol $0$'dan farklıdır. Demek ki $\Delta_j f = \tilde\Delta_j \Delta_j f$'dir. @prop:hlp-decomposition gereğince
$$ f_J = \sum_{|j| \le J} \Delta_j f = \sum_{i=-1}^{1} \, \sum_{|j| \le J} \Delta_{j+i} \Delta_j f $$ {#eq:hlp-reproduce}
fonksiyonları $J \to \infty$ için $L^p$'de $f$'ye yakınsar. Her $i$ için 2. madde iç toplamı $C \max(p, p') \lVert Sf \rVert_p$ ile sınırlar. Demek ki $\lVert f_J \rVert_p \le 3C \max(p, p') \lVert Sf \rVert_p$'dir ve aynısı $f$ için geçerlidir.
:::

@fig:hlp-square, $|f|$ ile $Sf$'yi karşılaştırıyor. $f$'nin terimlerinin birbirini güçlendirdiği ya da götürdüğü yerde $Sf$ yalnızca onların büyüklüklerini görür.

::: figure fig:hlp-square {fig=n13-hlp-square width=0.95}
$[-1, 1]$ üzerinde $f(x) = \cos 2\pi x + \cos 8\pi x + \cos 32\pi x$ ve başka yerlerde $f = 0$ için $|f|$ (solda) ve $Sf$ (sağda) fonksiyonları. Üç frekans farklı oktavlardadır ve $Sf$'nin $0$'da yüksekliği $3$ olan bir tepesi yoktur. $\lVert Sf \rVert_2 / \lVert f \rVert_2$ oranı $0.978$'dir. @eq:hlp-l2 gereğince $0.707$ ile $1$ arasındadır.
:::

Parçaların evreleri önemli değildir. $|\varepsilon_j| \le 1$ olsun. $f_j = \varepsilon_j \tilde\Delta_j f$ için 2. madde ve sonra 1. madde bütün $J$ için şunu verir:
$$ \Big\lVert \sum_{|j| \le J} \varepsilon_j \Delta_j f \Big\rVert_p \le C \max(p, p')^2 \lVert f \rVert_p . $$ {#eq:hlp-signs}
Baskın yakınsaklık gereğince $\sum_{|j| > J} |\Delta_j f|^2$'nin karekökü $L^p$'de $0$'a yakınsar. Demek ki aynı biçimde bütün $j \in \mathbb{Z}$ üzerinden toplam $L^p$'de, aynı sınırla, yakınsar. Buna göre her parçayı sınırlı bir sayıyla çarpan bir operatör $1 < p < \infty$ için $L^p$ üzerinde sınırlıdır. Bu, tek tek üstel fonksiyonların önündeki sayılar için yanlıştır.

::: check chk:hlp-decomposition
1. $e^{2\pi i \xi \cdot x}$, $|\xi| = 2^j$ için hangi parçalarda, $|\xi| = 3$ için hangilerinde görünür?
2. $|i - j| \ge 2$ için $\Delta_i \Delta_j = 0$ olduğunu gösterin.
3. Teoremin 3. maddesi, $f = 1$'in gösterdiği gibi, $p = \infty$ için geçersizdir. $n = 1$ ve gerçek bir $b$ sayısıyla $f(x) = |x|^{ib}$ olsun. $|\Delta_j f(0)|$'ın $j$'ye bağlı olmadığını gösterin. 1. madde ve $p = \infty$ için bundan ne çıkar?
:::
