---
title: Dialectica yorumu ve gerçeklenebilirlik
source: content/F13-proof-theory/07-dialectica/index.md
source_hash: "3d3bbf38"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir öğretmen sınıfta, belirli bir özelliği olan bir sayının var olduğunu ispatlar. Bir öğrenci elini kaldırır: “Hangi sayı?” Öğretmen bazen ispatın bir satırını gösterebilir. Bazen de ispat çelişkiyle yapılmıştır ve böyle bir satır yoktur. O zaman ispat bu sayı hakkında hiçbir şey söylemez mi?

Birçok durumda, onun nasıl hesaplanacağını söyler. 1941'den 1978'e kadar geçen yıllarda mantıkçılar, bir ispatı bir program olarak okumanın birkaç yolunu buldu. Bu yollar Peano aritmetiğindeki her ispat için, çelişkiyle ispatlar için de işler. Teorem “her $x$ için bir $y$ vardır” diyorsa ve bir bilgisayar bu ikiliyi kontrol edebiliyorsa, ispat, $x$'ten $y$'yi hesaplayan bir program içerir. Bu bölüm bu programın nasıl çıkarılacağını gösterir.

Sayılar üzerindeki her $f$ fonksiyonu için $f(i) \le f(i + 1)$ olan bir $i$ yeri vardır. Bir ispat, $f$'nin en küçük değerini aldığı bir yeri alır. Başka bir ispat, böyle bir yere rastlayana kadar soldan yürür. @fig:dial-opening içindeki resimde iki cevap farklıdır. Bölümün sonunda bir program birinci ispatı ikincisine dönüştürür.

::: figure fig:dial-opening {fig=f13-dial-opening width=0.95}
Başta 5, 3, 2, 2 değerlerini, çok daha sonra da 0 değerini alan bir fonksiyon. İkinci ispat soldan yürür ve $i = 2$'de durur. Birinci ispat, istediğiniz kadar uzakta olabilen en küçük değerin yerini gösterir.
:::

Kısım 7.1-7.4 klasik mantığı yoldan kaldırır. @sec:dial-heyting, $\mathsf{PA}$'yı Heyting aritmetiğine, yani çelişkiyle ispatları olmayan aritmetiğe çevirir. @sec:dial-realizability, bu aritmetiğin ispatlarının her birini bir bilgisayar programı olarak okur. @sec:dial-friedman, “her $x$ için bir $y$ vardır” biçimindeki hiçbir teoremin kaybolmadığını gösterir. Kısım 7.5-7.7, programların yerine tipli terimler koyar ve Gödel'in, biri tanıklar, biri karşı örnekler için iki terim listesi olan yorumuna ulaşır. Kısım 7.8 ve 7.9 bunun kazancını toplar. T sisteminin hangi fonksiyonları hesaplayabildiğini buluruz ve hiçbir sınırdan söz etmeyen bir ispattan, diziler için bir sınır okuruz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- Peano aritmetiğindeki bir ispatı Heyting aritmetiğindeki bir ispata çevirmek ve neyin kaybolduğunu söylemek;
- bir cümleyi gerçekleyen bir program yazmak ve $\mathsf{HA}$'nın bazı cümleleri ispatlamadığını programlarla göstermek;
- bir çelişkiyle ispatı Friedman çevirisiyle ortadan kaldırmak;
- verilen bir $A$ formülü için $A^D$'yi hesaplamak ve koşullu önermenin maddesini açıklamak;
- bir türetimi kural kural izlemek ve onun terimlerini yazmak;
- T sisteminin hesapladığı fonksiyonların tam olarak $\mathsf{PA}$'nın tam olduğunu ispatladığı fonksiyonlar olduğunu ispatlamak;
- sınırlı monoton bir dizinin, verilen bir süre boyunca sakin kaldığı yer için bir sınır bulmak.

## Ön koşullar

F2'den doğal çıkarımı (@def:pnd-intuitionistic, @def:fnd-forall-rules, @def:fnd-exists-rules) bilmeniz gerekir. F5'ten s-m-n teoremiyle birlikte programların numaralarını (@thm:halt-smn) ve durma problemini (@thm:halt-halting) bilmeniz gerekir. F7'den önerme mantığı için negatif çeviriyi (@def:cuho-negative, @prop:cuho-double-negation) ve T sistemini (@def:indt-system-t, @thm:indt-system-t-sn) bilmeniz gerekir. Bölüm 1'den $\mathsf{PRA}$'nın dilini (@def:hilp-pra, @lem:hilp-indicator) bilmeniz gerekir. Yalnızca @sec:dial-system-t kısmı Bölüm 5'i gerektirir (@def:ptot-provably-total, @lem:ptot-search, @thm:ptot-classification).

Gödel'in yorumuna olabildiğince çabuk ulaşmak istiyorsanız Kısım 7.1, 7.2, 7.6 ve 7.7'yi okuyun ve tipler için @sec:dial-modified kısmının ilk yarısını alın.
