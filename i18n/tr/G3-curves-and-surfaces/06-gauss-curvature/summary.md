---
title: Özet
source: content/G3-curves-and-surfaces/06-gauss-curvature/summary.md
source_hash: "acbd4507"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Gauss eğriliği $K = \det W_{\mathbf{p}} = k_1k_2$, ortalama eğrilik ise $H = \frac12\operatorname{tr} W_{\mathbf{p}} = \frac12(k_1 + k_2)$ ile verilir (@def:gcv-gauss-curvature, @def:gcv-mean-curvature). Bir haritada $K = (eg - f^2)/(EG - F^2)$ ve $H = (eG - 2fF + gE)/(2(EG - F^2))$ olur (@thm:gcv-formulas). $K$'nin işareti normale bağlı değildir ve asli eğrilikler $H \pm \sqrt{H^2 - K}$ ile bulunur (@prop:gcv-principal-from-kh).
- $z = h(u, v)$ grafiği için $K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$ olur (@prop:gcv-graph). $K > 0$ olan yerde yüzey teğet düzleminin bir tarafında kalır, $K < 0$ olan yerde ise onu keser (@thm:gcv-local-shape).
- Birim hızlı profile sahip bir dönel yüzeyde $K = -\varphi''/\varphi$ olur (@prop:gcv-revolution). Bir kuşağın $\iint K\,dA$ toplam eğriliği (@def:gcv-total-curvature) $-2\pi(\varphi'(b) - \varphi'(a))$ eder. Kürenin toplam eğriliği $4\pi$'dir. Simidin dış kısmında $4\pi$, iç kısmında $-4\pi$, tamamında ise $0$ olur (@prop:gcv-torus-total).
- $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$ eşitliği geçerlidir (@lem:gcv-normal-cross). Bu yüzden $\lvert K(\mathbf{p}) \rvert$, Gauss görüntüsünün alanının küçük bir bölgenin alanına oranının limitidir (@thm:gcv-area-ratio). Gauss'un tanımı da buydu.
- Her kompakt yüzeyde $K > 0$ olan bir nokta vardır (@thm:gcv-compact-elliptic). Bu yüzden hiçbir kompakt yüzeyde bütün noktalarda $K \le 0$ olamaz ve hiçbir kompakt yüzey minimal değildir (@cor:gcv-no-compact-nonpositive, @cor:gcv-no-compact-minimal).
- $\mathbf{x} + t\mathbf{N}$ paralel yüzeyinde (@def:gcv-parallel-surface) alan elemanı $1 - 2Ht + Kt^2$ ile çarpılır ve asli eğrilikler $k_i/(1 - tk_i)$ olur (@prop:gcv-parallel). Kompakt bir yüzeyde paralel yüzeyin alanı ve tabakanın hacmi, katsayıları $A$, $\iint H\,dA$ ve $\iint K\,dA$ olan $t$ polinomlarıdır. Bu, Steiner formülüdür (@thm:gcv-steiner).
- Bir üçgen ağında $D_i = 2\pi - \sum\theta_j$ açı eksikliğinin (@def:gcv-angle-defect), bir köşedeki üçgenlerin alanının üçte birine oranı $K$'yi yaklaşık olarak verir. Alanın gradyanı kotanjant formülüdür (@prop:gcv-cotangent) ve $\mathbf{L}_i/A_i$ değeri $2H\mathbf{N}$'yi yaklaşık olarak verir. Simidin düzenli ağlarında iki hata da $1/n^2$ gibi azalır, ama düzensiz ağlarda tek tek köşelerde azalmaları gerekmez (@alg:gcv-discrete).
