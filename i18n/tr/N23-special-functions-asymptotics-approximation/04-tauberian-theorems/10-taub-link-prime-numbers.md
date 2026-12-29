---
title: "Bağlantı: asal sayılar"
source: content/N23-special-functions-asymptotics-approximation/04-tauberian-theorems/10-taub-link-prime-numbers.md
source_hash: "7f4aa277"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, bu bölümün ispatlarını T3'ün asal sayılar için yöntemleriyle karşılaştırır.

## Kontur integralleriyle asal sayı teoremi {#sec:taub-link-contour link=T3}

T3 asal sayı teoremini Newman'ın Tauber teoremiyle (@thm:anpt-newman) ispatlar [@newman1980]. Bu teorem $[0, \infty)$ üzerinde sınırlı ve her sınırlı aralıkta Riemann integrallenebilir bir $f$ fonksiyonu hakkındadır. Laplace dönüşümü $\int_0^\infty f(t) e^{-zt} \, dt$, $\operatorname{Re} z = 0$ doğrusunun her noktasının yakınında holomorf bir fonksiyona genişliyorsa $\int_0^\infty f(t) \, dt$ yakınsar. İspat bir kontur integralidir. $a_n \ge 0$ için bu, $a_n$'nin ortalama değerini verir (@thm:anpt-tauberian).

Varsayımlar iki noktada farklıdır.

| | T3, Newman'ın yöntemiyle | bu bölüm |
| --- | --- | --- |
| $\sum_{n \le x} a_n$'nin büyüklüğü | $O(x)$ sınırı bir varsayımdır | öbür varsayımlardan çıkar |
| $\operatorname{Re} s = 1$ doğrusu üzerinde | $F(s) - \frac{c}{s - 1}$ doğrunun yakınında holomorftur | $F(s) - \frac{c}{s - 1}$ doğruya kadar süreklidir |

T3, ikinci biçimdeki teoremi bir olgu olarak ifade eder (@thm:anpt-wiener-ikehara). $F(s) - \frac{c}{s - 1}$'in ve türevinin doğruya kadar sürekli olduğu durumu ispatlar (@prop:anpt-ikehara-smooth). Bizim @cor:taub-ikehara-dirichlet sonucumuz bu olgunun tam bir ispatıdır.

Asallar için iki yöntem de işler, çünkü $\zeta$ doğrunun yakınında holomorftur ve sınır @lem:taub-chebyshev lemmasında vardır. Sıfırlar üzerine koşuldan kaçınılamaz. $\psi(x) \sim x$ ise bütün gerçek $\tau \ne 0$ için $\zeta(1 + i\tau) \ne 0$'dır (@prop:anpt-converse). Demek ki asal sayı teoremi ile $\zeta$'nın $\operatorname{Re} s = 1$ doğrusu üzerinde sıfırı olmadığı ifadesi denktir. T3'te ayrıca $\pi$, $\psi$ ve $n$. asal için biçimlerin denkliği (@prop:anpt-equivalents) ve karmaşık sayılar olmadan bir ispata götüren, Selberg'in bir eşitliği (@thm:anpt-selberg) vardır.

Bir hata terimi için $-\frac{\zeta'(s)}{\zeta(s)} \frac{x^s}{s}$'nin bir doğru boyunca integrali alınır ve doğru sola kaydırılır. 1'deki kutup ana terim $x$'i verir ve $\zeta$'nın sıfırları doğrunun ne kadar ileri gidebileceğini sınırlar. Bu, @eq:anzr-kadiri ve @eq:anzr-vinogradov-korobov sınırlarıyla, T3'ün sıfırsız bölgeler üzerine bölümünün konusudur. Yöntem, $\frac{\zeta'}{\zeta}$'nın yalnızca sürekliliğini değil, doğrunun yakınında sınırlarını gerektirir. Karşılığında bir hız verir.

::: check chk:taub-link-prime-numbers
1. Newman'ın teoreminde $f(t) = e^{-t} \psi(e^t) - 1$ alın. $\psi$ hakkındaki hangi ifade $\int_0^\infty f(t) \, dt$'nin yakınsadığını söyler?
2. $\zeta$'nın $1 + i\tau$'da bir sıfırı olduğunu varsayın. @lem:taub-kernel-transform ispatının hangi adımı başarısız olurdu?
:::
