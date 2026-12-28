---
title: "2'nin $\\sqrt{2}$ kuvveti kaçtır? Gerçek sayı üsler"
source: content/S18-exponentials-and-logarithms/03-real-exponents/index.md
source_hash: "9293cd32"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$2^{\sqrt{2}}$ kaçtır? $2^3$ kuvveti $2 \cdot 2 \cdot 2$'dir. $2^{1/2}$ kuvveti, karesi 2 olan sayıdır ve $2^{3/2}$ bu sayının küpüdür. Ama $\sqrt{2}$ ne bir doğal sayıdır ne de rasyonel bir sayıdır, bu yüzden bu anlamların hiçbiri işe yaramaz. 2'yi kendisiyle “$\sqrt{2}$ kez” çarpamayız.

Yine de sorunun iyi bir cevabı vardır. @fig:rexp-opening, birçok $r$ kesri için $(r, 2^r)$ noktalarını gösterir. Bu noktalar düzgün bir eğri üzerinde duruyor gibidir ve $\sqrt{2}$ gibi her irrasyonel sayının üzerinde bir boşluk vardır. Bu bölümde boşlukları dolduracağız. $2^{\sqrt{2}}$ sayısını, üsleri kesir olan kuvvetlerin arasında, gitgide daralan aralıklara sıkıştıracağız ve bu aralıkların hepsinde tek bir sayı bulunduğunu ispatlayacağız. Bundan sonra $b^x$ ifadesi, her $b > 0$ tabanı ve her $x$ gerçek sayısı için bir anlam taşır ve üs kuralları hâlâ geçerlidir.

::: figure fig:rexp-opening {fig=s18-rexp-opening width=0.9}
$0$ ile $2$ arasındaki ve $q \le 6$ olan $r = \frac{p}{q}$ kesirleri için $(r, 2^r)$ noktaları. $\sqrt{2}$'nin üzerinde henüz bir nokta yoktur. İki yandaki değerler, eksik noktanın yüksekliğini sıkıştırır.
:::

::: note {for=teachers}
Kısım 1, rasyonel üsler için sıralama kuralını, yani $b > 1$ iken $r < s \Rightarrow b^r < b^s$ olduğunu, Bölüm 2'nin kurallarından ispatlar. Geri kalan her şey buna dayanır. Kısım 2, $b^x$ ifadesini gerçek $x$ için bir sıkıştırmayla tanımlar ve sıkıştırmanın aralıklarının 0'a gittiğini ispatlar. Gerçek sayıların tamlığı ifade edilir ve ispatsız kabul edilir; “limit” sözcüğü geçmez. Kısım 3, gerçek sayı üsler için üs kurallarını aynı sıkıştırmayla ispatlar. Daha zayıf öğrenciler ilk okumada ispatları atlayıp yalnızca ifadeyi ve örnekleri okuyabilir. Kısım 4 negatif tabanların neden dışarıda bırakıldığını açıklar, Kısım 5 ise kuvvetleri hesap makinesi olmadan karşılaştırır.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. tabanları aynı olan iki kuvveti üslerine göre, üsleri aynı olan iki kuvveti de tabanlarına göre karşılaştırmak;
2. $2^{\sqrt{2}}$ ya da $3^{\pi}$ gibi bir kuvveti, üsleri rasyonel olan kuvvetlerin arasına, istenen ondalık basamağa kadar sıkıştırmak;
3. gerçek sayı bir $x$ üssü için $b^x$ ifadesinin ne anlama geldiğini ve gerçek sayıların tamlığının buna ne kattığını açıklamak;
4. $\left(2^{\sqrt{2}}\right)^{\sqrt{2}} = 4$ örneğindeki gibi, gerçek sayı üslerle üs kurallarını kullanmak;
5. gerçek sayı üslü bir kuvvetin tabanının neden pozitif olması gerektiğini söylemek.

## Başlamadan önce

S15, Bölüm 1'den doğal sayı ve negatif üsler için [[laws-of-exponents|üs kurallarını]] (@thm:exp-laws-integers) bilmeniz gerekir. S15, Bölüm 2'den karekökleri ve $\sqrt{2}$'nin rasyonel olmadığı bilgisini bilmeniz gerekir (@thm:surd-root2). Bu kitabın Bölüm 2'sinden [[nth-root|$n$. dereceden kökleri]] ve $b > 0$ için [[rational-exponent|rasyonel üslü]] $b^{m/n}$ kuvvetlerini, kurallarıyla birlikte bilmeniz gerekir. S17, Bölüm 6'dan [[increasing-function|artan]] ve [[decreasing-function|azalan]] fonksiyonları bilmeniz gerekir.
