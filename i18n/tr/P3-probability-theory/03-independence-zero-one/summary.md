---
title: Özet
source: content/P3-probability-theory/03-independence-zero-one/summary.md
source_hash: "cf11b15c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $\mathcal{F}_i$ σ-cebirleri, sonlu sayıda tanesinden birer olay alındığında çarpım kuralı geçerliyse bağımsızdır (@def:indep-sigma-algebras). Rastgele değişkenler, σ-cebirleri bağımsız olduğunda bağımsızdır. İki zarda $\sigma(X)$ ve $\sigma(Y)$, çarpım kuralının $4096$ testinin hepsinden geçer.
- Çarpım kuralını, σ-cebirleri üreten π-sistemlerinde kontrol etmek yeter (@thm:indep-pi-system). Bağımsız σ-cebirlerin ayrık grupları bağımsız σ-cebirler üretir (@thm:indep-grouping), bu yüzden bağımsız bir dizinin ayrık bloklarının fonksiyonları bağımsızdır.
- Bağımsız değişkenlerin ortak dağılımı, dağılımlarının çarpımıdır (@prop:indep-product-law) ve bir çarpımın beklenen değeri, beklenen değerlerin çarpımıdır (@prop:indep-mean-product). Verilen dağılımlara sahip bağımsız diziler vardır ve Kolmogorov genişleme teoremi, sonlu parçalarının tutarlı dağılımlarından bir dizi kurar.
- İkişerli bağımsızlık, bağımsızlıktan daha zayıftır. $k$ adil bitten, mod $2$ toplamlar $2^k - 1$ ikişerli bağımsız adil bit verir (@prop:indep-xor). İkişerli bağımsız değişkenlerin varyansları toplanır (@prop:indep-variance-pairwise), bu yüzden Chebyshev eşitsizliği ve zayıf yasa hâlâ geçerlidir. Bu bitler daha az rastgele bit ister ve bu, algoritmaları rastgelelikten arındırır.
- Borel ve Cantelli'nin ikinci lemması ikişerli bağımsız olaylar için ve daha genel olarak $\operatorname{Var}(N_n) / m_n^2 \to 0$ olduğunda geçerlidir (@thm:indep-borel-cantelli-pairwise). $n$'de başlayan $c \log_2 n$ uzunluğunda tura serileri $c < 1$ için sonsuz kez, $c > 1$ için sonlu kez ortaya çıkar ve $n$ adil atışta en uzun seri için $L_n / \log_2 n \to 1$ olur (@prop:indep-longest-run).
- Kuyruk σ-cebiri, değişkenlerin hiçbir sonlu sayıdakine bağlı olmayan olayları içerir (@def:indep-tail). Kolmogorov 0-1 yasası, bağımsız bir dizinin kuyruk olayının olasılığının $0$ ya da $1$ olduğunu söyler, çünkü kuyruk olayı kendisinden bağımsızdır (@thm:indep-kolmogorov-01). Kuyruk değişkenleri hemen hemen kesin olarak sabittir. Hemen hemen kesin olarak $0$ olmayan bağımsız ve aynı dağılımlı katsayılar için $\sum_n X_n z^n$ serisinin yakınsaklık yarıçapı, $\mathbb{E}[\log^+ \lvert X_1 \rvert]$ sonlu olup olmamasına göre $1$ ya da $0$'dır.
- Değiştirilebilir bir olay, dizinin sonlu permütasyonları altında değişmeyen bir olaydır (@def:indep-exchangeable). Bağımsız ve aynı dağılımlı değişkenler için Hewitt-Savage 0-1 yasası gereğince olasılığı $0$ ya da $1$'dir (@thm:indep-hewitt-savage). Bu yüzden bir rastgele yürüyüşün sonsuz kez $0$'a dönme olasılığı $0$ ya da $1$'dir ve $\limsup_n S_n$ bir sabittir.
- Bir 0-1 yasası, “olasılık nedir?” sorusunu “$0$ mı, $1$ mi?” sorusuna çevirir. Rastgele seriler, perkolasyon ve normal sayılar için hangisi olduğuna ikinci bir argüman karar verir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\sigma(X_i : i \in I)$ | $X_i$ değişkenlerinin ürettiği σ-cebir | @sec:indep-generators |
| $Y_S$ | $S$ içindeki bitlerin paritesi $\sum_{i \in S} B_i \bmod 2$ | @sec:indep-pairwise |
| $L_n$ | $n$ atıştaki en uzun tura serisinin uzunluğu | @sec:indep-borel-cantelli |
| $\mathcal{T}$ | bir dizinin kuyruk σ-cebiri | @sec:indep-tail |
| $\log^+ x$ | pozitif kısım $\max(\log x, 0)$ | @sec:indep-tail |
