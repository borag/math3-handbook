---
title: "Serre'in sonluluk ve sıfırlanma teoremleri"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/index.md
source_hash: "1a49ec69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{P}^3$'te kesişmeyen iki $L_1$ ve $L_2$ doğrusu alın ve $X$ bunların birleşimi olsun. $L_1$ üzerinde $0$, $L_2$ üzerinde $1$ değerini alan $f$ fonksiyonu $X$'in tamamında tanımlıdır (@fig:sfin-skew). Bu, $\mathbb{P}^3$ üzerindeki bir formun kısıtlaması mıdır?

::: figure fig:sfin-skew {fig=g14-sfin-skew width=0.6}
İki aykırı doğru ve birleşimleri üzerindeki $f$ fonksiyonu. $\mathbb{P}^3$ üzerindeki hiçbir sabitin kısıtlaması $f$ değildir.
:::

Değildir: derecesi $0$ olan bir form bir sabittir. Ama $L_1$ doğrusu $x_0 = x_1 = 0$, $L_2$ doğrusu $x_2 = x_3 = 0$ olsun. O zaman $x_0f$ çarpımı $L_1$ üzerinde $0$, $L_2$ üzerinde $x_0$'dır, dolayısıyla $x_0$'ın kısıtlamasıdır. $x_2f$ ise iki doğru üzerinde de $0$'dır. Herhangi bir koordinatla çarpmadan sonra engel ortadan kalkar. $f$'nin tek boşluğu verdiğini göreceğiz: her $m \neq 0$ derecesinde $X$ üzerindeki bütün kesitler formların kısıtlamalarıdır.

Bu, $\mathbb{P}^n$'nin her $X$ kapalı alt şeması için olur. Her derecede, formların kısıtlaması olmayan kesitler yalnızca sonlu sayıda boyut tutar ve bütün büyük derecelerde hiç yoktur. $n \geq 2$ için $m$ derecesindeki boşluk bir $H^1(\mathcal{I}(m))$ kohomoloji grubudur. Bunun nedeni, Serre'in projektif şemalar üzerindeki bütün $\mathcal{F}$ koherent demetleri hakkındaki bir teoremidir: $H^i(\mathcal{F})$ grupları sonludur ve $i > 0$ ve bütün büyük $m$'ler için $H^i(\mathcal{F}(m)) = 0$'dır.

Bu bölümde bu teoremi ispatlar ve kullanırız. Teorem koherent demetleri dereceli modüllere dönüştürür, bol demetleri tanır ve bütün has morfizmalar için sonluluğa götürür. Gruplar sonlu olduğu için Euler karakteristiğini ve aritmetik cinsi tanımlayabiliriz. Sonunda $m$'nin ne kadar büyük olması gerektiğini sorarız ve bunu bütün $i$'ler için birlikte tek bir sayı cevaplar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- projektif şemalar üzerindeki koherent demetler için sonluluğu ve sıfırlanmayı, derece üzerinden azalan tümevarımla ispatlamak;
- koherent demetler ile dereceli modüller arasında geçiş yapmak ve bir alt şemanın projektif olarak normal olup olmadığına $H^1$ ile karar vermek;
- bir tersinir demetin bol olup olmadığını kohomolojiyle test etmek ve testi bileşenlere ve sonlu örtülere taşımak;
- bir önermeyi bütün koherent demetler için dévissage ile ispatlamak ve bunu has morfizmalar altındaki direkt görüntülere uygulamak;
- tam dizilerden Euler karakteristiklerini ve aritmetik cinsleri hesaplamak;
- bir demetin düzenliliğini bir kohomoloji tablosundan bulmak ve denklemlerin derecelerini bundan okumak.

## Ön koşullar

Bölüm 1'den, modüller için kohomolojinin karşılaştırılması (@thm:shfc-compare), boyutun üzerindeki derecelerde sıfır olma (@thm:shfc-vanishing), kapalı bir alt küme üzerindeki bir demetin kohomolojisi (@eq:shfc-closed) ve demetlerin filtrasyonları (@lem:shfc-filtration) gerekir. Yüksek direkt görüntüler de gerekir (@prop:shfc-direct-image, @cor:shfc-leray).

Bölüm 2'den afin şemalar (@thm:cech-affine), az sayıda afin kümeyle örtüler (@cor:cech-bound, @thm:cech-compare) ve direkt görüntüler (@thm:cech-direct-image, @cor:cech-affine-morphism, @prop:cech-projection) gerekir. Düz taban değişimi (@thm:cech-flat-base-change) ve çarpımlar (@thm:cech-kunneth) da gerekir.

Bölüm 3'ten $\mathcal{O}(m)$'nin kohomolojisi (@thm:cpsp-cohomology, @cor:cpsp-numbers), hiperyüzeyler ve tam kesişimler (@prop:cpsp-hypersurface, @thm:cpsp-intersection) ve $\mathbb{P}^n$ üzerindeki Koszul kompleksi (@lem:cpsp-koszul) gerekir. Bir çözüm, $\mathbb{P}^1$ üzerindeki vektör demetlerinin parçalanmasını kullanır (@thm:cpsp-splitting).

G13'ten projektif şemalar üzerindeki koherent demetler (@thm:qcoh-serre, @thm:qcoh-gamma-star, @prop:qcoh-extend-coherent), doygun ideal (@thm:prj-saturation) ve Veronese gömmeleri (@prop:prj-veronese, @prop:prj-maps, @exr:lbd-segre) gerekir. Has morfizmalar (@prop:vlc-image, @prop:vlc-graph, @prop:vlc-finite-proper), Chow lemması (@exr:prj-chow) ve bol demetler (@def:lbd-ample, @lem:lbd-ample-rules, @thm:lbd-ample) de gerekir.

A10'dan beş lemması (@thm:chcx-five) ve bir kompleksin Euler karakteristiği (@prop:chcx-euler) gerekir. A7'den tam kapalı bölgeler (@prop:intx-normal-local, @prop:intx-ufd-normal) ve bir alıştırma için ilişkili asallar (@prop:pdec-ass-finite) gerekir.
