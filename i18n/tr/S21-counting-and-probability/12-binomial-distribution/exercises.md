---
title: Alıştırmalar
source: content/S21-counting-and-probability/12-binomial-distribution/exercises.md
source_hash: "651fb247"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:bdi-which {level=1}
Bunlardan hangileri sabit bir $n$ için $n$ Bernoulli denemesidir? Bernoulli denemesi olanlar için $n$ ve $p$ değerlerini verin. (a) Bir zar 10 kez atılıyor ve 4'ten büyük bir sayı gelmesi başarıdır. (b) Bir desteden beş kart dağıtılıyor ve maça gelmesi başarıdır. (c) Bir oyuncu ilk kaçırışına kadar serbest atış yapıyor. (d) Büyük bir torbadaki 50 tohumun her biri, birbirinden bağımsız olarak 0.8 olasılıkla çimleniyor ve çimlenen tohum başarıdır.
:::

::: exercise exr:bdi-family {level=1}
Bir ailenin 4 çocuğu var. Her çocuğun, birbirinden bağımsız olarak, $\frac{1}{2}$ olasılıkla erkek olduğunu varsayın. 2 erkek ve 2 kız olma olasılığını bulun. Bir cinsiyetten 3, ötekinden 1 çocuk olma olasılığını bulun. Hangisi daha olasıdır?
:::

::: exercise exr:bdi-shooter {level=1}
Bir oyuncu her şutta, birbirinden bağımsız olarak, 0.4 olasılıkla gol atıyor ve 8 şut atıyor. Tam olarak 3 gol atma olasılığını ve en az 1 gol atma olasılığını bulun. Gol sayısının ortalamasını ve standart sapmasını bulun.
:::

::: exercise exr:bdi-bulbs {level=1}
Bir fabrika ampul üretiyor ve ampullerin $\%3$'ü bozuk. Bir kutuda 20 ampul var. Kutuda hiç bozuk ampul olmama olasılığını ve en çok 1 bozuk ampul olma olasılığını bulun. Bir kutudaki bozuk ampul sayısının beklenen değerini bulun.
:::

::: exercise exr:bdi-seven {level=1}
$\operatorname{Bin}(7, \frac{1}{2})$ dağılımının tablosunu yapın. En olası değerlerini @prop:bdi-mode ile bulun ve tabloda kontrol edin.
:::

::: exercise exr:bdi-np {level=1}
Binom dağılımına sahip bir rastgele değişkenin ortalaması 12, standart sapması 3'tür. $n$ ve $p$ değerlerini bulun.
:::

::: exercise exr:bdi-rolls {level=2}
En az bir kez altı gelme olasılığının 0.9'dan büyük olması için bir zarı kaç kez atmalısınız?
:::

::: exercise exr:bdi-planes {level=2}
Bir uçakta 50 koltuk var. Havayolu 52 bilet satıyor, çünkü her yolcu, birbirinden bağımsız olarak, 0.9 olasılıkla uçuşa geliyor. Gelen yolcu sayısının koltuk sayısından fazla olma olasılığını bulun. Gelen yolcuların beklenen sayısını bulun.
:::

::: exercise exr:bdi-series {level=2}
İki takım bir seri oynuyor ve 4 maç kazanan ilk takım seriyi kazanıyor. A takımı her maçı, birbirinden bağımsız olarak, 0.6 olasılıkla kazanıyor. 7 maçın hepsi oynansaydı, A'nın seriyi kazanma olasılığının A'nın 7 maçın en az 4'ünü kazanma olasılığıyla aynı olduğunu açıklayın. Bu olasılığı bulun.
:::

::: exercise exr:bdi-mirror {level=2}
$X$ değişkeni $\operatorname{Bin}(n, p)$ dağılımına, $Y$ değişkeni $\operatorname{Bin}(n, 1 - p)$ dağılımına sahip olsun. @thm:bdi-formula formülüyle her $k$ için $P(X = k) = P(Y = n - k)$ olduğunu ispatlayın.
:::

::: exercise exr:bdi-guess {level=2}
Bir testte 12 soru var ve her sorunun 3 seçeneği var. Bir öğrenci her cevabı tahmin ediyor. Doğru cevapların beklenen sayısını ve standart sapmasını bulun. En az 6 doğru cevap olasılığını bulun.
:::

::: exercise exr:bdi-which-p {level=2}
$X$ değişkeni $\operatorname{Bin}(20, p)$ dağılımına sahip olsun. $p$'nin hangi değerleri için 5, $X$'in en olası değerlerinden biridir?
:::

::: exercise exr:bdi-six-tosses {level=2}
Bir madenî para 6 atışta 5 kez tura geliyor. Adil bir para için, sonucun 3'ten her iki yönde de en az bu kadar uzak olma olasılığını bulun. Paradan şüphelenir misiniz? 6 atışta kaç tura gelirse paradan şüphelenirdiniz?
:::

::: exercise exr:bdi-even {level=3}
$X$ değişkeni $\operatorname{Bin}(n, p)$ dağılımına sahip olsun ve $q = 1 - p$ olsun. Şunu ispatlayın:
$$ P(X \text{ çift}) = \frac{1 + (q - p)^n}{2}. $$
Kuralı $n = 2$ için kontrol edin.
:::

::: exercise exr:bdi-mean-direct {level=3}
@prop:cmb-chair önermesindeki $k \binom{n}{k} = n \binom{n-1}{k-1}$ kuralını ve @thm:bnt-binomial teoremini kullanarak, $\operatorname{Bin}(n, p)$ dağılımı için $E(X) = np$ olduğunu beklenen değerin tanımından ispatlayın.
:::

::: exercise exr:bdi-sum {level=3}
$X$, $m + n$ Bernoulli denemesinin ilk $m$ tanesindeki başarı sayısı, $Y$ ise son $n$ tanesindeki başarı sayısı olsun. $X + Y$ değişkeninin neden $\operatorname{Bin}(m + n, p)$ dağılımına sahip olduğunu açıklayın. $P(X + Y = k)$ değerini bulmanın iki yolunu karşılaştırın ve @exr:bnt-vandermonde kuralını çıkarın.
:::

::: exercise exr:bdi-points {level=4}
İki oyuncu turlardan oluşan bir oyun oynuyor ve her turu her oyuncu $\frac{1}{2}$ olasılıkla kazanıyor. Belirli sayıda tur kazanan ilk oyuncu bahsi alıyor. Oyun, A oyuncusunun 2 tur, B oyuncusunun 3 tur daha kazanması gerektiği anda duruyor. (a) Oyunun neden en çok 4 tur daha sürdüğünü açıklayın. (b) A'nın kazanma olasılığını bulun ve 32 madenî paralık bahsi adil biçimde paylaştırın. (c) A'nın $a$ tur, B'nin $b$ tur daha kazanması gerektiğinde A'nın kazanma olasılığı için bir formül bulun.
:::

::: exercise exr:bdi-how-many {level=4}
$X$, tura gelme olasılığı $p$ olan bir madenî paranın $n$ atışındaki tura sayısı olsun. (a) @exr:rvr-chebyshev alıştırmasını kullanarak şunu ispatlayın:
$$ P\left(\left|\frac{X}{n} - p\right| \ge 0.1\right) \le \frac{p(1 - p)}{0.01\, n} \le \frac{25}{n}. $$
(b) Bu olasılığın her $p$ için en çok 0.05 olması için kaç atış gerekir? (c) Her $\varepsilon > 0$ için, $\frac{X}{n}$ değerinin $p$'den en az $\varepsilon$ kadar farklı olma olasılığının $n$ büyüdükçe neden 0'a gittiğini açıklayın.
:::

## Konuşalım

1. Bir hava tahmini, önümüzdeki 10 günün her biri için “$\%70$ yağmur olasılığı” diyor. Yağmurlu gün sayısı binom dağılımlı bir rastgele değişken midir? @sec:bdi-trials kısmındaki üç koşulu tartışın.
2. 100 atışta en olası tura sayısının olasılığı yalnızca 0.08'dir. Bir değer nasıl hem en olası değer hem de olasılığı düşük bir değer olabilir?
3. 20 atışta 16 tura geldikten sonra bir arkadaşınız “paranın adil olma olasılığı 0.012” diyor. Bu cümlenin nesi yanlış?
4. Proje. Her öğrenci bir madenî parayı 20 kez atsın ve tura sayısını not etsin. Sınıfın sayılarını bir sütun grafiğinde toplayın ve @fig:bdi-tail ile karşılaştırın. Sayıların ortalamasını ve standart sapmasını bulun, bunları 10 ve $\sqrt{5} \approx 2.24$ ile karşılaştırın. Sayıların hangi bölümü 8 ile 12 arasındadır? Binom dağılımı yaklaşık 0.74 verir.
