---
title: Henkin yöntemiyle Gödel'in tamlık teoremi
source: content/F2-logic/07-first-order-completeness/index.md
source_hash: "d0572909"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 6 sağlamlığı ispatladı: bir teorinin türettiği her formül, teorinin her modelinde doğrudur. Bu bölüm bunun karşıtını ispatlar. Bir cümle bir teorinin her modelinde doğruysa, teori onu türetir. İspatın kullandığı biçimiyle, her tutarlı teorinin bir modeli vardır. Yani Bölüm 6'daki kurallar yeterlidir: hiçbir yeni ispat kuralı, bu kuralların kaçırdığı bir sonucu türetemez.

Bir teorinin modeli olduğunu ispatlamak için bir model kurmalıyız ve elimizdeki tek malzeme teorinin kendisidir. İspat, evreni dilin kapalı terimlerinden, yani değişken içermeyen terimlerinden kurar ve teori iki terimin eşit olduğunu ispatladığında bu iki terimi özdeş sayar. @fig:henk-opening içindeki resim bunu küçük bir teori için gösterir.

::: figure fig:henk-opening {fig=f2-henk-opening width=0.95}
Tek bir $c$ sabiti ve tek bir tekli fonksiyon sembolü $f$ olan dilde $\{f(f(f(c))) = c\}$ teorisinin terim modeli. $c$, $f(c)$, $f(f(c))$ ve devamındaki kapalı terimler kutuların içindedir. Teori her $n$ için $f^{n + 3}(c) = f^{n}(c)$ eşitliğini ispatlar ve eşit olduğunu ispatladığı terimler aynı kutudadır. Üç kutu vardır ve $f$ her kutuyu bir sonrakine götürür. Bu dönüşümle birlikte üç kutu, teorinin bir modelini oluşturur.
:::

İki sorun ortaya çıkar. Birincisi, $\exists x \, \varphi$ cümlesini ispatlayan bir teori için, $\varphi[t/x]$ teoremler arasında olacak biçimde kapalı bir $t$ terimi bulunmayabilir; o zaman terim modelinde $\varphi$'yi doğru yapan bir eleman olmaz. Dile, bu türden her cümle için bir tane olmak üzere yeni sabitler, Henkin tanıklarını ekleriz. İkincisi, bir teori ne $\sigma$'yı ne de $\neg \sigma$'yı ispatlayabilir. O zaman terimler bize $\sigma$'nın doğru olup olmayacağını söylemez. Bölüm 4'te Lindenbaum lemmasının yaptığı gibi teoriyi maksimal bir teoriye genişletiriz. Bu iki adımdan sonra terim modeli teorinin bir modeli olur ve doğruluk lemması onun tam olarak teorinin cümlelerini doğru yaptığını söyler.

Bu yöntem 1949'da L. Henkin'e aittir [@henkin1949]. Teoremi ilk kez 1930'da K. Gödel başka bir yoldan ispatladı [@godel1930]. Plan, Bölüm 4'ü adım adım izler; tanıklar ve terimler yeni parçalardır. @fig:henk-plan içindeki resim dört adımı gösterir. @sec:henk-statement kısmı teoremi ve planı verir. @sec:henk-witnesses kısmından @sec:henk-term-model kısmına kadar model kurulur, @sec:henk-completeness kısmı ise ispatı tamamlar. @sec:henk-uncountable kısmı dilin sayılabilir olması koşulunu kaldırır, @sec:henk-consequences kısmı ise teoremin neyi verdiğini ve neyi vermediğini söyler.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Gödel'in tamlık teoremini ve model varlığı teoremini söylemek ve bu ikisinin neden denk olduğunu açıklamak;
- bir teoriye Henkin tanıkları eklemek ve bunun teoriyi tutarlı bıraktığını ispatlamak;
- tutarlı bir teoriyi maksimal tutarlı bir Henkin teorisine genişletmek;
- bir teorinin terim modelini kurmak, iyi tanımlı olduğunu ispatlamak ve kapalı terimler arasındaki sonlu bir eşitlik kümesi için hesaplamak;
- doğruluk lemmasını ve tamlık teoremini ispatlamak ve bunlardan sayılabilir model ile tamlığın güçlü biçimini çıkarmak;
- geçerli cümlelerin neden bir programla listelenebildiğini ve bunun geçerliliği neden karar verilebilir yapmadığını açıklamak.

## Ön koşullar

İspatın planı için Bölüm 4'e ihtiyacınız var: maksimal tutarlı kümeler, Lindenbaum lemması ve doğruluk lemması (@def:psc-maximal-consistent, @prop:psc-maximal-properties, @thm:psc-lindenbaum, @lem:psc-truth-lemma). Bölüm 5'ten terimlere, cümlelere, yapılara, sağlamaya ve yerine koyma lemmasına ihtiyacınız var (@def:fol-term, @def:fol-sentence, @def:fol-structure, @def:fol-satisfaction, @def:fol-model, @thm:fol-substitution). Bölüm 6'dan niceleyiciler ve eşitlik için kuralları, sağlamlığı ve teorileri bilmeniz gerekir (@def:fnd-derivable, @def:fnd-eigenvariable, @prop:fnd-equality-derived, @prop:fnd-quantifier-negation, @thm:fnd-soundness, @def:fnd-consistent-theory, @prop:fnd-closure). F1'den [[quotient-set|bölüm kümelerine]] (@def:quotient-set) ve doğal sayıların sonlu listelerinin sayılabilir kümesine ihtiyacınız var (@prop:card-finite-sequences).
