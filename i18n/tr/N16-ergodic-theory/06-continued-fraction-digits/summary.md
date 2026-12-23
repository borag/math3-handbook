---
title: "Özet"
source: content/N16-ergodic-theory/06-continued-fraction-digits/summary.md
source_hash: "15943da7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $x = [0; a_1, a_2, \dots]$'nin basamakları $a_n = \lfloor 1 / G^{n-1}x \rfloor$'tir.
- İlk $n$ basamağı verilmiş olan sayılar, uzunluğu $\frac{1}{q_n (q_n + q_{n-1})}$ olan bir aralık oluşturur ve $G^n$ onu sınırlı bozulmayla $(0, 1)$'in üzerine gönderir.
- $G$, yoğunluğu $\frac{1}{(1 + x) \log 2}$ olan Gauss ölçüsünü korur. Ergodiktir ve karıştırıcıdır.
- Hemen hemen her $x$ için: $k$ basamağının sıklığı $c_k$'dir, basamakların geometrik ortalaması $K_0 = 2.6854\dots$'e yakınsar, aritmetik ortalamaları $\infty$'a ıraksar ve $\frac1n \log q_n \to \frac{\pi^2}{12 \log 2}$ olur. Bir ondalık basamak ortalama olarak $0.9703$ basamak belirler.
- Rastgele bir $x$ için $G^n x$'in dağılımı, $\theta = 0.7592$ olmak üzere en çok $\theta^n \log 2$ hatayla $\mu$'ye yakınsar.
- $a_n \ge b_n$, $\sum \frac{1}{b_n}$ ıraksıyorsa hemen hemen her $x$ için sonsuz kez geçerlidir, yakınsıyorsa hemen hemen hiçbir $x$ için sonsuz kez geçerli değildir.
- $\sum \psi(q) = \infty$ ise ve $q \psi(q)$ artmıyorsa $\lvert x - \frac pq \rvert < \frac{\psi(q)}{q}$ eşitsizliğinin hemen hemen her $x$ için sonsuz çoklukta çözümü, seri yakınsıyorsa sonlu sayıda çözümü vardır.
- Karesel irrasyoneller ve $e$ istisnadır. Basamakları sınırlı olan sayılar kötü yaklaşılabilir sayılardır ve sıfır ölçülü bir küme oluştururlar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $G$ | sürekli kesirlerin Gauss dönüşümü | @sec:gkm-opening |
| $a_n$ | $x$'in sürekli kesrinin $n$ numaralı basamağı | @sec:gkm-opening |
| $X$ | $(0, 1)$'deki irrasyonel sayıların kümesi | @sec:gkm-opening |
| $p_n/q_n$ | $x$'in, payı $p_n$ ve paydası $q_n$ olan $n$ numaralı yakınsayanı | @sec:gkm-convergents |
| $I(w)$, $I_n(x)$ | ilk basamakları $w$ olan sayıların aralığı ve mertebesi $n$ olup $x$'i içeren aralık | @sec:gkm-convergents |
| $\psi_w$ | $G^n$'nin $w$ kelimesine ait ters kolu | @sec:gkm-convergents |
| $\mu$ | Gauss ölçüsü | @sec:gkm-gauss-measure |
| $\widehat{T}$ | $T = G$ için, Gauss dönüşümünün, $\widehat\mu$ ölçüsüyle kare üzerindeki $\widehat{G}$ doğal genişlemesi | @sec:gkm-gauss-measure |
| $c_k$ | ilk basamağı $k$ olan noktaların Gauss ölçüsü | @sec:gkm-statistics |
| $K_0$ | Khinchin sabiti | @sec:gkm-statistics |
| $d_n$ | $x$'in $n$ ondalık basamağının belirlediği sürekli kesir basamaklarının sayısı, $d_n(x)$ olarak | @sec:gkm-statistics |
| $P$ | $\mu$'ye göre yoğunluklar için aktarma operatörü | @sec:gkm-kuzmin |
| $\theta$ | $2 \zeta(3) - \zeta(2) = 0.7592$ | @sec:gkm-kuzmin |
