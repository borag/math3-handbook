---
title: Injektif ve düz modüller, ve yerelleştirme
source: content/A6-modules/07-injective-flat/index.md
source_hash: "1c841dc8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, $\operatorname{Hom}_R(P, -)$ funktörünün tam olduğu projektif modülleri $P$ inceledi. Bölüm 5 ve 6, $\operatorname{Hom}_R(-, N)$ ile $- \otimes_R N$ funktörlerinin tamlığı bir uçta yitirdiğini gösterdi. Bu bölüm, tamlığı koruyan modülleri inceler. $\operatorname{Hom}_R(-, E)$ tam olduğunda $E$ modülüne injektif denir. $- \otimes_R N$ tam olduğunda $N$ modülüne düz denir. $\mathbb{Z}$ üzerinde $\mathbb{Q}$ grubu hem injektif hem düzdür, $\mathbb{Z}$ düzdür ama injektif değildir, $\mathbb{Q}/\mathbb{Z}$ injektiftir ama düz değildir, $\mathbb{Z}/6$ ise ikisi de değildir. Baer testi, injektifliği ideallerden gelen dönüşümlere indirger. $\mathbb{Z}$ üzerinde bu test şunu söyler: bir grup ancak ve ancak her elemanı her $n \geq 1$ ile bölünebiliyorsa injektiftir. $S^{-1}R$ yerelleştirmeleri düzdür ve yerelleştirme, bir modülü her seferinde bir asal için incelememizi sağlar. @fig:injf-opening, injektif modülleri tanımlayan özelliği gösteriyor.

::: figure fig:injf-opening {fig=a6-injf-opening width=0.95}
Bir modüle giden dönüşümleri genişletmek. (a) Her bire bir $i: A \to B$ dönüşümü için her $f: A \to E$ dönüşümü, $gi = f$ olacak biçimde bir $g: B \to E$ dönüşümüne genişliyorsa $E$ injektiftir. (b) $2\mathbb{Z} \subset \mathbb{Z}$ içerme dönüşümü ve $f(2) = 1$ olan $f$ dönüşümü. $\mathbb{Q}$ içine $f$, $g(1) = 1/2$ ile genişler. $\mathbb{Z}$ içine genişlemez, çünkü hiçbir $g(1)$ tam sayısı için $2g(1) = 1$ olmaz.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir modülün injektif olup olmadığına genişletme özelliği, Baer ölçütü ve esas ideal bölgesi üzerinde bölünebilirlik ile karar vermek;
- $\mathbb{Q}/\mathbb{Z}$ ve $\mathbb{Z}(p^\infty)$ Prüfer grupları içinde hesap yapmak ve her modülü injektif bir modülün içine yerleştirmek;
- bir modülün düz olup olmadığına karar vermek ve esas ideal bölgesi üzerinde düzlüğün burulmasızlık demek olduğunu kullanmak;
- $S^{-1}M$ yerelleştirmesini kurmak, sonlu bir değişmeli grubun yerelleştirmelerini hesaplamak ve $S^{-1}M$ ile $S^{-1}R \otimes_R M$ modüllerini özdeşleştirmek;
- bir modülün sıfır olduğunu ya da bir dönüşümün bire bir veya örten olduğunu her maksimal idealde yapılan bir kontrolle göstermek.

## Ön koşullar

Bölüm 6'dan Hom'un soldan tamlığını ve tensör-Hom eşlenikliğini (@thm:hadj-left-exact, @thm:hadj-adjunction) bilmeniz gerekir. Bölüm 5'ten [[tensor-product-modules|modüllerin tensör çarpımını]] ve kurallarını (@def:tnsm-tensor-product, @thm:tnsm-universal, @prop:tnsm-unit, @prop:tnsm-direct-sums, @thm:tnsm-right-exact) bilmeniz gerekir. Bölüm 3'ten [[projective-module|projektif modülleri]] (@def:proj-projective, @thm:proj-equivalent), Bölüm 2'den [[short-exact-sequence|kısa tam dizileri]] (@ex:exsq-two) bilmeniz gerekir. A4'ten [[multiplicative-set|çarpımsal kümeleri]] ve [[ring-of-fractions|kesirler halkalarını]] (@def:idom-multiplicative-set, @def:idom-ring-of-fractions, @prop:idom-local), [[torsion-element|burulma elemanlarını]] (@def:modh-torsion), [[maximal-ideal|maksimal idealleri]] (@prop:rquo-maximal-exists), toplam terimlerini (@prop:modh-summand) ve @prop:snf-crt-split ile @cor:snf-torsion-free sonuçlarını bilmeniz gerekir. A2'den [[zorns-lemma|Zorn lemmasını]] (@thm:fld-zorn) bilmeniz gerekir.
