---
title: Özet
source: content/P2-statistics/08-rank-permutation-tests/summary.md
source_hash: "818f0e62"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Her yeniden sıralama aynı dağılıma sahipse değişkenler değiştirilebilirdir (@def:perm-exchangeable). B.a.d. bir örneklem değiştirilebilirdir ve sürekli bir dağılım için rankları $n!$ permütasyon üzerinde düzgündür (@thm:perm-ranks-uniform). Bu yüzden bir rank istatistiğinin sıfır dağılımı her sürekli dağılım için aynıdır (@def:perm-rank).
- İşaret testi $m_0$'ın üstündeki değerleri sayar; bu sayı $H_0$ altında $\operatorname{Bin}(n, \frac12)$ dağılımına sahiptir (@def:perm-sign-test). Test yalnızca bir ortanca ister ve sıra istatistikleri ortanca için, güveni binom dağılımından kesin olarak bulunan bir aralık verir (@prop:perm-sign-interval). Kesikli bir sıfır dağılımı az sayıda düzey sunar (@pit:perm-discrete-level).
- $W^+$ işaretli rank istatistiği, pozitif $X_i$ değerleri üzerinden $|X_i|$ büyüklüklerinin ranklarını toplar (@def:perm-signed-rank). 0 etrafında simetrik bir dağılım için üreten fonksiyonu $2^{-n} \prod_k (1 + z^k)$'dir (@thm:perm-signed-rank-null); ortalaması $\frac{n(n+1)}{4}$, varyansı $\frac{n(n+1)(2n+1)}{24}$'tür (@prop:perm-signed-rank-moments). Hodges-Lehmann kestirimi Walsh ortalamalarının ortancasıdır (@def:perm-hodges-lehmann).
- $W$ rank toplamı istatistiği, birleştirilmiş örneklemde bir örneklemin ranklarını toplar ve $U$, $X_i < Y_j$ olan çiftlerin sayısı olmak üzere $W = U + \frac{n(n+1)}{2}$ olur (@def:perm-rank-sum, @prop:perm-u-pairs). Sıfır dağılımı bir özyinelemeden gelir (@alg:perm-rank-sum-null); ortalaması $\frac{n(N+1)}{2}$, varyansı $\frac{mn(N+1)}{12}$'dir (@prop:perm-rank-sum-moments).
- Bir permütasyon testi istatistiği, verinin bütün yeniden düzenlemeleri üzerindeki değerleriyle karşılaştırır (@def:perm-permutation-test). Veri $H_0$ altında değiştirilebilir olduğunda testin düzeyi kesindir (@thm:perm-exact-level). $\frac{1 + \#\{b : T_b \ge t\}}{B + 1}$ Monte Carlo p-değeri her $B$ için düzeyi tutar (@alg:perm-monte-carlo, @prop:perm-monte-carlo-valid). Eşit olmayan yayılımlar değiştirilebilirliği bozar (@pit:perm-unequal-spread).
- $H$ Kruskal-Wallis istatistiği $k$ grubun ortalama ranklarını karşılaştırır ve $H_0$ altında $\chi^2(k-1)$ dağılımına yakındır (@def:perm-kruskal-wallis, @prop:perm-kruskal-wallis-limit). Spearman'ın $\rho_s$'si ve Kendall'ın $\tau$'su monoton bir ilişkiyi ölçer (@def:perm-spearman, @eq:perm-spearman-d) ve bir koordinatı permüte etmek bağımsızlığı test eder.
- $D_n$ Kolmogorov-Smirnov istatistiği $F_n$ ile $F_0$ arasındaki en büyük uzaklıktır (@def:perm-ks). Sıfır dağılımı sürekli bir $F_0$'a bağlı değildir (@thm:perm-ks-distribution-free) ve $\sqrt n \, D_n$, Kolmogorov dağılımına yakınsar (@eq:perm-kolmogorov). Kestirilen parametreler dağılımı değiştirir (@pit:perm-ks-estimated). İki örneklem istatistiği $D_{m,n}$ bir rank istatistiğidir.
- Asimptotik göreli etkinlik, iki testin aynı güç için gereksindiği örneklem büyüklüklerinin limit oranıdır (@def:perm-are). İşaret testinin normal veri için etkinliği $\frac{2}{\pi} = 0.637$'dir (@prop:perm-are-sign), Wilcoxon testininki $\frac{3}{\pi} = 0.955$'tir (@eq:perm-are-wilcoxon). Wilcoxon testininki hiçbir zaman $0.864$'ün altına düşmez (@thm:perm-hodges-lehmann-bound) ve Wilcoxon testi ağır kuyruklarda kazanır.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $W^{+}$ | işaretli rank istatistiği; pozitif $X_i$ değerleri üzerinden $\lvert X_i \rvert$ büyüklüklerinin ranklarının toplamı | @sec:perm-signed-rank |
| $\rho_{s}$ | Spearman rank korelasyonu; iki koordinatın ranklarının korelasyonu | @sec:perm-kruskal |
| $D_{m,n}$ | iki örneklem Kolmogorov-Smirnov istatistiği; iki ampirik dağılım fonksiyonu arasındaki en büyük uzaklık | @sec:perm-ks |
