---
title: Özet
source: content/P3-probability-theory/02-expectation-integral/summary.md
source_hash: "bb01eb1e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Beklenen değer, olasılığa göre alınan integraldir: $\mathbb{E}[X] = \int_\Omega X \, d\mathbb{P}$. Bu yüzden N6'nın teoremleri ona uygulanır. Bir ortalama örnek uzayda ya da dağılıma göre hesaplanabilir: $\mathbb{E}[g(X)] = \int g \, d\mu_X$ (@thm:pexp-change-variables). İspat standart makinele yapılır: gösterge fonksiyonları, basit fonksiyonlar, monoton limitler, pozitif ve negatif kısımlar.
- Markov eşitsizliği bir kuyruğu bir ortalamayla sınırlar. Bir $\varphi$ fonksiyonuyla birlikte Chebyshev eşitsizliğini ve Chernoff sınırını verir. Jensen ve Hölder eşitsizlikleri her olasılık için geçerlidir. Lyapunov eşitsizliği, $(\mathbb{E}|X|^p)^{1/p}$ ifadesinin $p$ arttıkça azalmadığını söyler (@prop:pexp-lyapunov).
- Kuyruk formülü $\mathbb{E}[X] = \int_0^\infty \mathbb{P}(X > t) \, dt$, Tonelli teoremi sayesinde her $X \ge 0$ için geçerlidir.
- Monoton yakınsaklık, Fatou lemması ve baskın yakınsaklık limitlerle ortalamaların sırasını değiştirmeyi sağlar. Monoton yakınsaklık, negatif olmayan terimler için Wald özdeşliğini verir. Bunun için $N$ üzerinde bir moment koşulu gerekmez (@prop:pexp-random-sum).
- Limitte kaçan kütle $\lim_K \limsup_n \mathbb{E}[(X_n - K)^+]$ ifadesidir (@prop:pexp-escape). $n \, \mathbf{1}\{U < 1/n\}$ sivri uçları için bu değer $1$'dir.
- $K \to \infty$ iken $\sup_i \mathbb{E}[|X_i| \mathbf{1}\{|X_i| > K\}] \to 0$ ise bir aile düzgün integrallenebilirdir. Denk olarak, aile $L^1$'de sınırlıdır ve düzgün mutlak süreklidir (@prop:pexp-ui-forms). Bir $p > 1$ için $L^p$'de bir sınır ya da integrallenebilir tek bir baskın değişken yeterlidir (@prop:pexp-bounded-lp-ui). de la Vallée Poussin ölçütü, $G(x)/x \to \infty$ olan bir $G$ fonksiyonuyla kesin koşulu verir (@thm:pexp-vallee-poussin).
- Kuyruk ortalamalarının bir simülasyonu düzgün integrallenebilirliği test edebilir ama ağır bir kuyruğu göremez.
- Vitali teoremi: $X_n$ olasılıkta $X$'e yakınsıyorsa, $X_n$ ancak ve ancak $(X_n)$ düzgün integrallenebilirse $L^1$'de $X$'e yakınsar (@thm:pexp-vitali). Scheffé lemması: negatif olmayan değişkenler için ya da yoğunluklar için, hemen hemen her yerde yakınsama ve ortalamaların yakınsaması $L^1$'de yakınsamayı verir. Yoğunluklar için bu, toplam varyasyon uzaklığında yakınsamayı da verir (@prop:pexp-scheffe).
- Dört yakınsama türü bir diyagram oluşturur (@thm:pexp-modes): hemen hemen kesin yakınsama ve $L^p$'de yakınsama her biri olasılıkta yakınsamayı, o da dağılımda yakınsamayı verir. Sivri uçlar, daktilo ve ters çevirme örnekleri başka hiçbir okun geçerli olmadığını gösterir. Olasılıkta yakınsama, bir alt dizi boyunca hemen hemen kesin yakınsamayı verir (@prop:pexp-subsequence) ve $\mathbb{E}[\min(|X - Y|, 1)]$ uzaklığından gelir (@prop:pexp-metric-probability).
- $\mathbb{E}[Z] = 1$ olan bir $Z \ge 0$ yoğunluğu, $\mathbb{Q}(A) = \mathbb{E}[Z \mathbf{1}_A]$ ile yeni bir olasılık tanımlar ve $\mathbb{E}_\mathbb{Q}[Y] = \mathbb{E}[YZ]$ olur (@prop:pexp-change-law). Üstel eğme $Z = e^{\theta X}/M(\theta)$, $X$'in ortalamasını $M'(\theta)/M(\theta)$ değerine taşır. Bölüm 8 bunu nadir olaylar için kullanır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{E}[X]$ | beklenen değer, $\int_\Omega X \, d\mathbb{P}$ integrali | @sec:pexp-two-ways |
| $\mathbf{1}_A$ | $A$ olayının gösterge fonksiyonu | @sec:pexp-two-ways |
| $L^p$ | $\mathbb{E}\lvert X \rvert^p < \infty$ olan $X$ rastgele değişkenleri | @sec:pexp-modes |
| $x^+$ | pozitif kısım $\max(x, 0)$ | @sec:pexp-two-ways |
| $\mathbb{Q}$ | $\mathbb{P}$'ye göre bir $Z$ yoğunluğu olan olasılık | @sec:pexp-change-measure |
| $d\mathbb{Q}/d\mathbb{P}$ | $\mathbb{Q}$'nun $\mathbb{P}$'ye göre yoğunluğu | @sec:pexp-change-measure |
| $\mathbb{E}_\mathbb{Q}$ | $\mathbb{Q}$ altında beklenen değer | @sec:pexp-change-measure |
| $M(\theta)$ | moment üreten fonksiyon $\mathbb{E}[e^{\theta X}]$ | @sec:pexp-change-measure |
