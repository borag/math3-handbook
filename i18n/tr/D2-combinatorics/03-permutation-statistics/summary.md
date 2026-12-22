---
title: Özet
source: content/D2-combinatorics/03-permutation-statistics/summary.md
source_hash: "b3b20186"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir permütasyon istatistiği her $w \in S_n$ permütasyonuna bir sayı verir. Dağılımını $\sum_w q^{\operatorname{st}(w)}$ üreteç polinomu taşır ve polinomları aynı olan iki istatistik aynı dağılımlıdır. Devir sayısı da rekor sayısı da $q (q + 1) \cdots (q + n - 1)$ polinomunu verir.
- Bir inversiyon, yanlış sırada olan bir yer çiftidir. $w$'nin işareti $(-1)^{\operatorname{inv}(w)} = (-1)^{n - \operatorname{cyc}(w)}$'dir ve kabarcık sıralaması tam olarak $\operatorname{inv}(w)$ yer değiştirme yapar.
- Lehmer kodu, $S_n$ kümesinden $0 \le c_i \le n - i$ koşulunu sağlayan dizilere giden bir eşlemedir ve $\operatorname{inv}(w) = \sum_i c_i$ olur. Böylece $\sum_w q^{\operatorname{inv}(w)} = (1)(1 + q) \cdots (1 + q + \dots + q^{n-1})$ bulunur.
- Bir iniş, $w_i > w_{i+1}$ olan bir $i$ yeridir ve majör indeks inişlerin toplamıdır. MacMahon teoremi: $\operatorname{maj}$ istatistiğinin polinomu $\operatorname{inv}$ istatistiğininkiyle aynıdır. Polinomu bu olan bir istatistik Mahonian'dır.
- Foata'nın $F$ eşlemesi $\operatorname{maj}$'ı her adımda bir harf işleyerek $\operatorname{inv}$'e götürür ve son harfi korur.
- $A(n, k)$ Euleryen sayısı, $k - 1$ inişi olan permütasyonları sayar. $A(n, k) = k \, A(n - 1, k) + (n - k + 1) \, A(n - 1, k - 1)$ bağıntısını sağlar ve satırlar simetriktir.
- $x^n = \sum_k A(n, k) \binom{x + k - 1}{n}$ Worpitzky özdeşliği, $[n] \to [x]$ kelimelerini permütasyonlarına göre ayırır. Bu özdeşlik Euler'in serisini verir: $\sum_m m^n x^m = A_n(x)/(1 - x)^{n+1}$.
- Temel eşleme, $w$'nin devirlerini standart biçimde yazar ve parantezleri siler. Devirleri rekorlara, eksiklikleri inişlere götürür, dolayısıyla $\operatorname{exc}$ istatistiğinin dağılımı da Euleryendir.
- Bir permütasyonun elemanları arasında $p$ örüntüsünü oluşturanlar yoksa permütasyon $p$'den kaçınır. Uzunluğu 3 olan her örüntüden $S_n$ içinde $C_n$ permütasyon kaçınır ve yığınla sıralanabilir permütasyonlar $231$'den kaçınanlardır.
- Marcus-Tardos teoremi: her $p$ örüntüsü için $|\operatorname{Av}_n(p)| \le c_p^{\,n}$ eşitsizliğini bütün $n$ değerleri için birden sağlayan bir $c_p$ sabiti vardır, oysa $n!$ böyle her kuvvetten daha hızlı büyür.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{inv}(w)$ | bir $w$ permütasyonunun inversiyon sayısı | @sec:pst-inversions |
| $\operatorname{Des}(w)$ | bir permütasyonun iniş kümesi | @sec:pst-major-index |
| $\operatorname{des}(w)$ | bir permütasyonun iniş sayısı | @sec:pst-major-index |
| $\operatorname{maj}(w)$ | bir permütasyonun majör indeksi | @sec:pst-major-index |
| $A(n, k)$ | Euleryen sayı, $[n]$ kümesinin $k - 1$ inişi olan permütasyonlarının sayısı | @sec:pst-eulerian |
| $A_n(x)$ | Euleryen polinom | @sec:pst-eulerian |
| $\operatorname{exc}(w)$ | bir permütasyonun aşım sayısı | @sec:pst-fundamental-bijection |
| $\operatorname{Av}_n(p)$ | $[n]$ kümesinin $p$'den kaçınan permütasyonlarının kümesi | @sec:pst-patterns |
