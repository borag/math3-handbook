---
title: Gerçek normal operatörler
source: content/A2-advanced-linear-algebra/09-spectral/04-spec-real-normal.md
source_hash: "c18d7b0b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Gerçek bir iç çarpım uzayında bir matrisin eşleniği onun devriğidir ve gerçek bir $A$ matrisi, $A^{\mathsf T}A = AA^{\mathsf T}$ olduğunda normaldir. Simetrik, çarpık simetrik ve ortogonal matrisler normaldir. Gerçek bir normal matrisin, çeyrek dönüşte olduğu gibi, gerçek eksenin dışında özdeğerleri olabilir. O zaman hiçbir gerçek taban onu köşegen yapmaz ve en iyi gerçek biçim 2. mertebeden bloklar içerir.

## Gerçek normal biçim

$a + ib$ karmaşık sayısı $\mathbb{R}^2 = \mathbb{C}$ düzlemine çarpma ile etki eder. $1, i$ tabanında bu dönüşümün matrisi şudur:
$$ \begin{pmatrix} a & -b \\ b & a \end{pmatrix} = r\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}, \qquad a + ib = re^{i\theta} , $$ {#eq:spec-rotation-block}
Bu, $\theta$ kadar bir dönme ve ardından $r$ çarpanıyla bir uzatmadır. Özdeğerleri $a \pm ib$'dir. Bu bloklar gerçek normal operatörlerin yapı taşlarıdır.

::: corollary cor:spec-real-normal-form (Gerçek normal biçim) {lean="none: the proof needs the complexification of a real normal operator and its pairs of conjugate eigenvalues, and it is long"}
$T$, sonlu boyutlu gerçek bir $V$ iç çarpım uzayında normal bir operatör olsun. O zaman $V$'nin, $T$'nin matrisinin blok köşegen olduğu bir ortonormal tabanı vardır. Her blok ya 1. mertebeden gerçek bir özdeğerdir ya da $b > 0$ olan ve $a \pm ib$ sayılarının $T$'nin özdeğerleri olduğu bir @eq:spec-rotation-block bloğudur.
:::

::: proof
$\dim V$ üzerinden tümevarım kullanırız. $A$, $T$'nin bir ortonormal tabandaki matrisi olsun; yani $A$ gerçektir ve $A^{\mathsf T}A = AA^{\mathsf T}$ olur. Karmaşık bir matris olarak $A$ normaldir ve $A^* = A^{\mathsf T}$'dir.

Önce $A$'nın gerçek bir $\mu$ özdeğeri olduğunu varsayalım. Gerçek bir $u$ birim özvektörü vardır. @prop:spec-normal-eigen gereğince $A^{\mathsf T}u = \mu u$ da olur. $L = \operatorname{span}(u)$ olsun. $L^\perp$ içindeki her $w$ için $\langle u, Aw \rangle = \langle A^{\mathsf T}u, w \rangle = \mu\langle u, w \rangle = 0$ olur. Bu yüzden $L^\perp$, $A$ altında ve aynı biçimde $A^{\mathsf T}$ altında değişmezdir. Böylece $T$'nin $L^\perp$ üzerine kısıtlaması normaldir ve tümevarım varsayımı $L^\perp$ için doğru biçimde bir ortonormal taban verir. Bu tabana $u$'yu ekleyin.

Aksi halde $b > 0$ olmak üzere $\lambda = a + ib$, $A$'nın bir özdeğeri olsun. $A$ gerçek olduğundan $\overline{\lambda} = a - ib$ de bir özdeğerdir. $\overline{\lambda}$ için, $x$ ve $y$ gerçek olmak üzere $z = x + iy$ özvektörünü alın. O zaman $\overline{z} = x - iy$, $\lambda$ için bir özvektördür ve $\lambda \neq \overline{\lambda}$'dir. @prop:spec-normal-eigen gereğince $\langle \overline{z}, z \rangle = 0$ olur, yani
$$ \sum_j z_j^2 = \lVert x \rVert^2 - \lVert y \rVert^2 + 2i\,\langle x, y \rangle = 0 . $$
Böylece $x \perp y$ ve $\lVert x \rVert = \lVert y \rVert$ olur; $z$'yi, $x$ ve $y$ birim vektör olacak biçimde ölçekleyebiliriz. $Az = (a - ib)(x + iy)$ ifadesinin gerçek ve sanal kısımları $Ax = ax + by$ ve $Ay = -bx + ay$ verir. Demek ki $P = \operatorname{span}(x, y)$ düzlemi değişmezdir ve $x, y$ tabanında $A$'nın $P$ üzerindeki matrisi @eq:spec-rotation-block ifadesidir. @prop:spec-normal-eigen önermesinin 2. maddesi gereğince $A^{\mathsf T}z = \lambda z$ olur, bu yüzden $P$ aynı zamanda $A^{\mathsf T}$ altında da değişmezdir. İlk durumdaki gibi $P^\perp$, $A$ ve $A^{\mathsf T}$ altında değişmezdir. Tümevarım varsayımını $P^\perp$'ye uygulayın.
:::

@fig:spec-real-block içindeki resim, bir normal bloğu özdeğerleri aynı olan ama normal olmayan bir matrisle karşılaştırır.

::: figure fig:spec-real-block {fig=a2-spec-real-block width=0.95}
Birim çemberin sekiz noktası (siyah) ve $1 \pm i$ özdeğerlerine sahip iki gerçek matris altındaki görüntüleri (renkli). Solda: $N$ normal bloğu her noktayı 45 derece döndürür ve $\sqrt2$ katına uzatır, bu yüzden çember bir çembere gider. Sağda: $M$ normal değildir ve çember bir elipse gider.
:::

## Üç özel durum

Gerçek normal biçim, klasik gerçek matrisleri bloklarına göre sıralar.

- Simetrik bir matrisin özdeğerleri gerçektir, bu yüzden bütün blokları 1. mertebedendir. Bu, A1'deki spektral teoremdir.
- Çarpık simetrik bir matrisin özdeğerleri sanaldır. Blokları 0 ve $\begin{pmatrix} 0 & -b \\ b & 0 \end{pmatrix}$'dir.
- Ortogonal bir matrisin özdeğerlerinin modülü 1'dir. Blokları $1$, $-1$ ve $a = \cos\theta$, $b = \sin\theta$ olmak üzere $\theta$ açısı kadar dönmelerdir.

::: example ex:spec-cyclic ($\mathbb{R}^3$'te devirli bir kaydırma)
$C$, $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$ olarak etki etsin. $C$ ortogonaldir ve karakteristik polinomu $\lambda^3 - 1$'dir; kökleri $1$, $e^{2\pi i/3}$ ve $e^{-2\pi i/3}$'tür. $u = (1, 1, 1)/\sqrt3$ vektörü sabittir. $x_1 + x_2 + x_3 = 0$ düzlemi $u$'ya ortogonaldir, bu yüzden değişmezdir ve $C$ onu $2\pi/3$ kadar döndürür. $x$ ve $y$ bu düzlemde olmak üzere $u, x, y$ ortonormal tabanında $C$'nin matrisi şudur:
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1/2 & -\sqrt3/2 \\ 0 & \sqrt3/2 & -1/2 \end{pmatrix} . $$
Demek ki $C$, $u$'nun doğrusu etrafında 120 derecelik bir dönmedir.
:::

Determinantı 1 olan her ortogonal $3 \times 3$ matrisin 1 özdeğeri vardır, bu yüzden bir eksen etrafında bir dönmedir (@exr:spec-rotation-axis). Bu, Euler'in dönmeler teoremidir.

::: check chk:spec-real-normal
Gerçek bir normal $3 \times 3$ matrisin özdeğerleri $2$ ve $1 \pm i$'dir. Gerçek normal biçimini yazın. Matris simetrik mi, çarpık simetrik mi, ortogonal mi, yoksa bunların hiçbiri mi?
:::
