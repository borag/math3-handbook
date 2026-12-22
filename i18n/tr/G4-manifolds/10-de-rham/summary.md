---
title: Özet
source: content/G4-manifolds/10-de-rham/summary.md
source_hash: "be32906f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- De Rham grubu $H^k(M)$, kapalı $k$-formların tam olanlara göre bölüm uzayıdır (@def:drc-de-rham-group). $H^0(M)$, yerel olarak sabit fonksiyonların uzayıdır (@prop:drc-h0) ve $\int_{S^1}$ aracılığıyla $H^1(S^1) \cong \mathbb{R}$ olur (@prop:drc-circle). Pürüzsüz bir dönüşüm, ters yönde doğrusal bir $F^*$ dönüşümü verir (@def:drc-induced-map).
- $K$ homotopi operatörü, $M \times \mathbb{R}$ üzerindeki $\omega$ için $d K\omega + K d\omega = i_1^*\omega - i_0^*\omega$ bağıntısını verir (@lem:drc-homotopy-formula). Bu yüzden homotop dönüşümler kohomolojide aynı dönüşümü indükler (@thm:drc-homotopy-invariance) ve yıldız biçimli bir açık kümenin grupları bir noktanınkilerle aynıdır (@thm:drc-poincare-lemma).
- $M = U \cup V$ biçiminde bir açık örtü, @eq:drc-connecting bağlantı dönüşümüyle birlikte uzun tam Mayer-Vietoris dizisini verir (@thm:drc-mayer-vietoris).
- $H^k(S^n)$, $k = 0, n$ için $\mathbb{R}$, diğer durumlarda $0$'dır (@thm:drc-spheres). Simidin Betti sayıları $1, 2, 1$'dir ve $H^1(T^2)$ periyotlarla verilir (@prop:drc-torus). Betti sayıları Euler karakteristiğini tanımlar (@def:drc-betti-number).
- $\mathbb{R}P^n$'nin grupları $S^n$'nin değişmez sınıflarıdır: $n$ çift sayı ise bir noktanın grupları, $n$ tek sayı ise bunlara ek olarak $n$ derecesinde bir $\mathbb{R}$ (@prop:drc-projective). Kompakt bağlantılı bir manifoldda, $M$ yönlendirilmişse integral aracılığıyla $H^n(M) \cong \mathbb{R}$ olur, yönlendirilebilir değilse $H^n(M) = 0$ olur (@thm:drc-top-cohomology).
- Aynı boyutlu kompakt, bağlantılı, yönlendirilmiş manifoldlar arasındaki bir dönüşümün derecesi bir tam sayıdır; bu sayı, bir regüler değerin ters görüntülerinin işaretli sayısıdır (@def:drc-degree, @prop:drc-degree-count). $S^n$'nin antipodal dönüşümünün derecesi $(-1)^{n+1}$'dir (@prop:drc-antipodal), bu yüzden boyutu çift sayı olan kürelerde sıfırı olmayan bir vektör alanı yoktur (@prop:drc-hairy-ball). Pozitif dereceli her karmaşık polinomun bir kökü vardır (@prop:drc-fundamental-algebra).
- De Rham teoremi: zincirler üzerinden integral almak, $H^k(M)$'den gerçek tekil homolojinin dualine bir izomorfizmadır (@thm:drc-de-rham). Kompakt yönlendirilmiş bir manifoldda Poincaré dualitesi $b_k = b_{n-k}$ eşitliğini verir (@prop:drc-poincare-duality).
- De Rham kohomolojisinden gelen Euler karakteristiği, G3'teki $V - E + F$ sayısına eşittir (@prop:drc-euler). İspatsız ifade ettiğimiz @thm:drc-top-cohomology teoreminin madde 1'indeki birebirlik gereğince, $K \, dA$ eğrilik formunun sınıfı, üreticinin $2\pi\chi$ katıdır. Bir yüzeyin Gauss dönüşümünün derecesi $\frac{1}{2}\chi$'dir (@eq:drc-gauss-map-degree).
- Bilgisayarla, Betti sayıları bir üçgenlemenin sınır matrislerinin ranklarından (@alg:drc-betti), derece ise Newton yönteminden ve Jacobi determinantlarının işaretlerinden (@alg:drc-degree) bulunur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $H^k(M)$ | bir $M$ manifoldunun $k$. de Rham kohomoloji grubu | @sec:drc-definition |
| $[\omega]$ | kapalı bir $\omega$ formunun kohomoloji sınıfı | @sec:drc-definition |
| $F^*$ | pürüzsüz bir $F$ dönüşümünün kohomolojide indüklediği dönüşüm | @sec:drc-definition |
| $\delta$ | Mayer-Vietoris dizisinin bağlantı dönüşümü | @sec:drc-mayer-vietoris |
| $b_k(M)$ | $k$. Betti sayısı, $\dim H^k(M)$ | @sec:drc-spheres-tori |
| $\chi(M)$ | Euler karakteristiği $\sum_k (-1)^k b_k(M)$ | @sec:drc-spheres-tori |
| $\deg(F)$ | kompakt yönlendirilmiş manifoldlar arasındaki pürüzsüz bir dönüşümün derecesi | @sec:drc-degree |
