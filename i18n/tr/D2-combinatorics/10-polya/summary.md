---
title: Özet
source: content/D2-combinatorics/10-polya/summary.md
source_hash: "3293c297"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Sonlu bir $X$ kümesi üzerindeki permütasyon grubu, $X$'in permütasyonlarından oluşan, bileşke ve ters alma altında kapalı bir kümedir. Devirli grup $C_n$, dihedral grup $D_n$, simetrik grup $S_n$ ve bir küpün 24 dönmesi başlıca örneklerdir.
- Bir $G$ grubu, $X$'in boyamaları üzerinde $g \cdot f = f \circ g^{-1}$ ile etki eder. Yörüngeler, boyamaların $G$ farkıyla sınıflarıdır. Yörünge-sabitleyen teoremi gereğince $\lvert G \cdot y \rvert \cdot \lvert G_y \rvert = \lvert G \rvert$.
- Burnside lemması: yörünge sayısı, sabit nokta sayısının ortalamasıdır, $\frac{1}{\lvert G \rvert} \sum_g \operatorname{fix}(g)$. Bir boyama ancak ve ancak $g$'nin devirleri üzerinde sabit ise $g$ tarafından sabit bırakılır. Bu yüzden $g$, $k$ renkle $k^{c(g)}$ boyamayı sabit bırakır.
- $n$ boncuklu ve $k$ renkli $\frac{1}{n} \sum_{d \mid n} \varphi(d) \, k^{n/d}$ kolye vardır. $n$ asal olduğunda Fermat'nın küçük teoremi çıkar. Yansıma farkıyla da alınan kolyeler olan bilezikler, yansımaların devirleriyle sayılır.
- $Z(G)$ devir indeksi, $g \in G$ üzerinden $p_1^{m_1(g)} \cdots p_n^{m_n(g)}$ ifadesinin ortalamasıdır. Burada $m_j(g)$, uzunluğu $j$ olan devirlerin sayısıdır. $S_n$ için bu, $z_m = \prod_j j^{m_j} m_j!$ olmak üzere $\sum_m p^m / z_m$ olur.
- Pólya teoremi: boyama sınıflarını her renkteki nokta sayısına göre sayan örüntü envanteri, $Z(G)$ ifadesinde $p_j = y_1^j + \dots + y_k^j$ alınarak bulunur.
- İzomorfizma farkıyla $n$ köşeli çizgeler, ikililerin iki renkle boyamalarının $S_n$'nin ikili grubu farkıyla sınıflarıdır. Bir permütasyonun ikililer üzerindeki devir tipi, köşeler üzerindeki devir tipinden bulunur ve sayı $\sum_m 2^{c(m)}/z_m$ olur: $1, 2, 4, 11, 34, 156, \dots$.
- $\sum_n Z(S_n) t^n = \exp \bigl( \sum_k p_k t^k / k \bigr)$. $p_k = B(x^k)$ alındığında $Z(S_j)$, bir sınıfın $j$ nesneli çoklu kümelerini sayar ve $j$ üzerinden toplam, Bölüm 7'deki çoklu küme yapısıdır. Tam 3 ve 4 radikalli çoklu kümeler alkolleri ve alkanları sayar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{fix}(g)$ | $g$ tarafından sabit tutulan noktaların sayısı | @sec:pol-burnside |
| $Z(G)$ | bir $G$ permütasyon grubunun devir indeksi | @sec:pol-cycle-index |
| $p_k$ | uzunluğu $k$ olan devirler için devir indeksinin değişkeni; Pólya teoreminde $y_1^k + \dots + y_m^k$ kuvvet toplamı | @sec:pol-cycle-index |
