---
title: "Spektrumların bir dönüşümünün lifleri"
source: content/G13-schemes/02-spectrum-of-a-ring/07-aff-fibres.md
source_hash: "0f92d738"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Lifin bir halkası vardır

$\varphi : A \to B$ bir halka homomorfizması ve $f : \operatorname{Spec} B \to \operatorname{Spec} A$ onun morfizması olsun. $\operatorname{Spec} A$'nın bir $y$ noktasının üzerinde hangi noktalar vardır ve orada hangi fonksiyonlar yaşar? $t \mapsto x^2$ olan $\mathbb{C}[t] \to \mathbb{C}[x]$ için $t = c$ üzerindeki noktalar $x^2 = c$'nin çözümleridir. Bu denkleme ait halka $\mathbb{C}[x]/(x^2 - c)$'dir. $\mathbb{C}[x]$'ten $t = c$ koyduğumuzda, yani $\mathbb{C}[x]$'in $t = c$'deki kalan sınıfı cismiyle $\mathbb{C}[t]$ üzerindeki tensör çarpımından ortaya çıkar.

::: proposition prop:aff-fibre (Bir nokta üzerindeki lif)
$\varphi : A \to B$ bir halka homomorfizması, $f : \operatorname{Spec} B \to \operatorname{Spec} A$ onun morfizması ve $y \in \operatorname{Spec} A$, asalı $\mathfrak{p}$ olan bir nokta olsun. $B \to B \otimes_A \kappa(y)$, $b \mapsto b \otimes 1$ homomorfizması bir
$$ i : \operatorname{Spec}(B \otimes_A \kappa(y)) \to \operatorname{Spec} B , $$ {#eq:aff-fibre}
morfizması verir ve $i$, alt küme topolojisiyle $f^{-1}(y)$ kümesinin üzerine bir homeomorfizmadır. $\mathfrak{p}$ maksimal ise $B \otimes_A \kappa(y) = B/\mathfrak{p}B$'dir ve lif bir kapalı alt şemadır.
:::

::: proof
@thm:lclz-fibre gereğince $i$ dönüşümü $f^{-1}(y)$'nin üzerine bir birebir eşlemedir. Topolojileri karşılaştırmamız gerekir. $F = B \otimes_A \kappa(y)$ halkası $B$'den iki adımda ortaya çıkar. $\kappa(y)$ cismi, $A/\mathfrak{p}$'nin sıfırdan farklı elemanlardaki yerelleştirmesidir. Demek ki $F$, $C = B/\mathfrak{p}B$'nin $A \setminus \mathfrak{p}$'nin görüntüsündeki yerelleştirmesidir. @prop:prsp-functorial gereğince $\operatorname{Spec} C \to \operatorname{Spec} B$ kapalı bir alt kümenin üzerine bir homeomorfizmadır. İkinci adım için $j : \operatorname{Spec} F \to \operatorname{Spec} C$ olsun. $\operatorname{Spec} F$'nin $D(c/s)$ temel açık kümesi $D(c/1) = j^{-1}(D(c))$'dir. Demek ki $\operatorname{Spec} F$'nin her açık kümesi bir açık kümenin ters görüntüsüdür ve birebir ve sürekli olan $j$ dönüşümü, görüntüsünün üzerine bir homeomorfizmadır. $\mathfrak{p}$ maksimal ise $\kappa(y) = A/\mathfrak{p}$ ve $F = B/\mathfrak{p}B$'dir.
:::

::: lean prop:aff-fibre
:::

Bu bölümde $f$'nin $y$ üzerindeki *lifi*, $\operatorname{Spec}(B \otimes_A \kappa(y))$ afin şemasıdır. Lifteki bir $x$ noktasının lifteki ve $\operatorname{Spec} B$'deki kalan sınıfı cismi aynıdır. Bunun nedeni, $\mathfrak{p}_x$'in içindeki bir ideale göre bölüm halkası almanın ve $\mathfrak{p}_x$'in dışındaki elemanlarda yerelleştirmenin $\kappa(x)$'i değiştirmemesidir. Ama $B$'nin sıfırdan farklı nilpotent elemanı olmadığında da lifin halkasının böyle elemanları olabilir.

$A = \mathbb{Z}$ ve $B = \mathbb{Z}[x]$ için $(p)$ üzerindeki lif $\operatorname{Spec}\mathbb{F}_p[x]$, $(0)$ üzerindeki lif $\operatorname{Spec}\mathbb{Q}[x]$'tir. $B = \mathbb{Z}[x]/(F)$ için $(p)$ üzerindeki lif $\operatorname{Spec}\mathbb{F}_p[x]/(\bar F)$'dir.

## Gauss tam sayıları

::: example ex:aff-gaussian (Üç tür lif)
$B = \mathbb{Z}[i] = \mathbb{Z}[x]/(x^2 + 1)$ için $(p)$ üzerindeki lifin halkası $\mathbb{F}_p[x]/(x^2 + 1)$'dir.

1. $2$ üzerinde halka $\mathbb{F}_2[x]/(x + 1)^2$'dir. $\varepsilon = x + 1$ ile bu $\mathbb{F}_2[\varepsilon]$'dur. Lif çift katlı bir noktadır. $\mathbb{Z}[i]$'de bu, $2 = -i(1 + i)^2$ der.
2. $3$ üzerinde halka $\mathbb{F}_9$ cismidir. Lif, kalan sınıfı cisminin derecesi $2$ olan tek bir noktadır. $3$ sayısı $\mathbb{Z}[i]$'nin bir asalıdır.
3. $5$ üzerinde halka $\mathbb{F}_5[x]/(x - 2) \times \mathbb{F}_5[x]/(x - 3)$, yani $\mathbb{F}_5$'in iki kopyasıdır. Lifin iki noktası vardır. $\mathbb{Z}[i]$'de $5 = (2 + i)(2 - i)$'dir.
4. $(0)$ üzerinde halka $\mathbb{Q}(i)$'dir, yani kalan sınıfı cisminin $\mathbb{Q}$ üzerindeki derecesi $2$ olan tek bir noktadır.
:::

Halkalar farklıdır, ama dördünün de alttaki noktanın kalan sınıfı cismi üzerindeki boyutu $2$'dir. @fig:aff-gaussian, $29$'u geçmeyen asallar için lifleri gösterir. Şimdi başka bir şeyin olmadığını ispatlıyoruz.

::: figure fig:aff-gaussian {fig=g13-aff-gaussian width=0.95}
$29$'u geçmeyen asallar için, $\mathbb{Z}$'nin spektrumunun üzerinde $\mathbb{Z}[i]$'nin spektrumu. $x^2 + 1$'in $p$ modülündeki çarpanlarını program bulur. İki nokta: $p$, ilişkili olmayan iki Gauss asalının çarpımıdır ve bunlardan biri verilmiştir. İçi boş tek bir nokta: $p$, kalan sınıfı cisminin $p^2$ elemanı olan bir Gauss asalıdır. $2$ üzerindeki, halka içine alınmış nokta çift katlı bir noktadır.
:::

::: proposition prop:aff-fibre-degree (Dereceleriyle sayılan noktalar) {lean="none: the proof is long and is left to a later pass"}
$B$, rankı $n$ olan bir serbest $A$-modülü olan bir $A$-cebiri ve $y \in \operatorname{Spec} A$ olsun. $y$ üzerindeki lifin sonlu sayıda $x_1, \dots, x_r$ noktası vardır. Halkası, bu noktalardaki $F_1, \dots, F_r$ yerel halkalarının çarpımıdır ve
$$ \sum_{i = 1}^r e_i \, [\kappa(x_i) : \kappa(y)] = n , $$ {#eq:aff-degree}
eşitliği geçerlidir; burada $e_i \ge 1$, $F_i$ halkasının kendisi üzerinde bir modül olarak uzunluğudur.
:::

::: proof
$B \cong A^n$ olduğundan $F = B \otimes_A \kappa(y)$ halkası $\kappa(y)$ üzerinde $n$ boyutlu bir vektör uzayıdır. Demek ki bir Artin halkasıdır (@prop:nart-finite-algebra) ve sonlu sayıda $F_1, \dots, F_r$ yerel Artin halkasının çarpımıdır (@thm:nart-structure). Sonlu bir çarpımın spektrumu, spektrumların ayrık birleşimidir (@exr:aff-product) ve her $F_i$'nin yalnız bir asal ideali vardır. Demek ki noktalar $x_1, \dots, x_r$'dir ve $F_i$, $x_i$'deki yerel halkadır. $F_i$'nin bir bileşim serisinin $e_i$ adımı vardır ve her bölüm modülü $\kappa(x_i)$ kalan sınıfı cismine izomorftur. Demek ki $F_i$'nin $\kappa(y)$ üzerindeki boyutu $e_i[\kappa(x_i) : \kappa(y)]$'dir. Bu boyutların toplamı $n$'dir.
:::

$\mathbb{Z}[i]$ için $n = 2$'dir. Demek ki bir lif üç türden biridir: $e = 1$ ve derecesi $1$ olan iki nokta, $e = 1$ ve derecesi $2$ olan tek bir nokta ya da $e = 2$ ve derecesi $1$ olan tek bir nokta. @prop:ufd-gaussian-mod-p ve @thm:ufd-gaussian-primes gereğince birinci tür $4$ modülünde $p \equiv 1$ için, ikincisi $4$ modülünde $p \equiv 3$ için, üçüncüsü ise yalnızca $p = 2$ için ortaya çıkar.

## Bir lif ne zaman boştur

Önerme $B$'nin serbest olmasını gerektirir. Aksi hâlde @eq:aff-degree içindeki sayı liften life değişebilir. Bölüm 11, bu sıçramaların bazılarını yasaklayan düzlük koşulunu inceler.

::: example ex:aff-half-fibres (Bir noktayı ıskalayan bir eğri)
$B = \mathbb{Z}[x]/(2x - 1)$ olsun. $x$, $2$'nin bir tersi olduğundan bu halka $\mathbb{Z}[1/2]$'dir (@prop:lclz-away-quotient) ve $\operatorname{Spec} B \to \operatorname{Spec}\mathbb{Z}$, $D(2)$ açık kümesinin içermesidir. Bir $p > 2$ asalı üzerinde lifin halkası $\mathbb{F}_p$'dir, yani tek bir noktadır. $2$ üzerinde halka $\mathbb{F}_2[x]/(-1) = 0$'dır, dolayısıyla lif boş şemadır. Demek ki $\operatorname{Spec} B$, $\mathbb{Z}$ üzerindeki afin doğrunun kapalı bir alt kümesidir ve $\operatorname{Spec}\mathbb{Z}$'deki görüntüsü kapalı değildir.
:::

::: check chk:aff-fibres
1. $\operatorname{Spec}\mathbb{Z}[\sqrt{2}] \to \operatorname{Spec}\mathbb{Z}$'nin $2$, $3$ ve $7$ üzerindeki liflerini halkalarıyla birlikte bulun.
2. $k[t] \to k[x, y]/(xy - t)$ içerme olsun. Hangi $c \in k$ için $t = c$ üzerindeki lifin halkası bir tamlık bölgesidir?
3. $\operatorname{Spec}\mathbb{Z}/12 \to \operatorname{Spec}\mathbb{Z}$'nin $2$, $3$, $5$ ve $(0)$ üzerindeki lifini bulun. $\mathbb{Z}/12$, $\mathbb{Z}$ üzerinde serbest midir?
4. Hangi $A \to B$ halka homomorfizmaları için $\operatorname{Spec} B \to \operatorname{Spec} A$'nın bütün lifleri boştur?
:::
