---
title: "Özet"
source: content/N9-partial-differential-equations/06-wave-equation/summary.md
source_hash: "c0d94e02"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir doğru üzerinde $C^2$ sınıfından her çözüm bir $F(x + ct) + G(x - ct)$ toplamıdır. d'Alembert formülü veriler için biricik çözümü verir ve bu çözüm $[0, T]$ üzerinde verilere kararlı bir biçimde bağlıdır (@thm:pwv-dalembert). Sürekli veriler için formül, çözümlerin bir limitidir (@prop:pwv-generalized).
- $(x, t)$'deki değer yalnızca $[x - ct, x + ct]$'deki verileri kullanır (@def:pwv-domains). Paralelkenar kuralı, türevsiz denklemdir (@prop:pwv-parallelogram).
- Sabit bir uç, orada $g = h = g'' = 0$ olmasını gerektirir. Çözüm tek fonksiyona genişletmeden gelir ve $[0, L]$ üzerinde $\frac{2L}{c}$ periyodu vardır (@prop:pwv-reflection).
- Küresel ortalamalar dalga denklemini, $r$ ve $t$'ye göre, $r = 0$'a kadar doğru olan bir denkleme dönüştürür (@prop:pwv-epd). $n = 3$ için $rM_u$ fonksiyonu bir tel gibi hareket eder (@cor:pwv-string).
- $g \in C^3$ ve $h \in C^2$ için Kirchhoff formülü $\mathbb{R}^3$'teki biricik çözümü verir (@thm:pwv-kirchhoff). Boyut indirmeyle, Poisson formülü $\mathbb{R}^2$'deki biricik çözümü verir (@thm:pwv-poisson). Büyüme üzerinde hiçbir koşul gerekmez.
- $\mathbb{R}^3$'te veriler yalnızca $|y - x| = t$ küresi üzerinde etki eder ve bir sesin keskin bir sonu vardır. $\mathbb{R}^2$'de bir dalganın bir kuyruğu vardır ve ikisinde de hiçbir sinyal $c$ hızından hızlı değildir (@prop:pwv-huygens).
- Bir odakta bir çözüm bir türev kaybedebilir (@prop:pwv-focus). Bir yuvarın dışında $0$ olan veriler için çözüm $\mathbb{R}^3$'te en çok, bir sabit ile $\frac1t$'nin çarpımıdır (@prop:pwv-decay).
- $C^2$ sınıfından bir kaynak gecikmeli potansiyeli verir: bir $y$ noktası $x$'e $|y - x|$ gecikmesiyle etki eder (@thm:pwv-retarded).
- Sıçramalı şema $\lambda = 1$ Courant sayısı için kesin, $\lambda \le 1$ için kararlı, $\lambda > 1$ için ise $\big( \lambda + \sqrt{\lambda^2 - 1} \, \big)^2$ büyüme hızıyla kararsızdır (@prop:pwv-leapfrog).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $M_u(x, r, t)$ | $t$ anında $u$'nun, $x$ merkezli ve $r$ yarıçaplı küre üzerindeki ortalaması; en çok 0 olan $r$ için de | @sec:pwv-spherical-means |
| $\gamma$ | orijine uzaklığa göre çift fonksiyon olarak, bir radyal dalganın başlangıç değeri | @sec:pwv-focus |
| $\eta$ | orijine uzaklığa göre çift fonksiyon olarak, bir radyal dalganın başlangıç hızı | @sec:pwv-focus |
| $\delta$ | doğru üzerindeki bir ızgaranın uzaydaki adımı | @sec:pwv-leapfrog |
| $U_j^k$ | bir şemanın $x = j\delta$'da, zamandaki adımın $k$ katı olan anda hesapladığı değer | @sec:pwv-leapfrog |
| $\lambda$ | sıçramalı şemanın Courant sayısı | @sec:pwv-leapfrog |
| $q$ | sıçramalı şemanın büyüme hızı | @sec:pwv-leapfrog |
