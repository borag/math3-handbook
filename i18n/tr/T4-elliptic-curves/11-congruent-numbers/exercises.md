---
title: "Alıştırmalar"
source: content/T4-elliptic-curves/11-congruent-numbers/exercises.md
source_hash: "9bd2e7c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:cnum-area-six {level=1}
$(12, 36)$ noktası $E_6 : y^2 = x^3 - 36x$ üzerindedir. Üçlüsünü @eq:cnum-to-triangle ile bulun ve bunun alanı 6 olan bir üçgen olduğunu kontrol edin. Sonra üçlüyü @eq:cnum-to-point ile geri gönderin.
:::

::: exercise exr:cnum-four {level=1}
4 bir kongrüent sayı mıdır? İki yolla cevap verin: bir üçgeni ölçekleyerek ve $E_4$ ile $E_1$ arasında bir izomorfizmayla.
:::

::: exercise exr:cnum-tunnell-one {level=1}
Tunnell'in $A(1)$ ve $B(1)$ ile $C(1)$ ve $D(1)$ sayılarını elle hesaplayın. Bunlar 1 ve 2 sayıları hakkında ne söyler?
:::

::: exercise exr:cnum-lean {level=1 lean=true}
$(-3, 9)$ noktasının $y^2 = x^3 - 36x$ üzerinde olduğunu Lean'de ispatlayın. Önce $\mathbb{Q}$ içindeki $9^2 = (-3)^3 - 36 \cdot (-3)$ özdeşliğini `norm_num` ile ispatlayın. Sonra `E6 : WeierstrassCurve ℚ := ⟨0, 0, 0, -36, 0⟩` tanımını yapın ve `WeierstrassCurve.Affine.equation_iff` ile `norm_num` kullanarak `E6.toAffine.Equation (-3) 9` ifadesini ispatlayın.
:::

::: exercise exr:cnum-thirty-four {level=1}
$(-2, 48)$ noktasının $E_{34}$ üzerinde olduğunu kontrol edin. Verdiği, alanı 34 olan üçgeni bulun; alanını ve hipotenüsünü kontrol edin.
:::

::: exercise exr:cnum-area-seven {level=2}
$(25, 120)$ noktası $E_7$ üzerindedir. Üçgenini bulun ve @fig:cnum-opening ile karşılaştırın. Sonra, dik kenarlar bu sırada olmak üzere, $(35/12, 24/5, 337/60)$ üçlüsünün noktasını bulun ve @sec:cnum-torsion kısmındaki @alg:cnum-search çıktısıyla karşılaştırın.
:::

::: exercise exr:cnum-counts-five-eleven {level=2}
$A(5)$, $B(5)$, $A(11)$ ve $B(11)$ sayılarını, çözümleri listeleyerek elle hesaplayın. @thm:cnum-tunnell teoreminin 5 ve 11 hakkında ne söylediğine karar verin.
:::

::: exercise exr:cnum-progression {level=2}
$n$'nin ancak ve ancak $r^2 - n$, $r^2$ ve $r^2 + n$ sayılarının hepsi rasyonel sayıların karesi olacak biçimde bir $r$ rasyonel sayısı varsa kongrüent sayı olduğunu gösterin. Bunu kullanarak ortak farkı 6 olan üç kare ve ortak farkı 7 olan üç kare bulun.
:::

::: exercise exr:cnum-torsion-five {level=2}
(a) $\tilde{E}_5(\mathbb{F}_3)$ grubunun noktalarını listeleyin ve $E_5(\mathbb{Q})_{\mathrm{tors}}$ grubunu, Dirichlet teoremi olmadan, @thm:tors-reduction-injective teoreminden çıkarın. (b) $P = (-4, 6)$ noktasının sonsuz mertebeli olduğunu çıkarın. (c) $2P$ noktasını ve üçgenini hesaplayın ve alanın 5 olduğunu kontrol edin.
:::

::: exercise exr:cnum-twist-five {level=2}
$n = 1, 2, 3, 4$ için $E_n$ eğrisinin $\mathbb{F}_5$ üzerindeki noktalarını listeleyerek sayın. $5 = 1^2 + 2^2$ eşitliğini kullanarak @eq:cnum-twist-count ile karşılaştırın.
:::

::: exercise exr:cnum-scaling {level=2}
$k \geq 1$ bir tam sayı olsun. $E_n$ eğrisinden $E_{nk^2}$ eğrisine giden $(x, y) \mapsto (k^2x, k^3y)$ izomorfizmasının, bir $(a, b, c) \in \mathcal{T}_n$ üçlüsünün noktasını $(ka, kb, kc) \in \mathcal{T}_{nk^2}$ üçlüsünün noktasına gönderdiğini gösterin. Bunu $k = 2$ ile $(3, 4, 5)$ üzerinde kontrol edin.
:::

::: exercise exr:cnum-compute {level=2 compute=true}
(a) `examples/T4/congruent` paketinin `Counts` fonksiyonuyla, @thm:cnum-tunnell ölçütünün sağlanmadığı karesiz $n < 1000$ sayılarını listeleyin ve 8 modülündeki her sınıfta kaç tane olduğunu sayın. (b) Sonucu $n \leq 50$ için Bölüm 5'teki 2-inişle karşılaştırarak kontrol edin: hangi $n$'lerin Selmer rankı $s = 0$'dır ve hangi sayı $s > 0$ olduğu hâlde ölçütü sağlamaz? (c) $n \equiv 1, 2, 3 \pmod 8$ olan hangi $n < 1000$ sayıları için ölçüt sağlanır?
:::

::: exercise exr:cnum-triangles-points-proof {level=3}
Bu alıştırma, @thm:cnum-triangles-points için çemberin rasyonel noktaları (@prop:dio-rational-circle) üzerinden ikinci bir ispat verir. $(a, b, c) \in \mathcal{T}_n$ olsun ve $t = (c - a)/b$ alın. (a) $a/c = (1 - t^2)/(1 + t^2)$ ve $b/c = 2t/(1 + t^2)$ olduğunu, yani bunun çemberin $t$ parametreli noktası olduğunu gösterin. (b) $ab = 2n$ eşitliğini $t$ ve $c$ cinsinden yazın ve $x = n/t$ ile $y = n^2(1 + t^2)/(t^2c)$ sayılarının $y^2 = x^3 - n^2x$ denklemini sağladığını çıkarın. (c) Bunun @eq:cnum-to-point noktası olduğunu gösterin. (d) Adımları tersine çevirerek ters dönüşümü bulun.
:::

::: exercise exr:cnum-torsion-proof {level=3}
Bu alıştırma, @thm:cnum-torsion için Mazur teoremi (@thm:tors-mazur) üzerinden ikinci bir ispat verir. (a) $E_n(\mathbb{Q})_{\mathrm{tors}}$ grubunun mertebesi 4'ten büyükse, $E_n$ eğrisinin mertebesi 3 ya da 4 olan bir rasyonel noktası olduğunu gösterin. (b) $2P = (n, 0)$ olan bir $P$ noktasının $x^2 - 2nx - n^2 = 0$ denklemini sağladığını, $2P = (0, 0)$ ve $2P = (-n, 0)$ eşitliklerinin ise imkânsız olduğunu gösterin. (c) @eq:tors-psi3 bölme polinomunu kullanarak hiçbir rasyonel $x$'in, mertebesi 3 olan bir noktanın $x$-koordinatı olmadığını gösterin. (d) Sonucu çıkarın.
:::

::: exercise exr:cnum-twist-count-proof {level=3}
Bu alıştırma, @prop:cnum-twist-count için karakter toplamları kullanmayan ikinci bir ispat verir. $p$, $p \nmid n$ koşulunu sağlayan ve tek sayı olan bir asal olsun ve $f(x) = x^3 - x$ alın. (a) $n \equiv m^2 \pmod p$ ise $E_n$ ve $E_1$ eğrilerinin $\mathbb{F}_p$ üzerinde izomorf olduğunu gösterin. (b) $n$, $p$ modülünde bir kare değilse, her $x \in \mathbb{F}_p$ için $y^2 = f(x)$ ve $ny^2 = f(x)$ denklemlerinin toplam 2 çözümü olduğunu gösterin. (c) (b) durumunda $\#E_1(\mathbb{F}_p) + \#E_n(\mathbb{F}_p) = 2p + 2$ olduğunu çıkarın ve ispatı bitirin.
:::

::: exercise exr:cnum-congruent-rank-proof {level=3}
(a) @thm:cnum-torsion teoremini kullanarak, kongrüent bir $n$ sayısının pozitif ranklı bir $E_n$ eğrisi verdiğinin ikinci bir ispatını verin. (b) @thm:cnum-congruent-rank teoreminin @sec:cnum-curve kısmındaki ispatı $n$'nin karesiz olduğunu varsaydı. $n = 24$ ve $(6, 8, 10)$ üçgeni için hangi adımın bozulduğunu bulun ve karesiz $n$'ye indirgemenin bunu neden onardığını açıklayın.
:::

::: exercise exr:cnum-fermat1670 {level=4 source=fermat1670}
Fermat'nın Diofantos VI.26 hakkındaki notu, kenarları tam sayı olan bir dik üçgenin alanının hiçbir zaman bir kare olmadığını ispatlar [@fermat1670]. (a) $X^4 - Y^4 = Z^2$ denkleminin sıfırdan farklı tam sayılardaki bir çözümünün, $E_1$ eğrisinin $(X^2/Y^2, XZ/Y^3)$ noktasını verdiğini gösterin. (b) Alanı 1 olan bir üçgenin, @eq:cnum-to-point ve @thm:cnum-triangles-points üzerinden böyle bir çözüm verdiğini gösterin. (c) Notu, gerekirse bir çeviriden, okuyun ve onun inişinin hangi adımının Kısım 11.2'de $E_1$ eğrisinin bir noktasını yarıya bölmeye karşılık geldiğini söyleyin.
:::

::: exercise exr:cnum-tunnell1983 {level=4 source=tunnell1983}
Tunnell'in ispatı ağırlığı $3/2$ olan iki modüler form kullanır [@tunnell1983]. Bunlardan biri şu çarpımdır:
$$ g = q \prod_{k \geq 1} (1 - q^{8k})(1 - q^{16k}) \sum_{m \in \mathbb{Z}} q^{2m^2} = \sum_{n \geq 1} g_n q^n . $$
(a) $n < 40$ tek sayıları için $g_n$ sayılarını çarpımdan hesaplayın ve $A(n) - 2B(n) = -2g_n$ olduğunu kontrol edin. (b) $q^{2m^2}$ yerine $q^{4m^2}$ koyun ve $n$ tek sayıları için $C(n) - 2D(n)$ ile bağıntıyı bulun. (c) Tunnell'in ana teoreminin ifadesini okuyun ve parçalarını @thm:cnum-tunnell teoreminin maddeleriyle eşleştirin.
:::

## Konuşalım

1. @eq:cnum-to-point dönüşümü için neden $c \neq a$ gerekir ve $\mathcal{T}_n$ kümesinin bir üçlüsü için bu neden hiçbir zaman bozulmaz?
2. @prop:cnum-tunnell-table, 50'ye kadar olan listeyi hiçbir sanı kullanmadan ispatlar. Ölçütü geçen büyük bir $n$ için ispatın hangi parçası zorlaşır ve neden?
3. Öğretin: Tunnell'in sayılarının neden sonlu olduğunu ve bir bilgisayarın bunları nasıl bulduğunu @fig:cnum-ellipsoid ile açıklayın.
4. Proje: $E_{53}$ ya da $E_{79}$ üzerinde bir nokta bulun. @alg:cnum-search aramasını daha büyük bir sınırla yapmak ya da dördüncü derece eğriler olarak yazılmış $ny^2 = x^3 - x$ eğrileri üzerinde arama yapmak, başlamanın iki yoludur.
