---
title: Tek dönüşümler
source: content/G9-differential-topology/03-intersection-mod-2/06-mint-borsuk-ulam.md
source_hash: "2497d57b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Küreler arasındaki bir $f$ dönüşümü, $f(-\mathbf{x}) = -f(\mathbf{x})$ ise tektir. Tek olan bir $S^n \to S^n$ dönüşümü sabit bir dönüşüme deforme edilebilir mi? Böyle bir dönüşümün derecesi her zaman tek sayıdır, bu yüzden cevap hayırdır. Bu olgu Borsuk-Ulam teoremidir [@borsuk1933] ve $n$ kümeyi aynı anda yarıya böler.

## Tek olan bir dönüşümün derecesi

::: lemma lem:mint-odd-smooth (Tek dönüşümler pürüzsüz yapılabilir) {lean="none: a step of the proof of the degree theorem for odd maps"}
Her sürekli tek $f \colon S^m \to S^k$ dönüşümü, hem pürüzsüz hem tek olan bir dönüşüme homotoptur.
:::

::: proof
@lem:trnv-euclidean gereğince $|g_0 - f| < 1$ olan pürüzsüz bir $g_0 \colon S^m \to \mathbb{R}^{k+1}$ vardır. $g_1(\mathbf{x}) = \frac12 (g_0(\mathbf{x}) - g_0(-\mathbf{x}))$ olsun. Bu dönüşüm pürüzsüz ve tektir. $f$ tek olduğundan $|g_1 - f| < 1$ olur, bu yüzden $f(\mathbf{x})$ noktasından $g_1(\mathbf{x})$ noktasına giden doğru parçası $\mathbf{0}$ noktasını içermez. Doğru parçalarının noktalarını uzunluklarına bölün. Bu, $f$'den $g_1/|g_1|$ dönüşümüne bir homotopidir.
:::

::: theorem thm:mint-odd-map (Tek dönüşümlerin derecesi 1'dir) {lean="none: Mathlib has no degree of a smooth map"}
$n \geq 1$ olsun ve $f \colon S^n \to S^n$ sürekli ve tek olsun. O hâlde $\deg_2 f = 1$ olur.
:::

İspat yalnızca bir yarım küre üzerinde sayar ve bunu yarım kürenin sınırıyla karşılaştırır. Bu sınır, boyutu bir eksik olan bir küredir.

::: proof
@lem:mint-odd-smooth gereğince $f$ pürüzsüz olsun. $H = \{\mathbf{x} \in S^n : x_0 \geq 0\}$ olsun; sınırı $E = \{x_0 = 0\} \cong S^{n-1}$ olur. $f(E)$ görüntüsü sıfır ölçülüdür. Bu yüzden Sard teoremi gereğince $f$'nin $\mathbf{a} \notin f(E)$ olan bir $\mathbf{a}$ regüler değeri vardır. $f$ tek olduğundan $-\mathbf{a}$ da bir regüler değerdir ve $-\mathbf{a} \notin f(E)$ olur.

$f(\mathbf{x}) = \mathbf{a}$ ve $\mathbf{x} \notin H$ ise $-\mathbf{x} \in H$ ve $f(-\mathbf{x}) = -\mathbf{a}$ olur. Dolayısıyla şu eşitlik geçerlidir:
$$ \# f^{-1}(\mathbf{a}) = \# \{\mathbf{x} \in H : f(\mathbf{x}) = \mathbf{a} \text{ veya } f(\mathbf{x}) = -\mathbf{a}\} . $$ {#eq:mint-half-count}
$\varphi \colon H \to \mathbf{a}^\perp \cong \mathbb{R}^n$, $\varphi(\mathbf{x}) = f(\mathbf{x}) - (f(\mathbf{x}) \cdot \mathbf{a})\mathbf{a}$ dönüşümü olsun. Sıfırları @eq:mint-half-count içindeki noktalardır ve bunların hiçbiri $E$ üzerinde değildir. $S^n$'nin $\pm\mathbf{a}$ noktalarındaki teğet uzayı $\mathbf{a}^\perp$ uzayıdır, bu yüzden orada $d\varphi$, $df$'ye eşittir ve $\mathbf{0}$, $\varphi$'nin bir regüler değeridir. Sıfırların sayısının tek olduğunu $n$ üzerinde tümevarımla gösterelim.

*$n = 1$.* $H$ yarım çemberi bir aralıktır ve $\varphi$ bunun üzerinde gerçek değerli bir fonksiyondur. $\varphi$, $E$ üzerinde tek olduğundan uçlarda $0$ olmayan, ters işaretli değerler alır. Türev $0$ olmadığından $\varphi$ her sıfırda işaret değiştirir. Bu yüzden sıfırların sayısı tektir.

*$n \geq 2$.* @prop:mint-winding önermesinin 3. maddesi gereğince sıfırların sayısı $W_2(\varphi|_E, \mathbf{0})$ sayısına denktir. Bu sayı $\varphi/|\varphi| \colon E \to S^{n-1}$ dönüşümünün derecesidir ve bu dönüşüm, boyutu $n - 1$ olan küreler arasında tek olan bir dönüşümdür. Tümevarım hipotezi gereğince bu derece $1$'dir.
:::

::: example ex:mint-odd-cube (Çember üzerinde küp alma)
$S^1$ üzerinde $f(z) = z^3$ ve $\mathbf{a} = i$ olsun, $H$ de üst yarı olsun. $x_0$ sanal kısım ise bu, $\{x_0 \geq 0\}$ kümesidir. $H$ üzerinde $\pm i$ değerleri $30^\circ$, $90^\circ$ ve $150^\circ$ açılarında alınır ve buralarda $f = i, -i, i$ olur. $90^\circ$ açısındaki nokta, $270^\circ$ açısındaki karşıtının yerine geçer. Bu yüzden $f^{-1}(i)$ kümesi $30^\circ$, $150^\circ$ ve $270^\circ$ açılarındaki noktalardan oluşur. @fig:mint-odd-map bunu ve $\varphi$ fonksiyonunu gösteriyor. Bu fonksiyon $z^3$'ün gerçek kısmıdır, yani $\cos 3\theta$ fonksiyonudur. Üç sıfırla $1$'den $-1$'e gider.
:::

::: figure fig:mint-odd-map {fig=g9-mint-odd-map width=0.9}
(a) Üst yarım çemberin $z^3 = \pm i$ olan üç noktası. İçi boş nokta, $90^\circ$ açısındaki noktanın karşıtıdır ve orada $z^3 = i$ olur. (b) Yarım çember üzerinde $\varphi(\theta) = \cos 3\theta$ fonksiyonu. Uçlardaki değerleri ters işaretlidir, bu yüzden basit sıfırlarının sayısı tektir.
:::

## Ortak sıfırlar

::: corollary cor:mint-common-zero (Borsuk-Ulam teoremi) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
$n \geq 1$ olsun.

1. Sürekli ve tek olan hiçbir $S^n \to S^{n-1}$ dönüşümü yoktur.
2. $n$ tane sürekli tek $S^n \to \mathbb{R}$ fonksiyonunun ortak bir sıfırı vardır.
3. Her sürekli $f \colon S^n \to \mathbb{R}^n$ için $f(\mathbf{x}) = f(-\mathbf{x})$ olan bir $\mathbf{x}$ vardır.
:::

::: proof
1. Böyle bir dönüşümün, $S^{n-1}$'i $S^n$'nin ekvatoru olarak içeren içerme dönüşümüyle bileşkesini alın. Sonuç, tek olan ama örten olmayan bir $S^n \to S^n$ dönüşümüdür, bu yüzden derecesi $0$'dır. Bu, @thm:mint-odd-map ile çelişir.
2. $f = (f_1, \dots, f_n)$ dönüşümünün sıfırı olmasaydı $f/|f|$, madde 1'deki gibi bir dönüşüm olurdu.
3. Madde 2'yi $f(\mathbf{x}) - f(-\mathbf{x})$ farkının bileşenleri için kullanın.
:::

G5, madde 3'ü $\mathbb{R}P^n$'nin kohomoloji halkasıyla ispatlar (@thm:cup-borsuk-ulam). Burada parite üzerine iki teorem yeterlidir.

::: corollary cor:mint-ham-sandwich (Bir hiperdüzlem $n$ kümeyi yarıya böler) {lean="none: Mathlib has no theorem of Borsuk and Ulam"}
$n \geq 1$ olmak üzere $A_1, \dots, A_n \subset \mathbb{R}^n$ sınırlı ölçülebilir kümeler olsun. Öyle bir hiperdüzlem vardır ki her $i$ için hiperdüzlemin her iki tarafı da $A_i$'nin hacminin yarısını içerir.
:::

::: proof
$\mathbf{x}' \in \mathbb{R}^n$ olmak üzere $\mathbf{x} = (x_0, \mathbf{x}') \in S^n$ için $D_{\mathbf{x}} = \{\mathbf{y} \in \mathbb{R}^n : \mathbf{x}' \cdot \mathbf{y} + x_0 > 0\}$ olsun ve $f_i$ şöyle tanımlansın:
$$ f_i(\mathbf{x}) = \operatorname{vol}(A_i \cap D_{\mathbf{x}}) - \operatorname{vol}(A_i \cap D_{-\mathbf{x}}) . $$
Her $f_i$ tektir. $\mathbf{x}' \neq \mathbf{0}$ olan noktalarda baskın yakınsaklık gereğince süreklidir, çünkü $\mathbf{x}' \cdot \mathbf{y} + x_0 = 0$ hiperdüzleminin hacmi $0$'dır. $\mathbf{x}' = \mathbf{0}$ olan iki noktanın yakınında sabittir, çünkü kümeler sınırlıdır ve bir tarafta kalır. @cor:mint-common-zero gereğince ortak bir $\mathbf{x}$ sıfırı vardır. $\mathbf{x}' \neq \mathbf{0}$ ise $\mathbf{x}$'in hiperdüzlemi bütün kümeleri yarıya böler. $\mathbf{x}' = \mathbf{0}$ ise bütün $i$ değerleri için $f_i(\mathbf{x}) = \pm \operatorname{vol}(A_i) = 0$ olur ve her hiperdüzlem bu işi görür.
:::

Bu sonuç $n = 2$ için düzlemdeki iki sınırlı kümeyi bir doğruyla, $n = 3$ için üç cismi bir düzlemle yarıya böler. Düzlemdeki üç küme için geçerli değildir: merkezleri bir doğru üzerinde olmayan üç diskin, hepsini yarıya bölen ortak bir doğrusu yoktur.

::: check chk:mint-borsuk-ulam
1. Mod 2 derecesi $0$ olan, tek bir fonksiyon anlamında değil, $f(-\mathbf{x}) = -f(\mathbf{x})$ anlamında tek olan bir $S^2 \to S^2$ dönüşümü var mıdır? Tek olan bir $S^1 \to S^2$ dönüşümü var mıdır?
2. Şu anda yeryüzünün, sıcaklığı ve hava basıncı aynı olan iki karşıt noktası vardır. Neyi varsayıyorsunuz?
3. @thm:mint-odd-map için verilen ispatın $n = 1$ durumunda, $\mathbf{a}$'nın bir regüler değer olduğunu nerede kullanırız?
:::
