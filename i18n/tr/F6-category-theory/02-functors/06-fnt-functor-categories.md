---
title: Funktör kategorileri
source: content/F6-category-theory/02-functors/06-fnt-functor-categories.md
source_hash: "01614dbc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğal dönüşümlerin bileşkesi alınabilir ve her funktörün bir birim dönüşümü vardır. Bu yüzden $\mathcal{C}$'den $\mathcal{D}$'ye giden funktörler bir kategorinin nesneleridir. Doğal dönüşümlerin bileşkesi ikinci bir biçimde de alınır: arka arkaya gelen iki funktör boyunca. İki biçim, değiş tokuş kuralı sayesinde uyuşur.

## Dikey bileşke

$F, G, H \colon \mathcal{C} \to \mathcal{D}$ birer funktör olsun, $\alpha \colon F \Rightarrow G$ ve $\beta \colon G \Rightarrow H$ de doğal dönüşümler olsun. Bunların $\beta \circ \alpha \colon F \Rightarrow H$ dikey bileşkesinin bileşenleri $(\beta \circ \alpha)_X = \beta_X \circ \alpha_X$ olur. Bu dönüşüm doğaldır: $f \colon X \to Y$ için, önce $\beta$'nın karesi, sonra $\alpha$'nın karesi kullanılarak şu eşitlik elde edilir:
$$ H(f) \circ \beta_X \circ \alpha_X = \beta_Y \circ G(f) \circ \alpha_X = \beta_Y \circ \alpha_Y \circ F(f) , $$
$1_F$ birim dönüşümünün bileşenleri $1_{F(X)}$ morfizmalarıdır.

::: definition def:fnt-functor-category (Funktör kategorisi)
$\mathcal{C}$ küçük, $\mathcal{D}$ yerel olarak küçük olsun. $[\mathcal{C}, \mathcal{D}]$ **funktör kategorisi**nin (functor category) nesneleri $\mathcal{C} \to \mathcal{D}$ funktörleridir, morfizmaları doğal dönüşümlerdir. Bileşke dikey bileşke, birimler birim dönüşümlerdir.
:::

::: lean def:fnt-functor-category
:::

Bir kategorinin yasaları bileşen bileşen sağlanır, çünkü $\mathcal{D}$'de sağlanırlar. Büyüklük koşulları her hom-kümesini bir küme yapar. Bir doğal dönüşüm, $\mathcal{C}$'nin nesneler kümesiyle indekslenmiş bir morfizma ailesidir. Bu yüzden $F$'den $G$'ye dönüşümler, $\mathcal{D}(F(X), G(X))$ kümelerinin çarpımının bir alt kümesini oluşturur. @thm:fnt-componentwise-iso gereğince $[\mathcal{C}, \mathcal{D}]$'nin izomorfizmaları doğal izomorfizmalardır.

::: example ex:fnt-functor-categories (Funktör kategorileri)
1. $[\mathsf{B}G, \mathsf{Set}]$. Nesneler, @prop:fnt-actions gereğince $G$'nin kümeler üzerindeki etkileridir. $X$ ve $Y$ üzerindeki iki etki arasındaki bir $\alpha$ doğal dönüşümünün tek bir bileşeni vardır: $\alpha \colon X \to Y$ dönüşümü. $g$ için doğallık karesi $\alpha(g \cdot x) = g \cdot \alpha(x)$ der. Demek ki morfizmalar eşdeğişken dönüşümlerdir ve $[\mathsf{B}G, \mathsf{Set}]$, $G$-kümeleri kategorisidir.
2. $[\mathsf{2}, \mathsf{Set}]$. Bir nesne, bir $f \colon X_0 \to X_1$ dönüşümüdür. $f$'den $g \colon Y_0 \to Y_1$'e bir morfizma, $g \circ a_0 = a_1 \circ f$ olan $a_0 \colon X_0 \to Y_0$ ve $a_1 \colon X_1 \to Y_1$ dönüşüm çiftidir, yani değişmeli bir karedir. Bu, $\mathsf{Set}$'in oklarının kategorisidir.
3. Ayrık bir $\mathcal{I}$ kategorisi için $[\mathcal{I}, \mathcal{D}]$. Bir funktör, $(D_i)_{i \in \mathcal{I}}$ nesne ailesidir. Bir doğal dönüşüm ise $D_i \to E_i$ morfizmalarından oluşan herhangi bir ailedir, çünkü kontrol edilecek kare yoktur. Demek ki $[\mathcal{I}, \mathcal{D}]$, $\mathcal{D}$'nin kopyalarının bir çarpımıdır.
4. $[\mathsf{1}, \mathcal{D}]$, $\mathcal{D}$'ye izomorftur: $\mathsf{1}$'den çıkan bir funktör bir nesne seçer, bir doğal dönüşüm de bir morfizma.
:::

Paketin `SetNats` fonksiyonu, iki funktör arasında $[\mathcal{C}, \mathsf{FinSet}]$'in morfizmalarını sayar. $0 \to 1$ okunu, $3$ elemanlı bir kümeden $2$ elemanlı bir kümeye giden, örten ve iki noktayı birleştiren dönüşüme götüren $F \colon \mathsf{2} \to \mathsf{FinSet}$ funktörü için, $F$'den $F$'ye $15$ doğal dönüşüm bulur. @exr:fnt-count-nats alıştırmasında bunları elle bulmanız istenir.

## Yatay bileşke

Şimdi iki funktörü arka arkaya koyalım. $\alpha \colon F \Rightarrow G$ olan $F, G \colon \mathcal{C} \to \mathcal{D}$ ve $\beta \colon H \Rightarrow K$ olan $H, K \colon \mathcal{D} \to \mathcal{E}$ alın. $H \circ F$ ve $K \circ G$ bileşkeleri $\mathcal{C}$'den $\mathcal{E}$'ye gider ve $HF(X)$'ten $KG(X)$'e iki yol vardır:
$$ K(\alpha_X) \circ \beta_{F(X)} = \beta_{G(X)} \circ H(\alpha_X) . $$
İkisi uyuşur, çünkü bu eşitlik, $\beta$'nın $\alpha_X \colon F(X) \to G(X)$ morfizması için doğallık karesidir.

::: definition def:fnt-horizontal (Yatay bileşke)
$\alpha \colon F \Rightarrow G$ ve $\beta \colon H \Rightarrow K$ dönüşümlerinin **yatay bileşke**si (horizontal composition), bileşenleri $(\beta \ast \alpha)_X = K(\alpha_X) \circ \beta_{F(X)}$ olan $\beta \ast \alpha \colon H \circ F \Rightarrow K \circ G$ doğal dönüşümüdür.
:::

::: lean def:fnt-horizontal
:::

Bu dönüşüm doğaldır: $f \colon X \to Y$ için $\beta \ast \alpha$'nın karesi, $K$ altındaki $\alpha$ karesine ve $F(f)$ üzerindeki $\beta$ karesine ayrılır. İki özel durumun kendi adları vardır. Bir $H$ funktörü ve $\alpha \colon F \Rightarrow G$ için $H\alpha = 1_H \ast \alpha$ kılçıklamasının bileşenleri $H(\alpha_X)$'tir. $\beta \colon H \Rightarrow K$ ve bir $F$ funktörü için $\beta F = \beta \ast 1_F$ kılçıklamasının bileşenleri $\beta_{F(X)}$'tir. Tanım $\beta \ast \alpha = K\alpha \circ \beta F$ der.

::: example ex:fnt-horizontal (Yatay bileşkeler)
Bir $G$ grubu için $\mathcal{D} = \mathcal{E} = \mathsf{B}G$ olsun. Bir $\mathsf{B}G \to \mathsf{B}G$ funktörü, $G$'nin bir endomorfizmasıdır. Bunlardan ikisi arasındaki bir $c \colon \chi \Rightarrow \omega$ doğal dönüşümü, her $g$ için $\omega(g) c = c \chi(g)$ olan bir $c$ elemanıdır. $\mathcal{C} = \mathsf{1}$ olsun. Bir $\mathsf{1} \to \mathsf{B}G$ funktörü tek nesneyi seçer ve bunlardan ikisi arasındaki bir doğal dönüşüm, herhangi bir $a \in G$ elemanıdır. $a$ ile $c$'nin yatay bileşkesi $\omega(a) c$'dir ve bu $c \chi(a)$'ya eşittir.
:::

## Değiş tokuş kuralı

Bir karedeki dört doğal dönüşümün bileşkesi iki sırayla alınabilir. @fig:fnt-interchange bunları çizer.

::: figure fig:fnt-interchange {fig=f6-fnt-interchange width=0.85}
$\alpha \colon F \Rightarrow G$ ve $\beta \colon G \Rightarrow H$ olan üç funktör $F, G, H \colon \mathcal{C} \to \mathcal{D}$ ile $\gamma \colon I \Rightarrow J$ ve $\delta \colon J \Rightarrow K$ olan üç funktör $I, J, K \colon \mathcal{D} \to \mathcal{E}$. Program, değiş tokuş kuralını @ex:fnt-horizontal örneğindeki durumda $S_3$ grubu için kontrol eder: tüm $\alpha$ ve $\beta$ için ve $S_3$'ün beş endomorfizması arasındaki tüm $\gamma$ ve $\delta$ için, $2412$ durum.
:::

::: theorem thm:fnt-interchange (Değiş tokuş kuralı)
@fig:fnt-interchange içindeki durumda şu eşitlik geçerlidir:
$$ (\delta \circ \gamma) \ast (\beta \circ \alpha) = (\delta \ast \beta) \circ (\gamma \ast \alpha) . $$
:::

::: proof
İki taraf da $I \circ F$'den $K \circ H$'ye gider. Bir $X$ nesnesinde sol taraf şudur:
$$ K(\beta_X \circ \alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} = K(\beta_X) \circ K(\alpha_X) \circ \delta_{F(X)} \circ \gamma_{F(X)} . $$
Sağ taraf $K(\beta_X) \circ \delta_{G(X)} \circ J(\alpha_X) \circ \gamma_{F(X)}$'tir. $\delta$'nın $\alpha_X$ için doğallık karesi $K(\alpha_X) \circ \delta_{F(X)} = \delta_{G(X)} \circ J(\alpha_X)$ olduğundan iki taraf eşittir.
:::

::: lean thm:fnt-interchange
:::

Yasa şunu söyler: funktörlerden ve doğal dönüşümlerden oluşan bir diyagramın parçalarının bileşkesi hangi sırayla alınırsa alınsın, tek bir bileşkesi vardır. Kategoriler, funktörler ve doğal dönüşümler üç düzeyli bir yapı, yani bir 2-kategori oluşturur. Bölüm 13 bu yapıyla Mathlib içinde yeniden karşılaşır.

::: check chk:fnt-functor-categories
1. $[\mathsf{B}(\mathbb{Z}/2), \mathsf{Set}]$ kategorisinin nesnelerini ve morfizmalarını anlatın.
2. $[\mathsf{2}, \mathsf{Set}]$ içinde $(a_0, a_1)$ morfizması ne zaman bir izomorfizmadır?
3. $\alpha \colon F \Rightarrow G$ ve $H$ bir funktör olsun. $H\alpha$'nın $X$'teki bileşenini yazın ve $H\alpha$'nın doğal olduğunu kontrol edin.
:::
