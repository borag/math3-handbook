---
title: Alıştırmalar
source: content/F6-category-theory/02-functors/exercises.md
source_hash: "ad3fba72"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:fnt-forget-faithful {level=1}
$U \colon \mathsf{Grp} \to \mathsf{Set}$ unutkan funktörünün sadık olduğunu ve tam olmadığını gösterin. Nesneler üzerinde birebir midir, yani iki farklı grubun alttaki kümesi aynı olabilir mi?
:::

::: exercise exr:fnt-monotone {level=1}
$P$ ve $Q$ birer kategori olarak görülen kısmi sıralı kümeler olsun. Bir $P \to Q$ funktörünün bir $P \to Q$ monoton dönüşümüyle aynı şey olduğunu gösterin. Hangi monoton dönüşümler tam funktördür?
:::

::: exercise exr:fnt-mod-two {level=1}
Bir $A$ değişmeli grubu için $2A = \{2a : a \in A\}$ olsun. $A \mapsto A/2A$ kuralının bir $\mathsf{Ab} \to \mathsf{Ab}$ funktörü olduğunu gösterin: bir homomorfizmaya ne yaptığını söyleyin ve yasaları kontrol edin. Bu funktör $\mathbb{Z}$, $\mathbb{Z}/6$ ve $\mathbb{Z}/2 \times \mathbb{Z}/4$ için ne yapar?
:::

::: exercise exr:fnt-identity-constant {level=1}
$\mathcal{C}$ ve $\mathcal{D}$ birer kategori, $D$ de $\mathcal{D}$ içinde bir nesne olsun. $1_{\mathcal{C}}$ birim funktörü ve $D$ değerli sabit funktör için funktör yasalarını kontrol edin. Sabit funktör ne zaman sadıktır?
:::

::: exercise exr:fnt-split-mono {level=2}
$F \colon \mathcal{C} \to \mathcal{D}$ bir funktör ve $m$, $\mathcal{C}$ içinde parçalanan bir monomorfizma (@def:cat-split) olsun. $F(m)$'nin parçalanan monomorfizma olduğunu gösterin. Sonra tam ve sadık bir funktörün izomorfizmaları yansıttığını gösterin: $F(f)$ izomorfizma ise $f$ de izomorfizmadır.
:::

::: exercise exr:fnt-pi0 {level=2}
$\pi_0 \colon \mathsf{Top} \to \mathsf{Set}$ kuralının bir funktör olduğunu ayrıntılı gösterin: $\pi_0(f)$'nin iyi tanımlı olduğunu kontrol edin ve iki yasayı kontrol edin. Sonra $\pi_0$ yardımıyla, bir $L$ doğrusu için $\mathbb{R}^2$ ile $\mathbb{R}^2 \setminus L$'nin homeomorf olmadığını gösterin.
:::

::: exercise exr:fnt-discrete {level=2}
$\mathcal{I}$ bir ayrık kategori ve $F, G \colon \mathcal{I} \to \mathcal{D}$ iki funktör olsun. Her $\alpha_i \colon F(i) \to G(i)$ morfizma ailesinin bir doğal dönüşüm olduğunu gösterin. Sonra $\mathcal{I}$ iki nesneli ve $\mathcal{D} = \mathsf{Set}$ olsun. $F$'nin değerleri $\{0, 1\}$, $\{0\}$ ve $G$'nin değerleri $\{0, 1, 2\}$, $\{0, 1\}$ iken $F$'den $G$'ye doğal dönüşümleri sayın.
:::

::: exercise exr:fnt-singleton {level=2}
$\eta_X \colon X \to \mathcal{P}(X)$ tek elemanlı küme dönüşümlerinin, $1_{\mathsf{Set}}$'den kovaryant kuvvet kümesi funktörüne doğal olduğunu gösterin. Sonra ters yönde, $\mathcal{P}$'den $1_{\mathsf{Set}}$'ye bir doğal dönüşümün olmadığını gösterin. (Boş kümeye bakın.)
:::

::: exercise exr:fnt-ab-full {level=2}
$\mathsf{Ab} \to \mathsf{Grp}$ içerme funktörünün tam ve sadık olduğunu gösterin. $\mathsf{CRing} \to \mathsf{Ring}$ unutkan funktörü tam mıdır? $\mathsf{Ring} \to \mathsf{Ab}$ unutkan funktörü tam mıdır?
:::

::: exercise exr:fnt-count-nats {level=2 compute=true}
$F \colon \mathsf{2} \to \mathsf{FinSet}$, $0$'ı $\{0, 1, 2\}$'ye, $1$'i $\{0, 1\}$'e ve $0 \to 1$ okunu, $u(0) = u(1) = 0$ ve $u(2) = 1$ olan $u$ dönüşümüne göndersin. $G$, $0$'ı ve $1$'i $\{0, 1\}$'e, oku da birim dönüşüme göndersin.

1. $F$'den $G$'ye doğal dönüşümleri listeleyin. Bir doğal dönüşüm, $G(u) \circ a_0 = a_1 \circ u$ koşulunu sağlayan $a_0$, $a_1$ dönüşüm çiftidir.
2. $F$'den $F$'ye doğal dönüşümleri, $a_1$'e göre ayırarak elle sayın.
3. İki cevabı da `functors` paketinin `SetNats` fonksiyonuyla kontrol edin.
:::

::: exercise exr:fnt-lean-iso {level=2 lean=true}
Mathlib içinde bir `F : C ⥤ D` funktörü bir `f` morfizmasına `F.map f` olarak etki eder ve yasalar `F.map_id` ile `F.map_comp`'dir. @prop:fnt-preserves-iso önermesinin bir yarısını ispatlayın:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C D : Type*} [Category C] [Category D] (F : C ⥤ D) {X Y : C} (f : X ⟶ Y) [IsIso f] :
    F.map f ≫ F.map (inv f) = 𝟙 (F.obj X) := by
  sorry
```

Sonra diğer yarıyı `F.map (inv f) ≫ F.map f` ile yazıp ispatlayın. Mathlib önermenin tamamını `Functor.map_isIso` olarak içerir.
:::

::: lean exr:fnt-lean-iso
:::

::: exercise exr:fnt-no-dual-fields {level=3}
$K$, $3$'ten çok elemanlı bir cisim olsun. @thm:fnt-no-natural-dual teoremini $\mathbb{Q}$ yerine $K$ üzerinde ispatlayın: $c \neq 0$ ve $c^2 \neq 1$ olan bir $c \in K$ bulunduğunu gösterin ve $K$'nin $x \mapsto cx$ dönüşümünü kullanın. İspat $K$'nin büyüklüğünü nerede kullanır?
:::

::: exercise exr:fnt-mono-components {level=3}
$\alpha \colon F \Rightarrow G$, $[\mathcal{C}, \mathcal{D}]$ içinde bir morfizma olsun ve her $\alpha_X$ bileşeni $\mathcal{D}$ içinde bir monomorfizma olsun. $\alpha$'nın $[\mathcal{C}, \mathcal{D}]$ içinde bir monomorfizma olduğunu gösterin. Sonra epimorfizmalar için dual önermeyi yazıp ispatlayın.
:::

::: exercise exr:fnt-whiskering {level=3}
$F, G \colon \mathcal{C} \to \mathcal{D}$ için $\alpha \colon F \Rightarrow G$ ve $H, K \colon \mathcal{D} \to \mathcal{E}$ için $\beta \colon H \Rightarrow K$ olsun.

1. $\beta \ast \alpha = K\alpha \circ \beta F = \beta G \circ H\alpha$ olduğunu gösterin.
2. $\beta \ast \alpha$'nın doğal olduğunu gösterin.
3. Madde 1'den ve $\delta$'nın doğallığından, iki tarafı da kılçıklamalarla yazarak @thm:fnt-interchange teoremini çıkarın.
:::

::: exercise exr:fnt-transpose-inverse {level=3}
$n \ge 1$ olsun ve $\mathrm{GL}_n \colon \mathsf{CRing} \to \mathsf{Grp}$ funktörünü düşünün.

1. @prop:fnt-determinant önermesini $n = 2$ için elemanlarla hesaplayarak ispatlayın.
2. $A \mapsto (A^{\mathsf T})^{-1}$ dönüşümlerinin $\mathrm{GL}_n$'den kendisine bir doğal izomorfizma oluşturduğunu gösterin.
3. $n \ge 2$ ve $R \neq 0$ iken $A \mapsto A^{\mathsf T}$ dönüşümlerinin grup homomorfizması olmadığını, dolayısıyla $\mathrm{GL}_n$'den kendisine bir doğal dönüşümün bileşenleri olmadığını gösterin.
:::

::: exercise exr:fnt-identity-nats {level=3}
1. $n \in \mathbb{Z}$ olsun. $a \mapsto na$ dönüşümlerinin $\mathsf{Ab}$'nin birim funktöründen kendisine bir doğal dönüşüm oluşturduğunu gösterin.
2. $\mathsf{Ab}$'nin birim funktöründen kendisine her $\alpha$ doğal dönüşümünün $n = \alpha_{\mathbb{Z}}(1)$ ile bu biçimde olduğunu gösterin. ($1$'i $a$'ya götüren $\mathbb{Z} \to A$ homomorfizmasını kullanın.)
3. $\mathsf{Grp}$ içinde aynı savın yalnızca $g \mapsto g^n$ dönüşümlerini bıraktığını gösterin. $g \mapsto g^n$ dönüşümünün yalnızca $n = 0$ ve $n = 1$ için her grubun bir homomorfizması olduğunu gösterin. ($a$ ve $b$ üzerindeki serbest grupta $(ab)^n$ ile $a^n b^n$'yi karşılaştırın.) Hangi $n$ için $S_3$'ün bir homomorfizmasıdır?
:::

::: exercise exr:fnt-character-dual {level=4 source=eilenbergmaclane1945}
Eilenberg ve Mac Lane'in doğal izomorfizma için ilk örnekleri arasında, dual uzay yerine karakter grubuyla verilen grup örnekleri vardır [@eilenbergmaclane1945]. Sonlu bir değişmeli grup $A$ için $\widehat{A} = \operatorname{Hom}(A, \mathbb{Q}/\mathbb{Z})$ olsun; bu, noktasal toplamla bir değişmeli gruptur.

1. $A \mapsto \widehat{A}$ kuralının sonlu değişmeli gruplardan kendilerine bir kontravaryant funktör olduğunu gösterin.
2. $A \to \widehat{\widehat{A}}$, $a \mapsto (\chi \mapsto \chi(a))$ dönüşümlerinin birim funktörden bir doğal dönüşüm oluşturduğunu gösterin. Devirli bir grup için $\widehat{A}$'yı hesaplayıp A3, Bölüm 8'i kullanarak her birinin izomorfizma olduğunu gösterin.
3. @thm:fnt-no-natural-dual teoremindeki gibi, hiçbir $A \to \widehat{A}$ izomorfizma ailesinin sonlu değişmeli grupların izomorfizmalarına göre doğal olmadığını gösterin. ($\mathbb{Z}/5$ ve $x \mapsto 2x$'i kullanın.)
:::

::: exercise exr:fnt-center-category {level=4 source=maclane1998}
Bir $\mathcal{C}$ kategorisinin merkezi, $1_{\mathcal{C}}$'den $1_{\mathcal{C}}$'ye doğal dönüşümlerin sınıfıdır [@maclane1998].

1. Merkezin dikey bileşke altında bir monoid ve değişmeli olduğunu gösterin. (Dört funktörün de $1_{\mathcal{C}}$ olduğu @thm:fnt-interchange teoremini kullanın.)
2. $\mathsf{B}G$'nin merkezinin $G$ grubunun merkezi olduğunu gösterin.
3. $R$ değişmeli bir halka olsun. @exr:fnt-identity-nats alıştırmasındaki gibi, $R$'nin bir elemanıyla çarpma yoluyla $\mathsf{Mod}_R$'nin merkezi ile $R$ arasında birebir örten bir fonksiyon bulunduğunu gösterin.
:::

## Konuşalım

- Eilenberg ve Mac Lane, kategorileri funktörleri tanımlamak için, funktörleri de doğal dönüşümleri tanımlamak için tanımladıklarını söylemişti. @thm:fnt-double-dual teoremindeki ikinci dual örneğinin bütün teorisi kurmak için yeterli bir neden olup olmadığını bir arkadaşınızla tartışın.
- A2'de $V \to V^{*}$ izomorfizmasının “tabana bağlı” olduğu söylenmişti. @thm:fnt-no-natural-dual ise bunun doğal olmadığını söyler. Bunlar aynı önerme midir? Bir seçime bağlı olan ama yine de doğal olan bir dönüşüm örneği bulun.
- $\pi_0$ funktörünü, yol bileşenlerini bilen ama kategorileri bilmeyen birine öğretin. Önce ondan çemberin ve doğrunun homeomorf olmadığını ispatlamasını isteyin. Sonra @prop:fnt-preserves-iso önermesinin, bir noktası çıkarılmış iki uzayın $\pi_0$'ına uygulanınca aynı işi nasıl gördüğünü gösterin.
- Bir grup etkisi, bir $\mathsf{B}G \to \mathsf{Set}$ funktörüdür. A3, Bölüm 4'teki yörüngeler, sabitleyenler ve sabit noktalar gibi kavramlardan hangilerinin yalnızca funktörler ve doğal dönüşümlerle ifade edilebileceğini tartışın.
- Küçük bir proje: mertebesi en çok $8$ olan grupları `functors` paketiyle kurun. Her $G$ grubu için $\mathsf{B}G$'nin birim funktöründen kendisine doğal dönüşümleri sayın ve merkezin mertebesiyle karşılaştırın.
