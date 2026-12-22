---
title: Özet
source: content/G3-curves-and-surfaces/11-minimal-surfaces/summary.md
source_hash: "7acedc74"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir bölgenin $\varphi$ ile normal varyasyonu, alanı $-2\iint H\varphi\sqrt{EG - F^2} \, du \, dv$ hızıyla değiştirir (@thm:msf-first-variation). Bu yüzden bir yüzey ancak ve ancak $H = 0$ ise alan için kritiktir; bunlar minimal yüzeylerdir (@def:msf-minimal-surface, @cor:msf-critical). $z = h(x, y)$ grafiği ancak ve ancak $(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy} = 0$ ise minimaldir (@prop:msf-minimal-equation).
- Katenoit, düzlem dışında tek minimal dönel yüzeydir (@thm:msf-catenoid), helikoit ise düzlem dışında tek regle minimal yüzeydir (@thm:msf-catalan). $z = \log(\cos y/\cos x)$ Scherk yüzeyi ve Enneper yüzeyi de minimaldir (@def:msf-scherk, @def:msf-enneper).
- İzotermal koordinatlarda $\mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 HN$ olur, bu yüzden bir yüzey ancak ve ancak koordinatları harmonik ise minimaldir (@thm:msf-harmonic). Her minimal yüzeyin izotermal koordinatları vardır (@thm:msf-isothermal) ve hiçbir kompakt yüzey minimal değildir (@thm:msf-no-compact).
- Weierstrass verisi $(f, g)$, $\operatorname{Re}\int \big( \frac12 f(1 - g^2), \frac{i}{2} f(1 + g^2), fg \big) \, dz$ minimal yüzeyini verir. Burada $\lambda = \frac12\lvert f \rvert(1 + \lvert g \rvert^2)$ olur ve $g$, stereografik izdüşümle okunan Gauss dönüşümüdür (@thm:msf-weierstrass). $(1, z)$ verisi Enneper yüzeyini verir. $(e^{it} f, g)$ verisi ilişkili aileyi verir. Bu ailenin üyeleri yerel olarak izometriktir ve normalleri aynıdır (@prop:msf-associate-family). Katenoit ile helikoit birbirinin eşleniğidir.
- Bir minimal yüzeyde $K = -k_1^2 \le 0$ olur (@prop:msf-nonpositive) ve Gauss dönüşümü $K \ne 0$ olan yerlerde konformdur (@thm:msf-gauss-map-conformal). Weierstrass verisi için $K = -\big( 4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) \big)^2$ olur (@prop:msf-curvature-data) ve Enneper yüzeyinin toplam eğriliği $-4\pi$'dir (@prop:msf-enneper-total).
- Sonlu uzunluklu her basit kapalı eğri, disk tipinde bir minimal yüzeyin sınırıdır (@thm:msf-douglas-rado). Yarıçapı $1$ olan ve aralarındaki uzaklık $2c$ olan iki halka, $c < c^* \approx 0.6627$ için iki katenoitle birleşir, $c > c^*$ için hiçbir katenoitle birleşmez (@alg:msf-catenoid). Bütün düzlem üzerinde tanımlı bir minimal grafik bir düzlemdir (@thm:msf-bernstein).
- Gevşetme, minimal yüzey denklemini bir ızgara üzerinde $d^2$ mertebesinde bir hatayla çözer (@alg:msf-relax). Weierstrass-Enneper formülleri, polinom verilerden minimal yüzeyleri hesaplar (@alg:msf-weierstrass).
