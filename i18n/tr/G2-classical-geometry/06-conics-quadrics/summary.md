---
title: Özet
source: content/G2-classical-geometry/06-conics-quadrics/summary.md
source_hash: "6356315a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Odağı $F$, doğrultmanı $d$ ve dış merkezliği $e$ olan bir konik, $|PF| = e \operatorname{dist}(P, d)$ koşulunu sağlayan noktaların kümesidir. $e < 1$, $e = 1$ ya da $e > 1$ olmasına göre elips, parabol ya da hiperbol olur (@def:cnq-conic-focus, @def:cnq-eccentricity). Elipsin ve hiperbolün iki odağı vardır (@thm:cnq-two-foci).
- Dandelin küreleri, bir düzlemin dönel bir koniyi bir konik boyunca kestiğini ispatlar (@thm:cnq-dandelin). Bir elipsin teğeti, odaklara giden doğrularla eşit açılar yapar (@prop:cnq-reflective).
- $q = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c$ koniğinin $3 \times 3$ boyutlu $\hat A$ matrisi vardır (@def:cnq-conic-matrix). Bir afin dönüşüm $\hat A$'yı kongrüansla değiştirir (@eq:cnq-change). $q$ ancak ve ancak $\det \hat A = 0$ olduğunda iki doğrunun çarpımıdır (@prop:cnq-degenerate-det).
- Bir izometri her koniği dokuz Öklid normal biçiminden birine taşır (@thm:cnq-euclidean-normal-form). Bu biçim $\operatorname{tr} A$, $\det A$ ve $\det \hat A$ ile belirlenir (@prop:cnq-invariants).
- Afin dönüşümlere göre bir konik dokuz türden birindedir. Tür, $A$ ve $\hat A$ matrislerinin imzalarıyla verilir (@thm:cnq-affine-classification). Her elips bir çemberin görüntüsüdür (@cor:cnq-ellipse-image-circle).
- Uzaydaki bir kuadrik on yedi afin türden birindedir (@thm:cnq-quadric-classification). Tek kanatlı hiperboloit ve hiperbolik paraboloit, iki doğrular ailesi taşır (@thm:cnq-rulings).
- Dejenere olmayan bir koniğin bir $P$ noktasındaki teğet doğrusu $\hat P^{\mathsf T} \hat A \hat x = 0$ denklemiyle verilir (@prop:cnq-tangent). Hiçbir dördü bir doğru üzerinde olmayan beş nokta tek bir konik üzerindedir (@thm:cnq-five-points). Hiçbir üçü bir doğru üzerinde olmayan dört noktadan geçen koniklerin oluşturduğu aile, üç doğru çifti içeren bir demettir (@prop:cnq-pencil).
- @alg:cnq-classify, bir koniğin türünü kesin simetrik yok etmeyle bulur. @alg:cnq-five-points ise beş noktadan geçen koniği $5 \times 6$ boyutlu bir matrisin sıfır uzayı olarak bulur.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e$ | bir koniğin dış merkezliği | @sec:cnq-conics |
| $\hat x$ | $x$ noktasına $1$ koordinatı eklenmiş nokta | @sec:cnq-matrices |
| $\hat A$ | bir koniğin ya da bir kuadriğin matrisi | @sec:cnq-matrices |
| $Z(q)$ | bir $q$ koniğinin ya da kuadriğinin noktalarının kümesi | @sec:cnq-matrices |
| $(n_+, n_-)$ | bir simetrik matrisin imzası | @sec:cnq-affine |
| $s q_1 + t q_2$ | $q_1$ ve $q_2$ ile gerilen demetin bir üyesi | @sec:cnq-five-points |
