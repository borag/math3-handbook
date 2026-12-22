---
title: Kontravaryant funktörler
source: content/F6-category-theory/02-functors/02-fnt-contravariant.md
source_hash: "b5b0d15c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bazı yapılar okların yönünü tersine çevirir. Bir $T \colon V \to W$ doğrusal dönüşümü, hedefin dualinden kaynağın dualine giden $T' \colon W^{*} \to V^{*}$ dual dönüşümünü verir. Kümeler arasındaki bir $f \colon X \to Y$ dönüşümü, $Y$'nin bir alt kümesini $X$'in bir alt kümesine geri çeker. Böyle bir kural, karşıt kategoriden çıkan bir funktördür.

## Tanım

::: definition def:fnt-contravariant (Kontravaryant funktör)
$\mathcal{C}$'den $\mathcal{D}$'ye bir **kontravaryant funktör** (contravariant functor), bir $F \colon \mathcal{C}^{\mathrm{op}} \to \mathcal{D}$ funktörüdür.
:::

::: lean def:fnt-contravariant
:::

Açık yazılırsa, kontravaryant funktör her $X$ nesnesine bir $F(X)$ nesnesi, $\mathcal{C}$'nin her $f \colon X \to Y$ morfizmasına da bir $F(f) \colon F(Y) \to F(X)$ morfizması karşılık getirir. Bunlar şu koşulu sağlar:
$$ F(1_X) = 1_{F(X)} , \qquad F(g \circ f) = F(f) \circ F(g) . $$
Bileşkenin sırası tersine döner, çünkü $\mathcal{C}$'deki $g \circ f$, $\mathcal{C}^{\mathrm{op}}$'ta $f \circ g$ olur. @def:fnt-functor anlamındaki bir funktöre, farkı vurgulamak istediğimizde kovaryant denir.

## Örnekler

::: example ex:fnt-contravariant (Kontravaryant funktörler)
1. *Dual uzay.* $K$ üzerindeki bir $V$ vektör uzayını dual uzayı $V^{*}$'a, bir $T \colon V \to W$ doğrusal dönüşümünü de dual dönüşümü $T' \colon W^{*} \to V^{*}$, $T'(\varphi) = \varphi \circ T$'ye gönderin (A2, @def:dual-map). O zaman $(S \circ T)'(\varphi) = \varphi \circ S \circ T = T'(S'(\varphi))$ olur, yani $(S \circ T)' = T' \circ S'$ ve $1_V' = 1_{V^{*}}$ bulunur. Bu, bir $\mathsf{Vect}_K^{\mathrm{op}} \to \mathsf{Vect}_K$ funktörüdür.
2. *Ters görüntü.* Bir $X$ kümesini $\mathcal{P}(X)$'e, bir $f \colon X \to Y$ dönüşümünü de $\mathcal{P}(Y) \to \mathcal{P}(X)$, $T \mapsto f^{-1}(T)$ dönüşümüne gönderin. $(g \circ f)^{-1}(T) = f^{-1}(g^{-1}(T))$ olduğundan bu, bir $\mathsf{Set}^{\mathrm{op}} \to \mathsf{Set}$ funktörüdür; kontravaryant kuvvet kümesi funktörü.
3. *Açık kümeler.* Bir $X$ uzayını, kapsama ile sıralanmış açık kümeler kümesine gönderin. Sürekli bir $f \colon X \to Y$ dönüşümü, $Y$'nin açık kümelerinden $X$'in açık kümelerine giden $U \mapsto f^{-1}(U)$ dönüşümünü verir ve bu dönüşüm monotondur. Bu, bir $\mathsf{Top}^{\mathrm{op}} \to \mathsf{Pos}$ funktörüdür.
4. *Bir uzay üzerindeki fonksiyonlar.* Bir $X$ uzayını, noktasal toplam ve çarpımla, $X \to \mathbb{R}$ sürekli fonksiyonlarının $C(X, \mathbb{R})$ halkasına gönderin. Sürekli bir $f \colon X \to Y$ dönüşümü, $C(Y, \mathbb{R}) \to C(X, \mathbb{R})$, $\varphi \mapsto \varphi \circ f$ dönüşümünü verir. $(\varphi \psi) \circ f = (\varphi \circ f)(\psi \circ f)$ olduğundan bu dönüşüm bir halka homomorfizmasıdır. Bu, bir $\mathsf{Top}^{\mathrm{op}} \to \mathsf{CRing}$ funktörüdür.
:::

Tabanlara göre yazıldığında dual dönüşümün matrisi devrik matristir. Yani madde 1 $(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$ der. A1 bunu elemanları hesaplayarak ispatlamıştı. @fig:fnt-dual bu tersine çevrilmeyi çiziyor. @fig:fnt-power-set iki kuvvet kümesi funktörünü tek bir dönüşüm üzerinde karşılaştırıyor: doğrudan görüntü ileri gider, ters görüntü geri gelir.

::: figure fig:fnt-dual {fig=f6-fnt-dual width=0.85}
Okları tersine çeviren bir funktör olarak dual uzay. Üstte: $A \colon U \to V$ ve $B \colon V \to W$ doğrusal dönüşümleri. Altta: dualleri $A' \colon V^{*} \to U^{*}$ ve $B' \colon W^{*} \to V^{*}$, ayrıca $(BA)' = A' B'$. Program, $\mathbb{Q}$ üzerinde bir $3 \times 2$ ve bir $2 \times 3$ matris için $(A' \varphi)(u) = \varphi(Au)$ tanımlayıcı özelliğini ve $(BA)^{\mathsf T} = A^{\mathsf T} B^{\mathsf T}$ yasasını kontrol eder.
:::

::: figure fig:fnt-power-set {fig=f6-fnt-power-set width=0.9}
$f(1) = f(2) = a$ ve $f(3) = b$ olan $f \colon \{1, 2, 3\} \to \{a, b\}$ dönüşümü üzerinde iki kuvvet kümesi funktörü. Doğrudan görüntü $\{1, 2\}$'yi $\{a\}$'ya, ters görüntü $\{b\}$'yi $\{3\}$'e gönderir. Program, en çok üç elemanlı kümeler arasındaki bütün dönüşümler için iki funktör yasasını da kontrol eder.
:::

Doğrudan görüntü ile ters görüntü, neleri koruduklarına göre ayrılır. Ters görüntü birleşimleri, kesişimleri ve tümleyenleri korur, doğrudan görüntü ise yalnızca birleşimleri korur. Bu yüzden $T \mapsto f^{-1}(T)$ bir Boole cebirleri homomorfizmasıdır, $S \mapsto f(S)$ ise değildir.

## Hom-funktörleri

Yerel olarak küçük bir kategorinin her nesnesi, $\mathsf{Set}$'e giden iki funktör verir; her türden bir tane.

::: definition def:fnt-hom-functors (Hom-funktörleri)
$\mathcal{C}$ yerel olarak küçük olsun ve $X$, $\mathcal{C}$'nin bir nesnesi olsun.

1. $\operatorname{Hom}(X, -) \colon \mathcal{C} \to \mathsf{Set}$ **hom-funktörü** (hom-functor), $Y$'yi $\operatorname{Hom}(X, Y)$'ye, $g \colon Y \to Y'$'yi de $h \mapsto g \circ h$ dönüşümüne gönderir.
2. $\operatorname{Hom}(-, X) \colon \mathcal{C}^{\mathrm{op}} \to \mathsf{Set}$ hom-funktörü, $Y$'yi $\operatorname{Hom}(Y, X)$'e, $f \colon Y' \to Y$'yi de $\operatorname{Hom}(Y, X)$'ten $\operatorname{Hom}(Y', X)$'e giden $h \mapsto h \circ f$ dönüşümüne gönderir.
:::

::: lean def:fnt-hom-functors
:::

Yasalar, $\mathcal{C}$'nin birleşme ve birim yasalarıdır: $(g' \circ g) \circ h = g' \circ (g \circ h)$ ve $1 \circ h = h$. Çizgi, değişkenin yerini gösterir.

Hom-funktörleri tanıdık funktörleri geri verir. $\mathsf{Set}$ içinde $\operatorname{Hom}(\{\ast\}, Y)$ ile $Y$ arasında birebir örten bir fonksiyon vardır. Bir alt kümenin gösterge fonksiyonu aracılığıyla $\operatorname{Hom}(Y, \{0, 1\})$ ile $\mathcal{P}(Y)$ arasında da birebir örten bir fonksiyon vardır. Bu ikinci fonksiyon altında $h \mapsto h \circ f$ ters görüntüdür. $\mathsf{Vect}_K$ içinde $\operatorname{Hom}(V, K)$ dual uzaydır ve $h \mapsto h \circ T$ dual dönüşümdür. $\mathsf{Grp}$ içinde $\operatorname{Hom}(\mathbb{Z}, G)$ ile $G$ arasında birebir örten bir fonksiyon vardır, çünkü $\mathbb{Z}$'den çıkan bir homomorfizma $1$'in görüntüsüyle belirlenir. Yani dual uzay, ters görüntü ve altta yatan küme, kılık değiştirmiş hom-funktörleridir. Bölüm 4, bir hom-funktörüne izomorf olan funktörleri inceler.

::: check chk:fnt-contravariant
1. $T \colon \mathbb{R}^2 \to \mathbb{R}^2$ dik açı kadar dönme olsun. $T'$'nin dual tabandaki matrisi nedir?
2. $f \colon \mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$ olsun. $3$'ün katları kümesinin $f$ altındaki ters görüntüsünü ve aynı kümenin doğrudan görüntüsünü hesaplayın.
3. $\mathsf{Set}$ içinde $\operatorname{Hom}(\{0, 1\}, Y)$'yi ve $g \colon Y \to Y'$ için $h \mapsto g \circ h$ dönüşümünü açıklayın.
:::
