---
title: Özet
source: content/F9-forcing/04-forcing-posets/summary.md
source_hash: "cb9c6207"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Bir zorlama kısmi sıralı kümesinde $p \le q$, $p$'nin daha güçlü olduğunu söyler. İki koşulun ortak bir genişlemesi varsa bu koşullar bağdaşır; bir antizincir ise ikişer ikişer bağdaşmayan koşullardan oluşur (@def:fpos-poset).
- Her koşulun bir kümede bir genişlemesi varsa bu küme yoğundur; her koşul kümenin elemanlarından biriyle bağdaşıyorsa küme ön yoğundur (@def:fpos-dense). Her yoğun küme bir maksimal antizincir içerir (@lem:fpos-maximal-antichain).
- Yoğun kümelerden oluşan sayılabilir bir listenin her kümesiyle kesişen bir filtre vardır (@lem:fpos-rasiowa-sikorski). Bu yüzden sayılabilir geçişken bir $M$ modelinin jenerik filtreleri vardır ve kısmi sıralı küme atomsuzsa bu filtreler $M$'nin içinde değildir (@prop:fpos-not-in-model).
- $\operatorname{Fn}(I, J)$ üzerindeki bir jenerik filtre, $I$'dan $J$'ye bir fonksiyondan hesaplanabilir ve bu fonksiyonu geri verir (@prop:fpos-generic-function). Bu fonksiyon yeni bir gerçek sayı, $\omega$'dan $\lambda$'ya örten bir dönüşüm ya da farklı gerçek sayıların bir listesi olabilir.
- Jenerik olmak için $M$'nin açık yoğun kümeleriyle ya da maksimal antizincirleriyle kesişmek yeterlidir (@prop:fpos-equivalent). Bir jenerik filtre, $M$'de olan ve filtrenin bir elemanının altında yoğun olan her kümeyle kesişir (@prop:fpos-dense-below).
- $\operatorname{Fn}(\omega, 2)$'nin yoğun kümeleri $2^\omega$'nın yoğun açık kümelerine karşılık gelir (@thm:fpos-baire) ve iki sayılabilir yoğun sıralamanın izomorfizması bir filtreden gelir (@thm:fpos-back-and-forth).
- Her kısmi sıralı kümenin, bir tam Boole cebirinin sıfırdan farklı elemanlarına bir yoğun gömmesi vardır ve bu cebir biriciktir (@thm:fpos-completion).
- Bir yoğun gömme, jenerik filtreleri her iki yönde taşır (@lem:fpos-dense-embedding). Bütün sayılabilir atomsuz kısmi sıralı kümeler aynı işi görür (@thm:fpos-countable-atomless).
- $\operatorname{Fn}(I, J, \kappa)$ zayıf homojendir (@prop:fpos-cohen-homogeneous). Bu yüzden özel koşullar, hiçbir koşuldan söz etmeyen önermeler için önem taşımaz.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathbb{P}$ | sıralaması $\le$ ve en büyük elemanı $\mathbb{1}$ olan bir zorlama kısmi sıralı kümesi | @sec:fpos-posets |
| $p \perp q$ | $p$ ve $q$ bağdaşmaz | @sec:fpos-posets |
| $\operatorname{Fn}(I, J, \kappa)$ | $\kappa$'dan az elemanı olan, $I$'nın bir parçasından $J$'ye fonksiyonlar; $\operatorname{Fn}(I, J)$ sonlu olanlardan oluşur | @sec:fpos-posets |
| $\mathord{\downarrow} D$ | $D$'nin en az bir elemanının altındaki koşullar | @sec:fpos-posets |
| $N_p$ | $x \in 2^\omega$ olan ve $p \subseteq x$ koşulunu sağlayan $x$'lerin kümesi | @sec:fpos-baire |
| $B^+$ | $B$ Boole cebirinin sıfırdan farklı elemanları | @sec:fpos-completion |
| $\neg U$ | $U$ ile ortak noktası olmayan en büyük açık küme | @sec:fpos-completion |
| $\operatorname{RO}(X)$ | $X$'in düzenli açık kümelerinin cebiri | @sec:fpos-completion |
