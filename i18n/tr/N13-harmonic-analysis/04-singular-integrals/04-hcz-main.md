---
title: "Calderón-Zygmund teoremi"
source: content/N13-harmonic-analysis/04-singular-integrals/04-hcz-main.md
source_hash: "ba863a82"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:hcz-weak, $L^2$ üzerindeki bir sınırdan başlar. Bir evrişim için bu sınırı şimdi çekirdeğin kendisinden buluyoruz. $K$, $\mathbb{R}^n \setminus \{0\}$ üzerinde bir Borel fonksiyonu ve $A > 0$ olsun. Üç koşul kullanırız.
$$ |K(x)| \le A \, |x|^{-n} \qquad (x \ne 0) , $$ {#eq:hcz-size}
$$ \int_{|x| > 2|y|} |K(x - y) - K(x)| \, dx \le A \qquad (y \in \mathbb{R}^n) , $$ {#eq:hcz-smooth}
$$ \bigg| \int_{r < |x| < R} K(x) \, dx \bigg| \le A \qquad (0 < r < R) . $$ {#eq:hcz-cancel}
Birincisi büyüklüğü sınırlar, ikincisi Hörmander koşuludur. Üçüncüsü birbirini götürme koşuludur. @eq:hcz-log gereğince $|x|^{-n}$ için sağlanmaz ve $K$'nin $0$ çevresindeki her küre üzerindeki ortalaması $0$ ise sağlanır.

$K(y) f(x - y)$'nin integrali mutlak yakınsamaz, bu yüzden $0$ çevresinde bir yuvarı kesip çıkarırız. $0 < \varepsilon < R$ için şunlar tanımlansın:
$$ T_{\varepsilon,R} f(x) = \int_{\varepsilon < |y| < R} K(y) f(x - y) \, dy , \qquad T_\varepsilon f(x) = \int_{|y| > \varepsilon} K(y) f(x - y) \, dy . $$ {#eq:hcz-truncation}
Bunlar $K$ ile evrişimin kesilmeleridir. $T_{\varepsilon,R}$'nin çekirdeği $L^1$'dedir, dolayısıyla $T_{\varepsilon,R}$ her $L^p$'yi kendisine götürür. Young eşitsizliğinin verdiği norm $\log \frac R\varepsilon$ gibi büyür. $1 \le p < \infty$ olmak üzere $f \in L^p$ için $T_\varepsilon f(x)$, Hölder eşitsizliği gereğince her $x$ için mutlak yakınsar, çünkü $|y|^{-n} 1_{\{|y| > \varepsilon\}}$ sınırlıdır ve $L^{p'}$'dedir.

## $L^2$ üzerindeki sınır

Bir kesim çekirdekte bir sıçrama yapar. Sıçrama yalnızca bir sabite mal olur, çünkü yarıçaplarının oranı sınırlı olan kabuklarda kalır.

::: lemma lem:hcz-truncated (Kesilmiş çekirdekler) {lean="none: new; Mathlib has no conditions on singular kernels"}
$K$, @eq:hcz-size ve @eq:hcz-smooth koşullarını sağlasın ve $0 < \varepsilon < R$ ile $k = K 1_{\{\varepsilon < |x| < R\}}$ olsun. O zaman
$$ \int_{|x| > 2|y|} |k(x - y) - k(x)| \, dx \le (1 + 2 n \omega_n \log 3) \, A \qquad (y \in \mathbb{R}^n) . $$
:::

::: proof
$|x| > 2|y|$ olsun, dolayısıyla $\frac12 |x| < |x - y| < \frac32 |x|$'tir. Hem $x$ hem $x - y$, $S = \{\varepsilon < |x| < R\}$ kabuğundaysa integrand $|K(x - y) - K(x)|$'tir ve bu $x$'lerin katkısı en çok $A$'dır. İkisi de $S$'de değilse integrand $0$'dır.

Yalnız $x$, $S$'de olsun. O zaman $|x - y| \le \varepsilon$ ya da $|x - y| \ge R$'dir, dolayısıyla $\varepsilon < |x| < 2 \varepsilon$ ya da $\frac23 R < |x| < R$'dir. @eq:hcz-size ve @eq:hcz-log gereğince bu $x$'lerin katkısı en çok $A n \omega_n (\log 2 + \log \frac32) = A n \omega_n \log 3$'tür. Yalnız $w = x - y$, $S$'de olsun. O zaman $|x| \le \varepsilon$ ya da $|x| \ge R$'dir, dolayısıyla $\varepsilon < |w| < \frac32 \varepsilon$ ya da $\frac12 R < |w| < R$'dir. Katkı yine en çok $A n \omega_n \log 3$'tür.
:::

::: lemma lem:hcz-l2 ($L^2$ üzerinde kesilmeler) {lean="none: new; Mathlib has no singular integrals"}
$K$, @eq:hcz-size, @eq:hcz-smooth ve @eq:hcz-cancel koşullarını sağlasın. O zaman bütün $0 < \varepsilon < R$ ve $\xi \in \mathbb{R}^n$ için
$$ \bigg| \int_{\varepsilon < |x| < R} K(x) \, e^{-2\pi i x \cdot \xi} \, dx \bigg| \le C_n A . $$ {#eq:hcz-l2}
Demek ki bütün $f \in L^2(\mathbb{R}^n)$ için $\lVert T_{\varepsilon,R} f \rVert_2 \le C_n A \lVert f \rVert_2$'dir.
:::

İspat @exr:hcz-l2 alıştırmasıdır. İntegral $|x| = \frac{1}{|\xi|}$'de, yani dalganın bir periyodunun uzunluğunda ikiye ayrılır. Daha küçük $|x|$ için dalga hemen hemen $1$'dir ve @eq:hcz-cancel uygulanır. Daha büyük $|x|$ için $z = \frac{\xi}{2|\xi|^2}$ ile bir kaydırma dalganın işaretini değiştirir. Demek ki integral, $k(x) - k(x - z)$'li bir integralin yarısıdır ve @lem:hcz-truncated onu sınırlar. @eq:hcz-size büyüklük koşulu, küçük $|x|$ için hatayı ve ayrıca kaydırmanın geriye bıraktığı kabuğu sınırlar.

$L^2$ üzerindeki sınır Plancherel teoreminden çıkar, çünkü $T_{\varepsilon,R}$'nin çarpanı @eq:hcz-l2 içindeki integraldir. @eq:hcz-cancel koşulu gereklidir de. Oradaki integral bu çarpanın $\xi = 0$'daki değeridir, dolayısıyla mutlak değeri en çok $T_{\varepsilon,R}$'nin $L^2$ üzerindeki normudur (@exr:fpde-multiplier-norm).

## Teorem

::: theorem thm:hcz-main (Calderón-Zygmund teoremi) {lean="none: new; the Carleson project bounds truncated operators, but Mathlib has no singular integrals"}
$K$, $\mathbb{R}^n \setminus \{0\}$ üzerinde @eq:hcz-size, @eq:hcz-smooth ve @eq:hcz-cancel koşullarını $A$ sabitiyle sağlayan bir Borel fonksiyonu olsun.

1. Bütün $\varepsilon > 0$, $\alpha > 0$ ve $1 < p < \infty$ için
$$ \lVert T_\varepsilon f \rVert_p \le C_n \, A \max(p, p') \, \lVert f \rVert_p \quad (f \in L^p) , \qquad |\{|T_\varepsilon f| > \alpha\}| \le \frac{C_n A}{\alpha} \lVert f \rVert_1 \quad (f \in L^1) . $$ {#eq:hcz-main}
Aynı sınırlar $0 < \varepsilon < R$ olmak üzere $T_{\varepsilon,R}$ için geçerlidir.
2. $L = \lim_{\varepsilon \to 0} \int_{\varepsilon < |x| < 1} K(x) \, dx$ limitinin var olduğunu varsayalım. O zaman, $1 \le p < \infty$ olan bütün $L^p(\mathbb{R}^n)$'lerin toplamı üzerinde bir $T$ doğrusal operatörü vardır öyle ki $1 < p < \infty$ olmak üzere $f \in L^p$ için $L^p$'de $T_\varepsilon f \to Tf$ ve $f \in L^1$ için ölçüde $T_\varepsilon f \to Tf$'dir. $T$, @eq:hcz-main sınırlarını sağlar.
3. 2\. maddenin koşulu altında $T$'nin köşegenin dışındaki çekirdeği $K(x - y)$'dir ve $h \in \mathbb{R}^n$ için $T(f(\cdot - h))(x) = (Tf)(x - h)$'dir. Kompakt destekli $f \in C^1(\mathbb{R}^n)$ için $T_\varepsilon f(x)$ her $x$'te, $x$'e göre düzgün olarak yakınsar.
:::

::: proof
*Madde 1.* $T_{\varepsilon,R}$ operatörünün çekirdeği $k(x - y)$'dir, burada $k = K 1_{\{\varepsilon < |x| < R\}}$ sınırlıdır. @lem:hcz-truncated ve @lem:hcz-l2 gereğince @thm:hcz-weak teoreminin varsayımları $C_n A$ sabitiyle sağlanır. $k(y - x)$ çekirdeği, aynı koşulları sağlayan $k(-x)$ fonksiyonuna aittir, dolayısıyla o teoremin 3. maddesi de uygulanır. Young eşitsizliği gereğince $T_{\varepsilon,R}$ her $L^p$, $1 \le p < \infty$, üzerinde süreklidir. Demek ki @thm:hcz-weak teoreminin sözünü ettiği genişlemedir ve @eq:hcz-main sınırlarını taşır.

$f \in L^p$ ve $R \to \infty$ için her $x$'te $T_{\varepsilon,R} f(x) \to T_\varepsilon f(x)$'tir. $|T_{\varepsilon,R} f|^p$ için Fatou lemması $T_\varepsilon$ için güçlü sınırı verir. $|T_\varepsilon f(x)| > \alpha$ olan yerde bütün büyük $R$'ler için $|T_{\varepsilon,R} f(x)| > \alpha$'dır. Demek ki gösterge fonksiyonları için Fatou lemması zayıf sınırı verir.

*Madde 2, iyi fonksiyonlar.* $f \in C^1(\mathbb{R}^n)$ kompakt destekli ve $0 < \varepsilon < 1$ olsun. O zaman
$$ T_\varepsilon f(x) = \int_{|y| \ge 1} K(y) f(x - y) \, dy + \int_{\varepsilon < |y| < 1} K(y) \big( f(x - y) - f(x) \big) \, dy + f(x) \int_{\varepsilon < |y| < 1} K(y) \, dy . $$ {#eq:hcz-three-parts}
İkinci integralde integrand en çok $A \sup |\nabla f| \, |y|^{1-n}$'dir ve bu, $\{|y| < 1\}$ üzerinde integrallenebilirdir. Demek ki $\varepsilon \to 0$ için ikinci ve üçüncü terim $x$'e göre düzgün olarak yakınsar. $x$'in $f$'nin desteğine uzaklığı en az $1$ ise bunlar $0$'dır. Buna göre $T_\varepsilon f$ her $x$'te, $x$'e göre düzgün olarak yakınsar ve $T_\varepsilon f - T_{\varepsilon'} f$ farkları $1 \le p \le \infty$ olan her $L^p$'de $0$'a yakınsar. $Tf$ limit olsun. @eq:hcz-main ve Fatou lemması gereğince $Tf$ aynı sınırları sağlar.

*Madde 2, bütün fonksiyonlar.* $1 < p < \infty$, $f \in L^p$ ve $s > 0$ olsun. @prop:lsp-mollify ve @thm:lsp-dense gereğince kompakt destekli ve $\lVert f - h \rVert_p < s$ olan bir $h \in C^1$ fonksiyonu vardır. O zaman
$$ \lVert T_\varepsilon f - T_{\varepsilon'} f \rVert_p \le 2 C_n A \max(p, p') \, s + \lVert T_\varepsilon h - T_{\varepsilon'} h \rVert_p . $$
Demek ki $T_\varepsilon f$, $L^p$'de bir Cauchy ailesidir ve $L^p$'de bir $Tf$ limiti vardır. Sınır limite geçer.

$p = 1$ için $T$ operatörü $L^1 \cap L^2$ üzerinde zayıf sınırı sağlar: bu uzaydaki $f$ için $L^2$'de $T_\varepsilon f \to Tf$'dir, dolayısıyla bir alt dizi hemen her yerde yakınsar ve Fatou lemmasını önceki gibi kullanırız. @lem:hcz-extension gereğince $L^1$'e genişler. $f \in L^1$, $s > 0$ ve $\lVert f - h \rVert_1 < s$ olan yukarıdaki gibi bir $h$ için, $|T_\varepsilon f - Tf| > 3\alpha$ olan kümenin ölçüsü en çok şudur:
$$ |\{|T_\varepsilon (f - h)| > \alpha\}| + |\{|T_\varepsilon h - Th| > \alpha\}| + |\{|T(h - f)| > \alpha\}| \le \frac{2 C_n A}{\alpha} s + |\{|T_\varepsilon h - Th| > \alpha\}| . $$
Son terim $\varepsilon \to 0$ için $0$'a yakınsar. Demek ki ölçüde $T_\varepsilon f \to Tf$'dir. Sonlu sayıda $L^{p_j}$'den fonksiyonların bir $f = \sum_j f_j$ toplamı için $Tf = \sum_j Tf_j$ olsun. Bu, ölçüsü sonlu her küme üzerinde $T_\varepsilon f = \sum_j T_\varepsilon f_j$'nin ölçüde limitidir, dolayısıyla $f_j$'lerin seçimine bağlı değildir.

*Madde 3.* $f \in L^2$ kompakt $E$ kümesinin dışında $0$ ve $x \notin E$ olsun. $x$'in $E$'ye uzaklığının altındaki her $\varepsilon$ için $T_\varepsilon f(x) = \int K(x - y) f(y) \, dy$'dir. $T_\varepsilon f$'nin bir alt dizisi hemen her yerde $Tf$'ye yakınsar ve bu, @eq:hcz-off-diagonal eşitliğini verir. Her $T_\varepsilon$ ötelemelerle değişmelidir, dolayısıyla $T$ de öyledir.
:::

Bu, **Calderón-Zygmund teoremi**dir (Calderón-Zygmund theorem). $T_\varepsilon$ ve $T$ operatörlerine tekil integraller denir. $K(x - y)$ bir Calderón-Zygmund çekirdeğiyse @eq:hcz-size ve @eq:hcz-smooth, @eq:hcz-kernel-hormander gereğince daha büyük bir sabitle sağlanır. Demek ki @eq:hcz-cancel koşulunu sağlayan ve bir $L$ limiti olan böyle bir $K$, bir Calderón-Zygmund operatörü verir.

$n = 1$ ve $K(x) = \frac{1}{\pi x}$ için @eq:hcz-cancel içindeki integral $0$'dır. Burada $T = H$'dir: ikisi de $L^2$ üzerinde süreklidir ve kompakt destekli $f \in C^1(\mathbb{R})$ için ikisi de hemen her $x$ için $T_\varepsilon f(x)$'in limitidir (@prop:plch-principal-value). Demek ki M. Riesz teoremi (@thm:hht-riesz) yeniden, analitik fonksiyonlar olmadan çıkar. Şuna da ihtiyacımız var:
$$ H_\varepsilon f(x) = \frac1\pi \int_{|y| > \varepsilon} \frac{f(x - y)}{y} \, dy \ \to \ Hf \quad \text{şu uzayda: } L^p(\mathbb{R}) , \qquad \lVert H_\varepsilon f \rVert_p \le h_p \lVert f \rVert_p , $$ {#eq:hcz-hilbert}
burada $1 < p < \infty$'dur ve $h_p$ sabiti $\varepsilon$'a ve $f$'ye bağlı değildir.

## Kesilmeler yakınsamadığında

@eq:hcz-cancel sınırı, integrallerin bir limiti olduğunu söylemez.

::: example ex:hcz-imaginary-power (Sanal bir kuvvet)
$s \ne 0$ gerçek ve $\mathbb{R}^n$ üzerinde $K(x) = |x|^{-n + is}$ olsun. O zaman $|K(x)| = |x|^{-n}$ ve $|\nabla K(x)| = |{-n} + is| \, |x|^{-n-1}$'dir, dolayısıyla ilk iki koşul sağlanır (@exr:hcz-gradient). Kutupsal koordinatlar gereğince
$$ \int_{r < |x| < R} |x|^{-n + is} \, dx = n \omega_n \int_r^R t^{is - 1} \, dt = \frac{n \omega_n}{is} \big( R^{is} - r^{is} \big) . $$ {#eq:hcz-imaginary}
Bunun mutlak değeri en çok $\frac{2 n \omega_n}{|s|}$'dir. Demek ki kesilmeler $1 < p < \infty$ olan her $L^p$ üzerinde sınırlıdır. Ama $\varepsilon^{is} = e^{is \log \varepsilon}$, $\varepsilon \to 0$ için birim çember üzerinde döner ve limiti yoktur. @eq:hcz-three-parts içindeki son terim $\frac{n \omega_n}{is} (1 - \varepsilon^{is}) f(x)$'tir ve öteki iki terim yakınsar. Demek ki kompakt destekli $f \in C^1(\mathbb{R}^n)$ için $T_\varepsilon f(x)$, $f(x) \ne 0$ olan hiçbir $x$ için yakınsamaz: yarıçapı $\frac{n \omega_n}{|s|} |f(x)|$ olan bir çembere yaklaşır ve onun üzerinde döner. @fig:hcz-truncations bunu gösteriyor.
:::

::: figure fig:hcz-truncations {fig=n13-hcz-truncations width=0.95}
$n = 1$, $s = 1$ ve $f = 1_{[-1, 1]}$ için $T_\varepsilon f(0) = \int_{\varepsilon < |y| < 1} |y|^{-1 + is} dy$ kesilmeleri. Solda: $\log \frac1\varepsilon$'a göre gerçek kısım (düz) ve sanal kısım (kesikli), ikisi de $2\pi$ periyoduyla. Sağda: aynı değerler karmaşık düzlemde, merkezi $-2i$ ve yarıçapı $2$ olan çember üzerinde. Dört nokta $\log \frac1\varepsilon = 0$, $\frac\pi2$, $\pi$ ve $\frac{3\pi}{2}$'dedir ve sonra değerler yinelenir.
:::

Böyle bir çekirdek için yine de kesilmelerin boyunca yakınsadığı bir $\varepsilon_j \to 0$ dizisi seçilebilir (@exr:hcz-sequence). Farklı diziler farklı operatörler verebilir ve bunların farkı birim operatörün bir katıdır.

::: check chk:hcz-main
1. Üç koşuldan hangisi $|x|^{-n}$ için, hangisi $|x|^{-n} \sin |x|$ için sağlanmaz?
2. $K$ üç koşulu $A$ sabitiyle sağlasın. Her $t > 0$ için $K_t(x) = t^{-n} K(x / t)$'nin de sağladığını gösterin.
3. $K(-x) = -K(x)$ olsun. @eq:hcz-cancel koşulunun sağlandığını ve $L = 0$ olduğunu gösterin.
:::
