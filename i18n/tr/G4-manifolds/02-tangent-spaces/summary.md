---
title: Özet
source: content/G4-manifolds/02-tangent-spaces/summary.md
source_hash: "29697c55"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Pürüzsüz manifoldlar arasındaki bir $F \colon M \to N$ dönüşümü, yerel temsilcileri $\psi \circ F \circ \varphi^{-1}$ pürüzsüz olduğunda pürüzsüzdür (@def:tgt-smooth-map). Pürüzsüz dönüşümlerin bileşkesi pürüzsüzdür (@prop:tgt-composition). $S^2$'nin yükseklik fonksiyonu, $S^2 \to \mathbb{R}P^2$ bölüm dönüşümü ve $SO(3)$'ün $A \mapsto A\mathbf{e}_3$ dönüşümü pürüzsüzdür.
- Manifoldların difeomorfizması, tersi de pürüzsüz olan pürüzsüz bir bire bir örten dönüşümdür (@def:tgt-diffeomorphism). $t \mapsto t^3$ haritasıyla verilen doğru, $\mathbb{R}$ ile difeomorftur. Bu, birim dönüşümle değil, $t \mapsto t^3$ dönüşümüyle olur (@prop:tgt-cube-root).
- $\mathbb{R}^3$ içindeki bir yüzey için bir teğet vektör, fonksiyonlar üzerinde çarpım kuralına uyan bir yönlü türev olarak etki eder. $p$ noktasındaki bir türetme, bu Leibniz kuralını sağlayan bir $C^\infty(M) \to \mathbb{R}$ doğrusal dönüşümüdür. $T_pM$ teğet uzayı da $p$ noktasındaki türetmelerin uzayıdır (@def:tgt-tangent-space).
- Türetmeler, tümsek fonksiyonları sayesinde yereldir (@prop:tgt-local). Hadamard lemması $f(\mathbf{x}) = f(\mathbf{a}) + \sum_i (x^i - a^i) g_i(\mathbf{x})$ yazar (@prop:tgt-hadamard) ve $\mathbf{a}$ noktasındaki kısmi türevlerin $T_{\mathbf{a}}\mathbb{R}^n$ için bir taban olduğunu gösterir (@thm:tgt-basis). Dolayısıyla $\dim T_pM = \dim M$.
- $dF_p(v)(f) = v(f \circ F)$ diferansiyeli, bir $T_pM \to T_{F(p)}N$ doğrusal dönüşümüdür (@def:tgt-differential). Zincir kuralına uyar (@thm:tgt-chain-rule). Koordinat teğet vektörlerindeki matrisi, yerel temsilcinin Jacobi matrisidir (@prop:tgt-jacobian).
- Haritalar değiştiğinde koordinat teğet vektörleri ve bir vektörün bileşenleri, geçiş dönüşümünün Jacobi matrisiyle değişir (@prop:tgt-change-of-coordinates). Bir eğrinin hızı, eğrinin diferansiyelinin $d/dt$ üzerine uygulanmasıdır (@def:tgt-velocity) ve her teğet vektör bir hızdır. $\mathbb{R}^N$ içindeki bir manifold için $T_pM$, N2'deki teğet uzaydır (@prop:tgt-level-set).
- $TM$ teğet demeti, teğet uzayların birleşimidir. Doğal haritaları onu $2n$ boyutlu pürüzsüz bir manifold yapar. Geçiş dönüşümleri $(\mathbf{x}, \mathbf{v}) \mapsto (\tau(\mathbf{x}), D\tau(\mathbf{x})\mathbf{v})$ biçimindedir (@thm:tgt-tangent-bundle). $TS^1$, $S^1 \times \mathbb{R}$ silindiridir.
- $p$ noktasında diferansiyeli tersinir olan pürüzsüz bir dönüşüm, $p$ yakınında yerel difeomorfizmadır (@thm:tgt-inverse-function). $S^2 \to \mathbb{R}P^2$ bölüm dönüşümü, ikiye bir olan bir yerel difeomorfizmadır (@prop:tgt-double-cover). Boyut ve sınır noktaları, difeomorfizmalar altında değişmezdir (@thm:tgt-invariance).
- $T^*_pM$ kotanjant uzayı, $T_pM$'nin dual uzayıdır. Bir fonksiyonun $df_p$ diferansiyeli bir kovektördür ve $dx^i|_p$ kovektörleri, $\partial/\partial x^i|_p$ vektörlerinin dual tabanıdır (@prop:tgt-dual-basis). Kovektör bileşenleri, Jacobi matrisinin devriğiyle değişir. $T^*M$ kotanjant demeti, $2n$ boyutlu bir manifolddur (@def:tgt-cotangent-bundle).
- G3'teki teğet düzlem ve diferansiyel, bir regüler yüzeyin $2$-manifold olarak teğet uzayı ve diferansiyelidir (@sec:tgt-link-g3).
- Bilgisayarla bir türetme, hatası $h^2$ mertebesinde olan merkezî farklarla, bir dönüşümün haritalardaki diferansiyeli ise Jacobi matrisiyle kestirilebilir (@alg:tgt-derivation, @alg:tgt-pushforward).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $C^\infty(M)$ | bir $M$ manifoldu üzerindeki pürüzsüz fonksiyonların cebiri | @sec:tgt-smooth-maps |
| $T_pM$ | bir $M$ manifoldunun $p$ noktasındaki teğet uzayı, $p$ noktasındaki türetmeler | @sec:tgt-derivations |
| $\frac{\partial}{\partial x^i}\Big\vert_p$ | bir $(x^i)$ haritasının $p$ noktasındaki koordinat teğet vektörü | @sec:tgt-differential |
| $dF_p$ | bir $F$ pürüzsüz dönüşümünün $p$ noktasındaki diferansiyeli, teğet uzaylar arasında bir doğrusal dönüşüm | @sec:tgt-differential |
| $TM$ | bir $M$ manifoldunun teğet demeti, teğet uzaylarının birleşimi | @sec:tgt-tangent-bundle |
| $T_p^*M$ | $M$'nin $p$ noktasındaki kotanjant uzayı, teğet uzayın dual uzayı | @sec:tgt-cotangent |
| $df_p$ | bir $f$ pürüzsüz fonksiyonunun $p$ noktasındaki diferansiyeli, bir kovektör | @sec:tgt-cotangent |
| $T^*M$ | bir $M$ manifoldunun kotanjant demeti, kotanjant uzaylarının birleşimi | @sec:tgt-cotangent |
