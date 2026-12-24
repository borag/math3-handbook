---
title: "Gerçek formlar ve üniter temsiller"
source: content/G12-lie-groups/11-noncompact-groups/08-ncss-real-forms.md
source_hash: "e01cca88"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Karmaşık basit bir $\mathfrak{l}$ Lie cebirinin birkaç gerçek formu, yani $\mathfrak{g}_{\mathbb{C}} \cong \mathfrak{l}$ olan birkaç gerçek $\mathfrak{g}$ cebiri olabilir. Bunlardan biri kompakttır. Klasik cebirler için ötekileri listeliyoruz. Karmaşık cebirler de gerçek cebirlerdir ve listeye katılırlar.

$\mathbb{F}$, $\mathbb{R}$, $\mathbb{C}$ ya da $\mathbb{H}$ olsun ve $d = \dim_{\mathbb{R}}\mathbb{F}$ olsun. $\mathbb{F}$ üzerindeki matrisler sütunlar üzerinde soldan, skalerler sağdan etki eder. Şu gerçek Lie cebirlerini kullanıyoruz.

- $\mathfrak{sl}(n, \mathbb{F})$: $\operatorname{Re}\operatorname{tr} X = 0$ olan, $\mathbb{F} = \mathbb{C}$ için $\operatorname{tr} X = 0$ olan $n \times n$ matrisler $X$.
- $\mathfrak{so}(p, q)$, $\mathfrak{su}(p, q)$, $\mathfrak{sp}(p, q)$: $p$ tane $+$ ve $q$ tane $-$ işaretiyle $S = \operatorname{diag}(1, \dots, 1, -1, \dots, -1)$ için, sırasıyla $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$ üzerinde $X^*S + SX = 0$ olan $X$'ler. $\mathbb{F} = \mathbb{C}$ için ayrıca $\operatorname{tr} X = 0$'dır.
- $\mathfrak{sp}(2n, \mathbb{R})$: blokları $n$ boyutlu olan $S = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$ için $X^TS + SX = 0$ olan $X$'ler.
- $\mathfrak{so}^*(2n)$: $S = j \cdot 1$ için $X^*S + SX = 0$ olan, $\mathbb{H}$ üzerindeki $n \times n$ matrisler $X$.

::: proposition prop:ncss-real-forms (Klasik grupların kısıtlanmış kökleri) {lean="none: the proof is long and is left to a later pass"}
Tablodaki her cebir yarı basittir ve $\theta X = -X^*$ bir Cartan involüsyonudur. Tablo, bağlantılı matris grubu için $K$'yi, gerçek rankı ve kısıtlanmış kökleri gösterir. Burada $i < j$'dir, bütün işaretler ortaya çıkar ve katlılık iki noktadan sonra yazılıdır. Katlılığı $0$ olan bir kök bulunmaz.

| $\mathfrak{g}$ | $K$ | rank | kısıtlanmış kökler |
| --- | --- | --- | --- |
| $\mathfrak{sl}(n, \mathbb{F})$, $n \ge 2$ | $SO(n)$, $SU(n)$, $Sp(n)$ | $n - 1$ | $\pm(t_i - t_j) : d$ |
| $\mathfrak{so}(p, q)$, $1 \le p \le q$, $p + q \ge 3$ | $SO(p) \times SO(q)$ | $p$ | $\pm t_i \pm t_j : 1$, $\pm t_i : q - p$ |
| $\mathfrak{su}(p, q)$, $1 \le p \le q$ | $S(U(p) \times U(q))$ | $p$ | $\pm t_i \pm t_j : 2$, $\pm t_i : 2(q - p)$, $\pm2t_i : 1$ |
| $\mathfrak{sp}(p, q)$, $1 \le p \le q$ | $Sp(p) \times Sp(q)$ | $p$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(q - p)$, $\pm2t_i : 3$ |
| $\mathfrak{sp}(2n, \mathbb{R})$, $n \ge 1$ | $U(n)$ | $n$ | $\pm t_i \pm t_j : 1$, $\pm2t_i : 1$ |
| $\mathfrak{so}^*(2n)$, $n \ge 2$ | $U(n)$ | $r = \lfloor n/2 \rfloor$ | $\pm t_i \pm t_j : 4$, $\pm t_i : 4(n - 2r)$, $\pm2t_i : 1$ |

$\mathfrak{g}$, kompakt gerçek formu $\mathfrak{u}$ olan karmaşık yarı basit bir cebirse ve $\mathfrak{t}$, $\mathfrak{u}$'da maksimal değişmeliyse $\mathfrak{k} = \mathfrak{u}$, $\mathfrak{p} = i\mathfrak{u}$ ve $\mathfrak{a} = i\mathfrak{t}$'dir. Kısıtlanmış kökler, $\mathfrak{g}$'nin $\mathfrak{t}_{\mathbb{C}}$'ye göre kökleridir ve hepsinin katlılığı $2$'dir.
:::

*Plan:* bir $\langle v, w \rangle = v^*Sw$ formunun cebirleri için tek bir ispat yeter. Bir $X$ elemanı, bir simetrisi olan bir $\langle v, Xw \rangle$ formuyla aynı şeydir.

::: proof
*Yarı basitlik.* Bütün cebirler $X$ ile birlikte $X^*$'ı içerir. Karmaşıklaştırmalar, izomorfizma farkıyla, birinci satırda $\mathfrak{sl}_n$, $\mathfrak{sl}_n \oplus \mathfrak{sl}_n$, $\mathfrak{sl}_{2n}$ ve sonra $\mathfrak{so}_{p + q}$, $\mathfrak{sl}_{p + q}$, $\mathfrak{sp}_{2(p + q)}$, $\mathfrak{sp}_{2n}$ ve $\mathfrak{so}_{2n}$'dir. $\mathbb{H}$ için @prop:gliea-quaternionic önermesini kullanın: $M(n, \mathbb{H})$, $M(2n, \mathbb{C})$'nin, bir eşlenik doğrusal dönüşümle değişmeli olan gerçek formudur. $v^*Sw$'nin $j$ kısmı, $\mathbb{C}^{2n}$ üzerinde karmaşık bilineer bir formdur. $S = \operatorname{diag}(\pm1)$ için alterne, $S = j \cdot 1$ için simetriktir ve $\mathfrak{g}$, onu koruyan kuaterniyonik matrislerden oluşur. Bu karmaşık cebirler yarı basittir (@ex:kill-semisimple). Demek ki $\mathfrak{g}$'nin merkezi $0$'dır ve @prop:ncss-star uygulanır.

*Birinci satır.* İspat, $\mathfrak{g}_\alpha = \mathbb{F}E_{ij}$ ile, @ex:ncss-roots-sln örneğindekidir. Elemanları birbirinden farklı ve gerçek olan bir köşegen matrisle değişmeli olan bir Hermitsel matris köşegendir ve elemanları gerçektir.

*İzotropik vektörler.* Öteki satırlarda $S^* = \varepsilon S$ ve $S^*S = 1$'dir; $\varepsilon$ son iki satırda $-1$, ötekilerde $1$'dir. $1 \le i \le r$ için $\langle v_i^+, v_i^+ \rangle = \langle v_i^-, v_i^- \rangle = 0$ ve $\langle v_i^+, v_i^- \rangle \ne 0$ olan $v_i^+$, $v_i^-$ vektörleri ve bir $V_0$ kalanı buluyoruz. Bütün bu doğrular $v^*w$'ye göre, farklı çiftler ve $V_0$ ise forma göre de ortogonal olmalıdır. $S = \operatorname{diag}(\pm1)$ için $v_i^\pm = e_i \pm e_{p + i}$ alın. $\mathfrak{sp}(2n, \mathbb{R})$ için $e_i$ ve $e_{n + i}$ alın. $\mathfrak{so}^*(2n)$ için, $i$ kuaterniyonuyla ve $1 \le l \le r$ olmak üzere, $v_l^\pm = e_{2l - 1} \pm e_{2l}i$ alın; burada $(e_1 + e_2i)^*S(e_1 + e_2i) = j - iji = 0$'dır. $V_0$ kalanının boyutu $q - p$, $0$ ve $n - 2r \le 1$'dir. $Hv_i^\pm = \pm t_iv_i^\pm$ ve $HV_0 = 0$ olsun. Bu $H$'ler Hermitseldir, $\mathfrak{g}$'dedir ve $r$ boyutlu değişmeli bir $\mathfrak{a} \subseteq \mathfrak{p}$ uzayı oluşturur.

*Maksimaldir.* $X \in \mathfrak{p}$, $\mathfrak{a}$ ile değişmeli olsun. Doğruları ve $V_0$'ı korur. $v_i^\pm$ üzerinde gerçek bir $c_i^\pm$ sayısıdır, çünkü Hermitseldir. $\langle v_i^+, v_i^- \rangle \ne 0$ olduğundan $c_i^- = -c_i^+$ elde ederiz. $V_0$ üzerinde $S$ matrisi $\pm1$ ya da $j$'dir. $\pm1$ ise $X^* = -X$'tir, dolayısıyla orada $X = 0$'dır. $j$ ise $X$, $2xj = 0$ olan gerçek bir $x$ sayısıdır. Demek ki $X \in \mathfrak{a}$'dır.

*Kökler.* $X \in \mathfrak{g}$ için $\beta_X(v, w) = \langle v, Xw \rangle$ olsun. Bu, $w$'ye göre doğrusal olan ve $\beta(w, v) = -\varepsilon\overline{\beta(v, w)}$ olan bütün formları verir. Ayrıca $\beta_{[H, X]}(v, w) = -\beta_X(Hv, w) - \beta_X(v, Hw)$'dir. Demek ki $\beta_X$, yalnızca $H$'nin $\mu$ ve $\nu$ değerlerine ait bir özuzay çifti üzerinde $0$'dan farklıysa $X$'in ağırlığı $-(\mu + \nu)$'dür. $i \ne j$ için $v_i^\pm, v_j^\pm$ üzerindeki değer $\mathbb{F}$'nin herhangi bir elemanıdır; bu, katlılığı $d$ olan $\pm t_i \pm t_j$'yi verir. $v_i^\pm$ ve $V_0$ üzerindeki değerler, katlılığı $d \dim V_0$ olan $\pm t_i$'yi verir. $v_i^\pm, v_i^\pm$ üzerindeki $c$ değeri için $c = -\varepsilon\bar c$'dir. $\varepsilon = 1$ için sanaldır ve $d - 1$ boyut verir, $\varepsilon = -1$ için gerçektir. Bu, $\pm2t_i$'yi verir. $\mathbb{F} = \mathbb{C}$ için $\operatorname{tr} X = 0$ koşulu yalnızca $0$ ağırlığının bir kısmını kaldırır.

*$K$ grubu.* Cebiri, $X^* = -X$ olan $X \in \mathfrak{g}$'lerden oluşur. Birinci satırda bu, $SO(n)$, $SU(n)$ ya da $Sp(n)$'nin cebiridir. Öteki satırlarda koşul $X^* = -X$ ve $SX = XS$ demektir. $S = \operatorname{diag}(\pm1)$ için bunlar blok çiftleridir. Son iki satırda $X$, $S$ ile değişmelidir ve $S$ ile gerçek sayılar $\mathbb{C}$'nin bir kopyasını üretir, dolayısıyla $\mathfrak{u}(n)$ elde ederiz.

*Karmaşık cebirler.* @cor:ncss-compact-forms sonucunun ispatı gereğince $\mathfrak{u}$'nun eşlenik alması bir Cartan involüsyonudur. Gerisi, $\mathfrak{g}$'nin, uzaylarının karmaşık boyutu $1$ olan kök ayrışımıdır.
:::

Her satır bir kontrolden geçer: $\dim\mathfrak{p}$, rank artı pozitif köklerin katlılıklarının toplamıdır. $\mathfrak{su}(p, q)$ için bu $2pq$'dur.

Bazı küçük cebirler listenin dışında kalır ya da iki kez ortaya çıkar. $\mathfrak{so}(1, 1)$, $\mathfrak{so}^*(2)$ ve $\mathfrak{so}(2, \mathbb{C})$ cebirleri değişmelidir. $\mathfrak{so}(2, 2) \cong \mathfrak{sl}(2, \mathbb{R}) \oplus \mathfrak{sl}(2, \mathbb{R})$, $\mathfrak{so}^*(4) \cong \mathfrak{su}(2) \oplus \mathfrak{sl}(2, \mathbb{R})$ ve $\mathfrak{so}(4, \mathbb{C})$ cebirleri basit değildir. $3$ boyutta $\mathfrak{su}(1, 1) \cong \mathfrak{so}(1, 2) \cong \mathfrak{sp}(2, \mathbb{R}) = \mathfrak{sl}(2, \mathbb{R})$'dir.

Klasik listenin tam olduğunu ispatsız ifade ediyoruz [@cartan1914; @helgason2001]. Beş istisnai karmaşık cebirin hepsinin birlikte $12$ kompakt olmayan gerçek formu vardır: $G_2$ için bir, $F_4$ için iki, $E_6$ için dört, $E_7$ için üç ve $E_8$ için iki. Gerçek cebirler olarak beş cebirin kendileri bu $12$'nin içinde sayılmamıştır.

## $SL(2, \mathbb{R})$'nin eşlenik sınıfları {#sec:ncss-classes}

$SL(2, \mathbb{R})$'de değişmeli hiçbir alt grup tek başına bütün sınıflarla kesişmez (@fig:ncss-classes). $g \in SL(2, \mathbb{R})$'nin izi $s$ olsun; demek ki özdeğerleri $\lambda^2 - s\lambda + 1$'in sıfırlarıdır.

1. $|s| > 2$ olsun. İki gerçek özdeğer vardır. Bir özvektörü ölçekleyebiliriz, dolayısıyla $g$, $SL(2, \mathbb{R})$'de $\operatorname{diag}(\lambda, 1/\lambda)$'ya eşleniktir. Her $s$ için yalnız bir sınıf vardır. Bu sınıf $A$ ya da $-A$ ile kesişir.
2. $|s| < 2$ olsun. O zaman $g$'nin özdeğerleri, $0 < \varphi < \pi$ ile $e^{\pm i\varphi}$'dir. $\varphi$ ya da $-\varphi$ açılı bir dönmeye eşleniktir. Bu ikisi $GL(2, \mathbb{R})$'de $D = \operatorname{diag}(1, -1)$ ile eşleniktir. $SL(2, \mathbb{R})$'de eşlenik değildirler: $GL(2, \mathbb{R})$'nin, eşlenik alarak birini ötekine götüren her matrisi, $D$ ile, dönmelerle değişmeli olan bir $x + yJ$ matrisinin çarpımıdır ve $\det D(x + yJ) = -(x^2 + y^2) < 0$'dır. Demek ki her $s$ için iki sınıf vardır ve ikisi de $K$ ile kesişir.
3. $s = 2$ ve $g \ne 1$ olsun. O zaman $g$, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$'e ya da onun tersine eşleniktir. Bu ikisi $D$ ile eşleniktir ve onlarla değişmeli olan matrislerin determinantı $x^2 > 0$'dır. Demek ki $s = 2$ için, $1$'in sınıfıyla birlikte, üç sınıf vardır. $s = -2$ için bunların negatifleri olan üç sınıf daha vardır.

::: figure fig:ncss-classes {fig=g12-ncss-classes width=0.72}
$SL(2, \mathbb{R})$'nin eşlenik sınıfları. Bir $g$ matrisi, açık birim diskin dışında kalan $(\frac12\operatorname{tr} g, \frac12(g_{12} - g_{21}))$ noktasında çizilmiştir. Her düşey doğru ya da diskin kestiği bir doğrunun her yarısı tek bir sınıftır. $1$ ve $-1$ noktalarından geçen doğruların her birinde üç sınıf vardır.
:::

## Üniter temsiller {#sec:ncss-unitary}

Bölüm 5 gereğince kompakt bir grubun her temsili bir iç çarpıma göre üniterdir. Kompakt olmayan basit bir grup için bunun zıddı geçerlidir.

::: proposition prop:ncss-no-unitary (Sonlu boyutlu üniter temsil yoktur) {lean="none: the proof needs the differential of a continuous homomorphism of Lie groups, which Mathlib does not have"}
$G$ bağlantılı, $\mathfrak{g}$ basit ve kompakt olmayan olsun. O zaman her sürekli $\pi \colon G \to U(n)$ homomorfizması aşikârdır.
:::

::: proof
@thm:gexp-continuous-smooth gereğince $\pi$ pürüzsüzdür. $d\pi$'nin çekirdeği bir idealdir, dolayısıyla $\mathfrak{g}$ ya da $0$'dır. $0$ olduğunu varsayalım ve $b(X, Y) = -\operatorname{tr}(d\pi(X)d\pi(Y))$ olsun. $X \ne 0$ için $d\pi(X)$ matrisi çarpık Hermitseldir ve $0$ değildir, dolayısıyla $b(X, X)$, elemanlarının mutlak değerlerinin karelerinin toplamıdır. Demek ki $b$, $\mathfrak{g}$ üzerinde bir iç çarpımdır ve $b([X, Y], Z) = -b(Y, [X, Z])$'dir. Dolayısıyla $\operatorname{ad} X$, $b$'ye göre çarpık simetriktir ve bütün $X$'ler için $\kappa(X, X) = \operatorname{tr}((\operatorname{ad} X)^2) \le 0$'dır. Ama $\mathfrak{p} \ne 0$'dır ve orada $\kappa > 0$'dır. Demek ki $d\pi = 0$'dır ve $\exp\mathfrak{g}$'nin ürettiği grup, yani $G$ üzerinde $\pi = 1$'dir.
:::

Demek ki $SL(2, \mathbb{R})$'nin $\mathbb{C}^2$ üzerindeki temsili hiçbir iç çarpıma göre üniter değildir. $G$'nin aşikâr olmayan üniter temsilleri vardır, örneğin $L^2(G)$ üzerinde, ama bunlar sonsuz boyutludur. N26 cildi onları inceler.

::: check chk:ncss-real-forms
1. $\mathfrak{sp}(1, 1)$'in $K$'sini, gerçek rankını ve kısıtlanmış köklerini bulun. Hangi $\mathfrak{so}(p, q)$ cebirinin sayıları aynıdır?
2. $\operatorname{diag}(2, \frac12)$, $SL(2, \mathbb{R})$'de tersine eşlenik midir?
3. $SU(2) \times SL(2, \mathbb{R})$ için @prop:ncss-no-unitary önermesinin hangi varsayımı bozulur?
:::
