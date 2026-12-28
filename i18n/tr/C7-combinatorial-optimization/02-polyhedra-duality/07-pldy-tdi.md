---
title: Tümüyle dual tam sayılı sistemler
source: content/C7-combinatorial-optimization/02-polyhedra-duality/07-pldy-tdi.md
source_hash: "2bdd2728"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$x_1 + x_2 \le 1$, $x_1 - x_2 \le 1$, $-x_1 \le 0$ üçgenine dönün. Köşeleri tam sayı noktalarıdır. $x_1$'i maksimize edin: değer, $(1, 0)$'da 1'dir. Şimdi bu değeri dual ile ispatlayın. Şunları sağlayan bir $y \ge 0$ gerekir:
$$ y_1 + y_2 - y_3 = 1, \qquad y_1 - y_2 = 0, \qquad y_1 + y_2 = 1 . $$
Tek çözüm $y = (1/2, 1/2, 0)$'dır. Demek ki primal programın tam sayılı bir çözümü vardır, dualin ise yoktur. Gereksiz $x_1 \le 1$ satırını ekleyin. Üçgen aynı kalır ve artık tam sayılı bir dual çözüm vardır: yeni satırı bir kez alın.

## Tanım

::: definition def:pldy-tdi (Tümüyle dual tam sayılı)
$A$ ve $b$ rasyonel olsun. $Ax \le b$ sistemi şu koşulu sağlıyorsa bir **tümüyle dual tam sayılı sistem**dir (totally dual integral): $\max \{cx : Ax \le b\}$'nin sonlu olduğu her tam sayılı $c$ satırı için
$$ \min \{yb : y \ge 0, \ yA = c\} $$
dual programının tam sayılı bir optimal $y$ çözümü vardır.
:::

Tümüyle dual tam sayılı yerine TDI yazarız. Çözümü olmayan bir sistem TDI'dır, çünkü hiçbir maksimum sonlu değildir. Öbür satırlar Kısım 2.3'teki gibi okunur: bir denklem $\le$ işaretli iki satırdır ve $x_j \ge 0$, $-x_j \le 0$ satırıdır. Tam sayılı bir matris için $-x_j \le 0$ satırlarının $v_j$ çarpanlarını dışarıda bırakabiliriz. Bunlar $v = yA - c$'dir, dolayısıyla öbür çarpanlar tam sayıysa bunlar da tam sayıdır.

::: theorem thm:pldy-tdi (Tümüyle dual tam sayılı bir sistem, tam sayılı bir çokyüzlü verir) {lean="none: not in Mathlib"}
$A$ rasyonel bir matris ve $b$ *tam sayılı* bir sütun olsun. $Ax \le b$ sistemi tümüyle dual tam sayılıysa $P = \{x : Ax \le b\}$ çokyüzlüsü tam sayılıdır.
:::

::: proof
$c$, $cx$'in $P$ üzerindeki maksimumunun sonlu olduğu tam sayılı bir satır olsun. Dualite gereğince maksimum $\min \{yb : y \ge 0, yA = c\}$'ye eşittir. Varsayım gereğince tam sayılı bir optimal $y$ çözümü vardır. Demek ki maksimum $yb$'dir, yani tam sayıların çarpımlarının bir toplamıdır. Şimdi @thm:pldy-edmonds-giles, $P$'nin tam sayılı olduğunu söyler.
:::

Sağ taraf tam sayılı olmalıdır. $\mathbb{R}^1$'de tek satırı $x_1 \le 1/2$ olan sistem TDI'dır: $cx_1$'in maksimumu yalnızca $c \ge 0$ için sonludur ve $y = c$ dual çözümdür. Çokyüzlüsü tam sayılı değildir.

Teorem tam sayılı köşelerden fazlasını verir. $A$, $b$ ve $c$ tam sayılı, $Ax \le b$ TDI ve maksimum sonlu olsun. O zaman şu geçerlidir:
$$ \max \{cx : Ax \le b, \ x \in \mathbb{Z}^n\} = \min \{yb : y \ge 0, \ yA = c, \ y \in \mathbb{Z}^m\} . $$ {#eq:pldy-integer-min-max}
İki taraf da artık tam sayı vektörleri hakkında birer problemdir. *Kombinatoryal bir min-maks teoremi, sık sık bir sistemin TDI olduğu önermesidir.* Böyle bir çift, en büyük akış ile en küçük kesimdir. Bir başkası, iki parçalı bir çizgede en büyük eşleme ile en küçük köşe örtüsüdür.

## Sistemin bir özelliği

Üçgen, TDI'nın çokyüzlünün bir özelliği olmadığını gösterir. Sıradaki önerme neyin belirleyici olduğunu söyler: bir minimal yüzde sıkı olan satırlar. C4'teki gibi, bazı vektörlerin $\operatorname{cone}$'u, bunların negatif olmayan çarpanlarla toplamlarının kümesidir.

::: proposition prop:pldy-tdi-cones (Minimal yüzlerdeki konilerle test) {lean="none: not in Mathlib"}
$A$ ve $b$ rasyonel olsun. $P = \{x : Ax \le b\}$'nin bir $F$ minimal yüzü için $I(F)$, $F$'nin her noktasında sıkı olan satırların kümesi olsun. $Ax \le b$ sistemi, ancak ve ancak her $F$ minimal yüzü için $\operatorname{cone} \{a_i : i \in I(F)\}$'deki her tam sayı vektörü $i \in I(F)$ olan $a_i$ satırlarının negatif olmayan *tam sayı* çarpanlarla bir toplamıysa tümüyle dual tam sayılıdır.
:::

::: proof
Sistem TDI, $F$ bir minimal yüz ve $c$ konide bir tam sayı vektörü olsun. Demek ki gerçek $y_i \ge 0$ sayıları için $c = \sum_{i \in I(F)} y_i a_i$'dir. $x \in P$ için $cx \le \sum y_i b_i$'dir ve $F$ üzerinde eşitlik vardır. Demek ki $F$'nin her noktası optimaldir. $y'$ tam sayılı bir optimal dual çözüm olsun. @prop:pldy-slackness gereğince, $F$'nin bir noktasında sıkı olmayan her satır için $y'_i = 0$'dır. Demek ki $c = \sum_{i \in I(F)} y'_i a_i$'dir.

Tersine, koşul sağlansın ve $c$, maksimumu sonlu olan tam sayılı bir satır olsun. @cor:pldy-optimal-face gereğince bir $F$ minimal yüzünün her noktası optimaldir. $y$ bir optimal dual çözüm olsun. Gevşeklik gereğince $i \notin I(F)$ için $y_i = 0$'dır, dolayısıyla $c$, $F$'nin konisindedir. Koşul gereğince $y'_i \ge 0$ tam sayılarıyla $c = \sum_{i \in I(F)} y'_i a_i$'dir. Öbür satırlar için 0 alınan bu $y'$ dual için olurludur. $F$'nin her noktasıyla gevşekliği sağlar, dolayısıyla optimaldir.
:::

::: example ex:pldy-cone-systems (Bir koni, iki sistem)
$x_1 \le 0$, $x_1 + 2x_2 \le 0$ sisteminin satırları $(1, 0)$ ve $(1, 2)$'dir. İkisi de tek köşe olan $(0, 0)$'da sıkıdır. Satırların konisi $\{(p, q) : 0 \le q \le 2p\}$'dir. $(1, 1)$ tam sayı vektörü bu konidedir ve
$$ (1, 1) = \tfrac{1}{2} (1, 0) + \tfrac{1}{2} (1, 2) $$
onu yazmanın tek yoludur. Demek ki sistem TDI değildir. Genel olarak $(p, q) = (p - q/2)(1, 0) + (q/2)(1, 2)$'dir ve çarpanlar ancak ve ancak $q$ çift sayıysa tam sayıdır. Koninin $p \le 12$ olan 169 tam sayı vektörü arasında, $q$'su tek sayı olan 78 tane vardır.

$x_1 + x_2 \le 0$ satırını ekleyin. Bu, öbür ikisinin toplamının yarısıdır, dolayısıyla çokyüzlü aynı kalır. Artık koninin her $(p, q)$ tam sayı vektörü, tam sayı çarpanlarla bir toplamdır. $q$ çift sayıysa yukarıdaki formülü kullanın. $q$ tek sayıysa $1 \le q \le 2p - 1$'dir ve $(p, q) - (1, 1)$'in ikinci koordinatı, $q - 1 \le 2(p - 1)$ koşulunu sağlayan $q - 1 \ge 0$ çift sayısıdır. Demek ki konidedir ve birinci durum uygulanır. Yeni sistem TDI'dır.
:::

@fig:pldy-tdi iki sistem için koniyi gösterir.

::: figure fig:pldy-tdi {fig=c7-pldy-tdi width=0.95}
$(1, 0)$ ve $(1, 2)$ satırlarının konisi, tam sayı vektörleriyle birlikte. Sol: dolu noktalar, iki satırın negatif olmayan tam sayı çarpanlarla toplamlarıdır. İkinci koordinatı tek sayı olan içi boş kareler değildir. Sağ: üçüncü $(1, 1)$ satırıyla, yani kesikli okla, bütün tam sayı vektörleri toplamdır.
:::

Kısmın başındaki üçgende, $(1, 0)$ köşesindeki $(1, 1)$ ve $(1, -1)$ satırlarında aynı kusur vardır; $(1, 0)$ bunların tam ortasındadır. Yeni $x_1 \le 1$ satırı bunu onarır. Öbür iki köşede satırlar, determinantı $\pm 1$ olan bir matris oluşturur, dolayısıyla orada bütün çarpanlar tam sayıdır. Demek ki dört satırlı üçgen TDI'dır.

Böyle bir onarım her zaman olanaklıdır: her rasyonel çokyüzlünün, matrisi tam sayılı olan bir TDI sistemi vardır (@exr:pldy-tdi-system). Boş olmayan bir çokyüzlü için o alıştırmanın sisteminin sağ tarafı, ancak ve ancak çokyüzlü tam sayılıysa tam sayılıdır. Bir TDI sistemi gereksiz satırlar gerektirebilir, dolayısıyla fasetlerin listesinden çok daha uzun olabilir.

## Tümüyle dual tam sayılı bir aile

Bütün bir sistem ailesinin TDI olduğunu nasıl ispatlarız? Her tam sayılı $c$ için dualin tam sayılı bir çözümünü bulmalıyız. Onu yazabildiğimiz bir durum şudur.

::: example ex:pldy-nested (İç içe kümeler)
$S_1 \subset S_2 \subset \dots \subset S_k = E$ kümeler ve $0 \le b_1 \le \dots \le b_k$ rasyonel sayılar olsun. $x \ge 0$, $i = 1, \dots, k$ için $x(S_i) \le b_i$ sistemini alın. Örneğin $x_e$, $e$ dönemindeki üretimdir ve ilk $i$ dönemde en çok $b_i$ birim üretilebilir.

Dual, her $e$ için $e \in S_i$ olan $y_i$'lerin toplamı en az $c_e$ olacak biçimde, $y \ge 0$ ile $\sum_i y_i b_i$'yi minimize etmektir. $S_0 = \emptyset$ olmak üzere, $e$, $S_j$'de olsun ve $S_{j-1}$'de olmasın. O zaman $e$, $S_j, \dots, S_k$'dedir. Demek ki $z_j = y_j + \dots + y_k$ ve $z_{k+1} = 0$, $b_0 = 0$ alın. Dual, $z_1 \ge z_2 \ge \dots \ge z_k \ge 0$ ve $e \in S_j \setminus S_{j-1}$ için $z_j \ge c_e$ der ve amaç fonksiyonu şudur:
$$ \sum_{i=1}^{k} (z_i - z_{i+1})\, b_i = \sum_{i=1}^{k} z_i\, (b_i - b_{i-1}) . $$
Bütün $b_i - b_{i-1}$ çarpanları en az 0'dır. Demek ki olabilecek en küçük $z$ optimaldir: $z_j$, 0'ın ve $e \notin S_{j-1}$ olan bütün $c_e$'lerin maksimumudur. $c$ tam sayılıysa $z$ tam sayılıdır, $y_i = z_i - z_{i+1}$'ler de öyledir. Sistem TDI'dır. $b_i$'ler tam sayıysa @thm:pldy-tdi gereğince çokyüzlü tam sayılıdır.
:::

Bölüm 8 çok daha büyük bir küme ailesini ele alır ve oradaki bir değiştirme gerekçesi yeniden iç içe kümelere götürür.

::: check chk:pldy-tdi
1. $\mathbb{R}^1$'deki $2x_1 \le 2$ sistemi TDI mıdır? $x_1 \le 1$ sistemi TDI mıdır?
2. @ex:pldy-nested içinde $E = \{1, 2, 3\}$, $S_i = \{1, \dots, i\}$, $b = (2, 3, 7)$ ve $c = (5, 1, 4)$ olsun. $z$'yi, $y$'yi ve optimal değeri, ayrıca optimal bir $x$ bulun.
3. Bir sistem TDI'dır. Her satırı 2 ile çarptıktan sonra hâlâ TDI mıdır? Satırı tam sayılı olan geçerli bir eşitsizlik daha ekledikten sonra?
:::
