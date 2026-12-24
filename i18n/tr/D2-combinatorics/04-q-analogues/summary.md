---
title: Özet
source: content/D2-combinatorics/04-q-analogues/summary.md
source_hash: "112c8649"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir $q$-analog, $q$ cinsinden bir ifadedir ve $q = 1$ için klasik bir sayı verir. $q$-tam sayı $[n]_q = 1 + q + \dots + q^{n-1}$ ifadesidir. $[n]_q! = [1]_q [2]_q \cdots [n]_q$ ile verilen $q$-faktöriyel ise $S_n$'nin inversiyon polinomudur.
- Gauss binom katsayısı $\binom{n}{k}_q = [n]_q!/([k]_q! \, [n - k]_q!)$, $W(n, k)$ kümesindeki kelimeleri inversiyonlarına göre sayar. Bu yüzden negatif olmayan tam sayı katsayılı bir polinomdur.
- İki $q$-Pascal kuralını sağlar: $\binom{n}{k}_q = \binom{n-1}{k-1}_q + q^k \binom{n-1}{k}_q = \binom{n-1}{k}_q + q^{n-k} \binom{n-1}{k-1}_q$. Katsayıları simetrik ve tek tepelidir.
- Bir kelime bir kutu içinde bir yoldur ve inversiyonları yolun üstündeki hücrelerdir. Bu yüzden $\binom{n}{k}_q$, $(n - k) \times k$ kutusundaki bölüntüleri büyüklüklerine göre sayar ve limiti $1/(q)_k$ olur.
- $q$-Vandermonde özdeşliği bir kelimeyi ikiye keser ve iki parça arasındaki inversiyonlar $q$'nun kuvvetini verir.
- $\mathbb{F}_p$ cismi üzerinde tersinir $n \times n$ matrislerin sayısı $p^{\binom{n}{2}} (p - 1)^n [n]_p!$ ifadesidir. $\mathbb{F}_p^n$ uzayının $k$ boyutlu alt uzaylarının sayısı ise $\binom{n}{k}_p$ olur.
- Pivotları sabit olan indirgenmiş basamak biçimlerinin sayısı, pivotların $\lambda$ bölüntüsü için $p^{|\lambda|}$ olur. Bu, alt uzayları kutudaki her bölüntü için bir hücre olacak biçimde hücrelere ayırır.
- $q$-binom teoremi: $\prod_{i<n} (1 + q^i x) = \sum_k q^{\binom{k}{2}} \binom{n}{k}_q x^k$. Limitleri, Euler'in bölüntüleri parça sayılarına göre sayan iki çarpımıdır.
- $\mathbb{F}_p^n$ uzayının maksimal alt uzay zincirlerinin sayısı $[n]_p!$ olur, tıpkı $[n]$ kümesinin sıralamalarının sayısının $n!$ olması gibi. $q$-multinom katsayısı, adımları verilmiş zincirleri sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[n]_q$ | $q$-tam sayı $1 + q + \dots + q^{n - 1}$ | @sec:qan-integers |
| $[n]_q!$ | $q$-faktöriyel $[1]_q [2]_q \cdots [n]_q$ | @sec:qan-integers |
| $\binom{n}{k}_q$ | Gauss binom katsayısı | @sec:qan-gaussian-binomial |
| $\binom{n}{k_1, \dots, k_r}_q$ | $q$-multinom katsayısı | @sec:qan-chains |
