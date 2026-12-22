---
title: "Bir yerelleştirmenin idealleri ve asalları"
source: content/A7-commutative-algebra/02-localization/03-lclz-ideals.md
source_hash: "0fa69479"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir halka homomorfizması idealleri her iki yönde taşır. İleri yönde bir ideal, hedef halkanın bir idealini üretir. Geri yönde bir idealin ters görüntüsü bir idealdir.

::: definition def:lclz-extended-contracted (Genişletilmiş ve daraltılmış idealler)
$\varphi : A \to B$ bir halka homomorfizması olsun. $A$'nın bir $I$ ideali için, $B$'nin $\varphi(I)$ ile üretilen $\varphi(I)B$ idealine **genişletilmiş ideal** (extended ideal) denir. $B$'nin bir $J$ ideali için, $A$'nın bir ideali olan $\varphi^{-1}(J)$'ye **daraltılmış ideal** (contracted ideal) denir.
:::

::: lean def:lclz-extended-contracted
:::

Bir asalın daraltılmışı asaldır, çünkü $A/\varphi^{-1}(J)$, $B/J$'nin içine gömülür. Bir asalın genişletilmişi asal olmak zorunda değildir: $(3)$'ün genişletilmişi bir asal olan $3\mathbb{Z}[i]$'dir, ama $(5)$'in genişletilmişi, asal olmayan $(2 + i)(2 - i)\mathbb{Z}[i]$'dir. $\iota : A \to S^{-1}A$ için $I$'nın genişletilmişi $S^{-1}I = \{a/s : a \in I, s \in S\}$'dir ve $S^{-1}A$'nın her ideali bir genişletilmiş idealdir.

::: lemma lem:lclz-ideals ($S^{-1}A$'nın idealleri)
1. $S^{-1}A$'nın her $J$ ideali, kendi daraltılmışının genişletilmişidir: $J = S^{-1}(\iota^{-1}(J))$.
2. $A$'nın bir $I$ ideali için, ancak ve ancak $I \cap S \neq \emptyset$ ise $S^{-1}I = S^{-1}A$'dır.
:::

::: proof
1. $a/s \in J$ ise $a/1 = (s/1)(a/s) \in J$'dir, dolayısıyla $a \in \iota^{-1}(J)$ ve $a/s \in S^{-1}(\iota^{-1}(J))$'dir. Öteki kapsama, $J$ bir ideal olduğundan sağlanır.
2. $s \in I \cap S$ ise $1 = s/s \in S^{-1}I$'dır. $a \in I$ olmak üzere $1/1 = a/s$ ise bir $u \in S$ için $u(s - a) = 0$'dır, dolayısıyla $us = ua$, $I \cap S$'nin içindedir.
:::

::: lean lem:lclz-ideals
:::

Öteki bileşke büyütebilir. $S^{-1}I$'nın daraltılmışı, bir $s \in S$ için $sa \in I$ olan $a \in A$ elemanlarının kümesidir. Gerçekten, $b \in I$ olmak üzere $a/1 = b/s$ olması $u(sa - b) = 0$ verir, dolayısıyla $usa = ub \in I$'dır; $sa \in I$ olması ise $a/1 = sa/s$ verir. $\mathbb{Z}$ içinde $I = (6)$ ve $2$'nin kuvvetlerinden oluşan $S$ için bu daraltılmış ideal $(3)$'tür, çünkü $2 \cdot 3 \in I$'dır. Dolayısıyla $S^{-1}A$'nın idealleri $A$'nın bütün idealleriyle değil, $A$'nın, $S^{-1}I$'nın daraltılmışına eşit olan $I$ idealleriyle eşleşir.

::: theorem thm:lclz-prime-correspondence (Bir yerelleştirmenin asalları)
$\mathfrak{p} \mapsto S^{-1}\mathfrak{p}$ ve $\mathfrak{q} \mapsto \iota^{-1}(\mathfrak{q})$ dönüşümleri, $A$'nın $S$ ile kesişmeyen asalları ile $S^{-1}A$'nın asalları arasında birbirinin tersi olan birebir eşlemelerdir. Her ikisi de kapsamaları korur.
:::

::: lean thm:lclz-prime-correspondence
:::

İspat @exr:lclz-prime-correspondence alıştırmasındadır. Bir yön @lem:lclz-ideals lemmasını kullanır: $\iota^{-1}(\mathfrak{q})$ daraltılmışı bir asaldır, her $\iota(s)$ tersinir olduğundan $S$ ile kesişmez ve genişletilmişi yine $\mathfrak{q}$'dur. @fig:lclz-correspondence, $S$'nin $6$ ile aralarında asal olan tam sayıların kümesi olduğu durumu gösterir.

::: figure fig:lclz-correspondence {fig=a7-lclz-correspondence width=0.9}
$S$, $6$ ile aralarında asal olan tam sayılar olmak üzere, $\mathbb{Z}$'nin ve $S^{-1}\mathbb{Z}$'nin asalları. $(0)$, $(2)$ ve $(3)$ asalları $S$ ile kesişmez ve $S^{-1}\mathbb{Z}$'ye geçer. Öteki her $(p)$ asalı $p \in S$'yi içerir, dolayısıyla genişletilmişi bütün halkadır.
:::

İki ana yerelleştirme türü için teorem şöyle okunur. $\{1, f, f^2, \dots\}$ ile kesişmeyen asallar, $f$'yi içermeyen asallardır, dolayısıyla $\operatorname{Spec} A_f$, $D(f)$ temel açık kümesiyle eşleşir (@eq:prsp-basic-open). $A \setminus \mathfrak{p}$ ile kesişmeyen asallar, $\mathfrak{p}$'nin içindeki asallardır, dolayısıyla $\operatorname{Spec} A_{\mathfrak{p}}$, $\mathfrak{p}$'nin içindeki asallarla eşleşir. Düzlemin orijini için bunlar orijin, orijinden geçen eğriler ve jenerik noktadır (@fig:lclz-at-prime). Her iki durumda da birebir eşleme, @prop:prsp-functorial önermesindeki $\operatorname{Spec} S^{-1}A \to \operatorname{Spec} A$ dönüşümüdür, dolayısıyla süreklidir.

::: figure fig:lclz-at-prime {fig=a7-lclz-at-prime width=0.6}
$k[x, y]$'nin $\mathfrak{m} = (x, y)$ içindeki asalları, gerçek noktalarıyla çizilmiş. $\mathfrak{m}$ noktası, $V(y - x)$, $V(x + 2y)$ ve $V(y - x^2)$ gibi ondan geçen eğriler ve $(0)$ jenerik noktası $k[x, y]_{\mathfrak{m}}$ içinde yaşamaya devam eder. Orijinden geçmeyen bir eğri kaybolur.
:::

A4, Kısım 3.7, $\mathbb{Z}_{(p)}$'nin yalnız bir maksimal ideali olduğunu ispatladı (A4, @prop:idom-local) ve aynısını her $R_P$ için ifade etti. İşte ispatı.

::: proposition prop:lclz-local ($A_{\mathfrak{p}}$ halkası yereldir)
$\mathfrak{p}$, $A$'nın bir asalı olsun. O zaman $A_{\mathfrak{p}}$ bir yerel halkadır ve maksimal ideali $\mathfrak{p}A_{\mathfrak{p}} = \{a/s : a \in \mathfrak{p}, s \notin \mathfrak{p}\}$'dir.
:::

::: proof
$a \notin \mathfrak{p}$ ise $a/s$ tersinirdir ve tersi $s/a$'dır. $a/s$ tersinir ve $(a/s)(b/t) = 1$ ise bir $u \notin \mathfrak{p}$ için $u(ab - st) = 0$'dır. Dolayısıyla $uab = ust \notin \mathfrak{p}$ ve $a \notin \mathfrak{p}$'dir. $\sum a_i/s_i$'nin bir ortak paydası olduğundan $\mathfrak{p}A_{\mathfrak{p}}$'nin her elemanı, $a \in \mathfrak{p}$ olmak üzere $a/s$ biçimindedir. Dolayısıyla $A_{\mathfrak{p}}$'nin tersinir olmayan elemanları $\mathfrak{p}A_{\mathfrak{p}}$ idealinin elemanlarıdır ve $A_{\mathfrak{p}}$ yereldir (A6, @def:flen-local-ring).
:::

::: lean prop:lclz-local
:::

Eşleme zincirlerin uzunluğunu korur, dolayısıyla yükseklikleri hesaplar. Bu, Bölüm 1'in, bir asalın yüksekliğinin bir boyut olduğu sözünü yerine getirir.

::: proposition prop:lclz-height (Yükseklik, yerel halkanın boyutudur)
$A$'nın her $\mathfrak{p}$ asalı için $\operatorname{ht}(\mathfrak{p}) = \dim A_{\mathfrak{p}}$'dir.
:::

::: proof
@thm:lclz-prime-correspondence gereğince $A$'nın asallarının $\mathfrak{p}_0 \subsetneq \dots \subsetneq \mathfrak{p}_n = \mathfrak{p}$ zincirleri, $A_{\mathfrak{p}}$'nin asallarının $\mathfrak{p}A_{\mathfrak{p}}$'de biten zincirleriyle eşleşir. @prop:lclz-local gereğince $A_{\mathfrak{p}}$'nin her asallar zinciri $\mathfrak{p}A_{\mathfrak{p}}$'nin içindedir, dolayısıyla en üste $\mathfrak{p}A_{\mathfrak{p}}$'yi eklemek onu kısaltmaz. Demek ki uzunlukların supremumları aynıdır (@def:prsp-height, @def:prsp-krull-dimension).
:::

::: lean prop:lclz-height
:::

Örneğin $\mathbb{Z}_{(p)}$'nin boyutu $1$, $(\mathbb{Z}/12)_{(2)} \cong \mathbb{Z}/4$'ün boyutu $0$'dır. $k[x, y]$ içinde $(0) \subsetneq (x) \subsetneq (x, y)$ zinciri $\operatorname{ht}(x, y) \ge 2$ olduğunu gösterir; Bölüm 6 eşitliği ispatlar.

::: check chk:lclz-ideals
1. $\mathbb{Z}_{(3)}$'ün ve $\mathbb{Z}_6$'nın asallarını listeleyin.
2. $k[x, y]$'nin hangi asalları $k[x, y]_{(x)}$ içinde yaşamaya devam eder? Bu halkanın boyutu nedir?
3. $\mathbb{Z}$'nin $(3)$ asalını $\mathbb{Z}[\tfrac13]$'e genişletin.
:::
