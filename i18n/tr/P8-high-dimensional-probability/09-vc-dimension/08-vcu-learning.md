---
title: Bir örneklem ne öğretebilir
source: content/P8-high-dimensional-probability/09-vc-dimension/08-vcu-learning.md
source_hash: "7065c850"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her $f \in \mathcal{F}$ olası bir kararın maliyeti olsun. Ortalama maliyeti $Pf$ küçük olan bir karar istiyoruz ama yalnızca örneklemi biliyoruz. Doğal kural, örneklem üzerinde en iyi olan bir kararı almaktır. Düzgün yasa bunun ne kadar iyi olduğunu söyler.

::: proposition prop:vcu-learning (Örneklem üzerinde en iyi) {lean="none: Mathlib has no uniform law for a class of functions"}
$\mathcal{F}$ supremumlar için kurala uysun, $\eta \ge 0$ olsun ve $\hat f \in \mathcal{F}$, $P_N \hat f \le \inf_{f \in \mathcal{F}} P_N f + \eta$ olacak şekilde örnekleme bağlı olsun. O zaman her örneklem için şu geçerlidir:
$$ P \hat f \le \inf_{f \in \mathcal{F}} Pf + 2 \sup_{f \in \mathcal{F}} \lvert P_N f - Pf \rvert + \eta . $$ {#eq:vcu-learning}
$P \hat f$ bir rastgele değişkense $\mathbb{E} \, P\hat f \le \inf_{f \in \mathcal{F}} Pf + 2R_N(\mathcal{F}) + \eta$ olur.
:::

$P \hat f$ içinde ortalama, bu örneklemin seçtiği fonksiyon için, yeni bir nokta üzerinden alınır. En iyi bir fonksiyon, ne örneklem üzerinde ne de $P$ için, var olmak zorunda değildir; bu yüzden önerme bir $\eta$ hatasına izin verir. $\eta > 0$ için ölçülebilir bir seçim vardır: sayılabilir alt sınıfın bir listesindeki ilk iyi fonksiyonu alın.

::: proof
$\Delta$, @eq:vcu-learning içindeki supremum olsun. Her $f \in \mathcal{F}$ için şu geçerlidir:
$$ P \hat f \le P_N \hat f + \Delta \le P_N f + \eta + \Delta \le Pf + \eta + 2 \Delta , $$
ve $f$ üzerinden infimum birinci iddiayı verir. İkincisi için $P \hat f \le P_N \hat f + \sup_g (Pg - P_N g) \le P_N f + \eta + \sup_g (Pg - P_N g)$ eşitsizliğini kullanın ve ortalamayı alın. Burada $\mathbb{E} P_N f = Pf$ olur ve supremumun ortalaması, $-g$ fonksiyonlarının sınıfı için @thm:vcu-symmetrization gereğince en çok $2R_N(\mathcal{F})$ olur, çünkü $-\varepsilon_i$ işaretlerinin dağılımı $\varepsilon_i$ işaretlerinin dağılımıdır.
:::

::: example ex:vcu-rule (En iyi yarı düzlem)
Veriler, $\mathbb{R}^2 \times \{0, 1\}$ üzerinde dağılımı $P$ olan bağımsız $(X_i, Y_i)$ ikilileridir; burada $X_i$'nin bir yoğunluğu vardır. Bir $A$ kümesi bir kuraldır: $A$ üzerinde $1$, başka yerde $0$ der. Maliyeti, $\mathbf{1}_A(x) \ne y$ ise $f_A(x, y) = 1$, aksi hâlde $0$ olur; dolayısıyla $P f_A$ bir hatanın olasılığıdır. Örneklemi sabit tutarsak, $(\mathbf{1}_A(X_i))_i$ bilindiğinde $f_A(X_i, Y_i)$ maliyetlerinin vektörü de bilinir. Demek ki bütün yarı düzlemler için birlikte en çok $c(N)$ vektör vardır; $c(N)$, @eq:vcu-count ile verilen sayıdır. @eq:vcu-one-sided eşitsizliğindeki gibi, $N = 10\,000$ nokta üzerinde en iyi olan yarı düzlemin hata olasılığı, en iyi yarı düzleminkinden ortalamada en çok $2 \sqrt{2 \log c(N)/N} < 0.122$ kadar fazladır. Bu, böyle her $P$ dağılımı için geçerlidir.
:::

Sonsuz boyutlu bir sınıf için bu argüman, @thm:vcu-characterization gereğince, bütün dağılımlar için geçerli bir sınır vermez. Neyin öğrenilebileceği sorusunu C12 (Makine Öğrenmesinin Matematiği) ele alır.

## Her büyük kümeyle kesişen sonlu bir küme

$P(A) \ge \varepsilon$ olan bir küme için, $N$ noktalık bir örneklem bu kümeyi en çok $(1 - \varepsilon)^N \le e^{-\varepsilon N}$ olasılıkla kaçırır. Bütün bir sınıf için bedel bir logaritmadır.

::: proposition prop:vcu-net (Her büyük kümede noktalar) {lean="none: Mathlib has no VC dimension of an infinite class"}
$\mathcal{A}$ supremumlar için kurala uysun ve sonlu VC boyutu $d \ge 1$ olsun. $P$, $S$ üzerinde bir dağılım olsun, $0 < \varepsilon \le 1$ olsun ve şu geçerli olsun:
$$ N \ge \frac{80 \, d}{\varepsilon} \log \frac2\varepsilon . $$ {#eq:vcu-net-size}
O zaman, olasılığı en çok $\frac12$ olan bir olayın dışında, $N$ noktalık bir örneklem $P(A) \ge \varepsilon$ olan her $A \in \mathcal{A}$ ile kesişir. Özel olarak, bütün bu kümelerle kesişen, en çok $N$ noktalı bir küme vardır.
:::

Böyle bir kümeye sınıfın $\varepsilon$-ağı denir. Bu, noktaların etrafındaki yuvarların bir metrik uzayı örttüğü @def:rmn-covering anlamında bir ağ değildir. Nokta sayısı $S$'nin ya da $\mathcal{A}$'nın büyüklüğüne bağlı değildir. $\varepsilon = 0.01$ ve düzlemdeki dikdörtgenler ($d = 4$) için @eq:vcu-net-size koşulu $169\,547$ nokta ister ve $80$ sabiti en iyisinden çok uzaktır.

Düzgün yasa $\varepsilon$'un altında bir hata, dolayısıyla yaklaşık $\varepsilon^{-2}$ nokta gerektirirdi. İspat (@exr:vcu-net) yine ikinci bir örneklem kullanır. Birinci örneklem $A$'yı kaçırıyorsa ve ikincisinin $A$ içinde $h$ noktası varsa, rastgele işaretlerle yapılan bir değiş tokuş $h$ noktanın hepsini yalnızca $2^{-h}$ olasılıkla ikinci örnekleme koyar.

::: check chk:vcu-learning
1. $\mathcal{F}$, $0 \le f \le 1$ olmak üzere $M$ kuralın maliyetlerinden oluşsun. $\eta = 0$ için $\mathbb{E} \, P \hat f - \min_f Pf$ ifadesine bir üst sınır bulun.
2. $\mathcal{A}$, kural olarak $[0, 1]$ aralığının bütün sonlu alt kümelerinden oluşsun, $X_i$ $[0, 1]$ üzerinde düzgün dağılımlı olsun ve her zaman $Y_i = 1$ olsun. Örneklem üzerinde hangi kural en iyidir ve hata olasılığı nedir?
3. $[0, 1]$ içindeki $[a, b]$ aralıkları ve düzgün dağılım için, uzunluğu $\varepsilon$ ya da daha fazla olan her aralıkla kesişen, en çok $1/\varepsilon$ noktalı bir küme verin.
:::
