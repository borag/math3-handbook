---
title: Üç tür hareket
source: content/G2-classical-geometry/10-hyperboloid/04-hyb-classification.md
source_hash: "2d24e1d1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kürenin bir dönmesi bir ekseni sabit tutar. $\mathrm{O}^+(2,1)$'in $\det A = 1$ olan bir $A$ matrisi de bir vektörü sabit tutar. Üç tür vektör olduğu için üç tür hareket vardır. Bu kısımda bunları ayırır ve türü izin belirlediğini gösteririz. Yansımalar gibi $\det A = -1$ olan matrisler yönü ters çevirir; bunları bir kenara bırakırız.

::: lemma lem:hyb-fixed-vector (Sabit bir vektör) {lean="none: this library has not stated it yet"}
$A$, $\mathrm{O}^+(2,1)$ içinde olsun ve $\det A = 1$ olsun. O zaman bir $m \ne 0$ için $A m = m$ olur. $A \ne I$ ise $A$'nın sabit tuttuğu vektörler $0$'dan geçen bir doğru oluşturur.
:::

::: proof
$A^{-1} = J A^{\mathsf{T}} J$ olduğundan ve matrisler $3 \times 3$ olduğundan,
$$\det(I - A) = \det A \, \det(A^{-1} - I) = \det(A^{\mathsf{T}} - I) = -\det(I - A).$$
Demek ki $\det(I - A) = 0$ olur. Şimdi sabit vektörlerin bir $W$ düzlemi oluşturduğunu varsayalım; $m$, $W^{\perp}$'yi geren bir vektör, $v$ de $W$'nin dışında bir vektör olsun. $W$ içindeki $w$ için $\langle A v - v, w \rangle = \langle A v, A w \rangle - \langle v, w \rangle = 0$ olur, dolayısıyla $A v = v + c m$ olur. $m$, $W$'nin dışındaysa $v = m$ alın: o zaman $A m = (1 + c) m$ olur ve $\det A = 1$ koşulu $c = 0$ verir. $m$, $W$ içindeyse $m$ ışık benzeridir, $\langle v, m \rangle \ne 0$ olur ve $\langle A v, A v \rangle = \langle v, v \rangle$ eşitliği $2 c \langle v, m \rangle = 0$ verir. Her iki durumda da $c = 0$ ve $A = I$ olur.
:::

::: definition def:hyb-elliptic (Eliptik izometri)
$A \ne I$, $\mathrm{O}^+(2,1)$ içinde olsun ve $\det A = 1$ olsun. $A$'nın sabit tuttuğu vektörler zaman benzeri ise $A$ izometrisine bir **eliptik izometri** (elliptic isometry) denir.
:::

::: lean def:hyb-elliptic
:::

::: definition def:hyb-parabolic (Parabolik izometri)
@def:hyb-elliptic tanımındaki gibi bir $A$ izometrisinin sabit tuttuğu vektörler ışık benzeri ise $A$'ya bir **parabolik izometri** (parabolic isometry) denir.
:::

::: lean def:hyb-parabolic
:::

::: definition def:hyb-translation (Hiperbolik öteleme)
@def:hyb-elliptic tanımındaki gibi bir $A$ izometrisinin sabit tuttuğu vektörler uzay benzeri ise $A$'ya bir **hiperbolik öteleme** (hyperbolic translation) denir.
:::

::: lean def:hyb-translation
:::

Bir eliptik izometri $\mathbf{H}^2$'nin bir noktasını sabit tutar, öteki iki tür hiçbir noktayı sabit tutmaz. $m$'yi sabit tutan bir öteleme, ekseni olan $L_m$ doğrusunu kendi üzerine götürür. Model matrisler şunlardır: $e_3$'ü sabit tutan $R_\theta$, $e_2$'yi sabit tutan ve ekseni olan $x_2 = 0$ doğrusunu $t$ kadar kaydıran $B_t$ ve
$$P_s = \begin{pmatrix} 1 - s^2/2 & -s & -s^2/2 \\ s & 1 & s \\ s^2/2 & s & 1 + s^2/2 \end{pmatrix}.$$
Doğrudan bir kontrol, $P_s$'nin $\mathrm{O}^+(2,1)$ içinde olduğunu, $P_s P_t = P_{s + t}$ olduğunu ve $P_s$'nin ışık benzeri $(-1, 0, 1)$ vektörünü sabit tuttuğunu gösterir.

::: theorem thm:hyb-classification (İze göre sınıflandırma) {lean="none: the proof is long and is left to a later pass"}
$A \ne I$, $\mathrm{O}^+(2,1)$ içinde olsun ve $\det A = 1$ olsun.

1. $A$ ancak ve ancak $\operatorname{tr} A < 3$ ise eliptiktir. O zaman $A$, $(0, 2\pi)$ aralığındaki bir $\theta$ için $\mathrm{O}^+(2,1)$ içinde $R_\theta$'nın eşleniğidir ve $\operatorname{tr} A = 1 + 2 \cos \theta$ olur.
2. $A$ ancak ve ancak $\operatorname{tr} A = 3$ ise paraboliktir. O zaman $A$, bir $s \ne 0$ için $P_s$'nin eşleniğidir.
3. $A$ ancak ve ancak $\operatorname{tr} A > 3$ ise bir ötelemedir. O zaman $A$, bir $t > 0$ için $B_t$'nin eşleniğidir ve $\operatorname{tr} A = 1 + 2 \cosh t$ olur.
:::

::: proof
Eşleme izi korur ve $1 + 2 \cos \theta$, $3$ ve $1 + 2 \cosh t$ izleri ayrık $[-1, 3)$, $\{3\}$ ve $(3, \infty)$ kümelerinde yer alır. @lem:hyb-fixed-vector gereğince her $A$'nın tek bir türü vardır. Bu yüzden eşleniklerle ilgili iddiaları ispatlamak yeterlidir. Eliptik olanı ispatlıyoruz; ötekiler @exr:hyb-classification-proof alıştırmasıdır. Sabit vektörü ölçekleyerek $\mathbf{H}^2$'nin bir $p$ noktası yapın ve $G e_3 = p$ olan bir $G$ alın (@lem:hyb-transitive). O zaman $G^{-1} A G$, $e_3$'ü sabit tutar, dolayısıyla $\det Q = 1$ olmak üzere $\operatorname{diag}(Q, 1)$ biçimindedir. Demek ki $Q$, bir $\theta \ne 0$ açısı kadar bir dönmedir.
:::

@fig:hyb-types içindeki resim, üç türün noktaları nasıl hareket ettirdiğini gösterir. $P_s$ ailesinin yörüngelerine horosikl denir, $B_t$'nin yörüngeleri ise eksene sabit uzaklıktaki eğrilerdir.

::: figure fig:hyb-types {fig=g2-hyb-types width=0.95}
$x \mapsto (x_1 / x_3, x_2 / x_3)$ merkezî izdüşümüyle birim diske çizilen yörüngeler. (a) $R_\theta$ dönmeleri: merkez etrafında çemberler. (b) $P_s$ dönüşümleri: horosikller, hepsi sınıra $(-1, 0, 1)$'in görüntüsünde teğettir. (c) $B_t$ ötelemeleri: eksen ve ona sabit uzaklıktaki eğriler, hepsi $(\pm 1, 0, 1)$'in görüntülerinde biter.
:::

::: check chk:hyb-classification
1. $t = \ln 2$ için $B_t$'nin izini bulun. Hangi türdendir?
2. Normalleri $e_1$ ve $e_2$ olan yansımaların çarpımını hesaplayın. Hangi türdendir ve hangi noktayı sabit tutar?
3. $P_1$'in izini ve onun sabit tuttuğu bir vektörü bulun.
:::
