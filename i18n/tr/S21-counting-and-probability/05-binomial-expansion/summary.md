---
title: Özet
source: content/S21-counting-and-probability/05-binomial-expansion/summary.md
source_hash: "16fb4bdc"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Bu bölümün başında $11^2 = 121$, $11^3 = 1331$ ve $11^4 = 14\,641$ kuvvetleri Pascal üçgeninin satırlarını gösteriyordu. Bunun nedeni $11^n = (1 + 10)^n$ olmasıdır. $11^5 = 161\,051$ içinde örüntü yalnızca eldeler yüzünden gizlenir.
2. $(a + b)^n$ ifadesini açmak için her parantezden bir harf alın ve bunu olabilecek her biçimde yapın. Her biçim, a ve b harflerinden oluşan $n$ harfli bir dizgidir. $k$ tane b harfi olan bir dizgi $a^{n-k} b^k$ verir.
3. Binom teoremi: $(a + b)^n = \sum_{k=0}^{n} \binom{n}{k} a^{n-k} b^k$. Katsayılar Pascal üçgeninin $n$. satırıdır. Bir ispat dizgileri sayar, bir diğeri tümevarımı ve Pascal kuralını kullanır.
4. Özel durumlar: $(1 + x)^n = \sum_{k} \binom{n}{k} x^k$ ve $(a - b)^n$ içinde $k$ tek sayı olan terimler negatiftir.
5. Açılımın genel terimi $\binom{n}{k} a^{n-k} b^k$, bir terimi diğerleri olmadan verir. İlk terimde $k = 0$ olur, bu yüzden $k + 1$ numaralı terimin indisi $k$ olur.
6. Binomun her parçasını sayısı ve işaretiyle birlikte parantez içine alın: $(2x)^3 = 8x^3$ ve $(-3)^3 = -27$ gibi. Bir açılımı $x = 1$ ile deneyin.
7. $b$ küçük olduğunda ilk terimler iyi bir tahmin verir: $1.02^{10} \approx 1 + 0.2 + 0.018 + 0.00096$ gibi.
8. $\binom{n}{k+1} = \binom{n}{k} \frac{n - k}{k + 1}$. Bir satırın sayıları ortaya kadar artar, sonra yine azalır.
9. $\sum_k \binom{n}{k} = 2^n$, işaretleri sırayla değişen toplam $n \ge 1$ için 0'dır ve $\sum_k k \binom{n}{k} = n 2^{n-1}$. Her toplamın teoremle bir ispatı ve sayma yoluyla bir ispatı vardır.
10. $x \ge 0$ ve $n \ge 2$ için $(1 + x)^n \ge 1 + nx + \frac{n(n - 1)}{2} x^2$. Buradan $2^n > \frac{n^2}{2}$ çıkar.

## Semboller

Bu bölüm yeni bir sembol getirmez.
