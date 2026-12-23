---
title: "Perron yöntemi"
source: content/N9-partial-differential-equations/04-green-poisson/06-pgn-perron.md
source_hash: "d579b83b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## En büyük alt harmonik fonksiyon

$U$ sınırlı bir açık küme olsun ve $g$, $\partial U$ üzerinde sürekli olsun. $m$ ve $M$, $g$'nin minimumu ve maksimumu olsun. Şu aileyi düşünün:
$$ S_g = \{ v \text{ sürekli, şurada: } \bar U , \text{ alt harmonik, şurada: } U , \ v \le g \text{ şurada: } \partial U \} . $$ {#eq:pgn-family}
Bu aile boş değildir, çünkü $m$ sabiti ona aittir. $g$ verisiyle Dirichlet probleminin bir $h$ çözümü varsa, @prop:plp-subharmonic-rules önermesindeki karşılaştırma gereğince her $v \in S_g$ için $v \le h$'dir. Ayrıca $h$, $S_g$'ye aittir. Demek ki $h$, $S_g$'nin en büyük üyesidir.

::: definition def:pgn-perron (Perron çözümü)
$g$ verisi için Perron çözümü şu fonksiyondur:
$$ u_g(x) = \sup \{ v(x) : v \in S_g \} , \qquad x \in U . $$ {#eq:pgn-perron}
Bir harmonik fonksiyonun böyle bir supremum olarak kurulmasına **Perron yöntemi** (Perron's method) denir.
:::

::: lean def:pgn-perron
:::

$M$ sabitiyle karşılaştırma gereğince her $v \in S_g$ için $v \le M$'dir. Demek ki supremum sonludur ve $m \le u_g \le M$'dir.

İspatı ailenin üç özelliği yürütür. $v_1, v_2 \in S_g$ ise $\max(v_1, v_2) \in S_g$'dir. $v \in S_g$ ve $\bar B \subset U$ bir kapalı yuvarsa $v$'nin $B$ üzerindeki $V$ yükseltmesi $S_g$'ye aittir ve $v \le V$'dir. Yükseltme @thm:pgn-dirichlet-ball gereğince vardır ve $v$'yi $\partial U$ üzerinde değiştirmez. Son olarak, harmonik fonksiyonlardan oluşan, bir üst sınırı olan artan bir dizinin harmonik bir limiti vardır (@cor:plp-harnack-principle).

::: theorem thm:pgn-perron (Perron çözümü harmoniktir) {lean="none: needs the Harnack principle and the harmonic lift on balls of R^n, which Mathlib does not have"}
$U$ sınırlı bir açık küme olsun ve $g$, $\partial U$ üzerinde sürekli olsun. O zaman $u_g$, $U$ üzerinde harmoniktir. $U$ ve $g$ için Dirichlet probleminin bir çözümü varsa $u_g$, $U$ üzerinde bu çözümdür.
:::

::: proof
Son iddia yukarıda gösterildi, çünkü $h \in S_g$'dir ve her $v \in S_g$ için $v \le h$'dir. $u = u_g$ yazın. $B$, $\bar B \subset U$ olan bir yuvar olsun ve $x_0 \in B$ olsun. $u$'nun $B$ üzerinde harmonik olduğunu göstermek yeterlidir. $B$ üzerinde, $x_0$'da $u$ ile uyuşan bir $V$ harmonik fonksiyonu kurar, sonra $B$'nin tamamında $V = u$ olduğunu gösteririz.

*Adım 1.* $w_k(x_0) \to u(x_0)$ olan $w_k \in S_g$'ler seçin ve $v_k = \max(m, w_1, \dots, w_k)$ olsun. O zaman $v_k \in S_g$, $v_1 \le v_2 \le \dots$ ve $v_k(x_0) \to u(x_0)$ olur. $V_k$, $v_k$'nin $B$ üzerindeki yükseltmesi olsun. @prop:plp-lift gereğince $V_k \in S_g$, $v_k \le V_k$ ve $V_1 \le V_2 \le \dots$'dir. Demek ki $v_k(x_0) \le V_k(x_0) \le u(x_0)$'dır ve $V_k(x_0) \to u(x_0)$ olur. $B$ üzerinde $V_k$'ler harmoniktir, artar ve en çok $M$'dir. Harnack ilkesi gereğince $B$ üzerinde bir $V$ harmonik fonksiyonuna yakınsarlar. $B$ üzerinde $V \le u$'dur ve $V(x_0) = u(x_0)$'dır.

*Adım 2.* Bir $x_1 \in B$ için $V(x_1) < u(x_1)$ olduğunu varsayalım. $u$'nun tanımı gereğince $V(x_1) < w(x_1)$ olan bir $w \in S_g$ vardır. $w_k' = \max(V_k, w) \in S_g$ olsun ve $W_k$, bunun $B$ üzerindeki yükseltmesi olsun. $w_k'$'ler artar, dolayısıyla $W_k$'ler de artar. Adım 1'deki gibi $B$ üzerinde bir $W \le u$ harmonik fonksiyonuna yakınsarlar. $V_k \le w_k' \le W_k$ olduğundan $B$ üzerinde $V \le W$ elde ederiz.

*Adım 3.* $x_0$'da $u(x_0) = V(x_0) \le W(x_0) \le u(x_0)$'dır. Demek ki $W - V \ge 0$ harmonik fonksiyonu, $B$'nin $x_0$ noktasında $0$ minimumunu alır. Bir yuvar bağlantılıdır ve güçlü maksimum ilkesi gereğince $B$ üzerinde $W = V$'dir. Ama $W(x_1) \ge w(x_1) > V(x_1)$'dir. Bu çelişki, $B$ üzerinde $V = u$ olduğunu gösterir.
:::

::: example ex:pgn-perron-disc (Çözüme doğru yükselen fonksiyonlar)
$U$ birim disk olsun ve çember üzerinde $g(y) = y_1^2$ olsun. Çözüm $u = \frac12 (1 + x_1^2 - x_2^2)$'dir. $v = x_1^2$ fonksiyonu $S_g$'ye aittir ve çember üzerinde $v = g$'dir. $0$ çevresindeki $\rho < 1$ yarıçaplı disk üzerindeki yükseltmesi, orada $\frac12 (\rho^2 + x_1^2 - x_2^2)$'dir. $\rho \to 1$ iken yükseltmeler $u$'ya yükselir (@fig:pgn-perron). $S_g$'nin daha küçük üyeleri $0$ sabiti ve, $(|y_1| - s)^2 \ge 0$ olduğundan, $0 < s < 1$ için $2|x_1| s - s^2$'dir.
:::

::: figure fig:pgn-perron {fig=n9-pgn-perron width=0.75}
Birim disk ve $g = y_1^2$ için $S_g$'nin üyeleri, $x_2 = 0$ doğrusu üzerinde: $\max(0, |x_1| - \frac14)$ fonksiyonu, $x_1^2$ fonksiyonu ve $x_1^2$'nin $0.5$ ve $0.8$ yarıçaplı diskler üzerindeki yükseltmeleri. Kalın eğri $\frac12(1 + x_1^2)$ çözümüdür.
:::

## Hangi sınır değerleri alınır

Bir sonraki kısmın gösterdiği gibi, $u_g$'nin sınırdaki limitleri yanlış olabilir.

::: definition def:pgn-regular (Düzenli sınır noktası)
$U$ sınırlı bir açık küme ve $x_0 \in \partial U$ olsun. $\partial U$ üzerindeki her sürekli $g$ için, $x \in U$ olmak üzere $x \to x_0$ iken $u_g(x) \to g(x_0)$ oluyorsa $x_0$'a **düzenli sınır noktası** (regular boundary point) denir.
:::

::: lean def:pgn-regular
:::

Düzenlilik için bir test, tek bir karşılaştırma fonksiyonu kullanır. $x_0$'da bir *engel*, $\bar U$ üzerinde sürekli ve $U$ üzerinde üst harmonik olan, $\beta(x_0) = 0$ ve $\bar U \setminus \{x_0\}$ üzerinde $\beta > 0$ koşullarını sağlayan bir $\beta$ fonksiyonudur.

::: lemma lem:pgn-barrier (Engeller) {lean="none: needs the Perron method and the maximum principle for subharmonic functions on R^n, which Mathlib does not have"}
$U$ sınırlı bir açık küme ve $x_0 \in \partial U$ olsun.

1. $x_0$'da bir engel varsa $x_0$ düzenlidir.
2. $x_0$'ın yakınında bir engelin olması yeterlidir: bir $\rho > 0$ sayısı ve $\bar U \cap \bar B(x_0, \rho)$ üzerinde sürekli, $U \cap B(x_0, \rho)$ üzerinde üst harmonik, $x_0$'da $0$ ve başka yerlerde pozitif olan bir $\beta$ fonksiyonu.
:::

::: proof
*Madde 1.* $\varepsilon > 0$ olsun. $y \in \partial U$, $|y - x_0| < \delta$ için $|g(y) - g(x_0)| \le \varepsilon$ olan bir $\delta > 0$ seçin. $\bar U \setminus B(x_0, \delta)$ kompakt kümesi üzerinde engelin pozitif bir minimumu vardır. Demek ki orada $c\beta \ge 2 \max |g|$ olan bir $c > 0$ vardır. O zaman her $y \in \partial U$ için şu geçerlidir:
$$ g(x_0) - \varepsilon - c\beta(y) \le g(y) \le g(x_0) + \varepsilon + c\beta(y) . $$ {#eq:pgn-barrier-bounds}
Sol taraf, $\bar U$ üzerinde bir fonksiyon olarak, sürekli ve alt harmoniktir. Demek ki $S_g$'ye aittir ve en çok $u_g$'dir. Her $v \in S_g$ için $v - c\beta$ fonksiyonu alt harmoniktir ve sağdaki eşitsizlik gereğince $\partial U$ üzerinde en çok $g(x_0) + \varepsilon$'dur. Karşılaştırma gereğince $U$ üzerinde de en çok $g(x_0) + \varepsilon$'dur. $v$ üzerinden supremum alın. Sonuç olarak $U$ üzerinde $|u_g(x) - g(x_0)| \le \varepsilon + c\beta(x)$'tir. $x \to x_0$ iken $\beta(x) \to 0$ olur ve sol taraf $x_0$'ın yakınında en çok $2\varepsilon$'dur.

*Madde 2.* $E$, $\bar U$'nun $\frac{\rho}{2} \le |x - x_0| \le \rho$ olan noktalarının kümesi olsun. Bu küme kompakttır. $s > 0$, $\beta$'nın $E$ üzerindeki minimumu olsun; $E$ boşsa $s = 1$ olsun. $|x - x_0| \le \frac\rho2$ için $\beta' = \min(\beta, s)$, öteki $x \in \bar U$ için $\beta' = s$ alın. $E$ üzerinde $\min(\beta, s) = s$'dir, dolayısıyla $\beta'$ süreklidir. $U$'nun her noktasının, üzerinde $\beta'$'nün $\min(\beta, s)$ ya da $s$ sabiti olduğu bir komşuluğu vardır. $-\beta$ ve $-s$ için @prop:plp-subharmonic-rules önermesinin 1. maddesi gereğince ikisi de üst harmoniktir. Demek ki $\beta'$ bir engeldir.
:::

$B(a, R) \cap U = \emptyset$ ve $|x_0 - a| = R$ olan bir $B(a, R)$ açık yuvarı varsa $U$ kümesinin $x_0 \in \partial U$'da bir dış yuvarı vardır (@fig:pgn-exterior-ball).

::: figure fig:pgn-exterior-ball {fig=n9-pgn-exterior-ball width=0.95}
(a) $x_0$'da bir dış yuvarı olan bir bölge. Küçük yuvar bölgenin kapanışıyla yalnızca $x_0$'da kesişir. (b) $\mathbb{R}^3$'te $\beta(x) = \frac{1}{R} - \frac{1}{|x - a|}$ engeli, $R = 1$ için, $a$'dan çıkıp $x_0$'dan geçen doğru üzerinde.
:::

::: theorem thm:pgn-regular (Sınırlı bir küme üzerinde Dirichlet problemi) {lean="none: needs the Perron method with barriers, which Mathlib does not have"}
$U$, $n \ge 2$ olmak üzere $\mathbb{R}^n$'de sınırlı bir açık küme olsun.

1. $U$'nun $x_0 \in \partial U$'da bir dış yuvarı varsa $x_0$ bir düzenli sınır noktasıdır.
2. Dirichlet probleminin, yani
$$ \Delta u = 0 \ \text{ şurada: } U , \qquad u = g \ \text{ şurada: } \partial U , \qquad u \text{ sürekli, şurada: } \bar U , $$ {#eq:pgn-dirichlet}
probleminin, $\partial U$ üzerindeki her sürekli $g$ için bir çözümü ancak ve ancak her sınır noktası düzenliyse vardır. O zaman başka çözüm yoktur ve çözüm $U$ üzerinde $u_g$'dir.

Özel olarak, $U$'nun her sınır noktasında bir dış yuvarı varsa @eq:pgn-dirichlet probleminin her sürekli $g$ için tek bir çözümü vardır.
:::

::: proof
*Madde 1.* $B(a, R)$ dış yuvar olsun. Onun yerine, $R' = \frac R2$ ve $a' = \frac12(a + x_0)$ olmak üzere $B(a', R')$ yuvarını koyun. Bunun kapanışı $B(a, R) \cup \{x_0\}$ içindedir. $B(a, R)$ açık yuvarı $U$ ile kesişmez, dolayısıyla $\bar U$ ile de kesişmez. Buradan $\bar B(a', R') \cap \bar U = \{x_0\}$'dır. Şimdi şunu alın:
$$ \beta(x) = \Phi(x_0 - a') - \Phi(x - a') . $$ {#eq:pgn-ball-barrier}
Bu, $\mathbb{R}^n \setminus \{a'\}$ üzerinde harmoniktir ve $|x - a'| = R'$ için $0$'dır. $\Phi(z)$, $|z|$ ile kesin azaldığından $|x - a'| > R'$ için, dolayısıyla $\bar U \setminus \{x_0\}$ üzerinde pozitiftir. Demek ki $\beta$ bir engeldir ve @lem:pgn-barrier uygulanır.

*Madde 2.* Bütün sınır noktaları düzenli olsun. $U$ üzerinde $u = u_g$, $\partial U$ üzerinde $u = g$ alın. @thm:pgn-perron gereğince $u$, $U$ üzerinde harmoniktir. $x_0 \in \partial U$ olsun. $x \to x_0$ iken, $x \in U$ için düzenlilik gereğince, $x \in \partial U$ için ise $g$'nin sürekliliği gereğince $u(x) \to g(x_0)$ olur. Demek ki $u$, $\bar U$ üzerinde süreklidir ve bir çözümdür. @cor:plp-uniqueness gereğince başka çözüm yoktur.

Tersine, her $g$ için bir çözümün var olduğunu varsayalım. @thm:pgn-perron gereğince bu çözüm $U$ üzerinde $u_g$'ye eşittir ve $\bar U$ üzerinde sürekli olduğundan her $x_0 \in \partial U$ için $u_g(x) \to g(x_0)$ olur. Demek ki her sınır noktası düzenlidir. Son iddia iki maddeden çıkar.
:::

Dışbükey bir kümenin her sınır noktasında, bir destek düzleminin öbür yanında, her yarıçaptan bir dış yuvarı vardır. Demek ki Dirichlet problemi küpler, dışbükey çokyüzlüler ve bütün öteki sınırlı dışbükey açık kümeler üzerinde çözülebilir. Sınırın yerel olarak $C^2$ sınıfından bir fonksiyonun grafiği ve $U$'nun yalnızca bir yanda olduğunu varsayalım. O zaman $U$'nun her noktada bir dış yuvarı vardır, çünkü ikinci türevler eğriliği sınırlar. Bölgenin içine doğru sivrilen bir köşenin dış yuvarı yoktur. $n = 2$ için @exr:pgn-exterior-cone, bir dış koninin yeterli olduğunu gösterir.

::: corollary cor:pgn-green-exists (Green fonksiyonunun varlığı) {lean="none: needs the solution of the Dirichlet problem on a bounded open set, which Mathlib does not have"}
$U$, sınır noktalarının hepsi düzenli olan sınırlı bir açık küme olsun. O zaman $U$'nun bir Green fonksiyonu vardır. $f$, $\mathbb{R}^n$ üzerinde $C^1$ sınıfından ve bir yuvarın dışında $0$ ise, her sürekli $g$ için, $U$ üzerinde $-\Delta u = f$, $\partial U$ üzerinde $u = g$ probleminin $\bar U$ üzerinde sürekli olan tek bir çözümü vardır.
:::

::: proof
$x \in U$ için $y \mapsto \Phi(y - x)$ fonksiyonu $\partial U$ üzerinde süreklidir, dolayısıyla @def:pgn-green tanımındaki $h_x$ fonksiyonu vardır. İkinci iddia için $N$, $f$'nin Newton potansiyeli olsun. @thm:pgn-newtonian gereğince $u$, ancak ve ancak $u - N$, $U$ üzerinde $g - N$ sınır değerleriyle harmonikse bir çözümdür. Böyle tek bir fonksiyon vardır.
:::

::: check chk:pgn-perron
1. @thm:pgn-perron teoreminin ispatı $S_g$'nin iki üyesinin maksimumunu nerede kullanır?
2. $U = (0, 1)$ ve $n = 1$ olsun. Hangi fonksiyonlar alt harmoniktir ve $u_g$ nedir?
3. $U$, $1 < |x| < 2$ kabuğu olsun. $|x_0| = 1$ olan bir $x_0$ noktasında hangi $a$ noktası ve hangi $R$ yarıçapı bir dış yuvar verir?
:::
