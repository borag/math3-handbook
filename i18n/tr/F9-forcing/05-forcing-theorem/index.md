---
title: Adlar ve zorlama teoremi
source: content/F9-forcing/05-forcing-theorem/index.md
source_hash: "706f2499"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kümeler teorisinin bir $M$ modeli sayılabilirdir ve onun dışında, $M$'nin içermediği bir $G$ jenerik filtresi vardır. $G$'yi $M$'ye eklemek ve daha büyük bir $M[G]$ modeli elde etmek istiyoruz. Ama $G$ ile birlikte başka hangi kümelerin gelmesi gerektiğine kim karar verir? Peki $M$'deki hiç kimse $G$'yi göremiyorsa, $M[G]$'de neyin doğru olduğunu nasıl bulabiliriz? Her iki sorunun cevabı aynı fikirdir. Her yeni kümeyi, bir eleman ve bir koşuldan oluşan ikililerin bir listesiyle betimleriz. Liste $M$'dedir. Listenin hangi girişlerinin sayılacağına filtre karar verir.

::: figure fig:fnam-opening {fig=f9-fnam-opening width=0.95}
Üç koşulu $\mathbb{1}$, $a$ ve $b$ olan kısmi sıralı küme için iki girişli bir ad. Filtre $a$'yı içeriyorsa birinci giriş sayılır ve değer $\{0\}$ olur. $b$'yi içeriyorsa ikinci giriş sayılır ve değer $\{1\}$ olur.
:::

@fig:fnam-opening böyle bir listeyi gösterir; bu listeye ad deriz. $M$'deki bir kişi listeyi okuyabilir ama değerini bilemez. Ama bu kişi her koşulun neyi garanti ettiğini söyleyebilir. Bu bölümün zorlama teoremi bunun yeterli olduğunu söyler: $M[G]$'de doğru olan her şey $G$'nin bir koşulu tarafından garanti edilir ve $M$ hangi koşulun neyi garanti ettiğini söyleyebilir.

Kısım 5.1, girişlerinde yalnızca boş ad bulunan bütün adları bulur. Kısım 5.2 adları ve değerlerini tanımlar ve $M[G]$'yi kurar. $M[G]$'nin ordinalleri $M$'ninkilerle aynıdır ve $M[G]$, ZF'nin $M$'yi ve $G$'yi içeren en küçük geçişken modelidir. Kısım 5.3 zorlama bağıntısını tanımlar. Kısım 5.4 yalnızca koşullardan söz eden ikinci bir bağıntı tanımlar; böylece $M$ onu okuyabilir. Kısım 5.5 ikisinin aynı olduğunu ispatlar. Kısım 5.6 ZFC'nin her aksiyomu için bir ad bulur ve böylece $M[G]$, ZFC'nin bir modelidir. Kısım 5.7 adlarla çalışmak için araçlar verir. Kısım 5.8 bir zorlama argümanının neyi, hangi teoride ispatladığını söyler. Kısım 5.9 sonlu durumu bir programa verir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- verilen bir filtre için bir adın değerini bulmak ve betimlediğiniz kümeler için adlar yazmak;
- $M[G]$ jenerik genişlemesinin ne olduğunu ve ordinallerinin neden $M$'ninkilerle aynı olduğunu söylemek;
- bir koşulun bir ad hakkında neyi zorladığına karar vermek ve mantıksal işaretler için kuralları kullanmak;
- zorlama bağıntısının neden $M$'de tanımlanabildiğini açıklamak ve zorlama teoremini ispatlamak;
- ZFC'nin her aksiyomunu $M[G]$'de bir adla ispatlamak;
- adları bir antizincir üzerinde yapıştırmak ve bir sayı kümesinin adının yerine bir güzel ad koymak;
- $M[G]$ hakkındaki bir ispatı, bir önermenin ZFC ile tutarlı olduğunun ispatına dönüştürmek;
- sonlu bir kısmi sıralı küme için zorlama bağıntısını hesaplamak.

## Ön koşullar

Bölüm 4'ten zorlama kısmi sıralı kümelerine, yoğun kümelere ve jenerik filtrelere ihtiyacınız vardır (@def:fpos-poset, @def:fpos-dense, @def:fpos-generic). Ayrıca jenerik filtrelerin varlığına (@cor:fpos-generic-exists) ve bir jenerik filtrenin, elemanlarından birinin altında yoğun olan kümelerle kesiştiği olgusuna (@prop:fpos-dense-below) ihtiyacınız vardır. Kısım 5.8 Boole tamlamasını kullanır (@thm:fpos-completion). Bölüm 1'den mutlak formüllere (@thm:absm-delta-zero), sınıflar üzerinde özyinelemeye ve onun mutlaklığına (@thm:absm-recursion), aksiyomlar için testlere (@prop:absm-axiom-tests) ve sonlu listelerin sayılabilir geçişken modellerine (@thm:absm-ctm) ihtiyacınız vardır. F3'ten Zorn lemmasına (@thm:cho-zorn) ihtiyacınız vardır. Bölüm 2 ve 3 gerekli değildir.
