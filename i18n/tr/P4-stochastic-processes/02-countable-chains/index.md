---
title: "Sayılabilir uzaylarda Markov zincirleri"
source: content/P4-stochastic-processes/02-countable-chains/index.md
source_hash: "3f960191"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\{0, 1, 2, \ldots\}$ üzerindeki bir yürüyüş $0.4$ olasılıkla yukarı, $0.6$ olasılıkla aşağı adım atar ve aşağı adım atamadığında $0$'da kalır. Go fonksiyonu `Simulate`, $3$ tohumuyla, $0$'dan başlayan $10^6$ adım boyunca ortalama konumu $1.980$ olarak verir. Bu bölüm, her başlangıçtan, ortalamanın $1$ olasılıkla $2$'ye yakınsadığını ispatlar. Yukarı adım olasılığı $\frac12$ olan yürüyüş de $0$'a tekrar tekrar geri döner. Ama $0$'da geçirdiği zamanın oranı $0$'a yakınsar.

P1, Bölüm 12 böyle soruları sonlu bir küme üzerindeki zincirler için yanıtladı. Orada her indirgenemez zincirin tek bir durağan dağılımı vardır ve yol boyunca alınan ortalamalar onun ortalamalarına yakınsar. Sonsuz bir kümede zincir uzaklara sürüklenebilir ya da o kadar yavaş geri dönebilir ki hiçbir durağan dağılım bulunmaz. Bu bölüm, sayılabilir bir küme üzerindeki zincirleri tek bir araçla, zincirin bir durumdan gezintileriyle, geçici, sıfır kalıcı ve pozitif kalıcı zincirler olarak ayırır. Gezintiler bağımsızdır, dolayısıyla büyük sayılar güçlü yasası onlara uygulanır. Bu yasa durağan dağılımı, zincirler için ergodik teoremi ve bir bağlaşımla birlikte $X_n$'nin dağılımının yakınsamasını verir (@fig:cmc-map).

::: figure fig:cmc-map {fig=p4-cmc-map width=1.0}
Bölümün tek diyagramda özeti. Sayılabilir bir küme üzerindeki indirgenemez bir zincir geçici ya da kalıcıdır; kalıcı bir zincir ise sıfır kalıcı ya da pozitif kalıcıdır. Pozitif kalıcı bir zincirin bir durağan dağılımı vardır ve zincir ergodik teoreme uyar. Zincir ayrıca aperiyodikse $X_n$'nin dağılımı durağan dağılıma yakınsar. Her kutunun yanındaki not, oraya götüren koşulu ya da aracı adlandırır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki durumlu bir zinciri günlük verilere uydurmak ve yağışlı günlerin uzun vadeli oranını ve bir kuru dönemin ortalama uzunluğunu öngörmek;
- ulaşma zamanlarını, ilk dönüş zamanlarını ve güçlü Markov özelliğini sayılabilir bir küme üzerinde kullanmak;
- bir yolu bir durumdan gezintilerine bölmek ve bunların bağımsızlığını kullanmak;
- bir zincirin değişmez ölçülerini bulmak ve onlardan zincirin pozitif kalıcı olup olmadığına karar vermek;
- zincirler için ergodik teoremi ispatlamak ve onu simülasyonla ortalamaları kestirmek için kullanmak;
- aperiyodik pozitif kalıcı bir zincirin dağılımının yakınsadığını bağlaşımla ispatlamak ve periyodik hâli betimlemek.

## Ön koşullar

P1'den Bölüm 12 gerekir: [[irreducible-chain|indirgenemez zincirler]], bir durumun [[period|periyodu]], [[recurrent-state|kalıcı]] ve [[transient-state|geçici durumlar]], [[positive-recurrent-state|pozitif kalıcılık]], [[stationary-distribution|durağan dağılımlar]], [[total-variation-distance|toplam varyasyon uzaklığı]] ve [[coupling|bağlaşımlar]]. P3'ten, ortalaması sonsuz olan değişkenler için biçimiyle birlikte [[kolmogorov-strong-law|Kolmogorov'un güçlü yasası]] (Bölüm 4), [[stopping-time|durma zamanları]] (Bölüm 10) ve [[strong-markov-property|güçlü Markov özelliğiyle]] birlikte [[canonical-markov-chain|kanonik zincir]] (Bölüm 12) gerekir. @thm:kext-ionescu-tulcea, bir Polonya durum uzayı için, bir zincirin $0$ anından başlayan dağılımını yollar uzayı üzerinde kurar. Durum uzayı sayılabilir olduğundan burada P3, Bölüm 12 yeter.
