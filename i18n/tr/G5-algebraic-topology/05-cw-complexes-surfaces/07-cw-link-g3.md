---
title: "Bağlantı: cins ve pürüzsüz yüzeyler"
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/07-cw-link-g3.md
source_hash: "61f7e512"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G3, $\mathbb{R}^3$'teki kompakt yüzeyleri cinslerine göre, pürüzsüz araçlarla sınıflandırır. Bu kısım o teoremi @thm:cw-classification ile karşılaştırır. Cildin geri kalanı buna bağlı değildir.

## Cins, kulplar ve kelimeler {#sec:cw-link-genus link=G3}

$\mathbb{R}^3$'te G3 anlamında kompakt ve bağlantılı bir $S$ yüzeyi, @sec:cw-surfaces anlamında kapalı bir yüzeydir. $\mathbb{R}^3$'ün bir alt uzayı olarak Hausdorff ve ikinci sayılabilirdir ve haritaları onu yerel Öklidsel yapar. G3 onu pürüzsüz eğrisel üçgenlerle üçgenler (@def:ggb-triangulation) ve @thm:ggb-triangulations-exist böyle bir üçgenlemenin var olduğunu söyler. Bu, @thm:cw-rado teoreminin pürüzsüz biçimidir.

G3 anlamında bir üçgenleme, @def:cw-polygon-word anlamında bir kelime ailesidir. Her ayrıta bir harf ve bir yön verin ve her üçgenin üç kenarını sınırı boyunca okuyun. Her ayrıt tam olarak iki üçgenin içindedir, bu yüzden her harf iki kez geçer. $W$ kelimelerin ailesi olsun. Üçgenler üç kenarlı kapalı disklerdir ve yapıştırılarak sürekli ve birebir örten bir $X_W \to S$ dönüşümü verirler. Kompakt bir uzaydan bir Hausdorff uzayı üzerine sürekli ve birebir örten bir dönüşüm bir homeomorfizmadır, bu yüzden $X_W \cong S$ olur. @def:ggb-triangulation tanımının 2. koşulu, üçgenlemeyi, @fig:cw-triangulation içindeki resmin ardından gelen paragraftaki gibi sıkı yapar.

G3, $\mathbf{N}$ Gauss dönüşümüyle yönlendirilmiş bir yüzey üzerinde çalışır. Her üçgen pozitif yönlendirilmiş sınırını taşısın. G3, ortak bir ayrıtı olan iki üçgenin bu ayrıtı zıt yönlerde geçtiğini gösterir. Demek ki $W$'nin her harfi bir kez $+1$ üssüyle ve bir kez $-1$ üssüyle geçer ve $W$ yönlendirilebilirdir. $\mathbb{R}^3$'teki kompakt bir yüzey her zaman yönlendirilebilirdir [@samelson1969]. @cor:cw-distinct-surfaces gereğince $S$, $S^2$'ye ya da bir $M_g$'ye homeomorftur. $N_h$ yüzeyleri $\mathbb{R}^3$'te bulunmaz. @fig:cw-surface-list içindeki (e) paneli bu nedenle Klein şişesini kendi içinden geçen bir tüp olarak gösterir.

İki cilt yüzeyi aynı sayıyla ölçer. G3 pürüzsüz bir üçgenleme için $\chi(S) = V - E + F$'yi tanımlar (@def:ggb-euler-characteristic) ve @thm:ggb-chi-invariant bunun üçgenlemeye ya da bir difeomorfizmaya bağlı olmadığını gösterir. $X_W \cong S$ olduğundan G3'ün sayısı $\chi(W)$'dir ve @cor:cw-distinct-surfaces buna $\chi(S)$ der. G3, $\chi(S)$'nin yalnızca sürekli olan homeomorfizmalar altında değişmediğini belirtir ve ispatı bu cilde bırakır. O ispatı @cor:cw-distinct-surfaces verir. Bu ispat homolojiye ihtiyaç duymaz: yönlendirilebilir bir $S$ için $\pi_1(S)$'nin değişmelileştirmesinin rankı $2 - \chi(S)$'dir.

G3 cinsi kulplarla tanımlar (@def:ggb-genus). $S$ yüzeyi, çıkarılmaları $2g$ delikli küreyi bırakan ayrık $g$ kulp içeriyorsa $S$'nin cinsi $g$'dir. @prop:ggb-genus-chi böyle bir $S$ için $\chi(S) = 2 - 2g$ olduğunu gösterir. Demek ki G3'ün cinsi, @sec:cw-classification kısmındaki $M_g$'nin $g$ cinsidir ve $\mathbb{R}^3$'te cinsi $g$ olan bir yüzey $M_g$'ye homeomorftur. G3 ayrıca, altı üçgenlik bir tüple, bir kulpun $\chi$'yi $2$ azalttığını sayar. Kelimelerle bu, @prop:cw-sum-words önermesidir: $c d c^{-1} d^{-1}$ bloğu iki harf ekler ve hiçbir köşe sınıfı eklemez, bu yüzden $\chi$, $2$ azalır.

@thm:ggb-classification, bu cildin ispatladığından fazlasını söyler. Bir homeomorfizmadan güçlü olan bir difeomorfizma verir. @cor:cw-distinct-surfaces sonucundan, $\mathbb{R}^3$'te aynı cinsten iki yüzey homeomorftur. Homeomorfizmayı pürüzsüz yapmak, yüzeyler üzerindeki pürüzsüz yapılar teorisini gerektirir; iki cilt de bunu vermez. Öteki yönde, @thm:cw-classification bütün kapalı yüzeyleri, pürüzsüz olmayanları ve $\mathbb{R}^3$'te bulunmayanları da kapsar.

@fig:ggb-seven-vertex içindeki yedi köşeli simit, @fig:cw-triangulation içindeki üçgenlemedir. İkisi de $7$ modülünde $\{ i, i + 1, i + 3 \}$ ve $\{ i, i + 2, i + 3 \}$ üçgenlerini kullanır. G3 bunları üçgen kafesin bir şeridi üzerinde çizer, @fig:cw-triangulation ise $a b a^{-1} b^{-1}$ karesi üzerinde çizer. $7$ olan köşe sayısı, @exr:ggb-rado1925 gereğince, simidin sıkı bir üçgenlemesi için en küçük sayıdır.
