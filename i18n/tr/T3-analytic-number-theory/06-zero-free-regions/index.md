---
title: "Sıfırsız bölgeler"
source: content/T3-analytic-number-theory/06-zero-free-regions/index.md
source_hash: "15662111"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\zeta(s)$ fonksiyonunun $\sigma = 1$ doğrusu üzerinde sıfırı yoktur ve asal sayı teoremi bundan çıkar (Bölüm 3). Ama teorem, hatasının büyüklüğü hakkında hiçbir şey söylemez. Bir $\rho = \beta + i\gamma$ sıfırı, $\psi(x)$'te büyüklüğü yaklaşık $\frac{x^\beta}{|\rho|}$ olan bir dalga oluşturur. Demek ki hata, sıfırların doğruya ne kadar yaklaştığına bağlıdır. Ne kadar yaklaşmadıklarını ispatlayabiliriz?

::: figure fig:anzr-opening {fig=t3-anzr-opening width=0.95}
Şeridin üst yarısında, $236.5$ yüksekliğine kadar ilk $100$ sıfır. Yatay eksen $1 - \sigma$'yı logaritmik ölçekte gösterir, dolayısıyla $\sigma = 1$ doğrusu sağda sonsuz uzaktadır. Düz eğrinin gölgeli tarafında hiçbir sıfır yoktur (Kadiri). Bu bölümdeki ispat yalnızca kesikli eğriye ulaşır.
:::

Hesaplanan sıfırların hepsi $\sigma = \frac12$ doğrusu üzerindedir. İspatlar, @fig:anzr-opening içindeki resmin yalnızca öbür ucundaki ince bir şeride ulaşır ve yükseklik büyüdükçe bu şerit incelir. Bu bölüm, $\zeta(s)$ için ve bütün $L(s, \chi)$'ler için böyle bir şerit bulur. Tek bir gerçek karakterin tek bir gerçek sıfırı ispattan kaçabilir. Bölüm 7 ve 8 onunla yaşamak zorundadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- holomorf bir fonksiyonu ve türevini onun gerçek kısmıyla sınırlamak (Borel ve Carathéodory);
- bir noktanın yakınında $\frac{f'}{f}$'yi, açık bir hatayla, yakın sıfırlar üzerinden bir toplam olarak yazmak;
- $\zeta(s)$'nin $\sigma \ge 1 - \frac{c}{\log(|t| + 2)}$ olan hiçbir sıfırı olmadığını, $c$ için bir sayıyla ispatlamak;
- gerçek bir karakterin gerçek bir sıfırının neden $1$'e daha çok yaklaşabildiğini ve bunun neden en çok bir kez olduğunu söylemek;
- $\zeta(s)$ için $\sigma = 1$'in solundaki bir sınırı sıfırsız bir bölgeye çevirmek;
- bir dikdörtgenin sıfır içermediğini ve $L(\sigma, \chi)$'nin gerçek sıfırı olmadığını bilgisayarla kontrol etmek.

## Ön koşullar

N5'ten maksimum modül ilkesi, argüman ilkesi ve holomorf fonksiyonların logaritmaları gerekir. Bu kitaptan [[euler-product|Euler çarpımı]] ve $\frac{\zeta'}{\zeta}$'nın serisi (Bölüm 1), Euler-Maclaurin formülü (Kısım 2.3) ve $\zeta(s)$'nin en alçaktaki sıfırları (Kısım 2.8) gerekir. Bölüm 4'ten [[real-dirichlet-character|gerçek]] ve [[primitive-dirichlet-character|ilkel karakterler]] ve $L(s, \chi)$ için ilk sınırlar gerekir. Kısım 6.7, $L(1, \chi)$ için Kısım 5.4'teki alt sınırı kullanır.

Önceki gibi $s = \sigma + it$'dir ve $\log$ doğal logaritmadır. Bir sıfırı $\rho = \beta + i\gamma$ olarak yazarız ve sıfırlar üzerinden bir toplam veya çarpım, her sıfırı katlılığı kadar tekrarlar. $q \ge 1$ harfi bir karakterin modülüdür ve $\mathcal{L} = \log(q (|t| + 2))$'dir. Metin bir parametre belirtmiyorsa bütün sabitler mutlaktır. Aynı zamanda etkindirler: her biri ispattan hesaplanabilir.
