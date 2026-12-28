---
title: Silindirler, koniler ve süspansiyonlar
source: content/G5-algebraic-topology/01-homotopy/05-htpy-cylinder.md
source_hash: "2776b223"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

G1'deki üç yapıştırma, bir $X$ uzayından ve aralıktan yeni uzaylar kurar. Dönüşüm silindiri, her dönüşümü homotopi denkliği düzeyinde bir içermeye çevirir. Koni her zaman büzülebilirdir. Süspansiyon, bir kürenin boyutunu bir artırır.

## Dönüşüm silindiri

::: definition def:htpy-mapping-cylinder (Dönüşüm silindiri) {lean="none: Mathlib has no mapping cylinder"}
$f \colon X \to Y$ bir dönüşüm olsun. @def:spq-adjunction tanımındaki $(X \times I) \cup_g Y$ yapıştırma uzayına $f$'nin **dönüşüm silindiri** (mapping cylinder) denir ve $M_f$ ile gösterilir. Burada $X \times \{ 1 \}$ kapalı kümesi, $g(x, 1) = f(x)$ ile $Y$'ye eklenir.
:::

Yani $M_f$, $X \times I$ silindirinin $X \times \{ 1 \}$ üst yüzünün $f$ boyunca $Y$'ye yapıştırılmasıyla elde edilir. $(x, s)$ noktasının sınıfını $[x, s]$ ile yazarız, böylece $[x, 1] = f(x)$ olur. Alt yüz $X \times \{ 0 \}$, $j(x) = [x, 0]$ dönüşümüyle $M_f$ içinde $X$'in bir kopyasını verir. @fig:htpy-mapping-cylinder içindeki resim, çemberin $z \mapsto z^2$ dönüşümünün dönüşüm silindirini gösterir: $z$ üzerindeki her dikey doğru parçası, üst çemberin $z^2$ noktasında biter. Yani üst çemberin her noktasına iki doğru parçası ulaşır.

::: theorem thm:htpy-mapping-cylinder (Dönüşüm silindirinden hedef uzayına retraksiyon) {lean="none: the statement uses the mapping cylinder, which Mathlib does not have"}
$f \colon X \to Y$ bir dönüşüm olsun. O zaman $Y$, şu homotopi ile $M_f$'nin bir deformasyon retraktıdır:
$$ H([x, s], t) = [x, (1 - t) s + t] , \qquad H(y, t) = y . $$
Yani $M_f \simeq Y$.
:::

::: proof
Her $[x, s]$ noktası kendi doğru parçası boyunca üste kayar ve orada $Y$ ile $f(x)$ noktasında buluşur. $Y$'nin noktaları sabit kalır. @exr:htpy-mapping-cylinder-proof alıştırması, $H$'nin iyi tanımlı ve sürekli olduğunu kontrol etmenizi ister. Ana adım @lem:htpy-quotient-product lemmasıdır. Sonra @lem:htpy-deformation-equivalence, $M_f \simeq Y$ sonucunu verir.
:::

$r = H_1$ retraksiyonu $[x, s]$ noktasını $f(x)$ noktasına gönderir, yani $r j = f$ olur. Böylece her $f$ dönüşümü, $X$'i $M_f$ içine alt yüzü olarak koyan $j$ dönüşümü ile $r$ homotopi denkliğinin bileşkesidir. Homotopi denkliği düzeyinde her dönüşüm, bir alt uzayın içermesidir.

::: figure fig:htpy-mapping-cylinder {fig=g5-htpy-mapping-cylinder width=0.8}
Çember üzerinde $f(z) = z^2$ dönüşümünün dönüşüm silindirinin şematik resmi. Alt çember $X$, üst çember $Y$'dir. $X$'in $\theta$ açısındaki noktası üzerindeki doğru parçası, $Y$'nin $2\theta$ açısındaki noktasında biter. On altı doğru parçası çizilmiştir. $z$ ve $-z$ üzerindeki doğru parçaları aynı noktada biter. Oklar, $Y$ üzerine deformasyon retraksiyonunu gösterir.
:::

## Koni

G1'de @def:spq-adjunction tanımından sonra olduğu gibi, bir $X$ uzayı için $C X = (X \times I) / (X \times \{ 1 \})$ uzayına $X$ üzerindeki koni denir; bu, **uzay üzerinde koni** (cone on a space) kavramıdır. $X \times \{ 1 \}$ kümesinin sınıfı koninin tepe noktasıdır. Koni, $X$'ten bir noktaya giden dönüşümün dönüşüm silindiridir (@exr:htpy-cone-cylinder). $(p, t) \mapsto (1 - t) p$ dönüşümü, kompakt bir uzaydan Hausdorff bir uzaya giden sürekli ve birebir örten bir $C S^n \to D^{n+1}$ dönüşümü verir. Bu yüzden @thm:tcpt-homeomorphism gereğince $C S^n \cong D^{n+1}$ olur. $n = 1$ için bu, @exr:spq-cone-suspension alıştırmasıdır.

::: proposition prop:htpy-cone-contractible (Koniler büzülebilirdir) {lean="none: Mathlib has no cone on a space"}
Her $X$ uzayı için $C X$ konisinin tepe noktası üzerine bir deformasyon retraksiyonu vardır. Yani $C X$ büzülebilirdir.
:::

::: proof
$J((x, s), t) = (x, (1 - t) s + t)$ homotopisi ve ardından $C X$ üzerine bölüm dönüşümü, her $t$ için $X \times \{ 1 \}$ üzerinde sabittir. Bu yüzden @cor:htpy-quotient-homotopy gereğince $C X$ üzerinde bir $H$ homotopisi verir. Bu homotopi, birim dönüşümden tepe noktasındaki sabit dönüşüme gider ve tepe noktasını sabit tutar.
:::

$X$ uzayının kendisinin büzülebilir olması gerekmez: $C S^1$ büzülebilirdir, $S^1$ değildir. Koni ayrıca @prop:htpy-nullhomotopic-extends önermesini bütün uzaylara genişleten bir test verir. $f \colon X \to Y$ dönüşümü, ancak ve ancak $X$, $X \times \{ 0 \}$ alt yüzü olarak alındığında $C X$ üzerindeki bir dönüşüme genişliyorsa sıfıra homotoptur. $H$, $f$'den sabit bir dönüşüme giden bir homotopi ise $H$, $X \times \{ 1 \}$ üzerinde sabittir ve @thm:spq-quotient-universal gereğince $C X$ üzerinde bir dönüşüm verir. Tersine, bir $F$ genişletmesi $H(x, t) = F([x, t])$ homotopisini verir.

## Süspansiyon

$X \times [-1, 1]$ uzayında $X \times \{ 1 \}$ bir noktaya, $X \times \{ -1 \}$ başka bir noktaya çökertilerek elde edilen $S X$ uzayına $X$'in süspansiyonu denir; bu, **uzayın süspansiyonu** (suspension of a space) kavramıdır. Bu, $X$ üzerindeki iki koninin alt yüzleri boyunca yapıştırılmasıdır (@fig:htpy-cone-suspension).

::: proposition prop:htpy-suspension-sphere (Kürelerin süspansiyonları) {lean="none: Mathlib has no suspension of a space"}
$n \ge 0$ için $S(S^n)$ süspansiyonu $S^{n+1}$'e homeomorftur.
:::

::: proof
$g \colon S^n \times [-1, 1] \to S^{n+1} \subseteq \mathbb{R}^{n+1} \times \mathbb{R}$ dönüşümü şöyle olsun:
$$ g(p, t) = \bigl( \sqrt{1 - t^2} \, p, \, t \bigr) . $$
Bu dönüşüm süreklidir ve $|g(p, t)|^2 = (1 - t^2) + t^2 = 1$ olur. Örtendir: $S^{n+1}$'in $|t| < 1$ olan bir $(u, t)$ noktası $g(u / |u|, t)$ noktasıdır ve $(0, \pm 1)$ kutupları $g(p, \pm 1)$ noktalarıdır. $S^n \times \{ 1 \}$ kümesini kuzey kutbuna, $S^n \times \{ -1 \}$ kümesini güney kutbuna gönderir ve diğer noktalarda birebirdir. Bu yüzden @thm:spq-quotient-universal gereğince $S(S^n)$'den $S^{n+1}$ üzerine sürekli bir birebir örten dönüşüm verir. Süspansiyon, kompakt bir uzayın görüntüsü olarak kompakttır ve $S^{n+1}$ Hausdorff'tur, bu yüzden bu dönüşüm bir homeomorfizmadır (@thm:tcpt-homeomorphism).
:::

$n = 0$ için iki noktalı $S^0$'ın süspansiyonu, iki ucundan birleştirilmiş iki doğru parçasıdır, yani bir çemberdir. $n = 1$ için çemberin süspansiyonu $S^2$ küresidir ve $S^1 \times \{ t \}$ çemberleri onun enlem çemberleridir.

::: figure fig:htpy-cone-suspension {fig=g5-htpy-cone-suspension width=0.9}
(a) Bir çember üzerindeki koni: $t$, $0$'dan $1$'e büyürken $S^1 \times \{ t \}$ çemberleri tepe noktasına doğru büzülür. (b) Bir çemberin süspansiyonu: $t$, $-1$'den $1$'e giderken yarıçapı $\sqrt{1 - t^2}$ olan $S^1 \times \{ t \}$ çemberleri, @prop:htpy-suspension-sphere gereğince $S^2$ küresini oluşturur.
:::

## Bir uzayın iki retraktı

::: proposition prop:htpy-common-retract (Bir uzayın iki deformasyon retraktı)
$A$ ve $B$ ikisi de bir $Z$ uzayının deformasyon retraktı ise $A$ ve $B$ aynı homotopi tipine sahiptir.
:::

::: proof
@lem:htpy-deformation-equivalence gereğince $A$'nın ve $B$'nin $Z$ içindeki içermeleri homotopi denklikleridir. Yani $A \simeq Z$ ve $Z \simeq B$ olur. $\simeq$ uzaylar üzerinde bir denklik bağıntısı olduğundan $A \simeq B$ elde edilir (@sec:htpy-equivalence).
:::

::: lean prop:htpy-common-retract
:::

Örneğin $1 \le |x| \le 2$ kapalı dairesel halkasının, @prop:htpy-punctured-space içindeki radyal hareketle hem iç çemberi hem dış çemberi üzerine deformasyon retraksiyonu vardır. Daha az belirgin bir örnek, @prop:htpy-theta içindeki $\varphi \colon \Theta \to S^1 \vee S^1$ çökertmesinin $M_\varphi$ dönüşüm silindiridir. Bu silindirin @thm:htpy-mapping-cylinder gereğince $S^1 \vee S^1$ üzerine, aşağıdaki @prop:htpy-hep-retract gereğince de teta çizgesi üzerine bir deformasyon retraksiyonu vardır. @prop:htpy-common-retract önermesinin karşıtı da doğrudur ve @sec:htpy-extension kısmında ifade edilir: aynı homotopi tipindeki iki uzay, bir uzayın deformasyon retraktlarıdır.

::: check chk:htpy-cylinder
1. $X$'in birim dönüşümünün dönüşüm silindiri nedir? Bir noktanın $I$ içine içermesinin dönüşüm silindiri nedir?
2. $z \mapsto z^2$ dönüşümünün dönüşüm silindirinde, $X \times I$'nın hangi noktaları $Y$'nin $1$ noktasına yapıştırılmıştır?
3. $I$ aralığının süspansiyonu, homeomorfizma düzeyinde nedir?
:::
