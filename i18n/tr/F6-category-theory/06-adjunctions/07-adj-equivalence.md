---
title: Eşlenik denklikler
source: content/F6-category-theory/06-adjunctions/07-adj-equivalence.md
source_hash: "5fbf4536"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir kategori denkliğinin (@def:eqv-equivalence) iki doğal izomorfizması vardır: $\eta \colon 1 \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1$. Bunları birbirine bağlayan hiçbir koşul yoktur. Bu dönüşümler, bir eşlenikliğin birimi ve kobirimi ile aynı biçimdedir. Bu kısım, $\varepsilon$'u her zaman üçgen özdeşlikleri sağlanacak biçimde değiştirebileceğimizi ve her eşlenikliğin bir denklik içerdiğini gösterir.

::: definition def:adj-adjoint-equivalence (Eşlenik denklik)
$\mathcal{C}$ ile $\mathcal{D}$ arasındaki **eşlenik denklik** (adjoint equivalence), $F \colon \mathcal{C} \to \mathcal{D}$ olmak üzere, birimi $\eta$ ve kobirimi $\varepsilon$ doğal izomorfizma olan bir $F \dashv G$ eşlenikliğidir.
:::

::: lean def:adj-adjoint-equivalence
:::

Eşlenik denklik, üçgen özdeşliklerini ek koşul olarak taşıyan bir kategori denkliğidir. Üçgen özdeşliklerinin tersini alırsak $F(\eta_X)^{-1} \circ \varepsilon_{F(X)}^{-1} = 1$ ve $\eta_{G(Y)}^{-1} \circ G(\varepsilon_Y)^{-1} = 1$ elde ederiz. Bunlar, birimi $\varepsilon^{-1} \colon 1 \Rightarrow F \circ G$ ve kobirimi $\eta^{-1} \colon G \circ F \Rightarrow 1$ olan eşlenikliğin üçgen özdeşlikleridir. Demek ki bir eşlenik denklikte $G \dashv F$ de geçerlidir.

::: theorem thm:adj-adjoint-equivalence (Her denklik bir eşlenik denkliktir)
$F \colon \mathcal{C} \to \mathcal{D}$ ve $G \colon \mathcal{D} \to \mathcal{C}$, $\eta \colon 1 \Rightarrow G \circ F$ ve $\varepsilon \colon F \circ G \Rightarrow 1$ doğal izomorfizmalarıyla verilen bir kategori denkliği olsun. O zaman, $\eta$ ve $\varepsilon'$ bir $F \dashv G$ eşlenikliğinin birimi ve kobirimi olacak biçimde tek bir $\varepsilon' \colon F \circ G \Rightarrow 1$ doğal dönüşümü vardır. Bu $\varepsilon'$ bir doğal izomorfizmadır, dolayısıyla $F \dashv G$ bir eşlenik denkliktir ve $G \dashv F$ de geçerlidir.
:::

::: proof
$G$ funktörü, ters denkliği $F$ ve doğal izomorfizmaları $\varepsilon^{-1}$ ile $\eta^{-1}$ olan bir denkliğin parçasıdır. Dolayısıyla @thm:eqv-criterion gereğince $G$ tam sadıktır.

$X$, $\mathcal{C}$'nin bir nesnesi olsun. $(F(X), \eta_X)$ ikilisinin $X$'ten $G$'ye bir evrensel ok olduğunu gösterelim. $f \colon X \to G(Y)$ verilsin. Bir $h \colon F(X) \to Y$ morfizması için $G(h) \circ \eta_X = f$ olması ancak ve ancak $G(h) = f \circ \eta_X^{-1}$ ise mümkündür. $G$ tam sadık olduğundan bu özelliği sağlayan tek bir $h$ vardır.

@thm:adj-universal-arrows gereğince $\eta_X$ evrensel okları, $G$'nin birimi $\eta$ olan bir sol eşleniğini verir. Bu eşleniğin funktörü, $\eta$'yı doğal yapan tek funktördür. Verilen $F$ funktörü $\eta$'yı doğal yaptığından sol eşlenik $F$'dir. $\varepsilon'$ bu eşlenikliğin kobirimi olsun. @thm:adj-unit-counit gereğince kobirim $\varphi(h) = G(h) \circ \eta_X$ birebir örten fonksiyonuyla belirlenir, dolayısıyla tektir. $G$ tam sadık olduğundan @thm:adj-reflective gereğince $\varepsilon'$ bir doğal izomorfizmadır. Teoremden önceki açıklama gereğince $G \dashv F$ de geçerlidir.
:::

::: lean thm:adj-adjoint-equivalence
:::

Özel olarak, $F$'nin bir ters denkliği hem $F$'nin sol eşleniği hem de sağ eşleniğidir. @thm:adj-unique gereğince bu, bir doğal izomorfizma farkıyla tektir. İşte üç örnek.

1. *Matrisler.* @thm:eqv-mat-vect içinde $G(V) = \dim V$ ve $\varepsilon_V \colon K^n \to V$ dönüşümü standart tabanı $V$'nin seçilen tabanına gönderir. Burada $G \circ M = 1$ olur ve $\eta = 1$ için üçgen özdeşlikleri sağlanır. $K^n$'nin seçilen tabanı standart tabandır, dolayısıyla $\varepsilon_{K^n} = 1$ olur ve bu birinci özdeşliktir. İkinci özdeşlik için, $G(\varepsilon_V)$ matrisi $\varepsilon_V$'nin standart taban ile seçilen tabandaki matrisidir ve bu matris birim matristir. Demek ki bu denklik zaten bir eşlenik denkliktir.
2. *Ön sıralamalar.* @ex:eqv-preorder içinde kategoriler ön sıralamadır, her diyagram değişmelidir ve üçgen özdeşlikleri her seçim için sağlanır. Dolayısıyla ön sıralamaların her denkliği bir eşlenik denkliktir. @sec:adj-galois içindeki Galois bağlantılarında da durum böyledir.
3. *Sonlu kümeler.* $\mathsf{FinOrd}$, $\mathsf{FinSet}$'in $\{1, \dots, n\}$ kümelerinden oluşan tam alt kategorisi olsun. $I$ içerme funktörü bir denkliktir. $n$ elemanlı her sonlu $X$ kümesi için bir $\beta_X \colon X \to \{1, \dots, n\}$ birebir örten fonksiyonu seçin; $X$, $\mathsf{FinOrd}$ içindeyse $\beta_X = 1$ olsun. O zaman $R(f) = \beta_Y \circ f \circ \beta_X^{-1}$ ile $R(X) = \{1, \dots, n\}$ bir ters denkliktir ve $\beta$, kobirimi birim doğal dönüşüm olan bir $R \dashv I$ eşlenik denkliğinin birimidir.

## Her eşlenikliğin içinde bir denklik vardır

Birimi ve kobirimi izomorfizma olmayan bir eşlenikliğin içinde de yine bir denklik bulunur. Birimin ve kobirimin izomorfizma olduğu nesneler, birbirine denk iki kategori oluşturur.

::: proposition prop:adj-fixed (Bir eşlenikliğin sabit nesneleri) {lean="none: this library has only one step of the proof, not the equivalence of the two full subcategories"}
$F \dashv G$, $F \colon \mathcal{C} \to \mathcal{D}$ olan, birimi $\eta$ ve kobirimi $\varepsilon$ olan bir eşleniklik olsun. $\mathcal{C}_1$, $\mathcal{C}$'nin $\eta_X$'in izomorfizma olduğu $X$ nesnelerinden oluşan tam alt kategorisi, $\mathcal{D}_1$ ise $\mathcal{D}$'nin $\varepsilon_Y$'nin izomorfizma olduğu $Y$ nesnelerinden oluşan tam alt kategorisi olsun. O zaman $F$, $\mathcal{C}_1$'i $\mathcal{D}_1$'in içine, $G$ ise $\mathcal{D}_1$'i $\mathcal{C}_1$'in içine gönderir. $F$ ve $G$'nin kısıtlamaları bir $\mathcal{C}_1 \simeq \mathcal{D}_1$ eşlenik denkliğini oluşturur.
:::

::: proof
$X$, $\mathcal{C}_1$ içinde olsun. Birinci üçgen özdeşliği $\varepsilon_{F(X)} \circ F(\eta_X) = 1_{F(X)}$ der. $F(\eta_X)$ bir izomorfizma olduğundan $\varepsilon_{F(X)} = F(\eta_X)^{-1}$ de bir izomorfizmadır, dolayısıyla $F(X)$, $\mathcal{D}_1$ içindedir. Aynı biçimde ikinci üçgen özdeşliği, $\mathcal{D}_1$ içindeki $Y$ için $\eta_{G(Y)} = G(\varepsilon_Y)^{-1}$ verir, dolayısıyla $G(Y)$, $\mathcal{C}_1$ içindedir. $\eta$'nın ve $\varepsilon$'un kısıtlamaları, kısıtlanmış funktörler arasında doğal izomorfizmalardır ve üçgen özdeşliklerini sağlarlar, çünkü bu özdeşlikler $\mathcal{C}$ ve $\mathcal{D}$ içinde geçerlidir. Dolayısıyla bir eşlenik denklik oluştururlar.
:::

Bir Galois bağlantısı için @prop:adj-galois-closure daha fazlasını söyler: her $f(x)$ elemanı $\mathcal{D}_1$ içindedir ve her $g(y)$ elemanı $\mathcal{C}_1$ içindedir. Bir fonksiyonun görüntüleri için $\mathcal{C}_1$, liflerin birleşimlerinin kümesidir ve $\mathcal{D}_1$, görüntünün alt kümelerinin kümesidir; bunu @fig:adj-galois içinde görürsünüz. Cebirsel kapalı bir cisim üzerindeki polinomların sıfır kümeleri ve sıfırlayan idealleri için $\mathcal{C}_1$, polinom kümelerinin sıfır kümelerinden oluşur. Hilbert'in sıfır yeri teoremi (Nullstellensatz), $\mathcal{D}_1$'in radikal ideallerden oluştuğunu söyler. Yansıtıcı bir alt kategori için $\varepsilon$ her yerde bir izomorfizmadır ve $\mathcal{C}_1$, $\mathcal{A}$'nın nesnelerine izomorf olan nesnelerin tam alt kategorisidir. Değişmelileştirme için $\mathcal{C}_1$ değişmeli grupları içerir.

## Skalerlerin genişletilmesi ve kısıtlanması {#sec:adj-link-a6 link=A6}

Bu kısım bölümü A6'ya bağlar ve kitabın geri kalanı ona dayanmaz. $\varphi \colon R \to S$ değişmeli halkaların bir homomorfizması olsun. Bir $S$-modülü $N$, $r n = \varphi(r) n$ ile bir $R$-modülüdür; buna $N$'nin [[restriction-of-scalars|skalerlerin kısıtlanması]] denir ve $\varphi^\ast N$ ile gösterilir. Bir $S$-doğrusal dönüşüm de $R$-doğrusaldır. Böylece $\varphi^\ast$, $S$-modüllerinden $R$-modüllerine bir funktördür. Sol eşleniği, A6'daki @def:tnsm-extension-of-scalars tanımındaki [[extension-of-scalars|skalerlerin genişletilmesi]] olan $M \mapsto S \otimes_R M$ funktörüdür.

Bir $R$-modülü $M$ ve bir $S$-modülü $N$ için birebir örten fonksiyon şudur:
$$ \operatorname{Hom}_S(S \otimes_R M, N) \to \operatorname{Hom}_R(M, \varphi^\ast N) , \qquad h \mapsto (m \mapsto h(1 \otimes m)) . $$
Tersi, bir $R$-doğrusal $g$ dönüşümünü $s \otimes m \mapsto s g(m)$ dönüşümüne gönderir. $(s, m) \mapsto s g(m)$ $R$-çift doğrusal olduğundan bu dönüşüm @thm:tnsm-universal gereğince vardır ve $S$-doğrusaldır. Saf tensörler $s \otimes m = s (1 \otimes m)$, $S \otimes_R M$'yi ürettiğinden (@sec:tnsm-construction) iki dönüşüm birbirinin tersidir. Birim $m \mapsto 1 \otimes m$ dönüşümüdür ve $S \otimes_R N \to N$ kobirimi $s \otimes n \mapsto s n$ dönüşümüdür. $R = S$ ve $\varphi = 1$ için kobirim, @prop:tnsm-unit içindeki $R \otimes_R N \cong N$ izomorfizmasıdır.

$\varphi \colon \mathbb{Z} \to \mathbb{Q}$ için $M \to \mathbb{Q} \otimes_{\mathbb{Z}} M$ birimi $M$'nin burulmasını yok eder. Bir $\mathbb{Q}$-vektör uzayında burulma yoktur, dolayısıyla bu, @sec:adj-reflective içindeki burulmasız gruplara yansımayla uyuşur; üstüne, her $n \ne 0$ ile çarpmayı tersinir yapan ikinci bir adım gelir. $\mathbb{Q} \otimes_{\mathbb{Z}} N \to N$ kobirimi her $\mathbb{Q}$-vektör uzayı $N$ için bir izomorfizmadır, dolayısıyla $\mathbb{Z} \to \mathbb{Q}$ boyunca skalerlerin kısıtlanması @thm:adj-reflective gereğince tam sadıktır. $\mathbb{Q}$-vektör uzayları $\mathsf{Ab}$'nin yansıtıcı bir alt kategorisini oluşturur. Baz değişimi bir sol eşlenik olduğundan @thm:adj-preserves-limits gereğince direkt toplamlar ve koçekirdekler gibi kolimitleri korur. Bu, baz değişiminin koçekirdekleri koruduğunun ikinci bir ispatını verir (A6, @thm:tnsm-right-exact).

::: check chk:adj-equivalence
1. @fig:adj-galois içindeki gibi $f \colon \{1, 2, 3\} \to \{a, b, c\}$ için $F \dashv G$, $f_\ast \dashv f^\ast$ eşlenikliği olsun. @prop:adj-fixed içindeki $\mathcal{C}_1$ ve $\mathcal{D}_1$'in nesnelerini listeleyin.
2. Kümeler ile uzaylar arasındaki $D \dashv U$ eşlenikliği için $\mathcal{C}_1$ ve $\mathcal{D}_1$ nelerdir?
3. $X$, $\mathsf{FinOrd}$ içinde olmayan $2$ elemanlı bir küme olsun. Yukarıdaki 3. örnekte $\beta_X$ için kaç seçim vardır ve her biri bir eşlenik denklik verir mi?
:::
