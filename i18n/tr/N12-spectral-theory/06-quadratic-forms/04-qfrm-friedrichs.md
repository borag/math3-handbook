---
title: "Friedrichs genişlemesi"
source: content/N12-spectral-theory/06-quadratic-forms/04-qfrm-friedrichs.md
source_hash: "ff993e0e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Simetrik bir $S \ge m$ operatörü, $D(S)$ üzerinde $q_S$ formunu verir. Temsil teoremi, onun kapanışını, eksiklik indekslerini saymadan, $S$'nin öz-eşlenik bir genişlemesine dönüştürür.

::: theorem thm:qfrm-friedrichs (Friedrichs genişlemesi)
$S$, $S \ge m$ olan yoğun tanımlı simetrik bir operatör olsun. O zaman:

1. $q_S$ formu kapatılabilirdir. $\bar q_S$ bu formun kapanışı, $A_F$ ise $\bar q_S$'nin operatörü olsun.
2. $A_F$, $S$'nin öz-eşlenik bir genişlemesidir ve $\inf \sigma(A_F) = \inf \{ \langle u, S u \rangle : u \in D(S), \ \lVert u \rVert = 1 \}$'dir.
3. $A_F$, $S^*$'ın $D(S^*) \cap Q(\bar q_S)$'ye kısıtlamasıdır.
4. $A_F$, $S$'nin, tanım kümesi $Q(\bar q_S)$ içinde olan biricik öz-eşlenik genişlemesidir.
:::

$A_F$ operatörüne $S$'nin **Friedrichs genişlemesi** (Friedrichs extension) denir.

::: proof
Temsil teoremindeki gibi $m = 1$ olduğunu, dolayısıyla $\lVert u \rVert_q^2 = q_S(u)$ olduğunu varsayabiliriz.

*Madde 1.* @eq:qfrm-closable koşulunu test ediyoruz. $u_n \in D(S)$, $\lVert u_n \rVert \to 0$ ve $q_S(u_n - u_k) \to 0$ olsun. Dizi form normunda Cauchy'dir, dolayısıyla $q_S(u_n) \le C$'dir. $S$ simetrik olduğundan şu geçerlidir:
$$ q_S(u_n) = q_S(u_n, u_n - u_k) + \langle S u_n, u_k \rangle . $$
$\varepsilon > 0$ verildiğinde, $n, k \ge N$ için $q_S(u_n - u_k) \le \varepsilon^2$ olan bir $N$ seçin. Pozitif $q_S$ formu için Cauchy-Schwarz eşitsizliği gereğince birinci terim en çok $C^{1/2} \varepsilon$'dur. Bir $n \ge N$'yi sabit tutalım; $k \to \infty$ iken ikinci terim $0$'a yakınsar. Demek ki $n \ge N$ için $q_S(u_n) \le C^{1/2} \varepsilon$'dur ve $q_S(u_n) \to 0$'dır.

*Madde 2.* $v \in D(S)$ olsun. $\bar q_S(u, v) = \langle u, S v \rangle$ özdeşliği $u \in D(S)$ için, form normundaki süreklilik gereğince de bütün $u \in Q(\bar q_S)$ için geçerlidir. @thm:qfrm-representation teoreminin 4. maddesi gereğince $v \in D(A_F)$ ve $A_F v = S v$'dir. $D(S)$ formun bir öz tanım kümesi olduğundan alt sınır, @thm:qfrm-representation teoreminin 1. maddesinden çıkar.

*Madde 3.* $v \in D(A_F)$ ve $u \in D(S)$ olsun. 2. madde gereğince $\langle S u, v \rangle = \overline{\bar q_S(v, u)} = \bar q_S(u, v) = \langle u, A_F v \rangle$'dir, dolayısıyla $v \in D(S^*)$ ve $S^* v = A_F v$'dir. Tersine $v \in D(S^*) \cap Q(\bar q_S)$ olsun. $u \in D(S)$ için $\bar q_S(u, v) = \overline{\bar q_S(v, u)} = \overline{\langle v, S u \rangle} = \langle u, S^* v \rangle$'dir ve süreklilik gereğince bu, bütün $u \in Q(\bar q_S)$ için geçerlidir. @thm:qfrm-representation teoreminin 4. maddesi $v \in D(A_F)$ verir.

*Madde 4.* $B$, $S$'nin $D(B) \subset Q(\bar q_S)$ olan öz-eşlenik bir genişlemesi ise $B = B^* \subset S^*$'dır, dolayısıyla 3. madde gereğince $B \subset A_F$ ve @prop:sadj-maximal gereğince $B = A_F$'dir.
:::

$D(S) \subset D(B)$ olduğundan, $S$'nin her öz-eşlenik $B$ genişlemesi için @eq:qfrm-bottom gereğince $\inf \sigma(B) \le \inf \sigma(A_F)$'dir. Demek ki Friedrichs genişlemesinin alt sınırı hepsinin en büyüğüdür (@fig:qfrm-friedrichs).

::: example ex:qfrm-friedrichs-interval (Bir aralık üzerinde Friedrichs genişlemesi)
$L^2(0, 1)$'de $C_c^\infty(0, 1)$ üzerinde $S = -\frac{d^2}{dx^2}$ olsun. Kısmi integrasyon $q_S(u) = \int_0^1 |u'|^2 \, dx$ verir, dolayısıyla $S \ge 0$'dır ve $m = 0$ ile form normu $H^1(0, 1)$'in normudur. @exr:ubd-closure-cc gereğince $C_c^\infty(0, 1)$'in bu normdaki kapanışı $H_0^1(0, 1)$'dir, yani $u(0) = u(1) = 0$ olan $u \in H^1(0, 1)$'lerin kümesidir. Demek ki şunlar geçerlidir:
$$ Q(\bar q_S) = H_0^1(0, 1) , \qquad \bar q_S(u) = \int_0^1 |u'|^2 \, dx . $$
@sec:sadj-extensions gereğince $S^*$, $H^2(0, 1)$ üzerinde $-\frac{d^2}{dx^2}$'dir. Teoremin 3. maddesi $D(A_F) = H^2(0, 1) \cap H_0^1(0, 1)$ verir, dolayısıyla $A_F$, @ex:sadj-dirichlet örneğinin $A_D$ Dirichlet operatörüdür ve $\inf \sigma(A_D) = \pi^2$, $S$'nin alt sınırıdır. @sec:sadj-extensions kısmının Neumann operatörü, $1 \notin H_0^1(0, 1)$ özfonksiyonu ve $0$ alt sınırı olan başka bir genişlemedir.
:::

::: figure fig:qfrm-friedrichs {fig=n12-qfrm-friedrichs width=0.95}
$C_c^\infty(0, 1)$ üzerindeki $S = -\frac{d^2}{dx^2}$'nin beş öz-eşlenik genişlemesinin ilk özdeğerleri, her biri bir satırda. $S$'nin $\pi^2$ alt sınırını (kesikli) yalnızca Dirichlet operatörü korur. @sec:qfrm-extensions kısmının Krein genişlemesinde $0$ iki kez bulunur.
:::

::: check chk:qfrm-friedrichs
1. $S \ge m$'nin öz-eşlenik bir $\bar S$ kapanışı olsun. $A_F = \bar S$ olduğunu gösterin.
2. $h > 0$ ile @sec:sadj-extensions kısmının Robin operatörünün, @ex:qfrm-friedrichs-interval örneğindeki $S$'nin Friedrichs genişlemesi olmadığını, özdeğerlerini hesaplamadan gösterin.
:::
