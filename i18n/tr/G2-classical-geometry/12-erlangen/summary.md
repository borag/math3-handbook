---
title: Özet
source: content/G2-classical-geometry/12-erlangen/summary.md
source_hash: "7e8c3e6a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir Klein geometrisi geçişli bir grupla donatılmış bir kümedir ve teoremleri grubun değişmezlerinden söz eder (@def:erl-klein-geometry, @def:erl-invariant). Grup ne kadar büyükse değişmezler o kadar azdır.
- Öklid, benzerlik, afin ve projektif gruplar bir zincir oluşturur ve daha büyük bir grubun bir teoremi daha küçük her grup için de geçerlidir (@thm:erl-hierarchy). Değişmez bir özelliğin ispatı her yörüngenin bir şekliyle başlayabilir (@prop:erl-transfer).
- Bir homojen uzay, bir sabitleyenin yan kümelerinin kümesidir (@thm:erl-homogeneous). Üç metrik düzlem $\mathrm{E}(2) / \mathrm{O}(2)$, $\mathrm{O}(3) / \mathrm{O}(2)$ ve $\mathrm{O}^+(2,1) / \mathrm{O}(2)$'dir (@ex:erl-three-quotients) ve her birinde uzaklık, ikililerin bir tam değişmezidir (@prop:erl-invariants-pairs).
- Klein modelinde hiperbolik düzlem bir koniğin içidir, hareketleri koniği koruyan projektif dönüşümlerdir ve $d_K = \tfrac12 |\log (A, B; P, Q)|$ olur (@thm:erl-klein-distance, @thm:erl-klein-isometric). Gerçek noktası olmayan bir konik eliptik uzaklığı verir (@prop:erl-elliptic-cayley-klein) ve Öklid uzaklığı bir limittir (@prop:erl-euclidean-limit).
- Bir formun $r_v(x) = x - 2 B(x, v) / B(v, v) \, v$ yansıması, $v = x - y$ olduğunda $x$'i $y$'ye götürür (@def:erl-form-reflection, @lem:erl-reflection-moves-vector). Tek bir ispat, $S^2$, $\mathrm{E}^2$ ve $\mathbf{H}^2$'nin her izometrisini en çok üç yansımanın çarpımı olarak yazar (@thm:erl-three-reflections).
- $\mathbb{R}^n$ üzerinde dejenere olmayan bir form için $\mathrm{O}(B)$'nin her elemanı en çok $n$ yansımanın çarpımıdır ve $-I$, $n$ yansıma gerektirir (@thm:erl-cartan-dieudonne). @alg:erl-three-reflections, üç düzlemin her birinin bir izometrisini tek bir formülle ayrıştırır.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $(X, G)$ | bir Klein geometrisi | @sec:erl-program |
| $G / H$ | $H$'nin $G$ içindeki sol yan kümelerinin kümesi | @sec:erl-homogeneous |
| $\kappa$ | $\mathbf{H}^2$'den Klein modeline merkezî izdüşüm | @sec:erl-cayley-klein |
| $d_K$ | Cayley-Klein uzaklığı | @sec:erl-cayley-klein |
| $\mathrm{O}(B)$ | dejenere olmayan simetrik bir çift doğrusal $B$ formunu koruyan doğrusal dönüşümlerin grubu | @sec:erl-three-reflections |
| $r_v$ | simetrik bir çift doğrusal $B$ formunun, anizotrop bir $v$ vektörüne göre yansıması | @sec:erl-three-reflections |
