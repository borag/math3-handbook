---
title: Özet
source: content/D7-extremal-combinatorics/11-graph-limits/summary.md
source_hash: "6733d757"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Grafon, simetrik bir Borel fonksiyonu $W \colon [0, 1]^2 \to [0, 1]$'dir (@def:glim-graphon). Her $G$ çizgesi, aynı homomorfizma yoğunluklarına sahip bir $W_G$ grafonudur (@def:glim-hom-density, @prop:glim-step-density).
- Kesim normu, iki kümenin çarpımı üzerindeki integralin mutlak değerce en büyüğüdür (@def:glim-cut-norm). Basamak fonksiyonları için sonlu bir maksimumdur (@lem:glim-cut-functions). Kesim uzaklığı, noktaların en iyi yeniden düzenlemesini alır (@def:glim-cut-distance).
- Sayma lemması: $\lvert t(H, U) - t(H, W) \rvert \le e(H) \, \delta_\square(U, W)$ (@thm:glim-counting).
- Her grafon dizisinin, kesim uzaklığında yakınsayan bir alt dizisi vardır (@thm:glim-compactness). İspat, zayıf düzenlilik lemmasını (@lem:glim-weak) ve basamak fonksiyonlarından oluşan bir martingali kullanır.
- $\mathbb{G}(n, W)$ W-rastgele çizgeleri $W$'ye hemen hemen kesin yakınsar (@thm:glim-sampling). Demek ki her grafon, çizgelerin bir limitidir.
- Bütün yoğunluklar ancak ve ancak dizi kesim uzaklığında yakınsıyorsa yakınsar. Yoğunlukları aynı olan iki grafonun kesim uzaklığı 0'dır (@thm:glim-equivalence).
- Çizgeler üzerine, bir $\varepsilon$ ve bir $\delta$ içeren bir teorem, karşı örneklerin bir limiti üzerinde ispatlanabilir. Çıkarma lemması (@thm:glim-removal) ve üçgensiz çizgeler için kararlılık (@prop:glim-stability) buna örnektir. Kuazi rastgele çizgeler, limiti sabit olan çizgelerdir (@prop:glim-quasirandom).
- Bütün $W$ grafonları için $t(H, W) \ge t(K_2, W)^{e(H)}$ ise $H$ çizgesi Sidorenko özelliğine sahiptir (@def:glim-sidorenko). Ormanlar, çift döngüler ve tam iki parçalı çizgeler bu özelliğe sahiptir (@prop:glim-sidorenko-basic). Karşı tarafın tamamına komşu olan bir köşesi bulunan her iki parçalı çizge de bu özelliğe sahiptir (@thm:glim-cfs).
- Sidorenko sanısı, her iki parçalı çizgenin bu özelliğe sahip olduğunu söyler. Zorlayıcı çizge sanısı, döngü içeren iki parçalı bir çizge için eşitliğin yalnızca sabitlerde sağlandığını söyler (@def:glim-forcing, @prop:glim-forcing). Eylül 2026 tarihli, hakem denetiminden geçmemiş bir ön baskı, her iki sanının da yanlış olduğunu iddia eder (@sec:glim-status). 4-döngü için eşitlik yalnızca sabitlerde sağlanır (@exr:glim-c4-equality).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $W_G$ | $G$ çizgesinin grafonu | @sec:glim-graphons |
| $t(H, W)$, $t(H, G)$ | $H$'nin $W$ ya da $G$ içindeki homomorfizma yoğunluğu | @sec:glim-graphons |
| $d_W(x)$ | $x$ noktasının $W$ içindeki derecesi | @sec:glim-graphons |
| $\lVert U \rVert_\square$ | $U$'nun kesim normu | @sec:glim-cut-distance |
| $W^\varphi$ | $\varphi$ yeniden düzenlemesinden sonra $W$ grafonu | @sec:glim-cut-distance |
| $\delta_\square(U, W)$ | $U$ ile $W$'nin kesim uzaklığı | @sec:glim-cut-distance |
| $W_{\mathcal{P}}$ | $W$'nin $\mathcal{P}$ bölüntüsünün blokları üzerindeki ortalamaları | @sec:glim-compactness |
| $\mathbb{G}(n, W)$ | $n$ köşeli W-rastgele çizge | @sec:glim-sampling |
| $m(x)$, $\kappa(y \mid x)$ | rastgele bir ayrıtın bir ucunun yoğunluğu ve verilen $x$ için öbür ucun yoğunluğu | @sec:glim-sidorenko |
