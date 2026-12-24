---
title: Özet
source: content/G3-curves-and-surfaces/02-global-plane-curves/summary.md
source_hash: "24bee43d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Yay uzunluğuyla parametrelenmiş bir düzlem eğrisi için $\mathbf{T}' = \kappa_s J\mathbf{T}$ olur. Burada $J$, $\pi/2$ kadar dönmedir. Her parametrede $\kappa_s = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/\lVert \boldsymbol{\gamma}' \rVert^3$ olur (@def:gpc-signed-curvature, @prop:gpc-signed-formula).
- Bir eğri boyunca sürekli bir birim vektör alanının sürekli bir açı fonksiyonu vardır ve bu fonksiyon $2\pi$'nin bir katı farkıyla tektir (@thm:gpc-lifting). Birim teğetin açısının türevi $\kappa_s$'dir ve $\kappa_s$, bir düzlem eğrisini yön koruyan rijit hareket farkıyla belirler (@prop:gpc-angle-derivative, @thm:gpc-plane-fundamental).
- Kapalı bir eğrinin dönme indeksi, açı fonksiyonunun değişiminin $2\pi$'ye bölünmesiyle bulunur. Bu bir tam sayıdır, $\frac{1}{2\pi}\int_0^L \kappa_s\,ds$ değerine eşittir ve regüler homotopi altında değişmez (@thm:gpc-rotation-integer, @prop:gpc-homotopy-invariant). Whitney-Graustein teoremi gereğince regüler homotopinin tek değişmezi budur (@thm:gpc-whitney-graustein).
- Basit kapalı bir eğrinin dönme indeksi $\pm 1$'dir (@thm:gpc-hopf). Köşeli eğrilerde $\kappa_s$'nin integrali ile dış açıların toplamı $\pm 2\pi$ eder (@thm:gpc-hopf-piecewise).
- Basit kapalı bir eğri, ancak ve ancak $\kappa_s$ işaret değiştirmiyorsa dışbükeydir (@thm:gpc-convex). Kapalı bir uzay eğrisinin toplam eğriliği en az $2\pi$'dir ve eşitlik düzlemdeki dışbükey eğrilerde sağlanır (@thm:gpc-fenchel). Düğümlü bir eğrinin toplam eğriliği $4\pi$'den büyüktür (@thm:gpc-fary-milnor).
- Uzunluğu $L$ olan basit kapalı bir eğri, $A \le L^2/4\pi$ olan bir alanı sınırlar. Eşitlik yalnızca çemberde sağlanır (@thm:gpc-isoperimetric). $n$ kenarlı düzgün çokgenin oranı $\pi/(n\tan(\pi/n))$'dir ve bu oran artarak $1$'e yakınsar (@prop:gpc-polygons).
- $C^3$ sınıfından bir ovalin en az dört tepe noktası vardır. Bunlar $\kappa_s' = 0$ olan noktalardır (@thm:gpc-four-vertex). Çember üzerinde, en az iki yerel maksimumu ve iki yerel minimumu olan her sürekli fonksiyon, basit kapalı bir eğrinin eğriliğidir (@thm:gpc-dahlberg).
- Örneklenen noktalar dönme açılarını, bir dönme indeksini, bir alanı ve bir izoperimetrik oranı verir. Eğri iki örnek arasında $\pi$ ya da daha fazla dönerse indeks yanlış çıkar (@alg:gpc-angle, @alg:gpc-rotation-index, @alg:gpc-isoperimetric).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\kappa_{s}(s)$ | bir düzlem eğrisinin $s$ parametresindeki işaretli eğriliği | @sec:gpc-signed |
| $\theta(s)$ | bir düzlem eğrisinin birim teğetinin bir açı fonksiyonu | @sec:gpc-signed |
