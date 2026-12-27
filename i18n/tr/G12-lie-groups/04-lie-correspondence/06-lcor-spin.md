---
title: "Spin grupları ve küçük boyutlu gruplar"
source: content/G12-lie-groups/04-lie-correspondence/06-lcor-spin.md
source_hash: "f5726ae9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@thm:gsub-pi1-classical gereğince $n \ge 3$ için $\pi_1(SO(n))$ grubunun iki elemanı vardır. Demek ki $SO(n)$'nin evrensel örtüsü iki yapraklıdır.

::: definition def:lcor-spin (Spin grubu) {lean="none: Mathlib has the spin group from the Clifford algebra, but not as the universal covering group"}
$n \ge 3$ olsun. $\mathrm{Spin}(n)$ **spin grubu** (spin group), $SO(n)$'nin evrensel örtü grubudur.
:::

Bu grup kompakttır, çünkü $SO(n)$, düzgün örtülen sonlu sayıda kompakt kümenin birleşimidir ve bunların her birinin ters görüntüsü o kümenin iki kopyasından oluşur. Boyutu $n(n - 1)/2$'dir ve $SO(n)$ üzerinde izomorfizma farkıyla biriciktir. $\mathrm{Spin}(n) \to SO(n)$'nin çekirdeği iki elemanlı bir merkezî alt gruptur. $n \le 6$ için spin grubu Bölüm 1'in klasik gruplarından biridir, $n = 4$ için ise ikisinin çarpımıdır.

::: theorem thm:lcor-low-rank (Küçük boyutta örtüler) {lean="none: the proof is long and is left to a later pass"}
Aşağıdaki dönüşümler, sağdaki grup üzerine Lie grubu homomorfizmalarıdır ve her çekirdeğin iki elemanı vardır.

1. $SU(2) \to SO(3)$; burada $q$, sanal kuaterniyonlar üzerinde $v \mapsto qv\bar q$ ile etki eder.
2. $SU(2) \times SU(2) \to SO(4)$; burada $(p, q)$, kuaterniyonlar üzerinde $x \mapsto px\bar q$ ile etki eder.
3. $Sp(2) \to SO(5)$; burada $A$, $X^* = X$ olan ve izi $0$ olan kuaterniyonik $2 \times 2$ matrisler üzerinde $X \mapsto AXA^*$ ile etki eder.
4. $SU(4) \to SO(6)$; burada $A$, çarpık simetrik karmaşık $4 \times 4$ matrislerin bir gerçek uzayı üzerinde $S \mapsto ASA^T$ ile etki eder.
5. $SL(2, \mathbb{C}) \to SO(1, 3)_0$; burada $A$, $X^* = X$ olan karmaşık $2 \times 2$ matrisler üzerinde $X \mapsto AXA^*$ ile etki eder.
6. $SL(2, \mathbb{R}) \to SO(1, 2)_0$; burada $A$, gerçek simetrik $2 \times 2$ matrisler üzerinde $X \mapsto AXA^T$ ile etki eder.

1-5 numaralı dönüşümler evrensel örtülerdir. Demek ki $\mathrm{Spin}(3) \cong SU(2)$, $\mathrm{Spin}(4) \cong SU(2) \times SU(2)$, $\mathrm{Spin}(5) \cong Sp(2)$ ve $\mathrm{Spin}(6) \cong SU(4)$'tür.
:::

Altı ispatın hepsi aynı biçimdedir. Grubun koruduğu bir kuadratik formu olan bir gerçek vektör uzayı buluruz. Bu, bir ortogonal gruba bir homomorfizma verir. Birinci grup bağlantılıdır, dolayısıyla görüntü birim bileşenin içindedir. Çekirdek ayrık ise diferansiyel birebirdir (@prop:gliea-constant-rank). Boyutlar da eşitse diferansiyel birebir örtendir ve @lem:lcor-covering-hom dönüşümün bir örtü olduğunu gösterir. @fig:lcor-low-rank altı dönüşümü listeler.

::: figure fig:lcor-low-rank {fig=g12-lcor-low-rank width=1.0}
@thm:lcor-low-rank teoreminin örtüleri. Her ok iki yapraklıdır ve bir satırdaki iki grubun boyutu aynıdır. Soldaki grubun temel grubu sağdadır: son satır dışında aşikârdır.
:::

::: proof
*Madde 1*, @thm:lgp-su2-so3 teoremidir ve $SU(2)$, $S^3$ küresi olarak basit bağlantılıdır.

*Madde 2.* $p$ ve $q$ birim kuaterniyonları için $|px\bar q| = |x|$'tir. Demek ki $(p, q)$, $O(4)$'ün bir elemanına, kaynak bağlantılı olduğundan da $SO(4)$'e gider. Her $x$ için $px\bar q = x$ ise $x = 1$, $p = q$ verir ve o zaman $p$ bütün kuaterniyonlarla değişmelidir. Demek ki $p$ gerçektir ve çekirdek $\{(1, 1), (-1, -1)\}$'dir. Her iki boyut da $6$'dır.

*Madde 3.* Matrisler şunlardır:
$$ X = \begin{pmatrix} t & u \\ \bar u & -t \end{pmatrix} , \quad t \in \mathbb{R}, \; u \in \mathbb{H} , \qquad X^2 = (t^2 + |u|^2)I . $$ {#eq:lcor-spin5}
Bunlar, $|X|^2 = t^2 + |u|^2$ normuyla, boyutu $5$ olan bir $V$ gerçek uzayı oluşturur. $A \in Sp(2)$ olsun, yani $A^* = A^{-1}$ olsun, ayrıca $X' = AXA^*$ olsun. O zaman $(X')^* = X'$'dür, dolayısıyla köşegen elemanları gerçektir. $a$ ve $b$ kuaterniyonları için $ab$ ve $ba$'nın gerçek kısımları eşittir, dolayısıyla kuaterniyonik matrisler için $\operatorname{Re} \operatorname{tr}(MN) = \operatorname{Re} \operatorname{tr}(NM)$'dir. Buradan $\operatorname{tr} X' = \operatorname{Re} \operatorname{tr}(AXA^{-1}) = \operatorname{Re} \operatorname{tr} X = 0$ ve $X' \in V$ çıkar. $(X')^2 = AX^2A^{-1} = |X|^2I$'dan $|X'| = |X|$ elde ederiz. Demek ki bağlantılı olan $Sp(2)$, $SO(5)$'in içine gider.

$A$ çekirdekte olsun. O zaman her $X \in V$ için $AX = XA$'dır. $t = 1$ ve $u = 0$ için bu, $A$'yı, elemanları $a$ ve $b$ olan bir köşegen matris yapar. $t = 0$ için, her $u$ için $au = ub$ olduğunu söyler. $u = 1$ ile $a = b$ elde ederiz, dolayısıyla $a$ bütün kuaterniyonlarla değişmelidir ve gerçektir. $|a| = 1$ olduğundan çekirdek $\{I, -I\}$'dır. Her iki boyut da $10$'dur (@prop:gliea-classical-dimensions) ve $Sp(2)$, @thm:gsub-pi1-classical gereğince basit bağlantılıdır.

*Madde 4.* $E$, çarpık simetrik karmaşık $4 \times 4$ $S$ matrislerinin, boyutu $6$ olan karmaşık uzayı olsun. Koordinatları $i < j$ olmak üzere $s_{ij}$'dir. $S \in E$ için $S' \in E$ şu matris olsun:
$$ s'_{12} = s_{34} , \; s'_{13} = -s_{24} , \; s'_{14} = s_{23} , \; s'_{23} = s_{14} , \; s'_{24} = -s_{13} , \; s'_{34} = s_{12} . $$ {#eq:lcor-dual}
$\operatorname{Pf}(S) = s_{12}s_{34} - s_{13}s_{24} + s_{14}s_{23}$, $S$'nin Pfaffian'ı olsun. Doğrudan bir çarpma $SS' = -\operatorname{Pf}(S)I$ verir ve $\det S = \operatorname{Pf}(S)^2$'dir. $A \in SU(4)$ için şunu iddia ediyoruz:
$$ (ASA^T)' = \bar A S' A^* . $$ {#eq:lcor-dual-rule}
Önce $\det S \ne 0$ olsun. O zaman $\operatorname{Pf}(ASA^T)^2 = \det(ASA^T) = \det S = \operatorname{Pf}(S)^2$'dir. Demek ki sürekli $A \mapsto \operatorname{Pf}(ASA^T)$ fonksiyonu, bağlantılı $SU(4)$ grubu üzerinde en çok iki değer alır. Bu fonksiyon sabittir ve değeri $I$'daki değerdir, yani $\operatorname{Pf}(S)$'dir. Şimdi $S' = -\operatorname{Pf}(S)S^{-1}$'dir ve
$$ (ASA^T)' = -\operatorname{Pf}(S)(ASA^T)^{-1} = (A^T)^{-1}S'A^{-1} = \bar AS'A^* . $$
@eq:lcor-dual-rule eşitliğinin iki tarafı da $S$'ye göre doğrusaldır ve $\det S \ne 0$ olan matrisler $E$ içinde yoğundur. Demek ki kural her $S$ için geçerlidir.

$V = \{ S \in E : S' = \bar S \}$ olsun. $S \in V$ için kural $(ASA^T)' = \bar A\bar SA^* = \overline{ASA^T}$ verir, dolayısıyla $SU(4)$, $V$'yi kendisine gönderir. $V$'nin bir elemanını üç karmaşık sayı, yani $s_{12}, s_{13}, s_{14}$ belirler, çünkü $s_{34} = \bar s_{12}$, $s_{24} = -\bar s_{13}$ ve $s_{23} = \bar s_{14}$'tür. Demek ki $V$, boyutu $6$ olan bir gerçek uzaydır. Üniter bir $A$ matrisi için $\operatorname{tr}(SS^*)$ sayısı $S \mapsto ASA^T$ altında değişmez. $V$ üzerinde bu sayı $4(|s_{12}|^2 + |s_{13}|^2 + |s_{14}|^2)$'dir. Demek ki $SU(4)$, $SO(6)$'nın içine gider.

$A$ çekirdekte olsun. O zaman $S \in V$ için, dolayısıyla her $S \in V + iV = E$ için $ASA^T = S$'dir. $u$ ve $v$ bağımsız ise, $S = uv^T - vu^T$ için $S$'nin sütunları $u$ ve $v$ vektörlerinin düzlemini gerer. $ASA^T = (Au)(Av)^T - (Av)(Au)^T$'nin sütunları $Au$ ve $Av$'nin düzlemini gerer. Demek ki $A$, $\mathbb{C}^4$'ün her düzlemini kendisine gönderir. Her doğru iki düzlemin kesişimidir, dolayısıyla $A$ her doğruyu kendisine gönderir ve $A = cI$'dır. $c^2S = S$'den $c = \pm 1$ elde ederiz. Her iki boyut da $15$'tir ve $SU(4)$, @thm:gsub-pi1-classical gereğince basit bağlantılıdır.

*Madde 5.* $X^* = X$ olan karmaşık bir matrisi şöyle yazın:
$$ X = \begin{pmatrix} x_0 + x_3 & x_1 - ix_2 \\ x_1 + ix_2 & x_0 - x_3 \end{pmatrix} , \qquad \det X = x_0^2 - x_1^2 - x_2^2 - x_3^2 . $$ {#eq:lcor-hermitian}
$\det A = 1$ için $(AXA^*)^* = AXA^*$ ve $\det(AXA^*) = \det X$'tir. $SL(2, \mathbb{C})$ grubu bağlantılıdır, dolayısıyla $SO(1, 3)_0$'ın içine gider. $A$ çekirdekte ise $X = I$, $AA^* = I$ verir, dolayısıyla $X^* = X$ olan her $X$ için $AX = XA$'dır. Her karmaşık $2 \times 2$ matris, böyle $X_1$ ve $X_2$ ile $X_1 + iX_2$'dir. Demek ki $c^2 = 1$ olmak üzere $A = cI$'dır. Her iki gerçek boyut da $6$'dır. $SL(2, \mathbb{C})$ grubu, @ex:lcor-integrate örneğindeki gibi basit bağlantılıdır.

*Madde 6.* @eq:lcor-hermitian içinde $x_2 = 0$ ve gerçek $A$ alın. O zaman determinant, bir artı işareti ve iki eksi işareti olan bir formdur. Çekirdek $\{I, -I\}$'dır: $AA^T = I$ ise ve $A$ bütün gerçek simetrik matrislerle değişmeli ise $\operatorname{diag}(1, -1)$ ile değişmelidir, dolayısıyla köşegendir; ayrıca $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ ile değişmelidir, dolayısıyla $cI$'dır. Her iki boyut da $3$'tür. @cor:gsub-components gereğince $SL(2, \mathbb{R})$'nin temel grubu $\mathbb{Z}$'dir, dolayısıyla bu örtü evrensel örtü değildir.
:::

Teorem şu Lie cebiri izomorfizmalarını verir:
$$ \mathfrak{so}(4) \cong \mathfrak{su}(2) \oplus \mathfrak{su}(2) , \quad \mathfrak{so}(5) \cong \mathfrak{sp}(2) , \quad \mathfrak{so}(6) \cong \mathfrak{su}(4) , \quad \mathfrak{so}(1, 3) \cong \mathfrak{sl}(2, \mathbb{C}) . $$ {#eq:lcor-low-algebras}
Sonuncusunda $\mathfrak{sl}(2, \mathbb{C})$, boyutu $6$ olan bir gerçek Lie cebiridir. Demek ki Bölüm 1'in haber verdiği gibi, simetrik bir formu koruyan matrislerin serisi ile kuaterniyonik matrislerin serisi $10$ boyutunda buluşur.

## Lorentz grubu

5\. maddede $x_0^2 = x_1^2 + x_2^2 + x_3^2$ ışık konisinin noktaları, determinantı $0$ olan matrislerdir. @fig:lcor-lorentz bir boost dönüşümünü, yani $SO(1, 3)_0$'ın yalnızca $x_0$'ı ve bir koordinatı daha değiştiren bir elemanını gösterir.

::: figure fig:lcor-lorentz {fig=g12-lcor-lorentz width=1.0}
(a) $x_2 = 0$ için, $x_1, x_3$ (yatay) ve $x_0$ (yukarı) koordinatlarında ışık konisi. Noktaları $\det X = 0$ olan matrislerdir. Koninin yukarısındaki noktalar için $\det X > 0$'dır. (b) $x_3$ ve $x_0$ düzleminde rapiditesi $1$ olan boost dönüşümü. Bir ışık doğrusunu $e$ katına, ötekini $1/e$ katına uzatır ve $(0, 1)$ noktası $x_0^2 - x_3^2 = 1$ hiperbolü boyunca hareket eder.
:::

::: example ex:lcor-boost (Rapiditesi $1$ olan boost dönüşümü)
$A = \operatorname{diag}(e^{1/2}, e^{-1/2}) \approx \operatorname{diag}(1.6487, 0.6065)$ olsun. O zaman
$$ AXA^* = \begin{pmatrix} e(x_0 + x_3) & x_1 - ix_2 \\ x_1 + ix_2 & e^{-1}(x_0 - x_3) \end{pmatrix} . $$
Demek ki $x_1$ ve $x_2$ değişmez. Köşegen elemanlarının toplamının yarısı ve farkının yarısı şunlardır:
$$ x_0' = \cosh(1) \, x_0 + \sinh(1) \, x_3 , \qquad x_3' = \sinh(1) \, x_0 + \cosh(1) \, x_3 , $$
burada $\cosh 1 \approx 1.5431$ ve $\sinh 1 \approx 1.1752$'dir. Bu, $x_3$ ekseni boyunca rapiditesi $1$ olan boost dönüşümüdür. $-A$ matrisi aynı boost dönüşümünü verir.
:::

::: pitfall pit:lcor-half (Yarım açılar)
$SU(2)$ ya da $SL(2, \mathbb{C})$ içindeki sayı, açının yarısı ya da rapiditenin yarısıdır. Rapiditesi $1$ olan bir boost dönüşümü $e$'den değil, $e^{1/2}$'den gelir. Bu çarpanı unutursanız elde edilen boost dönüşümü doğru olanın karesidir.
:::

::: check chk:lcor-spin
1. Kuaterniyonların $x \mapsto ix\bar i$ dönüşümünün üzerindeki iki $SU(2) \times SU(2)$ elemanını da bulun. Bu dönüşüm $1$, $i$, $j$ ve $k$'ye ne yapar?
2. $SO(4)$'ten $SU(2) \times SO(3)$'e bir izomorfizma var mıdır?
3. Hangi $A \in SL(2, \mathbb{C})$, $x_3$ ekseni boyunca rapiditesi $2$ olan boost dönüşümünü verir?
:::
