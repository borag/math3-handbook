---
title: Yukarı doğru Löwenheim-Skolem teoremi
source: content/F2-logic/08-compactness-lowenheim-skolem/06-lsk-upward.md
source_hash: "b35d960e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Aşağı doğru teorem yapıları küçültür; bu kısım ise onları büyütür. Kompaktlık, birbirinden farklı çok sayıda elemanı olan bir model verir; $\mathfrak{A}$'nın her elemanı için bir ad içeren bir cümle kümesi de $\mathfrak{A}$'yı bu modelin bir elemanter alt yapısı yapar. İki teorem birlikte, sonsuz bir modeli olan birinci mertebeden bir teorinin modellerinin büyüklüğünü belirlemediğini gösterir.

## Elemanter diyagram

$\mathfrak{A}$ bir $\mathcal{L}$-yapısı olsun. $\mathcal{L}_A$, $\mathcal{L}$ diline her $a \in A$ için yeni bir $c_a$ sabit sembolü eklenerek elde edilen dil olsun. $\mathfrak{A}_A$ da, $c_a$ sembolü $a$ olarak yorumlanmak üzere $\mathfrak{A}$'dan elde edilen $\mathcal{L}_A$-yapısı olsun. $\mathfrak{A}$'nın *elemanter diyagramı* (elementary diagram) $\operatorname{Th}(\mathfrak{A}_A)$ teorisidir. Bu teori, $\mathfrak{A}$'nın elemanları hakkında formüllerle söylenebilecek bütün olguları listeler. $\mathcal{L}$'nin bir $\varphi(x_1, \dots, x_n)$ formülü ve $a_1, \dots, a_n \in A$ için, $x_i$'nin serbest bulunuşlarının yerine $c_{a_i}$ yazılarak elde edilen $\mathcal{L}_A$ cümlesini $\varphi(c_{a_1}, \dots, c_{a_n})$ ile gösteririz.

::: lemma lem:lsk-diagram (Elemanter diyagramın modelleri)
$\mathfrak{B}'$, $\operatorname{Th}(\mathfrak{A}_A)$ teorisinin bir modeli olsun. $\mathfrak{B}$ da $\mathfrak{B}'$ yapısının $c_a$ sabitleri atılmış hâli olan $\mathcal{L}$-yapısı olsun. O zaman $h(a) = c_a^{\mathfrak{B}'}$ dönüşümü, $\mathfrak{A}$'dan $\mathfrak{B}$'ye bir elemanter gömmedir.
:::

::: proof
$\varphi(x_1, \dots, x_n)$, $\mathcal{L}$'nin bir formülü olsun, $a_1, \dots, a_n \in A$ alalım ve $\sigma$, $\varphi(c_{a_1}, \dots, c_{a_n})$ cümlesi olsun. Her değişken için bir kez uygulanan yerine koyma lemması (@thm:fol-substitution) gereğince $\mathfrak{A} \models \varphi[a_1, \dots, a_n]$ ancak ve ancak $\mathfrak{A}_A \models \sigma$ ise doğrudur; ayrıca $\mathfrak{B}' \models \sigma$ ancak ve ancak $\mathfrak{B} \models \varphi[h(a_1), \dots, h(a_n)]$ ise doğrudur. $\mathfrak{A}_A \models \sigma$ ise $\sigma \in \operatorname{Th}(\mathfrak{A}_A)$ olur, dolayısıyla $\mathfrak{B}' \models \sigma$ olur. $\mathfrak{A}_A \models \sigma$ bozuluyorsa $\neg \sigma \in \operatorname{Th}(\mathfrak{A}_A)$ olur, dolayısıyla $\mathfrak{B}' \models \neg \sigma$ olur. Demek ki $\mathfrak{A}_A \models \sigma$ ancak ve ancak $\mathfrak{B}' \models \sigma$ ise doğrudur ve iki denklik iddiayı verir.
:::

$\mathfrak{A}$'dan $\mathfrak{B}$'ye bir $h$ elemanter gömmesi, $\mathfrak{A}$'yı $h[A]$ üzerindeki elemanter alt yapıya izomorf yapar. $h[A]$'nın elemanlarını $A$'nın elemanları olarak yeniden adlandırın ve $B$'nin öbür elemanları için yeni nesneler kullanın. Bu, $\mathfrak{B}$'nin, $\mathfrak{A}$'nın bir elemanter genişlemesi olan izomorf bir kopyasını verir. Yani verilen büyüklükteki bir yapıya elemanter bir gömme, aynı büyüklükte bir elemanter genişleme verir.

## Teorem

Sonraki teoremde “$K$ en az $A$ kadar büyüktür” demek, $A$'dan $K$'ya giden bire bir bir fonksiyonun var olduğu anlamına gelir (@def:card-at-most).

::: theorem thm:lsk-upward (Yukarı doğru Löwenheim-Skolem teoremi)
$\mathfrak{A}$ sonsuz bir $\mathcal{L}$-yapısı olsun. $K$ da en az $A$ kadar ve en az $\mathcal{L}$'nin formüller kümesi kadar büyük bir küme olsun. O zaman $K$'dan $B$ üzerine bire bir örten bir fonksiyonun bulunduğu ve $\mathfrak{A}$'nın içine elemanter olarak gömülebildiği bir $\mathfrak{B}$ $\mathcal{L}$-yapısı vardır.
:::

::: proof
$\mathcal{L}_A$ diline her $k \in K$ için yeni bir $d_k$ sabit sembolü ekleyin ve şu kümeyi alın:
$$ \Sigma = \operatorname{Th}(\mathfrak{A}_A) \cup \{ \neg \, d_k = d_l : k, l \in K, \ k \neq l \} . $$
$\Sigma$'nın sonlu bir $\Sigma_0$ alt kümesi sonlu sayıda $d_k$ sabitinden söz eder. $A$ sonsuz olduğundan, bunları $\mathfrak{A}_A$ içinde $A$'nın birbirinden farklı elemanları olarak, öbür $d_k$ sabitlerini de herhangi bir eleman olarak yorumlayabiliriz. Bu yapı $\Sigma_0$'ın bir modelidir. @thm:lsk-compactness gereğince $\Sigma$'nın bir $\mathfrak{C}'$ modeli vardır. $d_k$ sabitlerinin değerleri birbirinden farklıdır, bu yüzden $D = \{ d_k^{\mathfrak{C}'} : k \in K \}$, $C$'nin $K$ ile bire bir eşlenebilen bir alt kümesidir.

$\Sigma$'nın dili $\mathcal{L}$'nin sembollerini ve $A$ ile $K$'nın her elemanı için birer sembol içerir. $K$ sonsuzdur ve en az $A$ kadar ve en az $\mathcal{L}$'nin formüller kümesi kadar büyüktür. Bu yüzden F3'teki kardinal aritmetiği gereğince bu dilin formüller kümesi $K$'dan büyük değildir. @rem:lsk-downward-general gereğince $\mathfrak{C}'$'nün, $D \subseteq B$ koşulunu sağlayan ve $K$'dan $B$ üzerine bir bire bir örten fonksiyonu olan bir elemanter alt yapısı $\mathfrak{B}'$ vardır. O zaman $\mathfrak{B}' \equiv \mathfrak{C}'$ olur, yani $\mathfrak{B}'$, $\Sigma$'nın bir modelidir. @lem:lsk-diagram gereğince, $\mathfrak{B}'$ yapısının yeni sabitleri atılmış hâli olan $\mathfrak{B}$ $\mathcal{L}$-yapısına $\mathfrak{A}$'dan bir elemanter gömme vardır.
:::

::: lean thm:lsk-upward
:::

@fig:lsk-sizes içindeki resim, iki teoremin büyüklükler arasında nasıl hareket ettiğini gösterir. İkisi birlikte sonraki sonucu verir. Sonucu sayılabilir bir dil için ifade ediyoruz; böyle bir dilde formüller kümesiyle ilgili hipotez her sonsuz $K$ için doğrudur.

::: corollary cor:lsk-no-fixed-size (Her sonsuz büyüklükte modeller)
$\mathcal{L}$ sayılabilir olsun ve $T$, $\mathcal{L}$'de sonsuz bir modeli olan bir teori olsun. O zaman her sonsuz $K$ kümesi için $T$'nin, evreni $K$ ile bire bir eşlenebilen bir modeli vardır.
:::

::: proof
$\mathfrak{A}$, $T$'nin sonsuz bir modeli olsun. @thm:lsk-downward gereğince $\mathfrak{A}$'nın sayılabilir bir $\mathfrak{A}_0$ elemanter alt yapısı vardır. $\mathfrak{A}_0$ sonsuzdur, çünkü $\mathfrak{A}$'nın sağladığı $\lambda_n$ cümlelerini sağlar. $K$ sayılabilirse model $\mathfrak{A}_0$'dır. Değilse $K$ en az $A_0$ kadar ve en az sayılabilir formüller kümesi kadar büyüktür ve @thm:lsk-upward, $\mathfrak{A}_0$'ın elemanter olarak gömüldüğü bir $\mathfrak{B}$ verir. O zaman $\mathfrak{B} \equiv \mathfrak{A}_0 \equiv \mathfrak{A}$ olur, yani $\mathfrak{B}$, $T$'nin bir modelidir.
:::

::: lean cor:lsk-no-fixed-size
:::

::: figure fig:lsk-sizes {fig=f2-lsk-sizes width=0.95}
Sayılabilir bir dilde, sonsuz bir modeli olan bir teorinin modellerinin büyüklükleri. Kompaktlık, büyük sonlu modellerden sonsuz modeller verir. Aşağı doğru teorem, herhangi bir modelden sayılabilir bir elemanter alt yapıya geçer. Yukarı doğru teorem, sayılabilir bir modelden daha büyük her büyüklükteki elemanter genişlemelere geçer. Bu modellerin hepsi aynı cümleleri sağlar.
:::

Demek ki sonsuz bir modeli olan hiçbir birinci mertebeden teori, modelini izomorfizma farkıyla belirlemez: farklı büyüklükteki modeller izomorf değildir. Örneğin $\operatorname{Th}(\mathfrak{N})$'nin sayılamaz modelleri vardır, $\operatorname{Th}(\mathfrak{R})$'nin ise sayılabilir modelleri vardır (@ex:lsk-countable-reals). Bazı teoriler, verilen bir büyüklükteki modellerini belirler. En küçük ve en büyük elemanı olmayan yoğun doğrusal sıralamalar teorisinin izomorfizma farkıyla tek bir sayılabilir modeli vardır: $(\mathbb{Q}, <)$. Bölüm 9 bunu Cantor'un ileri geri yöntemiyle ispatlar.

::: check chk:lsk-upward
1. @thm:lsk-upward ispatında sonlu $\Sigma_0$ alt kümesi için neden $A$'nın sonsuz olması gerekir? Sonlu bir $\mathfrak{A}$ için ne yanlış gider?
2. $\mathfrak{A}$ sonlu bir yapı olsun ve $\mathfrak{A} \preccurlyeq \mathfrak{B}$ olsun. $\mathfrak{A} = \mathfrak{B}$ olduğunu gösterin.
3. $\operatorname{Th}(\mathbb{Z}, <)$ teorisinin sayılamaz bir modeli var mı? $(\mathbb{Z}, <)$'ye izomorf olmayan sayılabilir bir modeli var mı?
:::
