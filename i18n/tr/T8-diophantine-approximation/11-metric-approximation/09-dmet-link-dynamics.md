---
title: "Bağlantı: rakamlar ve yörüngeler"
source: content/T8-diophantine-approximation/11-metric-approximation/09-dmet-link-dynamics.md
source_hash: "bafccb55"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım N16 Ergodik Teori okurları içindir. Bu ciltteki başka hiçbir şey ona dayanmaz.

## Rakamlar ve yörüngeler {#sec:dmet-link-digits link=N16}

$\xi = [0; a_1, a_2, \dots]$ sayısını sürekli kesir olarak yazın. Büyük bir $a_{k+1}$ kısmi bölümü, $\frac{p_k}{q_k}$ yakınsayanının iyi bir yaklaşım verdiği anlamına gelir, çünkü hata $\frac1{(a_{k+1}+2)q_k^2}$ ile $\frac1{a_{k+1}q_k^2}$ arasındadır (T1, @thm:cfr-error). Gauss dönüşümü ilk kısmi bölümü atar. Demek ki metrik yaklaşım teorisi, bu dönüşümün bir yörüngesinin $0$ yakınındaki noktalara yaptığı ziyaretlerin teorisidir.

N16 bu yoldan gider. Gauss dönüşümünün değişmez bir ölçüsü vardır ve dönüşüm ergodiktir (N16, @thm:gkm-ergodic). $b_k \geq 1$ sayıları verildiğinde, ancak ve ancak $\sum\frac1{b_k} = \infty$ ise hemen hemen her $\xi$ sonsuz sayıda $k$ için $a_k \geq b_k$ eşitsizliğini sağlar (N16, @thm:gkm-borel-bernstein). Bu, $q\psi(q)$ artmıyorsa @cor:dmet-khinchin için ikinci bir ispat verir (N16, @thm:gkm-khinchin-approx). Ayrıca hemen hemen hiçbir sayının kısmi bölümlerinin sınırlı olmadığını gösterir (N16, @prop:gkm-badly-approximable).

Rakamlar düzenli bir $\psi$ gerektirir: bir $q_k$ paydasının verilen bir kümede olup olmadığını söylemezler. Bu bölümün $A_q$ kümeleri her $\psi$ fonksiyonuna izin verir.

Form sistemleri için yörüngeler kafesler uzayında yatar. Bölüm 1, $A$'nın ancak ve ancak kafesinin yörüngesi sınırlı ise kötü yaklaşılabilir olduğunu gösterir (@thm:dgeo-dani). Bu dilde @thm:dmet-groshev, hemen hemen her yörüngenin sonsuza doğru ne kadar uzağa gittiğini söyler. Tek bir sayı için @thm:dmet-bad-winning ve @thm:dmet-winning-dimension, yörüngesi sınırlı olan noktaların boyutu $1$ olan bir küme oluşturduğunu söyler. Littlewood sanısı, köşegen matrisler grubunun belirli yörüngelerinin sınırlı olmadığını söyler. X8 Homojen Dinamik cildi bu akışları ele alacaktır.

::: check chk:dmet-link-dynamics
1. $\psi(q) = \frac1{q\log q}$ olsun. $a_{k+1}$ hangi büyüklükte olursa $\lvert\xi - \frac{p_k}{q_k}\rvert < \frac{\psi(q_k)}{q_k}$ kesinlikle sağlanır?
2. Asal sayılarda $\psi(q) = \frac1{100q}$, başka yerlerde $0$ olan $\psi$ fonksiyonunu rakamlar neden ilk cevaptaki basit yolla göremez?
:::
