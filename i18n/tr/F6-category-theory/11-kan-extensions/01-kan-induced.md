---
title: "İndüklenmiş G-kümeleri"
source: content/F6-category-theory/11-kan-extensions/01-kan-induced.md
source_hash: "cbf737bf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, $G$-kümelerinin bir alt gruba kısıtlamasının sol ve sağ eşleniğini kurar. Bunlar Kan genişlemelerinin ilk örnekleridir.

## Bir alt gruba kısıtlama

$G$ bir grup olsun. Bir $G$-kümesi, $G$'nin bir sol etkisi olan bir kümedir (@def:act-action). @prop:fnt-actions gereğince bir $G$-kümesi bir $\mathsf{B}G \to \mathsf{Set}$ funktörüdür ve eşdeğişken bir dönüşüm bir doğal dönüşümdür, dolayısıyla $G$-kümeleri $[\mathsf{B}G, \mathsf{Set}]$ funktör kategorisini oluşturur. Eşdeğişken dönüşümlerin kümesini $\operatorname{Hom}_G(Y, Y')$ ile gösteririz.

$H$, $G$'nin bir alt grubu olsun. $H$'nin $G$ içine içermesi bir $i \colon \mathsf{B}H \to \mathsf{B}G$ funktörüdür. $i$ ile bileşke almak şu funktördür:
$$ i^\ast \colon [\mathsf{B}G, \mathsf{Set}] \to [\mathsf{B}H, \mathsf{Set}] , \qquad i^\ast Y = Y \circ i . $$
Bir $Y$ $G$-kümesini, üzerinde yalnızca $H$'nin elemanlarının etki ettiği aynı kümeye gönderir ve eşdeğişken dönüşümleri korur. $i^\ast Y$'ye $Y$'nin $H$'ye kısıtlaması deriz ve bunun iki eşleniğini ararız.

## İndüklenmiş ve koindüklenmiş G-kümesi

Bir sol eşlenik, bir $X$ $H$-kümesinden en serbest biçimde bir $G$-kümesi yapmalıdır. $G$'nin her elemanı için $X$'in bir kopyasını alırız ve kopyaları $H$'nin etkisi boyunca yapıştırırız.

$X$ bir $H$-kümesi olsun. $G \times X$ üzerinde $\sim$, şunun ürettiği denklik bağıntısı olsun:
$$ (g h, x) \sim (g, h \cdot x) \qquad \text{şu değerler için: } g \in G, \ h \in H, \ x \in X . $$ {#eq:kan-induced}
İndüklenmiş $G \times_H X$ $G$-kümesi, $[g, x]$ sınıflarının kümesidir ve etki $g' \cdot [g, x] = [g' g, x]$'tir. Etki iyi tanımlıdır, çünkü soldan $g'$ ile çarpma @eq:kan-induced bağıntısının iki yanını $(g' g h, x)$ ve $(g' g, h \cdot x)$'e gönderir ve bunlar yine bağıntılıdır.

Koindüklenmiş $G$-kümesi şu fonksiyonlar kümesidir:
$$ \operatorname{Hom}_H(G, X) = \{ \varphi \colon G \to X : \varphi(h g) = h \cdot \varphi(g) \text{ şu elemanların hepsi için: } h \in H, \ g \in G \} , $$
etki ise $(g' \cdot \varphi)(g) = \varphi(g g')$'dir. $(g' \cdot \varphi)(h g) = \varphi(h g g') = h \cdot (g' \cdot \varphi)(g)$ olduğundan $g' \cdot \varphi$ fonksiyonu yine kümededir. $(g_1 \cdot (g_2 \cdot \varphi))(g) = \varphi(g g_1 g_2) = ((g_1 g_2) \cdot \varphi)(g)$ olduğundan kural bir sol etkidir.

::: theorem thm:kan-induced (İndüklenmiş ve koindüklenmiş G-kümeleri) {lean="none: Mathlib has induced and coinduced linear representations but not induced and coinduced G-sets, and building the quotient set with its action, the coinduced set and the two natural bijections is long"}
$H$, bir $G$ grubunun bir alt grubu olsun. Her $X$ $H$-kümesi ve her $Y$ $G$-kümesi için, $X$'te ve $Y$'de doğal olan şu birebir örten fonksiyonlar vardır:
$$ \operatorname{Hom}_G(G \times_H X, Y) \cong \operatorname{Hom}_H(X, i^\ast Y) , \qquad \operatorname{Hom}_H(i^\ast Y, X) \cong \operatorname{Hom}_G(Y, \operatorname{Hom}_H(G, X)) , $$ {#eq:kan-frobenius}
Demek ki $G \times_H -$, $i^\ast$'ın sol eşleniğidir ve $\operatorname{Hom}_H(G, -)$, $i^\ast$'ın sağ eşleniğidir.
:::

::: proof
Birinci birebir örten fonksiyon, eşdeğişken bir $f \colon G \times_H X \to Y$ dönüşümünü $u(x) = f([e, x])$'e gönderir. $f([e, h \cdot x]) = f([h, x]) = h \cdot f([e, x])$ olduğundan $u$ dönüşümü $H$-eşdeğişkendir. Tersi, $u$'yu $f([g, x]) = g \cdot u(x)$ dönüşümüne gönderir. $g h \cdot u(x) = g \cdot u(h \cdot x)$ olduğundan bu dönüşüm iyi tanımlıdır ve $G$-eşdeğişkendir.

İkinci birebir örten fonksiyon, $H$-eşdeğişken bir $u \colon Y \to X$ dönüşümünü $f(y)(g) = u(g \cdot y)$ olan $f$ dönüşümüne gönderir. Burada $f(y)(h g) = h \cdot f(y)(g)$ olur, dolayısıyla $f(y)$, $\operatorname{Hom}_H(G, X)$ içindedir. Ayrıca $f(g' \cdot y)(g) = u(g g' \cdot y) = (g' \cdot f(y))(g)$ olur, dolayısıyla $f$ eşdeğişkendir. Tersi, $f$'yi $y \mapsto f(y)(e)$ dönüşümüne gönderir. İki birebir örten fonksiyon da dönüşümler üzerinde bileşkeyle etki eder, dolayısıyla $X$'te ve $Y$'de doğaldır.
:::

@thm:kan-induced teoremindeki eşleniklikler, Frobenius karşılıklılığının bir biçimidir. Doğrusal temsiller için $H$'den $G$'ye indükleme kısıtlamanın sol eşleniğidir ve bu, karakterler için karşılıklılık yasasını verir.

## Sayma

::: proposition prop:kan-counts (İndüklenmiş ve koindüklenmiş G-kümelerinin eleman sayıları) {lean="none: the sets it counts are the induced and coinduced G-sets of the theorem before it, which have no Lean form yet"}
$G$ sonlu bir grup, $H$ indeksi $[G : H]$ olan bir alt grup (@def:cos-index), $X$ de sonlu bir $H$-kümesi olsun. O zaman
$$ |G \times_H X| = [G : H] \, |X| , \qquad |\operatorname{Hom}_H(G, X)| = |X|^{[G : H]} . $$ {#eq:kan-counts}
:::

::: proof
İkinci sayımı ispatlarız; birincisini @exr:kan-induced-orbits verir. $n = [G : H]$ olsun ve her $H g_j$ sağ yan kümesinden bir $g_j$ elemanı seçin. $\operatorname{Hom}_H(G, X)$ içindeki bir $\varphi$ fonksiyonu, $\varphi(h g_j) = h \cdot \varphi(g_j)$ olduğundan, $n$ tane $\varphi(g_j)$ değeriyle belirlenir. Tersine, $n$ tane $x_j$ değerinin her seçimi $\varphi(h g_j) = h \cdot x_j$ ile böyle bir fonksiyon verir, çünkü $G$'nin her elemanı tek bir $(h, j)$ ikilisi için $h g_j$'dir.
:::

@fig:kan-induced içindeki resim $S_3$'te bir örnek gösterir; orada $X$, $s^k \mapsto s^k \cdot 0$ yoluyla, kendi üzerinde etki eden $H$'dir. Demek ki $G \times_H X$, $[g, h] \mapsto g h$ yoluyla, kendi üzerinde etki eden $G$'dir.

Üç örnek daha inşanın kapsamını gösterir.

1. *Tek nokta.* $X = \{\ast\}$ $H$-kümesi için $[g, \ast]$ sınıfı $g H$ yan kümesidir, dolayısıyla $G \times_H \{\ast\}$, sol yan kümelerin $G / H$ $G$-kümesidir.
2. *Aşikâr alt grup.* $H = \{e\}$ için @eq:kan-induced bağıntısı eşitliktir, dolayısıyla $G$ birinci çarpan üzerinde etki etmek üzere $G \times_{\{e\}} X = G \times X$ olur. Bu, $X$ kümesi üzerindeki serbest $G$-kümesidir.
3. *Bütün grup.* $H = G$ için $[g, x] \mapsto g \cdot x$ bir $G \times_G X \cong X$ izomorfizmasıdır ve $i^\ast = 1$'in iki eşleniği de birim funktördür.

@sec:kan-definition kısmı herhangi bir funktörle bileşke almanın eşleniklerini tanımlar ve @sec:kan-pointwise kısmı @eq:kan-induced bağıntısını bir kolimit olarak yeniden bulur.

::: check chk:kan-induced
1. $G = \mathbb{Z}/4$ ve $H = \{0, 2\}$ olsun ve $2$, $X = \{0, 1\}$ üzerinde takas olarak etki etsin. $G \times_H X$'in kaç elemanı ve kaç yörüngesi vardır?
2. $X$ ve $X'$ $H$-kümeleri olsun. $G \times_H (X \sqcup X')$'nin $G$-kümesi olarak $(G \times_H X) \sqcup (G \times_H X')$'ye izomorf olduğunu gösterin.
3. $H = \{e\}$ için $\operatorname{Hom}_H(G, X)$'in bütün $G \to X$ fonksiyonlarının kümesi olduğunu gösterin ve $|G| = 3$ ile $|X| = 2$ için eleman sayısını bulun.
:::
