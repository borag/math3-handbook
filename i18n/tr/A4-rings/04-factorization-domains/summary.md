---
title: Özet
source: content/A4-rings/04-factorization-domains/summary.md
source_hash: "70993055"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir tamlık bölgesinde ancak ve ancak $(a) \subseteq (b)$ ise $b \mid a$ olur. Ayrıca ancak ve ancak $(a) = (b)$ ise $a \sim b$ olur, yani bir $u$ tersinir elemanı için $a = ub$ olur (@prop:ufd-associates-ideal). En büyük ortak bölen var olmayabilir: $\mathbb{Z}[\sqrt{-5}]$ içinde $6$ ile $2 + 2\sqrt{-5}$ için yoktur.
- Bir indirgenemez elemanın yalnızca aşikâr çarpanlara ayrılışları vardır. Bir asal eleman ise Öklid lemmasını sağlar (@def:ufd-irreducible, @def:ufd-prime). Her asal eleman indirgenemezdir. $\mathbb{Z}[\sqrt{-5}]$ içinde $2$ indirgenemezdir ama asal değildir ve $6 = 2 \cdot 3 = (1 + \sqrt{-5})(1 - \sqrt{-5})$ olur.
- Bir Öklid bölgesinde kalanlı bölme vardır (@def:ufd-euclidean). $\mathbb{Z}$, $F[x]$ ve $\mathbb{Z}[i]$ halkaları Öklid bölgesidir. $\mathbb{Z}[i]$ içinde $a/b$ değerini en yakın bir kafes noktasına yuvarlarız ve böylece $N(r) \leq N(b)/2$ olur (@alg:ufd-gaussian-divmod). Öklid algoritması en büyük ortak bölenleri ve Bézout katsayılarını verir.
- Her Öklid bölgesi bir PID'dir (@thm:ufd-euclidean-pid). Bir PID'de en büyük ortak bölenler vardır ve Bézout özdeşliğini sağlar; indirgenemez elemanlar asaldır ve maksimal idealler üretir. $\mathbb{Z}[\tfrac{1 + \sqrt{-19}}{2}]$ halkası bir PID'dir ama Öklid bölgesi değildir.
- UFD, indirgenemez elemanlara çarpanlara ayrılışların var olduğu ve bu ayrılışların sıra ve ilişkili eleman farkıyla tek olduğu bir tamlık bölgesidir (@def:ufd-ufd). Bir UFD'de indirgenemez elemanlar asaldır ve en büyük ortak bölenler vardır. Her PID bir UFD'dir (@thm:ufd-pid-ufd), çünkü bir PID'de artan ideal zincirleri durur. Böylece cisimler $\subset$ Öklid bölgeleri $\subset$ PID'ler $\subset$ UFD'ler $\subset$ tamlık bölgeleri olur ve her kapsama kesindir.
- Gauss asalları, tersinir elemanlar farkıyla, $1 + i$, $q \equiv 3 \pmod 4$ olan asallar ve $p = a^2 + b^2 \equiv 1 \pmod 4$ olan asalların $a \pm bi$ çarpanlarıdır (@thm:ufd-gaussian-primes). Dolayısıyla tek sayı olan bir $p$ asalı, ancak ve ancak $p \equiv 1 \pmod 4$ ise iki kare toplamıdır (@thm:ufd-two-squares).
- Çarpanlama $\mathbb{Z}[\sqrt{-5}]$, $\mathbb{Z}[\sqrt{-3}]$ ve $\mathbb{Z}[x^2, x^3]$ içinde başarısız olur. $\mathbb{Z}[\sqrt{-5}]$ içinde idealler bunu onarır: $(6) = P^2 Q Q'$ tek bir biçimde yazılır. Kummer'in ideal sayıları ve Dedekind'in idealleri ideal teorisini başlattı.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $a \sim b$ | $a$ ve $b$ ilişkili elemanlardır; bir tersinir eleman $u$ için $a = ub$ | @sec:ufd-divisibility |
| $\gcd(a, b)$ | $a$ ile $b$'nin en büyük ortak böleni | @sec:ufd-divisibility |
