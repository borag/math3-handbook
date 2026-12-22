---
title: Önerme mantığı için doğal çıkarım
source: content/F2-logic/03-propositional-deduction/index.md
source_hash: "b580b6cc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 ve 2 bir formülün totoloji olup olmadığına hesaplama yoluyla karar verir: bir doğruluk tablosuyla ya da DPLL algoritması gibi bir aramayla. Bu bölüm ikinci yöntemi verir: ispatı. F1'de bir ispat Türkçe yazılmış bir metindi ve her adımda okurun kabul ettiği bir mantık kuralı kullanılıyordu. Burada kısa bir kural listesini baştan ve kalıcı olarak belirleriz ve ispat, bu kurallarla kurulmuş sonlu bir formül ağacı olan bir türetim hâline gelir. @fig:pnd-opening, bir türetimi, aynı ispatın F1 biçiminde bir paragraf olarak yazılmış hâliyle yan yana gösteriyor. Paragrafın her cümlesi ağacın bir adımına karşılık gelir.

::: figure fig:pnd-opening {fig=f2-pnd-opening width=0.95}
$(p \to q) \to (\neg q \to \neg p)$ formülünün bir türetimi (solda) ve aynı ispat bir paragraf olarak (sağda). Ağaç yukarıdan aşağıya okunur. ${\to}\mathrm{E}$ kuralının iki adımı önce $q$ formülünü, sonra $\bot$ sembolünü verir ve ${\to}\mathrm{I}$ kuralının üç adımı varsayımları 1, 2 ve 3 etiketleriyle kapatır. Kapatılmış bir varsayım köşeli parantez içinde yazılır. Sağdaki her cümle kendi adımının kuralını belirtir.
:::

Kurallar, G. Gentzen'in matematikçilerin akıl yürütme biçimini izlemek için kurduğu doğal çıkarımın kurallarıdır [@gentzen1935]. Her bağlacın onu getiren bir kuralı ve onu kullanan bir kuralı vardır; bir varsayım ispatın bir bölümü için yapılabilir ve sonra kaldırılabilir. Bir türetim sonlu bir nesnedir ve bir program onu doğrusal zamanda denetleyebilir. Bölüm 4, türetilebilir formüllerin tam da totolojiler olduğunu ispatlar, böylece iki yöntem birbiriyle uyuşur. F4 aynı kuralları Lean'de kullanır; orada her kural bir terimdir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\wedge$, $\to$, $\vee$ ve $\bot$ için giriş ve eleme kurallarını ve klasik RAA kuralını belirtmek;
- verilen varsayımlardan verilen bir formülün türetimini kurmak ve açık varsayımlarını bulmak;
- bir türetim olmayan bir ağaçtaki hatayı bulmak;
- zayıflatma ve kesme gibi bütün türetimlerle ilgili olguları tümevarımla ispatlamak;
- hangi türetimlerin RAA kullandığını söylemek ve onunla üçüncü hâlin olmazlığını, çift değillemeyi ve Peirce yasasını türetmek;
- bir Hilbert sisteminde formüller türetmek, çıkarım teoremini ve iki sistemin denkliğini ispatlamak;
- bir türetimi bir programla denetlemek ve aynı türetimi Lean'de yazmak.

## Ön koşullar

Bu kitabın Bölüm 1'ini bilmeniz gerekir: formüller (@def:plf-formula), formüller üzerinde tümevarım (@thm:plf-induction-formulas), oluşum ağaçları (@def:plf-formation-tree), doğruluk atamaları (@def:plf-truth-assignment) ve anlamsal sonuç (@def:plf-consequence). F1'den Bölüm 1'in mantık kurallarını, özellikle [[modus-ponens|modus ponens]] kuralını ve Bölüm 3'ün ispat yöntemlerini bilmeniz gerekir: [[proof-by-cases|durumlara ayırarak ispat]] ve [[proof-by-contradiction|çelişkiyle ispat]]. İspat fikri (@def:proof), @sec:pnd-why kısmının başlangıç noktasıdır. Bu kitabın Bölüm 2'si gerekmez.
