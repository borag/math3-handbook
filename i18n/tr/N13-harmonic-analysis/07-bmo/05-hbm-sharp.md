---
title: "Keskin fonksiyon"
source: content/N13-harmonic-analysis/07-bmo/05-hbm-sharp.md
source_hash: "1f8bf248"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: definition def:hbm-sharp (Keskin maksimal fonksiyon) {lean="none: Mathlib has no sharp maximal function"}
$f \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ için şu fonksiyona **keskin maksimal fonksiyon** (sharp maximal function) denir:
$$ f^\#(x) = \sup_{Q \ni x} \frac{1}{|Q|} \int_Q |f - f_Q| \, dy , $$ {#eq:hbm-sharp}
burada $Q$, $x$'i içeren bütün küpleri dolaşır.
:::

Ortalama salınım küpün sürekli bir fonksiyonudur, dolayısıyla açık küpler aynı supremumu verir. Buradan $\{f^\# > \alpha\}$ kümeleri açıktır ve $f^\#$ ölçülebilirdir. Tanım gereğince $\lVert f^\# \rVert_\infty = \lVert f \rVert_{\mathrm{BMO}}$ ve $(f + g)^\# \le f^\# + g^\#$'dir. $|f - f_Q|$'nun ortalaması $|f|$'nin ortalamasının en çok iki katıdır ve $x$ noktasını içeren bir küp, merkezi $x$ ve yarıçapı $\sqrt n \, \ell(Q)$ olan bir yuvarın içindedir. Demek ki şunlar geçerlidir:
$$ f^\#(x) \le C_n \, Mf(x) , \qquad \lVert f^\# \rVert_p \le C_{n, p} \lVert f \rVert_p \quad (1 < p \le \infty) $$ {#eq:hbm-sharp-upper}
bunları @prop:ldiff-maximal-lp verir.

$p = 1$ için böyle bir sınır yoktur. Doğru üzerinde $f = 1_{[0, 1]}$ olsun. $x > 2$ için $[0, x]$ üzerindeki ortalama salınım $f^\#(x) \ge \frac2x (1 - \frac1x)$ verir, dolayısıyla $f^\# \notin L^1$'dir.

@eq:hbm-sharp-upper eşitsizliğinin karşıtını istiyoruz: $f$ için $f^\#$ ile bir sınır. Bu, bütün $f$'ler için geçerli olamaz, çünkü $f = 1$ için $f^\# = 0$ ve $M_d f = 1$'dir. Demek ki $f$ bir anlamda sonsuzda küçük olmalıdır ve sonlu tek bir $p_0$ için $f \in L^{p_0}$ olması yeter.

## İyi lambda eşitsizliği

::: lemma lem:hbm-good-lambda (İyi lambda eşitsizliği) {lean="none: new; Mathlib has neither function"}
$1 \le p_0 < \infty$ ve $f \in L^{p_0}(\mathbb{R}^n)$ olsun. Bütün $\alpha > 0$ ve $\gamma > 0$ için
$$ |\{ M_d f > 2 \alpha , \ f^\# \le \gamma \alpha \}| \le 2^n \gamma \, |\{ M_d f > \alpha \}| . $$ {#eq:hbm-good-lambda}
:::

Buna, yükseklik için sık kullanılan $\lambda$ harfinden ötürü, **iyi lambda eşitsizliği** (good lambda inequality) denir. $f^\#$'nin küçük olduğu yerde $M_d f$'nin seyrek olarak iki katına çıktığını söyler.

::: proof
Hölder eşitsizliği gereğince $|f|$'nin $Q$ üzerindeki ortalaması en çok $|Q|^{-1/p_0} \lVert f \rVert_{p_0}$'dır ve bu, büyük küpler için $0$'a yakınsar. Demek ki üzerindeki $|f|$ ortalaması $\alpha$'nın üstünde olan her dyadik küp, böyle maksimal bir küpün içindedir. $Q_1, Q_2, \dots$ maksimal olanlar olsun. Bunlar ayrıktır ve birleşimleri $\{M_d f > \alpha\}$'dır. $Q_j$'nin $Q_j'$ öncülü seçilmemiştir, dolayısıyla onun üzerindeki $|f|$ ortalaması en çok $\alpha$'dır. Buradan $|f_{Q_j'}| \le \alpha$'dır.

$E_j$, $Q_j$'nin $M_d f > 2\alpha$ ve $f^\# \le \gamma \alpha$ olan parçası olsun. $E_j$ boşsa $Q_j$ için ispatlanacak bir şey yoktur. $x \in E_j$ olsun. $x \in R$ olan ve üzerindeki $|f|$ ortalaması $2 \alpha$'nın üstünde olan bir dyadik $R$ küpü vardır. $R$ maksimal bir küpün içindedir, dolayısıyla $R \subseteq Q_j$'dir. Bu yüzden $|f - f_{Q_j'}|$'nün $R$ üzerindeki ortalaması $\alpha$'nın üstündedir. Demek ki $g_j = (f - f_{Q_j'}) 1_{Q_j}$ olmak üzere $E_j$ üzerinde $M_d g_j > \alpha$'dır. @eq:hmx-dyadic-weak ile
$$ |E_j| \le \frac1\alpha \int_{Q_j} |f - f_{Q_j'}| \, dy \le \frac{2^n |Q_j|}{\alpha} \cdot \frac{1}{|Q_j'|} \int_{Q_j'} |f - f_{Q_j'}| \, dy \le \frac{2^n |Q_j|}{\alpha} \, f^\#(x) \le 2^n \gamma \, |Q_j| . $$
$\{M_d f > 2 \alpha\} \subseteq \bigcup_j Q_j$ olduğundan $j$ üzerinden toplam iddiayı verir.
:::

::: theorem thm:hbm-fefferman-stein (Fefferman-Stein eşitsizliği) {lean="none: new; Mathlib has no sharp maximal function"}
$1 < p < \infty$ olsun ve $1 \le p_0 \le p$ olan bir $p_0$ için $f \in L^{p_0}(\mathbb{R}^n)$ olsun. O zaman
$$ \lVert f \rVert_p \le \lVert M_d f \rVert_p \le 2^{p + n + 3} \, \lVert f^\# \rVert_p . $$ {#eq:hbm-fefferman-stein}
Özel olarak, sağ taraf sonluysa $f \in L^p$'dir.
:::

::: proof
Birinci eşitsizlik geçerlidir, çünkü hemen her yerde $|f| \le M_d f$'dir (@prop:ldiff-nicely). $N > 0$ için $I_N = \int_0^N p \alpha^{p-1} \, |\{ M_d f > \alpha \}| \, d\alpha$ olsun. Bu sonludur. $p_0 = p$ için en çok $\lVert M_d f \rVert_p^p$'dir ve @eq:hmx-dyadic-lp uygulanır. $p_0 < p$ için @thm:hmx-dyadic teoreminin iki maddesi $|\{M_d f > \alpha\}| \le C \alpha^{-p_0} \lVert f \rVert_{p_0}^{p_0}$ verir ve $\alpha^{p - 1 - p_0}$, $0$'ın yakınında integrallenebilirdir.

@lem:hbm-good-lambda gereğince $|\{ M_d f > 2\alpha \}| \le 2^n \gamma \, |\{ M_d f > \alpha \}| + |\{ f^\# > \gamma \alpha \}|$'dır. $p \alpha^{p-1}$ ile çarpar ve $(0, N)$ üzerinden integral alırız. Solda $\beta = 2 \alpha$ koyarız. Demek ki
$$ 2^{-p} I_{2N} \le 2^n \gamma \, I_N + \gamma^{-p} \lVert f^\# \rVert_p^p \le 2^n \gamma \, I_{2N} + \gamma^{-p} \lVert f^\# \rVert_p^p . $$
$\gamma = 2^{-p-n-1}$ alın. O zaman sağdaki birinci terim $\frac12 2^{-p} I_{2N}$'dir. Sonludur, dolayısıyla onu çıkarabiliriz ve $I_{2N} \le 2 \cdot 2^p \gamma^{-p} \lVert f^\# \rVert_p^p$'dir. $N \to \infty$ iken $\lVert M_d f \rVert_p \le 2^{1/p} \cdot 2 \cdot 2^{p+n+1} \lVert f^\# \rVert_p$ elde ederiz ve $2^{1/p} \le 2$'dir.
:::

$I_{2N} < \infty$ olmasını gerektiren tek yer bu çıkarmadır. $f = 1$ için bütün $I_N$'ler sonsuzdur. İki ispat da yalnızca dyadik küpler üzerindeki ortalama salınımı kullanır. Demek ki @eq:hbm-fefferman-stein, $Q$'nun $x$'i içeren dyadik küpleri dolaştığı daha küçük fonksiyonla da geçerlidir.

## $L^2$ ile BMO arasında interpolasyon

::: theorem thm:hbm-interpolation (BMO ile interpolasyon) {lean="none: new; Mathlib has no BMO"}
$T$, $L^2(\mathbb{R}^n)$ üzerinde bir doğrusal operatör olsun ve $A_2$, $A_\infty > 0$ şunları sağlasın:
$$ \lVert Tf \rVert_2 \le A_2 \lVert f \rVert_2 \quad (f \in L^2) , \qquad \lVert Tf \rVert_{\mathrm{BMO}} \le A_\infty \lVert f \rVert_\infty \quad (f \in L^2 \cap L^\infty) . $$
$2 < p < \infty$ olsun. Yalnızca $n$ ve $p$'ye bağlı, şunu sağlayan bir $C$ vardır:
$$ \lVert Tf \rVert_p \le C A_2^{2/p} A_\infty^{1 - 2/p} \, \lVert f \rVert_p \qquad (f \in L^2 \cap L^p) . $$ {#eq:hbm-interpolation}
Demek ki $T$'nin $L^2 \cap L^p$'den $L^p(\mathbb{R}^n)$'ye, aynı sınırla, yalnız bir sürekli genişlemesi vardır.
:::

$f \mapsto (Tf)^\#$ dönüşümü doğrusal değildir, ama alt doğrusaldır. Marcinkiewicz teoreminin ispatını onun için yineleriz, çünkü $T$, $L^\infty$'un tümü üzerinde tanımlı değildir.

::: proof
$f \in L^2 \cap L^p$ ve $\alpha > 0$ olsun. $\beta = \frac{\alpha}{2 A_\infty}$ olsun, $|f| > \beta$ olan yerde $g = f$, başka yerde $g = 0$ olsun ve $h = f - g$ olsun. İkisi de $L^2$'dedir ve $|h| \le \beta$'dır. Demek ki $(Th)^\# \le \lVert Th \rVert_{\mathrm{BMO}} \le A_\infty \beta = \frac\alpha2$'dir. $(Tf)^\# \le (Tg)^\# + (Th)^\#$ olduğundan $p = 2$ için @eq:hbm-sharp-upper şunu verir:
$$ |\{ (Tf)^\# > \alpha \}| \le |\{ (Tg)^\# > \tfrac\alpha2 \}| \le \frac{4}{\alpha^2} \, C_{n,2}^2 A_2^2 \int_{\{ 2 A_\infty |f| > \alpha \}} |f|^2 \, dx . $$
$p \alpha^{p-1}$ ile çarpar, integral alır ve Tonelli teoremini kullanırız. $p > 2$ olduğundan
$$ \lVert (Tf)^\# \rVert_p^p \le 4p \, C_{n,2}^2 A_2^2 \int |f|^2 \int_0^{2 A_\infty |f|} \alpha^{p-3} \, d\alpha \, dx = \frac{4p}{p - 2} \, C_{n,2}^2 A_2^2 (2 A_\infty)^{p-2} \lVert f \rVert_p^p . $$
$Tf$ fonksiyonu $L^2$'dedir ve $2 \le p$'dir. Demek ki $p_0 = 2$ ile @thm:hbm-fefferman-stein, $Tf$'ye uygulanır ve @eq:hbm-interpolation eşitsizliğini verir. $L^2 \cap L^p$ uzayı $L^p$'de yoğundur ve @thm:cmpl-extension genişlemeyi verir.
:::

Bir $T$ Calderón-Zygmund operatörü için $L^2$ üzerindeki sınır tanımın bir parçasıdır ve @thm:hbm-singular ikinci sınırı verir. O teoremin 2. maddesi gereğince bu sınır aynı $Tf$ fonksiyonundan söz eder. Demek ki $T$, $2 < p < \infty$ için, @eq:hcz-transpose gereğince de $1 < p < 2$ için, $L^p$ üzerinde sınırlıdır. Bu ispat zayıf $(1, 1)$ tipini kullanmaz.

::: check chk:hbm-sharp
1. Doğru üzerinde $f = \log |x|$ olsun. $r \ne 0$ için $f^\#(rx) = f^\#(x)$ olduğunu gösterin ve $x \ne 0$ için $f^\#(x)$'i $\lVert f \rVert_{\mathrm{BMO}}$ cinsinden bulun. Bu neden @eq:hbm-fefferman-stein ile çelişmez?
2. @lem:hbm-good-lambda lemmasının ispatı, $Q_j$'yi değil de $Q_j'$ öncülünü nerede kullanır?
3. @thm:hbm-interpolation, $T = I$ birim dönüşümü için hangi sınırı verir?
:::
