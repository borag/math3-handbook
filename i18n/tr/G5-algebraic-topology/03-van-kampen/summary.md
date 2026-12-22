---
title: "Özet"
source: content/G5-algebraic-topology/03-van-kampen/summary.md
source_hash: "74ea6c35"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Değişmeli bir gruba giden bir homomorfizma $a b$'yi $b a$'dan ayıramaz, bu yüzden sekiz şeklinin grubu yeni bir araç gerektirir (@sec:svk-examples).
- Grupların serbest çarpımı indirgenmiş kelimelerin grubudur ve onların koçarpımıdır (@prop:svk-reduced-words, @thm:svk-free-product-universal, @alg:svk-reduce). Birleştirilmiş çarpım, onun $i_1(h) = i_2(h)$ bağıntılarına göre bölümüdür ve sunumu çarpanların sunumlarından gelir (@prop:svk-amalgam-presentation).
- $\mathbb{Z}/2 \ast \mathbb{Z}/2$ sonsuz dihedral gruptur ve $\langle x, y \mid x^2 = y^3 \rangle$'ten $\mathbb{Z}/2 \ast \mathbb{Z}/3$ üzerine ve $S_3$ üzerine homomorfizmalar vardır (@ex:svk-infinite-dihedral, @ex:svk-amalgam-23).
- İkili kesişimleri yol bağlantılı olan, açık ve yol bağlantılı kümelerden oluşan bir örtü alın. Parçaların grupları birleşimin grubunu üretir ve üçlü kesişimler de yol bağlantılıysa bağıntılar yalnızca kesişimlerden gelir (@thm:svk-van-kampen).
- Bir kama toplamının grubu grupların serbest çarpımıdır, dolayısıyla $\pi_1(S^1 \vee S^1) = F_2$ ve $a b \neq b a$ olur (@prop:svk-wedge, @ex:svk-figure-eight).
- Bağlantılı bir çizgenin grubu, bir maksimal ağacın dışındaki ayrıtlar üzerinde serbesttir ve sonlu bir çizge için rankı $E - V + 1$'dir (@lem:svk-maximal-tree, @thm:svk-graph-free, @cor:svk-graph-rank).
- Bir ilmek boyunca bir disk yapıştırmak ilmeğin sınıfını aşikâr yapar, boyutu $3$ ve daha büyük olan hücreler hiçbir şeyi değiştirmez ve her grup $2$ boyutlu bir uzayın grubudur (@thm:svk-attach-cell, @prop:svk-higher-cells, @thm:svk-every-group).
- Köşeleri tek bir sınıf oluşturan bir çokgenin grubunun üreteçleri harflerdir ve tek bağıntısı kelimedir (@lem:svk-polygon). Bu, simidin, $\mathbb{R}P^2$'nin, Klein şişesinin ve $M_g$ ile $N_h$ yüzeylerinin gruplarını verir; $a b a b$ karesi ise dikkat ister (@prop:svk-surfaces).
- Sunumla verilen bir grubun değişmelileştirmesi üs matrisinin Smith biçiminden gelir ve yüzeyleri birbirinden ayırır (@lem:svk-abelianize, @alg:svk-abelianize, @cor:svk-abelianization-distinguishes).
- Yuvarlak bir çemberin tümleyeninin grubu $\mathbb{Z}$'dir, yonca düğümünün tümleyeninin grubu ise değişmeli olmayan $\langle x, y \mid x^2 = y^3 \rangle$'tür, dolayısıyla yonca düğümü düğümlüdür (@prop:svk-circle-complement, @prop:svk-trefoil).
- Teorem, $\pi_1$'in uzayların bu ileri itmelerini grupların ileri itmelerine çevirdiğini söyler; bölümün son kısmının gösterdiği gibi, grupoitlerle bağlantılı olmayan kesişimleri de kapsar.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $F(S)$, $F_n$ | bir $S$ kümesi üzerindeki ve $n$ harf üzerindeki serbest grup | @sec:svk-examples |
| $G \ast H$ | iki grubun serbest çarpımı | @sec:svk-free-product |
| $\iota_\alpha$ | $G_\alpha$'nın serbest çarpıma içerme dönüşümü | @sec:svk-free-product |
| $D_\infty$ | sonsuz dihedral grup | @sec:svk-free-product |
| $G_1 \ast_H G_2$ | iki grubun $H$ üzerindeki birleştirilmiş serbest çarpımı | @sec:svk-free-product |
| $\Phi$ | $\pi_1(U_\alpha)$'ların serbest çarpımından $\pi_1(X)$'e giden homomorfizma | @sec:svk-theorem |
| $\gamma_e$ | bir çizgenin, bir maksimal ağacın dışındaki bir $e$ ayrıtından geçen ilmeği | @sec:svk-graphs |
| $\varphi_w$ | bir $w$ kelimesinin bir çember buketindeki ilmeği | @sec:svk-cells |
| $[a, b]$ | $a b a^{-1} b^{-1}$ komütatörü | @sec:svk-surfaces |
| $M_g$ | $[a_1, b_1] \cdots [a_g, b_g]$ kelimesinin, cinsi $g$ olan yönlendirilebilir kapalı yüzeyi | @sec:svk-surfaces |
| $N_h$ | $a_1^2 \cdots a_h^2$ kelimesinin, cinsi $h$ olan yönlendirilemez kapalı yüzeyi | @sec:svk-surfaces |
| $e_s(r)$ | $s$ harfinin $r$ kelimesindeki üs toplamı | @sec:svk-surfaces |
