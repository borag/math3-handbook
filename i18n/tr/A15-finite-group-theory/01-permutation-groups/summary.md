---
title: Özet
source: content/A15-finite-group-theory/01-permutation-groups/summary.md
source_hash: "bcb779a0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Geçişli bir etki, bir nokta sabitleyeninin yan kümeleri üzerindeki etkidir. Geçişli bir $G$ grubuyla değişmeli olan permütasyonlar, $N_G(G_x)/G_x$'e izomorf olan yarı düzenli bir grup oluşturur (@prop:prim-cosets, @thm:prim-centralizer).
- $x$ noktasını içeren bloklar, $G_x$ ile $G$ arasındaki alt gruplara karşılık gelir. Demek ki bir grup ancak ve ancak nokta sabitleyenleri maksimalse ilkeldir (@thm:prim-blocks, @cor:prim-maximal).
- Normal bir alt grubun yörüngeleri bloklardır. İlkel bir grupta 1'den farklı her normal alt grup geçişlidir (@thm:prim-normal-transitive).
- Sınıfları birleştirmek, verilen iki noktayı içeren en küçük bloğu en çok $n - 1$ birleştirmeyle bulur (@alg:prim-minimal-block).
- Geçişli bir grup ancak ve ancak köşegen dışındaki her orbital çizge bağlantılıysa ilkeldir (@thm:prim-higman).
- Minimal normal bir alt grup, birbirine izomorf basit grupların çarpımıdır. İlkel bir grupta ya bir tane vardır, ya da düzenli, değişmeli olmayan ve birbirinin merkezleyeni olan iki tane vardır (@thm:prim-minimal-normal, @thm:prim-two-minimal).
- Değişmeli bir $V$ minimal normal alt grubu olan ilkel bir grup, $G_0$, $V$ üzerinde indirgenemez olmak üzere $V \rtimes G_0$'dır. Demek ki çözülebilir ilkel bir grubun derecesi bir asal kuvvetidir (@thm:prim-affine, @cor:prim-solvable).
- $\mathrm{PGL}_2(q)$ grubu $q + 1$ nokta üzerinde kesin 3 kat geçişlidir (@prop:prim-pgl2). Derecesi 4'ten büyük olan 4 kat geçişli bir grubun düzenli normal alt grubu yoktur (@thm:prim-regular-normal).
- Derecesi $n$ olan ilkel bir grup, bir 3-devir ya da $p \le n - 3$ olan bir $p$ asalı için uzunluğu $p$ olan bir devir içeriyorsa $A_n$'yi içerir (@thm:prim-jordan-three, @thm:prim-jordan-prime).
- Birkaç rastgele eleman bir grubun $A_n$'yi içerdiğini ispatlar, çünkü uzun asal devirler orada sıktır (@alg:prim-giant, @prop:prim-giant).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{Sym}(X)$ | $X$'in bütün permütasyonlarının grubu | @sec:prim-opening |
| $G_{(Y)}$ | $G$'nin, $Y$'nin her noktasını sabit bırakan elemanları | @sec:prim-opening |
| $G_{\{Y\}}$ | $G$'nin, $Y$ kümesini kendisine götüren elemanları | @sec:prim-opening |
| $\lambda_a$, $\rho_b$ | bir grubun sol ve sağ ötelemeleri | @sec:prim-actions |
| $\operatorname{Hol}(G)$ | $G$'nin holomorfu | @sec:prim-actions |
| $\Delta$ | bir orbital, yani $G$'nin sıralı nokta ikilileri üzerindeki bir yörüngesi | @sec:prim-orbitals |
| $\operatorname{Soc}(G)$ | $G$'nin kaidesi | @sec:prim-minimal-normal |
| $\mathrm{AGL}(V)$ | $V$ vektör uzayının afin dönüşümlerinin grubu | @sec:prim-minimal-normal |
| $\mathrm{PGL}_2(q)$ | $q$ elemanlı cisim üzerindeki kesirli doğrusal dönüşümlerin grubu | @sec:prim-multiple |
| $\beta(n)$ | testte uzun bir asal devri olan elemanların oranı | @sec:prim-computing |
