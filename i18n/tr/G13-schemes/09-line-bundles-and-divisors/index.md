---
title: "Doğru demetleri ve bölenler"
source: content/G13-schemes/09-line-bundles-and-divisors/index.md
source_hash: "560b030b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Z}[\sqrt{-5}]$'te $P = (2, 1 + \sqrt{-5})$ idealinin iki üreteci vardır ve onu tek başına üreten hiçbir eleman yoktur. Ama $6 = (1 + \sqrt{-5})(1 - \sqrt{-5})$'tir. Demek ki $3$ tersinir ise $2$, $1 + \sqrt{-5}$'in bir katıdır ve tek bir üreteç yeter. $2$ tersinir ise ideali $2$ üretir. Halkanın her asalı iki koşuldan birini sağlar. Demek ki $P$'nin, spektrumun her noktasının yakınında tek bir üreteci vardır, spektrumun tamamı üzerinde ise yoktur (@fig:lbd-opening).

::: figure fig:lbd-opening {fig=g13-lbd-opening width=0.95}
$\mathbb{Z}[\sqrt{-5}]$ halkası, $1$ sağa ve $\sqrt{-5}$ yukarıya olmak üzere, bir kafes olarak çizilmiştir. Küçük olanlar dışındaki bütün işaretler $P = (2, 1 + \sqrt{-5})$'in elemanlarıdır. İçi dolu işaretler soldaki resimde $2$'nin katlarıdır, yani $P$'nin yarısıdır. Sağdaki resimde $1 + \sqrt{-5}$'in katlarıdır, yani $P$'nin üçte biridir. Demek ki $2$'nin tersinir olduğu yerde birinci üreteç, $3$'ün tersinir olduğu yerde ikincisi yeter.
:::

Her noktanın yakınında halkaya benzeyen, ama bütün uzay üzerinde benzemeyen bir nesne bir doğru demetidir. Bu bölüm şemalar üzerindeki doğru demetlerini üç yolla inceler. Birinci yol cebirdir: doğru demetleri tensör çarpımı altında bir grup oluşturur ve bir sayı cisminin tam sayılar halkası için bu grup sınıf grubudur. İkinci yol geometridir: kesiti olan bir doğru demetinin bir sıfırlar kümesi vardır; bu, koboyutu bir olan kapalı alt kümelerin tam sayı katsayılı bir toplamıdır. Böyle toplamlar bölenlerdir. Üçüncü yol bir kullanımdır: ortak sıfırı olmayan $n + 1$ kesiti olan bir doğru demeti, $\mathbb{P}^n$'ye giden bir dönüşümle aynı şeydir.

Bölenler doğru demetleri hakkında ne kadar bilgi taşır? Pürüzsüz bir eğri üzerinde her şeyi bilirler. Bir kuadrik koni üzerinde tepe noktasından geçen doğru, hiçbir doğru demetinden gelmeyen bir bölendir. Bölüm bu farkı yerel halkalardaki tek türlü çarpanlamayla açıklar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir doğru demetini, bir örtünün ortak kısımları üzerindeki tersinir elemanlarla betimlemek ve Picard gruplarını bundan hesaplamak;
- bir rasyonel fonksiyonun bölenini bulmak ve bunun sonlu bir toplam olduğunu ispatlamak;
- kapalı bir alt kümeyi çıkararak bölen sınıfları gruplarını hesaplamak;
- Cartier bölenleri, doğru demetleri ve Weil bölenleri arasında geçiş yapmak ve bunların ne zaman uyuştuğunu söylemek;
- bir şemadan projektif uzaya giden her morfizmayı bir doğru demetinden ve kesitlerden kurmak;
- bir doğru demetinin bol olup olmadığına karar vermek ve bunu bir şemayı gömmek için kullanmak;
- patlatmanın evrensel özelliğini kullanmak.

## Ön koşullar

Bölüm 8'den yerel serbest demetler, $\mathcal{O}(d)$ demetleri ve kesitlerin genişletilmesi, Bölüm 7'den ise Proj, Segre gömmesi ve patlatma gerekir. Bölüm 5'ten normal şemalar ve koboyut gerekir. A7'den metin ilişkili asalları (Bölüm 4), esas ideal teoremini (Bölüm 7), ayrık değerleme halkalarını ve Dedekind bölgelerini (Bölüm 10) kullanır. Eğriler üzerindeki bölenler G7'nin (Bölüm 8), varyeteler üzerindeki doğru demetleri de G7'nin (Kısım 12.8) konusuydu. Bunlar model olarak yararlıdır, ama buradaki ispatlar onlara dayanmaz.
