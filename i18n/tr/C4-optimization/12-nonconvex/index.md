---
title: "Dışbükey olmayan optimizasyon: neler garanti edilebilir"
source: content/C4-optimization/12-nonconvex/index.md
source_hash: "d4ff2cd3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$ olsun. Gradyanı $(x, y^3 - y)$ üç noktada sıfırdır: $f$'nin $x$ boyunca yükselip $y$ boyunca alçaldığı orijinde ve $-\frac14$ değerli iki global minimum noktası olan $(0, \pm 1)$ noktalarında. Gradyan inişini $(1, 0)$'dan başlatırsanız minimum noktası olmayan orijine yakınsar. $(1, 10^{-6})$'dan başlatırsanız orijinin yakınından geçer, yaklaşık yüz adım orada kalır, sonra $(0, 1)$'e doğru ayrılır. $[-1, 1]^2$'nin rastgele bir noktasından başlatırsanız $1$ olasılıkla bir minimum noktasında biter. @fig:ncvx-opening içindeki resim yolları gösterir.

::: figure fig:ncvx-opening {fig=c4-ncvx-opening width=1}
$f(x, y) = \frac12 x^2 - \frac12 y^2 + \frac14 y^4$ üzerinde $\frac18$ adımlı gradyan inişi, $[-1, 1]^2$ içindeki on iki rastgele başlangıç noktasından, $12$ tohumuyla. İnce eğriler $f$'nin $-0.2$, $-0.1$, $0$, $0.25$ ve $0.6$ düzey eğrileridir. $0$ düzeyi orijindeki kesin eyer noktasından geçer. Her yol, $(0, 1)$ ya da $(0, -1)$ minimum noktalarından başlangıcının tarafında olanında biter ve $y = 0$ doğrusunun yakınından başlayan yollar önce eyer noktasının yakınından geçer.
:::

Fonksiyon dışbükey değildir ve Bölüm 6 ile 10 arasındaki hiçbir şey ona bu hâliyle uygulanamaz. İstatistiğin, sinyal işlemenin ve makine öğrenmesinin çoğu problemi bu türdendir. Bu bölüm, yine de neyin ispatlanabileceğini sorar. Bazı garantiler tümüyle ayakta kalır: gradyan inişi, Bölüm 6'daki hızla, gradyanı küçük olan bir nokta bulur ve kuvvetli dışbükeylikten daha zayıf bir eşitsizlik altında global bir minimum noktasına doğrusal olarak yakınsar. Bazıları daha zayıf bir biçimde ayakta kalır: rastgele bir başlangıçtan gradyan inişi kesin eyer noktalarından kaçınır ve pertürbasyonlu bir sürümü onlardan sınırlı bir sürede kaçar. Bazıları ise tümüyle geçersiz olur: bir noktanın yerel minimum noktası olup olmadığına karar vermek NP-zordur ve $n$ değişkenli bir Lipschitz fonksiyonunun global minimumu, $n$'ye göre üstel sayıda değerlendirme gerektirir.

@sec:ncvx-stationary ve @sec:ncvx-pl hızları verir, @sec:ncvx-saddles ve @sec:ncvx-escape eyer noktalarını ele alır, @sec:ncvx-hard alt sınırları ve iki global yöntemi, @sec:ncvx-benign ise iyi huylu problemleri verir. Programlar `examples/C4/nonconvex/` içindedir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir fonksiyonun kritik noktalarını bulmak ve sınıflandırmak ve bir kesin eyer noktasını ikinci mertebeden bir durağan noktadan ayırt etmek;
- gradyan inişinin bir ε-durağan noktaya ulaşmak için gerektirdiği adımları sınırlamak ve sınırın neden iyileştirilemeyeceğini açıklamak;
- Polyak-Łojasiewicz eşitsizliğini test etmek ve onun altında gradyan inişinin doğrusal hızını ve yinelemelerinin yakınsadığını ispatlamak;
- gradyan inişini bir eyer noktasının yakınında izlemek, kararlı manifoldu bulmak ve kaçış süresini kestirmek;
- rastgele başlangıçların ve pertürbasyonların neyi garanti ettiğini ve Newton yönteminin Bölüm 8'deki değişikliklere neden ihtiyaç duyduğunu söylemek;
- bir noktanın yerel minimum noktası olup olmadığına karar vermenin neden zor olduğunu açıklamak, Piyavskii algoritmasını ve dal ve sınır yöntemini elle çalıştırmak ve bir global yöntemin değerlendirmelerini saymak;
- küre üzerinde Rayleigh bölümünün kötü yerel maksimumu olmadığını ispatlamak ve kuvvet yönteminin bir gradyan çıkışı olduğunu görmek.

## Ön koşullar

Bölüm 2'den L-pürüzsüz ve kuvvetli dışbükey fonksiyonları @eq:cvxf-sufficient-decrease ve @eq:cvxf-pl ile birlikte, Bölüm 3'ün ikinci mertebeden koşullarını (@prop:kkt-second-order-unconstrained) ve Bölüm 6'nın hızlarını (@thm:gdes-nonconvex-rate, @thm:gdes-strong-rate) bilmeniz gerekir. @sec:ncvx-escape Bölüm 8'deki Newton yöntemini, @sec:ncvx-hard Bölüm 5'teki simpleks yöntemini kullanır. A1'den Rayleigh bölümünü (@thm:rayleigh) ve tekil değer ayrışımını bilmeniz gerekir. N4'ün ve N10'un kararlı manifold teoremi aktarılır, bir ispatta kullanılmaz.
