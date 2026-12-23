---
title: "Asal sayı teoremi"
source: content/T3-analytic-number-theory/03-prime-number-theorem/index.md
source_hash: "3a0e2ca3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

200'e kadar 46 asal vardır. @fig:anpt-opening içindeki merdiven bunların her birinde bir basamak çıkar. Basamaklara yakından bakınca hiçbir kural görmezsiniz: 113'ün ardından 14 uzunluğunda bir boşluk gelir, sonra da 127 ve 131. Ama geri çekilirseniz merdiven, biraz bükülen pürüzsüz bir eğri gibi görünür. Kesikli eğrinin her $x$ noktasındaki eğimi $\frac{1}{\log x}$'tir. Bu eğri $49.1$'de biter, yalnızca üç basamak fazla yüksekte.

::: figure fig:anpt-opening {fig=t3-anpt-opening width=0.95}
$x \le 200$ için, $x$'e kadar olan asalların $\pi(x)$ sayısı, bir merdiven olarak. Kesikli eğri $\operatorname{li}(x) = \int_2^x \frac{dt}{\log t}$, noktalı eğri $\frac{x}{\log x}$'tir.
:::

Asal sayı teoremi $\pi(x) \sim \frac{x}{\log x}$ olduğunu söyler. Sözle söylersek, büyük bir $x$ sayısının yakınında yaklaşık olarak her $\log x$ sayıdan biri asaldır. T1 ve N5 bunu ifade eder, bu bölüm ise ispatlar. İspat üç parçadan oluşur. $-\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonunun katsayıları asal kuvvetlerindedir. Zeta fonksiyonunun $\sigma = 1$ doğrusu üzerinde sıfırı yoktur, dolayısıyla $-\frac{\zeta'(s)}{\zeta(s)}$ fonksiyonunun orada yalnızca $s = 1$'deki kutbu vardır. Sonra bir kontur integrali bu bilgiyi fonksiyondan katsayıların toplamlarına geri taşır.

Üçüncü parça, $a_n \ge 0$ dizileri üzerine genel bir teoremdir ve onu Möbius fonksiyonu için yeniden kullanırız. Bölüm, Selberg'in formülünü de gösterir; ondan yola çıkarak teorem karmaşık sayılar olmadan ispatlanabilir. Sonunda $10^{10}$'a kadar olan asalları, bir listelerini yapmadan sayarsınız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\pi(x)$, $\theta(x)$, $\psi(x)$ ve $n$. asal üzerine ifadeler arasında, bir hata terimiyle de, geçiş yapmak;
- $\operatorname{li}(x)$'i $\frac{1}{\log x}$'in kuvvetlerine göre açmak ve nerede durulacağını söylemek;
- Newman'ın teoremini ispatlamak ve ondan asal sayı teoremini çıkarmak;
- $\zeta(s)$'nin $\sigma = 1$ doğrusu üzerindeki bir sıfırının asal sayı teoremiyle neden çeliştiğini açıklamak;
- Wiener ve Ikehara'nın teoremini kullanmak ve onun $a_n \ge 0$ koşulunu neden gerektirdiğini söylemek;
- $\mu(n)$'nin $x$'e kadar toplamının $o(x)$ olduğunu göstermek ve $\sum \frac{\mu(n)}{n}$ toplamını bulmak;
- Selberg'in formülünü ispatlamak ve elementer ispatın onu nasıl kullandığını söylemek;
- $\pi(x)$'i yaklaşık $x^{3/4}$ adımda hesaplamak.

## Ön koşullar

Bölüm 1'den kısmi toplamaya (@thm:ands-partial-summation), integral formülüne (@prop:ands-integral-formula), $\mu$ ve $\Lambda$'nın serilerine (@prop:ands-first-series), hiperbol yöntemine ve Mertens teoremlerine ihtiyacınız var. T1, $\theta$ ve $\psi$ fonksiyonlarını (@def:cheb-theta-psi) ve Chebyshev'in sınırlarını (@thm:cheb-bounds) verir. N5, rezidü teoremini (@thm:res-residue-theorem), $\zeta(s)$'nin $\sigma > 0$ yarı düzlemine devamını (@thm:gz-zeta-continuation) ve $\zeta(1 + it) \ne 0$ teoremini (@thm:gz-no-zeros-line) verir. $p$ harfi her zaman bir asaldır.
