---
title: "Bir dizi nereye gider? Dizilerin limitleri"
source: content/S24-precalculus/08-sequence-limits/index.md
source_hash: "6963a7bc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Hesap makinenizi radyana ayarlayın, 1 yazın ve kosinüs düğmesine arka arkaya basın. Ekranda sırayla 0.5403, 0.8576, 0.6543, 0.7935, 0.7014, 0.7640, 0.7221, 0.7504 ve devamı görünür. Sayılar bir yukarı bir aşağı sıçrar ama sıçramalar küçülür. Yaklaşık elli basıştan sonra ekranda 0.739085133 görünür ve orada kalır. Bu, her başlangıç sayısında olur mu? Sonda bir sayı var mı? Düğmeye hiçbir zaman sonsuz kez basamayacağımıza göre bunu nasıl bilebiliriz?

::: figure fig:sql-opening {fig=s24-sql-opening width=0.9}
$x_0 = 1$ ve $x_{n+1} = \cos x_n$ için $n = 0, 1, \dots, 24$ sayıları. Bu sayılar, $\cos x = x$ eşitliğini sağlayan tek sayı olan $0.739\ldots$ değerindeki kesikli çizginin iki yanında sıçrar ve ona yaklaşır.
:::

@fig:sql-opening içindeki resim ilk 25 sayıyı nokta olarak gösteriyor. Başka düğmeler aynı oyunu farklı bir sonla oynar. 100'den başlayarak karekök düğmesine basarsanız 10, 3.162, 1.778, 1.334 elde edersiniz ve sayılar 1'e yaklaşır. 1.1'den başlayarak kare düğmesine basarsanız 1.21, 1.4641, 2.1436, 4.5950, 21.114 elde edersiniz ve ekran kısa sürede taşar. S20'de dizilerle tanıştık ve bazı serilerin kısmi toplamlarının bir sayının yakınına yerleştiğini gördük. Bu bölüm genel soruyu soruyor: terimleri sonsuza kadar sürdüğünde bir dizi nereye gider? Cevaba kesin bir anlam veriyoruz: limit. Ayrıca limitleri tablolar olmadan hesaplayan kuralları öğreniyoruz. Bunlarla hesap makinesi sorusunu cevaplıyoruz ve S18'deki $e$ sayısının ile $\pi$ sayısının neden birer limit olduğunu görüyoruz.

::: note {for=teachers}
@sec:sql-tables dizilere nokta olarak, indirgeme bağıntılarına örümcek ağı resimleriyle ve Heron'un karekök yöntemine bakar. @sec:sql-tends limiti, S20'deki bir serinin toplamında olduğu gibi, bir $\varepsilon$ toleransı ve bir $N$ indisiyle tanımlar; limitin tek olduğunu ve yakınsak bir dizinin sınırlı olduğunu ispatlar. @sec:sql-rules toplam, çarpım ve bölüm kurallarını ve sıkıştırma kuralını ispatlar. @sec:sql-growth “sonsuza ıraksar” ifadesini tanımlar, $\log_2 n$, $n^k$, $b^n$, $n!$ ve $n^n$ dizilerini hızlarına göre sıralar ve üstten sınırlı artan bir dizinin limiti olduğunu ispatlar. İspat, S18'de olduğu gibi gerçek sayıların tamlığını kabul ederek ilerler. @sec:sql-e, $e$ ve $\pi$ sayılarını limit olarak ele alır ve $e$ sayısının irrasyonel olduğunu ispatlar. Sık yapılan hatalar şunlardır: “yaklaşmak”ın “limiti olmak” demek olduğunu sanmak, limit yokken kuralları uygulamak ve ilk terimlerin tablosuna inanmak. Tanım için zaman ayırın: öğrenciler $\varepsilon$ ve $N$ oyununu harflerle görmeden önce sayılarla oynamalıdır. Hesap makinesi ya da elektronik tablo her yerde işe yarar.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. bir diziyi bir formülden, bir indirgeme bağıntısından ya da bir nokta resminden okumak ve bir indirgeme bağıntısının örümcek ağını çizmek;
2. bir dizinin limitinin tanımını söylemek ve verilen bir tolerans için, bütün terimlerin ondan sonra bu toleransın içinde kaldığı bir indis bulmak;
3. toplamların, çarpımların, bölümlerin ve $n$ cinsinden rasyonel ifadelerin limitlerini kurallarla hesaplamak ve bir dizi iki dizinin arasında kaldığında sıkıştırma kuralını kullanmak;
4. bir dizinin sonsuza ıraksayıp ıraksamadığına karar vermek ve $\log_2 n$, $n^k$, $b^n$, $n!$ ve $n^n$ dizilerinin hızlarını karşılaştırmak;
5. artan ve sınırlı diziler teoremini kullanmak, $\left(1 + \frac1n\right)^n$ dizisinin neden $e$'ye, $n\sin\frac{\pi}{n}$ dizisinin neden $\pi$'ye yakınsadığını ve $e$ sayısının neden irrasyonel olduğunu açıklamak.

## Başlamadan önce

S12'den [[square-root|karekökü]] bilmeniz gerekir. S18'den [[compound-interest|bileşik faizi]], $\left(1 + \frac1n\right)^n$ ve $\left(1 + \frac1n\right)^{n+1}$ olmak üzere iki satırıyla [[number-e|$e$ sayısını]] ve @thm:enum-series serisini, [[logarithm|logaritmayı]], Bernoulli eşitsizliği @prop:dbl-bernoulli ile gerçek sayıların tamlığı @rem:rexp-complete bilgisini bilmeniz gerekir. S19'dan [[radian|radyanı]] bilmeniz gerekir. S20'den [[number-sequence|dizileri]], [[recursive-rule|indirgeme bağıntılarını]], [[mathematical-induction|tümevarımı]], @thm:gsq-size ile [[geometric-sequence|geometrik dizileri]] ve @def:inf-sum tanımındaki [[sum-of-infinite-series|serinin toplamını]] bilmeniz gerekir. Bu kitaptan @sec:ieq-absolute kısmındaki mutlak değerli eşitsizlikleri, @thm:ieq-triangle üçgen eşitsizliğini ve @thm:nfo-sinc teoremindeki $\frac{\sin x}{x}$ için sıkıştırma kuralını bilmeniz gerekir.
