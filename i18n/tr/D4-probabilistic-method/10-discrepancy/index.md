---
title: "Diskrepans ve Spencer'ın altı standart sapma teoremi"
source: content/D4-probabilistic-method/10-discrepancy/index.md
source_hash: "5a6ec40a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n$ noktamız ve noktalardan oluşan $m$ kümemiz var. Her noktayı, her kümede yaklaşık olarak aynı sayıda kırmızı ve mavi nokta olacak biçimde, kırmızıya ya da maviye boyamak istiyoruz. Kırmızı için $+1$, mavi için $-1$ yazın. O zaman bir boyama, işaretlerden oluşan bir vektördür ve bir kümede kırmızıların mavilerden fazlalığı, işaretlerin küme üzerindeki toplamıdır. @fig:dsc-opening bir örnek gösteriyor.

::: figure fig:dsc-opening {fig=d4-dsc-opening width=1}
Sekiz nokta üzerinde sekiz küme (tohum 5). $i$ satırı $S_i$ kümesidir ve gölgeli bir hücre, sütununun noktasının $S_i$'de olduğu anlamına gelir. Her hücre $1/2$ olasılıkla gölgelidir. Sütunların üstündeki işaretler bir $\chi$ boyaması verir, sağdaki sayılar ise $\chi(S_i)$ toplamlarıdır. (a) Bütün noktalar kırmızıdır, dolayısıyla toplamlar kümelerin büyüklükleridir ve 2 ile 6 arasındadır. (b) Her toplamın $-1$, $0$ ya da $1$ olduğu bir en iyi boyama. Bu kümeler için @thm:dsc-random teoreminin sınırı $\sqrt{16 \ln 16} = 6.66$'dır.
:::

Rastgele bir boyamada her toplamın beklenen değeri 0, standart sapması en çok $\sqrt{n}$'dir. $n$ nokta üzerinde $n$ kümeden oluşan birçok sistem için, $n$ toplamın en büyüğü o zaman $\sqrt{n \ln n}$ mertebesindedir. Demek ki rastgele bir boyama iyidir, ama en iyi değildir. Spencer 1985'te, $n$ nokta üzerindeki $n$ küme için, her toplamı en çok $6 \sqrt{n}$, yani altı standart sapma olan bir boyamanın her zaman bulunduğunu ispatladı. İspat noktaları turlar hâlinde boyar ve her tur, çok sayıda boyamaya güvercin yuvası ilkesini uygular.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- küçük küme sistemlerinin diskrepansını hesaplamak ve rastgele bir boyamanın $\sqrt{2 n \ln(2m)}$ sınırını ispatlamak;
- $n$ mertebeli bir Hadamard matrisinin kümelerinin diskrepansının en az $\sqrt{n}/2$ olduğunu ve $n$ rastgele kümeden oluşan sistemlerin çoğunun diskrepansının $\sqrt{n}/8$'den büyük olduğunu ispatlamak;
- kısmi boyama lemmasını kutularla ve güvercin yuvası ilkesiyle ispatlamak;
- $n$ nokta üzerindeki $n$ kümenin diskrepansının en çok $120 \sqrt{n}$ olduğunu ispatlamak ve Spencer'ın 6 sabitini ifade etmek;
- Beck ve Fiala'nın $2t - 1$ sınırını yüzen bir boyama ve doğrusal cebirle ispatlamak;
- kalıtsal ve doğrusal diskrepansı tanımlamak ve doğrusal diskrepansın kalıtsal diskrepansın en çok iki katı olduğunu ispatlamak;
- dört boyama algoritmasını program olarak çalıştırmak ve boyamalarını karşılaştırmak.

## Ön koşullar

Bölüm 1'den [[hypergraph|hiperçizgeler]] (@def:fmm-hypergraph) ve [[property-b|B özelliği]] (@def:fmm-property-b) gerekir. P1'den [[independent-random-variables|bağımsız rastgele değişkenler]], Hoeffding eşitsizliği (@thm:hoeffding), birleşim sınırı (@thm:union-bound) ve Markov eşitsizliği (@thm:markov-inequality) gerekir. A1'den [[orthogonal-matrix|ortogonal matrisler]] (@def:orthogonal-matrix, @prop:orthogonal-matrix), [[rayleigh-quotient|Rayleigh bölümü]] (@def:rayleigh-quotient) ve bilinmeyenlerinin sayısı denklemlerinin sayısından fazla olan bir [[homogeneous-system|homojen sistemin]] 0'dan başka bir çözümü olduğu (@cor:more-unknowns) gerekir. F1'den [[pigeonhole-principle|güvercin yuvası ilkesi]] ve [[binomial-coefficient|binom katsayıları]], D1'den ilkenin genel biçimi (@thm:pigeonhole-general) gerekir. N3'ten [[hamming-distance|Hamming uzaklığı]] (@def:ms-hamming-distance) gerekir.
