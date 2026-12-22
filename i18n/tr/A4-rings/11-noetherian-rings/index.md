---
title: Noether halkaları ve Hilbert taban teoremi
source: content/A4-rings/11-noetherian-rings/index.md
source_hash: "cbbd6dc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir esas ideal bölgesinde her ideal tek bir elemanla üretilir. İki değişkenli polinomların $F[x, y]$ halkası böyle değildir: $(x, y)$ idealinin iki üretece ihtiyacı vardır (@prop:pring-not-principal). $F[x, y]$ halkasının bir idealinin kaç üretece ihtiyacı olabilir? $(x, y)^n$ ideali $n + 1$ tek terimli ile üretilir: $x^n, x^{n-1}y, \dots, y^n$. Bunların hiçbiri atılamaz. Yani bir üst sınır yoktur. Ama $F[x, y]$ halkasının her idealinin sonlu bir üreteç kümesi vardır. Bu, Hilbert taban teoremidir ve herhangi sonlu sayıda değişkenli polinomlar için geçerlidir.

En basit durum fikri gösterir. Tek terimlilerle üretilen bir $F[x, y]$ idealini, içerdiği her $x^a y^b$ tek terimlisi için bir $(a, b)$ noktası olacak biçimde, düzlemde bir nokta kümesi olarak çizeriz. İdeal her noktayla birlikte, onun üstündeki ve sağındaki bütün çeyrek düzlemi de içerir. Küme bir merdivene benzer ve ideal için gereken üreteçler merdivenin köşeleridir (@fig:noeth-opening). Çeyrek düzlemdeki bir merdivenin yalnızca sonlu sayıda köşesi vardır.

::: figure fig:noeth-opening {fig=a4-noeth-opening width=0.6}
$F[x, y]$ halkasının $I = (x^5, x^3y, xy^2, y^4)$ tek terimli ideali. Bir $(a, b)$ noktası $x^a y^b$ tek terimlisini gösterir. Gölgeli bölge $I$ idealinin tek terimlilerini içerir ve dört köşesi dört üreteçtir. Merdivenin altındaki on nokta $I$ dışındaki tek terimlilerdir ve sınıfları $F[x, y]/I$ halkasının bir tabanını oluşturur.
:::

Bu bölüm, Noether'in ideal teorisinin temeline koyduğu bir koşuldan başlar. Her artan ideal zinciri duruyorsa, halka *artan zincir koşulunu* sağlar. Bu koşul, her idealin sonlu üreteçli olmasını istemekle aynıdır. Bölüm 4 bu koşulu, tek türlü çarpanlamayı ispatlamak için esas ideal bölgelerinde kullandı. Burada koşul, Noether halkasının tanımı olur ve modüller için de geçerlidir.

Bölümün geri kalanı bu koşulu kullanır. Hilbert taban teoremi, $R$ bir Noether halkasıysa $R[x]$ halkasının da Noether halkası olduğunu söyler. Dickson lemması, tek terimli idealler için merdiven resmini verir. Bazı polinomların ortak sıfırlarının kümesi olan bir varyete, bu polinomlardan sonlu sayıda olanının sıfır kümesidir. Bir Noether tamlık bölgesinde her eleman indirgenemez elemanların çarpımına ayrılır, ama bu her zaman tek türlü olmaz; ayrıca her ideal sonlu sayıda primer idealin kesişimidir. Bölüm, azalan zincir koşulu ve Artin halkalarıyla biter. Bir Go paketi tek terimli ideallerle hesap yapar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- artan zincir koşulunun üç denk biçimini söylemek ve bunların denk olduğunu ispatlamak;
- bölüm halkalarını ve bölüm modüllerini, alt modülleri, sonlu üreteçliliği ve bölümdeki örnekleri kullanarak bir halkanın ya da modülün Noether olup olmadığına karar vermek;
- Hilbert taban teoremini baş katsayı idealleriyle ispatlamak ve $F[x_1, \dots, x_n]$ ile $\mathbb{Z}[x_1, \dots, x_n]$ halkalarının Noether halkası olduğunu çıkarmak;
- bir tek terimli idealin minimal üreteçlerini ve merdivenini bulmak ve Dickson lemmasını kullanmak;
- birkaç polinomun sıfır kümesini betimlemek ve her varyetenin neden sonlu sayıda denklemle tanımlandığını açıklamak;
- bir Noether tamlık bölgesinde indirgenemez elemanlara çarpanlamaların var olduğunu göstermek;
- primer idealleri tanımak ve $\mathbb{Z}$ halkasının bir idealini ya da bir tek terimli idealini primer ideallere ayırmak;
- artan zincir koşulunu azalan olandan ayırmak ve her birine örnekler vermek.

## Ön koşullar

Bölüm 1 ve 2'den [[ideal|idealler]], [[generated-ideal|üretilen idealler]], [[quotient-ring|bölüm halkaları]], [[prime-ideal|asal idealler]] ve [[maximal-ideal|maksimal idealler]] ile idealler için karşılık teoremi (@thm:rquo-correspondence) gerekir. Bölüm 4'ten [[principal-ideal-domain|esas ideal bölgeleri]], [[irreducible-element|indirgenemez elemanlar]] ve [[unique-factorization-domain|tek türlü çarpanlama bölgeleri]] ile @lem:ufd-ascending-principal içindeki esas ideal zincirleri gerekir. Bölüm 5'ten bir ve birkaç değişkenli [[polynomial-ring|polinom halkaları]] gerekir. Bölüm 8'den [[module|modüller]], [[submodule|alt modüller]] ve [[quotient-module|bölüm modülleri]] ile modüller için izomorfizma teoremleri (@thm:modh-isomorphism-theorems) gerekir. A1'den [[vector-space|vektör uzayları]] ve [[dimension|boyut]] gerekir.
