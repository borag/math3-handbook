---
title: İleriye bakış
source: content/P1-probability/09-generating-functions-and-transforms/06-gf-forward.md
source_hash: "55ca40eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Mgf, bir dağılımın kuyruklarını da sınırlar. $t > 0$ olsun. $\{X \ge a\}$ olayı $\{e^{tX} \ge e^{ta}\}$ olayıdır ve @thm:markov-inequality pozitif $e^{tX}$ değişkenine uygulanınca şunu verir:
$$ \mathbb{P}(X \ge a) \le e^{-ta} M_X(t) , \qquad t > 0 . $$
Sınır her $t > 0$ için geçerlidir, bu yüzden onu en küçük yapan $t$'yi seçebiliriz. Bu, Chernoff sınırıdır ve Bölüm 10 onu inceler.

::: example ex:gf-chernoff (Örnek: bir binom dağılımının kuyruğu)
$X \sim \operatorname{Bin}(100, \frac12)$ olsun. Bu, hilesiz bir madenî paranın 100 atışındaki tura sayısıdır. $a = 75$ alın. Burada $M_X(t) = \big( \frac{1 + e^t}{2} \big)^{100}$ olur. $\log\big( e^{-75 t} M_X(t) \big)$ ifadesinin türevi $e^t = 3$ olduğunda sıfırdır ve bu $t$, $2^{100} / 3^{75} \approx 2.08 \times 10^{-6}$ sınırını verir. Karşılaştırma için, @thm:chebyshev-inequality $\mathbb{P}(|X - 50| \ge 25) \le 25 / 25^2 = 0.04$ verir ve $\mathbb{P}(X \ge 75)$ değerinin kesin değeri yaklaşık $2.82 \times 10^{-7}$'dir.
:::

Chebyshev sınırı yalnızca varyansı kullanır ve $1/a^2$ gibi azalır. Chernoff sınırı mgf aracılığıyla bütün momentleri kullanır ve binom dağılımı için $a$'ya göre üstel biçimde azalır.

Mgf'nin bir kusuru vardır: Cauchy dağılımında olduğu gibi sonsuz olabilir. P3'ün Bölüm 6'sı, gerçek $t$ sayısının yerine sanal $it$ sayısını koyar ve karakteristik fonksiyon olan $\mathbb{E}[e^{itX}]$ ifadesini inceler. $|e^{itx}| = 1$ olduğu için bu ifade her dağılım için sonludur, dağılımı belirler ve bağımsız değişkenlerin toplamlarını çarpımlara dönüştürür. Bölüm 11, merkezî limit teoremini 0 civarında mgf'si olan dağılımlar için ispatlamakta mgf'leri kullanır. P3 ise bunu varyansı sonlu bütün dağılımlar için ispatlamakta karakteristik fonksiyonları kullanır.

::: check chk:gf-forward
1. $X \sim \operatorname{Poisson}(1)$ olsun. $t = \log 4$ ile sınırı kullanarak $\mathbb{P}(X \ge 4) \le e^3 / 256 \approx 0.078$ olduğunu gösterin.
2. Chernoff sınırı Cauchy dağılımı için neden kullanılamaz?
:::
