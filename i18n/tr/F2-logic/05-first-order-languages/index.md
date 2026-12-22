---
title: Birinci mertebeden diller ve yapılar
source: content/F2-logic/05-first-order-languages/index.md
source_hash: "e75587db"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Önerme mantığı bir önermeyi tek bir birim olarak ele alır. $p \to q$ formülü iki önerme ve bir bağlaç görür, onların içinde ise hiçbir şey görmez. Matematiğin bundan fazlasına ihtiyacı vardır. “Her sayının kendisinden büyük bir sayısı vardır” önermesi bütün sayılardan ve aralarındaki bir sıralamadan söz eder ve doğruluğu, söz ettiğimiz sayılara bağlıdır. Önerme, alışılmış sıralamalarıyla doğal sayılar için doğru, aynı sıralamayla $0, 1, 2, 3$ dört sayısı için yanlıştır. F1 bunu, F1, Bölüm 2'deki niceleyicilerle $\forall x \, \exists y \, (x < y)$ diye yazmıştı. Bu bölüm, Bölüm 1'in önerme formülleri için yaptığı gibi, bu tür formülleri nesne hâline getirir ve bir formülün verilen bir nesneler kümesinde tam olarak ne zaman doğru olduğunu söyler.

::: figure fig:fol-opening {fig=f2-fol-opening width=0.95}
Tek bir cümle, $\forall x \, \exists y \, (x < y)$, üç yapıda okunuyor. Doğal sayılarda ve rasyonel sayılarda her elemanın kendisinden büyük bir elemanı vardır, bu yüzden cümle doğrudur. $0 < 1 < 2 < 3$ sıralamasında $3$ elemanının kendisinden büyük bir elemanı yoktur, bu yüzden cümle yanlıştır. Dizgi aynı kalır, doğruluğu yapıyla birlikte değişir.
:::

@fig:fol-opening bölümün ana fikrini gösteriyor. Bir formül, kendi başına anlamı olmayan bir semboller dizgisidir ve bir yapı sembollere anlam verir. Bütün yapılarda doğru olan bir cümle geçerlidir ve bir aksiyomlar kümesinden çıkan bir cümle, aksiyomların doğru olduğu her yapıda doğrudur.

Bölümün üç parçası vardır. @sec:fol-terms ve @sec:fol-formulas kısımları sözdizimini belirler: diller, terimler ve formüller, bunların tek türlü okunabilirliği, değişkenlerin serbest ve bağlı bulunuşları. @sec:fol-structures kısmından @sec:fol-models kısmına kadar olan kısımlar anlambilimi verir: yapılar, Tarski'nin sağlama tanımı, modeller ve sonuç. @sec:fol-substitution ve @sec:fol-isomorphism kısımları, sonraki bölümlerin sürekli kullandığı üç aracı ispatlar: yerine koyma lemmasını, doğruluğun izomorfizma altında değişmezliğini ve prenex biçimi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- birinci mertebeden bir dilin terimlerini ve formüllerini yazmak, onları tek bir biçimde okumak ve her değişkenin serbest ve bağlı bulunuşlarını bulmak;
- bir dil için bir yapıyı evreniyle ve her sembolün anlamıyla betimlemek, sonlu yapıları tablolar ve resimlerle vermek;
- bir formülün bir yapıda bir atama altında doğru olup olmadığına sağlama tanımıyla karar vermek ve sonlu yapılar için bunu bir programla yapmak;
- “tam üç eleman” ya da “bir tam sıralama” gibi özellikleri cümle olarak yazmak ve bir cümlenin başkalarının sonucu olup olmadığına karar vermek;
- bir değişkenin yerine yakalanma olmadan bir terim koymak ve bağlı değişkenleri yeniden adlandırmak;
- iki yapının aynı cümleleri sağladığını göstermek için izomorfizmaları kullanmak ve iki yapının izomorf olmadığını göstermek için bir cümle kullanmak;
- her formülü prenex biçime getirmek.

## Ön koşullar

Bu kitabın Bölüm 1'ine ihtiyacınız var: dizgi olarak formüller, kuruluş dizileri ve tek türlü okunabilirlik (@def:plf-formula, @thm:plf-unique-readability), formüller üzerinde tümevarım ve özyineleme (@thm:plf-induction-formulas, @thm:plf-recursion-formulas), doğruluk atamaları (@def:plf-truth-assignment) ve yerine koyma (@def:plf-substitution).

F1'den [[predicate|yüklemleri]] ve iki niceleyiciyi (@def:predicate, @def:universal-quantifier, @def:existential-quantifier), niceleyiciler için değilleme yasalarını (@prop:negate-forall, @prop:negate-exists), [[relation|bağıntıları]] ve [[function|fonksiyonları]] (@def:relation, @def:function) bilmeniz gerekir. Ayrıca Kartezyen çarpıma (@def:cartesian-product), birebir örten fonksiyonlara (@def:bijective) ve kısmi sıralamalara, tam sıralamalara ve denklik bağıntılarına (@def:partial-order, @def:total-order, @def:equivalence-relation) ihtiyacınız var. Bölüm 2-4 kullanılmaz.
