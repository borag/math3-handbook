---
title: Özet
source: content/G4-manifolds/07-tensors-lie-derivative/summary.md
source_hash: "bdb629b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir kovektör alanı, her noktaya bir $\omega_p \in T_p^*M$ kovektörü karşılık getirir (@def:tlie-covector-field). $df$ diferansiyeli bir kovektör alanıdır ve bir diferansiyel @eq:tlie-closed testini geçer. Pürüzsüz bir dönüşüm kovektör alanlarını geri çeker ve kovektör alanlarının eğrisel integralleri @def:tlie-line-integral içindeki kurallara uyar. $\mathbb{R}^2 \setminus \{0\}$ üzerindeki açı formu testi geçer ama yine de bir diferansiyel değildir (@prop:tlie-angle-form).
- $T_pM$ üzerindeki kovaryant $k$-tensörler, @eq:tlie-change-of-components bileşen değişimiyle birlikte $T^kT^*M$ tensör demetini oluşturur. Tensör alanı bu demetin bir kesitidir (@def:tlie-tensor-field) ve pürüzsüz dönüşümler tensör alanlarını geri çeker.
- Riemann metriği, her noktada pozitif tanımlı olan, $2$. mertebeden pürüzsüz simetrik bir tensör alanıdır (@def:tlie-riemannian-metric). Bir daldırma bir metriği bir metriğe geri çeker (@prop:tlie-induced-metric). $S^2$'nin yuvarlak metriği stereografik haritada $4(du^2 + dv^2)/(1 + u^2 + v^2)^2$ biçimindedir (@prop:tlie-round-metric). Simit, düz metriği ve dönel simit metriğini taşır.
- Her manifoldun bir Riemann metriği vardır. Bu metrik, yerel metriklerin bir birimin ayrışımıyla yapıştırılmasından elde edilir (@thm:tlie-metric-exists).
- Bir metrik, eğrilerin uzunluklarını (@def:tlie-length) ve Riemann uzaklığını (@def:tlie-riemannian-distance) verir. Bu uzaklık, manifoldun topolojisini veren bir metriktir (@thm:tlie-distance-metrizes). Yuvarlak $S^2$ üzerinde uzaklık $\arccos(p \cdot q)$ açısıdır.
- İzometri metriği korur (@def:tlie-isometry). Ortogonal dönüşümler $S^2$'nin izometrileridir.
- Müzikal izomorfizmalar bir metrikle indis indirir ve yükseltir. $\operatorname{grad} f = (df)^\sharp$ gradyanının bileşenleri @eq:tlie-gradient-coordinates ile verilir (@def:tlie-gradient). $\mathbb{R}^N$ içindeki bir altmanifold üzerinde gradyan, Öklid gradyanının izdüşümüdür (@prop:tlie-gradient-height). Dik simidin yükseklik fonksiyonunun gradyanının dört sıfırı vardır.
- $\mathcal{L}_X A$ Lie türevi, $X$'in akışıyla alınan $\theta_t^* A$ geri çekmesinin $t = 0$ anındaki türevidir (@def:tlie-lie-derivative). Fonksiyonlarda $Xf$, vektör alanlarında $[X, Y]$ parantezidir (@thm:tlie-lie-bracket).
- Çarpım kuralı ve @eq:tlie-lie-formula formülü, Lie türevlerini akışa başvurmadan hesaplar (@prop:tlie-product-rule). Ayrıca $\mathcal{L}_X df = d(Xf)$ eşitliği geçerlidir (@prop:tlie-lie-d). Bir tensör alanı, bir akış altında ancak ve ancak Lie türevi $0$ ise değişmez kalır (@thm:tlie-invariance).
- Killing alanı, $\mathcal{L}_X g = 0$ olan bir alandır (@def:tlie-killing) ve Killing alanları bir Lie cebiri oluşturur. $\mathbb{R}^n$ üzerinde bunlar, $A$ çarpık simetrik olmak üzere $A\mathbf{x} + \mathbf{b}$ alanlarıdır (@prop:tlie-killing-plane). Yuvarlak $S^2$ üzerinde bunlar $V_{\mathbf{a}}$ dönme alanlarıdır (@thm:tlie-killing-sphere). Düz simidin iki bağımsız Killing alanı, dönel simidin bir Killing alanı vardır (@ex:tlie-killing-tori).
- G3'ün birinci temel formu bir yüzeyin indüklenmiş metriğidir ve Theorema Egregium, Gauss eğriliğini metriğin bir fonksiyonu yapar (@sec:tlie-link-g3).
- Bilgisayarla, eğrilerin uzunlukları Simpson kuralından (@alg:tlie-length), bir metriğin Lie türevi ise formülden ya da akıştan elde edilir (@alg:tlie-lie-derivative).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\mathfrak{X}^*(M)$ | bir $M$ manifoldu üzerindeki pürüzsüz kovektör alanlarının vektör uzayı | @sec:tlie-covectors |
| $T^k(V^*)$ | bir $V$ vektör uzayı üzerindeki kovaryant $k$-tensörlerin vektör uzayı | @sec:tlie-tensor-bundles |
| $T^kT^*M$ | $M$'nin teğet uzayları üzerindeki kovaryant $k$-tensörlerin demeti | @sec:tlie-tensor-bundles |
| $F^*A$ | bir $A$ kovaryant tensör alanının bir $F$ pürüzsüz dönüşümüyle geri çekmesi | @sec:tlie-tensor-bundles |
| $\langle v, w \rangle_g$ | bir Riemann metriği $g$'nin bir teğet uzay üzerindeki iç çarpımı | @sec:tlie-metrics |
| $\lvert v \rvert_g$ | bir teğet vektörün $g$ metriğindeki uzunluğu | @sec:tlie-metrics |
| $L_g(\gamma)$ | parçalı pürüzsüz bir $\gamma$ eğrisinin $g$ metriğindeki uzunluğu | @sec:tlie-metrics |
| $d_g(p, q)$ | $g$ metriğinin Riemann uzaklığı | @sec:tlie-metrics |
| $v^\flat$ | $v$ vektörünü indirerek elde edilen $g(v, \cdot)$ kovektörü | @sec:tlie-gradient |
| $\omega^\sharp$ | $\omega$ kovektörünü yükselterek elde edilen teğet vektör | @sec:tlie-gradient |
| $\operatorname{grad} f$ | bir Riemann manifoldu üzerinde $f$'nin gradyanı | @sec:tlie-gradient |
| $\theta_t^*$ | tensör alanlarının bir vektör alanının akışıyla geri çekmesi | @sec:tlie-lie-derivative |
| $\mathcal{L}_X$ | $X$ vektör alanı boyunca Lie türevi | @sec:tlie-lie-derivative |
