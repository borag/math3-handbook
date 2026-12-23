---
title: "Tekil integraller"
source: content/N13-harmonic-analysis/09-weights/06-hwt-singular.md
source_hash: "cd09775d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$, sabitleri $A$ ve $\delta$, çekirdeği $K$ olan bir Calderón-Zygmund operatörü olsun (@def:hcz-operator), örneğin Hilbert dönüşümü. $T$, $w \in A_p$ için $L^p(w)$ üzerinde sınırlı mıdır? @thm:hcz-weak teoreminin ispatındaki parçaların ortalaması $dx$ için sıfırdır, $w \, dx$ için değildir. Bu yüzden Coifman ve Fefferman bunun yerine $T$'yi $M$ ile karşılaştırdılar. Küçük küplerin içinde $dx$ ölçüsüyle çalışırlar ve @eq:hwt-a-infinity sonucu $w \, dx$'e taşır.

## İyi lambda eşitsizliği

$T_\varepsilon f(x) = \int_{|x - y| > \varepsilon} K(x, y) f(y) \, dy$ olmak üzere $T^* f = \sup_{\varepsilon > 0} |T_\varepsilon f|$ maksimal kesilmiş operatörüyle çalışırız (@eq:hcz-maximal-truncation). @fig:hwt-good-lambda lemmanın kümelerini gösterir.

::: lemma lem:hwt-coifman-fefferman (Coifman-Fefferman) {lean="none: new; Mathlib has neither singular integrals nor classes of weights"}
$w$, @eq:hwt-a-infinity içindeki sabitleri $D \ge 1$ ve $\theta > 0$ olan bir $A_\infty$ ağırlığı olsun. Yalnızca $n$ ve $\delta$'ya bağlı öyle bir $C_0$ sabiti vardır ki bütün $f \in L^1(\mathbb{R}^n)$, $\alpha > 0$ ve $\gamma > 0$ için
$$ w(\{T^* f > 2\alpha, \ Mf \le \gamma \alpha\}) \le D \, (C_0 A \gamma)^\theta \, w(\{T^* f > \alpha\}) . $$ {#eq:hwt-good-lambda}
:::

::: figure fig:hwt-good-lambda {fig=n13-hwt-good-lambda width=0.95}
Doğru üzerindeki Hilbert dönüşümü için @eq:hwt-good-lambda eşitsizliğinin kümeleri; $[-1, -\frac12]$ ve $[\frac12, \frac32]$ üzerinde $f = 1$ (gri bloklar), $\alpha = 0.3$ ve $\gamma = 2$. Eğri $H^* f$'dir. Altındaki çubuklar $\{H^* f > \alpha\}$'yı, $\{H^* f > 2 \alpha\}$'yı ve ikinci kümenin $Mf \le \gamma \alpha$ olan parçasını gösterir. Uzunlukları $2.76$, $0.93$ ve $0.54$'tür.
:::

Fikir, $U = \{T^* f > \alpha\}$'yı, yakınında bir $z \notin U$ noktası olan $Q$ küplerine bölmektir. $f$'nin $Q$'dan uzak parçası $T^* f$ için $Q$ üzerinde $z$'dekiyle neredeyse aynı değeri verir ve orada bu değer en çok $\alpha$'dır. Demek ki $T^* f > 2\alpha$, $f$'nin $Q$ yakınındaki parçasından gelir. Bu parça $L^1$'de küçüktür, çünkü $Q$'nun bir yerinde $Mf \le \gamma \alpha$'dır.

::: proof
*$U$ kümesi.* $f \in L^1$ için $T_\varepsilon f$ fonksiyonu süreklidir. Gerçekten, $x' \to x$ için @def:hcz-kernel tanımının 3. koşulu, $y \ne x$ için $K(x', y) \to K(x, y)$ verir. İntegrallenen fonksiyonlar $A \varepsilon^{-n} |f|$ ile sınırlıdır ve $|x' - y| > \varepsilon$'un gösterge fonksiyonları $|x - y| \ne \varepsilon$ için yakınsar. Demek ki baskın yakınsaklık uygulanabilir. Buradan $U$, açık kümelerin birleşimi olarak açıktır. @eq:hcz-maximal-bounds gereğince $|U| \le \frac{C A}{\alpha} \lVert f \rVert_1 < \infty$'dur.

*Küpler.* $Q_1, Q_2, \dots$, $3 \bar Q \subset U$ olan maksimal dyadik $Q$ küpleri olsun. $|U| < \infty$ olduğundan bunlar vardır, ayrıktırlar ve $U$ açık olduğundan birleşimleri $U$'dur. $j$ üzerinden toplam ve @eq:hwt-a-infinity gereğince, her $Q = Q_j$ için şunu göstermek yeter:
$$ |\{x \in Q : T^* f(x) > 2 \alpha, \ Mf(x) \le \gamma \alpha\}| \le C_0 A \gamma \, |Q| . $$ {#eq:hwt-local-lambda}
Soldaki kümenin bir $x_0$ noktası olduğunu varsayabiliriz. $C_0 A \gamma < 1$ olduğunu da varsayabiliriz, çünkü $D \ge 1$'dir ve öteki durumda iki sınır da aşikârdır.

*$U$'nun dışında bir nokta.* $\ell = \ell(Q)$ olsun. $Q$'nun $P$ öncülünün kenarı $2 \ell$'dir ve $3 \bar P$ bir $z \notin U$ noktası içerir. Demek ki $T^* f(z) \le \alpha$'dır. $\rho = 4 \sqrt n \, \ell$ olsun. O zaman bütün $x \in Q$ için $|x - z| \le \rho$ ve $|x - x_0| \le \rho$'dur. $f_1 = f 1_{B_{3\rho}(z)}$ ve $f_2 = f - f_1$ koyun.

*Yakın parça.* $B_{3\rho}(z) \subseteq B_{4\rho}(x_0)$ olduğundan $\lVert f_1 \rVert_1 \le \omega_n (4\rho)^n \, Mf(x_0) \le C \gamma \alpha \, |Q|$'dur. Demek ki @eq:hcz-maximal-bounds şunu verir:
$$ \big|\big\{ T^* f_1 > \tfrac\alpha2 \big\}\big| \le \frac{2 C A}{\alpha} \lVert f_1 \rVert_1 \le C A \gamma \, |Q| . $$ {#eq:hwt-near}

*Uzak parça.* Yalnızca $n$ ve $\delta$'ya bağlı bir $C_1$ sabiti için şunu ileri sürüyoruz:
$$ T^* f_2(x) \le T^* f(z) + C_1 A \, Mf(x_0) \qquad (x \in Q) . $$ {#eq:hwt-far}
$\varepsilon > 0$ ve $\varepsilon' = \max(\varepsilon, 3 \rho)$ olsun. O zaman $T_\varepsilon f_2(x)$, $K(x, y) f(y)$'nin $G = \{|x - y| > \varepsilon, \ |y - z| \ge 3 \rho\}$ üzerindeki integralidir. Bunu $T_{\varepsilon'} f(z)$ ile, yani $K(z, y) f(y)$'nin $G' = \{|y - z| > \varepsilon'\}$ üzerindeki integraliyle karşılaştırırız.

$G \cap G'$ üzerinde $|y - z| \ge 3 \rho > 2 |x - z|$'dir. Demek ki 3. koşul gereğince çekirdeklerin farkı en çok $A \rho^\delta |y - z|^{-n-\delta}$'dır. $\{|y - z| \ge 3\rho\}$'yu $3 \cdot 2^i \rho \le |y - z| < 3 \cdot 2^{i+1} \rho$, $i \ge 0$, kabuklarına böleriz. Her kabuk $B_{2^{i+3} \rho}(x_0)$ yuvarının içindedir. Demek ki $A \rho^\delta |y - z|^{-n-\delta} |f(y)|$'nin integrali en çok şudur:
$$ \sum_{i=0}^\infty \frac{A \rho^\delta}{(2^i \rho)^{n + \delta}} \, \omega_n (2^{i+3} \rho)^n \, Mf(x_0) = 8^n \omega_n A \, Mf(x_0) \sum_{i=0}^\infty 2^{-i\delta} . $$

Geriye $G$ ve $G'$ kümelerinin yalnız birinde bulunan $y$ noktalarını ele almak kalır. $\varepsilon < 2 \rho$ ise $|y - z| \ge 3 \rho$, $|x - y| \ge 2 \rho > \varepsilon$ verir. Demek ki $G$ ile $G'$ arasındaki fark bir küredir, yani sıfır ölçülü bir kümedir. $\varepsilon \ge 2 \rho$ olsun. $y \in G' \setminus G$ için $|y - z| > \varepsilon$ ve $|y - z| \le |x - y| + \rho \le \frac32 \varepsilon$'dur. $y \in G \setminus G'$ için $|y - z| \ge |x - y| - \rho > \frac12 \varepsilon$ ve $|y - z| \le \varepsilon' \le \frac32 \varepsilon$'dur. İki durumda da $|y - z| \ge 3 \rho$'dur, dolayısıyla $|x - y| \ge \frac23 |y - z| \ge \frac13 \varepsilon$'dur. 1. koşul gereğince çekirdek mutlak değerce en çok $A \big( \frac3\varepsilon \big)^n$'dir. Bu noktalar $B_{2 \varepsilon}(x_0)$'dadır. Demek ki katkıları en çok $6^n \omega_n A \, Mf(x_0)$'dır.

Birlikte $|T_\varepsilon f_2(x)| \le |T_{\varepsilon'} f(z)| + C_1 A \, Mf(x_0)$'dır. $\varepsilon$ üzerinden supremum @eq:hwt-far eşitsizliğini verir.

*Son.* @eq:hwt-far eşitsizliğinin sağ tarafı en çok $\alpha + C_1 A \gamma \alpha$'dır. $C_0 \ge 2 C_1$ olsun. O zaman $C_1 A \gamma < \frac12$ ve $Q$ üzerinde $T^* f_2 \le \frac32 \alpha$'dır. Demek ki $T^* f(x) > 2 \alpha$ ise $T^* f_1(x) > \frac\alpha2$'dir ve $C_0$ en az oradaki sabitse @eq:hwt-near, @eq:hwt-local-lambda eşitsizliğini verir.
:::

## Tekil integraller için sınır

::: theorem thm:hwt-singular (Ağırlıklı tekil integraller) {lean="none: new; Mathlib has neither singular integrals nor classes of weights"}
$T$, sabitleri $A$ ve $\delta$ olan bir Calderón-Zygmund operatörü olsun. $1 < p < \infty$ ve $w \in A_p$ olsun. Yalnızca $n$'ye, $p$'ye, $\delta$'ya, $A$'ya ve $[w]_{A_p}$'nin bir üst sınırına bağlı öyle bir $C$ sabiti vardır ki kompakt destekli bütün sınırlı $f$'ler için
$$ \lVert T^* f \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)} , \qquad \lVert Tf \rVert_{L^p(w)} \le C \lVert f \rVert_{L^p(w)} . $$ {#eq:hwt-singular}
Demek ki $T$'nin $L^p(w)$'ye yalnız bir sürekli genişlemesi vardır. Bu genişleme $L^p(w) \cap L^2(\mathbb{R}^n)$ üzerinde $T$ ile aynıdır.
:::

::: proof
$f$ sınırlı ve $B_R(0)$'ın dışında $f = 0$ olsun.

*Sonlu bir integral.* $|x| \ge 2R$ ve $|y| < R$ için $\frac12 |x| \le |x - y| < 2 |x|$'tir. Demek ki $T^* f(x) \le A \big( \frac{2}{|x|} \big)^n \lVert f \rVert_1$ ve $Mf(x) \ge \frac{\lVert f \rVert_1}{\omega_n (2 |x|)^n}$'dir, dolayısıyla orada $T^* f \le 4^n \omega_n A \, Mf$'dir. $N > 0$ için $I_N = \int_0^N p \, \alpha^{p-1} \, w(\{T^* f > \alpha\}) \, d\alpha$ olsun. Kümenin $B_{2R}(0)$'daki parçasının katkısı en çok $N^p \, w(B_{2R}(0)) < \infty$'dur. Dışarıdaki parçanın katkısı en çok $(4^n \omega_n A)^p \int (Mf)^p \, w \, dx$'tir ve bu, @thm:hwt-muckenhoupt gereğince sonludur. Demek ki $I_N < \infty$'dur.

*Soğurma.* $\{T^* f > 2\alpha\}$ kümesi, @eq:hwt-good-lambda içindeki küme ile $\{Mf > \gamma \alpha\}$'nın birleşiminin içindedir. $p \alpha^{p-1}$ ile çarpar ve $(0, N)$ üzerinde integral alırız. Solda $2 \alpha$'yı yeni değişken alırız:
$$ 2^{-p} I_{2N} \le D \, (C_0 A \gamma)^\theta I_N + \gamma^{-p} \int (Mf)^p \, w \, dx . $$
$\gamma$'yı $D (C_0 A \gamma)^\theta = 2^{-p-1}$ olacak biçimde seçin. $I_N \le I_{2N} < \infty$ olduğundan çıkarma yapabiliriz ve $I_{2N} \le 2^{p+1} \gamma^{-p} \int (Mf)^p \, w \, dx$ elde ederiz. $N \to \infty$ olsun. @eq:hmx-layer-cake ve @thm:hwt-muckenhoupt gereğince
$$ \int (T^* f)^p \, w \, dx \le 2^{p+1} \gamma^{-p} \int (Mf)^p \, w \, dx \le C \int |f|^p \, w \, dx . $$ {#eq:hwt-t-by-m}

*$T^*$'dan $T$'ye.* Hemen her yerde şunun geçerli olduğunu gösteririz:
$$ |Tf| \le T^* f + C A \, Mf + 2^{n/2} A \, |f| . $$ {#eq:hwt-t-by-truncation}
$x$'i ve $\varepsilon > 0$'ı sabit tutalım, $f_1 = f 1_{B_\varepsilon(x)}$ ve $f_2 = f - f_1$ olsun. @prop:hcz-kernel-formula gereğince hemen her $y \in B_{\varepsilon/2}(x)$ için $Tf_2(y) = \int K(y, u) f_2(u) \, du$'dur. $|y - x| < \frac\varepsilon2$ için 3. koşul ve, bir önceki ispattaki gibi, kabuklar üzerinden toplam $|Tf_2(y) - T_\varepsilon f(x)| \le C A \, Mf(x)$ verir. Demek ki hemen her $y \in B_{\varepsilon/2}(x)$ için $|Tf(y)| \le T^* f(x) + C A \, Mf(x) + |Tf_1(y)|$'dir. Bu yuvar üzerinde ortalama alırız. Cauchy-Schwarz eşitsizliği ve $T$'nin $L^2$ üzerindeki sınırı gereğince $|Tf_1|$'in ortalaması en çok $\big( \frac{1}{|B_{\varepsilon/2}|} \int |Tf_1|^2 \, dy \big)^{1/2} \le 2^{n/2} A \, \big( \frac{1}{|B_\varepsilon|} \int_{B_\varepsilon(x)} |f|^2 \, dy \big)^{1/2}$'dir. $\varepsilon \to 0$ olsun. $|Tf|$ ve $|f|^2$ için Lebesgue türev teoremi (@thm:ldiff-lebesgue-differentiation) gereğince hemen her $x$ için @eq:hwt-t-by-truncation eşitsizliğini elde ederiz. Hemen her yerde $|f| \le Mf$ olduğundan @eq:hwt-singular çıkar.

*Genişleme.* $f \in L^p(w)$ olsun ve $|x| \le i$ ve $|f(x)| \le i$ olan yerde $g_i = f$, başka yerde $g_i = 0$ olsun. Baskın yakınsaklık gereğince $L^p(w)$'de $g_i \to f$'dir. Demek ki kompakt destekli sınırlı fonksiyonlar yoğundur ve $T$ doğrusal operatörünün yalnız bir $\tilde T$ sürekli genişlemesi vardır. Ayrıca $f \in L^2$ ise $L^2$'de de $g_i \to f$'dir. Demek ki $L^p(w)$'de $Tg_i \to \tilde T f$ ve $L^2$'de $Tg_i \to Tf$'dir. Alt diziler hemen her yerde yakınsar ve $w \, dx$ ile $dx$'in sıfır ölçülü kümeleri aynıdır. Buradan hemen her yerde $\tilde T f = Tf$'dir.
:::

@eq:hwt-t-by-m içindeki birinci eşitsizlik her $A_\infty$ ağırlığı için geçerlidir.

Hilbert dönüşümü için $A_p$ koşulu aynı zamanda gereklidir.

::: proposition prop:hwt-necessary (Hilbert dönüşümü için gereklilik) {lean="none: new; Mathlib has no Hilbert transform"}
$1 < p < \infty$, $w$, $\mathbb{R}$ üzerinde bir ağırlık olsun ve kompakt destekli bütün sınırlı $f$'ler için $\int |Hf|^p \, w \, dx \le B^p \int |f|^p \, w \, dx$ olsun. O zaman $w \in A_p$ ve $[w]_{A_p} \le (2\pi B)^{2p}$'dir.
:::

İspat @exr:hwt-necessary alıştırmasıdır. $f \ge 0$ bir $I$ aralığının dışında sıfırsa çekirdeğin komşu bir $J$ aralığı üzerinde tek bir işareti vardır, dolayısıyla orada $|Hf|$ en az $f_I$'nın bir sabit katıdır. Riesz dönüşümleri için @exr:hwt-riesz alıştırmasına bakın.

::: check chk:hwt-singular
1. @eq:hwt-good-lambda eşitsizliğini neden $T$ için değil de $T^*$ için ispatlarız?
2. @thm:hwt-singular teoreminin ispatında $w \in A_p$ nerede kullanılır ve $w \in A_\infty$ nerede yeter?
3. $H$, $L^2(|x| \, dx)$ üzerinde sınırlı mıdır?
:::
