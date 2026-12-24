---
title: Özet
source: content/T1-elementary-number-theory/02-primitive-roots/summary.md
source_hash: "612cc7a8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir tersinir elemanın $\operatorname{ord}_n(a)$ mertebesi, $a^k \equiv 1 \pmod n$ koşulunu sağlayan en küçük $k \geq 1$ sayısıdır. O zaman ancak ve ancak $\operatorname{ord}_n(a) \mid m$ ise $a^m \equiv 1$ olur; bu yüzden mertebe $\varphi(n)$'yi böler (@prop:ord-divides) ve $a^j$'nin mertebesi $\operatorname{ord}_n(a)/\gcd(j, \operatorname{ord}_n(a))$'dır (@prop:ord-order-of-power).
- Bir $p$ asalı modülünde her $d \mid p - 1$, tam $\varphi(d)$ tane tersinir elemanın mertebesidir (@prop:ord-count-of-order-d); çünkü $\sum_{d \mid n} \varphi(d) = n$ (@thm:ord-sum-phi) ve $x^d \equiv 1$ denkliğinin en çok $d$ kökü vardır.
- $n$ modülünde bir ilkel kök, mertebesi $\varphi(n)$ olan bir tersinir elemandır. Her $p$ asalının $\varphi(p - 1)$ tane ilkel kökü vardır (@thm:ord-primitive-p). Bir $g$ tersinir elemanı, ancak ve ancak $p - 1$'i bölen her $q$ asalı için $g^{(p-1)/q} \not\equiv 1$ ise ilkel köktür (@prop:ord-test); en küçük ilkel kökü @alg:ord-primitive-root bulur.
- Ancak ve ancak tek sayı olan bir $p$ asalı için $n$; 2, 4, $p^k$ ya da $2p^k$ ise $n$ modülünde ilkel kök vardır (@thm:ord-which-n). $p$ modülündeki bir ilkel kök, seyrek durumlar dışında $p^2$ modülüne, sonra da her $p^k$ modülüne yükselir (@prop:ord-lift-prime-power). $k \geq 3$ için $2^k$ modülünde her tersinir eleman $\pm 5^j$ biçimindedir (@prop:ord-two-power).
- $\operatorname{ind}_g(a)$ indeksi, çarpımları $p - 1$ modülünde toplamlara çevirir (@prop:ord-index-rules). İndeksle görülür ki $d = \gcd(k, p - 1)$ olmak üzere $x^k \equiv a$ denkliği ancak ve ancak $a^{(p-1)/d} \equiv 1$ ise çözülebilir ve o zaman $d$ çözümü vardır (@thm:ord-power-residue). Bebek adım-dev adım yöntemi bir indeksi yaklaşık $\sqrt p$ adımda bulur (@alg:ord-bsgs); Diffie-Hellman anahtar değişimi ise indeks hesaplamanın maliyetine dayanır.
- Carmichael fonksiyonu $\lambda_C(n)$, bir tersinir elemanın olabilecek en büyük mertebesidir; $n$'nin asal kuvvet çarpanlarındaki değerlerin en küçük ortak katıdır (@prop:ord-carmichael-formula). $\lambda_C(n)$, $\varphi(n)$'yi böler ve her tersinir eleman için $a^{\lambda_C(n)} \equiv 1$ olur.
- $\gcd(n, 10) = 1$ ise $1/n$ sayısının ondalık periyodu $\operatorname{ord}_n(10)$'dur (@prop:ord-decimal-period). Artin sanısına göre $-1$ ve tam kareler dışındaki her $a$ tam sayısı, sonsuz sayıda asal modülünde bir ilkel köktür; Aralık 2026 itibarıyla hakem değerlendirmesinden geçmiş bir ispat bilinmemektedir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{ord}_n(a)$ | $n$ modülünde bir tersinir elemanın mertebesi, $a^k = 1$ olan en küçük $k$ | @sec:ord-order |
| $\operatorname{ind}_g(a)$ | bir tersinir elemanın, ilkel kök tabanına göre indeksi, yani ayrık logaritması | @sec:ord-indices |
| $\lambda_C(n)$ | Carmichael fonksiyonu, $n$ modülünde bir tersinir elemanın en büyük mertebesi | @sec:ord-carmichael |
