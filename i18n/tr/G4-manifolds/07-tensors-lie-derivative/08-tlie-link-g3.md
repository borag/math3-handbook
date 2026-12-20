---
title: G3'ün birinci temel formu
source: content/G4-manifolds/07-tensors-lie-derivative/08-tlie-link-g3.md
source_hash: "68f78e59"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3, uzaydaki bir yüzey üzerinde uzunlukları, açıları ve alanları birinci temel formuyla ölçtü ve Gauss eğriliğinin yalnızca bu forma bağlı olduğunu ispatladı. Bu kısım, bu sonuçları @sec:tlie-metrics kısmındaki indüklenmiş metrik hakkında ifadeler olarak okur.

## Birinci temel form indüklenmiş metriktir {#sec:tlie-link-g3-form link=G3}

$S$ bir regüler yüzey olsun. G3, $\mathbf{p}$ noktasındaki [[first-fundamental-form|birinci temel formu]], $\mathbb{R}^3$'ün standart iç çarpımının teğet düzleme kısıtlanışı olarak tanımladı (@def:ffm-first-fundamental-form). Bu, $S$ yüzeyine gömülü bir $2$-manifold olarak bakıldığında @prop:tlie-induced-metric içindeki indüklenmiş metriktir. Bir $\mathbf{x}$ parametrizasyonu için $E$, $F$ ve $G$ katsayıları, @eq:tlie-induced-components gereğince, $\mathbf{x}^* \bar{g}$ metriğinin $(u, v)$ koordinatlarındaki $g_{11}$, $g_{12}$ ve $g_{22}$ bileşenleridir. Klasik $ds^2 = E \, du^2 + 2F \, du \, dv + G \, dv^2$ gösterimi, @eq:tlie-metric-components eşitliğinin @eq:tlie-symmetric-product içindeki simetrik çarpımlarla yazılmış hâlidir. @eq:ffm-sphere içindeki kürenin katsayıları, boylam ve enlem haritasında $\cos^2\varphi \, d\theta^2 + d\varphi^2$ yuvarlak metriğidir. G3 stereografik biçimi de @eq:tlie-round-metric ile zaten vermişti.

[[isometry-of-surfaces|Yüzeylerin izometrisi]] (@def:ffm-isometry), diferansiyeli iç çarpımı koruyan bir difeomorfizmadır. Bu, iki indüklenmiş metrik için @def:tlie-isometry anlamında Riemann manifoldlarının bir izometrisidir. Bir [[local-isometry|yerel izometri]] (@def:ffm-local-isometry), $F^* \bar{g}_{\bar S} = g_S$ koşulunu sağlayan ve bire bir olması gerekmeyen pürüzsüz bir $F$ dönüşümüdür. @thm:ffm-isometry-criterion, iki haritanın $E$, $F$ ve $G$ değerleri aynıysa dönüşümün yerel izometri olduğunu söyler. Bu bölümün diliyle, iki harita @eq:tlie-pullback-tensor gereğince iki metriği $U$ üzerinde aynı tensör alanına geri çeker.

## Metrikten eğrilik {#sec:tlie-link-g3-curvature link=G3}

[[theorema-egregium|Theorema Egregium]] (@thm:egr-theorema-egregium), [[gauss-curvature|Gauss eğriliğini]] $E$, $F$, $G$ ve bunların türevlerinden hesaplar. Formül, yüzeyin uzaydaki konumunu kullanmaz. Bu yüzden bir $2$-manifold üzerindeki her Riemann metriği için bir $K$ fonksiyonu tanımlar ve izometriler bu fonksiyonu korur. G3, ilk adımı @def:egr-abstract-metric içindeki [[abstract-surface-metric|soyut yüzey]] ile attı: bu, bir metrik verilmiş, $\mathbb{R}^2$'nin bir açık kümesidir. Bir Riemann $2$-manifoldu ise böyle kümelerin, metriği koruyan koordinat değişimleriyle yapıştırılmasından oluşan bir uzaydır.

@ex:egr-flat-torus içindeki düz simit, karşılıklı kenarları yapıştırılmış ve $du^2 + dv^2$ metriğini taşıyan $[0, 1]^2$ karesidir. @eq:tlie-flat-torus içindeki düz simit, bu simidin her yönde $2\pi$ çarpanıyla ölçeklenmiş hâlidir. G3, bunun $\mathbb{R}^3$ içindeki bir yüzeye izometrik olmadığını gösterdi. Burada ise indüklenmiş metrikle $\mathbb{R}^4$ içine gömülü bir altmanifolddur. @ex:tlie-killing-tori örneğinin ispatı Theorema Egregium'u dönel simit için kullandı. @exr:tlie-tori-not-isometric alıştırması da iki metriği birbirinden ayırmak için onu kullanır.

G8, herhangi bir boyuttaki bir Riemann manifoldunun eğriliğini geodezikler, Levi-Civita koneksiyonu ve eğrilik tensörüyle geliştirir. G3'ün Gauss eğriliği, boyutun $2$ olduğu durumdur.
