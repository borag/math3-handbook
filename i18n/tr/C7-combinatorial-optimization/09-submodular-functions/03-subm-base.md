---
title: "Taban politopu"
source: content/C7-combinatorial-optimization/09-submodular-functions/03-subm-base.md
source_hash: "4cce20db"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 9.1'deki üç projenin yöneticileri bütün projeleri yapmaya karar verir. Şimdi makinelerin 15 olan maliyetini paylaşmaları gerekir. Bir $x = (x_1, x_2, x_3)$ paylaşımı ne zaman adildir? Hiçbir grup, kendisinin gerektirdiği makinelerin maliyetinden fazlasını ödememelidir. Demek ki 2 numaralı proje en çok 6, 1 ve 2 numaralı projeler birlikte en çok 10 öder ve bu böyle sürer. Böyle bir paylaşım her zaman var mıdır?

Bir tanesini bulmanın bir yolu şudur. Yöneticiler birbiri ardına gelir ve her biri *ek* maliyeti öder. 1, 2, 3 sırasında 10, 0 ve 5 öderler. 3, 2, 1 sırasında üçüncü proje 9, ikincisi 6 öder, birincisi ise hiçbir şey ödemez. İki paylaşımın da adil olduğunu kontrol edin: her grup için toplam, en çok makinelerinin maliyeti kadardır. Ek maliyetler düşer ve göreceğimiz gibi bunun nedeni budur.

::: definition def:subm-base-polytope (Taban politopu ve polimatroid)
$f$, sonlu $E$ kümesinin alt kümeleri üzerinde, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon olsun. Şöyle koyun:
$$ P(f) = \{x \in \mathbb{R}^E : x(S) \le f(S) \text{, her küme için: } S \subseteq E\}, \qquad B(f) = \{x \in P(f) : x(E) = f(E)\} . $$ {#eq:subm-base}
$B(f)$ kümesine $f$'nin **taban politopu** (base polytope) denir. $f$ ayrıca monotonsa $\{x \in P(f) : x \ge 0\}$ kümesine $f$'nin **polimatroid**i (polymatroid) denir.
:::

$B(f)$'nin noktaları $f(E)$'nin adil paylaşımlarıdır. Bir eleman negatif olabilir: atölyenin $f$ fonksiyonunun $(2, -5, 1)$ paylaşımı vardır. $f(\emptyset) = 0$ koşulu gereklidir, çünkü $x(\emptyset) = 0$'dır. Bir fonksiyonun $\emptyset$'deki değeri başkaysa önce bu değeri her yerde çıkarın.

$B(f)$ neden sınırlıdır? $x \in B(f)$ ve $e \in E$ için $x_e \le f(\{e\})$ ve $x_e = x(E) - x(E - e)$'dir. Demek ki
$$ f(E) - f(E - e) \le x_e \le f(\{e\}) . $$ {#eq:subm-box}
Her eleman, $e$'nin son ek değeri ile ilk ek değeri arasındadır. $B(f)$ kümesi sonlu sayıda doğrusal eşitsizlikle verilir ve sınırlıdır, dolayısıyla boş değilse bir [[polytope|politoptur]]. Monoton bir $f$ için @eq:subm-box eşitsizliğinin sol yanı en az 0'dır, dolayısıyla $B(f)$ polimatroidin içindedir. Bir matroidin $r$ rank fonksiyonu için polimatroid, matroid politopudur (@thm:mati-polytope) ve $B(r)$ tabanların dışbükey örtüsüdür (@exr:subm-matroid-base).

## Açgözlü algoritma

$e_1, \dots, e_n$, $E$'nin bir sırası ve $E_i = \{e_1, \dots, e_i\}$ onun ilk $i$ elemanı olsun; $E_0 = \emptyset$'dir. Sıranın *açgözlü vektörünün* elemanları şunlardır:
$$ x_{e_i} = f(E_i) - f(E_{i-1}) \qquad (i = 1, \dots, n) . $$ {#eq:subm-greedy}
Demek ki her $i$ için $x(E_i) = f(E_i)$'dir: ilk $i$ eleman tam olarak kendi maliyetini öder.

::: theorem thm:subm-greedy (Edmonds: taban politopu için açgözlü algoritma) {lean="none: Mathlib has no base polytopes; checked by the Go tests"}
$f$, $E$'nin alt kümeleri üzerinde, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon ve $\lvert E \rvert = n \ge 1$ olsun. $w \in \mathbb{R}^E$ olsun ve elemanları $w_{e_1} \ge \dots \ge w_{e_n}$ olacak biçimde sıralayın. $x$, bu sıranın açgözlü vektörü olsun.

1. $x$ vektörü $B(f)$'dedir ve $wx = \sum_e w_e x_e$'yi $B(f)$ üzerinde maksimize eder. Maksimum şudur:
$$ \sum_{i=1}^{n-1} (w_{e_i} - w_{e_{i+1}}) f(E_i) + w_{e_n} f(E) . $$ {#eq:subm-greedy-value}
$w \ge 0$ ise $x$, $wx$'i $P(f)$ üzerinde de maksimize eder.
2. $B(f)$'nin köşeleri tam olarak $E$'nin sıralarının açgözlü vektörleridir.
3. $f$'nin bütün değerleri tam sayıysa $B(f)$'nin bütün köşeleri tam sayı noktalarıdır.
:::

::: proof
*$x$ vektörü $B(f)$'dedir.* $x(E) = f(E)$'dir. $x(S) \le f(S)$ olduğunu $\lvert S \rvert$ üzerinden tümevarımla gösteriyoruz. $S = \emptyset$ için iki yan da 0'dır. $S \neq \emptyset$ için $e_j$, $S$'nin sırada en son gelen elemanı olsun. O zaman $S \cup E_{j-1} = E_j$ ve $S \cap E_{j-1} = S - e_j$ olur. $S$ ve $E_{j-1}$ için alt modülerlik şunu verir:
$$ x_{e_j} = f(E_j) - f(E_{j-1}) \le f(S) - f(S - e_j) . $$
Tümevarımla $x(S - e_j) \le f(S - e_j)$'dir. İki eşitsizliğin toplamı $x(S) \le f(S)$'dir.

*En iyisi odur.* Her $z$ vektörü için $z_{e_i} = z(E_i) - z(E_{i-1})$'dir. Bunu $wz$'de yerine koyun ve $z(E_i)$'li terimleri bir araya getirin:
$$ wz = \sum_{i=1}^{n-1} (w_{e_i} - w_{e_{i+1}}) z(E_i) + w_{e_n} z(E) . $$ {#eq:subm-abel}
$w_{e_i} - w_{e_{i+1}}$ çarpanları negatif değildir. $z \in B(f)$ için $z(E_i) \le f(E_i)$ ve $z(E) = f(E)$'dir. Demek ki $wz$ en çok @eq:subm-greedy-value sayısı kadardır. $z = x$ için eşitlik vardır, çünkü $x(E_i) = f(E_i)$'dir. $w_{e_n} \ge 0$ ise $z(E) \le f(E)$ yeter ve sınır bütün $z \in P(f)$ için geçerlidir.

*Köşeler.* $v$ bir köşe olsun. @thm:pldy-faces teoreminin 5. maddesi gereğince $\{v\}$ bir yüzdür, dolayısıyla bir $w$ için $v$, $B(f)$ üzerinde $\max wx$'in tek optimumudur. Bu $w$ için açgözlü vektör de optimaldir, demek ki $v$'dir. Tersine, herhangi bir sıra alın ve elemanlara $w_{e_i} = n - i$ ağırlıklarını verin. Bütün $w_{e_i} - w_{e_{i+1}}$ çarpanları 1'dir. Demek ki $z \in B(f)$ yalnızca bütün $i$'ler için $z(E_i) = f(E_i)$ ise optimaldir ve bu, $z$'nin bütün elemanlarını belirler. Açgözlü vektör tek optimumdur, dolayısıyla bir köşedir. Madde 3, madde 2 ile @eq:subm-greedy eşitliğinden çıkar.
:::

İspat, dual programın bir çözümünü içerir. $w \ge 0$ için, $i < n$ olmak üzere $y_{E_i} = w_{e_i} - w_{e_{i+1}}$ ve $y_E = w_{e_n}$ sayıları negatif değildir ve $e \in S$ olan $y_S$'lerin toplamı her $e$ için $w_e$'dir. Öbür bütün kümelerin sayısı 0'dır. Demek ki *kümeleri bir $E_1 \subset E_2 \subset \dots \subset E_n$ zinciri oluşturan bir optimal dual çözüm vardır* ve $w$'nin elemanları tam sayıysa onunkiler de tam sayıdır. Kısım 9.7 buna ihtiyaç duyar.

@fig:subm-greedy, iki eleman üzerinde $f(\{1\}) = 3$, $f(\{2\}) = 2$ ve $f(\{1, 2\}) = 4$ değerlerini alan bir fonksiyon için iki sırayı da gösterir. Her adım, eşitsizliklerin izin verdiği kadar ileri gider.

::: figure fig:subm-greedy {fig=c7-subm-greedy width=0.62}
Gri bölge, iki eleman üzerindeki bir fonksiyon için $P(f)$'nin bir parçasıdır, kalın doğru parçası ise $B(f)$'dir. Düz çizgili yol önce 1 elemanını alır ve $(3, 1)$ köşesinde biter. Kesikli yol önce 2 elemanını alır ve $(2, 2)$'de biter.
:::

::: example ex:subm-hexagon (Bir altıgen)
$E = \{1, 2, 3\}$ ve $g = 0, 3, 5, 6$ olmak üzere $f(S) = g(\lvert S \rvert)$ olsun. $g$'nin adımları 3, 2, 1'dir. Düşerler, dolayısıyla $f$ alt modülerdir. Bir sıranın birinci elemanı 3, ikincisi 2, sonuncusu 1 alır. Demek ki $B(f)$'nin köşeleri 3, 2, 1 sayılarının altı sırasıdır. Politop $x_1 + x_2 + x_3 = 6$ düzlemindedir. Eşitsizlikleri $x_e \le 3$ ve $x_e + x_{e'} \le 5$'tir; ikinci tür, üçüncü elemanın en az 1 olduğunu söyler. @fig:subm-hexagon altıgeni gösterir.

$5x_1 + x_2 + 4x_3$'ü maksimize edelim. Ağırlıklar 1, 3, 2 sırasında azalır. Demek ki $x = (3, 1, 2)$'dir ve maksimum $15 + 1 + 8 = 24$'tür. @eq:subm-greedy-value formülü aynı sayıyı verir: $(5 - 4) \cdot 3 + (4 - 1) \cdot 5 + 1 \cdot 6 = 24$.
:::

::: figure fig:subm-hexagon {fig=c7-subm-hexagon width=0.85}
$g = 0, 3, 5, 6$ olmak üzere $g(\lvert S \rvert)$'nin taban politopu, kendi düzleminde çizilmiş olarak. Her köşenin yanında 1, 2, 3 elemanlarının ona ait sırası yazılıdır. Komşu köşeler, sırada yan yana duran iki elemanın birbiriyle değiştirilmesiyle ayrılır. $(2, 2, 2)$ noktası merkezdir.
:::

İki sıra aynı köşeyi verebilir. Atölyenin $f$ fonksiyonu için altı sıra yalnızca dört köşe verir:

| Sıra | 1 2 3 | 1 3 2 | 2 1 3 | 2 3 1 | 3 1 2 | 3 2 1 |
| --- | --- | --- | --- | --- | --- | --- |
| $x_1$ | 2 | 2 | $-4$ | $-8$ | $-2$ | $-8$ |
| $x_2$ | $-5$ | $-5$ | 1 | 1 | $-5$ | 1 |
| $x_3$ | 1 | 1 | 1 | 5 | 5 | 5 |

2 ve 3 numaralı projelerin ortak makinesi yoktur. Bu yüzden sırada komşuysalar hangisinin önce geldiği fark etmez.

Bir köşe $n$ soruya mal olur, çünkü $f(\emptyset) = 0$ bilinir. Demek ki $B(f)$'nin yaklaşık $2^n$ eşitsizliği olduğu hâlde, doğrusal bir fonksiyon $B(f)$ üzerinde $n$ soruyla ve ağırlıkların bir kez sıralanmasıyla maksimize edilir. $wx$'in minimumu için ağırlıkların *artan* sırasını alın, çünkü bu, $-w$ için maksimumdur.

::: check chk:subm-base
1. Makineler için gereken 15'in hangi paylaşımı 2, 1, 3 sırasına aittir?
2. $5x_1 + x_2 + 4x_3$'ü altıgen üzerinde minimize edin.
3. $f(\emptyset) = 0$ olan hangi alt modüler $f$ fonksiyonları için $B(f)$'nin yalnızca bir noktası vardır?
4. $f$, $f(\emptyset) = 0$ olan monoton bir fonksiyon olsun ve bazı ağırlıklar negatif olsun. Polimatroidin hangi vektörü $wx$'i maksimize eder? Açgözlü vektörü değiştirin.
:::
