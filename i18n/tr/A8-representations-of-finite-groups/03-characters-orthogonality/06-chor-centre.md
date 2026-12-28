---
title: "Grup cebirinin merkezi"
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/06-chor-centre.md
source_hash: "326c96a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$ üzerindeki sınıf fonksiyonlarının grup cebirinin içinde bir ikizi vardır: katsayıları sınıflar üzerinde sabit olan $\sum_g a_g g$ elemanları. Bu kısım, bunların $\mathbb{C}[G]$'nin merkezini oluşturduğunu ve indirgenemez karakterlerin, merkezin idempotentlerden oluşan bir tabanını verdiğini gösterir.

::: proposition prop:chor-class-sums (Sınıf toplamları) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
$G$'nin bir $C$ sınıfı için $z_C = \sum_{g \in C}g \in \mathbb{C}[G]$ elemanına **sınıf toplamı** (class sum) denir. Sınıf toplamları $Z(\mathbb{C}[G])$ merkezinin bir tabanını oluşturur. Bir $z_Cz_D$ çarpımı, $a_{CDE} \ge 0$ tam sayılarıyla bir $\sum_E a_{CDE}z_E$ toplamıdır.
:::

::: proof
Birinci iddia, A6, @thm:artw-sum-of-squares teoreminin bir parçasıdır. İspatı hatırlayalım. $G$, $\mathbb{C}[G]$'yi gerdiğinden, bir $x = \sum_g a_g g$ elemanı ancak ve ancak her $h \in G$ için $hxh^{-1} = x$ ise merkezîdir. Şimdi $hxh^{-1} = \sum_g a_g\,hgh^{-1}$ olur, dolayısıyla $x$ ancak ve ancak her $g, h$ için $a_{hgh^{-1}} = a_g$ ise merkezîdir. Bu $x$'ler sınıf toplamlarının bileşimleridir ve sınıflar ayrık olduğundan sınıf toplamları bağımsızdır. İkinci iddia için: $z_Cz_D = \sum_{x \in C, y \in D}xy$ merkezîdir ve katsayıları $\mathbb{Z}_{\ge 0}$ içindedir. Demek ki $a_{CDE}$ katsayısı her $E$ sınıfı üzerinde sabittir.
:::

Demek ki $\mathcal{C}(G)$ gibi $Z(\mathbb{C}[G])$'nin de boyutu $r$'dir; $r$ sınıf sayısıdır. $S_3$'te $z_1 = 1$, $z_2$ üç yansımanın toplamı ve $z_3 = r + r^2$ olmak üzere $z_3^2 = 2z_1 + z_3$ buluruz, çünkü $r^2 \cdot r^2 = r$ ve $r \cdot r = r^2$'dir.

## Merkezî idempotentler

::: theorem thm:chor-central-idempotents (Merkezî idempotentler) {lean="none: the proof needs the centre of the group algebra and its basis of class sums, which Mathlib does not describe, and is left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ için şunu koyalım:
$$ e_\chi = \frac{\chi(1)}{|G|}\sum_{g \in G}\overline{\chi(g)}\,g. $$

1. $e_\chi$, $\mathbb{C}[G]$'de merkezîdir.
2. Her $V$ temsili üzerinde $e_\chi$, öteki izotipik bileşenlerin toplamı boyunca $V_\chi$ izotipik bileşeni üzerine izdüşüm olarak etki eder; $V_\chi$, karakteri $\chi$ olan indirgenemez alt temsillerin toplamıdır.
3. $\chi \ne \psi$ için $e_\chi e_\psi = 0$, $e_\chi^2 = e_\chi$ ve $\sum_{\chi \in \operatorname{Irr}(G)}e_\chi = 1$ olur.
:::

::: proof
1. $\overline{\chi(g)}$ katsayısı sınıflar üzerinde sabittir; dolayısıyla $e_\chi$ sınıf toplamlarının bir bileşimidir ve @prop:chor-class-sums gereğince merkezîdir.
2. $W$, karakteri $\psi$ ve matrisleri $\sigma$ olan indirgenemez bir temsil olsun. $e_\chi$ elemanı her $h \in G$ ile değişmelidir, dolayısıyla $\sigma(e_\chi)$ her $\sigma(h)$ ile değişmelidir. A6, @prop:ssm-schur-closed gereğince $\sigma(e_\chi) = cI$ olur. Bunun izi $c\psi(1) = \frac{\chi(1)}{|G|}\sum_g \overline{\chi(g)}\psi(g) = \chi(1)\langle \psi, \chi \rangle$'dir. @thm:chor-orthogonality gereğince $\psi = \chi$ ise $c = 1$, değilse $c = 0$'dır. Maschke teoremi (Bölüm 2) gereğince $V$ indirgenemez alt temsillerin direkt toplamıdır; $e_\chi$, karakteri $\chi$ olanların üzerinde birim dönüşüm, ötekilerin üzerinde $0$'dır. Karakteri $\chi$ olanların toplamı $V_\chi$'dir ve A6, @prop:ssm-isotypic gereğince bu toplam ayrışıma bağlı değildir.
3. 2\. madde gereğince $e_\chi e_\psi$, $e_\chi^2 - e_\chi$ ve $\sum_\chi e_\chi - 1$ elemanları her indirgenemez temsil üzerinde $0$ olarak etki eder. Demek ki indirgenemez temsillerin direkt toplamı olan $\mathbb{C}[G]$ düzenli temsili üzerinde de $0$ olarak etki ederler. Bir $x$ elemanı $\mathbb{C}[G]$ üzerinde soldan çarpma olarak etki eder ve $x \cdot 1 = x$'tir. Demek ki $0$ olarak etki eden bir eleman $0$'dır.
:::

Demek ki $\mathbb{C}[G] = \bigoplus_\chi e_\chi\mathbb{C}[G]$, iki yanlı ideallerin bir direkt toplamıdır. Bunlar A6, @thm:artw-sum-of-squares teoremindeki $M_{n_i}(\mathbb{C})$ çarpanlarıdır ve $e_\chi$'ler bunların birim elemanlarıdır. @cor:chor-regular gereğince $\chi$'nin $\mathbb{C}[G]$ içindeki izotipik bileşeninin boyutu $\chi(1)^2$'dir. $e_\chi$'nin $\mathbb{C}[G]$ üzerindeki izi bunu doğrular: yalnızca $1$'in katsayısı katkı yapar ve $\frac{\chi(1)}{|G|}\chi(1) \cdot |G| = \chi(1)^2$ verir.

$S_3$ için
$$ e_1 = \tfrac{1}{6}\textstyle\sum_g g, \qquad e_{\operatorname{sgn}} = \tfrac{1}{6}\textstyle\sum_g \operatorname{sgn}(g)\,g, \qquad e_\chi = \tfrac{1}{3}(2 - r - r^2). $$
$r^3 = 1$ olduğundan $(2 - r - r^2)^2 = 6 - 3r - 3r^2$, dolayısıyla $e_\chi^2 = e_\chi$ olur. Düzlem üzerinde $I + \rho(r) + \rho(r)^2 = 0$'dır, çünkü $\rho(r)$'nin özdeğerleri, $x^2 + x + 1$'in kökleri olan $\omega$ ve $\bar\omega$'dır. Demek ki $e_\chi$ orada $\frac{1}{3}(2I + I) = I$ olarak etki eder. Aşikâr temsil üzerinde ise $\frac{1}{3}(2 - 1 - 1) = 0$ olarak etki eder. @fig:chor-idempotent üç elemanı düzenli temsil üzerinde gösterir.

::: figure fig:chor-idempotent {fig=a8-chor-idempotent width=0.95}
$\mathbb{C}[S_3]$'ün üç merkezî idempotenti, düzenli temsil üzerinde $6 \times 6$ matrisler olarak, boyutları $1$, $1$ ve $4$ olan izotipik bileşenlere uyan bir tabanda. Her biri bir blok üzerinde birim dönüşüm, ötekiler üzerinde $0$ olarak etki eder; bu yüzden rankları $1$, $1$ ve $4$'tür ve üç matrisin toplamı $I$'dır.
:::

## Merkezî karakterler

$\chi \in \operatorname{Irr}(G)$ karakterinin temsili, $V$ üzerindeki $\rho$ olsun. 2\. maddenin argümanıyla her merkezî $z$ elemanı $V$ üzerinde bir skaler olarak etki eder.

::: definition def:chor-central-character (Merkezî karakter)
$\chi \in \operatorname{Irr}(G)$ verilsin. $\rho(z) = \omega_\chi(z)I$ olan $\omega_\chi: Z(\mathbb{C}[G]) \to \mathbb{C}$ dönüşümüne $\chi$'nin **merkezî karakter**i (central character) denir.
:::

::: lean def:chor-central-character
:::

$\rho$ bir cebir homomorfizması olduğundan $\omega_\chi$ de öyledir. $\rho(z_C) = \omega_\chi(z_C)I$ eşitliğinde iz almak, $g \in C$ için $|C|\chi(g) = \chi(1)\omega_\chi(z_C)$ verir, dolayısıyla
$$ \omega_\chi(z_C) = \frac{|C|\,\chi(g)}{\chi(1)}. $$
$S_3$ için $z_1, z_2, z_3$ üzerinde aşikâr karakter $1, 3, 2$, işaret $1, -3, 2$, düzlem ise $1, 0, -1$ verir. Her liste $z_3^2 = 2z_1 + z_3$ bağıntısını sağlar: düzlem için $(-1)^2 = 2 - 1$. Bölüm 7, bu değerlerin cebirsel tam sayılar olduğunu ve $\chi(1)$'in $|G|$'yi böldüğünü gösterir.

::: check chk:chor-centre
1. $C_n$'nin doğrusal bir $\chi$ karakteri için $e_\chi$'yi ve onun $\psi$ karakteri üzerinde hangi skalerle etki ettiğini hesaplayın.
2. $\chi = \chi_3$ için $e_\chi$'nin, $S_4$'ün düzenli temsili üzerindeki izi nedir?
3. $S_4$'ün $\chi_2$ karakterinin merkezî karakterinin, transpozisyonların sınıf toplamındaki değerini bulun.
:::
