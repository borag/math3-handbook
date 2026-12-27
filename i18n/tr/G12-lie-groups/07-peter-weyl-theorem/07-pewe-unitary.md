---
title: "Üniter temsiller"
source: content/G12-lie-groups/07-peter-weyl-theorem/07-pewe-unitary.md
source_hash: "daf7bba9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$L^2(G)$, sonlu boyutlu temsillerin bir toplamıdır. Aynısı, kompakt bir grubun üniter dönüşümlerle etki ettiği her ayrılabilir Hilbert uzayı için doğrudur.

::: definition def:pewe-unitary (Üniter temsil)
$G$'nin bir $H$ Hilbert uzayı üzerindeki bir [üniter temsil]{.idx}i, $G$'den $H$'nin üniter operatörlerinin grubuna giden ve her $v \in H$ için $g \mapsto gv$ dönüşümünü sürekli kılan bir homomorfizmadır.
:::

::: lean def:pewe-unitary
:::

Operatör normunda süreklilik istemek fazla olurdu. Çemberin düzenli temsilinde $a = e^{i\pi/m}$ olsun. O zaman $R_a$, $e^{imt}$'yi onun negatifine götürür, dolayısıyla $m \to \infty$ iken $a \to 1$ olduğu hâlde $\lVert R_a - I \rVert = 2$'dir.

$H_1, H_2, \dots$ kapalı alt uzayları ikişer ikişer ortogonal ise ve elemanlarının sonlu toplamları $H$'de yoğun ise $H$ bunların ortogonal toplamıdır. O zaman her $v \in H$, $v_j$ $v$'nin $H_j$ üzerine ortogonal izdüşümü olmak üzere, yakınsak bir $\sum_j v_j$ toplamıdır.

::: lemma lem:pewe-subspace (Sonlu boyutlu alt uzaylar) {lean="none: the proof needs the spectral theorem for compact self-adjoint operators, which Mathlib does not have"}
$H \ne \{0\}$, kompakt bir $G$ grubunun üniter bir temsili olsun. O zaman $H$'nin $\{0\}$'dan farklı, sonlu boyutlu, değişmez bir alt uzayı vardır.
:::

::: proof
$k \in C(G)$ ve $v \in H$ için $\pi(k)v \in H$ şu koşulu sağlayan vektör olsun:
$$ \langle u, \pi(k)v \rangle = \int_G k(g)\,\langle u, gv \rangle \, dg \qquad \text{şu vektörlerin her biri için: } u \in H . $$ {#eq:pewe-integrated}
İntegral, eşlenik alındıktan sonra $u$'da doğrusal ve mutlak değerce en çok $\lVert k \rVert_\infty\lVert u \rVert\,\lVert v \rVert$ olduğundan, bu vektör @thm:hilb-riesz-frechet gereğince vardır. Demek ki $\lVert \pi(k)v \rVert \le \lVert k \rVert_\infty\lVert v \rVert$'dir. $g \to a^{-1}g$ değişken değiştirmesi $a\,\pi(k)v = \pi(L_ak)v$ verir.

$\lVert v \rVert = 1$ olan bir $v$'yi sabit tutun. $e$'nin, üzerinde $\operatorname{Re}\langle v, gv \rangle > \frac12$ olan bir komşuluğu vardır. Bu komşuluğun dışında $0$ olan, integrali $1$ olan sürekli bir $k \ge 0$ alın. O zaman $\operatorname{Re}\langle v, \pi(k)v \rangle \ge \frac12$'dir, dolayısıyla $\pi(k)v \ne 0$'dır. @thm:pewe-peter-weyl gereğince $\lVert k - \varphi \rVert_\infty < \frac12$ olan bir $\varphi \in \mathcal{R}(G)$ vardır. O zaman $\lVert \pi(k)v - \pi(\varphi)v \rVert < \frac12$ ve $\pi(\varphi)v \ne 0$'dır.

$p, q$ bir $U$ temsilinde olmak üzere $\varphi(g) = \langle p, gq \rangle$ yazın. O zaman $L_a\varphi$, $g \mapsto \langle ap, gq \rangle$'dur. Demek ki $p' \in U$ ile $\psi(g) = \langle p', gq \rangle$ olmak üzere $\pi(\psi)v$ vektörleri, $H$'nin değişmez bir alt uzayını oluşturur. Boyutu en çok $\dim U$'dur ve $\pi(\varphi)v \ne 0$'ı içerir.
:::

::: theorem thm:pewe-unitary (Kompakt grupların üniter temsilleri) {lean="none: the proof needs the Peter-Weyl theorem, which this library has not stated yet"}
$H$, kompakt bir $G$ grubunun ayrılabilir bir Hilbert uzayı üzerindeki üniter bir temsili olsun.

1. $H$, sonlu ya da sayılabilir sonsuz sayıda, sonlu boyutlu, indirgenemez değişmez alt uzayın ortogonal toplamıdır.
2. $V \in \widehat G$ için bu alt uzaylardan $V$'ye izomorf olanların sayısı, $V \to H$ $G$-dönüşümlerinin $\operatorname{Hom}_G(V, H)$ uzayının boyutudur. Demek ki toplamın seçimine bağlı değildir.
:::

::: proof
1\. $S$, $H$'nin bütün sonlu boyutlu değişmez alt uzaylarının toplamı olsun. $S$'nin kapanışı değişmezdir, ortogonal tümleyeni de öyledir. Bu tümleyen $\{0\}$ olmasaydı, @lem:pewe-subspace gereğince sonlu boyutlu, değişmez bir $\ne \{0\}$ alt uzayı içerirdi. Bu bir çelişkidir, dolayısıyla $S$ yoğundur.

$H$ ayrılabilirdir, dolayısıyla $S$'de, $H$'de yoğun olan bir $s_1, s_2, \dots$ dizisi vardır. Her $s_n$, sonlu boyutlu değişmez bir $F_n$ alt uzayındadır. $E_0 = \{0\}$ ve $E_n = F_1 + \dots + F_n$ olsun. $E_{n-1}$'in $E_n$'deki ortogonal tümleyeni sonlu boyutlu değişmez bir alt uzaydır, dolayısıyla indirgenemez alt uzayların ortogonal toplamıdır (@sec:pewe-orthogonality). $n = 1, 2, \dots$ için bütün bu alt uzaylar ikişer ikişer ortogonaldir ve sonlu toplamları her $s_n$'yi içerir.

2\. $H_1, H_2, \dots$ bu alt uzaylar, $T \colon V \to H$ de bir $G$-dönüşümü olsun. $H_j$ üzerine izdüşümle bileşkesi bir $G$-dönüşümüdür. Schur lemması gereğince bu bileşke, $H_j \not\cong V$ ise $0$, $H_j \cong V$ ise sabit tutulan bir $S_j \colon V \to H_j$ izometrisinin bir $c_jS_j$ katıdır. Demek ki $\lVert Tv \rVert^2 = \sum_j |c_j|^2\lVert v \rVert^2$'dir. Böyle $j$'lerin sayısı sonlu ise $c_j$ sayıları keyfîdir ve boyut bunların sayısıdır. Bunlardan sonsuz sayıda varsa $S_j$'ler bağımsızdır ve boyut sonsuzdur.
:::

Bu sayıya $V$'nin $H$'deki katlılığı deriz.

::: example ex:pewe-regular (Düzenli temsil)
$V \in \widehat G$ ve $v \in V$'yi sabit tutun. $\varphi_{v,w}$ fonksiyonu $R_a\varphi_{v,w} = \varphi_{v,aw}$ eşitliğini sağlar. Demek ki $w \mapsto \varphi_{v,w}$, $V$'den $L^2(G)$'ye bir $G$-dönüşümüdür. $V$'nin bir $e_1, \dots, e_d$ ortonormal tabanı için $v = e_1, \dots, e_d$'ye ait görüntüler, @fig:pewe-blocks içindeki $V$ bloğunun satırlarıdır. Bunlar ortogonaldir ve her biri $V$'ye izomorftur. Demek ki $V$'nin düzenli temsildeki katlılığı $d_V$'dir.
:::

Kompakt olmayan gruplar için teorem yanlıştır. $\mathbb{R}$ grubu $L^2(\mathbb{R})$ üzerinde $(R_ah)(x) = h(x + a)$ ile etki eder. $R_a$ operatörleri birbiriyle değişmeli olduğundan, sonlu boyutlu değişmez bir $\ne \{0\}$ alt uzayı bunların ortak bir $h$ özvektörünü içerirdi. Üniter bir operatörün özdeğerlerinin mutlak değeri $1$'dir, dolayısıyla $|h|$ hemen hemen her yerde sabit olurdu. Ama $0$'dan farklı bir sabit $L^2(\mathbb{R})$'de değildir.

::: check chk:pewe-unitary
1. Aşikâr temsil $L^2(G)$'de kaç kez bulunur ve nerededir?
2. $U(1)$, $L^2(\mathbb{R}^2)$ üzerinde dönmeyle etki etsin. $R_t$, $t$ kadar dönme olmak üzere, $f(R_t^{-1}x) = e^{imt}f(x)$ olan bütün $f$'lerin uzayını betimleyin.
3. @lem:pewe-subspace lemmasının ispatı $G$'nin kompakt olduğunu nerede kullanır?
:::
