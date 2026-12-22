---
title: "Özet"
source: content/G5-algebraic-topology/04-covering-spaces/summary.md
source_hash: "5bb0f837"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Örtü dönüşümü, hedefindeki her noktanın düzgün örtülen bir açık komşuluğu olan bir dönüşümdür. Bağlantılı bir tabanın üzerinde bütün liflerin nokta sayısı aynıdır (@def:covr-covering, @lem:covr-sheets-constant).
- Bağlantılı bir uzaydan çıkan ve bir noktada uyuşan yükseltmeler her yerde uyuşur. Yollar ve homotopiler yükselir (@prop:covr-unique-lift, @thm:covr-homotopy-lifting, @cor:covr-path-homotopy).
- $\pi_1(X, x_0)$ grubu lif üzerinde sağdan etki eder, $p_*$ birebirdir ve görüntüsü $\tilde{x}_0$'ın $H$ sabitleyenidir; yaprak sayısı $H$'nin indeksidir. Lifin öteki noktaları $H$'nin eşleniklerini verir (@prop:covr-injective, @prop:covr-sheets, @lem:covr-conjugate).
- Yol bağlantılı ve yerel yol bağlantılı bir uzaydan çıkan bir $f$ dönüşümü, ancak ve ancak $f_* \pi_1(Y) \subseteq p_* \pi_1(\tilde{X})$ ise yükselir. Demek ki her $\mathbb{R}P^2 \to S^1$ dönüşümü sıfıra homotoptur ve iki örtü uzayı, ancak ve ancak alt grupları eşlenik ise izomorftur (@thm:covr-lifting-criterion, @prop:covr-rp2-circle, @prop:covr-isomorphic).
- Güverte grubu $N(H) / H$'dir ve örtü uzayı, ancak ve ancak $H$ normal ise normaldir (@thm:covr-deck-group).
- $G$'nin basit bağlantılı, yerel yol bağlantılı bir $Y$ uzayı üzerindeki örtü uzayı etkisi için $Y / G$'nin grubu $G$'dir. Bu, $n \ge 2$ için $\pi_1(\mathbb{R}P^n) = \mathbb{Z}/2$'yi, Klein şişesinin grubunu ve $\pi_1(L(m, r)) = \mathbb{Z}/m$'yi verir (@thm:covr-orbit, @cor:covr-rpn, @ex:covr-klein, @prop:covr-lens).
- Yol bağlantılı, yerel yol bağlantılı ve yarı yerel basit bağlantılı bir uzayın, $x_0$'dan başlayan yolların sınıflarından oluşan bir evrensel örtüsü vardır. Bağlantılı örtü uzayları, sıralama tersine dönmek üzere, $\pi_1$'in alt gruplarının eşlenik sınıflarına karşılık gelir (@thm:covr-universal, @thm:covr-classification).
- Bir çember buketinin örtü uzayları Schreier çizgeleridir ve sonlu olanlar permütasyon $k$-lileriyle verilir. Demek ki serbest bir grubun her alt grubu serbesttir ve $F_k$ içinde $n$ indeks için rankı $n (k - 1) + 1$'dir (@prop:covr-schreier, @cor:covr-permutations, @cor:covr-nielsen-schreier).
- Katlama, serbest bir grubun sonlu üreteçli alt grupları için üyeliğe ve indeksin sonluluğuna karar verir, Hall özyinelemesi ise $n$ indeksli alt grupları sayar (@prop:covr-folding, @prop:covr-hall-count).
- Örgü grubu, düzlemdeki $n$ noktanın uzayının grubudur ve ondan $S_n$ üzerine, çekirdeği saf örgü grubu olan bir homomorfizma vardır (@prop:covr-braids).
- Birim kuaterniyonlar $SO(3)$'ü iki kat örter, bu yüzden $\pi_1(SO(3)) = \mathbb{Z}/2$ olur ve bu, kemer hilesini açıklar (Kısım 4.7).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\tilde{X}$ | $X$'in bir örtü uzayı | @sec:covr-lifting |
| $p^{-1}(x)$ | $p$'nin $x$ noktasının üzerindeki lifi | @sec:covr-lifting |
| $\tilde{f}$ | bir $f$ dönüşümünün bir örtü dönüşümü boyunca yükseltmesi | @sec:covr-lifting |
| $\tilde{x} \cdot [f]$ | bir $f$ ilmeğinin $\tilde{x}$'ten başlayan yükseltmesinin bitiş noktası | @sec:covr-lifting |
| $H$ | bir örtü uzayının $p_* \pi_1(\tilde{X}, \tilde{x}_0)$ alt grubu | @sec:covr-lifting |
| $\operatorname{Deck}(\tilde{X})$ | bir örtü uzayının güverte grubu | @sec:covr-deck |
| $N(H)$ | $H$'nin $\pi_1(X, x_0)$ içindeki normalleyeni | @sec:covr-deck |
| $L(m, r)$ | mercek uzayı, yani $S^3$'ün $\mathbb{Z}/m$ ile yörünge uzayı | @sec:covr-deck |
| $W$ | Hawaii küpesi | @sec:covr-classification |
| $X_H$ | bir $H$ alt grubuna ait örtü uzayı | @sec:covr-classification |
| $X_k$ | $k$ çemberlik buket | @sec:covr-graphs |
| $\Sigma_H$ | serbest bir grubun bir $H$ alt grubunun Schreier çizgesi | @sec:covr-graphs |
| $\mathrm{Conf}_n$, $\mathrm{UConf}_n$ | düzlemin farklı noktalarından oluşan sıralı ve sırasız $n$-lilerin uzayları | @sec:covr-graphs |
| $B_n$, $P_n$ | $n$ ipli örgü grubu ve saf örgü grubu | @sec:covr-graphs |
