---
title: Aralarında asal etki
source: content/A15-finite-group-theory/03-schur-zassenhaus-hall/04-schz-coprime.md
source_hash: "f058441f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eşlenik tümleyenler, sonraki bölümlerin neredeyse her sayfada kullandığı bir araç verir. Bu araç, $|A|$ ile $|G|$ aralarında asalken bir $A$ otomorfizma grubunun $G$ üzerinde nasıl etki ettiğini söyler. Cevap şudur: $G$'nin, $A$'nın sabit bıraktığı elemanları grubun büyük bir kısmını denetler.

Bir $A$ grubu, bir $G$ grubu üzerinde otomorfizmalarla etki etsin ve $g \in G$'nin $a \in A$ altındaki görüntüsü için $a(g)$ yazın. $\Gamma = G \rtimes A$ yarı direkt çarpımında $a(g) = aga^{-1}$ olur. Demek ki $g$ ile $a$'nın komütatörü şudur:
$$
[g, a] = gag^{-1}a^{-1} = g\,a(g)^{-1} \in G .
$$ {#eq:schz-commutator}
$C_G(A)$, her $a \in A$ için $a(g) = g$ olan $g \in G$ elemanlarının alt grubu, $[G, A]$ da bütün $[g, a]$'ların ürettiği alt grup olsun. $G$'nin bir $U$ alt grubuna, her $a \in A$ için $a(U) = U$ ise *$A$-değişmez* denir.

::: definition def:schz-coprime-action (Aralarında asal etki) {lean="none: not in Mathlib"}
Sonlu bir $A$ grubunun sonlu bir $G$ grubu üzerinde otomorfizmalarla, $|A|$ ile $|G|$ aralarında asal olacak biçimdeki bir etkisine **aralarında asal etki** (coprime action) denir. Ayrıca $A$ ya da $G$ çözülebilirse buna *çözülebilir aralarında asal etki* deriz.
:::

Tek mertebeli gruplar teoremi gereğince aralarında asal her etki çözülebilirdir, çünkü $|A|$ ya da $|G|$ tek sayıdır [@feitthompson1963]. Önceki kısımdaki gibi bunu kullanmıyoruz. Uygulamaların çoğunda $A$ devirlidir ya da bir $p$-grubudur ve varsayım bu teorem olmadan da sağlanır.

## Glauberman lemması

::: lemma lem:schz-glauberman (Glauberman lemması) {lean="none: not in Mathlib"}
$A$, $G$ üzerinde çözülebilir aralarında asal bir etkiyle etki etsin. $A$ ve $G$'nin ikisi de bir $X \ne \varnothing$ kümesi üzerinde, $G$ geçişli olacak ve şu geçerli olacak biçimde etki etsin:
$$
a(gx) = a(g)\,(ax) \qquad \text{şunlar için: } a \in A,\ g \in G,\ x \in X .
$$ {#eq:schz-compatible}
O zaman $A$, $X$'in bir noktasını sabit bırakır ve $C_G(A)$, $A$'nın sabit bıraktığı noktaların kümesi üzerinde geçişli olarak etki eder.
:::

Bu lemmaya **Glauberman lemması** denir.

::: proof
@eq:schz-compatible gereğince $\Gamma = G \rtimes A$ grubu $X$ üzerinde $(ga)x = g(ax)$ ile etki eder. $\Gamma$'da $G$ normal alt grubunun $A$ tümleyeni vardır. Plan, nokta sabitleyenlerinde $A$'nın eşleniklerini bulmaktır. $x \in X$ olsun ve $\Gamma_x$ ile $G_x = G \cap \Gamma_x$, $x$'in sabitleyenleri olsun. $\gamma \in \Gamma$ için $\gamma x = gx$ olan bir $g \in G$ vardır, çünkü $G$ geçişlidir. Demek ki $\gamma \in G\Gamma_x$ ve $\Gamma = G\Gamma_x$ olur. Böylece $\Gamma_x/G_x \cong \Gamma/G \cong A$ olur ve $|G_x|$ ile $|A|$ aralarında asaldır.

*Sabit bir nokta.* @thm:schz-existence gereğince $G_x$'in $\Gamma_x$'te bir $B$ tümleyeni vardır ve $|B| = |A|$'dır. Demek ki $B$, $G$'nin $\Gamma$'da bir tümleyenidir. $G \trianglelefteq \Gamma$'ya uygulanan @thm:schz-conjugacy gereğince $A = gBg^{-1}$ olan bir $g \in G$ vardır. $B$, $x$'i sabit bıraktığından $A$ grubu $gx$'i sabit bırakır.

*Geçişlilik.* $A$, $x$'i ve $y$'yi sabit bıraksın ve $gx = y$ olan bir $g \in G$ seçin. O zaman $A$ ve $gAg^{-1}$, $\Gamma_y$'nin içindedir ve ikisi de orada $G_y$'nin tümleyenidir. @thm:schz-conjugacy gereğince $hgAg^{-1}h^{-1} = A$ olan bir $h \in G_y$ vardır. $G$'nin $c = hg$ elemanı $A$'yı normaller. $a \in A$ için $[c, a]$ komütatörü hem $G$'de hem $A$'dadır, dolayısıyla 1'dir. Böylece $c \in C_G(A)$ ve $cx = hy = y$ olur.
:::

## Sylow alt grupları, bölüm grupları, komütatörler

::: theorem thm:schz-coprime-action (Aralarında asal etki) {lean="none: not in Mathlib"}
$A$, $G$ üzerinde çözülebilir aralarında asal bir etkiyle etki etsin ve $C = C_G(A)$ olsun.

1. Her $p$ asalı için $G$'nin $A$-değişmez bir Sylow $p$-alt grubu vardır ve $C$, bu alt grupları eşlemeyle geçişli olarak permüte eder. $G$'nin her $A$-değişmez $p$-alt grubu bunlardan birinin içindedir.
2. $N$, $G$'nin $A$-değişmez bir normal alt grubu ise $C_{G/N}(A) = CN/N$ olur. Demek ki $N$'nin, $A$'nın kendisine gönderdiği her yan kümesi, $A$'nın sabit bıraktığı bir eleman içerir.
3. $[G, A]$ grubu, $G$'nin $A$-değişmez bir normal alt grubudur ve $G = [G, A]\,C$ olur.
4. $[[G, A], A] = [G, A]$ olur.
:::

::: proof
1. $G$ grubu, Sylow $p$-alt gruplarının kümesi üzerinde eşlemeyle geçişli olarak etki eder ve $a(gPg^{-1}) = a(g)\,a(P)\,a(g)^{-1}$ olur. Demek ki ilk iki ifadeyi @lem:schz-glauberman verir. Üçüncüsü için $Q$, verilen alt grubu içeren maksimal bir $A$-değişmez $p$-alt grubu olsun. $Q$'nun $G$'nin bir Sylow alt grubu olduğunu gösteriyoruz. $N_G(Q)$ grubu da $A$-değişmezdir, dolayısıyla $A$-değişmez bir $R$ Sylow $p$-alt grubu vardır. $N_G(Q)$'nun $Q$ normal $p$-alt grubu $R$'nin içindedir, dolayısıyla $Q = R$ olur. $Q$, $G$'nin bir Sylow $p$-alt grubu olmasaydı, @prop:solv-normalizers-grow gereğince onu içeren bir Sylow $p$-alt grubundaki normalleyeninden küçük olurdu. Bu, $Q = R$ ile çelişir.
2. $CN/N$'nin bir elemanını $A$ sabit bırakır. Tersine $A$, $gN$'yi sabit bıraksın. Bu, $A$'nın $X = gN$ kümesini kendisine göndermesi demektir. $N$ grubu $X$ üzerinde soldan çarpma ile etki eder; $gN = Ng$ olduğundan bu etki geçişlidir ve @eq:schz-compatible geçerlidir. $A$'nın $N$ üzerindeki etkisi yine çözülebilir aralarında asal bir etkidir. @lem:schz-glauberman gereğince $A$, $gN$'nin bir elemanını sabit bırakır.
3. $g, x \in G$ ve $a \in A$ için @lem:pgrp-commutator-rules içindeki kurallar $[xg, a] = x[g, a]x^{-1} \cdot [x, a]$ verir. Demek ki $x[g, a]x^{-1} \in [G, A]$ olur ve $[G, A]$ normaldir. $b \in A$ için $b([g, a]) = [b(g), bab^{-1}]$ olduğundan $A$-değişmezdir. @eq:schz-commutator gereğince $A$, $G/[G, A]$'nın her elemanını sabit bırakır. Demek ki $N = [G, A]$ ile 2. madde $G = C\,[G, A]$ verir.
4. $g \in G$ olsun ve $u \in [G, A]$, $c \in C$ olmak üzere $g = uc$ yazın. O zaman $[g, a] = uc\,a(c)^{-1}a(u)^{-1} = u\,a(u)^{-1} = [u, a]$ olur. Demek ki $[G, A]$'nın üreteçleri $[[G, A], A]$'nın içindedir. Öbür kapsama, $[G, A]$ $A$-değişmez olduğundan geçerlidir.
:::

::: corollary cor:schz-trivial-series (Çarpanlar üzerinde aşikâr) {lean="none: not in Mathlib"}
$A$, $G$ üzerinde aralarında asal bir etkiyle etki etsin ve $1 = G_0 \le G_1 \le \dots \le G_k = G$, her biri bir sonrakinde normal olan $A$-değişmez alt gruplar olsun. $A$, her $G_i/G_{i-1}$'in her elemanını sabit bırakıyorsa $G$'nin her elemanını sabit bırakır.
:::

::: proof
Bunu $A$'nın bir elemanının ürettiği devirli grup için ispatlamak yeter. Bu yüzden $A$ devirli olsun. $k$ üzerinde tümevarım kullanıyoruz ve $k = 0$ için gösterilecek bir şey yoktur. Tümevarımla $G_{k-1} \le C_G(A)$ olur. @thm:schz-coprime-action teoreminin 2. maddesi gereğince $G = C_G(A)\,G_{k-1} = C_G(A)$ olur.
:::

Bir $P$ $p$-grubu için bu, @thm:pgrp-coprime-automorphism teoreminin yeni bir ispatını verir. $A$, $P/\Phi(P)$'nin her elemanını sabit bırakıyorsa $P = C_P(A)\,\Phi(P)$, dolayısıyla @thm:pgrp-nongenerators gereğince $P = C_P(A)$ olur.

Mertebeler aralarında asal olmak zorundadır. $\mathbb{Z}/2$ grubu $\mathbb{Z}/4$ üzerinde $x \mapsto -x$ ile etki eder. $(\mathbb{Z}/4)/\{0, 2\}$ bölüm grubu üzerinde bu, birim dönüşümdür, ama $\{1, 3\}$ yan kümesinin sabit kalan bir elemanı yoktur. Burada $C = [G, A] = \{0, 2\}$'dir, dolayısıyla 2, 3 ve 4. maddelerin hiçbiri geçerli değildir.

## Değişmeli gruplar

Değişmeli bir $G$ için 3. maddedeki çarpım direkttir. O zaman $G$'nin kendisinin değişmeli olmasından başka bir çözülebilirlik varsayımı gerekmez.

::: corollary cor:schz-abelian-split (Değişmeli bir grup üzerinde aralarında asal etki) {lean="none: not in Mathlib"}
$A$, değişmeli bir $G$ grubu üzerinde aralarında asal bir etkiyle etki etsin. O zaman $G = [G, A] \times C_G(A)$ olur.
:::

::: proof
@thm:schz-coprime-action teoreminin 3. maddesi gereğince $G = [G, A]\,C_G(A)$ olur. $E(g) = \prod_{a \in A} a(g)$ dönüşümünü ele alın. $G$ değişmeli olduğundan bu bir homomorfizmadır. $b \in A$ için $E(b(g)) = \prod_a ab(g)$ çarpımının çarpanları $E(g)$'ninkilerle aynıdır. Demek ki $E(b(g)) = E(g)$, dolayısıyla $E([g, a]) = 1$ olur ve $E$, $[G, A]$ üzerinde aşikârdır. $c \in C_G(A)$ için $E(c) = c^{|A|}$ olur. Demek ki kesişimin bir $c$ elemanı $c^{|A|} = 1$ eşitliğini sağlar ve $|A|$ ile $|G|$ aralarında asal olduğundan $c = 1$ olur.
:::

::: example ex:schz-order-seven (Yedi vektör üzerinde mertebe 7)
$V = (\mathbb{Z}/2)^3$ olsun ve $\alpha$, matrisi şu olan doğrusal dönüşüm olsun:
$$
\begin{pmatrix} 0 & 0 & 1 \\ 1 & 0 & 1 \\ 0 & 1 & 0 \end{pmatrix} .
$$
Bu dönüşüm $e_1$ taban vektörünü $e_2$'ye, sonra $e_3$'e, sonra $e_1 + e_2$'ye gönderir ve böylece yedi vektörün hepsinden geçer, bkz. @fig:schz-coprime. Demek ki $A = \langle \alpha \rangle$'nın mertebesi 7'dir ve $A$ yalnızca 0'ı sabit bırakır. Böylece $C_V(A) = 0$ ve $[V, A] = V$ olur.

Şimdi mertebesi 3 olan $B$, $V$'nin koordinatlarını bir devirle permüte etsin. O zaman $C_V(B) = \{000, 111\}$ olur ve $[V, B]$, 1'lerinin sayısı çift olan vektörlerden oluşur. Demek ki $V = [V, B] \times C_V(B)$ olur ve mertebeler 4 ile 2'dir.
:::

::: figure fig:schz-coprime {fig=a15-schz-coprime width=0.9}
Bir küpün köşeleri olarak $(\mathbb{Z}/2)^3$'ün vektörleri. Sol: mertebesi 7 olan dönüşüm, 0'dan farklı yedi vektörü tek bir devirde hareket ettirir. Sağ: mertebesi 3 olan dönüşüm küpü, 000 ve 111'den geçen köşegen çevresinde döndürür. Dolu köşeler $[V, B]$'yi, çerçeve içindeki iki köşe $C_V(B)$'yi oluşturur.
:::

::: example ex:schz-field-automorphism (Çözülebilir olmayan bir grup üzerinde bir etki)
$G = \mathrm{SL}_2(\mathbb{F}_{32})$ olsun; mertebesi $32 \cdot 31 \cdot 33 = 32\,736$'dır. Bölüm 8'in ispatladığı gibi basittir, dolayısıyla çözülebilir değildir. $x \mapsto x^2$ dönüşümü, $\mathbb{F}_{32}$ cisminin mertebesi 5 olan bir otomorfizmasıdır. Matrislerin elemanlarına uygulandığında, $G$ üzerinde etki eden ve mertebesi 5 olan bir $A$ grubu verir. Etki aralarında asaldır, çünkü 5, 32 736'yı bölmez; $A$ da çözülebilirdir. $C_G(A) = \mathrm{SL}_2(2)$'dir ve mertebesi 6'dır. $G$'nin Sylow 2-alt grupları, $\mathbb{F}_{32}^2$'de 0'dan geçen 33 doğruya karşılık gelir. $A$-değişmez olanlar, elemanları $\mathbb{F}_2$'de olan 0'dan farklı bir vektör içeren üç doğruya karşılık gelir. $\mathrm{SL}_2(2)$ grubu, 1. maddenin söylediği gibi, bu üç doğruyu geçişli olarak permüte eder.
:::

::: check chk:schz-coprime
1. $A$, $G$ üzerinde $C_G(A) = 1$ olan çözülebilir aralarında asal bir etkiyle etki etsin. $G$'nin her $p$ için tam olarak bir $A$-değişmez Sylow $p$-alt grubu olduğunu gösterin.
2. $\mathbb{Z}/2$ grubu $\mathbb{Z}/15$ üzerinde $x \mapsto 4x$ ile etki eder. $[G, A]$ ve $C_G(A)$'yı bulun.
3. $A$, $G$ üzerinde $[[G, A], A] = 1$ olan aralarında asal bir etkiyle etki etsin. $A$'nın $G$'nin her elemanını sabit bıraktığını gösterin.
:::
