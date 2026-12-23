---
title: "Bağlantı: sınıf sayısı formülü"
source: content/T3-analytic-number-theory/05-primes-in-progressions/10-anpr-link-t2.md
source_hash: "149e55e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T2'nin okurları içindir. Sonraki bölümler ona bağlı değildir.

## Gerçek karakterler ve kuadratik cisimler {#sec:anpr-t2-link link=T2}

Kısım 5.4, $r(n) = \sum_{d \mid n} \chi_D(d)$ sayılarını kullanır. Bir $D$ temel diskriminantı için bunların bir anlamı vardır: $r(n)$, $K = \mathbb{Q}(\sqrt D)$'nin tam sayılar halkasındaki, normu $n$ olan ideallerin sayısıdır. Demek ki $r(n) \ge 0$ olduğu ve $(m)$ idealinin $r(m^2) \ge 1$ verdiği açıktır. $K$'nin zeta fonksiyonu $\zeta_K(s) = \zeta(s)\, L(s, \chi_D)$'dir.

T2'nin sınıf sayısı formülü, $\zeta_K$'nin $s = 1$'de basit bir kutbu olduğunu ve rezidüsünün pozitif sayıların bir çarpımı olduğunu söyler. Çarpanlara ayrılış gereğince rezidü $L(1, \chi_D)$'dir. Demek ki $L(1, \chi_D) > 0$'dır. $D < 0$ için formül, $h$ sınıf sayısı ve $K$'deki birim köklerin $w$ sayısı ile, $L(1, \chi_D) = \frac{2 \pi h}{w \sqrt{|D|}}$'dir. $D = -4$ için $h = 1$ ve $w = 4$'tür ve değer $\frac\pi4$'tür. $D = -163$ için $h = 1$ ve $w = 2$'dir ve değer $\frac{\pi}{\sqrt{163}} = 0.246069\ldots$'dur.

$h \ge 1$ olduğundan $D < -4$ için $L(1, \chi_D) \ge \frac{\pi}{\sqrt{|D|}}$ elde ederiz. Bu, @thm:anpr-lower-bound sınırından $\log |D|$ mertebesinde bir çarpanla daha iyidir.

T2, $q$ modülündeki bütün karakterleri tek adımda ele alır (@thm:dzet-factorization, @cor:dzet-nonvanishing). $\mathbb{Q}(e^{2\pi i/q})$ cisminin zeta fonksiyonu, $q$ modülündeki karakterlerin ardındaki ilkel karakterler için $L(s, \chi)$ fonksiyonlarının çarpımıdır. Bunun $s = 1$'de basit bir kutbu vardır ve bu kutbu yalnızca $\zeta(s)$ verebilir. Demek ki başka hiçbir çarpan 0 değildir. Dirichlet teoremi, Kısım 5.2'deki gibi çıkar (@thm:dzet-dirichlet).
