---
title: İspatlanabilir biçimde tam fonksiyonlar ve hızlı büyüyen hiyerarşi
source: content/F13-proof-theory/05-provably-total/index.md
source_hash: "df7a75a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir program her $x$ sayısı için $2^x$'i hesaplar. Her $x$ için durur mu? Evet, Peano aritmetiği de bunu ispatlayabilir. Başka bir program Ackermann fonksiyonunu hesaplar. O da durur ve $\mathsf{PA}$ bunu da ispatlayabilir, ama ispat daha fazlasını gerektirir. Her girdide duran, ama $\mathsf{PA}$'nın bunun için bir ispatı olmayan bir program var mıdır? Varsa, böyle bir programın yapabildiği ve $\mathsf{PA}$'nın izleyemediği ilk şey nedir?

Bu bölümün cevabı büyüme ile ilgilidir. $\varepsilon_0$'dan küçük her ordinal için bir tane olmak üzere $F_0, F_1, F_2, \dots, F_\omega, F_{\omega + 1}, \dots$ fonksiyonlarından oluşan bir liste vardır ve bunların her biri kendisinden önceki bütün fonksiyonlardan daha hızlı büyür. $\mathsf{PA}$ bunların her birinin tam olduğunu ispatlar. $\mathsf{PA}$ bir programın her girdide durduğunu ispatlarsa, programın çalışma süresi bu fonksiyonlardan birinin altındadır. Demek ki listenin köşegeni üzerinden kurulan fonksiyon erişim dışındadır. @fig:ptot-opening listenin başına yakın dört fonksiyonu gösterir.

::: figure fig:ptot-opening {fig=f13-ptot-opening width=0.95}
Bir programın hesapladığı dört fonksiyon. Düşey eksendeki işaretler 1, 2, 4, 16, 65 536 ve benzeri kulelerdir; her sayı, 2'nin bir önceki sayı kadar kuvvetidir ve en altta 0 vardır. Bu ölçekte kule fonksiyonu bir doğrudur. İki kat ve 2'nin kuvveti gittikçe daha yavaş yükselir, Ackermann fonksiyonu ise 4 argümanından sonra resimden çıkar.
:::

@sec:ptot-definition “ispatlanabilir biçimde tam” sözünün ne demek olduğunu söyler ve en az bir hesaplanabilir tam fonksiyonun ispatlanabilir biçimde tam olmadığını gösterir. Sonraki iki kısım $F_\alpha$ hiyerarşisini kurar ve onu tek tek adımlara ayırır. @sec:ptot-lower kısmında $\mathsf{PA}$ her $F_\alpha$ fonksiyonunun tam olduğunu ispatlar. Öbür yönün iki parçası vardır. @sec:ptot-controlled, elemanları çok hızlı uzayamayan bir ordinal dizisinin ne kadar süre azalabileceğini sorar. @sec:ptot-classification, bir programın durduğunun $\mathsf{PA}$ içindeki bir ispatını alır, onu Bölüm 4'ün adlarıyla sonsuz dallı bir türetime dönüştürür ve bunun içinde böyle bir dizi bulur. @sec:ptot-reflection bir ispata güvenmenin ne demek olduğunu sorar, @sec:ptot-computing ise hesaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun bir teoride ispatlanabilir biçimde tam olmasının ne demek olduğunu söylemek ve fonksiyon ile programı birbirinden ayırmak;
- yalnızca doğru tamlık cümleleri ispatlayan hiçbir hesaplanabilir sayılabilir (h.s.) teorinin bütün hesaplanabilir tam fonksiyonlara ulaşmadığını bir köşegen argümanıyla göstermek;
- hızlı büyüyen hiyerarşi ve Hardy hiyerarşisi ile hesap yapmak ve bir hiyerarşinin iki fonksiyonunu, karşılaştırmanın hangi sayıdan başlayarak geçerli olduğunu kesin olarak vererek karşılaştırmak;
- $\varepsilon_0$'dan küçük verilen bir $\alpha$ için $F_\alpha$'nın tam olduğunu $\mathsf{PA}$ içinde ispatlamak;
- normları denetimli olan azalan bir kod dizisinin uzunluğunu sınırlamak;
- sonsuz dallı bir türetimde yanlış formüllerden oluşan bir yolu bir tanığa kadar izlemek ve ondan bir zaman sınırı okumak;
- $\mathsf{PA}$'nın $F_{\varepsilon_0}$'ın tam olduğunu neden ispatlamadığını ve $\mathsf{PA}$'nın ispatlarına güvenmenin bununla ne ilgisi olduğunu açıklamak.

## Ön koşullar

F5'ten Ackermann fonksiyonuyla birlikte ilkel özyinelemeyi (@thm:prec-ackermann-dominates), Kleene T yüklemini (@def:murec-t-predicate) ve normal biçimi (@thm:murec-normal-form) bilmeniz gerekir. Bölüm 1'den $\mathsf{PRA}$ teorisini (@def:hilp-pra), onu içeren teorileri (@def:hilp-contains-pra) ve ikinci eksiklik teoremini (@thm:hilp-second) bilmeniz gerekir. Bölüm 3'ten kodları (@def:onot-code), normu (@def:onot-norm), temel dizileri ve yürüyüşleri (@def:onot-fundamental-sequence, @lem:onot-norm-step) ve formüller için sonlu ötesi tümevarımı (@def:onot-ti-schema) bilmeniz gerekir. Bölüm 4'ten @sec:ptot-lower için @thm:gent-lower teoremine, @sec:ptot-classification için adlara (@def:gent-names ve @thm:gent-names) ihtiyacınız vardır.

Ana sonucun ifadesi için Kısım 5.1-5.3'ü, sonra Kısım 5.7'nin başını okuyun. Kısım 5.1 ve 5.2, Bölüm 3 ve 4'ten hiçbir şey gerektirmez.
