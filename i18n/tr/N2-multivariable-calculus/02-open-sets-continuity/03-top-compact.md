---
title: Kompakt kümeler
source: content/N2-multivariable-calculus/02-open-sets-continuity/03-top-compact.md
source_hash: "924b474e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Doğru üzerinde $[a, b]$ kapalı aralığının, açık aralıklarda ve bütün doğruda bulunmayan bir özelliği vardır: aralıktaki her dizinin, aralığın bir noktasına yakınsayan bir alt dizisi vardır. N1 bu özelliği uç değer teoremini ispatlamak için kullandı. Bu kısım, $\mathbb{R}^n$ içinde aynı özelliği taşıyan bütün kümeleri bulur.

Bir $A \subseteq \mathbb{R}^n$ kümesi bir $B(\mathbf{0}, R)$ yuvarının içinde kalıyorsa bu kümeye [sınırlı]{.idx} denir. Bir dizi, terimlerinin kümesi sınırlıysa sınırlıdır. @eq:rn-coordinate-bound ve @eq:rn-norm-inequalities gereğince bir küme, ancak ve ancak her koordinat onun üzerinde sınırlıysa, yani küme bir $[-R, R]^n$ kutusu içinde kalıyorsa sınırlıdır.

::: theorem thm:bolzano-weierstrass-rn ($\mathbb{R}^n$ içinde Bolzano-Weierstrass teoremi)
$\mathbb{R}^n$ içindeki her sınırlı dizinin yakınsak bir alt dizisi vardır.
:::

::: proof
Terimler, kenarı $L = 2R$ olan bir $Q_0 = [-R, R]^n$ küpünün içinde yer alır. $Q_0$'ın her kenarını ikiye bölün. Bu, @fig:top-boxes-bw içindeki resimdeki gibi, $Q_0$'ı kenarı $L/2$ olan $2^n$ kapalı küpe ayırır. Sonsuz sayıda $k$ indisi için $\mathbf{x}_k$ noktası $Q_0$ içindedir, dolayısıyla sonsuz sayıda indis için $\mathbf{x}_k$ noktası $2^n$ küçük küpten birindedir. Bu küpe $Q_1$ deyin. $Q_1$'i aynı biçimde ikiye bölün ve sonsuz sayıda $k$ için $\mathbf{x}_k$ noktasını içeren, kenarı $L/4$ olan bir $Q_2$ küpü seçin. Böyle sürdürürsek $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq \cdots$ küplerini elde ederiz. Burada $Q_j$'nin kenarı $L/2^j$'dir ve her birinde sonsuz sayıda terim vardır.

$\mathbf{x}_{k_1} \in Q_1$ olacak biçimde $k_1$'i, sonra $\mathbf{x}_{k_2} \in Q_2$ olacak biçimde $k_2 > k_1$'i seçin ve böyle devam edin. Bu mümkündür, çünkü her $Q_j$ istenildiği kadar büyük indisli terimler içerir. Her $i$ koordinatı için, küplerin $i$ yönündeki kenarları, uzunlukları 0'a yakınsayan iç içe kapalı aralıklar oluşturur. @prop:reals-nested-intervals gereğince bu aralıkların tek bir ortak noktası vardır; bu noktaya $a_i$ deyin. $\mathbf{a} = (a_1, \dots, a_n)$ noktası her $Q_j$ küpünün içindedir. Kenarı $s$ olan bir küpün iki noktası arasındaki uzaklık en çok köşegenin uzunluğu olan $\sqrt{n} \, s$ kadardır. Böylece şu elde edilir:
$$ \lVert \mathbf{x}_{k_j} - \mathbf{a} \rVert \le \sqrt{n} \, \frac{L}{2^j} \to 0 , $$
dolayısıyla $(\mathbf{x}_{k_j})$ alt dizisi $\mathbf{a}$'ya yakınsar.
:::

::: lean thm:bolzano-weierstrass-rn
:::

::: figure fig:top-boxes-bw {fig=n2-boxes-bw width=0.65}
@thm:bolzano-weierstrass-rn teoreminin düzlemdeki ispatı. $Q_0$ karesi dört kareye bölünür ve $Q_1$, dizinin sonsuz sayıda terimini içeren karelerden biridir. Sonra $Q_1$ dörde bölünür ve böyle devam edilir. İç içe $Q_0 \supseteq Q_1 \supseteq Q_2 \supseteq Q_3$ kareleri, bir alt dizinin limiti olan tek bir $\mathbf{a}$ noktasına doğru küçülür.
:::

Yalnızca N1'deki teoremi kullanan ikinci bir ispat da vardır. $x_{k,1}$ ilk koordinatları sınırlı bir sayı dizisi oluşturur, bu yüzden $(\mathbf{x}_k)$ dizisinin ilk koordinatları yakınsak olan bir alt dizisi vardır (@thm:bolzano-weierstrass). Bu alt dizinin, ikinci koordinatları yakınsayan bir alt dizisini alın ve $n$ adım boyunca böyle sürdürün. Yakınsak bir dizinin bir alt dizisinin limiti de aynıdır, bu yüzden $n$ adım sonra bütün koordinatlar yakınsar. Bölüm 10'daki integralin küplerine genellenen ispat, küplerle yapılan ispattır.

::: definition def:compact-rn (Kompakt küme)
$K \subseteq \mathbb{R}^n$ kümesinin noktalarından oluşan her dizinin, $K$'nın bir noktasına yakınsayan bir alt dizisi varsa $K$ kümesine **kompakt** (compact) denir.
:::

::: lean def:compact-rn
:::

::: theorem thm:heine-borel (Heine-Borel teoremi)
Bir $K \subseteq \mathbb{R}^n$ kümesi ancak ve ancak kapalı ve sınırlı ise kompakttır.
:::

::: proof
$K$ kapalı ve sınırlı olsun ve $(\mathbf{x}_k)$, $K$ içinde bir dizi olsun. Dizi sınırlıdır, bu yüzden @thm:bolzano-weierstrass-rn gereğince bir $\mathbf{a}$ noktasına yakınsayan bir alt dizisi vardır. Terimler kapalı $K$ kümesinin içindedir, dolayısıyla @prop:top-closed-sequences gereğince $\mathbf{a} \in K$ olur. Böylece $K$ kompakttır.

Tersine, $K$ kompakt olsun. $K$ sınırlı olmasaydı, $\lVert \mathbf{x}_k \rVert > k$ olacak biçimde $\mathbf{x}_k \in K$ noktaları bulunurdu. O zaman her alt dizi sınırsız olurdu, oysa yakınsak bir dizi sınırlıdır (@prop:convergent-bounded önermesinin ispatı normla da işler). Yani hiçbir alt dizi yakınsamaz ve bu bir çelişkidir. $K$ kapalı olmasaydı, @prop:top-closed-sequences gereğince $K$ içinde, $K$'da olmayan bir $\mathbf{a}$ noktasına yakınsayan bir dizi bulunurdu. Bu dizinin her alt dizisi de $\mathbf{a}$'ya yakınsar, bu yüzden hiçbiri $K$'nın bir noktasına yakınsamaz ve bu da yine bir çelişkidir.
:::

::: lean thm:heine-borel
:::

::: example ex:top-compact-sets (Kompakt kümeler ve kompakt olmayan kümeler)
1. Kapalı yuvarlar $\overline{B}(\mathbf{a}, r)$, kapalı kutular $[a_1, b_1] \times \dots \times [a_n, b_n]$, küreler $\{\lVert \mathbf{x} \rVert = r\}$ ve sonlu kümeler kapalı ve sınırlıdır, dolayısıyla kompakttır.
2. $B(\mathbf{0}, 1)$ açık yuvarı sınırlıdır ama kapalı değildir. İçindeki $(1 - 1/k) \mathbf{e}_1$ dizisi yuvarın dışındaki $\mathbf{e}_1$'e yakınsar, bu yüzden hiçbir alt dizinin limiti yuvarın içinde değildir.
3. $\{(x, y) : xy = 1\}$ hiperbolü kapalıdır ama sınırlı değildir. İçindeki $(k, 1/k)$ dizisinin yakınsak bir alt dizisi yoktur.
:::

::: remark rem:top-open-covers (Açık örtülerle kompaktlık)
Birçok kitap kompaktlığı başka bir biçimde tanımlar. Birleşimi $K$'yı içeren bir açık kümeler ailesine $K$'nın bir [açık örtü]{.idx}sü denir. $K$'nın her açık örtüsünün, $K$'yı örten sonlu bir alt ailesi varsa $K$ bu anlamda kompakttır. $\mathbb{R}^n$ içinde iki tanım birbiriyle uyuşur ve ikisi de kapalı ve sınırlı demektir. Bunun bir yarısı @exr:top-lebesgue-number alıştırmasında ispatlanır. Sonraki ciltlerdeki fonksiyon uzayları gibi uzaylarda, genel olarak işe yarayan tanım örtülerle verilen tanımdır ve kapalı ve sınırlı kümelerin kompakt olması gerekmez.
:::

::: check chk:top-compact
Bu kümelerden hangileri kompakttır: $[0, 1]^2$ karesi; $y = 2x$ doğrusu; $\{(x, y) : x^2 + 4y^2 \le 4\}$ kümesi; $\mathbb{R}$ içindeki $\{1/k : k \ge 1\}$ kümesi?
:::
