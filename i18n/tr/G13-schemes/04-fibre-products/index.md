---
title: "Morfizmalar ve lif çarpımları"
source: content/G13-schemes/04-fibre-products/index.md
source_hash: "122a44ae"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}$ üzerinde $x^2 + y^2 = 1$ denklemi bir çemberdir. $\mathbb{F}_5$ üzerinde $4$, $\mathbb{F}_7$ üzerinde $8$, $\mathbb{F}_{11}$ üzerinde ise $12$ çözümü vardır (@fig:fpr-opening). $\mathbb{F}_2$ üzerinde $2$ çözümü vardır. Orada çember bir doğrudur ve bu doğru kalınlaştırılmıştır. Katsayıları tam sayı olan tek bir denklemimiz ve birçok eğrimiz var. Bunların arkasında tek bir nesne var mıdır?

::: figure fig:fpr-opening {fig=g13-fpr-opening width=0.95}
$x^2 + y^2 = 1$'in $\mathbb{R}$, $\mathbb{F}_5$, $\mathbb{F}_7$ ve $\mathbb{F}_{11}$'deki çözümleri. Kalanlar $-(p - 1)/2$'den $(p - 1)/2$'ye çizilmiştir. Program sonlu cisimlerde $4$, $8$ ve $12$ çözüm bulur.
:::

Bu nesne, $\operatorname{Spec}\mathbb{Z}$ üzerinde tek bir $C$ şemasıdır. Tabanı $\mathbb{Z}$'den başka bir halkaya değiştirdiğimizde eğrilerin her biri $C$'den ortaya çıkar. Bunu yapan kuruluş lif çarpımıdır. Şemalar kategorisinde bir geri çekmedir ve birçok kullanımı vardır. Bir morfizmanın bir nokta üzerindeki lifi, iki eğrinin kesişimi ve iki varyetenin çarpımı, hepsi lif çarpımlarıdır.

Bir morfizma, tabanın her noktası için bir tane olmak üzere, bir şemalar ailesidir. Kitabın Kesim II'sinin bakışı budur. Burada lif çarpımlarını kurar, noktalarını bulur ve onları kapalı alt şemaları ve bunların kesişimlerini tanımlamak için kullanırız. Sonra cisim büyüdüğünde bir şemanın hangi özelliklerinin kaldığını sorarız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- iki şemanın lif çarpımını kurmak ve noktalarını kalan sınıfı cisimleriyle adlandırmak;
- bir morfizmanın liflerini nilpotent fonksiyonlarıyla hesaplamak;
- bir şemanın tabanını değiştirmek ve hangi özelliklerin kaldığını söylemek;
- bir afin şemanın kapalı alt şemalarını ideallerle betimlemek ve onları kesiştirmek;
- kapalı bir kümeye indirgenmiş yapıyı koymak ve bir morfizmanın görüntüsünü bir şema olarak bulmak;
- bir cisim üzerindeki bir şemanın geometrik olarak indirgenmiş, indirgenemez ya da bağlantılı olup olmadığına karar vermek;
- bir polinomun $\mathbb{Z}$ üzerindeki liflerini birçok asal için hesaplamak.

## Ön koşullar

Bu kitabın Bölüm 1-3'ü gerekir: şemaların yapıştırılması, bir afin şemaya giden dönüşümler, değerleri bir halkada olan noktalar ve afin şemalar için ölçüt. F6'dan [[pullback-square|geri çekme kareleri]] ve Yoneda lemması gerekir. A6'dan [[tensor-product-algebras|cebirlerin tensör çarpımı]], A5'ten [[perfect-field|mükemmel cisimler]] ve ayrılabilir genişlemeler gerekir. Etiketli listeler @sec:g13-recall kısmındadır.
