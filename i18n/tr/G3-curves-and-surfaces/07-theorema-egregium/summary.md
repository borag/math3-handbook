---
title: Özet
source: content/G3-curves-and-surfaces/07-theorema-egregium/summary.md
source_hash: "a7e414f3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Bir haritanın $\mathbf{x}_u$, $\mathbf{x}_v$, $\mathbf{N}$ çatısının türevleri, @eq:egr-frame ve @eq:gmap-weingarten ile verilen Gauss-Weingarten denklemleriyle belirlenir. Teğet katsayılar, $\Gamma^k_{ij}$ ile gösterilen Christoffel sembolleridir (@def:egr-christoffel). Bunlar, $E$, $F$, $G$ matrisiyle yazılan üç doğrusal denklem sistemini çözer, bu yüzden yalnızca birinci temel forma bağlıdır (@prop:egr-christoffel-formulas).
- $\mathbf{x}$'in karışık üçüncü türevlerinin eşitliği iki çeşit denklem verir. Gauss denklemi $-EK$ ifadesini semboller ve onların türevleriyle yazar (@thm:egr-gauss-equation). İki Codazzi-Mainardi denklemi $e$, $f$, $g$ bakımından doğrusaldır (@thm:egr-codazzi). Altı fonksiyonun çoğu seçimi bu denklemleri sağlamaz (@ex:egr-not-compatible).
- Theorema Egregium: $K$ yalnızca $E$, $F$, $G$ ve onların türevlerine bağlıdır, bu yüzden her yerel izometri onu korur (@thm:egr-theorema-egregium). Brioschi formülü $K$'yi iki $3 \times 3$ determinantın farkı olarak yazar (@thm:egr-brioschi). $F = 0$ için ve izotermal koordinatlar için formül @eq:egr-orthogonal ve $K = -\Delta(\log\lambda)/(2\lambda)$ biçimine gelir (@thm:egr-isothermal). Kayan noktalı sayılarda ikinci farklar için en iyi adım $\varepsilon^{1/4}$ civarındadır (@alg:egr-brioschi).
- Bir kürenin hiçbir açık kümesi düzleme yerel olarak izometrik değildir, bu yüzden Dünya'nın uzunlukları koruyan bir haritası yoktur (@prop:egr-no-map). Bükülmüş bir kâğıtta $K = 0$ olur, bu yüzden bir noktada iki doğrultuda eğrilemez (@ex:egr-pizza). Ortalama eğrilik içsel değildir. Karşılıklı noktalarda eğriliğin eşit olması iki yüzeyi izometrik yapmaz (@prop:egr-same-k-not-isometric).
- Bonnet teoremi: Gauss denklemini ve Codazzi-Mainardi denklemlerini sağlayan altı fonksiyon, yerel olarak bir yüzeyin formlarıdır (@thm:egr-bonnet). Yol bağlantılı bir küme üzerinde bu fonksiyonlar yüzeyi, @eq:egr-frame-system doğrusal sisteminin çözümünün tekliği sayesinde, bir rijit hareket farkıyla belirler (@thm:egr-bonnet-unique).
- Her yerel izometrinin koruduğu bir niceliğe içsel denir (@def:egr-intrinsic). Uzunluklar, açılar, alanlar, Christoffel sembolleri ve $K$ içseldir; normal, ikinci form, $k_1$, $k_2$ ve $H$ içsel değildir (@ex:egr-sorting). Soyut yüzey, $E$, $F$, $G$ metriğiyle verilmiş bir açık kümedir ve uzaya hiçbir dönüşümü yoktur (@def:egr-abstract-metric). $(du^2 + dv^2)/v^2$ ile verilen yarı düzlemde $K = -1$ olur ve uzaydaki hiçbir regüler yüzey düz simide izometrik değildir (@ex:egr-half-plane, @ex:egr-flat-torus).
