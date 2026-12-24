---
title: En kısa tur
source: content/P8-high-dimensional-probability/04-convex-distance/06-tcd-tour.md
source_hash: "9d0863bb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir drone, kare biçimindeki bir kasabada $N$ rastgele yeri ziyaret eder ve başlangıç noktasına döner. En kısa turun uzunluğu günden güne ne kadar değişir? Uzunluk $N$ ile birlikte büyür ama dalgalanmaları büyümez.

$[0, 1]^2$ içindeki $x_1, \ldots, x_N$ noktalarının bir turu, noktaları bir $i_1, i_2, \ldots, i_N, i_1$ devirli sırasıyla ziyaret eder. Turun adımları $\lvert x_{i_{k+1}} - x_{i_k} \rvert$ uzaklıklarıdır, uzunluğu da bunların toplamıdır. $T(x)$, bir turun en küçük uzunluğu olsun. $N = 1$ için bu $0$'dır, $N = 2$ için ise noktaların uzaklığının iki katıdır.

Hangi ağırlıklar $T(x)$'in büyük olduğunu belgeler? Ağırlıkların karelerinin toplamı için bir sınıra ihtiyacımız var. Bu yüzden, adımlarının karelerinin toplamı bütün $N$ için sınırlı olan bir tur istiyoruz.

::: lemma lem:tcd-squares (Küçük adımlı bir tur) {lean="none: a recursion on triangles in the plane, not in Mathlib"}
$N \ge 1$ olmak üzere bütün $x_1, \ldots, x_N \in [0, 1]^2$ noktalarının, adımlarının karelerinin toplamı en çok $4$ olan bir turu vardır.
:::

Kareyi bir köşegenle iki dik üçgene ayırın. Her birinde, hipotenüsün bir ucundan öbür ucuna, o üçgendeki bütün $x_i$ noktalarından geçen bir yol vardır. Bu yolu, adımlarının karelerinin toplamı en çok hipotenüsün karesi olacak şekilde seçebiliriz. Adımlar @exr:tcd-squares alıştırmasındadır. $4$ sabiti olabilecek en iyi sabittir: karenin karşılıklı iki köşesinin yalnız bir turu vardır ve bu turun iki adımı da $\sqrt2$'dir.

::: theorem thm:tcd-tour (En kısa turun uzunluğu) {lean="none: rests on thm:tcd-weights"}
$X_1, \ldots, X_N$, $[0, 1]^2$ içinde, keyfî dağılımlı bağımsız rastgele noktalar olsun ve $M$, $T(X)$'in bir ortancası olsun. O zaman her $t \ge 0$ için şu geçerlidir:
$$ \mathbb{P}\big( \lvert T(X) - M \rvert \ge t \big) \le 4e^{-t^2/64} . $$ {#eq:tcd-tour}
:::

$x$ ile $y$'nin bazı noktaları aynıysa, $y$'nin en iyi turu boyunca yürürüz ve $x$'in eksik kalan noktalarına dolambaçlar yaparız. Dolambaçların uzunlukları ağırlıklardır.

::: proof
$T$ fonksiyonu, sonlu sayıda sürekli fonksiyonun minimumu olarak süreklidir. Her $x \in ([0, 1]^2)^N$ için @lem:tcd-squares ile verilen bir tur seçin ve $s_i(x)$, bu turda $x_i$'ye varan adımın uzunluğu olsun. O zaman $\sum_i s_i(x)^2 \le 4$ olur. Şunu gösteririz:
$$ T(x) \le T(y) + 2 \sum_{i=1}^N s_i(x) \, \mathbf{1}_{x_i \ne y_i} \qquad \text{şu değerler için: bütün } y . $$ {#eq:tcd-tour-weights}
Böylece @thm:tcd-weights, $\alpha_i = 2s_i$ ve $\sigma^2 = 16$ ile uygulanır ve iki kuyruk @eq:tcd-tour eşitsizliğini verir.

$J$, $x_i = y_i$ olan $i$ indislerinin kümesi olsun. $J$ boşsa sağ taraf en az $\sum_i s_i(x)$'tir. Bu, $x$'in bir turunun uzunluğudur, bu yüzden en az $T(x)$'tir.

$J$ boş olmasın. $y$'nin, uzunluğu $T(y)$ olan bir turuyla başlayın. Bu tur, $i \in J$ olan bütün $x_i$ noktalarını ziyaret eder. $x$'in seçilen turu yaylara ayrılır. Her yay, $j \in J$ olan bir $x_j$ noktasında başlar, indisleri $J$'nin dışında olan $x_{i_1}, \ldots, x_{i_m}$ noktalarından geçer ve indisi $J$'de olan bir sonraki noktada biter. $y$'nin turu $x_j$'deyken, yay boyunca $x_{i_m}$ noktasına kadar gidin ve aynı yoldan dönün. Bu dolambacın uzunluğu $2(s_{i_1} + \cdots + s_{i_m})$'dir. Bütün dolambaçlardan sonra, $x$'in bütün noktalarından geçen kapalı bir yürüyüş elde ederiz. Uzunluğu, @eq:tcd-tour-weights eşitsizliğinin sağ tarafıdır.

Şimdi $x$'in noktalarını, yürüyüşün onlara ilk kez ulaştığı sırayla ziyaret edin ve diğer bütün durakları atlayın. Üçgen eşitsizliği gereğince $x$'in bu turu yürüyüşten daha uzun değildir.
:::

Bir nokta yer değiştirirse tur bir sabit kadar değişebilir. Bu yüzden sınırlı farklar yalnızca $\sqrt N$ mertebesinde bir pencere verir ve bu, uzunluğun kendisinin mertebesidir.

::: proposition prop:tcd-tour-mean (Uzunluğun mertebesi) {lean="none: a computation with a nearest neighbor"}
Her $x \in ([0, 1]^2)^N$ için $T(x) \le 2\sqrt N$ olur. $X_i$'ler bağımsız ve düzgün dağılımlıysa ve $N \ge 2$ ise $\mathbb{E} \, T(X) \ge \frac12 \sqrt N$ olur.
:::

Üst sınır, @lem:tcd-squares ile Cauchy-Schwarz eşitsizliğinden gelir. Alt sınır için her adımı, en yakın başka noktaya olan uzaklıkla karşılaştırın (@exr:tcd-tour-mean). @fig:tcd-tour her iki sınırı gösterir.

::: figure fig:tcd-tour {fig=p8-tcd-tour width=1.0 panels=2}
Solda: $200$ rastgele noktanın yerel aramayla bulunan, uzunluğu $10.77$ olan bir turu. Sağda: aynı aramanın $N = 25$, $50$, $100$ ve $200$ noktalı $40$ rastgele küme için bulduğu turların uzunlukları (noktalar) ve @prop:tcd-tour-mean içindeki $\frac12 \sqrt N$ ve $2 \sqrt N$ sınırları (kesikli).
:::

Aramanın en kısa turu bulması gerekmez, bu yüzden bu uzunluklar üst sınırlardır.

Jillian Beardwood, John Halton ve John Hammersley büyüklük hakkında daha fazlasını ispatladı. Bağımsız ve düzgün dağılımlı noktalar için $T(X)/\sqrt N$, $1$ olasılıkla bir sabite yakınsar [@beardwood1959]. Bu sabit için bilinen bir formül yoktur.

::: check chk:tcd-tour
$N = 4$ olsun ve noktalar karenin köşeleri olsun. $T(x)$'i ve adımların karelerinin toplamını bulun.
:::
