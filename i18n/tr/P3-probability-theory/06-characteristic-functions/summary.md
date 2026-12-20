---
title: Özet
source: content/P3-probability-theory/06-characteristic-functions/summary.md
source_hash: "fe99ce85"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Karakteristik fonksiyon $\varphi_X(t) = \mathbb{E}[e^{itX}]$ her dağılım için vardır (@def:chf-characteristic). $\varphi(0) = 1$ ve $\lvert \varphi \rvert \le 1$ sağlanır, fonksiyon düzgün süreklidir ve $\varphi_{aX + b}(t) = e^{itb} \varphi_X(at)$ eşitliği geçerlidir (@prop:chf-basic). Bağımsız rastgele değişkenlerin toplamında karakteristik fonksiyonlar çarpılır (@prop:chf-sum).
- @prop:chf-table içindeki tablo Bernoulli, binom, Poisson, düzgün, üstel, normal ve Cauchy dağılımlarını verir. Örneklemlerin ampirik karakteristik fonksiyonları bu tabloyla yaklaşık $1/\sqrt{n}$ kadar bir farkla uyuşur (@alg:chf-empirical).
- Ters çevirme formülü (@thm:chf-inversion), $\varphi$'den $\mu((a, b)) + \frac12 \mu(\{a\}) + \frac12 \mu(\{b\})$ değerini geri verir. Bu yüzden karakteristik fonksiyon dağılımı belirler (@thm:chf-uniqueness). İntegrallenebilir bir $\varphi$ sürekli bir yoğunluk verir (@prop:chf-density) ve atomlar $e^{-ita} \varphi(t)$ fonksiyonunun ortalamalarıdır (@prop:chf-atoms).
- Taylor sınırı $\lvert e^{ix} - \sum_{k \le n} (ix)^k/k! \rvert \le \min(\lvert x \rvert^{n+1}/(n + 1)!, 2 \lvert x \rvert^n/n!)$ (@prop:chf-taylor-bound), $\mathbb{E} \lvert X \rvert^n < \infty$ olduğunda $\varphi^{(k)}(0) = i^k \mathbb{E} X^k$ eşitliğini ve hatası kontrol altında olan bir açılımı verir (@thm:chf-moments). Ortalama $0$ ve varyans $\sigma^2$ ise $\varphi(t) = 1 - \sigma^2 t^2/2 + o(t^2)$ olur (@cor:chf-second-order).
- Kuyruk sınırı $\mathbb{P}(\lvert X \rvert > 2/u) \le \frac1u \int_{-u}^{u} (1 - \varphi)$ (@prop:chf-tail-bound), $0$'daki sürekliliği sıkılığa dönüştürür. Lévy süreklilik teoremi (@thm:chf-levy-continuity): her noktada $\varphi_n \to g$ ise ve $g$ fonksiyonu $0$'da sürekli ise $g$ bir karakteristik fonksiyondur ve dağılımlar zayıf yakınsar. $N(0, n)$ dağılımları, $0$'daki sürekliliğin gerekli olduğunu gösterir.
- $0$ yakınında sonlu bir moment üreten fonksiyon, $\varphi$ fonksiyonunu her noktanın yakınında kendi Taylor serisinin toplamı yapar. Bu yüzden moment üreten fonksiyon dağılımı belirler (@prop:chf-mgf-uniqueness) ve moment üreten fonksiyonların yakınsaması dağılımda yakınsama verir (@prop:chf-mgf-continuity). Lognormal dağılımla ikizinin momentleri aynı, dağılımları farklıdır.
- Merkezî limit teoremi, sonlu ve pozitif varyanslı her dağılım için geçerlidir (@thm:chf-clt). Bu, @lem:chf-power-gap ile ikinci mertebeden açılımdan çıkar. $np_n \to \lambda$ olan binom dağılımları Poisson dağılımına yakınsar (@prop:chf-poisson-limit).
- Rastgele vektörlerde $\varphi_X(t) = \mathbb{E} e^{i \langle t, X \rangle}$ dağılımı belirler ve bağımsızlığı yakalar (@prop:chf-vector-uniqueness). Cramér-Wold yöntemi (@thm:chf-cramer-wold): vektörler ancak ve ancak bütün izdüşümleri dağılımda yakınsıyorsa dağılımda yakınsar. Karakteristik fonksiyonlar, $\varphi(0) = 1$ olan sürekli pozitif tanımlı fonksiyonlardır (@prop:chf-bochner). Üçgenlerin karışımları da karakteristik fonksiyondur (@prop:chf-polya) ve bu, $e^{-\lvert t \rvert}$ fonksiyonunu kapsar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\varphi_X$, $\varphi_\mu$ | $X$'in ya da $\mu$ dağılımının karakteristik fonksiyonu | @sec:chf-definition |
| $\overline{z}$ | $z$'nin karmaşık eşleniği | @sec:chf-why |
| $\operatorname{sgn}(\theta)$ | $\theta$'nın işareti: $1$, $0$ ya da $-1$ | @sec:chf-inversion |
| $S(T)$ | sinüs integrali $\int_0^T \frac{\sin x}{x} \, dx$ | @sec:chf-inversion |
| $R_n(x)$ | $e^{ix} - \sum_{k \le n} (ix)^k / k!$ hatası | @sec:chf-moments |
| $(x)_+$ | $\max(x, 0)$ | @sec:chf-vectors |
| $\langle t, X \rangle$ | $t_1 X_1 + \cdots + t_d X_d$ izdüşümü | @sec:chf-vectors |
