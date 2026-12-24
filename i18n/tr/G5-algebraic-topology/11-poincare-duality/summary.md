---
title: "Özet"
source: content/G5-algebraic-topology/11-poincare-duality/summary.md
source_hash: "6b5ecb8e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Üçgenlenmiş bir yüzeyin dual hücreleri, zincir kompleksi birincinin dereceleri ters çevrilmiş kozincir kompleksi olan ikinci bir hücre yapısı oluşturur. $\mathbb{Z}$ üzerinde bu, uyumlu yönlendirilmiş üçgenler gerektirir (@def:pdual-dual-cells, @prop:pdual-dual-surface, @eq:pdual-dual-matrices, @alg:pdual-dual-complex).
- Bir yerel yönlendirme $H_n(M \mid x) \cong \mathbb{Z}$'nin bir üretecidir, bir yönlendirme ise bunların yerel olarak tutarlı bir seçimidir. Yerel yönlendirmeler iki yapraklı bir $\hat{M}$ örtüsü oluşturur ve bağlantılı bir $M$, $\hat{M}$ bağlantılı değilken yönlendirilebilirdir. Her manifoldun tek bir $\mathbb{Z}/2$-yönlendirmesi vardır (@def:pdual-local-orientation, @def:pdual-orientation, @def:pdual-r-orientation, @prop:pdual-orientation-cover, @prop:pdual-z2-orientable).
- Kapalı ve bağlantılı bir $n$-manifold için, yönlendirilebilir ise $H_n(M) \cong \mathbb{Z}$, değilse $H_n(M) = 0$'dır ve $k > n$ için $H_k(M) = 0$'dır. Bir yönlendirme, her noktadaki kısıtlaması yerel yönlendirme olan $[M]$ temel sınıfını verir (@lem:pdual-compact, @thm:pdual-top-homology, @def:pdual-fundamental-class, @thm:pdual-fundamental-class, @alg:pdual-orient).
- $\varphi \frown \sigma = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \sigma \vert [v_p, \ldots, v_n]$ kap çarpımı bir Leibniz kuralını sağlar, doğaldır ve $\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$ verir (@def:pdual-cap, @eq:pdual-cap-boundary, @prop:pdual-cap-cup).
- Kompakt destekli kohomoloji, $H^k(M \mid K)$'nin $K$ kompakt kümeleri üzerinden direkt limitidir. $R$-yönlendirilmiş bir $n$-manifold için $D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$ bir izomorfizmadır. İspat, dışbükey kümelerden bütün manifoldlara Mayer-Vietoris ve direkt limitlerle gider (@def:pdual-direct-limit, @def:pdual-compact-supports, @def:pdual-duality-map, @lem:pdual-mv, @thm:pdual-duality).
- Kapalı ve $R$-yönlendirilmiş bir manifold için $a \mapsto a \frown [M]$ bir $H^k(M; R) \to H_{n-k}(M; R)$ izomorfizmasıdır ve $\mathbb{Z}/2$ ile bu, her kapalı manifold için geçerlidir (@thm:pdual-closed).
- Kup çarpımı eşleşmesi bir cisim üzerinde dejenere değildir, $\mathbb{Z}$ üzerinde ise burulma farkıyla unimodülerdir. Demek ki $b_k = b_{n-k}$'dir, $H_k$ ve $H_{n-k-1}$'in burulmaları aynıdır ve boyutu tek sayı olan kapalı manifoldlar için $\chi = 0$'dır (@thm:pdual-pairing, @cor:pdual-betti-symmetry, @prop:pdual-odd-euler).
- Kapalı ve yönlendirilmiş bir $2m$-manifoldun kesişim formu unimodülerdir, çift $m$ için simetrik, tek sayı olan $m$ için alternedir. Dualite, $\mathbb{C}P^n$'nin ve $\mathbb{Z}/2$ ile $\mathbb{R}P^n$'nin halkalarını verir ve $S^2 \vee S^4$'ün hiçbir kapalı manifoldun homotopi tipine sahip olmadığını gösterir (@def:pdual-intersection-form, @alg:pdual-pairing, @prop:pdual-cpn, @prop:pdual-wedge).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $[M]$ | kapalı ve yönlendirilmiş bir $M$ manifoldunun temel sınıfı | @sec:pdual-fundamental-class |
| $\varphi \frown \sigma$, $a \frown x$ | bir kozincir ile bir zincirin ya da bir kohomoloji sınıfı ile bir homoloji sınıfının kap çarpımı | @sec:pdual-cap |
| $\varinjlim$ | değişmeli grupların bir yönlendirilmiş sisteminin direkt limiti | @sec:pdual-duality |
| $H^k_c(M; R)$ | bir $M$ manifoldunun kompakt destekli kohomolojisi $H^k_c(M; R)$ | @sec:pdual-duality |
| $D_M$ | yönlendirilmiş bir $M$ manifoldunun $H^k_c(M; R)$'den $H_{n-k}(M; R)$'ye Poincaré dualite dönüşümü | @sec:pdual-duality |
| $Q_M$ | boyutu çift sayı olan, kapalı ve yönlendirilmiş bir $M$ manifoldunun kesişim formu | @sec:pdual-consequences |
