---
title: Regüler yüzeyler manifolddur
source: content/G4-manifolds/01-smooth-manifolds/08-smf-link-g3.md
source_hash: "ba2cc6fe"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G3'ü okuyanlar pürüzsüz yüzeylerle daha önce $\mathbb{R}^3$'ün alt kümeleri olarak tanıştı. Bu kısım, onların $2$ boyutlu pürüzsüz manifold olduğunu gösterir ve yeni tanımın ne eklediğini söyler.

## Regüler yüzeyler manifolddur {#sec:smf-link-g3-surfaces link=G3}

G3, bir [[regular-surface|regüler yüzey]] $S \subseteq \mathbb{R}^3$ kavramını yerel parametrizasyonlarla tanımladı (@def:rsf-regular-surface). Her $\mathbf{p} \in S$ noktası, $\mathbb{R}^2$'nin açık bir $U$ kümesi üzerinde tanımlı, pürüzsüz bir $\mathbf{x} \colon U \to S$ dönüşümünün görüntüsünde yer alır. Bu dönüşüm, $S$'nin açık bir $\mathbf{x}(U)$ kümesi üzerine bir homeomorfizmadır. $\mathbf{x}$'in diferansiyeli her noktada birebirdir (@def:rsf-parametrization).

::: proposition prop:smf-regular-surface (Regüler yüzeyler pürüzsüz manifolddur) {lean="none: this library has not stated it yet"}
$S$ bir regüler yüzey olsun. $\mathbf{x} \colon U \to S$ parametrizasyonları için $\big( \mathbf{x}(U), \mathbf{x}^{-1} \big)$ ikilileri, $S$'nin bir pürüzsüz atlasını oluşturur. Dolayısıyla $S$ pürüzsüz bir $2$-manifolddur.
:::

::: proof
$S$, $\mathbb{R}^3$'ten gelen alt uzay topolojisine sahiptir, bu yüzden Hausdorff ve ikinci sayılabilirdir. Her $\mathbf{x}^{-1}$, $S$'nin açık $\mathbf{x}(U)$ kümesini $\mathbb{R}^2$'nin açık $U$ kümesi üzerine götüren bir homeomorfizmadır. Yani bir haritadır ve bu haritalar $S$'yi örter. Böyle iki haritanın geçiş dönüşümü $\mathbf{x}^{-1} \circ \mathbf{y}$'dir, yani parametre değişimidir. Bu dönüşüm @thm:rsf-change-of-parameters gereğince bir difeomorfizmadır. Dolayısıyla haritalar pürüzsüz uyumludur.
:::

Demek ki G3'teki her regüler yüzey pürüzsüz bir manifolddur: küreler, dönel simitler ve @prop:rsf-revolution içindeki öteki dönel yüzeyler, ayrıca @thm:rsf-level-set içindeki regüler değerlerin seviye kümeleri. $S^2$ için @prop:rsf-stereographic içindeki stereografik haritalar, @sec:smf-charts içindeki haritalardır. G3, @thm:rsf-change-of-parameters teoremini ters fonksiyon teoremiyle ispatladı, çünkü bir parametrizasyon $\mathbb{R}^3$'e giden bir dönüşüm olarak pürüzsüzdür ve $S$'yi çevreleyen uzay elimizin altındadır. Pürüzsüz bir manifoldun çevresinde uzay yoktur, bu yüzden bu uyumluluk tanımın bir parçası olur.

Yeni tanım ne ekler? Birincisi, $\mathbb{R}^3$ içinde verilmemiş uzaylar. Projektif düzlem $\mathbb{R}P^2$, @thm:smf-projective gereğince kompakt bir pürüzsüz $2$-manifolddur. Hiçbir konumda regüler yüzey değildir: Bölüm 9, her kompakt regüler yüzeyin yönlendirilebilir olduğunu gösterir ve $\mathbb{R}P^2$ yönlendirilebilir değildir. İkincisi, boyut serbesttir: $SO(3)$ ile $\mathbb{R}P^3$'ün boyutu $3$'tür ve Grassmann manifoldlarının boyutu her $k(n - k)$ değerini alır. Üçüncüsü, artık haritalar ana nesnelerdir ve G3'teki parametrizasyonlar onların tersleridir. Karşılığında G4, G3'ün yaptığı gibi bir yüzeyin normal vektörünü ya da $\mathbb{R}^3$'ten miras alınan birinci temel formu kullanamaz. Bölüm 7, onların yerine ek bir yapı olarak manifold üzerine bir Riemann metriği koyar.

::: check chk:smf-link-g3
1. G3'ün $\mathbf{x}(u, v) = (u, v, \sqrt{1 - u^2 - v^2})$ parametrizasyonuna $S^2$'nin hangi haritası karşılık gelir?
2. $z^2 = x^2 + y^2$ konisi bir regüler yüzey değildir. Tepe noktası çıkarılmış koni pürüzsüz bir manifold mudur?
:::
