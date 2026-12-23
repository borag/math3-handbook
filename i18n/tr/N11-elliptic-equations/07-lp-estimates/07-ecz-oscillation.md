---
title: "Sınırlı salınım"
source: content/N11-elliptic-equations/07-lp-estimates/07-ecz-oscillation.md
source_hash: "b572c906"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir sınırın yerini ne tutar?

$p = \infty$ için eşitsizlik bozulur (@prop:ecz-endpoint), ama $\partial_{12} u$ bir logaritmadan daha kötü olamaz. Bunu kesin biçimde söylemek için, $\log r$ için sonlu olan ve sabitleri görmeyen bir niceliğe ihtiyacımız vardır. Bu, küpler üzerindeki $\frac{1}{|Q|} \int_Q |w - w_Q| \, dx$ ortalama salınımıdır.

$w = \log |x|$ için o, bütün küpler için aynı sayıyla sınırlıdır: bir ölçek değişikliği $w$'ye bir sabit ekler ve sabitler sayılmaz. Kenarına oranla $0$'dan uzak olan bir küp üzerinde $w$ neredeyse sabittir. Burada iki olguya ihtiyacımız vardır. $T$ operatörü sınırlı fonksiyonları ortalama salınımı sınırlı fonksiyonlara götürür. Ve böyle fonksiyonlar, üstel fonksiyona geçildikten sonra bile integrallenebilirdir.

::: proposition prop:ecz-bounded-oscillation (Sınırlı sağ taraflar)
Yalnızca $n$'ye bağlı öyle bir $C$ sabiti vardır ki $f \in L^2(\mathbb{R}^n) \cap L^\infty(\mathbb{R}^n)$ ve her $Q$ küpü için
$$ \frac{1}{|Q|} \int_Q |Tf - (Tf)_Q| \, dx \le C \, \lVert f \rVert_\infty . $$ {#eq:ecz-bounded-oscillation}
:::

::: proof
$y_Q$, $Q$'nun merkezi, $s$ kenarı ve $B$, $y_Q$ çevresindeki $s \sqrt n$ yarıçaplı yuvar olsun. $f = f_1 + f_2$ olsun; burada $B$ üzerinde $f_1 = f$, dışında $f_1 = 0$'dır. Yakın parça için Cauchy-Schwarz eşitsizliğini ve $L^2$'deki sınırı kullanın:
$$ \frac{1}{|Q|} \int_Q |T f_1| \, dx \le \Big( \frac{1}{|Q|} \int |T f_1|^2 \, dx \Big)^{1/2} \le \Big( \frac{|B|}{|Q|} \Big)^{1/2} \lVert f \rVert_\infty . $$
Uzak parça için $m = \int_{\mathbb{R}^n \setminus B} K(y_Q - y) f(y) \, dy$ olsun. Bu sonludur, çünkü $K$ ve $f$ orada $L^2$'dedir. @eq:ecz-off-support ve, $x$ ile $y$'nin rolleri değiştirilmiş olarak, @eq:ecz-kernel-difference gereğince hemen her $x \in Q$ için
$$ |T f_2(x) - m| \le \lVert f \rVert_\infty \int_{|y - y_Q| > s\sqrt n} \frac{C s}{|y - y_Q|^{n+1}} \, dy \le C \, \lVert f \rVert_\infty . $$
Demek ki $|Tf - m|$'nin $Q$ üzerindeki ortalaması en çok $C \lVert f \rVert_\infty$'dur. Her $m$ sabiti için $|w - w_Q|$'nun ortalaması, $|w - m|$'nin ortalamasının en çok iki katıdır.
:::

## Üstel fonksiyon

@fig:ecz-oscillation birim aralık üzerindeki logaritmayı gösteriyor. Onun, ortalamasının $s$'den daha çok üstünde olduğu kümenin ölçüsü $e^{-s}$ gibi azalır. Sonraki lemma, ortalama salınımı sınırlı olan bütün fonksiyonlar için en kötü durumun bu olduğunu söyler. İspat durma küplerini yeniden ve yeniden, her seferinde bir önceki seferin küplerinin içinde kullanır.

::: figure fig:ecz-oscillation {fig=n11-ecz-oscillation width=0.95}
$Q_0 = (0, 1)$ üzerinde $w = \log \frac1x$ fonksiyonu. (a) $w$, $Q_0$ üzerindeki $1$ ortalamasıyla ve $(0, \frac12)$ ile $(0, \frac14)$ üzerindeki, her adımda $\log 2$ artan ortalamalarıyla. (b) $|w - 1| > s$ olan kümenin ölçüsü, logaritmik ölçekte. $s \ge 1$ için $e^{-1-s}$'dir.
:::

::: lemma lem:ecz-exponential (Üstel integrallenebilirlik)
$Q_0$ bir küp ve $w \in L^1(Q_0)$ olsun. $M > 0$ ve her $Q \subseteq Q_0$ küpü için $\frac{1}{|Q|} \int_Q |w - w_Q| \, dx \le M$ olsun. $c_n = 2^{-n-1} \log 2$ ile
$$ \big| \{ x \in Q_0 : |w - w_{Q_0}| > s \} \big| \le 2 e^{-c_n s / M} \, |Q_0| \qquad \text{şunların hepsi için: } s \ge 0 , $$ {#eq:ecz-exponential}
$$ \frac{1}{|Q_0|} \int_{Q_0} e^{c \, |w - w_{Q_0}|} \, dx \le 3 \quad \text{ ve } \quad \frac{1}{|Q_0|} \int_{Q_0} e^{c w} \, dx \cdot \frac{1}{|Q_0|} \int_{Q_0} e^{-c w} \, dx \le 9 , \qquad c = \frac{c_n}{2M} . $$ {#eq:ecz-exponential-mean}
:::

::: proof
$w$'yi $M$'ye bölün, böylece $M = 1$ olur.

*Tek bir adım.* $Q$, $Q_0$'da bir küp olsun ve $w - w_Q$'nun $Q$'da $2$ yüksekliğindeki $Q_k$ durma küplerini alın. Buna izin vardır, çünkü $|w - w_Q|$'nun ortalaması en çok $1$'dir. @lem:ecz-stopping-cubes gereğince
$$ \sum_k |Q_k| \le \frac12 |Q| , \qquad |w_{Q_k} - w_Q| \le 2^{n+1} , \qquad |w - w_Q| \le 2 \ \text{\ hemen her yerde, şunun dışında: } \textstyle\bigcup_k Q_k . $$

*Bütün adımlar.* $Q_0$ ile başlayın. Adımı onun durma küplerinin her birinde, sonra onlarınkilerin her birinde yapın ve böyle sürdürün. $m$ adımının küplerinin hacmi birlikte en çok $2^{-m} |Q_0|$'dır. $x \in Q_0$, $m$ adımının hiçbir küpünde olmasın. Sıfır ölçülü bir küme farkıyla, $x$'in o adımın hiçbir küpünde olmadığı bir ilk $j \le m$ adımı vardır. $Q_0$'dan aşağı inerken $j - 1$ küpten geçeriz ve sonuncusunda $w$'nin kendi ortalamasından farkı en çok $2$'dir. Demek ki
$$ |w(x) - w_{Q_0}| \le (j - 1) \, 2^{n+1} + 2 \le m \, 2^{n+1} . $$
Bu yüzden $m = 0, 1, 2, \dots$ için $|\{ |w - w_{Q_0}| > m \, 2^{n+1} \}| \le 2^{-m} |Q_0|$'dır. $s \ge 0$ için $m$, $2^{-n-1} s$'nin tam kısmı olsun. O zaman $2^{-m} \le 2 \cdot 2^{-s / 2^{n+1}} = 2 e^{-c_n s}$'dir.

*İntegraller.* Katmanlı pasta formülü gereğince, $c = \frac12 c_n$ ile,
$$ \frac{1}{|Q_0|} \int_{Q_0} e^{c \, |w - w_{Q_0}|} \, dx = 1 + \int_0^\infty c \, e^{cs} \, \frac{|\{ |w - w_{Q_0}| > s \}|}{|Q_0|} \, ds \le 1 + \int_0^\infty 2c \, e^{-cs} \, ds = 3 . $$
Son iddiadaki iki çarpan en çok $3 e^{c w_{Q_0}}$ ve $3 e^{-c w_{Q_0}}$'dır.
:::

Son iddia Bölüm 9'da kullanılacaktır. $w$ pozitif bir $u$ fonksiyonunun logaritmasıysa, bu iddia $u$'nun küçük bir kuvvetinin ortalamasını $\frac1u$'nun aynı kuvvetinin ortalamasıyla karşılaştırır. Harnack eşitsizliğinin ispatında pozitif kuvvetlerden negatif kuvvetlere giden köprü budur.

::: example ex:ecz-log (Logaritma)
$(0, 1)$ üzerinde $w = \log \frac1x$ olsun. Ortalaması $1$'dir ve
$$ \int_0^1 e^{c w} \, dx = \int_0^1 x^{-c} \, dx = \frac{1}{1 - c} \qquad \text{şunlar için: } c < 1 , $$
$c \ge 1$ için ise integral sonsuzdur. Demek ki salınımın büyüklüğüne bağlı bir $c$ üssü gereklidir. $w$'nin $(0, 1)$ üzerindeki ortalama salınımı $2 \int_0^{1/e} (\log \frac1x - 1) \, dx = \frac2e \approx 0.736$'dır. Ölçekleme gereğince her $(0, a)$ aralığında aynı değeri alır.
:::

İki sonuç birlikte şunu söyler: bir $u \in C_c^\infty(\mathbb{R}^n)$ fonksiyonu için $|\Delta u| \le 1$ ise $e^{c \, |D^2 u - (D^2 u)_Q|}$'nun her $Q$ küpü üzerindeki ortalaması sınırlıdır; burada $c$ ve sınır yalnızca $n$'ye bağlıdır. Calderón-Zygmund eşitsizliğinin $p = \infty$'daki doğru uç noktası budur.

::: check chk:ecz-oscillation
1. $|w - w_Q|$'nun $Q$ üzerindeki ortalamasının, her $m$ sabiti için, $|w - m|$'nin ortalamasının en çok iki katı olduğunu gösterin.
2. $(0, \frac12)$'nin gösterge fonksiyonunun $(0, 1)$ üzerindeki ortalama salınımını hesaplayın. Bir gösterge fonksiyonunun en büyük ortalama salınımı nedir?
3. $\sqrt{\log \frac1x}$'in $a \le 1$ olan $(0, a)$ aralıkları üzerindeki ortalama salınımı sınırlı mıdır?
4. $n = 1$ ve $M = 1$ için @eq:ecz-exponential-mean içinde $c$'nin değeri nedir?
:::
