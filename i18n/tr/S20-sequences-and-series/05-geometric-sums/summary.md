---
title: Özet
source: content/S20-sequences-and-series/05-geometric-sums/summary.md
source_hash: "366eba47"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Geometrik seri, bir geometrik dizinin ilk $n$ teriminin toplamı olan $a + ar + \dots + ar^{n-1}$ ifadesidir. $r \ne 1$ için toplam $a \cdot \frac{r^n - 1}{r - 1}$, $r = 1$ için $na$'dır.
2. Formülü kullanmadan önce terimleri sayın. Son terimin üssü $n$ değil, $n - 1$'dir.
3. Bir geometrik dizinin toplamları $S_n = c\left(r^n - 1\right)$ kuralına uyar ve $c \ne 0$ olan bu biçimdeki her kural bir geometrik diziden gelir.
4. Aynı cebir şu çarpanlara ayırmayı verir: $x^n - y^n = (x - y)\left(x^{n-1} + x^{n-2}y + \dots + y^{n-1}\right)$. Bu yüzden $n$ asal sayı değilse $2^n - 1$ de asal sayı değildir.
5. Anüite, eşit zaman aralıklarıyla yapılan eşit ödemelerin dizisidir. Bir dönem için faiz oranı $i$ iken $n$ tane $P$ ödemesinin değeri, son ödemeden hemen sonra $P \cdot \frac{(1 + i)^n - 1}{i}$ olur.
6. Bir dönemin oranını kullanın. Aylık eklenen yıllık %12 faiz, ayda %1 demektir. %12 değildir, %12'nin yıl sayısına bölümü de değildir.
7. $k$ dönem sonra ödenen $A$ tutarının bugünkü değeri $A(1 + i)^{-k}$'dir. $n$ tane $P$ ödemesinin bugünkü değerlerinin toplamı $P \cdot \frac{1 - (1 + i)^{-n}}{i}$ olur.
8. $L$ tutarındaki bir kredi, $P = \frac{Li}{1 - (1 + i)^{-n}}$ olan $n$ eşit ödemeyle geri ödenir. Geri ödeme tablosunda borcu kapatan kısımlar, oranı $1 + i$ olan bir geometrik dizi oluşturur. Bu yüzden uzun vadeli bir kredide ilk ödemelerin büyük bölümü faizdir.
9. $P > iL$ ise borcu bitiren ödeme sayısı bir logaritmadan çıkar. $P \le iL$ ise borç hiç küçülmez.
10. Farklı zamanlardaki ödeme tekliflerini karşılaştırmak için bütün ödemeleri $(1 + i)$ çarpanıyla aynı zamana taşıyın, sonra karşılaştırın.
