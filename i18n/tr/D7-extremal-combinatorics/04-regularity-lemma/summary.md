---
title: Özet
source: content/D7-extremal-combinatorics/04-regularity-lemma/summary.md
source_hash: "b0d9f61f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $(A, B)$ ikilisi, köşelerin en az $\varepsilon$ oranındaki kısmını içeren bütün $X \subseteq A$ ve $Y \subseteq B$ kümeleri için $\lvert d(X, Y) - d(A, B) \rvert \le \varepsilon$ ise $\varepsilon$-düzenlidir (@def:szrl-regular-pair).
- $\varepsilon$-düzenli bir ikilinin büyük parçaları, daha zayıf bir parametreyle ve neredeyse aynı yoğunlukla düzenlidir (@lem:szrl-slicing). $A$'nın hemen hemen bütün köşelerinin her büyük $Y \subseteq B$ kümesindeki komşu sayısı tipiktir (@lem:szrl-degrees).
- Bir bölüntünün enerjisi $[0, 1]$ aralığındadır ve inceltme altında azalmaz (@lem:szrl-energy-pair). $k$ parçaya ayıran ve $\varepsilon$-düzenli olmayan bir bölüntünün, en çok $k \, 2^{k+1}$ parçalı ve enerjisi $\varepsilon^5$'ten daha fazla artmış bir inceltmesi vardır (@lem:szrl-energy-boost).
- Szemerédi düzenlilik lemması: en çok $m_0$ parçalı her bölüntünün, en çok $M(\varepsilon, m_0)$ parçalı $\varepsilon$-düzenli bir inceltmesi vardır (@thm:szrl-regularity). Lemmanın eşit parçalı bir biçimi de vardır (@thm:szrl-equitable, @cor:szrl-equitable-weights).
- İndirgenmiş çizge, yoğunluğu en az $\delta$ olan düzenli ikilileri tutar. Çizgenin yalnızca az sayıda ayrıtı kaybolur (@prop:szrl-cleaning).
- İspat, yüksekliği yaklaşık $\varepsilon^{-5}$ olan bir ikiler kulesi verir (@prop:szrl-tower) ve bir kule gereklidir. Yarı çizge için az sayıda parçaya ayıran ve yalnızca düzenli ikilileri olan hiçbir bölüntü yoktur (@prop:szrl-half-graph).
- Zayıf düzenlilik lemması en çok $4^{1/\varepsilon^2}$ parça gerektirir ve bütün $e(X, Y)$ sayılarını en çok $\varepsilon n^2$ hatayla verir (@thm:szrl-weak). En çok $\frac{1}{\varepsilon^2}$ dikdörtgenin bir toplamı da aynı işi görür (@prop:szrl-rectangles).
- $2e(G_n) = pn^2 + o(n^2)$ olan çizgeler için beş özellik denktir: küçük diskrepans ile alt çizge sayılarının, 4-döngü sayısının, ortak komşu sayılarının ve özdeğerlerin doğru değerleri (@thm:szrl-quasirandom). Paley çizgeleri bu özellikleri taşır (@prop:szrl-paley).
- Ortak komşu sayıları, bir ikilinin düzenli olduğunu gösterir ya da daha zayıf bir parametreyle bir tanık verir (@prop:szrl-codegree-test). Bu, lemmayı bir algoritmaya dönüştürür (@alg:szrl-partition).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $e(A, B)$ | $a \in A$, $b \in B$ olan ve ayrıt olan $(a, b)$ ikililerinin sayısı | @sec:szrl-regular-pairs |
| $d(A, B)$ | $(A, B)$ ikilisinin yoğunluğu | @sec:szrl-regular-pairs |
| $N(v)$ | $v$ köşesinin komşularının kümesi | @sec:szrl-regular-pairs |
| $q(\mathcal{P})$ | bir bölüntünün enerjisi | @sec:szrl-energy |
| $t(j)$ | kule fonksiyonu, $t(0) = 1$ ve $t(j + 1) = 2^{t(j)}$ | @sec:szrl-bounds |
| $e_{\mathcal{P}}(X, Y)$ | bir bölüntünün öngördüğü $e(X, Y)$ sayısı | @sec:szrl-weak |
| $\hom(H, G)$ | $H$'den $G$'ye giden ve ayrıtları ayrıtlara götüren dönüşümlerin sayısı | @sec:szrl-quasirandom |
| $\sigma(A, B)$ | ortak komşu sayılarının sapmalarının toplamı | @sec:szrl-computing |
