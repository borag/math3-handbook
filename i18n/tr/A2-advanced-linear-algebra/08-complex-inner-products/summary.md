---
title: Özet
source: content/A2-advanced-linear-algebra/08-complex-inner-products/summary.md
source_hash: "a88b26e3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Hermitsel iç çarpım ikinci yuvada doğrusal, eşlenik simetrik ve pozitiftir. $\mathbb{C}^n$ üzerinde $\langle z, w \rangle = z^*w$ olur.
- Eşlenik devrik $A^*$, bir matrisi iç çarpımın öbür yanına taşır: $\langle Az, w \rangle = \langle z, A^*w \rangle$ ve $(AB)^* = B^*A^*$.
- $\lVert u + v \rVert^2 = \lVert u \rVert^2 + 2\operatorname{Re}\langle u, v \rangle + \lVert v \rVert^2$. Cauchy-Schwarz eşitsizliği geçerlidir ve kutuplama, iç çarpımı dört uzunluktan verir.
- Ortonormal bir tabanda $v$ vektörünün koordinatları $\langle e_k, v \rangle$ sayılarıdır ve taban vektörü birinci yuvadadır. $\mathbb{C}$ üzerinde Gram-Schmidt yönteminde $\langle q_k, a_j \rangle$ katsayısı bu sırayla gerekir.
- Riesz: sonlu boyutlu bir uzayda her doğrusal fonksiyonel, tek bir $u$ vektörü için $\varphi(v) = \langle u, v \rangle$ biçimindedir ve $\varphi \mapsto u$ dönüşümü eşlenik doğrusaldır.
- $T : V \to W$ dönüşümünün $T^* : W \to V$ eşleniği $\langle T^*w, v \rangle = \langle w, Tv \rangle$ eşitliğini sağlar. Ortonormal tabanlarda matrisi eşlenik devriktir ve $\ker T^* = (\operatorname{range} T)^{\perp}$ olur.
- İç çarpımları koruyan, yani $U^*U = I$ eşitliğini sağlayan bir operatör üniterdir. Özdeğerleri birim çember üzerindedir.
- Öz-eşlenik bir $T = T^*$ operatörü için $\langle v, Tv \rangle$ değerleri gerçek, özdeğerleri gerçek ve özvektörleri ortogonaldir. Her operatör, $A$ ve $B$ öz-eşlenik olmak üzere $T = A + iB$ biçiminde ayrışır.
- $c_k = \langle e_k, f \rangle$ Fourier katsayıları, ortogonal bir izdüşüm olan $S_Nf$ Fourier toplamını verir ve $\sum |c_k|^2 \le \lVert f \rVert^2$ olur.
- $f_k(j) = \omega^{jk}/\sqrt N$ Fourier vektörleri $\mathbb{C}^N$ uzayının bir ortonormal tabanını oluşturur ve $X = U^*x$ ayrık Fourier dönüşümü bu tabandaki koordinatları verir. Bu dönüşüm üniterdir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\langle u, v \rangle$ | Hermitsel iç çarpım, ikinci yuvada doğrusal | @sec:cip-hermitian |
| $\lVert v \rVert$ | bir vektörün uzunluğu, $\sqrt{\langle v, v \rangle}$ | @sec:cip-hermitian |
| $A^{*}$ | bir matrisin eşlenik devriği | @sec:cip-hermitian |
| $T^{*}$ | bir doğrusal dönüşümün eşleniği | @sec:cip-adjoint |
| $\omega$ | Fourier tabanının $e^{2\pi i/N}$ birim kökü | @sec:cip-fourier |
