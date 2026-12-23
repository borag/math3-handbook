---
title: "Özet"
source: content/G12-lie-groups/07-peter-weyl-theorem/summary.md
source_hash: "855acafa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Farklı indirgenemez temsillerin matris katsayıları ortogonaldir ve $V$'ninkilerin mutlak değerlerinin karesinin ortalaması $\lVert v \rVert^2\lVert w \rVert^2/d_V$'dir (@thm:pewe-orthogonality).
- Karakter, bir temsili izomorfizma farkıyla belirler (@cor:pewe-characters).
- Sürekli bir $k$ ile $h \mapsto k * h$ operatörü kompakttır ve $R_a$ ötelemeleriyle değişmelidir (@lem:pewe-compact). $\ne 0$ özdeğerlerine ait özuzayları matris katsayılarından oluşur.
- Matris katsayıları $C(G)$'nin ve $L^2(G)$'nin yoğun bir alt uzayını gerer (@thm:pewe-peter-weyl).
- Kompakt bir Lie grubu, üniter matrislerin kapalı bir grubudur (@cor:pewe-faithful). Küçük alt grubu olmayan kompakt bir grup bir Lie grubudur (@cor:pewe-compact-lie).
- $L^2(G)$'de $f = \sum_V d_V \, f * \chi_V$'dir (@thm:pewe-plancherel); bir Lie grubu üzerindeki pürüzsüz $f$ için yakınsaklık düzgündür (@prop:pewe-smooth-series). Karakterler, sınıf fonksiyonlarının bir ortonormal tabanıdır (@cor:pewe-class-functions).
- Kompakt bir grubun üniter bir temsili, sonlu boyutlu indirgenemez temsillerin ortogonal toplamıdır (@thm:pewe-unitary).
- $V$, $L^2(G/H)$'de $V^H$'nin boyutu kadar kez bulunur (@thm:pewe-frobenius).
- Eşleme altında değişmez bir yürüyüşün $n$ adımından sonra Haar ölçüsüne uzaklık en çok $\frac12\big( \sum_{V \ne 1} d_V^2|r_V|^{2n} \big)^{1/2}$'dir (@thm:pewe-random-walk).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $d_V$, $\chi_V$ | $V$'nin boyutu ve karakteri | @sec:pewe-orthogonality |
| $\varphi_{v,w}$ | $\langle v, gw \rangle$ matris katsayısı | @sec:pewe-orthogonality |
| $\mathcal{M}(V)$ | $V$'nin matris katsayılarının germesi | @sec:pewe-orthogonality |
| $\mathcal{R}(G)$ | temsil fonksiyonlarının cebiri | @sec:pewe-orthogonality |
| $\widehat{G}$ | $G$'nin indirgenemez temsillerinin sınıflarının kümesi | @sec:pewe-orthogonality |
| $L_a$, $R_a$ | $h(a^{-1}g)$ ve $h(ga)$ ötelemeleri | @sec:pewe-convolution |
| $f * h$ | $G$ üzerinde evrişim | @sec:pewe-convolution |
| $T_k$ | $h \mapsto k * h$ operatörü | @sec:pewe-convolution |
| $\hat f(V)$ | $f$'nin Fourier katsayısı, $V$'nin doğrusal bir dönüşümü | @sec:pewe-plancherel |
| $\operatorname{Hom}_G(V, H)$ | $V \to H$ $G$-dönüşümlerinin uzayı | @sec:pewe-unitary |
| $\operatorname{Ind}_H^G$ | $\operatorname{Ind}_H^G E$'deki gibi, indüklenmiş temsil | @sec:pewe-frobenius |
| $\mu_n$ | $n$ adımdan sonra yürüyüşün dağılımı | @sec:pewe-random-walk |
| $r_V$ | yürüyüşün bir adımının $V$ üzerindeki çarpanı | @sec:pewe-random-walk |
| $d_{TV}(\mu_n, \mu_G)$ | toplam varyasyon uzaklığı | @sec:pewe-random-walk |
