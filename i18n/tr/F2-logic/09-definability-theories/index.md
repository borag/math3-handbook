---
title: Tanımlanabilir kümeler, teoriler ve yorumlar
source: content/F2-logic/09-definability-theories/index.md
source_hash: "f690b8eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 8, birinci mertebeden cümlelerin sonsuz bir yapıyı izomorfizma farkıyla belirleyemediğini gösterdi. Bu bölüm, cümlelerin neler yapabildiğini soruyor. Üç soruya bakıyor. Bir formül tek bir yapı içinde hangi kümeleri tanımlayabilir? Bir aksiyom kümesi ne zaman her cümleye karar verir, yani aksiyomlar söylenebilecek her şeyi söyler? Ve bir yapı, formüllerle başka bir yapının içinde nasıl kurulabilir, öyle ki ikincisi hakkındaki olgular birincisi hakkında olgular olsun?

Sıralamalı rasyonel sayılar ilk örneği verir. Yoğun olan ve en küçük ya da en büyük elemanı bulunmayan herhangi iki sayılabilir sıralama izomorftur. İspat, izomorfizmayı her seferinde bir nokta çiftiyle kurar. Çift numaralı adımlarda soldaki sonraki noktayı alır ve sağda bir eş bulur, tek numaralı adımlarda aynısını sağdan yapar. @fig:dfn-opening ilk adımları gösteriyor. Bu olgudan, uç noktasız yoğun sıralamaların aksiyomlarının sıralama hakkındaki her cümleye karar verdiği sonucunu çıkarırız.

::: figure fig:dfn-opening {fig=f2-dfn-opening width=0.95}
$A$ ve $B$ gibi iki sayılabilir yoğun sıralama arasında ileri geri yöntemiyle kurulan eşleme. Her adım, eklendikleri sıraya göre numaralanmış, eşleşen bir nokta çifti ekler. 1 ve 3. adımlar $A$'dan yeni bir nokta alır ve $B$'de, daha önce eşleşen noktalara göre aynı konumda bir nokta bulur. 2 ve 4. adımlar ters yönde gider. Eşlemenin çizgileri hiç kesişmez, bu yüzden dönüşüm sıralamayı korur.
:::

@sec:dfn-definable, bir formülün tanımladığı kümeleri tanımlar ve bir otomorfizmanın bunları sabit bıraktığını gösterir. @sec:dfn-theories, çıkarım altında kapalı teorileri ve tam teorileri tanıtır. @sec:dfn-categoricity, Cantor teoremini ileri geri yöntemiyle ve bir büyüklükteki modellerin tekliğini tamlığa çeviren Vaught testini ispatlar. @sec:dfn-ef-games, iki yapıyı bir oyunla karşılaştırır ve hiçbir cümlenin sonlu bir sıralamanın çift sayıda elemanı olduğunu söylemediğini ispatlar. @sec:dfn-quantifier-elimination, yoğun bir sıralama hakkındaki her formülden niceleyicileri bir algoritmayla kaldırır. @sec:dfn-interpretations, tam sayıları doğal sayıların içinde, karmaşık sayıları gerçek sayıların içinde formüllerle kurar. @sec:dfn-ax-grothendieck, karmaşık sayıların polinom dönüşümleri hakkındaki bir teoremi ispatlamak için kompaktlığı ve tamlığı kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir yapıda kümeleri tanımlayan formüller bulmak ve bir kümenin tanımlanamaz olduğunu göstermek için otomorfizmaları kullanmak;
- bir teorinin tam olup olmadığına Vaught testiyle ya da niceleyici eleme ile karar vermek;
- sayılabilir yoğun sıralamalar hakkındaki Cantor teoremini ileri geri yöntemiyle ispatlamak;
- Ehrenfeucht-Fraïssé oyununu oynamak ve bir özelliğin birinci mertebeden olmadığını göstermek için kullanmak;
- yoğun sıralamalar hakkındaki formüllerden niceleyicileri elle ve bir programla kaldırmak;
- tam sayıların ve rasyonel sayıların kurulumlarını yorum olarak okumak;
- Ax-Grothendieck teoremini sonlu cisimler hakkındaki olgulardan ispatlamak.

## Ön koşullar

Bölüm 8'e ihtiyacınız var: elemanter denklik (@def:lsk-elementary-equivalence), kompaktlık (@thm:lsk-compactness, @cor:lsk-compactness-consequence), karakteristiği $p$ olan cisimler (@prop:lsk-char-p) ve her sonsuz büyüklükteki modeller (@cor:lsk-no-fixed-size). Bölüm 5'ten formüller, niceleyici derinliği, sağlama ve izomorfizmalar gerekir (@def:fol-formula, @def:fol-satisfaction, @thm:fol-isomorphism-invariance, @prop:fol-renaming). Bölüm 2'den normal biçimler gerekir (@thm:bool-normal-form). F1'den [[countable-set|sayılabilir kümeler]], tam sayıların ve rasyonel sayıların çift sınıfları olarak kurulumu (@def:int-pair, @def:rat-pair) ve sayılamaz $\mathcal{P}(\mathbb{N})$ kümesi (@cor:card-power-nat-uncountable) gerekir.
