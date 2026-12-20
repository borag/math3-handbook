---
title: Özet
source: content/G2-classical-geometry/11-disc-half-plane/summary.md
source_hash: "870687b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Çembere göre evirtim, genelleştirilmiş çemberleri genelleştirilmiş çemberlere götürür (@thm:pdh-inversion-circles), açıları korur ve yönü ters çevirir (@thm:pdh-inversion-angles). Karmaşık biçimde $z \mapsto a + r^2/(\overline{z} - \overline{a})$ dönüşümüdür (@prop:pdh-inversion-complex) ve kendi çemberine dik olan her çemberi sabit tutar (@thm:pdh-orthogonal-fixed).
- Evirtim grubu, $z \mapsto (az + b)/(cz + d)$ Möbius dönüşümlerinden ve onların eşleniklerinden oluşur (@thm:pdh-inversive-mobius). Üç nokta bir Möbius dönüşümünü belirler ve dört nokta, çapraz oranları gerçek olduğunda bir genelleştirilmiş çember üzerindedir (@prop:pdh-three-points).
- $(0, 0, -1)$ noktasından yapılan izdüşüm, hiperboloiti gerçek açılarla Poincaré diskine götürür (@def:pdh-disc). Diskin doğruları çaplar ve birim çembere dik yaylardır, yansımaları evirtimlerdir (@thm:pdh-disc-isometric) ve izometrileri $e^{i\theta}(z - a)/(1 - \overline{a} z)$ dönüşümleri ile onların eşlenikleridir (@thm:pdh-disc-isometries).
- Cayley dönüşümü diski yarı düzleme götürür (@prop:pdh-cayley-map). Orada $\cosh d = 1 + |z - w|^2/(2 \operatorname{Im} z \operatorname{Im} w)$ olur (@thm:pdh-distance-half-plane). İzometriler $\mathrm{PSL}_2(\mathbb{R})$ ile $\overline{z}$ üzerinde determinantı negatif olan dönüşümlerdir (@thm:pdh-half-plane-isometries) ve uzaklık, bir çapraz oranın $|\ln|$ değeridir (@prop:pdh-distance-cross-ratio).
- $|dz|/y$ uzunluk elemanı, doğru parçalarını en kısa eğriler yapar (@thm:pdh-geodesics-shortest). Bir üçgenin alanı onun eksikliğine eşittir (@thm:pdh-area-defect) ve bir ideal üçgenin alanı $\pi$'dir (@prop:pdh-ideal-area).
- Hiperbolik çemberler Öklid çemberleridir (@thm:pdh-circles) ve çevreleri $2\pi \sinh r$'dir (@prop:pdh-circumference). Horosikller ve eşuzaklık eğrileri, sınıra teğet olan ya da sınırı bir doğrunun uçlarında kesen çemberlerdir (@def:pdh-horocycle, @def:pdh-equidistant).
- $\{p, q\}$ düzgün döşemeleri ancak ve ancak $1/p + 1/q < 1/2$ ise vardır (@thm:pdh-tilings). @alg:pdh-geodesic ve @alg:pdh-tiling bunları yansımalarla çizer.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\iota_C$, $\iota_{a,r}$ | $C$ çemberine göre evirtim ya da merkezi $a$, yarıçapı $r$ olan çembere göre evirtim | @sec:pdh-inversion |
| $(A, B, C)$ | $A\lvert z\rvert^2 + \overline{B} z + B \overline{z} + C = 0$ genelleştirilmiş çemberinin üçlüsü | @sec:pdh-inversion |
| $(z_1, z_2; z_3, z_4)$ | dört karmaşık sayının çapraz oranı | @sec:pdh-inversive-group |
| $\mathbb{D}$ | Poincaré diski | @sec:pdh-disc |
| $\sigma$ | $\mathbf{H}^2$'nin $\mathbb{D}$'ye izdüşümü | @sec:pdh-disc |
| $C_n$ | $\sigma(L_n)$ doğrusunun üçlüsü | @sec:pdh-disc |
| $\varphi_a$ | $\mathbb{D}$'nin $z \mapsto (z - a)/(1 - \overline{a} z)$ izometrisi | @sec:pdh-disc |
| $\mathbb{U}$ | üst yarı düzlem | @sec:pdh-half-plane |
| $\psi$ | $z \mapsto i(1 + z)/(1 - z)$ Cayley dönüşümü | @sec:pdh-half-plane |
