---
title: "Özet"
source: content/D5-coding-theory/05-finite-fields-coding/summary.md
source_hash: "2aeea2b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\mathbb{F}_q$ üzerinde derecesi $m$ olan bir polinom, $x$'in sınıfı $\mathbb{F}_{q^m}^\times$'i ürettiğinde ilkeldir. Bunlardan $\varphi(q^m - 1)/m$ tane vardır. Yazmaçlarının periyodu en uzun periyottur: $q^m - 1$.
- Bir üreteçle çarpımlar logaritmaların toplamları olur ve Zech logaritmaları toplamları verir.
- $\gcd(n, q) = 1$ için $x^n - 1$'in $\mathbb{F}_q$ üzerinde, $q$'nun $n$ modülündeki her siklotomik yan kümesi için bir indirgenemez çarpanı vardır. Yan kümenin büyüklüğü derecedir.
- $\mathbb{F}_{q^m}$'den $\mathbb{F}_q$'ya her doğrusal dönüşüm, tek bir $a$ için $x \mapsto \operatorname{Tr}(ax)$'tir.
- $V_j = v(\alpha^j)$ dönüşümü tersinirdir ve evrişimleri çarpımlara çevirir. $\mathbb{F}_q$ üzerindeki kelimeler için $V_{qj} = V_j^q$'dur.
- $\deg a \ge \deg b$ olan $a$ ve $b$ için Öklid algoritmasında $\deg t_i + \deg r_{i-1} = \deg a$'dır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Z(i)$ | $i$'nin Zech logaritması | @sec:ffc-primitive |
| $K_s$ | $q$'nun $n$ modülünde $s$'yi içeren siklotomik yan kümesi | @sec:ffc-cyclotomic |
| $V_j$ | bir $v$ kelimesinin sonlu bir cisim üzerindeki $V$ Fourier dönüşümünün $j$. bileşeni, $V_j = v(\alpha^j)$ | @sec:ffc-fourier |
