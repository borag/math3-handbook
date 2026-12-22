---
title: "Cartan alt cebirleri ve kök uzayı ayrışımı"
source: content/A9-lie-algebras/06-root-space-decomposition/index.md
source_hash: "ef06d4ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_3$'te bir köşegen matrisle alınan parantez, her $E_{ij}$ matris birimini bir sayıyla çarpar. $i \neq j$ için bu sayılar, köşegen matrisin altı doğrusal fonksiyonudur. Vektör olarak çizildiklerinde bunlar düzgün bir altıgenin köşeleridir (@fig:rtsp-opening).

::: figure fig:rtsp-opening {fig=a9-rtsp-opening width=0.75}
$\mathfrak{sl}_3$ için altı $\varepsilon_i - \varepsilon_j$ fonksiyonu, düzlemde vektörler olarak. Her köşe, $\operatorname{diag}(h_1, h_2, h_3)$ matrisinin üzerinde $h_i - h_j$ ile etki ettiği $E_{ij}$ matris birimini taşır. Merkezdeki $0$ noktası köşegen matrislerin yerini tutar.
:::

Bu bölüm, $\mathbb{C}$ üzerindeki her yarı basit $L$ Lie cebirinde böyle bir resim bulur. Köşegen matrislerin yerini bir $H$ alt cebiri, altı köşenin yerini de $H$ üzerindeki doğrusal fonksiyonların sonlu bir kümesi, yani kökler alır. Her kök, $L$'nin içinde $\mathfrak{sl}_2$'nin kendine ait bir kopyasıyla birlikte gelir. Bu kopyaların Bölüm 2'den bildiğimiz modülleri, kökler üzerine güçlü koşullar koyar. Sonunda kökler, iç çarpımı olan gerçek bir uzayda vektörlerdir ve onları klasik cebirler için hesaplarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir alt cebirin toral olup olmadığına karar vermek ve bir modülü ağırlık uzaylarına ayırmak;
- maksimal bir toral alt cebirin kendi merkezleyenine eşit olduğunu ispatlamak ve bir alt cebirin Cartan alt cebiri olduğunu ya da olmadığını göstermek;
- bir matris Lie cebirinin köklerini, kök uzaylarını ve eş köklerini hesaplamak;
- bir köke ait $\mathfrak{sl}_2$ kopyasını bulmak ve bunu, kök uzaylarının boyutunun $1$ olduğunu ispatlamak için kullanmak;
- kök dizilerini hesaplamak ve $\beta(h_\alpha)$ tam sayısını bir diziden okumak;
- Killing formunun, köklerin gerçek germesi üzerinde bir iç çarpım verdiğini ispatlamak;
- $\mathfrak{sl}_n$, $\mathfrak{so}_n$ ve $\mathfrak{sp}_{2n}$'nin köklerini yazmak ve saymak.

## Ön koşullar

Bölüm 1'den [[lie-module|modüller]], klasik cebirler ve bunların blok biçimleri (@ex:lalg-block-shapes) gerekir. Bölüm 2'den $\mathfrak{sl}_2$'nin indirgenemez $V(m)$ modülleri (@thm:sltw-classification) ve $\mathfrak{sl}_2$ için tam indirgenebilirlik gerekir. Bölüm 3'ten [[nilpotent-lie-algebra|nilpotent cebirler]], Engel teoremi ve çözülebilir bir cebirin üçgensel biçimi gerekir. Bölüm 4'ten [[killing-form|Killing formu]] gerekir: bu form değişmezdir, yarı basit bir cebir üzerinde dejenere değildir ve onu klasik cebirler için biliyoruz. Bölüm 5'ten [[abstract-jordan-decomposition|soyut Jordan ayrışımı]] gerekir. A2'den dual uzay (Bölüm 3), birbiriyle değişmeli köşegenleştirilebilir operatörler (Bölüm 4) ve çift doğrusal formlar (Bölüm 10) gerekir. A1'den pozitif tanımlı matrisler (Bölüm 12) gerekir.

## Gösterim kuralları

Cisim $\mathbb{C}$'dir ve bütün Lie cebirleri ile modüller sonlu boyutludur. Aksini söylemedikçe $L$, $\mathbb{C}$ üzerinde yarı basit bir Lie cebiridir ve $\kappa$ onun Killing formudur. Bu kitapta $0$ cebiri yarı basit değildir. Onun için $H = 0$ olurdu, hiç kökü olmazdı ve ispatlanacak bir şey kalmazdı.

Bölüm 2'de $h$ harfi $\mathfrak{sl}_2$'nin bir elemanıydı. Burada $H$, $L$'nin bir alt cebiri, $h$ de $H$'nin herhangi bir elemanıdır. $\mathfrak{sl}_2$'nin elemanı, indisi bir $\alpha$ kökü olmak üzere, $h_\alpha$ olarak geri gelir. $H$'nin dual uzayı için $H^*$ yazarız (@def:dual-space). Elemanları $H \to \mathbb{C}$ doğrusal fonksiyonlarıdır. Köşegen matrisler üzerinde $\varepsilon_i$, $i$ yerindeki köşegen elemanını veren fonksiyondur.
