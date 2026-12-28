---
title: Riemann küresi
source: content/N5-complex-analysis/01-holomorphic/04-hol-riemann-sphere.md
source_hash: "43a8b6d9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$1/z$ fonksiyonu $0$ noktasında tanımlı değildir ve $z \to 0$ iken $|1/z|$ sınırsız büyür. Bu davranışa bir değer vermek yararlıdır. Düzleme bir $\infty$ noktası ekleriz ve sonucu kompakt bir metrik uzay, yani bir küre yaparız.

## Genişletilmiş düzlem

::: definition def:hol-extended-plane (Genişletilmiş düzlem)
$\infty$ yeni bir nokta olmak üzere $\hat{\mathbb{C}} = \mathbb{C} \cup \{ \infty \}$ kümesine **genişletilmiş karmaşık düzlem** (extended complex plane) denir.
:::

::: lean def:hol-extended-plane
:::

Şu kuralları kullanırız: $z \in \mathbb{C}$ için $z + \infty = \infty$; $z \neq 0$ için $z \cdot \infty = \infty$ ve $z / 0 = \infty$; $z \in \mathbb{C}$ için $z / \infty = 0$. $\infty + \infty$, $0 \cdot \infty$, $0/0$ ve $\infty/\infty$ ifadeleri tanımsız kalır. Tek bir $\infty$ noktası vardır; bir $+\infty$ noktası ile bir $-\infty$ noktası yoktur: düzlemde her yön sonsuzdaki aynı noktaya gider.

## Stereografik izdüşüm

$S = \{ X \in \mathbb{R}^3 : X_1^2 + X_2^2 + X_3^2 = 1 \}$ birim küre ve $N = (0, 0, 1)$ onun kuzey kutbu olsun. $\mathbb{C}$'yi $\mathbb{R}^3$ içine $X_3 = 0$ düzlemi olarak yerleştiririz; $z = x + iy$ sayısı $(x, y, 0)$ noktasına karşılık gelir. $N$ ile $(x, y, 0)$ noktasından geçen doğru $S$'yi bir noktada daha keser. @fig:hol-stereographic bunu, $N$ ve gerçek eksenden geçen bir kesitte gösteriyor.

::: figure fig:hol-stereographic {fig=n5-hol-stereographic width=0.55}
Kürenin $N$ ve gerçek eksenden geçen bir kesiti. $N$'den $2$ noktasına çizilen doğru küreyi üst yarıda $(0.8, 0.6)$ noktasında keser. $\tfrac12$ noktasından geçen doğru küreyi alt yarıda $(0.8, -0.6)$ noktasında keser. Birim çemberin dışındaki noktalar kürenin üst yarısına, içindeki noktalar alt yarısına gider.
:::

::: definition def:hol-stereographic (Stereografik izdüşüm)
$P(\infty) = N$ olan ve aşağıdaki eşitliği sağlayan $P \colon \hat{\mathbb{C}} \to S$ dönüşümüne **stereografik izdüşüm** (stereographic projection) denir:
$$ P(z) = \frac{1}{|z|^2 + 1} \big( 2x, \; 2y, \; |z|^2 - 1 \big) \qquad \text{şu değerler için: } z = x + iy \in \mathbb{C} . $$ {#eq:hol-stereographic}
:::

::: lean def:hol-stereographic
:::

Formül, $N + t((x, y, 0) - N) = (tx, ty, 1 - t)$ doğrusundan gelir. Bu doğru, $t^2|z|^2 + (1 - t)^2 = 1$ olduğunda, yani $t = 0$ ve $t = 2/(|z|^2 + 1)$ için $S$ üzerindedir. $P$ dönüşümü, $\hat{\mathbb{C}}$'den $S$ üzerine birebir örtendir. Tersi $N$'yi $\infty$'a, $S$'nin $N$'den farklı bir $X$ noktasını şu noktaya gönderir:
$$ P^{-1}(X) = \frac{X_1 + i X_2}{1 - X_3} . $$ {#eq:hol-stereographic-inverse}
Birim çember sabit kalır, $\mathbb{D}$ diski $S$'nin alt yarısına gider ve $0$ güney kutbuna gider.

::: definition def:hol-riemann-sphere (Riemann küresi)
$\chi(z, w) = |P(z) - P(w)|$ uzaklığıyla donatılmış $\hat{\mathbb{C}}$ genişletilmiş düzlemine **Riemann küresi** (Riemann sphere) denir. Bu uzaklık, görüntülerin $S$ üzerindeki Öklid uzaklığıdır. $\chi$ uzaklığına **kiriş uzaklığı** (chordal distance) denir.
:::

::: lean def:hol-riemann-sphere
:::

$P$ birebir olduğundan ve Öklid uzaklığı bir metrik olduğundan kiriş uzaklığı da bir metriktir. @eq:hol-stereographic ile yapılan bir hesap şunu verir:
$$ \chi(z, w) = \frac{2 |z - w|}{\sqrt{1 + |z|^2} \sqrt{1 + |w|^2}}, \qquad \chi(z, \infty) = \frac{2}{\sqrt{1 + |z|^2}} . $$ {#eq:hol-chordal}
Demek ki $\chi(z, w) \le 2|z - w|$ olur ve $\mathbb{C}$'nin her sınırlı kümesinde kiriş uzaklığı ile $|z - w|$ uzaklığının yakınsak dizileri aynıdır. $\mathbb{C}$'de bir $z_n$ dizisi, ancak ve ancak $|z_n| \to \infty$ ise kiriş uzaklığında $\infty$'a yakınsar.

::: proposition prop:hol-sphere-compact (Riemann küresi kompakttır)
$(\hat{\mathbb{C}}, \chi)$ metrik uzayı kompakttır.
:::

::: proof
Tanım gereği $P$, $(\hat{\mathbb{C}}, \chi)$ uzayından Öklid uzaklığına sahip $S$ üzerine bir [[isometry|izometridir]]. $S$ küresi $\mathbb{R}^3$ içinde kapalı ve sınırlıdır, bu yüzden Heine-Borel teoremine (@thm:cpt-heine-borel) göre kompakttır. İzometriler kompaktlığı korur.
:::

::: lean prop:hol-sphere-compact
:::

Böylece karmaşık sayıların her dizisinin, $\hat{\mathbb{C}}$ içinde bir karmaşık sayıya ya da $\infty$'a yakınsayan bir alt dizisi vardır. $z \to \infty$ iken $f(z) \to L$ limiti, $w \to 0$ iken $f(1/w) \to L$ demektir. $f(z) \to \infty$ ise $|f(z)| \to \infty$ demektir.

## Çemberler çemberlere gider

$S$ üzerindeki bir çember, $S$'nin $0$ merkezine uzaklığı $1$'den küçük olan bir düzlemle kesişimidir. $\mathbb{C}$ içindeki doğruları $\infty$'dan geçen çemberler olarak sayarız; böylece bir $L$ doğrusu $L \cup \{\infty\}$ kümesini temsil eder. @fig:hol-sphere-circles düzlemin bir doğrusunu ve bir çemberini, $S$ üzerindeki görüntüleriyle birlikte gösteriyor.

::: figure fig:hol-sphere-circles {fig=n5-hol-sphere-circles width=0.6}
$X_3 = 0$ düzleminin üstündeki $S$ küresi. $x = \tfrac12$ doğrusu, $S$ üzerinde $N$'den geçen bir çembere gider. Bu çember $X_1 + X_3/2 = \tfrac12$ düzlemi üzerindedir. $|z - \tfrac32| = \tfrac12$ çemberi, $N$'den geçmeyen bir çembere gider. Kürenin arkasında kalan parçalar kesikli çizilmiştir.
:::

::: theorem thm:hol-stereographic-circles (Çemberler ve doğrular çemberlere gider)
Stereografik izdüşüm, $\mathbb{C}$'nin her çemberini $S$ üzerinde $N$'den geçmeyen bir çembere, $\mathbb{C}$'nin her doğrusunu ise $\infty$ ile birlikte $S$ üzerinde $N$'den geçen bir çembere dönüştürür. $S$ üzerindeki her çember bu yollardan biriyle ortaya çıkar.
:::

::: proof
$\Pi$, $(a_1, a_2, a_3) \neq 0$ olmak üzere $a_1 X_1 + a_2 X_2 + a_3 X_3 = a_0$ düzlemi olsun. $z = x + iy \in \mathbb{C}$ için @eq:hol-stereographic ifadesini $\Pi$'nin denkleminde yerine koyup $|z|^2 + 1$ ile çarpın. O zaman ancak ve ancak şu denklem sağlanıyorsa $P(z) \in \Pi$ olur:
$$ (a_3 - a_0)(x^2 + y^2) + 2a_1 x + 2a_2 y - (a_3 + a_0) = 0 . $$ {#eq:hol-circle-equation}
$a_3 \neq a_0$ ise, yani $N \notin \Pi$ ise, bu bir çemberin, bir noktanın ya da boş kümenin denklemidir. $a_3 = a_0$ ise, yani $N \in \Pi$ ise, bu bir doğrunun denklemidir, çünkü bu durumda $(a_1, a_2) \neq 0$ olur (aksi halde $\Pi$, $S$'yi yalnızca $N$'de kesen $X_3 = 1$ düzlemi olurdu). Böylece $\Pi \cap S$ çemberinin $P^{-1}$ altındaki görüntüsü $\mathbb{C}$'nin bir çemberi ya da doğrusudur. Bu görüntü bir nokta ya da boş küme değildir, çünkü $P^{-1}$ birebir örtendir ve $\Pi \cap S$ sonsuzdur.

Tersine, $c = c_1 + ic_2$ ve $\rho > 0$ olmak üzere $|z - c|^2 = \rho^2$ çemberinin denklemi $x^2 + y^2 - 2c_1 x - 2c_2 y + |c|^2 - \rho^2 = 0$ biçimindedir. Bu denklem, $a_1 = -c_1$, $a_2 = -c_2$ ve $a_3 - a_0 = 1$, $a_3 + a_0 = \rho^2 - |c|^2$ olacak şekilde seçilen $a_3, a_0$ için @eq:hol-circle-equation denklemidir. $2a_1 x + 2a_2 y = 2a_0$ doğrusu ise $a_3 = a_0$ ile @eq:hol-circle-equation denklemidir. Her iki durumda da $P$ eğriyi $\Pi \cap S$ içine gönderir ve ispatın birinci kısmına göre $P^{-1}(\Pi \cap S)$, aynı denkleme sahip bir çember ya da doğrudur. Dolayısıyla görüntü $\Pi \cap S$'nin tamamıdır.
:::

::: lean thm:hol-stereographic-circles
:::

Bölüm 9, çemberleri ve doğruları tek bir aile olarak ele almak için @thm:hol-stereographic-circles teoremini kullanır. Küre üzerinde $z \mapsto 1/z$ evirmesi, gerçek eksen etrafında $\pi$ açısıyla bir dönmedir (@exr:hol-inversion-sphere).

::: check chk:hol-riemann-sphere
1. $P(i)$, $P(1 + i)$ ve $P^{-1}(0, -\tfrac35, \tfrac45)$ değerlerini hesaplayın.
2. $\chi(0, \infty)$, $\chi(1, -1)$ ve $\chi(1, i)$ değerlerini hesaplayın.
3. $\mathbb{C}$'nin hangi kümesi $S$'nin ekvatoruna, hangi kümesi $X_1 = 0$ çemberine gider?
:::
