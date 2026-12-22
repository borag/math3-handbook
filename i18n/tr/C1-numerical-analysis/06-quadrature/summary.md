---
title: Özet
source: content/C1-numerical-analysis/06-quadrature/summary.md
source_hash: "32079464"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- İleri fark $O(h)$, merkezi fark ise $O(h^{2})$ hatasına sahiptir (@prop:qdr-central-error). Yuvarlama, mertebesi $\varepsilon/h$ olan bir hata ekler. Bu yüzden merkezi fark için en iyi adım yaklaşık $u^{1/3}$'tür ve bu adım yaklaşık 10 basamak verir (@prop:qdr-best-step). Karmaşık adım hiçbir şey çıkarmaz ve tam doğruluk verir (@def:qdr-complex-step).
- $Q_n(f) = \sum_j w_j f(x_j)$ kuralı, derecesi en çok $d$ olan bütün polinomlar için kesinse kesinlik derecesi $d$'dir (@def:qdr-degree-exactness). $n$ sabit düğümle, interpolasyona dayalı kuralın derecesi en az $n - 1$'dir ve ağırlıkları $\int \omega \ell_j$ olur (@prop:qdr-interpolatory).
- Kapalı Newton-Cotes formülleri eşit aralıklı düğümler kullanır (@def:qdr-newton-cotes). $n = 8$'den itibaren bazı ağırlıklar negatiftir. Bu yüzden yüksek mertebeli kurallar hataları büyütür ve ıraksayabilir.
- Peano çekirdeği $K(t)$, derecesi $m$ olan bir kuralın hatasını $\int K f^{(m + 1)}$ biçiminde yazar (@thm:qdr-peano). $K$ işaretini korursa hata $E(x^{m + 1}) f^{(m + 1)}(\xi)/(m + 1)!$ olur. Bu, yamuk ve Simpson kurallarının kesin sabitlerini verir.
- Euler-Maclaurin formülü, bileşik yamuk kuralının hatasını $h$'nin çift kuvvetleri cinsinden açar. Katsayılar Bernoulli sayılarıdır ve uçlardaki türevler görünür (@thm:qdr-euler-maclaurin). Romberg yöntemini ve periyodik fonksiyonlarda tam bir periyot üzerindeki hızlı yakınsamayı açıklar.
- Düğümleri ortogonal polinomun sıfırlarında olan $n$ düğümlü Gauss kuralı, derecesi en çok $2n - 1$ olan polinomlar için kesindir (@thm:qdr-gauss-exact). Bu, mümkün olan en büyük derecedir. Ağırlıkları pozitiftir (@prop:qdr-gauss-weights-positive). Hatası $f^{(2n)}(\xi)/(2n)! \int \omega \ell^{2}$'dir. Burada $\ell$ monik düğüm polinomudur (@thm:qdr-gauss-error). Kural her sürekli $f$ için yakınsar (@thm:qdr-gauss-convergence). Düğümler ve ağırlıklar, Jacobi matrisinin özdeğerleri ve özvektörlerinin elemanlarıdır (@prop:qdr-golub-welsch).
- Clenshaw-Curtis kuadratürü, Chebyshev interpolasyon polinomunu tek bir FFT ile integre eder (@def:qdr-clenshaw-curtis). Ağırlıkları pozitiftir (@prop:qdr-clenshaw-curtis-weights) ve çoğu fonksiyon için neredeyse Gauss kadar doğrudur.
- Uyarlamalı kuadratür, her alt aralıktaki hatayı iki kuraldan kestirir ve yalnızca kestirim çok büyükse böler (@def:qdr-adaptive, @alg:qdr-adaptive-simpson). Kestirim yanlış olabilir ve sonlu sayıda değer kullanan hiçbir kural dar bir sivri tepeye karşı güvenli değildir. $d$ boyutta çarpım kuralları $m^{d}$ değer ister.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Q_{n}(f)$ | $f$'nin $n$ değerini kullanan bir kuadratür kuralı | @sec:qdr-interpolatory |
| $K(t)$ | bir kuralın hatasının Peano çekirdeği | @sec:qdr-peano |
| $B_{k}$ | $B_k(0)$ Bernoulli sayısı | @sec:qdr-euler-maclaurin |
| $B_{k}(x)$ | $k$. dereceden Bernoulli polinomu | @sec:qdr-euler-maclaurin |
