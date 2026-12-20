---
title: Özet
source: content/D2-combinatorics/02-lgv/summary.md
source_hash: "1ea65a18"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ayrıtları ağırlıklı, sonlu, döngüsüz bir yönlü çizgede $m(u, v)$, $u$'dan $v$'ye giden yolların ağırlıklarının toplamıdır. $a_i$ kaynakları ve $b_j$ hedefleri için yol matrisi $M = \bigl(m(a_i, b_j)\bigr)$ matrisidir.
- Köşeler üzerinde bir topolojik sırayla yapılan tek bir geçiş, bütün $v$ için $m(a, v)$ değerini hesaplar. Kesirsiz yok etme, $\det M$ determinantını tam sayılar üzerinde, tam çıkan bölmelerle hesaplar.
- Bir yol ailesi, her $a_i$'den $b_{\sigma(i)}$'ye birer yolla birlikte bir $\sigma$ permütasyonudur. İşareti $\operatorname{sgn} \sigma$'dır ve $\det M$, bütün yol ailelerinin işaretli toplamıdır.
- Lindström-Gessel-Viennot lemması: $\det M$, kesişmeyen yol ailelerinin işaretli toplamıdır. İlk kesişme noktasındaki kuyruk değişimi, diğer aileler üzerinde işaret değiştiren bir involüsyondur.
- Kaynakları ve hedefleri güneydoğu sırasında olan kafes yolları için, birbirini kesmek zorunda olan iki yol kesişmek zorundadır. Bu yüzden yalnızca $\sigma = \mathrm{id}$ kalır ve $\det M$, kesişmeyen aileleri sayar.
- İki yol için bu, $\binom{n}{k}^2 - \binom{n}{k-1}\binom{n}{k+1}$ ifadesini çiftlerin sayısı olarak verir; böylece Pascal üçgeninin satırları log-içbükeydir.
- $a \times b \times c$ kutusundaki düzlem bölüntüleri, $H(a, b, c)$ altıgeninin eşkenar dörtgen döşemeleri ve $a$ tane kesişmeyen yoldan oluşan aileler, tek bir nesnenin üç resmidir. Sayıları $\det\bigl(\binom{b+c}{b-i+j}\bigr)$ determinantıdır ve MacMahon formülü bu sayıyı bir çarpım olarak verir.
- Catalan sayılarının $\det(C_{i+j})$ ve $\det(C_{i+j+1})$ Hankel determinantları 1'dir, çünkü kesişmeyen Dyck yollarından oluşan tek aile çadırlar ailesidir. Aynısı, kaydırma 0 ile Motzkin sayıları için de geçerlidir.
- Elemanları en çok $n$ olan $\lambda$ biçimli yarı standart tablolar, her satır için bir yol olmak üzere kesişmeyen yollardan oluşan ailelerdir. Sayıları $\det\bigl(\binom{\lambda_j - j + i + n - 1}{n - 1}\bigr)$ determinantıdır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{PP}(a, b, c)$ | bir kutudaki düzlem bölüntülerinin sayısı | @sec:lgv-plane-partitions |
