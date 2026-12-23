---
title: Bir ölçüt
source: content/F6-category-theory/03-equivalences/04-eqv-criterion.md
source_hash: "9258d021"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tanımı kontrol etmek için $G$ ters denkliğini ve her iki doğal izomorfizmayı kurmak gerekir. Bu kısım, $F$'nin iki özelliğinin yeterli olduğunu gösteriyor. Sonra $G$, $\eta$ ve $\varepsilon$ bir seçimden gelir.

## Her nesneye izomorfizma farkıyla ulaşmak

::: definition def:eqv-essentially-surjective (Özünde örtenlik)
Bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü, $\mathcal{D}$'nin her $Y$ nesnesi $\mathcal{C}$'nin bir $X$ nesnesi için $F(X)$'e izomorf ise bu funktöre **özünde örten** (essentially surjective) denir.
:::

::: lean def:eqv-essentially-surjective
:::

Nesneler üzerinde örten bir funktör bu özelliğe sahiptir. Nesneler üzerinde örten olmayan $M \colon \mathrm{Mat}_K \to \mathsf{FinVect}_K$ funktörü de sahiptir: her $V$, $K^{\dim V}$'ye izomorftur. $\mathsf{FinSet}$'in $\{0, \dots, n - 1\}$ kümelerinden oluşan tam alt kategorisinin içerme funktörü de bu özelliğe sahiptir. $\mathsf{Ab}$'nin $\mathsf{Grp}$ içindeki içerme funktörü sahip değildir, çünkü hiçbir değişmeli grup $S_3$'e izomorf değildir.

Tam sadık bir funktör izomorfizmaları da yansıtır.

::: lemma lem:eqv-reflect (Tam sadık funktörler izomorfizmaları yansıtır)
$F$ tam sadık olsun ve $f \colon X \to X'$, $F(f)$ bir izomorfizma olacak biçimde bir morfizma olsun. O zaman $f$ bir izomorfizmadır. Yani $F(X) \cong F(X')$ ise $X \cong X'$ olur.
:::

::: proof
$F$ tam olduğu için bir $g \colon X' \to X$ için $F(f)^{-1} = F(g)$ olur. O zaman $F(g \circ f) = 1_{F(X)} = F(1_X)$ ve $F$ sadık olduğundan $g \circ f = 1_X$ olur. Aynı biçimde $f \circ g = 1_{X'}$ elde edilir. İkinci iddia için, $F$ tam olduğundan $F(X) \to F(X')$ bir izomorfizması bir $f$ için $F(f)$'dir.
:::

::: lean lem:eqv-reflect
:::

## Ölçüt

::: theorem thm:eqv-criterion (Denklik için ölçüt)
Bir $F \colon \mathcal{C} \to \mathcal{D}$ funktörü ancak ve ancak tam sadık ve özünde örten ise bir kategorilerin denkliğinin parçasıdır.
:::

::: proof
Önce $(F, G, \eta, \varepsilon)$ bir denklik olsun. Her $Y$, $\varepsilon_Y$ ile $F(G(Y))$'ye izomorftur, yani $F$, @def:eqv-essentially-surjective içindeki özelliğe sahiptir. $F(f) = F(f')$ olacak biçimde $f, f' \colon X \to X'$ alalım. $\eta$'nın doğallığı $f = \eta_{X'}^{-1} \circ G(F(f)) \circ \eta_X$ verir ve aynı formül $f'$ için de geçerlidir. Böylece $f = f'$ olur ve $F$ sadıktır. @prop:eqv-inverse içindeki simetriye göre $G$ de sadıktır. Şimdi $g \colon F(X) \to F(X')$ alalım ve $f = \eta_{X'}^{-1} \circ G(g) \circ \eta_X$ olsun. Doğallık $G(F(f)) = \eta_{X'} \circ f \circ \eta_X^{-1} = G(g)$ verir. $G$ sadık olduğundan $F(f) = g$ olur, yani $F$ tamdır.

Tersine, $F$ tam sadık olsun ve $\mathcal{D}$'nin her nesnesi bir $F(X)$'e izomorf olsun. $\mathcal{D}$'nin her $Y$ nesnesi için $\mathcal{C}$'de bir $G(Y)$ nesnesi ve bir $\varepsilon_Y \colon F(G(Y)) \to Y$ izomorfizması seçelim. $g \colon Y \to Y'$ için $\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y \colon F(G(Y)) \to F(G(Y'))$ morfizması tek bir $h \colon G(Y) \to G(Y')$ için $F(h)$'dir ve $G(g) = h$ diyelim. Bu, @fig:eqv-criterion resminde gösterilmiştir. O zaman şu eşitlik geçerlidir:
$$ F(G(g') \circ G(g)) = \varepsilon_{Y''}^{-1} \circ g' \circ \varepsilon_{Y'} \circ \varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y = F(G(g' \circ g)) , $$
ve $F(G(1_Y)) = 1 = F(1_{G(Y)})$ olur. $F$ sadık olduğundan $G$ bir funktördür. Yapı gereğince $\varepsilon_{Y'} \circ F(G(g)) = g \circ \varepsilon_Y$ olur, yani $\varepsilon \colon F \circ G \Rightarrow 1_{\mathcal{D}}$ bir doğal izomorfizmadır.

$\mathcal{C}$'de $X$ için $\eta_X \colon X \to G(F(X))$, $F(\eta_X) = \varepsilon_{F(X)}^{-1}$ olan tek morfizma olsun. @lem:eqv-reflect gereğince bu bir izomorfizmadır. $f \colon X \to X'$ için $\varepsilon$'un $F(f)$ noktasındaki doğallığı şu eşitliği verir:
$$ F(G(F(f)) \circ \eta_X) = F(G(F(f))) \circ \varepsilon_{F(X)}^{-1} = \varepsilon_{F(X')}^{-1} \circ F(f) = F(\eta_{X'} \circ f) . $$
$F$ sadık olduğundan $G(F(f)) \circ \eta_X = \eta_{X'} \circ f$ olur ve $\eta$ doğaldır.
:::

::: lean thm:eqv-criterion
:::

::: figure fig:eqv-criterion {fig=f6-eqv-criterion width=0.7}
Ölçütün $G$'yi bir $g \colon Y \to Y'$ morfizması üzerinde nasıl tanımladığı. Vurgu renginde gösterilen $\varepsilon_Y$ ve $\varepsilon_{Y'}$ izomorfizmaları seçilir. Üstteki $\varepsilon_{Y'}^{-1} \circ g \circ \varepsilon_Y$ oku tek bir $h$ için $F(h)$'dir ve $G(g)$ bu $h$'dir. Program, @fig:eqv-equivalence içindeki grupoitte $\mathsf{B}S_2$'nin içerme funktörünü alır, $G$'yi bu yolla kurar ve her $h$'nin var olduğunu, tek olduğunu ve $G$'nin bir funktör olduğunu kontrol eder.
:::

## Seçim

İspat, $\mathcal{D}$'nin her $Y$ nesnesi için bir $G(Y)$ nesnesi ve bir $\varepsilon_Y$ izomorfizması seçer. Küçük bir kategori için bu, boş olmayan kümelerden oluşan bir aile için seçim aksiyomudur. $\mathsf{FinVect}_K$ gibi büyük bir kategori için bu, bir sınıf üzerinde yapılan bir seçimdir. @thm:eqv-mat-vect ispatından sonra açıklandığı gibi bu kitap buna izin verir. Farklı seçimler farklı $G$ funktörleri verir ve @exr:eqv-unique-inverse, bunlardan herhangi ikisinin doğal izomorf olduğunu gösterir. Böylece ters denklik, doğal izomorfizma farkıyla tektir. Tanımın isteyebileceği en fazla şey de budur.

Teorem ayrıca, bir doğrusal dönüşümün matrisinin bu seçim farkıyla kanonik bir kavram olduğunu söyler. $M$ funktörü @prop:fnt-mat-vect gereğince tam sadıktır ve her $V$ uzayı $K^{\dim V}$'ye izomorftur. Böylece @thm:eqv-criterion, seçilen tabanlardan kurulan $G$ ile @thm:eqv-mat-vect teoremini yeniden verir.

## Ölçütü test etmek

Sonlu kategoriler arasındaki bir funktör için her iki özellik de sonlu testlerdir. Tam ve sadık olma, Bölüm 2'deki testtir. İkinci özellik için $\mathcal{D}$'nin her $y$ nesnesine bir $x$ nesnesi ve bir $F(x) \to y$ izomorfizması gerekir.

::: algorithm alg:eqv-check (Bir funktör denklik midir?)
1. $F$'nin sadık ve tam olup olmadığını Bölüm 2'deki gibi test edin
2. $\mathcal{D}$'nin her $y$ nesnesi için
3. | $\mathcal{C}$'nin $x$ nesneleri arasında, tersi olan bir $F(x) \to y$ morfizması arayın
4. | yoksa $F$'nin bir denklik olmadığını bildirin
5. $F$'nin bir denklik olduğunu ancak ve ancak $F$ tam sadık ise ve arama her $y$ için başarılı olmuşsa bildirin
:::

::: lean alg:eqv-check
:::

```go file=examples/F6/equiv/equiv.go region=check
faithful, full := functors.FullFaithful(F)
fullyFaithful = faithful && full
essSurj = true
for y := 0; y < F.D.Objects; y++ {
    hit := false
    for x := 0; x < F.C.Objects && !hit; x++ {
        for _, f := range F.D.Hom(F.Ob[x], y) {
            if _, ok := F.D.Inverse(f); ok {
                hit = true // F(x) ≅ y
                break
            }
        }
    }
    if !hit {
        essSurj = false
    }
}
```

`TestTwoIsNotEquivalentToOne` testi, $\mathsf{2}$'den $\mathsf{1}$'e giden funktörü alır. Bu funktör her nesneye ulaşır ama tam değildir: $\mathsf{2}$'de $1$'den $0$'a giden hom-kümesi boştur, görüntü hom-kümesinde ise birim vardır. Yani $\mathsf{2}$ ve $\mathsf{1}$ bu funktörle denk değildir ve @exr:eqv-two-one, hiçbir funktörün işe yaramadığını gösterir.

::: check chk:eqv-criterion
1. Her küme bir grubun altta yatan kümesine izomorf mudur? Her grup bir serbest gruba izomorf mudur? Cevaplar, $\mathsf{Grp} \to \mathsf{Set}$ unutkan funktörü ve serbest grup funktörü hakkında ne söyler?
2. $\mathsf{Ab}$'nin sonlu değişmeli gruplardan oluşan tam alt kategorisinin içerme funktörü, $\mathsf{Ab}$ üzerine bir denklik midir?
3. $F \colon \mathcal{C} \to \mathcal{D}$ tam sadık olsun ve $\mathcal{D}'$, $\mathcal{D}$'nin bir $F(X)$'e izomorf nesnelerinden oluşan tam alt kategorisi olsun. $F$'nin bir $\mathcal{C} \simeq \mathcal{D}'$ denkliği verdiğini gösterin.
:::
