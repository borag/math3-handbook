---
title: Birinci mertebeden mantık için doğal çıkarım
source: content/F2-logic/06-first-order-deduction/index.md
source_hash: "8fb338af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3 bağlaçlar için ispat kuralları, Bölüm 5 ise birinci mertebeden formülleri ve anlamlarını verdi. Bu bölüm ikisini birleştirir. Bölüm 3'ün kurallarına $\forall$, $\exists$ ve $=$ için kurallar ekler ve yeni sistemin yalnızca anlamsal sonuçları türettiğini ispatlar. Kurallar, F1'deki ispatların adımlarını taklit eder. “Her $x$ için $P(x)$” önermesini ispatlamak için keyfî bir $x$ alırız ve $P(x)$'i ispatlarız. “$P(x)$ olacak şekilde bir $x$ vardır” önermesini kullanmak için “$c$ böyle bir eleman olsun” deriz ve $c$ ile devam ederiz.

::: figure fig:fnd-opening {fig=f2-fnd-opening width=0.95}
$\forall x \, (P(x) \wedge Q(x)) \to \forall x \, P(x)$ formülünün bir türetimi (solda) ve aynı ispatın bir paragraf olarak yazılışı (sağda). Renkli gösterilen ${\forall}\mathrm{I}$ adımı, $P(x)$'ten $\forall x \, P(x)$ sonucunu çıkarır. Bu adıma izin verilir, çünkü $x$ değişkeni açık kalan $\forall x \, (P(x) \wedge Q(x))$ varsayımında serbest değildir: “$x$ keyfîdir” demek budur.
:::

@fig:fnd-opening içindeki resim ana yeniliği gösterir. “Keyfî” sözcüğü değişkenler üzerinde bir koşula, özdeğişken koşuluna dönüşür ve bir denetleyici bu koşulu test edebilir. Koşul olmazsa kurallar yanlış önermeler türetir; @sec:fnd-forall kısmı bunu gösterir.

Bölümün üç parçası vardır. @sec:fnd-forall kısmından @sec:fnd-equality kısmına kadar olan kısımlar niceleyiciler ve eşitlik için kuralları verir, @sec:fnd-practice kısmı ise bu kuralları F1'in yasalarında, içici formülünde ve grupların aksiyomlarında kullanır. @sec:fnd-soundness kısmı türetilebilir her formülün bir anlamsal sonuç olduğunu ispatlar, @sec:fnd-theories kısmı bunu teorilere ve tutarlılıklarına uygular. @sec:fnd-checking kısmı Bölüm 3'ün denetleyicisini yeni kurallara genişletir, @sec:fnd-lean kısmı da aynı kuralları Lean taktikleri olarak gösterir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- ${\forall}\mathrm{I}$, ${\forall}\mathrm{E}$, ${\exists}\mathrm{I}$, ${\exists}\mathrm{E}$ kurallarını ve eşitlik kurallarını kullanmak, yan koşullarını test etmek;
- niceleyicilerin değilleme yasaları ve içici formülü gibi birinci mertebeden formüllerin türetimlerini bulmak;
- sağlamlık teoremini türetimler üzerinde tümevarımla ispatlamak ve bir formülün türetiminin olmadığını göstermek için bir karşı model kullanmak;
- modeli olan bir teorinin tutarlı olduğunu göstermek ve cümleler için çıkarım teoremini ifade etmek;
- birinci mertebeden türetimleri, özdeğişken testi öbür testlerle aynı gezintide yapılacak biçimde, programla denetlemek.

## Ön koşullar

Bölüm 3'ü bilmeniz gerekir: çıkarım kuralları, türetimler, açık ve kapatılmış varsayımlar ve türetimler üzerinde tümevarım (@def:pnd-rule, @def:pnd-derivation, @def:pnd-open-assumption, @def:pnd-derivable, @lem:pnd-induction-derivations, @alg:pnd-check). Bölüm 4'ten sağlamlık teoremini ve tutarlı kümeleri bilmeniz gerekir (@thm:psc-soundness, @def:psc-consistent). Bölüm 5'ten formülleri, serbest değişkenleri, sağlamayı, anlamsal sonucu ve terim yerine koymayı bilmeniz gerekir (@def:fol-formula, @def:fol-free-occurrence, @def:fol-satisfaction, @def:fol-consequence, @def:fol-substitutable, @thm:fol-coincidence, @thm:fol-substitution). F1'den [[universal-quantifier|evrensel]] ve [[existential-quantifier|varlıksal]] niceleyicileri ve F1, Bölüm 2 ve 3'teki ispatları bilmeniz gerekir.
