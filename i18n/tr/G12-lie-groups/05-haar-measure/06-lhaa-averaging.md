---
title: "Kompakt bir grup üzerinde ortalamalar"
source: content/G12-lie-groups/05-haar-measure/06-lhaa-averaging.md
source_hash: "d19c0875"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kompakt bir grubun toplam kütlesi $1$ olan bir Haar ölçüsü vardır ve bu ölçü iki yanlı değişmezdir. Demek ki bir fonksiyonun grup üzerindeki ortalamasını alabiliriz. Sonlu bir grup için bu, sonlu bir toplamın elemanların sayısına bölünmesidir.

$V$ sonlu boyutlu bir gerçek ya da karmaşık vektör uzayı, $\rho \colon G \to GL(V)$ de sürekli bir homomorfizma olsun. @thm:gexp-continuous-smooth gereğince pürüzsüzdür. Buna $G$'nin $V$ üzerinde bir temsili deriz. Bir $W$ alt uzayı, bütün $g \in G$ için $\rho(g)W \subseteq W$ ise değişmezdir. Değerleri $V$'de olan sürekli bir fonksiyonun integrali her koordinatta ayrı alınır. Karmaşık durumda bir iç çarpım Hermitseldir.

::: theorem thm:lhaa-averaging (Değişmez iç çarpım) {lean="none: the proof is long and is left to a later pass"}
$\rho$, kompakt bir $G$ Lie grubunun $V$ üzerinde bir temsili olsun. O zaman $V$ üzerinde şunu sağlayan bir [[inner-product|iç çarpım]] vardır:
$$ \langle \rho(g)v, \rho(g)w \rangle = \langle v, w \rangle \qquad \text{şunların hepsi için: } g \in G , \; v, w \in V . $$
:::

::: proof
$V$ üzerinde herhangi bir $(\ ,\ )$ iç çarpımı alın ve şunu koyun:
$$ \langle v, w \rangle = \int_G \big( \rho(x)v, \rho(x)w \big) \, dx . $$ {#eq:lhaa-average}
İntegrali alınan fonksiyon, kompakt $G$ kümesi üzerinde süreklidir. İntegral $(\ ,\ )$ ile aynı yerlerde doğrusaldır ve $v \ne 0$ için $\langle v, v \rangle$'nin integrali alınan fonksiyonu her yerde pozitiftir, dolayısıyla $\langle v, v \rangle > 0$'dır. $v, w$ yerine $\rho(g)v, \rho(g)w$ koyarsak $\rho(x)$ yerine $\rho(xg)$ gelir. $\mu_G$ sağ değişmez olduğundan integral aynı kalır.
:::

::: corollary cor:lhaa-complete-reducibility (Tam indirgenebilirlik) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
$\rho$, kompakt bir Lie grubunun $V$ üzerinde bir temsili olsun. Her $W$ değişmez alt uzayının değişmez bir tümleyeni vardır. Demek ki $V$, indirgenemez değişmez alt uzayların bir direkt toplamıdır; indirgenemez olmaları, $0$ olmamaları ve $0$ ile kendileri dışında hiçbir değişmez alt uzay içermemeleri demektir.
:::

::: proof
$W^\perp$, değişmez bir iç çarpıma göre dik tümleyen olsun. $w' \in W^\perp$ ve $w \in W$ ise $\langle \rho(g)w', w \rangle = \langle w', \rho(g^{-1})w \rangle = 0$'dır. Demek ki $W^\perp$ değişmezdir. İkinci iddia $\dim V$ üzerinde tümevarımla çıkar.
:::

Kompakt olmayan $\mathbb{R}$ grubu için bu yanlıştır. $t \mapsto \begin{pmatrix} 1 & t \\ 0 & 1 \end{pmatrix}$ temsilinde $\mathbb{R}\mathbf{e}_1$ doğrusu değişmezdir ve değişmez bir tümleyeni yoktur.

::: proposition prop:lhaa-orthogonal (Kompakt matris grupları) {lean="none: the proof needs the invariant scalar product, which this library has not stated yet"}
$K$, $GL(n, \mathbb{R})$'nin kompakt bir alt grubu olsun. O zaman $AKA^{-1} \subseteq O(n)$ olan bir $A \in GL(n, \mathbb{R})$ vardır. $GL(n, \mathbb{C})$'nin kompakt bir alt grubu, $U(n)$'nin bir alt grubuna eşleniktir.
:::

::: proof
$K$ kapalıdır, dolayısıyla bir Lie grubudur. $\mathbb{R}^n$ üzerindeki değişmez bir iç çarpım, $S$ simetrik ve pozitif tanımlı olmak üzere $\langle v, w \rangle = v^{\mathsf{T}}Sw$ biçimindedir. $A$ tersinir olmak üzere $S = A^{\mathsf{T}}A$ yazın. O zaman $|Av|^2 = \langle v, v \rangle$'dir, dolayısıyla $k \in K$ için $|AkA^{-1}v|^2 = \langle kA^{-1}v, kA^{-1}v \rangle = \langle A^{-1}v, A^{-1}v \rangle = |v|^2$ olur. Demek ki $AkA^{-1}$ ortogonaldir. Karmaşık durum $A^*$ ile aynıdır.
:::

@fig:lhaa-average, üç dönmeden oluşan bir grup için ortalamayı gösterir. Bir iç çarpımı $\langle v, v \rangle = 1$ birim elipsiyle çizeriz.

::: figure fig:lhaa-average {fig=g12-lhaa-average width=0.62}
$\frac14x_1y_1 + x_2y_2$ iç çarpımının birim elipsi ve $120^\circ$ ile $240^\circ$ açılı dönmeler altındaki görüntüleri. Üç iç çarpımın ortalaması $\frac58(x_1y_1 + x_2y_2)$'dir. Bunun birim eğrisi, yarıçapı $\sqrt{8/5} \approx 1.265$ olan çemberdir.
:::

Vektörlerin de ortalamasını alabiliriz. $v \in V$ için $Pv = \int_G \rho(x)v \, dx$ olsun. O zaman sol değişmezlik gereğince $\rho(g)Pv = Pv$'dir ve bütün $\rho(g)$'ler $v$'yi sabit tutuyorsa $Pv = v$'dir. Demek ki $P$, $V$'nin, $G$'nin sabit tuttuğu vektörlerin $V^G$ alt uzayı üzerine bir izdüşümüdür. Bir izdüşümün izi görüntüsünün boyutudur, dolayısıyla
$$ \int_G \operatorname{tr}\rho(x) \, dx = \dim V^G . $$ {#eq:lhaa-trace}

::: example ex:lhaa-trace (İzin karesinin ortalaması)
$SO(3)$, gerçek $3 \times 3$ matrisler üzerinde $\rho(g)B = gBg^{-1}$ ile etki etsin. Matris birimlerinin tabanında $\rho(g)$'nin izi $\sum_{i,j} g_{ii}(g^{-1})_{jj} = (\operatorname{tr} g)^2$'dir, çünkü $\operatorname{tr} g^{-1} = \operatorname{tr} g$'dir. Bir $B$ matrisi ancak ve ancak bütün dönmelerle değişmeliyse sabit kalır. O zaman eksenler çevresinde $180^\circ$ açılı dönmelerle değişmelidir, dolayısıyla köşegendir, $90^\circ$ açılı dönmelerle de değişmelidir, dolayısıyla $cI$'dır. O hâlde $(\operatorname{tr} g)^2$'nin ortalaması $1$'dir.
:::

## Kompakt bir grubun Lie cebiri

Kompakt bir grubun adjoint temsilinin değişmez bir iç çarpımı vardır.

::: definition def:lhaa-compact-algebra (Kompakt Lie cebiri)
Sonlu boyutlu bir $\mathfrak{g}$ gerçek Lie cebirinin şunu sağlayan bir iç çarpımı varsa, $\mathfrak{g}$ bir **kompakt Lie cebiri**dir (compact Lie algebra):
$$ \langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle \qquad \text{şunların hepsi için: } X, Y, Z \in \mathfrak{g} . $$ {#eq:lhaa-invariant}
:::

::: lean def:lhaa-compact-algebra
:::

Böyle bir iç çarpıma, @def:kill-invariant tanımında olduğu gibi, değişmez denir. Koşul, her $\operatorname{ad} X$'in çarpık simetrik olduğunu söyler.

::: theorem thm:lhaa-compact-algebra (Kompakt Lie cebirleri) {lean="none: the proof needs the exponential map of a Lie group, which Mathlib does not have"}
$\mathfrak{g}$ sonlu boyutlu bir gerçek Lie cebiri olsun. Şunlar denktir:

1. $\mathfrak{g}$ kompakt bir Lie cebiridir.
2. $\mathfrak{z}(\mathfrak{g})$ merkez ve $\mathfrak{s}$, Killing formu negatif tanımlı olan bir [[lie-ideal|ideal]] olmak üzere $\mathfrak{g} = \mathfrak{z}(\mathfrak{g}) \oplus \mathfrak{s}$'dir.
3. $\mathfrak{g}$ kompakt bir Lie grubunun Lie cebiridir.

Bu durumda $\mathfrak{s} = [\mathfrak{g}, \mathfrak{g}]$'dir.
:::

::: proof
*3'ten 1'e.* $\operatorname{Ad}(G)$ altında değişmez bir iç çarpım alın. $\langle \operatorname{Ad}(\exp tX)Y, \operatorname{Ad}(\exp tX)Z \rangle = \langle Y, Z \rangle$ eşitliğinin $t = 0$'da türevini alın. @eq:gliea-ad gereğince bu, @eq:lhaa-invariant eşitliğidir.

*1'den 2'ye.* $\mathfrak{s}$, $\mathfrak{z}(\mathfrak{g})$'nin dik tümleyeni olsun. Bu bir idealdir: $Y \in \mathfrak{s}$ ve merkezdeki $Z$ için $\langle [X, Y], Z \rangle = -\langle Y, [X, Z] \rangle = 0$'dır. $X \in \mathfrak{g}$ ve $e_1, \dots, e_n$, $\mathfrak{g}$'nin bir ortonormal tabanı olsun. $\operatorname{ad} X$ çarpık simetrik olduğundan
$$ \kappa(X, X) = \operatorname{tr}(\operatorname{ad} X)^2 = -\sum_i |[X, e_i]|^2 \le 0 , $$ {#eq:lhaa-killing-negative}
ve bu yalnızca $X$ merkezdeyse $0$'dır. Demek ki $\kappa$, $\mathfrak{s}$ üzerinde negatif tanımlıdır. $X \in \mathfrak{s}$ için $\operatorname{ad} X$ dönüşümü merkez üzerinde $0$'dır ve $\mathfrak{s}$'yi korur. Demek ki $\mathfrak{s}$ üzerinde $\kappa$, $\mathfrak{s}$'nin Killing formudur.

*2'den 3'e.* $k = \dim\mathfrak{z}(\mathfrak{g})$ olsun. $T^k$ simidi kompakttır ve Lie cebiri $\mathbb{R}^k$'dir. $\kappa$, $\mathfrak{s}$'nin Killing formu ve $K = \operatorname{Aut}(\mathfrak{s})$, $\mathfrak{s}$ Lie cebirinin otomorfizmalarının grubu olsun. Bu, $GL(\mathfrak{s})$'nin kapalı bir alt grubudur. @prop:kill-iso gereğince $-\kappa$ iç çarpımının ortogonal grubunun içindedir, dolayısıyla kompakttır. @eq:gsub-algebra gereğince Lie cebiri, $\mathfrak{s}$'nin, bütün $t$'ler için $e^{tD} \in K$ olan $D$ doğrusal dönüşümlerinden oluşur. $e^{tD}[Y, Z] = [e^{tD}Y, e^{tD}Z]$ eşitliğinin $t = 0$'daki türevi böyle bir $D$'nin bir [[lie-derivation|türetme]] olduğunu gösterir. $\mathfrak{s} \ne 0$ ise @thm:kill-cartan-semisimple gereğince yarı basittir. Demek ki @thm:kill-derivations-inner gereğince $X \in \mathfrak{s}$ olmak üzere $D = \operatorname{ad} X$'tir. Tersine, $D$ bir türetme ise $e^{-tD}[e^{tD}Y, e^{tD}Z]$'nin türevi $0$'dır, dolayısıyla $[Y, Z]$'ye eşittir ve $e^{tD} \in K$'dir. $\mathfrak{s}$'nin merkezi $0$'dır, dolayısıyla $K$'nin Lie cebiri $\operatorname{ad}\mathfrak{s} \cong \mathfrak{s}$'dir. O hâlde $T^k \times K$, Lie cebiri $\mathfrak{g}$ olan kompakt bir gruptur.

*Son iddia.* $[\mathfrak{g}, \mathfrak{g}] = [\mathfrak{s}, \mathfrak{s}]$'dir ve bu $\mathfrak{s}$'dir, çünkü $\mathfrak{s}$, $L_i = [L_i, L_i]$ olan basit ideallerin bir toplamıdır (@thm:kill-simple-ideals).
:::

Demek ki $\mathfrak{u}(n)$ kompakttır; merkezi $i\mathbb{R}I$'dır ve $\mathfrak{s} = \mathfrak{su}(n)$'dir. $\mathfrak{sl}(2, \mathbb{R})$ cebiri kompakt değildir, çünkü Killing formu her iki işareti de alır.

::: pitfall pit:lhaa-compact-algebra
Lie cebiri kompakt olan bir Lie grubu kompakt olmayabilir. $\mathbb{R}$ grubunun cebiri çemberinkiyle aynıdır.
:::

::: check chk:lhaa-averaging
1. @thm:lhaa-averaging teoreminin ispatı $G$'nin kompakt olduğunu nerede kullanır? İki yer söyleyin.
2. Gerçek bir $3 \times 3$ $B$ matrisi için $gBg^{-1}$'in $g \in SO(3)$ üzerindeki ortalamasını bulun.
3. $ax + b$ dönüşümlerinin grubunun Lie cebiri kompakt mıdır?
:::
