---
title: "Hazır mısınız?"
source: content/T3-analytic-number-theory/00-front/02-t3-are-you-ready.md
source_hash: "81595f31"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, bu kitabın T1 Temel Sayı Teorisi ve N5 Karmaşık Analiz kitaplarından kullandığı becerileri ve N3'ten iki beceriyi denetler. 15 sorusu vardır. Soruları kalemle ve bilgisayar kullanmadan çözün. Çoğu kişi için yaklaşık 60 dakika gerekir. Cevaplar kitabın sonunda, @sec:t3-answers kısmındadır ve her cevap, o beceriyi öğreten kısmın adını verir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1'den başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabın adını verdiği kısmı okuyun. Soru 1, 2, 3, 6, 7, 8 ve 9 Bölüm 1'den itibaren, soru 13, 14 ve 15 ise Bölüm 2'den itibaren gerekir. Soru 10 ve 12 Bölüm 3 için, soru 4 ve 5 Bölüm 4 için, soru 11 ise Bölüm 6 için gerekir.

## Sayı teorisi

1. $\varphi(60)$, $\mu(60)$, $\mu(30)$, $\tau(60)$, $\Lambda(32)$ ve $\Lambda(60)$ değerlerini bulun. 60'ın bütün $d$ bölenleri üzerinden $\Lambda(d)$'nin toplamı nedir?
2. $f(n) = \sum_{d \mid n} \mu(d)/d$ olsun. $f$'yi $\varphi$ yardımıyla yazın ve $f(30)$'u bulun. Hangi Dirichlet evrişimi $\varphi$'yi verir?
3. $\tau(1) + \tau(2) + \cdots + \tau(10)$ toplamını iki yolla bulun: $\tau$'nun değerlerinden ve $ab \le 10$ olan pozitif tam sayıların $(a, b)$ ikililerini hiperbol yöntemiyle sayarak.
4. 3'ün 7 modülünde bir ilkel kök olduğunu gösterin ve 2'nin bu tabandaki indeksini bulun. $x^3 \equiv 1$ ve $x^2 \equiv 2$ denkliklerini 7 modülünde çözmek için indeksleri kullanın.
5. 3'ün, 5'in ve 15'in 43 modülündeki Legendre sembollerini bulun. Sonra 43 modülünde karesi 15 olan bir sayı bulun.
6. $\theta(x)$, $p \le x$ asalları üzerinden $\log p$'nin toplamı, $\psi(x)$ ise $n \le x$ tam sayıları üzerinden $\Lambda(n)$'nin toplamı olmak üzere, $e^{\theta(10)}$ ve $e^{\psi(10)}$ sayılarını bulun. İkinci sayı sözlerle nedir? Chebyshev sınırları $\pi(x)$ hakkında ne söyler?

## İntegraller ve seriler

7. $x^2$'nin, integratörü $\lfloor x \rfloor$ olan, $1/2$'den $7/2$'ye Riemann-Stieltjes integralini bulun. Sonra kısmi integrasyon kullanarak $1 + \frac12 + \cdots + \frac1N$ toplamını, içinde $\lfloor x \rfloor$ bulunan bilinen türden bir integral olarak yazın.
8. $\sum_{n \ge 1} n^{-x}$ serisi $x \ge 2$ için düzgün yakınsar mı? $x > 1$ için düzgün yakınsar mı?

## Karmaşık analiz

9. $s = \sigma + it$ olsun. $|n^{-s}|$'yi bulun. $\sum_{n \ge 1} n^{-s}$ neden $\operatorname{Re} s > 1$ için holomorftur ve türevi nedir?
10. $x > 0$ olsun. $s$'nin bir fonksiyonu olarak $\dfrac{x^s}{s(s + 1)}$'in kutuplarını ve oradaki rezidüleri bulun.
11. $f(s) = \dfrac{s^2(s - 1)}{s - 3}$ olsun. $f'(s)/f(s)$'nin $|s| = 2$ çemberi üzerindeki ve $|s| = 4$ çemberi üzerindeki integralini bulun. Her iki çember de saat yönünün tersine bir kez dolaşılır.
12. $x \ge 1$ ve $T > 0$ olsun. $x^s/s^2$'nin $iT$'den $2 + iT$'ye giden doğru parçası boyunca integralinin mutlak değerce en çok $2x^2/T^2$ olduğunu gösterin.
13. $\Gamma(s)$'nin kutupları nerededir? $\Gamma$'nın sıfırları var mıdır? $\Gamma(1/2) = \sqrt{\pi}$ değerinden $\Gamma(5/2)$ ve $\Gamma(-1/2)$'yi bulun.
14. $\zeta(s)$'nin hangi kutupları vardır ve rezidüleri nedir? Fonksiyonel denklem, $s$ yerine $1 - s$ konduğunda $\pi^{-s/2}\,\Gamma(s/2)\,\zeta(s)$'nin değişmediğini söyler. Bunu $\zeta(2) = \pi^2/6$ ile birlikte kullanarak $\zeta(-1)$'i bulun ve yine bunu kullanarak $\zeta(-2) = 0$ olduğunu gösterin.
15. Hadamard teoremi, mertebesi 1 ve $f(0) \ne 0$ olan bir tam fonksiyonu, $a_1, a_2, \ldots$ sıfırları üzerinden bir çarpım ile bir çarpan daha olarak yazar. Bu çarpımı yazın. $f(z) = \dfrac{\sin \pi z}{\pi z}$ için ne verir ve fazladan çarpan neden 1'e eşittir?
