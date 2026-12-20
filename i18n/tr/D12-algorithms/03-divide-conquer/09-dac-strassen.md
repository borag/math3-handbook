---
title: Strassen algoritması
source: content/D12-algorithms/03-divide-conquer/09-dac-strassen.md
source_hash: "0d046fc2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bağlantı: Strassen algoritması {#sec:dac-link-strassen link=A1}

Bu kısım bölümü A1'e bağlar ve kitabın geri kalanı ona bağlı değildir. İki $n \times n$ matrisin [[matrix-product|çarpımı]] $C = AB$ (@def:matrix-product) için girdiler $c_{ij} = \sum_k a_{ik} b_{kj}$ biçimindedir. Olağan yöntem (@alg:matrix-product) $n^3$ çarpma yapar. $n$ çift olsun ve her matrisi $n/2$ büyüklüğünde dört bloğa bölün:
$$
\begin{pmatrix} C_{11} & C_{12} \\ C_{21} & C_{22} \end{pmatrix} = \begin{pmatrix} A_{11} & A_{12} \\ A_{21} & A_{22} \end{pmatrix} \begin{pmatrix} B_{11} & B_{12} \\ B_{21} & B_{22} \end{pmatrix} .
$$
Bloklar sayılar gibi çarpılır. Örneğin $C_{11} = A_{11} B_{11} + A_{12} B_{21}$ olur, ama çarpanların sırası korunur. Bu, sekiz blok çarpımı demektir ve $T(n) = 8T(n/2) + \Theta(n^2)$ yine $\Theta(n^3)$ verir. V. Strassen 1969'da yedi çarpım buldu [@strassen1969]:
$$
\begin{aligned} M_1 &= (A_{11} + A_{22})(B_{11} + B_{22}) , & M_2 &= (A_{21} + A_{22}) B_{11} , \\ M_3 &= A_{11} (B_{12} - B_{22}) , & M_4 &= A_{22} (B_{21} - B_{11}) , \\ M_5 &= (A_{11} + A_{12}) B_{22} , & M_6 &= (A_{21} - A_{11})(B_{11} + B_{12}) , \\ M_7 &= (A_{12} - A_{22})(B_{21} + B_{22}) . \end{aligned}
$$
Sonra
$$
C_{11} = M_1 + M_4 - M_5 + M_7 , \quad C_{12} = M_3 + M_5 , \quad C_{21} = M_2 + M_4 , \quad C_{22} = M_1 - M_2 + M_3 + M_6 .
$$
$C_{11}$'i kontrol etmek için dört çarpımı açın. $A_{11} B_{22}$, $A_{22} B_{11}$, $A_{22} B_{22}$, $A_{12} B_{22}$ ve $A_{22} B_{21}$ terimleri birbirini götürür ve geriye $A_{11} B_{11} + A_{12} B_{21}$ kalır. Diğer üç blok da aynı yolla kontrol edilir ve hiçbir adım bir çarpımın iki çarpanının yerini değiştirmez. Böylece formüller bloklar için geçerlidir ve yedi çarpım çağrılarla hesaplanabilir. Yöntem blokların 18 toplamasını ve çıkarmasını yapar, bu yüzden şu bağıntı geçerlidir:
$$
T(n) = 7T(n/2) + \Theta(n^2) ,
$$
ve @thm:master-theorem gereğince $T(n) = \Theta(n^{\log_2 7})$ bulunur. Burada $\log_2 7 \approx 2.807$'dir. $n$ 2'nin kuvveti değilse matrisleri sıfırlarla doldurun. Karatsuba yönteminde olduğu gibi, belli bir büyüklüğün altında olağan yöntem daha hızlıdır ve programlar orada ona geçer [@cormen2022, Bölüm 4].
