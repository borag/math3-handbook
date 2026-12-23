---
title: "Hangi dönüşümler cebirden gelir?"
source: content/G12-lie-groups/04-lie-correspondence/01-lcor-opening.md
source_hash: "8d226468"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\rho \colon SU(2) \to SO(3)$, @thm:lgp-su2-so3 ile verilen örtü olsun. $SU(2)$'nin elemanlarını $q$ birim kuaterniyonları olarak yazıyoruz ve $\rho(q)$, sanal kuaterniyonların uzayının $v \mapsto qv\bar q$ dönmesidir. $d\rho_1 \colon \mathfrak{su}(2) \to \mathfrak{so}(3)$ diferansiyeli bir izomorfizmadır. Demek ki tersi olan
$$ \varphi = (d\rho_1)^{-1} \colon \mathfrak{so}(3) \to \mathfrak{su}(2) $$
de bir Lie cebiri homomorfizmasıdır. $d\rho_1$ dönüşümü bir grup homomorfizmasından gelir. $\varphi$ de gelir mi?

::: example ex:lcor-no-inverse (Hiçbir homomorfizmanın vermediği bir izomorfizma)
$F \colon SO(3) \to SU(2)$'nin $dF_I = \varphi$ olan bir Lie grubu homomorfizması olduğunu varsayın. O zaman $F \circ \rho$, $SU(2)$'den kendisine bir homomorfizmadır ve $1$'deki diferansiyeli $\varphi \circ d\rho_1$, yani birim dönüşümdür. $SU(2)$'nin birim dönüşümünün diferansiyeli de aynıdır. $SU(2)$ bağlantılı olduğundan @thm:lgp-homomorphism, $F \circ \rho = \mathrm{id}$ verir. Ama $\rho(-1) = I = \rho(1)$'dir, dolayısıyla $F(\rho(-1)) = F(\rho(1))$ olur. Bu, $-1 = 1$ der ve bu yanlıştır. Demek ki böyle bir $F$ yoktur.
:::

Neyin ters gittiğini görmek için $F$'yi kurmaya çalışın. Diferansiyeli $\varphi$ olan bir homomorfizma $\exp X$'i $\exp \varphi(X)$'e götürmelidir. O zaman $\mathbf{n}$ ekseni çevresinde $\theta$ açısı kadar dönme, $\cos(\theta/2) + \sin(\theta/2)\mathbf{n}$ kuaterniyonuna gider. Küçük açılar için bu iyi bir kuraldır. Onu bir eksen çevresinde $0$'dan $2\pi$'ye dönmelerin yolu boyunca izleyin. Dönmelerin yolu $I$'ya geri gelir, kuaterniyonların yolu ise $-1$'de biter. Demek ki kural $I$'da iki değer verir.

Sorun bir ilmektir. Dönmelerin ilmeği $SO(3)$ içinde bir noktaya büzülebilseydi, büzülme sırasında $SU(2)$ içindeki bitiş noktası sürekli olarak hareket ederdi. $\rho^{-1}(I) = \{1, -1\}$ kümesi içinde kalırdı, dolayısıyla hiç hareket etmezdi ve sabit ilmek için bitiş noktası $1$'dir. Bitiş noktası $-1$ olduğundan ilmek bir noktaya büzülemez.

Tek sorunun ilmekler olduğunu ispatlayacağız. Tablo bu bölümün ana sonuçlarını verir. Tabloda $\mathfrak{g}$ ve $\mathfrak{h}$, $G$ ve $H$'nin Lie cebirleridir.

| Cebir | Grup | Nerede |
| --- | --- | --- |
| $\mathfrak{g}$'nin bir alt cebiri | $G$'nin yalnız bir bağlantılı Lie alt grubu | @thm:lcor-subgroup |
| bir $\mathfrak{g} \to \mathfrak{h}$ homomorfizması | $G$ basit bağlantılı ise yalnız bir $G \to H$ homomorfizması | @thm:lcor-integrate |
| sonlu boyutlu bir gerçek Lie cebiri | izomorfizma farkıyla yalnız bir basit bağlantılı Lie grubu | @thm:lcor-lie-third |
| aynı cebir | bu grubun, ayrık merkezî alt gruplarına göre bölüm grupları | @cor:lcor-equivalence |

Bu sonuçların hepsine birden **Lie eşlemesi** (Lie correspondence) denir. Bir uzay, yol bağlantılı ise ve içindeki her ilmek bir noktaya büzülebiliyorsa [[simply-connected-space|basit bağlantılıdır]] (@def:fgrp-simply-connected). Demek ki basit bağlantılı bir grup her zaman bağlantılıdır.

İki olguyu tekrar tekrar kullanıyoruz. Lie gruplarının bir $F$ homomorfizması $F(\exp X) = \exp dF_e(X)$ eşitliğini sağlar. Bağlantılı bir gruptan çıkan ve $e$'deki diferansiyelleri aynı olan iki homomorfizma eşittir. İkisi de @thm:lgp-homomorphism teoreminin maddeleridir.

::: check chk:lcor-opening
1. $0 \le \theta \le 6\pi$ için $\gamma(\theta)$, $\mathbf{n}$ ekseni çevresinde $\theta$ kadar dönme olsun. Bunun üzerindeki kuaterniyonların yolu $1$'de başlarsa nerede biter?
2. Hangi $SU(2) \to SO(3)$ homomorfizmasının diferansiyeli $0$'dır?
3. $c \in \mathbb{R}$ için $x \mapsto cx$ dönüşümü $\mathbb{R}$ Lie cebirinin bir homomorfizmasıdır. $U(1)$'in cebirini $i\mathbb{R}$ olarak yazarsak, bu dönüşüm hangi $c$ için $U(1)$ çember grubundan kendisine bir homomorfizmanın diferansiyelidir?
:::
