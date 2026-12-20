---
title: Özet
source: content/P1-probability/11-central-limit-theorem/summary.md
source_hash: "c1f00cd3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Ortalaması $\mu$ ve varyansı $\sigma^2 \in (0, \infty)$ olan bağımsız ve aynı dağılımlı değişkenler için $Z_n = \frac{S_n - n\mu}{\sigma\sqrt n}$ standartlaştırılmış toplamının ortalaması 0, varyansı 1'dir (@def:standardized-sum).
- Merkezî limit teoremi: $Z_n$, standart normal değişkene dağılımda yakınsar. Yani her $x$ için $\mathbb{P}(Z_n \le x) \to \Phi(x)$ olur ve bu yakınsama $x$'e göre düzgündür (@thm:clt). Tek bir toplanandan gelen dağılımın yalnızca $\mu$ ve $\sigma$ değerleri önemlidir.
- Dağılımda yakınsama, $F_n(x) \to F(x)$ koşulunu yalnızca $F$'nin sürekli olduğu noktalarda ister. Limit sürekliyse yakınsama düzgündür (@prop:clt-polya). $a_n \to a > 0$ ve $b_n \to b$ olmak üzere $a_n Z_n + b_n$ biçimindeki afin değişimler yakınsamayı korur (@prop:clt-affine).
- de Moivre ve Laplace teoremi: binom dağılımı için $|x_k| \le A$ olan $k$ değerlerinde düzgün olarak $\mathbb{P}(S_n = k) \approx \frac{1}{\sqrt{npq}} \varphi(x_k)$ olur. İspat Stirling formülüne dayanır ve açılımın doğrusal terimleri birbirini götürür (@thm:de-moivre-laplace). Bir Galton tahtası bunu gösterir (@alg:galton-board).
- 0 civarında $M_{Z_n}(t) \to M_Z(t)$ ise $Z_n \xrightarrow{d} Z$ olur (@thm:mgf-continuity). $M_Y(s) = 1 + \frac{s^2}{2} + o(s^2)$ ve $(1 + \frac{c_n}{n})^n \to e^c$ eşitlikleriyle bu, moment üreten fonksiyonu olan dağılımlar için teoremi ispatlar (@thm:clt-mgf, @lem:clt-exp-limit). Genel ispat karakteristik fonksiyonları kullanır.
- Lindeberg koşulu, hiçbir toplanan varyansın büyük bir kısmını oluşturmuyorsa, teoremi farklı dağılımlara sahip bağımsız toplananlara genişletir. Cauchy dağılımında olduğu gibi varyans sonsuzsa teorem geçerli olmaz.
- Uygulamada: bir tam sayı değişkeni için $\mathbb{P}(a \le S \le b)$ olasılığına en iyi yaklaşım, $a - \frac12$ ve $b + \frac12$ noktalarında süreklilik düzeltmesi ile yapılır (@prop:normal-approximation-binomial). $\overline{X}_n \pm 1.96 \frac{s_n}{\sqrt n}$ aralığı, asimptotik düzeyi $0.95$ olan bir güven aralığıdır (@def:confidence-interval).
- Berry-Esseen sınırı: $\rho = \mathbb{E}|X_1 - \mu|^3$ olmak üzere $\sup_x |\mathbb{P}(Z_n \le x) - \Phi(x)| \le \frac{0.4748 \rho}{\sigma^3\sqrt n}$ olur (@prop:berry-esseen). $\frac{1}{\sqrt{n}}$ hızı, bir kafes üzerindeki dağılımlar için keskindir. Çarpık dağılımlar, özellikle kuyruklarda, büyük bir $n$ ister.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $Z_n$ | ilk $n$ değişkenin standartlaştırılmış toplamı $\frac{S_n - n\mu}{\sigma\sqrt n}$ | @sec:clt-statement |
