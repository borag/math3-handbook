---
title: "Siegel teoremi ve Siegel-Walfisz teoremi"
source: content/T3-analytic-number-theory/08-siegel-walfisz/index.md
source_hash: "9301191b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 5 asalları hakça paylaştırır: $q$ modülündeki, $\gcd(a, q) = 1$ olan her $a$ sınıfı onların $\frac{1}{\varphi(q)}$'luk kısmını alır. Ama o teorem önce $q$'yu sabitler, sonra $x$'i büyütür. Birçok problem bekleyemez. Onlar, $q = 1000$ ya da $q = \log^5 x$ modülündeki sınıflardaki asallara, $x$ bu kadar büyük olur olmaz gerek duyar.

::: figure fig:ansg-opening {fig=t3-ansg-opening width=0.95}
$162$ $a$ sınıfının hepsi ve $10^3 \le x \le 10^6$ için, $\psi(x; 163, a)$ fonksiyonu eksi $\frac{x}{162}$ payı (ince çizgiler). Kalın çizgi $a = 1$ sınıfıdır, kesikli çizgiler ise $\pm \sqrt x$'tir. Burada hiçbir sınıf kesikli bölgeden çıkmaz.
:::

Küçük bir hatayla eşit payı istiyorsak $q$, $x$'e göre ne kadar büyük olabilir? @fig:ansg-opening içindeki hesaplama, herhangi birinin ispatlayabileceğinden çok daha iyidir. İspatın tek bir engeli vardır: Bölüm 6'nın istisnai sıfırı. Siegel 1935'te bu sıfırı $1$'den uzağa itmenin yolunu buldu, ama ispatının hesaplamamıza izin vermediği bir sabitle.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $e^{\sqrt{\log x}}$'e kadar olan $q$'lar için $\psi(x; q, a)$'yı ana terimiyle, bir istisnai sıfırın terimiyle ve bir hatayla yazmak;
- Siegel'in $L(1, \chi) \ge C(\varepsilon) q^{-\varepsilon}$ alt sınırını dört L-fonksiyonunun bir çarpımıyla ispatlamak;
- $C(\varepsilon)$ sabitinin neden etkin olmadığını ve bunun, onu kullanan bir teorem için ne anlama geldiğini söylemek;
- $q \le (\log x)^A$ için Siegel ve Walfisz teoremini ispatlamak ve kullanmak;
- $L(1, \chi)$ için bir sınırı sınıf sayıları için bir sınıra çevirmek;
- bir sayıyı bir asal artı bir karesiz sayı olarak yazmanın yollarını saymak.

## Ön koşullar

Bölüm, Bölüm 4'ten $\sigma > 0$'da $L(s, \chi)$ için sınırı ve Kısım 5.4'ten $r(n) = \sum_{d \mid n} \chi(d)$ sayılarını kullanır. Bölüm 6'dan, [[exceptional-zero|istisnai sıfırı]] ile birlikte sıfırsız bölgeyi, Bölüm 7'den ise $\psi(x, \chi)$ için açık formülü kullanır. N5'ten Taylor katsayıları için Cauchy sınırı gerekir.

Daha önceki gibi $\log$ doğal logaritmadır, $p$ bir asaldır, $s = \sigma + it$'dir ve $\chi_0$ esas karakterdir. $\psi(x; q, a)$ fonksiyonu, $n \equiv a \pmod q$ olan $n \le x$'ler üzerinden $\Lambda(n)$'nin toplamıdır. $\theta(x; q, a)$ ve $\pi(x; q, a)$ fonksiyonları, sınıftaki $p \le x$ asallarının $\log p$'lerinin toplamı ve bu asalların sayısıdır. Bu bölümün bazı sabitleri ispatlardan hesaplanamaz ve metin bunu her seferinde söyler.
