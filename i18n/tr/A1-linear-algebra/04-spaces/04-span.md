---
title: Germe
source: content/A1-linear-algebra/04-spaces/04-span.md
source_hash: "3ddda2be"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1, $\mathbb{R}^n$ içindeki vektörlerin germesini doğrusal bileşimlerinin kümesi olarak tanımladı (@def:span) ve bu kümenin toplam ve skaler katlar altında kapalı olduğunu gösterdi (@prop:span-closed). Bir doğrusal bileşim yalnızca toplamlara ve katlara ihtiyaç duyar, bu yüzden aynı tanım her vektör uzayında işe yarar.

::: definition def:span-subspace (Vektör uzayında germe)
$\mathbf{w}_1, \dots, \mathbf{w}_k$, bir $V$ vektör uzayının vektörleri olsun. Bunların bir doğrusal bileşimi, $c_1, \dots, c_k$ gerçek sayılarıyla yazılan $c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k$ vektörüdür. Bunların germesi, bütün doğrusal bileşimlerinin kümesidir:
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = \{\, c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k : c_1, \dots, c_k \in \mathbb{R} \,\}. $$
$k = 0$ olan boş listenin germesi $\{\mathbf{0}\}$ kümesidir.
:::

::: lean def:span-subspace
:::

Boş liste için bu kabul, geri kalanla uyumludur: hiç terimi olmayan bir toplam $\mathbf{0}$ olur. $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k) = S$ ise vektörlerin $S$'yi gerdiğini ya da $S$'nin onlar tarafından gerildiğini söyleriz.

::: theorem thm:span-smallest (Germe en küçük alt uzaydır)
$\mathbf{w}_1, \dots, \mathbf{w}_k$, bir $V$ vektör uzayının vektörleri olsun. O zaman $\operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k)$, her $\mathbf{w}_i$ vektörünü içeren, $V$'nin bir alt uzayıdır. $V$'nin, her $\mathbf{w}_i$ vektörünü içeren her alt uzayı germenin tamamını içerir.
:::

::: proof
Germeye $W$ diyelim. $W$, $\mathbf{0} = 0\mathbf{w}_1 + \dots + 0\mathbf{w}_k$ vektörünü içerir. Ayrıca $c_i = 1$ ve diğer bütün $c_j = 0$ olan bileşim olarak $\mathbf{w}_i$ vektörünü de içerir. İki bileşimin toplamı bir bileşimdir:
$$ (c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) + (d_1\mathbf{w}_1 + \dots + d_k\mathbf{w}_k) = (c_1 + d_1)\mathbf{w}_1 + \dots + (c_k + d_k)\mathbf{w}_k , $$
bu eşitlik 1, 2 ve 8. kurallardan gelir. $a(c_1\mathbf{w}_1 + \dots + c_k\mathbf{w}_k) = (ac_1)\mathbf{w}_1 + \dots + (ac_k)\mathbf{w}_k$ eşitliği de 6 ve 7. kurallardan gelir. Böylece @thm:subspace-test gereğince $W$ bir alt uzaydır. Bir $S$ alt uzayı her $\mathbf{w}_i$ vektörünü içeriyorsa, @sec:subspaces kısmında gösterildiği gibi bunların her doğrusal bileşimini de içerir. Bu yüzden $W \subseteq S$ olur.
:::

Demek ki bir listenin germesi, o listeyi içeren en küçük alt uzaydır: germe bir alt uzaydır ve listeyi içeren her alt uzayın içinde kalır. Bir alt uzayı anlatmak için çoğu zaman onu geren birkaç vektörü söylemek yeter.

Bir liste, germesinin ihtiyaç duyduğundan fazla vektör içerebilir. $\mathbf{w}$, $\mathbf{w}_1, \dots, \mathbf{w}_k$ vektörlerinin bir doğrusal bileşimi ise
$$ \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k, \mathbf{w}) = \operatorname{span}(\mathbf{w}_1, \dots, \mathbf{w}_k). $$ {#eq:span-extra}
Sağdaki germe soldaki germenin içinde kalır, çünkü $\mathbf{w}$ vektörüne 0 ağırlığını verebiliriz. Öbür yön için şuna bakın: sağdaki germe, her $\mathbf{w}_i$ vektörünü ve ayrıca $\mathbf{w}$ vektörünü içeren bir alt uzaydır. Bu yüzden @thm:span-smallest gereğince soldaki germeyi içerir. @fig:span-smallest, $\mathbb{R}^3$ içindeki iki vektör ve toplamları için bu durumu gösteriyor.

::: figure fig:span-smallest {fig=a1-span-smallest width=0.75}
$\mathbb{R}^3$ içinde $\mathbf{v}_1$ ve $\mathbf{v}_2$ vektörlerinin germesi, ikisini de içeren ve orijinden geçen düzlemdir. $\mathbf{w} = \mathbf{v}_1 + \mathbf{v}_2$ toplamı bu düzlemin içindedir, bu yüzden $\mathbf{w}$ vektörünü listeye eklemek germeyi büyütmez.
:::

Bölüm 5, bir listedeki fazla vektörleri sistemli bir biçimde çıkarır ve bunu yapabilmesinin nedeni @eq:span-extra eşitliğidir.

## Polinomların germesi

::: example ex:span-p2 (İkinci dereceden polinomları geren iki liste)
$1$, $x$ ve $x^2$ polinomları $\mathcal{P}_2$ uzayını gerer, çünkü $\mathcal{P}_2$ içindeki her $p$ polinomu $a_0 \cdot 1 + a_1 x + a_2 x^2$ biçimindedir. $1$, $1 + x$ ve $1 + x + x^2$ polinomları da $\mathcal{P}_2$ uzayını gerer. Gerçekten, $x^2 = (1 + x + x^2) - (1 + x)$ ve $x = (1 + x) - 1$ polinomları germenin içindedir, $1$ de öyle. Germe, $1$, $x$ ve $x^2$ polinomlarını içeren bir alt uzaydır, bu yüzden @thm:span-smallest gereğince $\mathcal{P}_2$ uzayının tamamını içerir. Örneğin,
$$ 3 - 2x + 5x^2 = 5(1 + x + x^2) - 7(1 + x) + 5 \cdot 1 . $$
:::

Bir polinomun bir germenin içinde olup olmadığına karar vermek için katsayıları karşılaştırın. Bu, soruyu yok etme ile cevaplanan bir doğrusal denklem sistemine dönüştürür.

::: example ex:span-not (Germenin dışındaki bir polinom)
$1 + x^2$ polinomu, $1 + x$ ve $x + x^2$ polinomlarının germesinde midir? Bir doğrusal bileşim şu biçimdedir:
$$ a(1 + x) + b(x + x^2) = a + (a + b)x + bx^2 . $$
Bu bileşim, $a = 1$, $a + b = 0$ ve $b = 1$ olduğunda $1 + x^2$ polinomuna eşit olur. Birinci ve üçüncü denklemler $a + b = 2$ verir, ikinci denklem ise $0$ ister. Sistemin çözümü yoktur, bu yüzden $1 + x^2$ germenin içinde değildir. Germe, $\mathcal{P}_2$ içinde $a_1 = a_0 + a_2$ koşulunu sağlayan $a_0 + a_1x + a_2x^2$ polinomlarının oluşturduğu düzlemdir.
:::

Hiçbir sonlu liste $\mathcal{P}$ uzayının tamamını germez. $p_1, \dots, p_k$ polinomlar olsun ve $n$ bunların derecelerinin en büyüğü olsun. Bunların her doğrusal bileşiminin derecesi en çok $n$'dir, bu yüzden $x^{n+1}$ germelerinin içinde değildir. Buna karşılık $\mathcal{P}_n$, $1, x, \dots, x^n$ polinomlarından oluşan $n + 1$ polinom tarafından gerilir. $\mathbb{R}^n$ de $\mathbf{e}_1, \dots, \mathbf{e}_n$ vektörlerinden oluşan $n$ vektör tarafından gerilir. Bölüm 5, vektör uzaylarını bu farka göre sınıflandırır.

Bu kitabın Lean kütüphanesi, sonlu bir `w` listesinin germesini, metinde yapıldığı gibi `∑ i, c i • w i` bileşimlerinin kümesi olarak tanımlar. Bu kümenin, vektörlerin Mathlib `Submodule.span` kümesi olduğunu ispatlar ve @thm:span-smallest teoremini iki kısmıyla da ispatlar.

::: lean thm:span-smallest
:::

::: check chk:span
1. $\mathbb{R}^3$ içinde $(1, 2, 3)$ vektörü, $(1, 0, 1)$ ve $(0, 1, 1)$ vektörlerinin germesinde midir?
2. $1 + x$ ve $1 - x$ polinomları $\mathcal{P}_1$ uzayını gerer mi? $x$ polinomunu bunların bir bileşimi olarak yazın.
3. $\begin{bmatrix} 1 & 0 \\ 0 & 0 \end{bmatrix}$, $\begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ ve $\begin{bmatrix} 0 & 0 \\ 0 & 1 \end{bmatrix}$ matrisleri $\mathbb{R}^{2 \times 2}$ uzayının hangi alt uzayını gerer?
:::
