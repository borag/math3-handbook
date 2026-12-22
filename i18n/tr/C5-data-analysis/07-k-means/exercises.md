---
title: "Alıştırmalar"
source: content/C5-data-analysis/07-k-means/exercises.md
source_hash: "d476032e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:kmc-lloyd-hand {level=1}
Düzlemdeki altı nokta $A = (0, 0)$, $B = (2, 0)$, $C = (0, 2)$, $D = (6, 0)$, $E = (6, 2)$ ve $F = (8, 2)$'dir. Lloyd algoritmasını $k = 2$ ile $A$ ve $B$ merkezlerinden çalıştırın. Her güncelleme adımından sonra kümeleri, ortalamaları ve $W$'yi verin ve algoritmanın ne zaman durduğunu söyleyin.
:::

::: exercise exr:kmc-wcss-hand {level=1}
Doğru üzerindeki altı nokta 1, 2, 3, 7, 8 ve 12'dedir. $\{1, 2, 3\}, \{7, 8\}, \{12\}$ ve $\{1, 2, 3\}, \{7, 8, 12\}$ bölüntülerinin küme içi kareler toplamını bulun. İkinci değeri @eq:kmc-pairs ile kontrol edin.
:::

::: exercise exr:kmc-silhouette-hand {level=1}
Doğru üzerindeki beş nokta $\{1, 2, 3\}$ ve $\{7, 8\}$ kümelerini oluşturur. 3 ve 7 noktalarının $s(i)$ siluetlerini bulun.
:::

::: exercise exr:kmc-mean-gradient {level=2}
@prop:kmc-mean önermesinin ikinci bir ispatını verin. $f(c) = \sum_i \lVert y_i - c \rVert^2$'nin gradyanının $2 \sum_i (c - y_i)$, Hesse matrisinin $2 m I$ olduğunu gösterin. $f$'nin kesin dışbükey olduğu ve tek kritik noktasının $\bar y$ olduğu sonucunu çıkarın ve $f(c) - f(\bar y)$'yi Taylor açılımından bulun.
:::

::: exercise exr:kmc-move-point {level=2}
$A$ ve $B$, $a \ge 2$ ve $b \ge 1$ noktalı, ortalamaları $\bar a$ ve $\bar b$ olan ayrık kümeler olsun ve $x$, $A$'nın bir noktası olsun.

1. @prop:kmc-ward önermesini kullanarak, $x$'i $A$'dan $B$'ye taşımanın $W$'yi şu kadar değiştirdiğini gösterin:
$$ \frac{b}{b + 1} \lVert x - \bar b \rVert^2 - \frac{a}{a - 1} \lVert x - \bar a \rVert^2 . $$
2. Bölüntü optimal olsun. $x \ne \bar a$ olduğunda $\lVert x - \bar b \rVert > \lVert x - \bar a \rVert$ olduğunu gösterin. Demek ki her nokta kendi ortalamasının Voronoi hücresinin kesin olarak içindedir; bu, @prop:kmc-voronoi önermesinin söylediğinden daha kesindir.
:::

::: exercise exr:kmc-ward-pairs {level=2}
@prop:kmc-ward önermesinin, @eq:kmc-pairs eşitliğinden ikinci bir ispatını verin. $A \cup B$ üzerindeki çift toplamı $A$'nın içindeki ikililere, $B$'nin içindeki ikililere ve aralarındaki ikililere ayırın ve son parçayı @eq:kmc-mean ile bulun.
:::

::: exercise exr:kmc-ari-self {level=2}
$n \ge 2$ noktanın, en az iki kümeye olan ve kümelerinin hepsi bir noktalı olmayan her $\mathcal{U}$ bölüntüsü için $\operatorname{ARI}(\mathcal{U}, \mathcal{U}) = 1$ olduğunu gösterin. Sonra karşıtını gösterin: $\operatorname{ARI}(\mathcal{U}, \mathcal{V}) = 1$ ise ve @eq:kmc-ari eşitliğinin paydası 0 değilse $\mathcal{U} = \mathcal{V}$'dir.
:::

::: exercise exr:kmc-lloyd-ties {level=3}
Bu alıştırma @thm:kmc-lloyd-terminates teoreminin sınırları hakkındadır.

1. Adımların sayısının, en çok $k$ kümeye bölüntülerin $S(n, 1) + \dots + S(n, k)$ sayısını aşmadığını gösterin.
2. Doğru üzerindeki üç nokta 0, 2 ve 3'tedir. 1 ve 3 merkezleriyle $\{0, 2\}, \{3\}$ bölüntüsünün Lloyd algoritması altında kararlı olduğunu gösterin. Küçük $\varepsilon > 0$ için $\varphi(1, 3 - \varepsilon) < \varphi(1, 3)$ olduğunu, dolayısıyla merkezlerin $\varphi$'nin bir yerel minimumu olmadığını gösterin. Teoremin 3. maddesinin hangi varsayımı sağlanmaz?
3. Lloyd algoritmasını 1 ve $3 - \varepsilon$ merkezlerinden çalıştırın ve nerede durduğunu bulun.
:::

::: exercise exr:kmc-first-centre-median {level=3}
Bu alıştırma @lem:kmc-first-centre lemmasını çeşitlendirir.

1. k-ortancalar problemi uzaklıkların kareleri yerine uzaklıkları kullanır. $A$ boş olmayan bir noktalar kümesi, $c^*$ da $\sum_{i \in A} \lVert x_i - c \rVert$'si en küçük olan bir nokta olsun. $a$, $A$'dan düzgün dağılımla seçilsin. $E \sum_{i \in A} \lVert x_i - x_a \rVert \le 2 \sum_{i \in A} \lVert x_i - c^* \rVert$ olduğunu gösterin.
2. $k = 1$ olsun. k-ortalamalar++ tohumlaması için $E \, \varphi(M) = 2 W_1$ olduğunu ve Lloyd algoritmasının bir güncelleme adımından sonra $W_1$'e ulaştığını gösterin.
:::

::: exercise exr:kmc-single-spacing {level=3}
$k \ge 2$ kümeye bir bölüntünün ayrılma uzaklığı, farklı kümelerdeki nokta çiftleri üzerinde en küçük $e_{il}$ uzaklığıdır. Uzaklıklar birbirinden farklı olsun. $k$ kümeye bütün bölüntüler arasında, ayrılma uzaklığı en büyük olanın tek bağlantının $k$ kümesi olduğunu gösterin. Bu ayrılma uzaklığının, en küçük kapsayan ağacın en uzun $(k-1)$'inci ayrıtının uzunluğu olduğunu gösterin. @thm:kmc-single-mst teoremini kullanın.
:::

::: exercise exr:kmc-lance-williams {level=3}
1. @thm:kmc-lance-williams teoremini tam bağlantı ve ortalama bağlantı için ispatlayın.
2. Merkez bağlantısı $d(A, B) = \lVert \bar a - \bar b \rVert^2$ kullanır. Bunun, $\alpha_A = \frac{a}{a + b}$, $\alpha_B = \frac{b}{a + b}$, $\beta = -\frac{ab}{(a + b)^2}$ ve $\gamma = 0$ ile @eq:kmc-lance-williams eşitliğini sağladığını gösterin.
3. Kenarı 1 olan bir eşkenar üçgenin köşelerindeki üç noktayla, merkez bağlantısının yüksekliklerinin azalabileceğini gösterin.
:::

::: exercise exr:kmc-plusplus {level=4 source=arthur2007}
@thm:kmc-plusplus teoremini ispatlayın. Optimal bir $\mathcal{A}$ bölüntüsünü sabitleyin ve $\mathcal{A}$'nın bir kümesine, içinde bir merkez bulunduğunda örtülmüş deyin. $M$, o ana kadarki merkezler olsun ve örtülmemiş $u > 0$ küme bulunsun. $U$, örtülmemiş kümelerdeki noktaların indislerinin kümesi, $C$ öteki indislerin kümesi olsun. $D^2$ örneklemesiyle $t \le u$ merkez ekleyin ve yeni merkezler kümesine $M'$ deyin. $t$ ve $u$ üzerinde tümevarımla şunu gösterin:
$$ E \, \varphi(M') \le \Bigl( \varphi_C(M) + 8 \sum_{A \subseteq U} W(A) \Bigr) (1 + H_t) + \frac{u - t}{u} \, \varphi_U(M) , $$
burada toplam örtülmemiş $A$ kümeleri üzerindendir ve $H_t = 1 + \frac12 + \dots + \frac1t$'dir. Sonra iddiayı birinci merkezden sonra $t = u = k - 1$ ile uygulayın ve @lem:kmc-first-centre lemmasını kullanın.
:::

::: exercise exr:kmc-kleinberg {level=4 source=kleinberg2002}
@thm:kmc-kleinberg teoremini ispatlayın. Önce, $f$ ölçek değişmez ve tutarlıysa, hiçbir $\Gamma_0 = f(d_0)$ bölüntüsünün başka bir $\Gamma_1 = f(d_1)$ bölüntüsünün has bir inceltmesi olmadığını gösterin. Tutarlılığın hem $\Gamma_0$'dan hem $\Gamma_1$'den uygulanabildiği bir uzaklık fonksiyonu kurun. Sonra zenginliği, tek tek noktalara bölüntü ve bir kümeli bölüntüyle kullanın.
:::

::: exercise exr:kmc-seeding-compute {level=2 compute=true}
@sec:kmc-plusplus kısmındaki dokuz grubu, `cluster` paketinin `NewRng(20261221)` üreteciyle ve `DiscGroups` fonksiyonuyla kullanın. $W^*$'ı ve farklı grupların noktaları arasındaki en küçük $\Delta$ uzaklığını bulun ve $\Delta^2 > 2 W^*$ olduğunu kontrol edin. `NewRng(5)` üreteciyle Lloyd algoritmasını 100 kez düzgün dağılımlı tohumlardan, sonra 100 kez k-ortalamalar++ tohumlarından çalıştırın. Her tohumlama için son maliyetin $W^*$'a oranının ortalamasını ve en kötüsünü ve $W^*$'a ulaşan çalıştırmaların sayısını yazdırın. Ayrıca tohumların Lloyd algoritmasından önceki maliyetinin ortalama oranını yazdırın.
:::

::: exercise exr:kmc-iris-kmeans {level=1 compute=true}
k-ortalamaları $k = 3$ ile, cm cinsinden 150 iris çiçeği üzerinde, `NewRng(3)` üreteciyle k-ortalamalar++ tohumlarından 20 çalıştırmanın en iyisi olarak çalıştırın. Türe karşı kümeler tablosunu, yanlış yerleştirilen çiçeklerin sayısını, düzeltilmiş Rand indeksini ve $W$'yi yazdırın. $W$'yi @sec:kmc-hierarchical kısmındaki Ward kesimiyle karşılaştırın.
:::

::: exercise exr:kmc-raw-penguins {level=2 compute=true}
k-ortalamaları $k = 3$ ile, 342 penguenin ham ölçümleri üzerinde, standartlaştırmadan, `NewRng(1)` üreteciyle 20 çalıştırmanın en iyisi olarak çalıştırın. Türe karşı kümeler tablosunu, yanlış yerleştirilen kuşların sayısını, düzeltilmiş Rand indeksini ve her kümenin ortalama vücut kütlesini yazdırın. Sonucu sütunların varyanslarıyla açıklayın.
:::

::: exercise exr:kmc-penguins-two {level=1 compute=true}
k-ortalamaları $k = 2$ ile, standartlaştırılmış penguenler üzerinde, `NewRng(1)` üreteciyle 20 çalıştırmanın en iyisi olarak çalıştırın. Türe karşı kümeler tablosunu, üç türe göre yanlış yerleştirilen kuşların sayısını, düzeltilmiş Rand indeksini ve siluet katsayısını yazdırın. Hangi türler bir kümeyi paylaşır?
:::

::: exercise exr:kmc-lean-midpoint {level=2 lean=true}
Lean'de Mathlib ile, $a$ ve $b$ sayıları ve $m = (a + b)/2$ orta noktası için @prop:kmc-mean önermesinin ardındaki özdeşliği ispatlayın:
$$ (a - c)^2 + (b - c)^2 = (a - m)^2 + (b - m)^2 + 2 (m - c)^2 . $$
Demek ki orta nokta, $a$ ve $b$'ye uzaklıkların kareleri toplamının en küçüğünü verir. `ring` taktiği, değişmeli halkaların özdeşliklerini ispatlar.

```lean
import Mathlib.Tactic.Ring
import Mathlib.Basic.Real.Basic

theorem kmc_midpoint (a b c : ℝ) :
    (a - c) ^ 2 + (b - c) ^ 2 = (a - (a + b) / 2) ^ 2 + (b - (a + b) / 2) ^ 2 + 2 * ((a + b) / 2 - c) ^ 2 := by
  sorry
```
:::

::: lean exr:kmc-lean-midpoint
:::

## Konuşalım

- Siluet penguenler için iki küme, boşluk istatistiği beş küme seçer, türler ise üç der. Bir biyoloğa hangisini bildirirdiniz ve ötekileri nasıl açıklardınız?
- Ham penguenler üzerinde k-ortalamalar vücut kütlesi grupları bulur. Bu yanlış bir cevap mıdır, yoksa başka bir sorunun doğru cevabı mıdır?
- Kleinberg teoremi, her kümeleme yönteminin ölçek değişmezliğinden, zenginlikten ya da tutarlılıktan vazgeçtiğini söyler. Penguenler için hangi özellikten vazgeçerdiniz, halkalar için hangisinden?
