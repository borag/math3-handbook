---
title: "Tanımlanabilir bir küme ne kadar büyüktür?"
source: content/F8-model-theory/10-morley-rank/01-morr-opening.md
source_hash: "c9c580a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{M}$ bir yapı olsun. Bazı sonsuz tanımlanabilir kümeler başkalarından büyüktür, ama kardinal olarak büyüklük bunu görmez: $\mathbb{C}$ üzerinde bir doğrunun da bir düzlemin de $2^{\aleph_0}$ noktası vardır. Tanımlanabilir kümelerin kendilerini kullanan bir büyüklük ölçüsü arıyoruz.

Boş dille ve sonsuz bir $M$ kümesiyle başlayın. Tanımlanabilir alt kümeleri, sonlu kümeler ve onların tümleyenleri, yani sonlu tümleyenli kümelerdir (@thm:dfn-automorphism teoremini, $M$'nin parametreleri sabit bırakan permütasyonlarıyla kullanın). Demek ki $M$'nin boş olmayan sonsuz sayıda ayrık tanımlanabilir alt kümesi vardır; örneğin noktaları. Ama $M$'nin sonsuz iki tanımlanabilir alt kümesi her zaman kesişir. $M^2$ içinde daha çok yer vardır. $a \in M$ için $\{a\} \times M$ sütunları, sonsuz sayıda ayrık ve sonsuz tanımlanabilir kümedir.

Bu bir kural akla getirir. Boş olmayan bir kümenin büyüklüğü en az $0$'dır deyin. $X$, büyüklüğü en az $n$ olan sonsuz sayıda ayrık tanımlanabilir küme içeriyorsa $X$'in büyüklüğü en az $n + 1$'dir deyin. O zaman $M$'nin büyüklüğü en az $1$'dir, ama en az $2$ değildir; $M^2$'nin büyüklüğü ise en az $2$'dir.

::: example ex:morr-opening-plane (Noktalar, eğriler ve düzlem)
$\mathbb{C}$ cisminde çalışalım. Bir nokta, boş olmayan tek bir küme içerir, dolayısıyla kurala göre büyüklüğü $0$'dır. $\mathbb{C}$ doğrusu sonsuzdur, dolayısıyla büyüklüğü en az $1$'dir. Bölüm 5'in ispatladığı gibi, $\mathbb{C}$'nin tanımlanabilir alt kümeleri sonlu ya da sonlu tümleyenlidir. Sonlu tümleyenli iki küme kesişir, dolayısıyla $\mathbb{C}$'nin büyüklüğü en az $2$ değildir.

$C_0 = \{(x, y) : y = x^2\}$ parabolü, $\mathbb{C}$'nin tanımlanabilir ve birebir $x \mapsto (x, x^2)$ dönüşümü altındaki görüntüsüdür. Bu dönüşüm tanımlanabilir alt kümeleri tanımlanabilir alt kümelere, ayrık kümeleri ayrık kümelere götürür. Demek ki parabolün büyüklüğü doğrununkiyle aynıdır.
$$ C_c = \{(x, y) : y = x^2 + c\} \qquad (c \in \mathbb{C}) $$
eğrileri ayrıktır, çünkü nokta $c = y - x^2$'yi belirler. Demek ki düzlemin büyüklüğü en az $2$'dir. Kısım 10.2, büyüklüğünün en az $3$ olmadığını gösterir.
:::

Kuralda iki şey ters gidebilir ve ikisinin de bir çaresi vardır.

*Kural yalnızca modeldeki parametreleri görür.* $E$, $M$ üzerinde, her $n \geq 1$ için büyüklüğü $n$ olan tam olarak bir sınıfı olan ve başka sınıfı olmayan bir denklik bağıntısı olsun. Kısım 10.5, $M$'nin her tanımlanabilir alt kümesinin sonlu ya da sonlu tümleyenli olduğunu gösterir, dolayısıyla kural $M$'nin büyüklüğünün en az $2$ olduğunu vermez. Ama $M$'nin sonsuz bir sınıfı olan bir elemanter genişlemesi vardır. Bu sınıfın ve tümleyeninin ikisi de sonsuzdur. Çare, yeterince elemanı olan bir modelde, yani $\aleph_0$-doygun bir modelde saymaktır.

*Kural hiç sona ermeyebilir.* $(\mathbb{Q}, <)$ içinde $(0, 1)$ aralığı, $n \geq 1$ için ayrık $(\frac{1}{n+1}, \frac{1}{n})$ aralıklarını içerir. Bunların her biri yine sonsuz sayıda ayrık aralık içerir ve bu böyle sürer. Demek ki $(0, 1)$'in büyüklüğü her $n$ için en az $n$'dir. Büyüklüğü her $n$ için en az $n$ olan, ama parçaları, doğal sayılardan daha çok adımdan sonra, sona eren kümeler de vardır. Çare, [[ordinal|ordinallerle]] saymak ve hiçbir ordinal yetmiyorsa $\infty$ demektir.

::: check chk:morr-opening

1. $M$ boş dilde sonsuz bir küme olsun. $M^3$'ün, her birinin büyüklüğü kurala göre en az $2$ olan sonsuz sayıda ayrık tanımlanabilir alt kümesini bulun.
2. $\mathbb{C}^2$ içindeki $x^2 + y^2 = 1$ çemberinin büyüklüğünün en az $1$ olduğunu kuralla gösterin ve çemberden $\mathbb{C} \setminus \{0\}$'a tanımlanabilir, birebir örten bir dönüşüm bulun.
3. $E$, $M$ üzerinde, sonsuz sayıda sınıfı olan ve bütün sınıfları sonsuz olan bir denklik bağıntısı olsun. $M$'nin büyüklüğünün en az $2$ olduğunu gösterin.
:::
