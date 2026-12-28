---
title: İzdüşümle varlık
source: content/P3-probability-theory/09-conditional-expectations/02-cexp-projection.md
source_hash: "50f2817a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N6, $\mathbb{E}[X \mid \mathcal{G}]$ değerini Radon ve Nikodym teoreminden elde etti. İkinci momenti sonlu olan bir değişken için daha kısa bir yol vardır ve bu yol “en iyi tahmin” adını da açıklar: $X$'i, bilginin belirlediği değişkenlerin üzerine izdüşürün. Sonra monoton limitler her integrallenebilir $X$'e ulaşır.

## Bilinen değişkenlerin uzayı

$L^2 = L^2(\Omega, \mathcal{F}, \mathbb{P})$ olsun ve iç çarpım $\langle X, Z \rangle = \mathbb{E}[XZ]$ olsun. Riesz ve Fischer teoremi gereğince (N6, @thm:lsp-riesz-fischer) bu bir Hilbert uzayıdır. $L^2(\mathcal{G})$, $L^2$ içinde $\mathcal{G}$-ölçülebilir bir değişken içeren sınıfların kümesi olsun. Bu bir alt uzaydır ve kapalıdır. $Z_n \in L^2(\mathcal{G})$ değişkenleri $\mathcal{G}$-ölçülebilir olsun ve $L^2$'de $Z$'ye yakınsasın. O zaman $Z_n \to Z$ olasılıkta yakınsar ve bir alt dizi hemen hemen kesin yakınsar (@prop:pexp-subsequence). Sonsuz olduğu yerde $0$ alınan $Z' = \limsup_k Z_{n_k}$ değişkeni $\mathcal{G}$-ölçülebilirdir ve hemen hemen kesin olarak $Z$'ye eşittir. Yani $Z$'nin sınıfı $L^2(\mathcal{G})$ içindedir.

Açılıştaki örnekte $L^2(\mathcal{G}_k)$, $2^k$ dyadik aralık üzerindeki basamak fonksiyonlarının uzayıdır ve boyutu $2^k$'dir. Her aralıktaki ortalama, bu uzay üzerine ortogonal izdüşümdür. P1, $\sigma(Z)$ için aynı resmi @fig:ce-projection içinde çizmişti.

::: theorem thm:cexp-l2-projection (İzdüşüm olarak koşullu beklenen değer)
$X \in L^2$ olsun ve $Y$, $X$'in $L^2(\mathcal{G})$ üzerine ortogonal izdüşümü olsun. O zaman $Y$, $\mathbb{E}[X \mid \mathcal{G}]$'nin bir sürümüdür.
:::

::: proof
İzdüşüm teoremi gereğince (N6, @thm:lsp-projection, 3. madde) $Y \in L^2(\mathcal{G})$ olur, bu yüzden $Y$'yi $\mathcal{G}$-ölçülebilir alabiliriz ve $X - Y$, $L^2(\mathcal{G})$'ye ortogonaldir. $G \in \mathcal{G}$ için $\mathbf{1}_G$ göstergesi $L^2(\mathcal{G})$ içindedir, dolayısıyla $\mathbb{E}[(X - Y) \mathbf{1}_G] = 0$ olur. Bu, @eq:cexp-defining eşitliğidir. Son olarak $\mathbb{E}\lvert Y \rvert \le (\mathbb{E}[Y^2])^{1/2}$ olduğundan $Y \in L^2 \subseteq L^1$ olur.
:::

İzdüşüm teoremi ayrıca $Y$'nin, $L^2(\mathcal{G})$ içinde $X$'e en yakın nokta olduğunu söyler. Tahmin diliyle:

::: proposition prop:cexp-best-predictor (Ortalama kareye göre en iyi tahmin)
$X \in L^2$ olsun. $\mathbb{E}[Z^2] < \infty$ olan her $\mathcal{G}$-ölçülebilir $Z$ için
$$ \mathbb{E}\big[(X - Z)^2\big] = \mathbb{E}\big[(X - \mathbb{E}[X \mid \mathcal{G}])^2\big] + \mathbb{E}\big[(\mathbb{E}[X \mid \mathcal{G}] - Z)^2\big] . $$
Yani bu tür $Z$ değişkenleri arasında en küçük ortalama kare hatasına $\mathbb{E}[X \mid \mathcal{G}]$ sahiptir ve sıfır ölçülü bir küme farkıyla tek olan da odur.
:::

::: proof
$Y = \mathbb{E}[X \mid \mathcal{G}]$ olsun. O zaman $X - Y$, $Y - Z \in L^2(\mathcal{G})$ değişkenine ortogonaldir ve formül, $X - Z = (X - Y) + (Y - Z)$ için Pisagor eşitliğidir. Son terim yalnızca $Z = Y$ hemen hemen kesin olarak geçerliyse $0$ olur.
:::

$\mathcal{G} = \sigma(W)$ için bu, P1'deki @thm:best-predictor teoremidir. Açılıştaki tablo, $\mathcal{G}_k$ σ-cebirleri için en küçük hataları verir. $\mathcal{G}_k$ büyüdükçe $L^2(\mathcal{G}_k)$ büyür, dolayısıyla hata yalnızca azalabilir.

## İntegrallenebilir değişkenler

::: theorem thm:cexp-existence-l1 (İntegrallenebilir değişkenler için varlık)
$X$ integrallenebilir olsun. O zaman $\mathbb{E}[X \mid \mathcal{G}]$ vardır. $X \ge 0$ ise hemen hemen kesin olarak $\mathbb{E}[X \mid \mathcal{G}] \ge 0$ olur.
:::

::: proof
Önce $X \ge 0$ olan $X \in L^2$ alalım ve $Y$ izdüşüm olsun. $G = \{Y < 0\}$ kümesi $\mathcal{G}$ içindedir ve $\mathbb{E}[Y \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] \ge 0$ olur. $G$ üzerinde negatif olan bir değişkenin $G$ üzerindeki integrali, $\mathbb{P}(G) = 0$ olmadıkça negatiftir. Yani hemen hemen kesin olarak $Y \ge 0$ olur. Farklara uygulandığında izdüşüm sıralamayı korur: $L^2$ içinde $X \le X'$ ise hemen hemen kesin olarak $Y \le Y'$ olur.

Şimdi $X \ge 0$ integrallenebilir olsun. $X_n = \min(X, n)$ değişkenleri sınırlıdır, bu yüzden $L^2$ içindedir ve $X$'e doğru artar. $Y_n$ onların izdüşümleri olsun. İlk adım gereğince sıfır ölçülü bir $N$ kümesinin dışında $0 \le Y_1 \le Y_2 \le \cdots$ olur. $N$ dışında $Y = \lim_n Y_n$, $N$ üzerinde $Y = 0$ alalım. $N \in \mathcal{G}$ olduğundan $Y$ değişkeni $\mathcal{G}$-ölçülebilirdir. $G \in \mathcal{G}$ için monoton yakınsaklık teoremi (N6, @thm:mct-monotone) iki kez kullanılınca şu elde edilir:
$$ \mathbb{E}[Y \mathbf{1}_G] = \lim_n \mathbb{E}[Y_n \mathbf{1}_G] = \lim_n \mathbb{E}[X_n \mathbf{1}_G] = \mathbb{E}[X \mathbf{1}_G] . $$
$G = \Omega$ için bu, $\mathbb{E}[Y] = \mathbb{E}[X] < \infty$ olduğunu gösterir. Yani $Y$ integrallenebilirdir ve $\mathbb{E}[X \mid \mathcal{G}]$'nin bir sürümüdür.

Genel bir integrallenebilir $X$ için $X = X^+ - X^-$ yazalım ve $Y = \mathbb{E}[X^+ \mid \mathcal{G}] - \mathbb{E}[X^- \mid \mathcal{G}]$ alalım. Her iki terim de @eq:cexp-defining eşitliğini sağlar, dolayısıyla fark da sağlar.
:::

Bu ispat yalnızca izdüşüm teoremini ve monoton limitleri kullanır. Olasılıklar için N6'daki @thm:radn-conditional-exists teoreminin ve P1'deki @thm:conditional-expectation-exists teoreminin ikinci bir ispatıdır. John von Neumann argümanı ters yönde yürüttü ve Radon ve Nikodym teoremini $L^2$ içindeki bir izdüşümden elde etti.

::: check chk:cexp-projection
1. $\mathcal{G}$, $0 < \mathbb{P}(A) < 1$ olan tek bir $A$ olayı tarafından üretilsin. $L^2(\mathcal{G})$ için bir ortonormal taban bulun ve $X$'in izdüşümünü bu tabanda yazın.
2. @prop:cexp-best-predictor önermesini kullanarak $X \in L^2$ için $\mathbb{E}\big[\mathbb{E}[X \mid \mathcal{G}]^2\big] \le \mathbb{E}[X^2]$ olduğunu gösterin.
3. @thm:cexp-existence-l1 teoreminin ispatında sıfır ölçülü $N$ kümesi neden $\mathcal{G}$ içindedir?
:::
