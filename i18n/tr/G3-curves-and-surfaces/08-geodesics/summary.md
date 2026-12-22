---
title: Özet
source: content/G3-curves-and-surfaces/08-geodesics/summary.md
source_hash: "c9d7e04b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir eğri boyunca bir teğet alanın kovaryant türevi $D\mathbf{w}/dt$, $\mathbf{w}'$ vektörünün teğet kısmıdır (@def:geo-covariant-derivative). Bir haritada yalnızca Christoffel sembolleri gerekir, bu yüzden içseldir (@thm:geo-covariant-intrinsic). $D\mathbf{w}/dt = \mathbf{0}$ olan bir alan paraleldir ve bir eğri boyunca paralel taşıma, teğet düzlemler arasında doğrusal bir izometridir (@def:geo-parallel-transport, @thm:geo-transport-isometry). Bir enlem çemberi boyunca her vektörü $-2\pi\sin v_0$ kadar döndürür (@ex:geo-transport-latitude).
- Bir yüzey üzerindeki birim hızlı bir eğrinin eğrilik vektörü $\kappa\mathbf{n} = k_n\mathbf{N} + \kappa_g\,\mathbf{N} \times \mathbf{T}$ biçiminde ayrışır (@thm:geo-curvature-split). Jeodezik eğrilik $\kappa_g$ içseldir (@def:geo-geodesic-curvature) ve ortogonal bir haritada Liouville formülü onu verir (@thm:geo-liouville).
- Jeodezik, $D\boldsymbol{\gamma}'/dt = \mathbf{0}$ olan bir eğridir (@def:geo-geodesic). Sabit hıza ve $\kappa_g = 0$ değerine sahiptir (@prop:geo-constant-speed). Bir haritada @eq:geo-equations ile verilen jeodezik denklemlerini sağlar (@prop:geo-equations). Her nokta ve hız için, verilerine pürüzsüz biçimde bağlı, tek bir maksimal jeodezik vardır (@thm:geo-existence). Kürenin jeodezikleri büyük çemberlerdir, silindirin jeodezikleri ise helisler, çemberler ve doğrulardır (@prop:geo-sphere, @prop:geo-cylinder).
- Bir dönel yüzeyde, birim hızlı her jeodezik boyunca $r\cos\theta$ sabittir (@thm:geo-clairaut). Bu, jeodeziği $r \ge \lvert c \rvert$ bölgesinde tutar ve denklemlerini bir integral hesabına indirger. Simit üzerinde jeodezikleri, deliğin içinden dolanan jeodezikler ve dış kısımda salınan jeodezikler olarak ayırır.
- Üstel dönüşüm $\exp_{\mathbf{p}}(\mathbf{w}) = \boldsymbol{\gamma}_{\mathbf{w}}(1)$, $T_{\mathbf{p}}S$ içindeki küçük bir diskten bir normal komşuluk üzerine bir difeomorfizmadır (@def:geo-exponential-map, @thm:geo-exp-diffeo). Jeodezik kutupsal koordinatlarda, Gauss lemması gereğince $E = 1$ ve $F = 0$ olur (@def:geo-polar-coordinates, @thm:geo-gauss-lemma).
- Bir normal komşulukta en kısa eğriler yalnızca radyal jeodeziklerdir (@thm:geo-locally-shortest). Uzunluğun birinci varyasyonu, sabit hızlı her en kısa eğrinin bir jeodezik olduğunu gösterir (@thm:geo-first-variation, @prop:geo-shortest-is-geodesic).
- Kutupsal koordinatlarda $g = \sqrt{G}$, $g(0) = 0$ ve $g_\rho(0) = 1$ ile $g_{\rho\rho} + Kg = 0$ Jacobi denklemini sağlar (@thm:geo-jacobi-polar). Böylece $r$ yarıçaplı jeodezik çemberin uzunluğu $2\pi r - \frac{\pi}{3}K(\mathbf{p})r^3 + O(r^4)$ olur (@thm:geo-circumference) ve $K = 0$ olan bir yüzey, düzleme yerel olarak izometriktir (@cor:geo-flat).
- Runge-Kutta yöntemi jeodezikleri ve paralel taşımayı hesaplar, başlangıç hızı üzerinde uygulanan Newton yöntemi ise iki nokta arasındaki bir jeodeziği bulur (@alg:geo-integrate, @alg:geo-shooting, @alg:geo-transport).
