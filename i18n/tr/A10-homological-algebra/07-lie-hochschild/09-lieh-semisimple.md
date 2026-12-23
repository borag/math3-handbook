---
title: "Bağlantı: yarı basit Lie cebirleri"
source: content/A10-homological-algebra/07-lie-hochschild/09-lieh-semisimple.md
source_hash: "f12eaab5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım A9'un okurları içindir ve buradaki bütün Lie cebirleri $\mathbb{C}$ üzerinde sonlu boyutludur. A9, Poincaré, Birkhoff ve Witt teoremini (@thm:pbw-theorem) ispatlar, dolayısıyla @thm:lieh-resolution çözülümü onunla tamamlanır. $0$ biricik çözülebilir ideali ise bir $\mathfrak{g} \neq 0$ Lie cebiri yarı basittir (@def:nsol-semisimple). Bu cebirler için Whitehead lemmalarını, ardından da A9'un ifade ettiği Levi teoremini ispatlıyoruz.

::: theorem thm:lieh-whitehead-semisimple (Whitehead lemmaları) {lean="none: the statement uses Lie algebra cohomology as Ext over the enveloping algebra, which Mathlib does not have"}
$\mathfrak{g}$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiri ve $M$ sonlu boyutlu bir $\mathfrak{g}$-modülü olsun. O zaman $H^1(\mathfrak{g}, M) = 0$ ve $H^2(\mathfrak{g}, M) = 0$'dır. $M$ basitse ve aşikâr değilse her $q$ için $H^q(\mathfrak{g}, M) = 0$'dır.
:::

::: proof
$M$ basit olsun ve aşikâr olmasın. $M$ üzerinde $0$ olarak etki eden elemanlar bir $I \neq \mathfrak{g}$ ideali oluşturur. @cor:kill-ideals ve @thm:kill-simple-ideals gereğince, yarı basit bir $I' \cong \mathfrak{g}/I$ ideali için $\mathfrak{g} = I \oplus I'$'dür ve $M$ sadık bir $I'$-modülüdür. $\beta$, $M$'nin $I'$ üzerindeki iz formu olsun; $x_i$ ve $y_i$, $I'$'nün dual tabanları olsun ve $c = \sum_i x_iy_i \in U(I') \subseteq U(\mathfrak{g})$ koyun. @prop:ssla-casimir-commutes önermesinin ispatındaki hesap yalnızca parantezleri kullanır, dolayısıyla $U(I')$'de geçerlidir. $[I, I'] = 0$ olduğundan $c$, $U(\mathfrak{g})$'nin merkezindedir. Ayrıca $\varepsilon(c) = 0$'dır. @prop:ssla-casimir-scalar gereğince $c$, $M$ üzerinde $\dim I'/\dim M \neq 0$ sayısı olarak etki eder. Demek ki @lem:lieh-central gereğince $H^q(\mathfrak{g}, M) = 0$'dır.

Aşikâr modül için @cor:kill-ideals gereğince $[\mathfrak{g}, \mathfrak{g}] = \mathfrak{g}$ ve dolayısıyla $H^1(\mathfrak{g}, \mathbb{C}) = 0$'dır. @thm:lieh-whitehead teoremindeki gibi boyut üzerinden tümevarımla her $M$ için $H^1(\mathfrak{g}, M) = 0$'dır. Bu, @prop:ssla-whitehead önermesidir de.

$f \in C^2(\mathfrak{g}, \mathbb{C})$ bir koçevrim olsun. $\varphi\colon \mathfrak{g} \to \mathfrak{g}^\ast = \operatorname{Hom}(\mathfrak{g}, \mathbb{C})$'yi $\varphi(x)(z) = f(x, z)$ ile tanımlayın. @eq:lieh-hom-module gereğince $(x\varphi(y))(z) = -f(y, [x, z])$'dir. @eq:lieh-low içindeki $df = 0$ ile şunu elde ederiz:
$$ \big(x\varphi(y) - y\varphi(x) - \varphi([x, y])\big)(z) = f([x, z], y) - f([y, z], x) - f([x, y], z) = 0 . $$
Demek ki $\varphi$, $\mathfrak{g}^\ast$'a bir türetmedir, dolayısıyla bir $\lambda \in \mathfrak{g}^\ast$ için $\varphi(x) = x\lambda$'dır. Bu, $f(x, z) = -\lambda([x, z]) = (d\lambda)(x, z)$ demektir. Demek ki $H^2(\mathfrak{g}, \mathbb{C}) = 0$'dır ve tümevarım $H^2(\mathfrak{g}, M) = 0$ verir.
:::

@cor:lieh-reducible sonucunun ispatı yalnızca $H^1 = 0$'ı gerektirir. Demek ki bu, Weyl teoreminin (@thm:ssla-weyl) ikinci bir ispatıdır. $H^2 = 0$'dan yeni bir teorem elde ederiz. $\operatorname{Rad}\mathfrak{g}$ radikali, $\mathfrak{g}$'nin en büyük çözülebilir idealidir (@def:nsol-radical).

::: theorem thm:lieh-levi (Levi) {lean="none: the proof needs the Levi decomposition, which Mathlib does not have"}
$\mathfrak{g}$, $\mathbb{C}$ üzerinde sonlu boyutlu, radikali $\mathfrak{r}$ olan bir Lie cebiri olsun. O zaman $\mathfrak{g}$'nin, vektör uzayları olarak $\mathfrak{g} = \mathfrak{s} \oplus \mathfrak{r}$ olan bir $\mathfrak{s}$ alt cebiri vardır.
:::

::: proof
$\dim \mathfrak{r}$ üzerinden tümevarım kullanırız. $\mathfrak{r} = 0$ ya da $\mathfrak{r} = \mathfrak{g}$ ise ispatlanacak bir şey yoktur. Aksi hâlde $\mathfrak{g}/\mathfrak{r}$ yarı basittir (@prop:nsol-quotient-semisimple).

*Birinci durum: $\mathfrak{r}$ değişmelidir.* O zaman $\mathfrak{g}$, $\mathfrak{g}/\mathfrak{r}$'nin değişmeli $\mathfrak{r}$ cebiriyle bir genişlemesidir. Sınıfı $H^2(\mathfrak{g}/\mathfrak{r}, \mathfrak{r}) = 0$'dadır, dolayısıyla @thm:lieh-extensions gereğince parçalanır. $\mathfrak{s}$ olarak parçalanmanın görüntüsünü alın.

*İkinci durum: $\mathfrak{r}' = [\mathfrak{r}, \mathfrak{r}] \neq 0$.* Jacobi özdeşliği gereğince $\mathfrak{r}'$, $\mathfrak{g}$'nin bir idealidir ve $\mathfrak{r}$ çözülebilir olduğundan $\mathfrak{r}' \neq \mathfrak{r}$'dir. $\mathfrak{g}/\mathfrak{r}'$'nün radikali, daha küçük boyutlu $\mathfrak{r}/\mathfrak{r}'$'dür. Tümevarımla, $\mathfrak{g}$'nin $\mathfrak{r}'$'yü içeren bir $\mathfrak{l}$ alt cebiri için $\mathfrak{g}/\mathfrak{r}' = \mathfrak{l}/\mathfrak{r}' \oplus \mathfrak{r}/\mathfrak{r}'$'dür. Burada $\mathfrak{l}/\mathfrak{r}' \cong \mathfrak{g}/\mathfrak{r}$ yarı basittir, dolayısıyla $\mathfrak{r}'$, $\mathfrak{l}$'nin radikalidir. Yine tümevarımla $\mathfrak{l} = \mathfrak{s} \oplus \mathfrak{r}'$'dür. O zaman $\mathfrak{g} = \mathfrak{l} + \mathfrak{r} = \mathfrak{s} + \mathfrak{r}$'dir ve $\mathfrak{s} \cap \mathfrak{r} \subseteq \mathfrak{l} \cap \mathfrak{r} = \mathfrak{r}'$, $\mathfrak{s} \cap \mathfrak{r} = 0$ verir.
:::

Bu, $J$'nin yerinde radikal ve $HH^2(A/J, -)$'nin yerinde $H^2(\mathfrak{g}/\mathfrak{r}, -)$ ile, bir kez daha Wedderburn esas teoremidir. @ex:nsol-levi-affine içinde $\mathfrak{s} \cong \mathfrak{sl}_2$ ve $\mathfrak{r} = \mathbb{C}^2$ olduğu görülür.

::: check chk:lieh-semisimple
1. $\mathfrak{g} = \mathfrak{gl}_n(\mathbb{C})$ için $\mathfrak{s}$ ve $\mathfrak{r}$'yi bulun.
2. @ex:nsol-levi-affine örneğinde $\mathfrak{s}$ biricik midir?
:::
