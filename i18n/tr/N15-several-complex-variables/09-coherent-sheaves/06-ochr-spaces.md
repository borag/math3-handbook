---
title: "Tekil noktalar ve karmaşık analitik uzaylar"
source: content/N15-several-complex-variables/09-coherent-sheaves/06-ochr-spaces.md
source_hash: "7978021a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tekil noktalar

Analitik bir kümenin düzenli noktaları onun açık ve yoğun bir alt kümesini oluşturur. Şimdi tekil noktaların denklemlerle verildiğini gösterebiliriz.

::: theorem thm:ochr-singular (Tekil noktalar analitik bir küme oluşturur) {lean="none: rests on thm:ochr-cartan"}
$A$, $n$ boyutlu bir $X$ karmaşık manifoldunda analitik bir küme olsun.

1. $\operatorname{Sing} A$, $X$'te analitik bir kümedir ve her $x \in \operatorname{Sing} A$ için $\dim_x \operatorname{Sing} A < \dim_x A$'dır.
2. $A$'nın $x$ yakınında saf boyutu $d$ olsun ve $g_1, \dots, g_m$, $\mathcal{I}_A$'yı $x$ yakınında üretsin. O zaman $x$ yakınındaki $y \in A$'lar için, $x$ yakınındaki $z_1, \dots, z_n$ koordinatlarında, şu geçerlidir:
$$ \operatorname{rank} \Bigl( \frac{\partial g_i}{\partial z_j}(y) \Bigr) \le n - d , $$ {#eq:ochr-rank}
ve eşitlik ancak ve ancak $y$, $A$'nın düzenli bir noktasıysa geçerlidir.
:::

::: proof
*2.* $y \in A$, $x$ yakınında olsun ve $\rho$, @eq:ochr-rank içindeki rank olsun. $g_i$ fonksiyonlarından, $y$'deki türevleri doğrusal bağımsız olan $\rho$ tanesini seçeriz. @prop:hsev-equations gereğince bunların $y$ yakınındaki ortak sıfırları $n - \rho$ boyutlu bir $M$ altmanifoldu oluşturur ve $y$ yakınında $A \subseteq M$'dir. Boyutun tanımı gereğince $d = \dim_y A \le n - \rho$'dur. Bu, eşitsizliktir. $\rho = n - d$ olsun. $A_y \ne M_y$ ise @cor:aset-dimension sonucunun 3. maddesi gereğince $\dim_y A < \dim_y M = d$'dir, çünkü bir altmanifoldun filizi indirgenemezdir. Bu yanlıştır, dolayısıyla $y$ yakınında $A = M$'dir ve $y$ düzenlidir.

Tersine, $y$ düzenli olsun. @eq:aset-regular-ideal gereğince $y$ yakınında, $\mathcal{I}(A_y) = (\zeta_{d + 1}, \dots, \zeta_n)$ olan $\zeta_1, \dots, \zeta_n$ koordinatları vardır. @thm:ochr-cartan gereğince $g_i$'ler aynı ideali üretir. Demek ki $y$ yakınında $\zeta_l = \sum_i b_{li}g_i$'dir. $g_i$'ler $y$'de sıfırdır, buna göre $d\zeta_l(y) = \sum_i b_{li}(y) \, dg_i(y)$'dir. $n - d$ tane $d\zeta_l(y)$ diferansiyeli doğrusal bağımsızdır. Demek ki $\rho \ge n - d$'dir.

*1.* $A$ kümesi kapalıdır ve $\operatorname{Reg} A$, $A$'da açıktır. Demek ki bir $x \notin A$ noktasının, tekil noktası olmayan bir komşuluğu vardır. $x \in A$ olsun. $A^1, \dots, A^s$, $x$'in açık bir $U_0$ komşuluğunda, $A_x$'in bileşenlerini temsil eden analitik kümeler olsun. @cor:aset-dimension sonucunun 2. maddesi gereğince bunları, saf boyutları $d_i$ olacak ve $U_0$'da $A = A^1 \cup \dots \cup A^s$ olacak biçimde seçebiliriz. $x$ yakınında şunu iddia ediyoruz:

$$ \operatorname{Sing} A = \bigcup_i \operatorname{Sing} A^i \; \cup \; \bigcup_{i < j} (A^i \cap A^j) . $$ {#eq:ochr-singular-union}

2\. madde gereğince her $\operatorname{Sing} A^i$, $x$ yakınında $A^i$ içinde, türevlerin $n - d_i$ boyutlu minörleriyle verilir, dolayısıyla sağ taraf $x$ yakınında analitik bir kümedir. $d_i = n$ için tekil nokta yoktur.

$y \in A$, $x$ yakınında olsun. $y$, $A^i$'lerin yalnızca birindeyse $y$ yakınında $A = A^i$'dir ve $y$, ancak ve ancak $A^i$ için tekilse $A$ için tekildir. Demek ki $i \ne j$ ile $y \in A^i \cap A^j$ olsun ve $y$'nin düzenli olduğunu varsayalım. O zaman $A_y$ filizi indirgenemezdir ve bileşenlerin $y$'deki filizlerinin birleşimidir. Demek ki bir $l$ için $A_y = A^l_y$'dir. $i$ ve $j$'den en az biri $l$ değildir; bu $j$ olsun. O zaman $A^j_y \subseteq A^l_y$'dir. @eq:aset-good-parts ve onun ispatı gereğince $x$'in bir $P_j \subseteq U_0$ komşuluğu ve $A^j$'de açık, $A^j \cap P_j$'de yoğun olan bağlantılı bir $S_j$ altmanifoldu vardır. $y \in P_j$ için $S_j$'nin $y$'ye istediğimiz kadar yakın noktaları vardır, dolayısıyla $A^l$, $S_j$'nin boş olmayan açık bir alt kümesini içerir. @lem:aset-identity gereğince $S_j \subseteq A^l$'dir. $A^l$, $U_0$'da kapalı olduğundan $A^j \cap P_j \subseteq A^l$ elde ederiz. Bu, bileşenlerin birbirinden farklı seçilmesiyle çelişir. Demek ki $y$ tekildir ve iddia ispatlanmıştır.

*Boyut.* $x \in \operatorname{Sing} A$ olsun ve $B$, $\operatorname{Sing} A$'nın $x$'teki filizinin indirgenemez bir bileşeni olsun. $B$ indirgenemez olduğundan bir $i$ için $B \subseteq A^i_x$'tir. $S_i$ kümesi $A$'nın düzenli noktalarından oluşur ve $x$ yakınında $A^i$'de yoğundur. Demek ki $B \ne A^i_x$'tir ve @cor:aset-dimension sonucunun 3. maddesi gereğince $\dim B < d_i \le \dim_x A$'dır.
:::

$x^2 = y^2z$ şemsiyesi için ideal, her noktanın yakınında, $f = x^2 - y^2z$ ile üretilir. Türevler $(2x, -2yz, -y^2)$'dir ve üçü de $A$ üzerinde ancak ve ancak $x = y = 0$ ise sıfırdır. Demek ki $\operatorname{Sing} A$, boyutu 1 olan $z$-eksenidir.

2\. madde saf bir boyut gerektirir. $A \subseteq \mathbb{C}^3$, $(z, w, v)$ koordinatlarıyla, $z = 0$ düzlemi ile $w = v = 0$ doğrusunun birleşimi olsun. İdeal $(zw, zv)$'dir ve üreteçlerin türevleri şu matrisi oluşturur:

$$ \begin{pmatrix} w & z & 0 \\ v & 0 & z \end{pmatrix} . $$ {#eq:ochr-plane-line}

Rankı, düzlemin düzenli noktalarında 1, doğrunun düzenli noktalarında 2 ve $0$'da 0'dır. Demek ki düzenli bir noktadaki rank bileşene bağlıdır. 1\. maddenin bileşenleri gerektirmesinin nedeni budur.

## Karmaşık analitik uzaylar

Şimdiye kadar analitik bir $A$ kümesi üzerindeki fonksiyonlar, çevreleyen uzayın fonksiyonlarının kısıtlamalarıydı. @thm:ochr-cartan gereğince bunlar iyi bir $\mathcal{O}_X/\mathcal{I}_A$ demeti oluşturur. Başka koherent idealler demetleri de kullanabiliriz; o zaman bölüm demeti kümeden daha çok şey bilir.

::: lemma lem:ochr-quotient (Bir bölüm demeti üzerindeki modüller) {lean="none: rests on cor:ochr-calculus"}
$\mathcal{I} \subseteq \mathcal{O}_X$ koherent bir idealler demeti ve $\mathcal{F}$, $\mathcal{O}_X/\mathcal{I}$ üzerinde bir modül demeti olsun. O zaman $\mathcal{F}$, ancak ve ancak $\mathcal{O}_X$ üzerinde koherentse $\mathcal{O}_X/\mathcal{I}$ üzerinde koherenttir. Özel olarak $\mathcal{O}_X/\mathcal{I}$, kendi üzerinde koherent bir demettir.
:::

::: proof
Kesitler $\mathcal{F}$'yi bu halka demetlerinden biri üzerinde ancak ve ancak öteki üzerinde üretiyorsa üretir. $s_1, \dots, s_p \in \mathcal{F}(U)$ olsun. $\mathcal{R}$, bunların $\mathcal{O}_X$ üzerindeki, $\mathcal{R}'$ de $\mathcal{O}_X/\mathcal{I}$ üzerindeki bağıntılar demeti olsun. O zaman $U$ üzerinde $\mathcal{I}^{p} = \mathcal{I} \oplus \dots \oplus \mathcal{I} \subseteq \mathcal{R}$ ve $\mathcal{R}' = \mathcal{R}/\mathcal{I}^{p}$'dir. $\mathcal{R}$ sonlu tipliyse $\mathcal{R}'$ de öyledir. $\mathcal{R}'$ sonlu tipliyse, üreteçlerinin kaldırılışları ile $\mathcal{I}^{p}$'nin üreteçleri birlikte, her noktanın yakınında, $\mathcal{R}$'yi üretir. Son ifade geçerlidir, çünkü $\mathcal{O}_X/\mathcal{I}$, @cor:ochr-calculus gereğince $\mathcal{O}_X$ üzerinde koherenttir.
:::

$\mathcal{O}_X/\mathcal{I}$'nın $V = V(\mathcal{I})$ sıfır kümesinin dışındaki bütün sapları $0$'dır. $X$'in kapalı bir $V$ alt kümesi üzerindeki bir $\mathcal{G}$ demeti, $X$ üzerinde, $V$ dışındaki sapları $0$ olan bir demetle aynı şeydir: $\mathcal{G}$'ye $U$ üzerinde $\mathcal{G}(U \cap V)$ kesitlerini veririz. Bu, *sıfırla genişletme*dir. Demek ki $\mathcal{O}_X/\mathcal{I}$'ya $V$ üzerinde bir demet olarak bakabiliriz.

::: definition def:ochr-space (Karmaşık analitik uzay) {lean="none: rests on lem:ochr-quotient"}
1. $U \subseteq \mathbb{C}^n$ açık ve $\mathcal{I} \subseteq \mathcal{O}_U$ koherent bir idealler demeti olsun. $\mathcal{I}$'nın *yerel modeli*, $V$ üzerindeki $\mathcal{O}_V = \mathcal{O}_U/\mathcal{I}$ halka demetiyle birlikte $V = V(\mathcal{I})$ kümesidir.
2. Bir **karmaşık analitik uzay** (complex space), *yapı demeti* denen bir $\mathcal{O}_X$ $\mathbb{C}$-cebirleri demetiyle birlikte bir $X$ Hausdorff uzayıdır. Her noktanın, demetiyle birlikte bir yerel modele izomorf olan açık bir komşuluğu vardır.
3. Hiçbir $\mathcal{O}_{X, x}$ halkasının $0$'dan farklı bir nilpotent elemanı yoksa karmaşık analitik uzaya *indirgenmiş* denir.
4. Karmaşık analitik uzayların bir *holomorf dönüşümü* $F : X \to Y$, $\mathbb{C}$-cebirleri demetlerinin bir $F^{\#} : \mathcal{O}_Y \to F_\ast\mathcal{O}_X$ homomorfizmasıyla birlikte sürekli bir dönüşümdür.
:::

Bir karmaşık manifold, haritalarında $\mathcal{I} = 0$ ile, bir karmaşık analitik uzaydır. Bir manifolddaki analitik bir $A$ kümesi, $\mathcal{O}_A = \mathcal{O}_X/\mathcal{I}_A$ ile, indirgenmiş bir karmaşık analitik uzaydır: $\mathcal{I}(A_x)$ bir radikal ideal olduğundan yerel halkalarında $0$'dan farklı nilpotent eleman yoktur. Tersine, @cor:ochr-radical gereğince bir yerel model ancak ve ancak $\mathcal{I} = \mathcal{I}_V$ ise indirgenmiştir. @lem:ochr-quotient gereğince bir karmaşık analitik uzayın $\mathcal{O}_X$ demeti kendi üzerinde koherenttir. Demek ki @cor:ochr-calculus koherent $\mathcal{O}_X$-modülleri demetleri için de geçerlidir: ispatı yalnızca $\mathcal{O}_X$'in koherent olmasını ve sapların Noether halkaları olmasını kullanır.

$\mathcal{O}_{X, x}$ halkaları $\mathcal{O}_n$'nin bölüm halkalarıdır. Yerel Noether halkalarıdır ve $\mathcal{O}_{X, x}/\mathfrak{m}_x = \mathbb{C}$'dir. Demek ki $\mathcal{O}_X$'in bir $f$ kesitinin her noktada bir $f(x) \in \mathbb{C}$ değeri vardır. Holomorf bir dönüşüm için $F^{\#}$, indirgenmiş uzaylar üzerinde, $g \mapsto g \circ F$ bileşkesidir. Genel olarak $F^{\#}$ dönüşümü $F$'den daha çok şey içerir, ama her noktanın yakınında yine bir bileşkedir.

::: lemma lem:ochr-ambient (Dönüşümler çevreleyen uzaydan gelir) {lean="none: rests on def:ochr-space"}
$V \subseteq U \subseteq \mathbb{C}^n$ ve $V' \subseteq U' \subseteq \mathbb{C}^m$ yerel modeller, $F : V \to V'$ holomorf bir dönüşüm ve $x \in V$ olsun. $U$, $x$'in çevresinde küçültüldükten sonra, $V$ üzerinde $\tilde F = F$ olan ve $F^{\#}$'ın $g$'nin sınıfını $g \circ \tilde F$'nin sınıfına gönderdiği holomorf bir $\tilde F : U \to U'$ dönüşümü vardır.
:::

::: proof
$w_1, \dots, w_m$, $\mathbb{C}^m$'nin koordinatları olsun. $x$ yakınında $F^{\#}(w_i)$ kesiti, holomorf bir $\tilde F_i$ fonksiyonunun sınıfıdır. $\tilde F = (\tilde F_1, \dots, \tilde F_m)$ olsun. $x' \in V$, $x$ yakınında ve $y' = F(x')$ olsun. Sapların $\varphi : \mathcal{O}_{V', y'} \to \mathcal{O}_{V, x'}$ homomorfizması $\mathfrak{m}_{y'}$'yi $\mathfrak{m}_{x'}$'in içine gönderir. Gerçekten de $g(y') = 0$ ise ve $\varphi(g)$'nin $x'$'teki değeri $c \ne 0$ ise $g - c$ tersinirdir, $\varphi(g - c)$ ise tersinir değildir. Bu olanaksızdır. Demek ki $\varphi(w_i - y'_i)$'nin $x'$'teki değeri $0$'dır, yani $\tilde F_i(x') = y'_i$'dir. Buna göre $x$ yakınında $V$ üzerinde $\tilde F = F$'dir ve $U$'yu, $\tilde F(U) \subseteq U'$ olacak kadar küçük seçeriz.

$g$, $y'$'de bir filiz ve $r \ge 1$ olsun. O zaman, $w_i$'lere göre bir $T$ polinomu ve bir $h \in \mathfrak{m}_{y'}^r$ ile, $g = T + h$'dir. Polinomlar için $\varphi(T)$, $T \circ \tilde F$'nin sınıfıdır. Demek ki $\varphi(g)$ ile $g \circ \tilde F$'nin sınıfının farkı $\mathfrak{m}_{x'}^r$'nin bir elemanıdır. Bu, bütün $r$'ler için geçerlidir ve @thm:acmp-krull-intersection gereğince $\bigcap_r \mathfrak{m}_{x'}^r = 0$'dır. Demek ki ikisi eşittir.
:::

::: example ex:ochr-double-point (Bir çift nokta)
$V$, $\mathbb{C}$ üzerindeki $(z^2)$ ideal demetinin yerel modeli olsun. Küme $0$ noktasıdır ve halkası şudur:
$$ \mathbb{C}\{z\}/(z^2) = \{a + bz : a, b \in \mathbb{C}\} , \qquad z^2 = 0 . $$ {#eq:ochr-double-point}
$\mathbb{C}$ üzerindeki bir $f$ fonksiyonu $V$ üzerinde $f(0) + f'(0)z$ elemanını verir. Demek ki $V$, değeri ve birinci türevi gören bir noktadır. Holomorf bir $V \to \mathbb{C}^m$ dönüşümü $z \mapsto p + vz$ ile, yani bir $p$ noktası ve bir $v \in \mathbb{C}^m$ vektörüyle verilir.

Çift noktalar liflerde ortaya çıkar. $F(z) = z^2$ dönüşümünün $y \ne 0$ üzerinde iki basit noktası vardır. $0$ üzerinde $z^2 = 0$ denklemi, @eq:ochr-double-point içindeki 2 boyutlu halkayı verir. Sıfırların kümesi bir noktadır, ama halka yine iki sayar.
:::

$y \in Y$ için holomorf bir $F : X \to Y$ dönüşümünün *lifi*, $\mathcal{O}_{X, x}/\mathfrak{m}_y\mathcal{O}_{X, x}$ halkalarıyla birlikte $F^{-1}(y)$ kümesidir; burada $\mathfrak{m}_y$'nin fonksiyonları $F^{\#}$ aracılığıyla etki eder. Yerel modellerde lif, $\mathcal{I}$'nın üreteçleri ve $\tilde F_i - y_i$ fonksiyonlarıyla verilir. Sıradaki kısımda bu halkalarla sayarız.

::: check chk:ochr-spaces
1. $A = \{zw = 0\} \subseteq \mathbb{C}^2$'nin tekil noktalarını @thm:ochr-singular ile, bir kez 2. maddeyle, bir kez de @eq:ochr-singular-union ile bulun.
2. $\mathbb{C}^2$ üzerindeki $(z)$, $(z^2)$ ve $(z^2, zw)$ ideal demetlerinin sıfır kümeleri aynıdır. Yerel modeller hangi noktalarda farklıdır? Hangileri indirgenmiştir?
:::
