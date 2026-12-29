---
title: "Morley rankı ve tümüyle aşkın teoriler"
source: content/F8-model-theory/10-morley-rank/index.md
source_hash: "973db28e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{C}^2$ düzlemini ve onun üç tanımlanabilir alt kümesini alın: bir nokta, $y = x^2$ eğrisi ve düzlemin kendisi. Bir noktanın boyutu $0$, eğrinin boyutu $1$, düzlemin boyutu $2$'dir. Bunun alışılmış nedeni cebirden ya da geometriden gelir. Yalnızca sayan bir neden de vardır. Düzlemin içinde sonsuz sayıda ayrık eğri, eğrinin içinde de sonsuz sayıda ayrık nokta vardır. @fig:morr-opening ikisini de gösterir.

::: figure fig:morr-opening {fig=f8-morr-opening width=0.95}
Bir nokta, bazı noktalarıyla bir eğri ve $y = x^2 + c$ ayrık eğrilerinden bazılarıyla bir düzlem. Resim yalnızca gerçek noktaları gösterir. Metindeki kümeler $\mathbb{C}^2$ içindedir ve her aile sonsuza kadar sürer.
:::

Morley bu sayımı, cebire ihtiyaç duymayan bir tanıma dönüştürdü. Boş olmayan tanımlanabilir bir kümenin rankı en az $0$'dır. İçinde, rankı en az $\alpha$ olan sonsuz sayıda ayrık tanımlanabilir küme varsa rankı en az $\alpha + 1$'dir. Ortaya çıkan sayı bir ordinaldir ya da hiçbir sınır yoktur.

Rankı olan tanımlanabilir bir küme, artık parçalanamayan sonlu sayıda parçaya ayrılır ve bunların sayısı derecedir. Sayılabilir bir dilde, ancak ve ancak her sayılabilir küme üzerinde yalnızca sayılabilir sayıda tip varsa her formülün bir rankı vardır. En basit sonsuz kümeler, yani rankı $1$ ve derecesi $1$ olanlar, vektör uzayları gibi, tabanları olan bir boyut taşır. Rankı olan sonsuz bir cisim cebirsel kapalıdır.

Kısım 10.1-10.3 rankı ve dereceyi tanımlar. Kısım 10.4 rankı tiplerin sayısıyla karşılaştırır. Kısım 10.5-10.7 güçlü minimal kümeleri, tabanlarını ve boyutlarını inceler. Kısım 10.8 ve 10.9 gruplara ve cisimlere geçer.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. örneklerde tanımlanabilir bir kümenin Morley rankını ve Morley derecesini hesaplamak;
2. rankı aynı olan tipler arasında bir tipi belirleyen formülü bulmak;
3. bir teorinin ω-kararlı olup olmadığına karar vermek ve olmadığını bir formül ağacıyla ispatlamak;
4. bir kümenin güçlü minimal olduğunu göstermek ve onda tabanlar ve boyutlar bulmak;
5. rankı bir boyut olarak kullanmak ve onu ailelerde hesaplamak;
6. rankı olan gruplar ve cisimler için azalan zincirleri, bağlantılı bileşeni ve dereceyi kullanmak.

## Ön koşullar

Bölüm 1'den [[partial-elementary-map|kısmi elemanter dönüşümlere]] (@def:mstr-partial-elementary), [[model-theoretic-algebraic-closure|yapıda cebirsel kapanışa]] (@def:mstr-closure) ve onun kurallarına (@prop:mstr-closure-rules) ihtiyacınız var. Bölüm 5'ten cebirsel kapalı bir cismin tanımlanabilir alt kümelerine (@cor:acfm-line) ihtiyacınız var. Bölüm 7'den tiplere ve onların nasıl gerçeklendiğine (@prop:mtyp-realize) ve $\aleph_0$-doygun modellere (@def:mtyp-saturated, @lem:mtyp-extend-one) ihtiyacınız var. F2'den König lemmasına (@thm:psc-konig) ihtiyacınız var. F3'ten [[ordinal|ordinallere]] ve Zorn lemmasına (@thm:cho-zorn) ihtiyacınız var. Kısım 10.9, A5'ten Galois teorisinin temel teoremini (@thm:ftgt-fundamental) ve Hilbert 90 teoremini (@thm:kumm-hilbert90) kullanır.
