---
title: Öz-eşlenik operatörler
source: content/A2-advanced-linear-algebra/08-complex-inner-products/06-cip-self-adjoint.md
source_hash: "6e897beb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $z$ karmaşık sayısı, $\overline{z} = z$ olduğunda gerçektir. Operatörlerde eşlenik operatör karmaşık eşleniğin rolünü oynar. Bu yüzden $T^* = T$ olan operatörlerin gerçek sayılar gibi davranması beklenir. Gerçekten de öyle davranırlar: özdeğerleri gerçektir ve her operatör, böyle operatörlerden oluşan bir “gerçek kısma” ve bir “sanal kısma” ayrılır. A1, gerçek durumu [[symmetric-matrix|simetrik matrisler]] için ispatladı (@thm:symmetric-real-eigenvalues).

## Tanım

::: definition def:cip-self-adjoint (Öz-eşlenik operatör)
Sonlu boyutlu karmaşık bir iç çarpım uzayında bir $T$ operatörü için $T^* = T$, yani her $u$ ve $v$ için $\langle Tu, v \rangle = \langle u, Tv \rangle$ ise $T$'ye **öz-eşlenik** (self-adjoint) operatör denir. $A^* = A$ olan bir karmaşık kare matrise **Hermitsel matris** (Hermitian matrix) denir.
:::

::: lean def:cip-self-adjoint
:::

@sec:cip-adjoint gereğince, bir operatör ancak ve ancak bir ortonormal tabandaki matrisi Hermitsel ise öz-eşleniktir. Hermitsel bir matrisin köşegeni gerçektir ve $a_{jk} = \overline{a_{kj}}$ olur. @ex:cip-derivative içindeki $-iD$ dönüşümü öz-eşleniktir.

::: example ex:cip-hermitian-2 (2. mertebeden Hermitsel bir matris)
$A = \begin{pmatrix} 2 & 1 - i \\ 1 + i & 3 \end{pmatrix}$ olsun. Karakteristik polinom şudur:
$$ (2 - \lambda)(3 - \lambda) - (1 - i)(1 + i) = \lambda^2 - 5\lambda + 6 - 2 = (\lambda - 1)(\lambda - 4) , $$
yani özdeğerler 1 ve 4'tür ve ikisi de gerçektir. $u = (i - 1, 1)$ ve $v = (1 - i, 2)$ özvektörleri ortogonaldir:
$$ \langle u, v \rangle = \overline{(i - 1)}\,(1 - i) + \overline{1} \cdot 2 = (-1 - i)(1 - i) + 2 = -2 + 2 = 0 . $$
:::

## Gerçek özdeğerler

Sonraki teoremin 2. maddesi yalnızca $\mathbb{C}$ üzerinde geçerlidir.

::: theorem thm:cip-self-adjoint-real (Öz-eşlenik operatörler gerçektir)
$V$ sonlu boyutlu karmaşık bir iç çarpım uzayı ve $T$, $V$ üzerinde bir operatör olsun.

1. $T$ öz-eşlenik ise her $v$ için $\langle v, Tv \rangle$ gerçektir, $T$'nin her özdeğeri gerçektir ve $T$'nin farklı özdeğerlere ait özvektörleri ortogonaldir.
2. Her $v$ için $\langle v, Tv \rangle$ gerçek ise $T$ öz-eşleniktir.
:::

::: proof
Birinci madde. Her $v$ için $\overline{\langle v, Tv \rangle} = \langle Tv, v \rangle = \langle v, Tv \rangle$ olur, yani $\langle v, Tv \rangle$ gerçektir. $v \neq 0$ olmak üzere $Tv = \lambda v$ ise $\langle v, Tv \rangle = \lambda\lVert v \rVert^2$ olur. Bu sayı ve $\lVert v \rVert^2 > 0$ gerçek olduğundan $\lambda$ gerçektir. $\lambda \neq \mu$ olmak üzere $Tu = \lambda u$ ve $Tv = \mu v$ olsun; ikisi de gerçektir. O zaman şu eşitlik geçerlidir:
$$ \lambda\langle u, v \rangle = \overline{\lambda}\langle u, v \rangle = \langle Tu, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle , $$
dolayısıyla $(\lambda - \mu)\langle u, v \rangle = 0$ ve $\langle u, v \rangle = 0$ bulunur.

İkinci madde. Her $S$ operatörü ve her $u$, $w$ için operatörlere ait kutuplama özdeşliği geçerlidir:
$$ \langle u, Sw \rangle = \frac14\sum_{k=0}^{3} i^k\,\langle x_k, Sx_k \rangle, \qquad x_k = i^ku + w . $$ {#eq:cip-operator-polarization}
İspat, @prop:cip-polarization önermesinin ispatıyla aynıdır: açın, $i^k$ ile çarpın ve toplayın. Şimdi @eq:cip-operator-polarization bağıntısını $S = T$ ve $S = T^*$ için uygulayın. Her $x$ için $\langle x, T^*x \rangle = \langle Tx, x \rangle = \overline{\langle x, Tx \rangle} = \langle x, Tx \rangle$ olur, çünkü $\langle x, Tx \rangle$ gerçektir. Böylece iki sağ taraf eşittir ve her $u$, $w$ için $\langle u, T^*w \rangle = \langle u, Tw \rangle$ olur. Demek ki $T^* = T$.
:::

::: lean thm:cip-self-adjoint-real
:::

Aynı yolla, her $v$ için $\langle v, Tv \rangle = 0$ ise $T = 0$ bulunur. $\mathbb{R}$ üzerinde bu iki olgu da bozulur: $\mathbb{R}^2$ içindeki çeyrek tur dönme $R$ için her $v$ vektöründe $\langle v, Rv \rangle = 0$ olur.

Kuantum mekaniğinde ölçülebilir bir nicelik, öz-eşlenik bir $T$ operatörüdür ve $v$ durumunda çok sayıda ölçümün ortalaması $\langle v, Tv \rangle$ olur. 1. madde, ölçülen bir sayının olması gerektiği gibi bu sayının da gerçek olduğunu söyler [@vonneumann1932].

::: check chk:cip-self-adjoint
Bu matrislerden hangileri Hermitseldir? $\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$, $\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$, $\begin{pmatrix} i & 0 \\ 0 & 1 \end{pmatrix}$.
:::

Bölüm 9, Hermitsel bir matrisin gerçek bir köşegen matrise üniter denk olduğunu gösterir. Bu, A1'deki @thm:spectral-real teoreminin karmaşık biçimidir.

## Çarpık eşlenik operatörler

$T^* = -T$ olan bir operatöre [çarpık eşlenik]{.idx} operatör, $A^* = -A$ olan bir matrise [çarpık Hermitsel]{.idx} matris denir. $T$ ancak ve ancak $iT$ öz-eşlenik ise çarpık eşleniktir. Bu yüzden özdeğerleri sanal eksen üzerindedir. @ex:cip-derivative içindeki $D$ türevi çarpık eşleniktir ve özdeğerleri $ik$'dır.

## Kartezyen ayrışım

Her karmaşık sayı $z = x + iy$ biçimindedir. Burada $x = (z + \overline{z})/2$ ve $y = (z - \overline{z})/(2i)$ gerçektir. Aynı formüller operatörler için de çalışır. $T$ herhangi bir operatör olsun ve şunları tanımlayın:
$$ A = \frac{T + T^*}{2}, \qquad B = \frac{T - T^*}{2i} . $$ {#eq:cip-cartesian}
O zaman $T = A + iB$ olur ve iki parça da öz-eşleniktir. Ayrışım tektir, çünkü $T = A + iB$ ise $T^* = A - iB$ olur. Buna $T$'nin [Kartezyen ayrışım]{.idx}ı denir. Aynı biçimde, üniter operatörler birim çemberin rolünü oynar.

@fig:cip-hermitian-spectrum içindeki resmin gösterdiği gibi, $T$'nin özdeğerleri, $A$ ve $iB$'nin özdeğerlerinin toplamı değildir.

::: figure fig:cip-hermitian-spectrum {fig=a2-cip-hermitian-spectrum width=0.95}
Mertebesi 6 olan rastgele bir karmaşık $T$ matrisinin ve onun iki parçasının özdeğerleri. Solda: Hermitsel kısım $A$'nın altı özdeğeri (renkli noktalar) gerçek eksen üzerindedir ve çarpık Hermitsel kısım $iB$'nin altı özdeğeri (halkalar) sanal eksen üzerindedir. Sağda: $T = A + iB$'nin özdeğerleri iki eksenin de dışındadır.
:::

## Sayısal değer kümesi

Yine de iki parçanın denetlediği bir küme vardır. $T$'nin [sayısal değer kümesi]{.idx}, birim $v$ vektörleri için $\langle v, Tv \rangle$ sayılarının oluşturduğu $W(T)$ kümesidir. @thm:cip-self-adjoint-real gereğince $\langle v, Av \rangle$ ve $\langle v, Bv \rangle$ gerçek olduğundan şunlar bulunur:
$$ \operatorname{Re}\langle v, Tv \rangle = \langle v, Av \rangle, \qquad \operatorname{Im}\langle v, Tv \rangle = \langle v, Bv \rangle . $$
Birim vektörlerde $\langle v, Av \rangle$, A1'deki [[rayleigh-quotient|Rayleigh bölümüdür]] ve değerleri $A$'nın uç özdeğerleri $a_1 \le a_2$ arasındadır. Böylece $W(T)$, $A$ ve $B$'den oluşan $[a_1, a_2] \times [b_1, b_2]$ kutusunun içinde kalır. Ayrıca $T$'nin her özdeğerini de içerir.

::: example ex:cip-cartesian (Bir matris ve iki parçası)
$T = \begin{pmatrix} 1 + i & 2 \\ 0 & 2 - i \end{pmatrix}$ olsun. Özdeğerleri $1 + i$ ve $2 - i$'dir. O zaman şunlar bulunur:
$$ A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & -i \\ i & -1 \end{pmatrix} . $$
$A$'nın özdeğerleri $(3 \mp \sqrt5)/2$, $B$'nin özdeğerleri $\mp\sqrt2$'dir. @fig:cip-cartesian içindeki resim $W(T)$'yi çizer: odakları $T$'nin özdeğerleri olan ve kutunun dört kenarına da değen dolu bir elips.
:::

::: figure fig:cip-cartesian {fig=a2-cip-cartesian width=0.8}
@ex:cip-cartesian içindeki $T$ matrisinin sayısal değer kümesi $W(T)$ (renkli). Odakları $T$'nin $\lambda_1 = 1 + i$ ve $\lambda_2 = 2 - i$ özdeğerleri olan bir elipstir. Kesikli kutunun sol ve sağ kenarları $A$'nın $a_1$, $a_2$ özdeğerleri, alt ve üst kenarları $B$'nin $b_1$, $b_2$ özdeğerleridir.
:::

Toeplitz [@toeplitz1918] ve Hausdorff [@hausdorff1919], her operatörün sayısal değer kümesinin dışbükey olduğunu ispatladı. @exr:cip-numerical-range alıştırması sizi adım adım bu ispata götürür.
