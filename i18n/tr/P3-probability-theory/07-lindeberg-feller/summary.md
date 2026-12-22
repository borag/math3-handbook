---
title: Özet
source: content/P3-probability-theory/07-lindeberg-feller/summary.md
source_hash: "cc51a2f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- $n$ elemanlı rastgele bir permütasyonun devir sayısı, $\mathbb{P}(I_k = 1) = 1/k$ olan bağımsız gösterge değişkenlerinin toplamıdır (@prop:lind-cycles). Farklı dağılımlara sahip bağımsız terimlerin toplamları, üçgensel bir dizinin satırlarıdır (@def:lind-array).
- Lindeberg toplamı $L_n(\varepsilon) = \sum_k \mathbb{E}[X_{n,k}^2 \mathbf{1}\{\lvert X_{n,k} \rvert > \varepsilon\}]$, varyansın $\varepsilon$ üzerindeki kısmıdır (@def:lind-lindeberg). Lyapunov koşulu Lindeberg koşulunu, Lindeberg koşulu da $\max_k \sigma_{n,k}^2 \to 0$ biçimindeki Feller koşulunu gerektirir (@prop:lind-lyapunov-implies). @alg:lind-lindeberg, kesikli dağılımlar için $L_n(\varepsilon)$ değerini kesin olarak hesaplar.
- Lindeberg-Feller teoremi (@thm:lind-lindeberg-feller): Lindeberg koşulu $S_n \Rightarrow Z$ sonucunu verir ve Feller koşulu altında bu koşul aynı zamanda gereklidir. İspat, birim diskteki çarpımları karşılaştırır (@lem:chf-power-gap).
- Lindeberg'in değiştirme yöntemi (@thm:lind-replacement), terimleri birer birer normal terimlerle değiştirir ve üç sınırlı türevi olan $f$ için $\lvert \mathbb{E} f(S) - \mathbb{E} f(Z) \rvert$ değerini sınırlar. Bu, ikinci bir ispat verir (@cor:lind-replacement-clt).
- Devirler Lindeberg koşulunu sağlar, bu yüzden $(K_n - \log n)/\sqrt{\log n} \Rightarrow Z$ olur, ama hata yalnızca $1/\sqrt{\log n}$ gibi azalır (@ex:lind-cycles-clt). Tek bir ağır terim karışım limiti verir, seyrek büyük değerler ise $0$ limitini verir.
- Bir $N(\mu, \Sigma)$ Gauss vektörünün karakteristik fonksiyonu, pozitif yarı tanımlı bir $\Sigma$ için $e^{i \langle t, \mu \rangle - \langle t, \Sigma t \rangle / 2}$ olur (@def:lind-gaussian-vector). Doğrusal dönüşümler Gauss özelliğini korur, bütün izdüşümleri normal olan bir vektör Gauss vektörüdür (@prop:lind-gaussian-linear) ve korelasyonsuz Gauss koordinatları bağımsızdır (@prop:lind-uncorrelated-independent).
- $\mathbb{R}^d$ içindeki merkezî limit teoremi (@thm:lind-multivariate), Cramér-Wold yönteminden çıkar. $I - q q^{\mathsf T}$ izdüşümü aracılığıyla Pearson istatistiğinin $\chi^2(k - 1)$ limitini verir (@prop:lind-pearson).
- Düzleştirme eşitsizliği (@prop:lind-smoothing), $\sup \lvert F - G \rvert$ değerini $\lvert \varphi - \gamma \rvert / \lvert t \rvert$ ifadesinin $[-T, T]$ üzerindeki integrali artı $24m/(\pi T)$ ile sınırlar. $T = 4\sqrt{n}/(3\rho)$ seçimiyle bu eşitsizlik, sabiti $3$ olan Berry-Esseen teoremini verir (@thm:lind-berry-esseen). @alg:lind-berry-esseen, binom dağılımı için kesin hatayı hesaplar.
- İndisi $\alpha < 2$ olan simetrik Pareto toplamları $n^{1/\alpha}$ ölçeğini ister ve karakteristik fonksiyonu $e^{-c_\alpha \lvert t \rvert^\alpha}$ olan dağılıma yakınsar (@thm:lind-stable). Bu tür kararlı dağılımların (@def:lind-stable) varyansı yoktur (@prop:lind-stable-moments). Sonsuz bölünebilir dağılımlar, küçük bağımsız terimlerin toplamlarının limitleridir ve Lévy-Khinchin formülü @eq:lind-levy-khinchin onları betimler.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $X_{n,k}$ | üçgensel bir dizinin $n$. satırının $k$. terimi | @sec:lind-arrays |
| $\sigma_{n,k}^2$ | $X_{n,k}$'nin varyansı | @sec:lind-arrays |
| $s_n$ | standartlaştırmadan önce bir toplamın yayılımı $\sqrt{\operatorname{Var} S_n}$ | @sec:lind-arrays |
| $L_n(\varepsilon)$ | Lindeberg toplamı | @sec:lind-condition |
| $K_n$ | $n$ elemanlı rastgele bir permütasyonun devir sayısı | @sec:lind-arrays |
| $H_n$ | harmonik sayı $\sum_{k \le n} 1/k$ | @sec:lind-arrays |
| $\rho_n$ | standartlaştırılmış bir dizi için Lyapunov oranı $\sum_k \mathbb{E} \lvert X_{n,k} \rvert^3$ | @sec:lind-berry-esseen |
| $N(\mu, \Sigma)$ | ortalaması $\mu$, kovaryansı $\Sigma$ olan Gauss vektörü | @sec:lind-multivariate |
| $d_n$ | $\sup_x \lvert F_n(x) - \Phi(x) \rvert$ uzaklığı | @sec:lind-examples |
| $h_T$, $\omega_T$ | düzleştirme yoğunluğu ve onun karakteristik fonksiyonu | @sec:lind-berry-esseen |
| $c_\alpha$ | $\alpha \int_0^\infty (1 - \cos u) u^{-\alpha - 1} \, du$ sabiti | @sec:lind-stable |
