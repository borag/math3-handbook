---
title: "Özet"
source: content/C5-data-analysis/10-random-projections/summary.md
source_hash: "c3653767"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Gauss türünde bir rastgele izdüşüm, $k \times d$ boyutlu $G$ matrisinin elemanları bağımsız standart normal olmak üzere, $f(x) = Gx/\sqrt{k}$ dönüşümüdür (@def:jll-random-projection, @alg:jll-gaussian). Her uzunluk karesini ortalamada korur.
- Bir rastgele değişken, moment üreten fonksiyonu en çok $e^{\sigma^2 t^2/2}$ ise, $\sigma^2$ varyans vekiliyle alt Gauss'tur (@def:jll-subgaussian). Beklenen değeri 0 olan normal değişkenler ve sınırlı değişkenler alt Gauss'tur (@prop:jll-gaussian-bounded). Kuyruklar $2e^{-s^2/(2\sigma^2)}$ gibi düşer (@prop:jll-subgaussian-tail) ve bağımsız terimlerin vekilleri toplanır (@thm:jll-subgaussian-sum). Hoeffding eşitsizliği bundan çıkar.
- Sabit bir $x$ için $\lVert Gx \rVert^2 / \lVert x \rVert^2$'nin dağılımı $\chi^2(k)$'dir ve $P(\lvert Q/k - 1 \rvert \ge \varepsilon) \le 2 e^{-k(\varepsilon^2/2 - \varepsilon^3/3)/2}$'dir (@thm:jll-chi-squared). İşaret matrisleri ve seyrek işaret matrisleri aynı sınırı sağlar (@prop:jll-signs, @alg:jll-signs).
- Johnson-Lindenstrauss lemması: $k \ge 4 \ln n / (\varepsilon^2/2 - \varepsilon^3/3)$ satır, her boyutta, en az $1/n$ olasılıkla $n$ noktanın bütün uzaklık karelerini $1 \pm \varepsilon$ içinde korur (@thm:jll-lemma). Genel olarak hiçbir dönüşüm $c \, \varepsilon^{-2} \ln n$'den iyisini yapamaz (@prop:jll-lower-bound).
- $S^{d-1}$ küresinin en çok $(1 + 2/\rho)^d$ noktalı bir $\rho$-ağı vardır (@thm:jll-net). Bu, @lem:jll-net-norm ile birlikte, $(d + \ln(1/\delta))/\varepsilon^2$ mertebesinde $m$ tane Gauss satırının boyutu $d$ olan bütün bir alt uzayı gömdüğünü gösterir (@def:jll-subspace-embedding, @thm:jll-subspace).
- Taslakla ve çöz yöntemi $\min \lVert Xb - y \rVert$ yerine $\min \lVert S(Xb - y) \rVert$'yi koyar. $S$, $[X \ y]$'nin sütun uzayını gömüyorsa artığın karesi en küçüğün en çok $(1 + \varepsilon)/(1 - \varepsilon)$ katıdır (@def:jll-sketch, @thm:jll-sketch, @alg:jll-sketch-ls). Taslak bir ön koşullandırıcı da verir.
- Rastgele tekil değer ayrışımının görüntü kümesi bulucusu $A$'nın satırlarını rastgele izdüşürür. İzdüşürülmüş uzaydaki en yakın komşular, $(1 + \varepsilon)/(1 - \varepsilon)$ çarpanı farkıyla en yakındır ve @alg:jll-knn-recall, izdüşümün en yakın komşulardan kaçını koruduğunu ölçer.

## Semboller

| Sembol | Anlamı | Kısım |
| --- | --- | --- |
| $G$ | bir rastgele izdüşümün $k \times d$ boyutlu standart normal matrisi | @sec:jll-opening |
| $\varepsilon$ | bozulma: uzunluk kareleri $1 \pm \varepsilon$ çarpanları içinde kalır | @sec:jll-opening |
| $\operatorname{subG}(\sigma^2)$ | varyans vekili $\sigma^2$ olan alt Gauss rastgele değişkenler | @sec:jll-subgaussian |
| $\chi^2(k)$ | $k$ serbestlik dereceli ki-kare dağılımı | @sec:jll-norm |
| $S$ | bir taslak matrisi; rastgele, $m$ satırlı ve $n$ sütunlu | @sec:jll-subspace |
