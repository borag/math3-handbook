---
title: Özet
source: content/D1-discrete-mathematics/16-asymptotics/summary.md
source_hash: "c4c7ee58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir algoritmanın çalışma süresi, büyüklüğü $n$ olan bir girdi üzerindeki en büyük adım sayısıdır (@def:running-time). Döngü değişmezi, bir döngünün her geçişinden önce ve sonra doğru olan bir önermedir; durma koşuluyla birlikte döngünün doğru olduğunu ispatlar (@def:loop-invariant). İkili arama en çok $\lfloor \log_2 n \rfloor + 1$ tur yapar (@prop:asy-binary-search).
- $f(n) = O(g(n))$, her $n \ge n_0$ için $|f(n)| \le C |g(n)|$ demektir (@def:big-o). $\Omega$ alt sınırı verir (@def:big-omega), $\Theta$ ise iki sınırı birlikte verir (@def:big-theta). Sabitler, toplamlar, çarpımlar, zincirler ve terim toplamları için kurallar, çoğu sınırı sabit kullanmadan verir (@thm:big-o-rules) ve baş katsayısı pozitif olan $d$ dereceli bir polinom $\Theta(n^d)$'dir (@cor:asy-polynomial).
- Logaritmalar kuvvetlerden, kuvvetler üstel fonksiyonlardan, üstel fonksiyonlar da $n!$'den yavaş büyür (@prop:growth-hierarchy). Harmonik sayılar $\ln(n + 1) \le H_n \le 1 + \ln n$ eşitsizliğini sağlar (@prop:harmonic-log) ve $\log_2 n! = \Theta(n \log n)$'dir (@eq:asy-log-factorial).
- Eklemeli sıralama doğrudur ve $I$ inversiyonlu bir listede $I$ ile $I + n - 1$ arasında karşılaştırma yapar: en kötü durumda $\binom{n}{2}$, ortalama olarak yaklaşık $n^2/4$ karşılaştırma yapar (@prop:asy-insertion-cost).
- Birleştirmeli sıralama doğrudur (@thm:merge-sort-correct) ve en çok $n \lceil \log_2 n \rceil$ karşılaştırma yapar (@prop:asy-merge-cost). Sunucumuzda ölçülen süreler 2.09 ve 0.98 üsleriyle büyür (@fig:timing-plot).
- Ana teorem $T(n) = a T(n/b) + c n^d$ indirgeme bağıntısını çözer: $a$, $b^d$'den küçükse, ona eşitse ya da ondan büyükse sonuç sırasıyla $\Theta(n^d)$, $\Theta(n^d \log n)$ ya da $\Theta(n^{\log_b a})$ olur (@thm:master-theorem). Karatsuba çarpması için $\Theta(n^{\log_2 3})$ verir.
- Dijkstra algoritması, ağırlıkları negatif olmayan bir çizgede bir köşeden olan uzaklıkları bulur (@thm:dijkstra-correct). Negatif ağırlıklarla başarısız olur (@pit:asy-negative-weights). İkili yığınla $O((n + m) \log n)$ adım sürer.
- Karşılaştırmalarla yapılan bir sıralama bir karar ağacıdır (@def:asy-decision-tree) ve en kötü durumda en az $\lceil \log_2 n! \rceil$ karşılaştırma gerekir, yani $\Omega(n \log n)$ (@thm:comparison-lower-bound).
- P sınıfı, polinom çalışma süreli algoritması olan problemleri içerir; NP sınıfı ise evet cevaplarının polinom zamanda kontrol edilebilen sertifikaları olan problemleri içerir. Çizgelerin 3 renkle boyanması ve Hamilton döngüsü NP-tamdır. P'nin NP'ye eşit olup olmadığı açık bir sorudur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $O(g(n))$ | bütün büyük $n$ için, $g(n)$'nin mutlak değerinin bir sabit katından büyük olmayan dizi | @sec:big-o |
| $\Omega(g(n))$ | bütün büyük $n$ için, $g(n)$'nin mutlak değerinin pozitif bir sabit katından küçük olmayan dizi | @sec:big-o |
| $\Theta(g(n))$ | hem $O(g(n))$ hem de $\Omega(g(n))$ olan dizi | @sec:big-o |
| $H_{n}$ | $n$. harmonik sayı $1 + 1/2 + \dots + 1/n$ | @sec:comparing-growth |
