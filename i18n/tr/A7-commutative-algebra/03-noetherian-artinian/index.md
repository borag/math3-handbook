---
title: "Noether ve Artin halkaları"
source: content/A7-commutative-algebra/03-noetherian-artinian/index.md
source_hash: "a0a233d1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}$ içinde $(12) \subsetneq (6) \subsetneq (3) \subsetneq (1)$ artan ideal zinciri durmak zorundadır, çünkü her adım üreteci $1$'den büyük bir sayıya böler. Azalan bir zincir ise başka türlü davranır: $(2) \supsetneq (4) \supsetneq (8) \supsetneq \cdots$ sonsuza kadar sürer. $\mathbb{Z}/12$ içinde her iki türden zincir de durur, çünkü yalnızca altı ideal vardır. $k[x_1, x_2, \dots]$ içinde iki türün hiçbiri durmaz (@fig:nart-opening).

::: figure fig:nart-opening {fig=a7-nart-opening width=0.95}
İdeal zincirleri. $\mathbb{Z}$ içinde artan bir zincir halkanın tamamında sona erer, $2$'nin kuvvetlerinin azalan zincirinin ise sonu yoktur. $\mathbb{Z}/12$ içinde aynı azalan zincir $(4)$'te durur, çünkü orada $8 = 2 \cdot 4$ ve $4 = 2 \cdot 8$ olur.
:::

Zincirler üzerindeki iki koşul eşit konumda değildir. Azalan zincirleri duran bir halkanın, artan zincirleri duran ve bütün asalları maksimal olan bir halka olduğunu ispatlıyoruz. Böyle bir halka, spektrumunun her noktası için bir tane olmak üzere, sonlu sayıda yerel parçaya ayrılır. Her parçanın uzunluğu sonludur ve kalan sınıfı cisimleriyle ölçülen uzunlukların toplamı, bir cisim üzerindeki sonlu bir cebirin boyutunu verir. Noether tarafında Noether tümevarımı ve koşulu asallar üzerinde test eden Cohen teoremi ile karşılaşıyoruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir Noether halkasının bölüm halkalarının, yerelleştirmelerinin ve onun üzerindeki sonlu üreteçli cebirlerin Noether halkası olduğunu ispatlamak ve Noether tümevarımıyla akıl yürütmek;
- yalnızca asal ideallerine bakarak bir halkanın Noether halkası olup olmadığını test etmek;
- bir halkanın ancak ve ancak boyutu $0$ olan bir Noether halkası ise Artin halkası olduğunu ispatlamak;
- $\mathbb{Z}/360$ ya da $\mathbb{F}_5[x]/(x^4 - 1)$ gibi bir Artin halkasını yerel halkalara ayırmak ve idempotentlerini bulmak;
- $k[x, y]/(x^2, xy, y^3)$ gibi bir yerel Artin halkasının uzunluğunu hesaplamak;
- bir cisim üzerindeki sonlu bir cebirin boyutunu, yerel çarpanlarının uzunluklarıyla ve kalan sınıfı cisimleriyle ilişkilendirmek.

## Ön koşullar

A4'ten [[ascending-chain-condition|artan zincir koşulu]] ile [[noetherian-ring|Noether halkaları]], [[artinian-ring|Artin halkaları]] ve Hilbert taban teoremi (Bölüm 11), [[monomial-ideal|tek terimli idealler]] (Bölüm 11) ve [[idempotent-element|idempotentlerle]] birlikte [[ring-chinese-remainder|Çin kalan teoremi]] (Bölüm 7) gerekir. A6'dan [[finite-length-module|sonlu uzunluklu]] bir modülün [[module-length|uzunluğu]] (Bölüm 9), [[local-ring|yerel halkalar]] (Bölüm 9) ve [[jacobson-radical|Jacobson radikali]] (Bölüm 12) gerekir. Bu kitaptan [[nilradical|nilradikal]] ile [[krull-dimension|Krull boyutu]] (Bölüm 1) ve bir asalda [[ring-localization|yerelleştirme]] (Bölüm 2) gerekir. [[zorns-lemma|Zorn lemması]] @sec:nart-cohen kısmında geçer.
