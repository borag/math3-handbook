---
title: Özet
source: content/A5-galois-theory/05-finite-fields/summary.md
source_hash: "13607df4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir cisim $p^n$ elemanlıdır. Burada $p$ cismin karakteristiği, $n$ ise $\mathbb{F}_p$ üzerindeki derecesidir (@prop:fld-finite-field-size). $f$, $\mathbb{F}_p$ üzerinde $n$. dereceden indirgenemez bir polinom ise $\mathbb{F}_p[x]/(f)$, $p^n$ elemanlı bir cisimdir. $\mathbb{F}_8 = \mathbb{F}_2[x]/(x^3 + x + 1)$ (@ex:ffld-f8) ve $\mathbb{F}_9 = \mathbb{F}_3[i]$ (@ex:ffld-f9) buna örnektir. $\mathbb{F}_4$, $\mathbb{Z}/4$ değildir (@pit:ffld-not-zmod).
- $q$ elemanlı bir cismin her $a$ elemanı $a^q = a$ eşitliğini sağlar ve $x^q - x = \prod_a (x - a)$ olur (@prop:ffld-roots-xq). Her asal kuvvet $q$ için $q$ elemanlı bir cisim vardır (@thm:ffld-existence) ve böyle herhangi iki cisim birbirine izomorftur (@thm:ffld-uniqueness).
- $\mathbb{F}_q^\times$ grubu devirlidir ve $\varphi(q - 1)$ tane üreteci vardır. $a$ elemanı ancak ve ancak $q - 1$'i bölen her asal $\ell$ için $a^{(q-1)/\ell} \neq 1$ ise bir üreteçtir (@prop:ffld-generators). $\operatorname{ind}_g(a)$ üssü ayrık logaritmadır (@def:ffld-generator). $\mathbb{F}_{16} = \mathbb{F}_2[x]/(x^4 + x + 1)$ cisminde $x$'in sınıfı bir üreteçtir (@ex:ffld-f16).
- $\mathbb{F}_{p^n}$ cisminin alt cisimleri, $p^m$ elemanlı $\{a : a^{p^m} = a\}$ cisimleridir ve $n$'yi bölen her $m$ için bir tane vardır (@thm:ffld-subfields). Bunların kafesi, $n$'nin bölen kafesidir.
- $\operatorname{Fr}(a) = a^p$ biçimindeki Frobenius dönüşümü, $\mathbb{F}_{p^n}$ cisminin bir otomorfizmasıdır (@def:ffld-frobenius). Bu dönüşüm, mertebesi $n$ olan devirli $\operatorname{Aut}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ grubunu üretir. $\operatorname{Fr}^m$ ise $\mathbb{F}_{p^m}$ üzerindeki otomorfizmaları üretir (@thm:ffld-galois-cyclic).
- $a$ elemanının $\mathbb{F}_p$ üzerindeki eşlenikleri $a, a^p, a^{p^2}, \dots$ olur. Bunlar $a$'nın $\operatorname{Fr}$ altındaki yörüngesidir. $a$'nın minimal polinomu, yörüngedeki her $b$ için $x - b$ çarpanlarının çarpımıdır (@prop:ffld-conjugates).
- $x^{p^n} - x$ polinomu, $\mathbb{F}_p$ üzerinde derecesi $n$'yi bölen monik indirgenemez polinomların çarpımıdır (@thm:ffld-factor-xq). Dolayısıyla $\sum_{d \mid n} dN_p(d) = p^n$ olur ve Möbius ters çevirme formülü $N_2(10) = 99$ ile $N_3(5) = 48$ sonuçlarını verir.
- Rabin testi: $n$. dereceden $f$ polinomu ancak ve ancak $f$, $x^{p^n} - x$'i bölüyorsa ve $n$'yi bölen her asal $\ell$ için $\gcd(f, x^{p^{n/\ell}} - x) = 1$ ise indirgenemezdir (@prop:ffld-rabin).
- Doğrusal geri beslemeli kaydırma yazmacı, $\mathbb{F}_2[x]/(f)$ içinde $x$ ile çarpar (@def:ffld-lfsr). Periyodu $x$'in mertebesidir. Periyot ancak ve ancak $f$ indirgenemezse ve $x$ tersinir elemanlar grubunu üretiyorsa $2^n - 1$'dir (@prop:ffld-lfsr-period). Uzunluğu 4 olan sekiz yazmaçtan ikisi 15 periyoduna ulaşır (@ex:ffld-lfsr-four).
- AES, baytları eleman olarak alıp $\mathbb{F}_{256} = \mathbb{F}_2[x]/(x^8 + x^4 + x^3 + x + 1)$ cisminde hesap yapar. Çarpma, kaydırmalardan ve XOR işlemlerinden oluşur (@alg:ffld-arith). $\texttt{53}$'ün tersi $\texttt{CA}$'dır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{F}_q$ | $q$ bir asal kuvvet olmak üzere, $q$ elemanlı sonlu cisim | @sec:ffld-order |
| $\operatorname{ind}_g(a)$ | bir tersinir elemanın, bir ilkel kök tabanına göre indeksi, yani ayrık logaritması | @sec:ffld-cyclic |
| $\operatorname{Fr}$ | karakteristiği $p$ olan bir halkanın $a \mapsto a^p$ Frobenius dönüşümü | @sec:ffld-frobenius |
