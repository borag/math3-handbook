---
title: "Toplanabilme yöntemleri"
source: content/N23-special-functions-asymptotics-approximation/03-summability/index.md
source_hash: "86f7dfd7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$1 - 1 + 1 - 1 + \cdots$ serisinin kısmi toplamları $1, 0, 1, 0, \dots$'dır, dolayısıyla serinin toplamı yoktur. Ama bu seriyi kullanan bir hesap, yerine $\frac12$ değerini koyarsak sık sık doğru cevabı verir. @fig:smby-grandi bu sayı için üç neden gösterir. İlk kısmi toplamların ortalamaları $\frac12$'ye yakınsar. Binom ağırlıklı ortalamalar ikincisinden başlayarak $\frac12$'ye eşittir. $x$ soldan 1'e yaklaşırken $1 - x + x^2 - \cdots$ kuvvet serisinin toplamları da $\frac12$'ye yakınsar.

::: figure fig:smby-grandi {fig=n23-smby-grandi width=0.85}
$1 - 1 + 1 - 1 + \cdots$ serisi. İçi boş çemberler: $0 \le n \le 20$ için $s_n$ kısmi toplamları. Noktalar: $\frac{1}{n + 1}(s_0 + \dots + s_n)$ ortalamaları; $n = 0$'da çember noktanın üstünü örter. Kareler: $2^{-n} \sum_k \binom nk s_k$ ortalamaları; bunlar $n \ge 1$ için $\frac12$'dir. Düz eğri: $x = 1 - \frac{1}{n + 1}$ noktasında $\frac{1}{1 + x}$ kuvvet serisi.
:::

Bu bölüm böyle kuralları inceler. İyi bir kural her yakınsak seriye eski toplamını vermelidir. Ortalamaları bir matrisin elemanlarıyla alan kurallar için bunun ne zaman doğru olduğunu Silverman ile Toeplitz'in bir teoremi kesin olarak söyler; ispatı Banach ile Steinhaus'un teoremini gerektirir.

Ardından klasik kuralları karşılaştırırız. Cesàro ortalamalarının bir $k$ mertebesi vardır ve daha büyük bir mertebe daha çok seriyi toplar. Abel kuralı bunların hepsinden güçlüdür. Zeta fonksiyonunun her karmaşık sayıdaki değerlerini $1 - 2^{-s} + 3^{-s} - \cdots$ alterne serisinden verir. Borel kuralı $1 + z + z^2 + \cdots$ serisini $\operatorname{Re} z < 1$ yarı düzleminde toplar. Euler kuralı yakınsak seriler için de bir araçtır: $1 - \frac12 + \frac13 - \cdots$ serisinin on bir terimi $\ln 2$'yi $4 \cdot 10^{-5}$ hatayla verir; aynı terimlerin düz toplamının hatası ise 0.04'tür. Son kısım, $1 + 2 + 3 + \cdots$ serisine iliştirilen $-\frac1{12}$ sayısını açıklar ve iki doğal özelliği olan hiçbir kuralın bu seriye bir toplam vermediğini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir matrisin düzenli bir toplanabilme yöntemi verip vermediğine karar vermek ve onun toplamadığı sınırlı bir dizi bulmak;
- her $k > -1$ mertebesinden Cesàro ortalamalarını hesaplamak ve bir serinin $(C, k)$ toplanabilir olmadığını terimlerinin büyüklüğünden göstermek;
- her karmaşık $s$ için $\sum (-1)^{n-1} n^{-s}$ serisinin Abel toplamını bulmak;
- Cauchy, Abel, Euler ve Borel yöntemlerinin geometrik seriyi hangi $z$'ler için topladığını söylemek;
- alterne bir seriyi Euler dönüşümüyle hızlandırmak ve hatayı sınırlamak;
- bir toplamın keskin üst sınırının yerine bir kesme fonksiyonu koymak ve sonucun sabit terimini bulmak;
- iki yöntemin farklı toplamlar verip veremeyeceğine karar vermek.

## Ön koşullar

N1'den seriler, [[cauchy-product|Cauchy çarpımı]] (@thm:cauchy-product) ve kuvvet serileri üzerine Abel teoremi (@thm:abel) gerekir. N8'den [[cesaro-mean|Cesàro ortalaması]] (@def:fejr-cesaro-mean), [[abel-mean|Abel ortalaması]] (@def:fejr-abel-mean) ve Fejér teoremi (@thm:fejr-fejer) gerekir.

N7'den [[banach-steinhaus-theorem|Banach-Steinhaus teoremi]] (@thm:omap-banach-steinhaus) gerekir. N3'ten [[bounded-variation|sınırlı değişimli]] fonksiyonlar (@def:bv-bounded-variation) ve Weierstrass testi (@prop:nsp-m-test) gerekir. N6'dan baskın yakınsaklık ile Tonelli ve Fubini teoremleri gerekir (@thm:mct-dominated, @thm:fub-tonelli, @thm:fub-fubini). Bunları karmaşık değerli fonksiyonlar için, gerçek kısma ve sanal kısma bakarak kullanırız.

N5'ten [[identity-theorem|özdeşlik teoremi]] (@thm:cif-identity), limitler üzerine Weierstrass teoremi (@thm:cif-weierstrass), holomorf integraller (@prop:cif-integral-holomorphic), [[gamma-function|gama fonksiyonu]] (@thm:gz-gamma-product) ve bütün düzlemde [[riemann-zeta-function|Riemann zeta fonksiyonu]] (@thm:gz-functional-equation) gerekir. Bu kitaptan Euler ve Maclaurin formülü (@thm:eums-euler-maclaurin) gerekir; bu da yalnızca @sec:smby-cutoff kısmında kullanılır.

Başka bir şey söylemediğimiz sürece bütün serilerin terimleri karmaşıktır. $x > 0$ için $\ln x$ doğal logaritmadır ve karmaşık $s$ için $x^s = e^{s \ln x}$'tir. $\varepsilon \to 0+$ sembolü, $\varepsilon$'un pozitif sayılardan geçerek 0'a yaklaştığı anlamına gelir.
