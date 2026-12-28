---
title: Seçim fonksiyonları
source: content/F3-set-theory/07-axiom-of-choice/01-cho-choice-functions.md
source_hash: "93ccbb46"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Seçim aksiyomu bir fonksiyonun var olduğunu söyler ama hangisi olduğunu söylemez. Bu kısım o fonksiyonları adlandırır ve aksiyomun üç başka biçimini verir. Her biçim matematiğin farklı bir yerinde karşımıza çıkar ve önünüzdeki ispata hangisi uyuyorsa onu kullanabilirsiniz.

::: definition def:cho-choice-function (Seçim fonksiyonu)
$\mathcal{F}$, boş olmayan kümelerden oluşan bir küme olsun. $\mathcal{F}$ için bir **seçim fonksiyonu** (choice function), tanım kümesi $\mathcal{F}$ olan ve her $X \in \mathcal{F}$ için $f(X) \in X$ koşulunu sağlayan bir $f$ fonksiyonudur.
:::

::: lean def:cho-choice-function
:::

Seçim aksiyomu (@def:zfc-choice), boş olmayan kümelerden oluşan her kümenin bir seçim fonksiyonu olduğunu söyler. @fig:cho-choice-function beş kümelik bir aile için bir seçim fonksiyonu gösteriyor. Birçok aile için bir kural vardır ve hiçbir aksiyom gerekmez. Boş olmayan doğal sayı kümelerinden oluşan bir ailenin seçim fonksiyonu, en küçük elemanı seçen fonksiyondur. Sonlu bir ailenin seçim fonksiyonu, ailenin büyüklüğü üzerinden tümevarımla, her adımda bir seçim yapılarak elde edilir. Aksiyom, hiçbir kuralı olmayan sonsuz aileler için önem taşır. $\mathbb{R}$'nin boş olmayan bütün alt kümelerinin ailesi böyle bir ailedir.

::: figure fig:cho-choice-function {fig=f3-cho-choice-function width=0.85}
Boş olmayan beş kümeden oluşan bir aile $X_1, \dots, X_5$ ve bir seçim fonksiyonu $f$. Renkli gösterilen $f(X_i)$ noktası, $f$'nin $X_i$ içinden seçtiği noktadır.
:::

::: proposition prop:cho-forms (Seçim aksiyomunun biçimleri) {lean="none: Lean always has the axiom of choice, so an equivalence over ZF has no Lean form, and each form is a theorem of Lean"}
ZF üzerinde şu önermeler denktir.

1. Boş olmayan kümelerden oluşan her kümenin bir seçim fonksiyonu vardır.
2. Boş olmayan kümelerin her $(A_i)_{i \in I}$ ailesi için $\prod_{i \in I} A_i$ çarpımı boş değildir.
3. Her $f \colon A \to B$ örten fonksiyonunun bir sağ tersi vardır: her $b \in B$ için $f(g(b)) = b$ olan bir $g \colon B \to A$ fonksiyonu.
4. İkişer ikişer ayrık, boş olmayan kümelerden oluşan her $\mathcal{F}$ kümesi için, öyle bir $S$ kümesi vardır ki her $X \in \mathcal{F}$ için $S \cap X$ kümesinin tek bir elemanı olur.
:::

::: proof
1'den 2 çıkar. $c$, $\{A_i : i \in I\}$ kümesi için bir seçim fonksiyonu olsun. O zaman $i \mapsto c(A_i)$ çarpımın içindedir.

2'den 3 çıkar. $b \in B$ için $f^{-1}[\{b\}]$ lifi boş değildir, çünkü $f$ örtendir. $\prod_{b \in B} f^{-1}[\{b\}]$ çarpımının bir $g$ elemanı, $g(b) \in f^{-1}[\{b\}]$ koşulunu sağlayan bir fonksiyondur, yani $f(g(b)) = b$ olur.

3'ten 4 çıkar. $A = \bigcup \mathcal{F}$ olsun. Kümeler ayrık olduğu için her $x \in A$, $\mathcal{F}$ içindeki tek bir $X$ kümesinde bulunur. $f(x)$ bu $X$ olsun. Her $X$ boş olmadığı için $f \colon A \to \mathcal{F}$ örtendir. $g$ bir sağ ters olsun ve $S$, $g$'nin görüntü kümesi olsun. $X \in \mathcal{F}$ için $g(X)$ noktası $S \cap X$ içindedir. $y = g(Y)$ noktası $S \cap X$ içindeyse $Y = f(y) = X$ olur, dolayısıyla $y = g(X)$ olur.

4'ten 1 çıkar. $\mathcal{F}$, boş olmayan kümelerden oluşan bir küme olsun. $X \in \mathcal{F}$ için $\{X\} \times X$ kümeleri boş değildir ve ikişer ikişer ayrıktır. $S$ bunların her biriyle tek bir ikilide kesişsin. O zaman $S$ bir ikililer kümesidir, tanım kümesi $\mathcal{F}$ olan bir fonksiyondur ve $S(X) \in X$ olur.
:::

Madde 4'teki gibi bir $S$ kümesine $\mathcal{F}$'nin bir transversali denir. Madde 3, F1, Bölüm 5'te bir alıştırmaydı ve orada seçimle ispatlanmıştı (@exr:fun-right-inverse-choice). 2'nin 3'ü gerektirdiğinin ispatı o alıştırmadır. Bölüm 6'nın diliyle, madde 2 sıfır olmayan kardinallerin çarpımının sıfır olmadığını söyler.

::: pitfall
Boş olmayan tek bir kümeden tek bir eleman seçen bir ispat seçim aksiyomunu kullanmaz. Bu ispat, bir varlık önermesinin tanığını adlandırmanıza izin veren mantık kuralını kullanır. Seçim, bir ispat hangisini seçeceğini söyleyen hiçbir kural olmadan sonsuz sayıda kümeden aynı anda eleman seçtiğinde devreye girer.
:::

::: check chk:cho-choice-functions
1. $\mathbb{Z}$'nin boş olmayan alt kümelerinin ailesi için, seçim aksiyomunu kullanmadan bir seçim fonksiyonu verin.
2. $\mathbb{R}$'nin boş olmayan açık $(a, b)$ aralıklarının ailesi için, seçim aksiyomunu kullanmadan bir seçim fonksiyonu verin.
3. “$y \ge 0$ olan her $y \in \mathbb{R}$ sayısının bir karekökü vardır, o hâlde her $y$ için birini seçin” ispatı @prop:cho-forms önermesinin hangi biçimini kullanır? Aksiyom burada gerekli midir?
:::
