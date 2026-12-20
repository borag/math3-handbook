---
title: Hausdorff boyutu
source: content/N10-dynamical-systems/10-chaos/08-chao-link-n6.md
source_hash: "67c5faa0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Hausdorff ölçüsü ve boyutu {#sec:chao-hausdorff link=N6}

Kutu sayma boyutu bir kümeyi tek bir büyüklükteki parçalarla örter. N6, Bölüm 13'ten gelen Hausdorff boyutu ise parçaların büyüklüğünün değişmesine izin verir ve ölçü teorisinin kullandığı boyuttur. $s \ge 0$ ve $\eta > 0$ için şunu tanımlayın:
$$ \mathcal{H}^s_\eta(X) = \inf \Bigl\{ \sum_i (\operatorname{diam} U_i)^s : X \subseteq \bigcup_i U_i , \ \operatorname{diam} U_i \le \eta \Bigr\} , $$
Burada infimum sayılabilir örtüler üzerinden alınır. Ayrıca $\mathcal{H}^s(X) = \lim_{\eta \to 0} \mathcal{H}^s_\eta(X)$ olsun. Bu, $s$ boyutlu Hausdorff ölçüsüdür. $s$ büyüdükçe $\mathcal{H}^s(X)$, tek bir değerde $\infty$'dan $0$'a sıçrar. Bu değer Hausdorff boyutu $\dim_H X$'tir.

Kenarı $\varepsilon$ olan $N(\varepsilon)$ küple yapılan bir örtü, infimumdaki örtülerden biridir ve çapları $\sqrt d \, \varepsilon$'dur. Bu yüzden $\mathcal{H}^s_\eta(X) \le N(\varepsilon) (\sqrt d\, \varepsilon)^s$ olur. Bu sayı $s > \dim_B X$ olduğunda $0$'a yakınsar. Kutu sayma boyutu var olduğunda her zaman şu eşitsizlik sağlanır:
$$ \dim_H X \le \dim_B X $$
Eşitsizlik kesin olabilir. Sayılabilir bir kümede her $s > 0$ için $\mathcal{H}^s = 0$ olur. Bu yüzden $\{ 0, 1, \frac12, \frac13, \ldots \}$ kümesinin Hausdorff boyutu $0$, kutu sayma boyutu ise $\frac12$'dir. Cantor kümesi gibi, görüntüleri ayrık olan benzerliklerin çekicisinde iki boyut aynıdır: $\dim_H C = \log 2 / \log 3$. Alt sınırın ispatı için $C$ üzerinde bir kütle dağılımı gerekir ve bunu N6 sağlar.

Bölüm 9'daki at nalı, biri kararlı, biri kararsız yönde olan iki Cantor kümesinin çarpımıdır. At nalı dönüşümü iki şeridinde afin olduğunda, her biri sabit oranlı iki parçadan kurulur. Oran bir yönde $r$, öbür yönde $q$'dur. O zaman değişmez kümenin iki boyutu da şu değere eşittir:
$$ \frac{\log 2}{\log(1/r)} + \frac{\log 2}{\log(1/q)} , $$
$r, q < \frac12$ olduğunda bu değer $2$'den küçüktür. Afin olmayan bir at nalında oranlar noktadan noktaya değişir. Boyut, bu oranların ortalamasını alan bir denklemin köküdür ve bunun için N6'nın ölçüleri gerekir.
