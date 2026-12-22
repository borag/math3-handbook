---
title: "Özet"
source: content/G6-riemann-surfaces/08-algebraic-curves/summary.md
source_hash: "b81c4a9b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kompakt bir $X$ Riemann yüzeyi üzerindeki meromorf fonksiyonlar bir $\mathcal{M}(X)$ cismi oluşturur. $f$'nin derecesi $n \geq 1$ ise $\mathcal{M}(X)$, $\mathbb{C}(f)$'nin derecesi $n$ olan bir genişlemesidir ve indirgenemez bir $P$ polinomu için $\mathbb{C}(x)[y]/(P)$'dir (@def:acrv-function-field, @lem:acrv-symmetric, @lem:acrv-values, @thm:acrv-finite-extension, @thm:acrv-primitive). Tek bir ortak kutbu olan iki fonksiyon için denklemi doğrusal cebir bulur (@alg:acrv-relation).
- Bir $D$ böleni ancak ve ancak bütün $p, q$ için $l(D - p - q) = l(D) - 2$ ise çok boldur. Bu, $\deg D \geq 2g + 1$ ise geçerlidir, dolayısıyla $X$'in $\mathbb{P}^{g + 1}$'e bir gömmesi vardır (@def:acrv-very-ample, @prop:acrv-separate, @thm:acrv-very-ample).
- $\mathbb{P}^n$'ye bir gömmenin görüntüsü pürüzsüz bir projektif cebirsel eğridir. Demek ki her kompakt Riemann yüzeyi cebirseldir ve meromorf fonksiyonları koordinatların rasyonel fonksiyonlarıdır (@def:acrv-projective-curve, @lem:acrv-projection, @thm:acrv-algebraic, @cor:acrv-rational-functions).
- Sabit olmayan $X \to Y$ holomorf dönüşümleri, $\mathbb{C}$ üzerindeki $\mathcal{M}(Y) \to \mathcal{M}(X)$ homomorfizmalarına karşılık gelir. İki yüzey ancak ve ancak fonksiyon cisimleri $\mathbb{C}$ üzerinde izomorfsa biholomorftur (@prop:acrv-field-maps, @thm:acrv-equivalence). Derecesi $2$ olan bir fonksiyonu olan bir yüzeyin, $h$'nin kökleri birbirinden farklı olmak üzere, bir $y^2 = h(x)$ denklemi vardır (@prop:acrv-hyperelliptic-equation).
- $g \geq 2$ için kanonik dönüşüm ancak ve ancak $X$ hipereliptik değilse bir gömmedir. Hipereliptik durumda, derecesi $2$ olan fonksiyon ve ardından bir rasyonel normal eğridir. Cinsi $3$ olan ve hipereliptik olmayan yüzeyler pürüzsüz düzlem kuartikleridir (@def:acrv-canonical-map, @thm:acrv-canonical, @prop:acrv-hyperelliptic-canonical, @prop:acrv-genus-three).
- Derecesi $d$ olan pürüzsüz bir düzlem eğrisi üzerinde $(d - 3) H$ böleni kanoniktir ve cins $(d - 1)(d - 2)/2$'dir. Cins hiçbir zaman $2$ değildir (@prop:acrv-plane-genus, @prop:acrv-not-plane). Bir düğüm cinsi $1$ düşürür. $y^2 = x^5 - 1$'in kapanışının, $\delta = 4$ olan tek bir tekil noktası vardır (@def:acrv-delta, @prop:acrv-nodes, @prop:acrv-hyperelliptic-closure, @alg:acrv-genus).
- Cinsi $1$ olan yüzeyler pürüzsüz düzlem kübikleridir. Başlangıç noktası bir bükümse, üç noktanın toplamı ancak ve ancak bunlar bir doğrunun kübikle karşılaştığı noktalarsa $0$'dır (@prop:acrv-cubic, @prop:acrv-group-law).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathcal{M}(X)$ | $X$ üzerindeki meromorf fonksiyonların cismi | @sec:acrv-function-field |
| $\varphi_D$ | $L(D)$'nin bir tabanıyla verilen, bir projektif uzaya giden dönüşüm | @sec:acrv-embedding |
| $F^*$ | fonksiyon cisimlerinin $h \mapsto h \circ F$ homomorfizması | @sec:acrv-equivalence |
| $\varphi_K$ | $\Omega(X)$'in bir tabanıyla verilen kanonik dönüşüm | @sec:acrv-canonical |
| $\delta_q$ | bir düzlem eğrisinin $q$'da ne kadar tekil olduğunu ölçen sayı | @sec:acrv-canonical |
