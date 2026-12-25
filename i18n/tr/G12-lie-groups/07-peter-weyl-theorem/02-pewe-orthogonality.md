---
title: "Matris katsayıları"
source: content/G12-lie-groups/07-peter-weyl-theorem/02-pewe-orthogonality.md
source_hash: "56c11e67"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde kompakt grup, çarpma ve ters alma işlemleri sürekli olacak biçimde bir grup yapısı taşıyan kompakt bir $G$ [[metric-space|metrik uzayıdır]]. Demek ki kompakt bir grup, topolojisi bir metrikten gelen kompakt bir [[topological-group|topolojik gruptur]].

- Kompakt bir Lie grubu kompakt bir gruptur, çünkü Whitney teoremi gereğince bir $\mathbb{R}^N$'nin altmanifoldudur ve uzaklığını oradan alır (@prop:pou-compact-embedding).
- Kompakt bir grubun kapalı bir alt grubu kompakt bir gruptur.
- Sayılabilir sonsuz çoklukta çemberin, $\sum_i 2^{-i}|z_i - w_i|$ metriğiyle çarpımı ve $\mathbb{Z}_p$ $p$-sel tam sayıları kompakt gruplardır, ama Lie grubu değildirler (@ex:gexp-small-subgroups).

Böyle bir grubun bir sol Haar ölçüsü vardır. Bir Lie grubu için bu, @thm:lhaa-haar teoremidir. Öteki kompakt gruplar için varlığı ve biricikliği, N6'nın ispatsız olarak ifade ettiği @thm:rmk-haar teoreminden alırız. Ölçüyü toplam kütlesi $1$ olacak biçimde ölçekleriz, ona $\mu_G$ deriz ve onun için $dg$ yazarız. Demek ki $\int_G f \, dg$, $f$'nin ortalamasıdır. Boş olmayan açık bir kümenin sonlu sayıda ötelemesi $G$'yi örter, dolayısıyla böyle bir kümenin ölçüsü pozitiftir.

Bu ölçü $g \mapsto ga$ ya da $g \mapsto g^{-1}$ altında değişmez. $a \in G$ için $A \mapsto \mu_G(Aa)$ ölçüsü sol değişmezdir ve toplam kütlesi $1$'dir, dolayısıyla teklik gereğince $\mu_G$'dir. Bu yüzden $A \mapsto \mu_G(A^{-1})$ de sol değişmezdir ve aynı nedenle $\mu_G$'dir.

$G$'nin $V$ üzerindeki bir temsili, @def:sutw-representation tanımındaki gibi, sürekli bir $\rho \colon G \to GL(V)$ homomorfizmasıdır. Burada $V$, sonlu $d_V > 0$ boyutlu bir karmaşık vektör uzayıdır. $\rho(g)v$ yerine $gv$ yazarız. İki temsil arasındaki doğrusal bir $S \colon V \to V'$ dönüşümüne, $S(gv) = gS(v)$ ise $G$-dönüşümü denir; $V \cong V'$ ise birebir örten bir $G$-dönüşümünün var olduğu anlamına gelir. Bir iç çarpımın $G$ üzerindeki ortalaması değişmez bir iç çarpımdır; bu, @thm:lhaa-averaging teoreminin yalnızca $\mu_G$'yi kullanan ispatından çıkar. Bu yüzden $V$ üzerinde hep, ikinci yerde doğrusal olan değişmez bir [[inner-product|iç çarpım]] seçeriz. @cor:lhaa-complete-reducibility sonucundaki gibi $V$, indirgenemez temsillerin ortogonal toplamıdır.

[[schur-lemma|Schur lemması]] gerekir; ispatı @prop:sutw-schur önermesindeki gibidir. $V$ ve $V'$ indirgenemez, $S \colon V \to V'$ de bir $G$-dönüşümü olsun. $S$'nin çekirdeği ve görüntüsü değişmezdir, dolayısıyla $S = 0$'dır ya da $S$ birebir örtendir. $V = V'$ ise $S$'nin bir $c$ özdeğeri vardır. $S - cI$ dönüşümü, çekirdeği $\{0\}$'dan büyük olan bir $G$-dönüşümüdür, dolayısıyla $S = cI$'dır.

## Fonksiyon olarak elemanlar

::: definition def:pewe-matrix-coefficient (Matris katsayısı)
$V$, kompakt bir $G$ grubunun, üzerinde değişmez bir iç çarpım bulunan bir temsili olsun. $v, w \in V$ için
$$ \varphi_{v,w} \colon G \to \mathbb{C} , \qquad \varphi_{v,w}(g) = \langle v, gw \rangle $$ {#eq:pewe-coefficient}
fonksiyonuna bir **temsilin matris katsayısı** (matrix coefficient of a representation) denir; buradaki temsil $V$'dir. $v, w \in V$ olan bütün $\varphi_{v,w}$'lerin germesi $\mathcal{M}(V) \subseteq C(G)$'dir. Sonlu sayıda temsilin matris katsayılarının bir toplamına **temsil fonksiyonu** (representative function) denir ve $\mathcal{R}(G)$ bunların hepsinin kümesidir.
:::

::: lean def:pewe-matrix-coefficient
:::

$e_1, \dots, e_d$, $V$'nin bir ortonormal tabanı ise $\varphi_{e_i, e_j}(g) = \langle e_i, ge_j \rangle$, $g$'nin matrisinin $(i, j)$ elemanıdır. Bu $d^2$ eleman $\mathcal{M}(V)$'yi gerer. Aynı biçimde $\mathcal{M}(V)$, $\ell$ doğrusal form olmak üzere $g \mapsto \ell(gw)$ fonksiyonlarının germesidir. Demek ki iç çarpıma bağlı değildir ve $V \cong V'$ ise $\mathcal{M}(V) = \mathcal{M}(V')$'dür.

::: proposition prop:pewe-algebra (Temsil fonksiyonları) {lean="none: this library has matrix coefficients, but not the algebra that they span"}
$\mathcal{R}(G)$, sürekli fonksiyonların bir cebiridir. Sabitleri içerir ve $f$ ile birlikte $\bar f$'yi, $a \in G$ için $f(ag)$ ve $f(ga)$'yı ve $f(g^{-1})$'i içerir. Her $f \in \mathcal{R}(G)$, tek bir temsilin tek bir $\langle v, gw \rangle$ matris katsayısıdır.
:::

::: proof
Önce son iddia: $\sum_i \langle v_i, gw_i \rangle$, temsillerin ortogonal toplamında $(v_i)$ ve $(w_i)$'nin katsayısıdır. Çarpımlar, [[tensor-product|tensör çarpımının]] katsayılarıdır: $\langle v, gw \rangle\langle v', gw' \rangle = \langle v \otimes v', g(w \otimes w') \rangle$. Aşikâr $\mathbb{C}$ temsili sabitleri verir. Bir ortonormal tabanda $g$, $\mathbb{C}^d$ üzerinde $\bar g$ eşlenik matrisiyle etki etsin. Bu, $\overline V$ eşlenik temsilidir ve elemanları $V$'ninkilerin eşlenikleridir. Sonra, $\langle v, agw \rangle = \langle a^{-1}v, gw \rangle$ ve $\langle v, gaw \rangle = \langle v, g(aw) \rangle$'dir. Son olarak $\langle v, g^{-1}w \rangle = \langle gv, w \rangle = \overline{\langle w, gv \rangle}$'dir.
:::

::: example ex:pewe-circle-coefficients (Çember)
$S^1$ değişmelidir, dolayısıyla Schur lemması gereğince her $g$, indirgenemez bir $V$ üzerinde bir skalerle etki eder ve $d_V = 1$'dir. @thm:gexp-continuous-smooth gereğince sürekli $S^1 \to GL(1, \mathbb{C})$ homomorfizmaları pürüzsüzdür. Bunlar $t \mapsto e^{ct}$'ye yükselir ve $e^{2\pi c} = 1$ eşitliği, $m \in \mathbb{Z}$ olmak üzere $c = im$ verir. Demek ki indirgenemez temsiller $z \mapsto z^m$'dir. Temsil fonksiyonları $\sum_{|m| \le N} c_me^{imt}$ trigonometrik polinomlarıdır.
:::

## Ortogonallik

$L^2(G)$ üzerinde $\langle f, h \rangle = \int_G \overline{f(g)}\,h(g) \, dg$ iç çarpımını, $\lVert f \rVert$ normuyla birlikte kullanırız. Sürekli bir fonksiyonun maksimum normu $\lVert f \rVert_\infty$'dur ve $\lVert f \rVert \le \lVert f \rVert_\infty$'dur.

::: theorem thm:pewe-orthogonality (Matris katsayılarının ortogonalliği) {lean="none: this library has matrix coefficients, but not their orthogonality"}
$V$ ve $V'$, kompakt bir $G$ grubunun indirgenemez temsilleri olsun.

1. $V \not\cong V'$ ise $\mathcal{M}(V)$ ve $\mathcal{M}(V')$, $L^2(G)$'de ortogonaldir.
2. $v, w, v', w' \in V$ için
$$ \int_G \overline{\langle v, gw \rangle} \, \langle v', gw' \rangle \, dg = \frac{\langle v', v \rangle\langle w, w' \rangle}{d_V} . $$ {#eq:pewe-orthogonality}
:::

::: proof
$v, w \in V$ ve $v', w' \in V'$ olsun. $Ax = \langle w, x \rangle w'$ olan doğrusal $A \colon V \to V'$ dönüşümünün ortalaması şudur:
$$ \tilde A = \int_G gAg^{-1} \, dg , \qquad gAg^{-1}x = \langle w, g^{-1}x \rangle \, gw' = \langle gw, x \rangle \, gw' . $$ {#eq:pewe-mean-map}
Sol değişmezlik, $a \in G$ için $a\tilde Aa^{-1} = \tilde A$ verir, dolayısıyla $\tilde A$ bir $G$-dönüşümüdür. $\langle gw, v \rangle = \overline{\langle v, gw \rangle}$ olduğundan @eq:pewe-orthogonality içindeki integral $\langle v', \tilde Av \rangle$'dir. $V \not\cong V'$ ise $\tilde A = 0$'dır. $V = V'$ ise $\tilde A = cI$'dır. İz, $c \, d_V = \operatorname{tr} A = \langle w, w' \rangle$ verir. Demek ki integral, ileri sürüldüğü gibi, $c\langle v', v \rangle$'dir.
:::

Demek ki $V$'nin bir $e_i$ ortonormal tabanı için $d_V^2$ tane $\sqrt{d_V} \, \langle e_i, ge_j \rangle$ fonksiyonu ortonormaldir ve $\dim\mathcal{M}(V) = d_V^2$'dir. Tek bir elemanın mutlak değerinin karesinin ortalaması $1/d_V$'dir; böyle de olmalıdır: bir sütunun $d_V$ elemanının mutlak değerlerinin karelerinin toplamı $1$'dir.

::: example ex:pewe-su2-entries ($SU(2)$'nin elemanları)
$SU(2)$, $g = \begin{pmatrix} a & b \\ -\bar b & \bar a \end{pmatrix}$ ve $|a|^2 + |b|^2 = 1$ olmak üzere, $\mathbb{C}^2$ üzerinde etki etsin. Teorem, $a$, $b$, $\bar a$ ve $\bar b$'nin ikişer ikişer ortogonal olduğunu ve $|a|^2$'nin ortalamasının $\frac12$ olduğunu söyler.
:::

## Karakterler

$V$'nin karakteri, @def:sutw-character tanımındaki gibi, $\chi_V(g) = \operatorname{tr}(g|_V) = \sum_i \langle e_i, ge_i \rangle$'dir. Bu bir sınıf fonksiyonudur, yani $\chi_V(xgx^{-1}) = \chi_V(g)$'dir; ayrıca $\chi_V(e) = d_V$'dir. $\chi_{V \oplus V'} = \chi_V + \chi_{V'}$, $\chi_{V \otimes V'} = \chi_V\chi_{V'}$ ve $\chi_V(g^{-1}) = \overline{\chi_V(g)}$ olur; sonuncusu $\overline V$'nin karakteridir. $V^G$, $G$'nin sabit bıraktığı vektörlerin uzayı olsun.

$\widehat G$, $G$'nin indirgenemez temsillerinin izomorfizma sınıflarının kümesi olsun. Her sınıftan bir temsil seçeriz. $V \in \widehat G$ üzerinden bir toplam, bu temsiller üzerinden bir toplamdır.

::: corollary cor:pewe-characters (Karakterler) {lean="none: Mathlib has the orthogonality of characters only for finite groups"}
$G$ kompakt bir grup olsun.

1. $\widehat G$'de $\langle \chi_V, \chi_{V'} \rangle$, $V = V'$ için $1$, $V \ne V'$ için $0$'dır.
2. $G$'nin bir $U$ temsili, bütün $V \in \widehat G$ üzerinden, $V$'nin $m_V = \langle \chi_V, \chi_U \rangle$ kopyasının toplamıdır. Özel olarak $\dim U^G = \int_G \chi_U \, dg$'dir.
3. Karakterleri aynı olan iki temsil izomorftur.
4. $\int_G |\chi_U|^2 \, dg = \sum_V m_V^2$'dir. Demek ki $U$, ancak ve ancak bu ortalama $1$ ise indirgenemezdir.
:::

::: proof
1\. @eq:pewe-orthogonality gereğince $\langle \chi_V, \chi_V \rangle = \sum_{i,j} |\langle e_j, e_i \rangle|^2/d_V = 1$'dir; öteki durum teoremin 1. maddesidir.

2\. $U$'yu indirgenemez temsillerin toplamı olarak yazın ve $m_V$, bunlardan $V$'ye izomorf olanların sayısı olsun. O zaman $\chi_U = \sum_V m_V\chi_V$'dir ve 1. madde $m_V$'yi verir. Aşikâr $V = \mathbb{C}$ temsili için $m_V$ sayısı $\dim U^G$'dir, çünkü aşikâr olmayan indirgenemez bir temsilin $0$'dan başka sabit kalan vektörü yoktur.

3\. $m_V$ sayıları yalnızca $\chi_U$'ya bağlıdır.

4\. Bu, $\chi_U = \sum_V m_V\chi_V$ eşitliğinden ve 1. maddeden çıkar. Doğal sayıların karelerinin bir toplamı, yalnızca bu sayılardan biri $1$ ve ötekiler $0$ ise $1$'dir.
:::

::: example ex:pewe-adjoint ($SU(2)$'nin adjoint temsili)
$SU(2)$, Lie cebirinin $\mathfrak{sl}(2, \mathbb{C})$ karmaşıklaştırması üzerinde etki eder. $SU(2) \to SO(3)$ aracılığıyla bu, $SO(3)$'ün $\mathbb{C}^3$ üzerindeki etkisidir, dolayısıyla $\chi(g) = \operatorname{tr} g$ gerçektir. @ex:lhaa-trace gereğince $\chi^2$'nin ortalaması $1$'dir. Demek ki adjoint temsil indirgenemezdir.
:::

::: pitfall pit:pewe-irreducible
Gerçek sayılar üzerinde 4. madde yanlıştır. $SO(2)$ grubu $\mathbb{R}^2$ üzerinde değişmez doğru olmadan etki eder, ama $(2\cos t)^2$'nin ortalaması $2$'dir. $\mathbb{C}$ üzerinde uzay, karakterleri $e^{it}$ ve $e^{-it}$ olan iki doğrunun toplamıdır.
:::

Bölüm 6'dan dönme gruplarının listesini kullanırız. @thm:sutw-irreducible gereğince $SU(2)$'nin her $m \ge 0$ için, boyutu $m + 1$ olan yalnız bir indirgenemez $V_m$ temsili vardır ve başka indirgenemez temsili yoktur. $V_m$, derecesi $m$ olan homojen polinomlardan oluşur, dolayısıyla $-I$ onun üzerinde $(-1)^m$ ile etki eder. Demek ki $\widehat{SO(3)}$, $l \ge 0$ olan ve boyutu $2l + 1$ olan $V_{2l}$'lerden oluşur. $\theta$ kadar bir dönmenin orada karakteri şudur:
$$ \chi_{2l}(\theta) = 1 + 2\cos\theta + \dots + 2\cos l\theta = \frac{\sin(2l + 1)\frac\theta2}{\sin\frac\theta2} . $$ {#eq:pewe-chi}

::: check chk:pewe-orthogonality
1. $G$ değişmeli ve kompakt olsun. @thm:pewe-orthogonality ne söyler?
2. Aşikâr olmayan indirgenemez bir temsilin her $\varphi$ matris katsayısı için neden $\int_G \varphi \, dg = 0$'dır?
3. Bir $U$ temsili için $\int_G |\chi_U|^2 \, dg = 3$'tür. $U$'nun kaç indirgenemez parçası vardır ve bunlardan ikisi izomorf mudur?
:::
