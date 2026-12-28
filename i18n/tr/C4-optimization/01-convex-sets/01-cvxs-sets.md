---
title: Dışbükey kümeler ve dışbükey bileşimler
source: content/C4-optimization/01-convex-sets/01-cvxs-sets.md
source_hash: "44b64f60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

N2'den hatırlayın: $C \subseteq \mathbb{R}^n$ kümesi, herhangi iki noktası arasındaki doğru parçasını içeriyorsa bir [[convex-set|dışbükey küme]]dir (@sec:top-connected). $x, y \in \mathbb{R}^n$ için doğru parçası şöyledir:
$$ [x, y] = \{ (1 - t) x + t y : 0 \le t \le 1 \} . $$
Boş küme ve tek bir nokta dışbükeydir. Bu ciltte vektörler kalın yazılmaz ve $\langle x, y \rangle = x^{\mathsf T} y$, $\mathbb{R}^n$ uzayının iç çarpımıdır.

Bir disk ve içe doğru köşesi olmayan bir çokgen dışbükeydir, L biçimli bir küme dışbükey değildir. Bir kümenin dışbükey olmadığını göstermek için, uçları kümede olan ve kümenin dışına çıkan tek bir doğru parçası yeter.

## Dışbükey bileşimler

::: definition def:cvxs-convex-combination (Dışbükey bileşim)
$x_1, \dots, x_k \in \mathbb{R}^n$ olsun. $x_1, \dots, x_k$ noktalarının bir **dışbükey bileşim**i (convex combination), şu biçimde bir noktadır:
$$ \lambda_1 x_1 + \dots + \lambda_k x_k \qquad \text{burada } \lambda_i \ge 0 \text{ ve } \lambda_1 + \dots + \lambda_k = 1 . $$ {#eq:cvxs-convex-combination}
:::

::: lean def:cvxs-convex-combination
:::

$\lambda_i$ ağırlıkları bir karışımın oranlarıdır. $k = 2$ için dışbükey bileşimler $[x_1, x_2]$ doğru parçasını oluşturur. Düzlemde aynı doğru üzerinde olmayan üç nokta için bu noktaları köşe kabul eden üçgeni oluştururlar ve ağırlıklar noktanın barisentrik koordinatlarıdır. Örnek: $(1, 1) = \frac12 (0, 0) + \frac14 (4, 0) + \frac14 (0, 4)$ ve nokta, bu köşelere sahip üçgenin içindedir.

::: lemma lem:cvxs-combinations (Dışbükey kümeler kendi dışbükey bileşimlerini içerir)
Bir $C$ kümesi ancak ve ancak kendi noktalarından sonlu tanesinin her dışbükey bileşimini içeriyorsa dışbükeydir.
:::

::: proof
$C$ bütün dışbükey bileşimleri içeriyorsa iki noktanın bileşimlerini de içerir, yani dışbükeydir. Karşıt yön için nokta sayısı $k$ üzerinde tümevarım kullanırız. $k = 1$ için bileşim $x_1 \in C$ olur. $k \ge 2$ olsun ve $x = \sum_{i=1}^k \lambda_i x_i$, $C$'nin noktalarının bir dışbükey bileşimi olsun. $\lambda_k = 1$ ise $x = x_k \in C$ olur. Aksi halde $s = 1 - \lambda_k > 0$ alın. $i < k$ için $\lambda_i / s$ ağırlıkları negatif değildir ve toplamları 1'dir, bu yüzden tümevarımla $z = \sum_{i < k} (\lambda_i/s) x_i$ noktası $C$ içindedir. O zaman $x = s z + (1 - s) x_k$ noktası $[z, x_k]$ doğru parçası üzerindedir, dolayısıyla $x \in C$.
:::

::: lean lem:cvxs-combinations
:::

## Dışbükeyliği koruyan işlemler

Bir kümeyi basit dışbükey kümelerden kurmak, çoğu zaman tanımı denetlemekten daha kolaydır. $A, B \subseteq \mathbb{R}^n$ kümeleri ve bir $c$ sayısı için Minkowski toplamını $A + B = \{ a + b : a \in A, \ b \in B \}$ ve $cA = \{ ca : a \in A \}$ olarak yazın. Bir $M$ matrisi ve bir $v$ vektörü için $F(x) = Mx + v$ ise $F \colon \mathbb{R}^n \to \mathbb{R}^m$ dönüşümü afindir.

::: proposition prop:cvxs-operations (Dışbükeyliği koruyan işlemler)
1. Dışbükey kümelerden oluşan herhangi bir ailenin kesişimi dışbükeydir.
2. $C \subseteq \mathbb{R}^n$ dışbükey ve $F \colon \mathbb{R}^n \to \mathbb{R}^m$ afin ise $F(C)$ görüntüsü dışbükeydir. $D \subseteq \mathbb{R}^m$ dışbükey ise $F^{-1}(D)$ ters görüntüsü dışbükeydir.
3. $A, B \subseteq \mathbb{R}^n$ dışbükey ve $c \in \mathbb{R}$ ise $A + B$ ve $cA$ dışbükeydir.
4. $A \subseteq \mathbb{R}^n$ ve $B \subseteq \mathbb{R}^m$ dışbükey ise $A \times B \subseteq \mathbb{R}^{n+m}$ dışbükeydir.
:::

::: proof
$0 \le t \le 1$ alın. (1) $x$ ve $y$ ailenin her kümesinde yer alıyorsa $(1 - t) x + t y$ de yer alır. (2) Afin dönüşüm dışbükey bileşimleri korur: $(1 - t) v + t v = v$ olduğundan $F((1 - t) x + t y) = (1 - t) F(x) + t F(y)$. Böylece $x, y \in C$ için $(1 - t) F(x) + t F(y)$ noktası $F(C)$ içindedir ve $F(x), F(y) \in D$ ise $D$ içindedir. (4) $(1 - t)(a, b) + t (a', b')$ noktasının her koordinat bloğu, $A$'nın ya da $B$'nin bir doğru parçasının noktasıdır. (3) $A + B$, $A \times B$ kümesinin $(a, b) \mapsto a + b$ doğrusal dönüşümü altındaki görüntüsüdür ve $cA$, $A$'nın $x \mapsto cx$ altındaki görüntüsüdür. Madde 4 ve madde 2'yi uygulayın.
:::

::: lean prop:cvxs-operations
:::

İki dışbükey kümenin birleşimi dışbükey olmak zorunda değildir (iki ayrık disk), bir dışbükey kümenin tümleyeni de dışbükey olmak zorunda değildir (bir diskin tümleyeni).

## Dışbükey kümeler kataloğu

1. Hiperdüzlemler ve yarı uzaylar. $a \ne 0$ ve $\beta \in \mathbb{R}$ olsun. $\{ x : \langle a, x \rangle = \beta \}$ [[hyperplane|hiperdüzlem]]i ve $\{ x : \langle a, x \rangle \le \beta \}$ kapalı yarı uzayı dışbükeydir: $\langle a, x \rangle \le \beta$ ve $\langle a, y \rangle \le \beta$ ise $\langle a, (1 - t) x + t y \rangle \le (1 - t) \beta + t \beta = \beta$ olur. $<$ ile verilen açık yarı uzay da aynı şekilde dışbükeydir. @prop:cvxs-operations gereğince, sonlu sayıda doğrusal eşitsizliğin bütün çözümlerinin kümesi $\{ x : Ax \le b \}$ dışbükeydir. Burada ve aşağıda vektörler arasındaki eşitsizlik eleman eleman geçerlidir. @eq:cvxs-diet ile verilen diyet bölgesi böyle bir kümedir. Bu küme sınırsızdır, ama $s \ge 6$ olmak üzere $x + y = s$ doğrusunun altında kalan kısmı bir [[convex-polygon|dışbükey çokgen]]dir.
2. Norm yuvarları. $\lVert \cdot \rVert$, $\mathbb{R}^n$ üzerinde herhangi bir [[norm|norm]] olsun (@def:rn-norm). $\{ x : \lVert x - c \rVert \le r \}$ yuvarı dışbükeydir: içindeki $x, y$ için üçgen eşitsizliği $\lVert (1 - t) x + t y - c \rVert \le (1 - t) \lVert x - c \rVert + t \lVert y - c \rVert \le r$ verir. Düzlemde 1-normunun, maksimum normunun ve Öklid normunun birim yuvarları sırasıyla bir eşkenar dörtgen, bir kare ve bir disktir.
3. Standart simpleks. Standart simpleks şu kümedir:
$$ \Delta_n = \{ x \in \mathbb{R}^n : x \ge 0 , \ x_1 + \dots + x_n = 1 \} $$ {#eq:cvxs-simplex}
Bu küme, $n$ yarı uzayın ve bir hiperdüzlemin kesişimidir. Noktaları, $n$ sonuç üzerindeki olasılık vektörleridir ve $n$ noktanın dışbükey bileşimlerinin ağırlıklarıdır. Her $x \in \Delta_n$, birim vektörlerin $\sum_i x_i e_i$ dışbükey bileşimidir.
4. Elipsoitler. $A$, tersinir bir $n \times n$ matris ve $c \in \mathbb{R}^n$ olsun. $E = \{ c + Au : \lVert u \rVert \le 1 \}$ kümesi, Öklid birim yuvarının afin görüntüsüdür, dolayısıyla dışbükeydir. Pozitif tanımlı olan $P = A A^{\mathsf T}$ ile $E = \{ x : (x - c)^{\mathsf T} P^{-1} (x - c) \le 1 \}$ olur, çünkü $u = A^{-1}(x - c)$.
5. İkinci mertebeden koni. İkinci mertebeden koni şu kümedir:
$$ \mathcal{Q}_n = \{ (x, t) \in \mathbb{R}^{n} \times \mathbb{R} : \lVert x \rVert \le t \} $$ {#eq:cvxs-soc}
Bu küme dışbükeydir: $\lVert x \rVert \le t$ ve $\lVert y \rVert \le s$ ise $\lVert (1 - \lambda) x + \lambda y \rVert \le (1 - \lambda) t + \lambda s$ olur. $n = 2$ için bu, @fig:cvxs-cones içinde çizilen, disk üzerindeki dolu dondurma külahı biçimli konidir.
6. Pozitif yarı tanımlı koni. $\mathbb{S}^n$, simetrik $n \times n$ matrislerin uzayı ve $\mathbb{S}^n_+$, bunların [[positive-semidefinite|pozitif yarı tanımlı]] matrislerinin kümesi olsun; yani her $v$ için $v^{\mathsf T} X v \ge 0$ olanlar (@def:positive-semidefinite). Her $v$ için $v^{\mathsf T} X v \ge 0$ koşulu $X$'in elemanlarında doğrusaldır, bu yüzden $\mathbb{S}^n_+$, $\mathbb{S}^n$ içindeki yarı uzayların kesişimidir ve dışbükeydir. $n = 2$ için, satırları $(a, b)$ ve $(b, c)$ olan matris ancak ve ancak $a \ge 0$, $c \ge 0$ ve $ac \ge b^2$ ise pozitif yarı tanımlıdır.

Son iki küme, @sec:cvxs-cones anlamında konilerdir. @exr:cvxs-psd-not-polyhedral alıştırması, sonuncusunun sonlu sayıda yarı uzayla kesilip çıkarılamayacağını gösterir.

## İç ve kapanış

Dışbükey bir kümenin [[interior|içi]] ve [[closure|kapanışı]] dışbükeydir. Bu, sonraki kısımların da kullandığı, doğru parçaları üzerine bir lemmadan çıkar.

::: lemma lem:cvxs-segment (Doğru parçası ilkesi)
$C \subseteq \mathbb{R}^n$ dışbükey olsun, $x$, $C$'nin bir iç noktası olsun ve $y \in \overline{C}$ olsun. O zaman $0 \le t < 1$ için her $(1 - t) x + t y$ noktası $C$'nin bir iç noktasıdır.
:::

::: proof
$B(x, r) \subseteq C$ bir açık yuvar olsun ve $0 \le t < 1$ için $z = (1 - t) x + t y$ olsun. $t = 0$ ise $z = x$ olur. $t > 0$ olsun. $y$ kapanışta olduğundan, $\lVert y - y' \rVert < (1 - t) r / (2t)$ olacak şekilde bir $y' \in C$ vardır. $w$, $B(z, (1 - t) r/2)$ yuvarında olsun ve $x' = (w - t y')/(1 - t)$ alın; böylece $w = (1 - t) x' + t y'$ olur. O zaman
$$ \lVert x' - x \rVert = \frac{\lVert w - z + t (y - y') \rVert}{1 - t} \le \frac{\lVert w - z \rVert + t \lVert y - y' \rVert}{1 - t} < \frac{(1 - t) r/2 + (1 - t) r/2}{1 - t} = r . $$
Yani $x' \in B(x, r) \subseteq C$ ve $w \in [x', y'] \subseteq C$. Dolayısıyla $B(z, (1 - t) r/2) \subseteq C$.
:::

::: lean lem:cvxs-segment
:::

$x, y \in \operatorname{int} C$ ise lemma, bütün $[x, y]$ doğru parçasını $\operatorname{int} C$ içine koyar, yani iç dışbükeydir. $x_k, y_k \in C$ için $x_k \to x$ ve $y_k \to y$ ise $C$ içindeki $(1 - t) x_k + t y_k$ noktası $(1 - t) x + t y$ noktasına yakınsar, yani kapanış dışbükeydir.

::: check chk:cvxs-sets
1. $(2, 1)$ noktasını $(0, 0)$, $(4, 0)$ ve $(0, 4)$ noktalarının bir dışbükey bileşimi olarak yazın.
2. $\{ (x, y) : y \ge x^2 \}$ kümesi dışbükey mi? $\{ (x, y) : y \le x^2 \}$ kümesi dışbükey mi?
3. $C = \{ x \in \mathbb{R}^2 : \lVert x \rVert \le 1 \}$ ve $F(x) = (2x_1, x_2)$ olsun. $F(C)$ ve $F^{-1}(C)$ kümelerini betimleyin ve ikisinin de dışbükey olduğunu kontrol edin.
:::
