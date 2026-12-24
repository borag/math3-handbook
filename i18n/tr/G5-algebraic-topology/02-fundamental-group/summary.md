---
title: "Özet"
source: content/G5-algebraic-topology/02-fundamental-group/summary.md
source_hash: "399b710c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $x_0$'daki bir ilmek, $x_0$'da başlayıp $x_0$'da biten bir yoldur ve çemberden çıkan bir dönüşümle aynı şeydir; $\omega_n$ ilmekleri $S^1$'in çevresinde $n$ kez dolanır (@def:fgrp-loop, @eq:fgrp-omega).
- Yol homotopisi uçları sabit tutar. Çarpımlara uyar ve yolların çarpımları, yeniden parametrizasyonla, yol homotopisi farkıyla grup kurallarına uyar (@def:fgrp-path-homotopy, @lem:fgrp-product-classes, @prop:fgrp-path-laws).
- $x_0$'daki ilmeklerin sınıfları $\pi_1(X, x_0)$ temel grubunu oluşturur. $x_0$'dan $x_1$'e bir $h$ yolu bir $\beta_h$ izomorfizması verir ve dışbükey kümeler basit bağlantılıdır (@thm:fgrp-group, @thm:fgrp-basepoint, @ex:fgrp-convex).
- Bir $f$ dönüşümü, $(g f)_* = g_* f_*$ olmak üzere bir $f_*$ homomorfizması indükler. Bir homotopi $f_*$'ı yalnızca bir taban noktası değişimiyle değiştirir. Bu yüzden bir homotopi denkliği bir izomorfizma indükler ve $\pi_1(X \times Y) \cong \pi_1(X) \times \pi_1(Y)$ olur (@def:fgrp-induced, @thm:fgrp-homotopy-invariance, @prop:fgrp-product).
- Çemberdeki yollar ve homotopiler doğruya tek biçimde yükselir. Bir ilmeğin derecesi, yükseltmesinin değişimidir ve $\pi_1(S^1) \cong \mathbb{Z}$ ile $\pi_1(T^2) \cong \mathbb{Z}^2$ sonuçlarını verir (@prop:fgrp-path-lifting, @prop:fgrp-homotopy-lifting, @thm:fgrp-circle, @cor:fgrp-torus).
- $S^1 \to S^1$ dönüşümleri ancak ve ancak dereceleri aynıysa homotoptur ve bir bileşkenin derecesi derecelerin çarpımıdır. Sekiz şekli basit bağlantılı değildir ve çembere homotopi denk değildir (@prop:fgrp-circle-classes, @ex:fgrp-figure-eight).
- Diskin sınırı üzerine bir retraksiyonu yoktur, bu yüzden her $D^2 \to D^2$ dönüşümünün bir sabit noktası vardır. Derecesi pozitif olan her karmaşık polinomun bir kökü vardır, $n \ge 2$ için $S^n$ basit bağlantılıdır ve $n \ge 3$ için $\mathbb{R}^2 \not\cong \mathbb{R}^n$ olur (@cor:fgrp-no-retraction, @thm:fgrp-brouwer, @cor:fgrp-algebra, @prop:fgrp-sphere, @cor:fgrp-plane-not-space).
- Sabit nokta teoremi düzlemdeki boş olmayan her kompakt dışbükey küme için geçerlidir. Elemanları pozitif olan $3 \times 3$ bir matrisin pozitif bir özvektörünü verir ve diskte, sınırda dışarıyı gösteren bir vektör alanının bir sıfırı vardır (@ex:fgrp-positive-matrix, @ex:fgrp-vector-field).
- Her $S^2 \to \mathbb{R}^2$ dönüşümü, iki antipodal noktada aynı değeri alır (@thm:fgrp-borsuk-ulam-two).
- Bir çokgen ilmek için $0$ etrafındaki derece, açı adımlarının toplamının $2\pi$'ye bölümüdür ya da bir ışının kesişmelerinin işaretli sayısıdır (@alg:fgrp-winding, @alg:fgrp-crossing). Kısım 2.7, $0$ etrafındaki derecenin N2'deki dolanım sayısı olduğunu gösterir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $c_x$ | $x$ noktasındaki sabit yol ya da ilmek | @sec:fgrp-examples |
| $\omega_n$ | $S^1$'in çevresinde $n$ kez dolanan ilmek | @sec:fgrp-examples |
| $f \simeq_p g$ | $f$ ve $g$ yolları yol homotoptur | @sec:fgrp-path-homotopy |
| $[f]$ | bir $f$ yolunun yol homotopisi sınıfı | @sec:fgrp-path-homotopy |
| $f \cdot g$ | yolların çarpımı: önce $f$, sonra $g$ | @sec:fgrp-path-homotopy |
| $\bar{f}$ | ters yol, $\bar{f}(s) = f(1 - s)$ | @sec:fgrp-path-homotopy |
| $\pi_1(X, x_0)$ | $X$'in $x_0$ noktasındaki temel grubu | @sec:fgrp-group |
| $\beta_h$ | bir $h$ yolu boyunca taban noktası değişimi | @sec:fgrp-group |
| $f_*$ | bir $f$ dönüşümünün indüklediği homomorfizma | @sec:fgrp-functor |
| $p$ | $p(x) = (\cos 2\pi x, \sin 2\pi x)$ olan $\mathbb{R} \to S^1$ dönüşümü | @sec:fgrp-circle |
| $\tilde{f}$ | $f$'nin $\mathbb{R}$'ye bir yükseltmesi | @sec:fgrp-circle |
| $\deg(f)$ | çemberdeki ya da orijini çıkarılmış düzlemdeki bir ilmeğin derecesi | @sec:fgrp-circle |
| $\sigma(u, v)$ | $u$'dan $v$'ye işaretli açı | @sec:fgrp-circle |
