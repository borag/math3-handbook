---
title: "Bağlantı: sayı cisimleri"
source: content/T3-analytic-number-theory/01-dirichlet-series/10-ands-link-t2.md
source_hash: "0bb09f9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T2'nin okurları içindir. Sonraki bölümler ona bağlı değildir.

## Tam sayıların yerine idealler {#sec:ands-t2-link link=T2}

T2, $K = \mathbb{Q}(i)$ gibi sayı cisimlerini inceler. Orada pozitif tam sayıların yerini idealler alır ve her $\mathfrak a$ idealinin, pozitif bir tam sayı olan bir $N\mathfrak a$ normu vardır. $a_n$, normu $n$ olan ideallerin sayısı ise $\zeta_K(s) = \sum a_n n^{-s}$ Dedekind zeta fonksiyonu (@def:dzet-zeta), bu bölümün anlamında bir Dirichlet serisidir. İdeallerin asal ideallere yalnız bir ayrılışı vardır, dolayısıyla $\zeta_K$'nin bir Euler çarpımı vardır (@prop:dzet-euler).

$\mathbb{Q}(i)$ için her idealin, dört birim farkıyla, yalnız bir üreteci vardır. Demek ki $a_n = \frac14 r_2(n)$'dir ve @ex:ands-two-squares idealleri sayar: $x$ normuna kadar $\frac\pi4 x + O(\sqrt x)$ ideal vardır. $x = 10^6$ için $\frac14 (3\,141\,549 - 1) = 785\,387$ elde ederiz; $\frac\pi4 x = 785\,398.2$'dir. $\mathbb{Q}(\sqrt{-5})$ için bazı idealler tek bir elemanla üretilemez. Burada, periyodu 20 olan bir $\chi$ fonksiyonuyla $a_n = \sum_{d \mid n} \chi(d)$'dir. $\chi$, $1, 3, 7, 9$'da $1$'dir, $11, 13, 17, 19$'da $-1$'dir, başka yerlerde 0'dır. Hiperbol yöntemi $10^6$'ya kadar 1 404 984 ideal bulur.

T2'de genel teorem vardır: derecesi $n$ olan bir cisim için bu sayı $h_K \kappa_K x + O(x^{1 - 1/n})$'dir (@thm:dzet-ideal-count). $\mathbb{Q}(\sqrt{-5})$ için sınıf sayısı $h_K = 2$'dir ve $\kappa_K = \frac{\pi}{\sqrt{20}}$'dir. Demek ki $10^6$'daki ana terim 1 404 963'tür. $a_n$ katsayıları $\ge 0$'dır, dolayısıyla @thm:ands-landau gereğince serinin apsisi $\zeta_K$'nin $s = 1$ kutbundadır.
