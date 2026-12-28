---
title: Özet
source: content/G9-differential-topology/07-handle-decompositions/summary.md
source_hash: "05dc45c1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $\lambda$ indeksli bir kulp, $S^{\lambda-1} \times D^{n-\lambda}$ boyunca yapıştırılan bir $D^\lambda \times D^{n-\lambda}$ tuğlasıdır (@def:hndl-handle). Sonucun pürüzsüz yapısı, tuğla üzerinde ve yapıştırılan kısmın bir komşuluğunun dışında özdeşlik olan bir difeomorfizma farkıyla biriciktir (@lem:hndl-side). Homotopi farkıyla kulp, $\lambda$ boyutlu bir hücredir (@lem:hndl-core).
- Yapıştırma dönüşümünün bir izotopisi manifoldu değiştirmez. Yapıştırmanın verileri, gömülü bir küre ve bu kürenin normal demetinin bir çatılamasıdır (@prop:hndl-isotopy). $S^3$ içindeki bir düğümün çatılamaları tam sayılardır (@ex:hndl-unknot-framings).
- $\lambda$ indeksli bir kritik noktayı geçmek, $\lambda$ indeksli bir kulp yapıştırmaktır (@thm:hndl-morse). Bu yüzden $\partial W = V \sqcup V'$ olan her kompakt manifoldun $V$'ye göre bir kulp ayrışımı vardır (@cor:hndl-existence) ve her ayrışım bir Morse fonksiyonundan gelir (@prop:hndl-function).
- Kulplar indekslerinin sırasıyla, aynı indeksli bütün kulplar da aynı anda yapıştırılabilir (@thm:hndl-rearrangement). Yukarıdan okunduğunda $\lambda$ indeksli bir kulp, $n - \lambda$ indeksli bir kulptur (@prop:hndl-dual). Bağlantılı bir manifoldda bir 0-kulp yeterlidir ya da hiç gerekmez (@prop:hndl-one-zero-handle).
- Sıralı bir ayrışımın zincir kompleksinin her kulp için bir üreteci vardır ve matrislerinin elemanları, yapıştırma küreleri ile kuşak kürelerinin $S_\beta \cdot B_\alpha$ kesişim sayılarıdır. Homolojisi $H_*(W, V; \mathbb{Z})$'dir (@thm:hndl-boundary-operator).
- Dual ayrışımın matrisleri, işaretler farkıyla, devrik matrislerdir. Bu, yönlendirilmiş bir $W$ için $H_k(W, V) \cong H^{n-k}(W, V')$ olduğunu ispatlar (@thm:hndl-duality).
- Sınırı olan kompakt yönlendirilmiş bir $4k$-manifoldun bir kesişim formu ve bir imzası vardır (@def:hndl-form-boundary). Sınırın her bileşeni bir kürenin homolojisine sahipse form unimodülerdir (@prop:hndl-radical).
- Bir kulbun başka bir kulp üzerinden kaydırılması, bir matrisin bir sütununu başka bir sütununa ekler ve sonraki matrisin satırlarına ters adımı uygular (@prop:hndl-slide). Standart bir kulp çifti eklenebilir ya da çıkarılabilir (@prop:hndl-standard-pair).
- Kaydırmalar kapalı yüzeyleri sınıflandırır. Burulmuş bir şerit, iç içe geçmiş iki düz şeridi burulmuş iki şeride dönüştürür (@lem:hndl-three-bands, @thm:hndl-surfaces).
- Her kapalı, bağlantılı, yönlendirilmiş 3-manifoldun bir Heegaard ayrışımı vardır (@prop:hndl-heegaard). Küre üzerinde cerrahi, bir kulbun sınıra yaptığı şeydir ve cerrahinin izi, bu tek kulplu kobordizmdir (@def:hndl-surgery, @prop:hndl-trace).
- $S^3$ içindeki çatılı bir $L$ halkası bir $W_L$ 4-manifoldu verir. Bunun kesişim formu kenetlenme matrisidir ve $H_1(\partial W_L)$ bu matrisin koçekirdeğidir (@prop:hndl-linking-matrix). Her kapalı, bağlantılı, yönlendirilmiş 3-manifold böyle bir sınırdır (@thm:hndl-lickorish-wallace, ispatsız).
- Bir program, homoloji gruplarını ve çevrimleri matrislerden kesin tam sayılarla hesaplar ve bir matrisi bir kaydırma listesiyle indirger (@alg:hndl-homology, @alg:hndl-slides).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $D^\lambda \times D^{n-\lambda}$ | $n$ boyutta $\lambda$ indeksli bir kulp | @sec:hndl-handles |
| $W \cup_\varphi h$ | bir $\varphi$ yapıştırma dönüşümü boyunca bir $h$ kulbu yapıştırılmış $W$ manifoldu | @sec:hndl-handles |
| $W_{(\lambda)}$ | indeksi en çok $\lambda$ olan bütün kulplarla birlikte yaka | @sec:hndl-order |
| $N_\lambda$ | bu kulplardan sonraki üst sınır | @sec:hndl-order |
| $S_\beta$, $B_\alpha$ | bir yapıştırma küresi ve bir kuşak küresi | @sec:hndl-complex |
| $D_\lambda$ | $\lambda$ indeksli kulplar üzerindeki sınır dönüşümünün matrisi | @sec:hndl-complex |
| $Q_W$ | sınırı olan bir $W$ manifoldunun kesişim formu | @sec:hndl-complex |
| $\sigma(W)$ | $W$'nin imzası | @sec:hndl-complex |
| $V_g$ | $g$ cinsli kulplu cisim | @sec:hndl-order |
| $M_\varphi$ | $M$ üzerinde bir cerrahinin sonucu | @sec:hndl-low |
| $W_L$ | çatılı bir $L$ halkasının 4-manifoldu | @sec:hndl-low |
| $Q_L$ | çatılı bir $L$ halkasının kenetlenme matrisi | @sec:hndl-low |
