---
title: Özet
source: content/S20-sequences-and-series/06-sigma-notation/summary.md
source_hash: "dda049ce"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Toplam sembolüyle $\sum_{k=m}^{n} a_k = a_m + a_{m+1} + \dots + a_n$ yazılır. $k$ harfi toplam indisidir, $m$ alt sınır, $n$ üst sınırdır.
2. İndis yalnızca bir yer tutucudur: toplamda başka anlamı olmayan her harf aynı toplamı verir. Terimden terime değişen harf indis olmalıdır.
3. Bir toplamı bu işaretle yazmak için $k$. konumdaki terimin kuralını bulun, sonra ilk ve son konumu belirleyin.
4. $\sum_{k=m}^{n} a_k$ toplamında $n - m + 1$ terim vardır. Hiç terimi olmayan toplam, yani boş toplam, 0'dır.
5. Kaydırma, terimde $k$ yerine $j + p$ koyar ve iki sınırdan da $p$ çıkarır. Ters çevirme, $k$ yerine $n + 1 - k$ koyar. İkisi de toplamı değiştirmez.
6. Toplamlar doğrusaldır: $\sum (c\,a_k + d\,b_k) = c\sum a_k + d\sum b_k$ ve $\sum_{k=1}^{n} c = nc$.
7. Bir aralık bölünür: $\sum_{k=p+1}^{n} a_k = \sum_{k=1}^{n} a_k - \sum_{k=1}^{p} a_k$. İkinci toplam, başlangıçtan bir önce durur.
8. Çarpımlar, kareler ve bölümler için bir kural yoktur: $\sum a_k b_k$ toplamı $\left(\sum a_k\right)\left(\sum b_k\right)$ değildir.
9. Bilinen toplamlar $\sum_{k=1}^{n} k = \frac{n(n + 1)}{2}$, $\sum_{k=1}^{n} (2k - 1) = n^2$ ve $r \ne 1$ için $\sum_{k=0}^{n-1} r^k = \frac{r^n - 1}{r - 1}$ toplamlarıdır. Kurallarla birlikte, her birinci dereceden terimin toplamını verirler.
10. Teleskopik bir toplamda ara terimler birbirini götürür: $\sum_{k=1}^{n} (b_{k+1} - b_k) = b_{n+1} - b_1$. Örneğin, $\sum_{k=1}^{n} \frac{1}{k(k + 1)} = 1 - \frac{1}{n + 1}$.
11. Toplam alma ile fark alma birbirinin tersidir. $F(0) = 0$ ise ve her $k \ge 1$ için $F(k) - F(k - 1) = a_k$ ise $\sum_{k=1}^{n} a_k = F(n)$ olur.
