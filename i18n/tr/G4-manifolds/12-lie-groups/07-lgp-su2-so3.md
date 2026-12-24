---
title: SU(2) ve SO(3)
source: content/G4-manifolds/12-lie-groups/07-lgp-su2-so3.md
source_hash: "a1f6130b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$ uzayını, gerçek kısmı $0$ olan saf kuaterniyonlarla, yani $v = bi + cj + dk$ ile özdeşleştirin. Bir birim kuaterniyon $q$ için $v \mapsto q v \bar{q}$ dönüşümünün bir dönme olduğu ortaya çıkar. $q = i$ alın. O zaman $i \, i \, \bar{i} = i$, ayrıca $i \, j \, \bar{i} = -ij i = -k i = -j$ ve $i \, k \, \bar{i} = -iki = ji = -k$ olur. Yani $q = i$, $i$-ekseni etrafında $\pi$ kadar dönmeyi verir. $q = (1 + i)/\sqrt{2}$ için aynı hesap $j \mapsto k$ ve $k \mapsto -j$ verir. Bu, $i$-ekseni etrafında $\pi/2$ kadar dönmedir. Dönmenin açısı, $q$'nun $1$'den açısının iki katıdır ve bu yarım açı, bu kısımdaki her şeyin kaynağıdır.

$v$ ve $w$ saf kuaterniyonları için @eq:lgp-hamilton çarpım kuralları şunu verir:
$$ vw = -\, v \cdot w + v \times w , $$ {#eq:lgp-pure-product}
burada nokta ve çarpı işaretleri $\mathbb{R}^3$'ün iç çarpımı ve vektörel çarpımıdır. Özel olarak $v^2 = -\lVert v \rVert^2$ olur ve $v \perp w$ iken $vw = -wv$ olur. Bir $p$ kuaterniyonu ancak ve ancak $\bar{p} = -p$ ise saftır ve $\overline{pq} = \bar{q} \, \bar{p}$ olur.

::: theorem thm:lgp-su2-so3 (SO(3)'ün çift örtüsü) {lean="none: the proof is long and is left to a later pass"}
Bir $q \in S^3$ birim kuaterniyonu için saf $v$ üzerinde $\rho(q)(v) = q v \bar{q}$ olsun.

1. $\rho(q) \in SO(3)$ olur ve $q \mapsto \rho(q)$ dönüşümü bir $\rho \colon S^3 \to SO(3)$ Lie grubu homomorfizmasıdır.
2. Saf bir birim kuaterniyon $\mathbf{n}$ ve $\theta \in \mathbb{R}$ için, $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} \, \mathbf{n}$ ise $\rho(q)$, $R(\mathbf{n}, \theta)$ dönmesidir.
3. $\rho$ örtendir ve çekirdeği $\{1, -1\}$'dir.
4. Saf $w$ için $d\rho_1(w) = 2\hat{w}$ olur. Dolayısıyla $\rho$ bir yerel difeomorfizmadır ve $S^3 / \{\pm 1\} = \mathbb{R}P^3$ uzayından $SO(3)$ üzerine bir difeomorfizma indükler.
:::

::: proof
1. $v$ saf ise $\overline{q v \bar{q}} = q \bar{v} \bar{q} = -q v \bar{q}$ olur. Böylece $\rho(q)(v)$ saftır ve $\rho(q)$ doğrusaldır. $|q v \bar{q}| = |q| \, |v| \, |\bar{q}| = |v|$ olduğundan $\rho(q)$ ortogonaldir. Ayrıca $\rho(pq)(v) = pq v \bar{q} \bar{p} = \rho(p) \rho(q) (v)$ olur ve $\rho(q)$'nun elemanları $q$'nun koordinatlarında ikinci dereceden polinomlardır. Böylece $\rho$, $O(3)$'e giden pürüzsüz bir homomorfizmadır. $q \mapsto \det \rho(q)$ fonksiyonu bağlantılı $S^3$ üzerinde süreklidir, değerleri $\pm 1$'dir ve $q = 1$'de $1$'dir. Dolayısıyla $\rho(q) \in SO(3)$ olur.
2. $c = \cos\frac{\theta}{2}$ ve $s = \sin\frac{\theta}{2}$ yazın. $q$, $\mathbf{n}$ ile değişmeli olduğu için $\rho(q)(\mathbf{n}) = q \bar{q} \mathbf{n} = \mathbf{n}$ olur. $v \perp \mathbf{n}$ saf olsun. O zaman $v \mathbf{n} = -\mathbf{n} v$ olur, dolayısıyla $v \bar{q} = v(c - s\mathbf{n}) = (c + s\mathbf{n}) v = qv$ elde edilir. Bu nedenle şu bulunur:
$$ \rho(q)(v) = q^2 v = (c^2 - s^2 + 2cs \, \mathbf{n}) v = \cos\theta \, v + \sin\theta \, \mathbf{n} \times v , $$
burada @eq:lgp-pure-product ve $\mathbf{n} \cdot v = 0$ kullanılır. Bu, $\mathbf{n}^{\perp}$ düzleminde $\mathbf{n}$ etrafında $\theta$ kadar dönmedir.
3. @lem:smf-axis gereğince her dönme bir $R(\mathbf{n}, \theta)$'dır, dolayısıyla 2. madde gereğince $\rho$ örtendir. $\rho(q) = I$ ise her saf $v$ için $qv = vq$ olur. $q = a + bi + cj + dk$ ile $qi = iq$ bağıntısı $c = d = 0$ verir ve $qj = jq$ bağıntısı $b = 0$ verir. Yani $q = a = \pm 1$ olur.
4. Saf $w$ için $q(t) = (1 + tw)/|1 + tw|$ eğrisinde $q(t) = 1 + tw + O(t^2)$ olur. Böylece @eq:lgp-pure-product gereğince $\rho(q(t))(v) = v + t(wv - vw) + O(t^2) = v + 2t \, w \times v + O(t^2)$ olur. Yani $d\rho_1(w) = 2\hat{w}$ ve bu birebirdir. İki uzayın da boyutu $3$ olduğundan $d\rho_1$ bir izomorfizmadır. $\rho \circ L_q = L_{\rho(q)} \circ \rho$ eşitliğinden her $q$ için $d\rho_q$ bir izomorfizmadır ve @thm:tgt-inverse-function gereğince $\rho$ bir yerel difeomorfizmadır. 3. madde gereğince $\rho(p) = \rho(q)$ ancak ve ancak $p = \pm q$ ise olur. Böylece $\rho$, $\mathbb{R}P^3 = S^3/\{\pm 1\}$ uzayından $SO(3)$ üzerine bir birebir örten dönüşüm indükler. Bu dönüşüm bir yerel difeomorfizmadır, dolayısıyla bir difeomorfizmadır.
:::

$\rho$ homomorfizmasına **SO(3)'ün çift örtüsü** (double cover of SO(3)) ya da spin çift örtüsü denir. @eq:lgp-quaternion-matrix içindeki matrislerle bu, bir $SU(2) \to SO(3)$ homomorfizmasıdır ve 4. madde, türevinin @sec:lgp-lie-algebra içindeki $\mathfrak{su}(2)$ tabanı $X_k$'yi $A_k$'ye gönderdiğini söyler. Böylece orada bulunan $\mathfrak{su}(2) \cong \mathfrak{so}(3)$ Lie cebiri izomorfizması, izomorfizma olmayan bir grup dönüşümünün türevidir. 4. madde ayrıca @prop:smf-so3-ball için ikinci bir ispat verir (@fig:lgp-su2 örtüyü çizer). Yarıçapı $\pi$ olan yuvarda $\theta \mathbf{n}$ noktası, $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ için $\rho(q)$'dur. Yani yuvar, $S^3$'ün gerçek kısmı en az $0$ olan kapalı üst yarısının görüntüsüdür ve sınır noktaları ikişer ikişer yapıştırılmıştır.

::: figure fig:lgp-su2 {fig=g4-lgp-su2 width=1.0}
$\rho \colon S^3 \to SO(3)$ çift örtüsü. (a) $S^3$'ün $q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2} k$ büyük çemberi; $S^3$'ün $-i$ noktasından stereografik görüntüsünde çizilmiştir ve $q$ ile $-q$ aynı renkle işaretlidir. İkisi de aynı dönmeye gider. (b) Bir çemberin kare alma dönüşümü: iç çember üzerinde $q$'nun $\frac{\theta}{2}$ açısı, dış çember üzerinde ona karşılık gelen $\rho(q)$'nun $\theta$ açısı. $\theta$ dış çemberi bir kez dolaşırken iç nokta yarıya kadar, $1$'den $-1$'e gider.
:::

$R(\mathbf{n}, \theta)$ dönmesi $\theta = 2\pi$ olduğunda $I$'ya döner ama onun yükseltmesi $q(\theta) = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$, $-1$'e varır. $1$'e dönmesi için $\theta = 4\pi$ gerekir. Bu, kuantum mekaniğinde spinin kökenidir: bir elektronun durumları $SO(3)$ üzerinde değil, $SU(2)$ üzerinde yaşar.

## Örtünün hesabı

$q = a + bi + cj + dk$ için $\rho(q)$ matrisi, $e_1, e_2, e_3 = i, j, k$ olmak üzere $q e_j \bar{q}$ ifadesi açılarak @eq:lgp-pure-product kullanılarak bulunur:
$$ \rho(q) = \begin{pmatrix} a^2 + b^2 - c^2 - d^2 & 2(bc - ad) & 2(bd + ac) \\ 2(bc + ad) & a^2 - b^2 + c^2 - d^2 & 2(cd - ab) \\ 2(bd - ac) & 2(cd + ab) & a^2 - b^2 - c^2 + d^2 \end{pmatrix} . $$ {#eq:lgp-rotation-matrix}
Elemanlar ikinci derecedendir, dolayısıyla 3. maddenin söylediği gibi $q$ ve $-q$ aynı matrisi verir. Grafik programları dönmeleri bu nedenle birim kuaterniyon olarak saklar: dönmelerin çarpımı bir kuaterniyon çarpımına mal olur ve yuvarlama hataları $|q|$'ya bölünerek giderilir.

::: algorithm alg:lgp-su2-so3 (Bir birim kuaterniyonun dönmesi)
girdi: bir birim kuaterniyon $q = a + bi + cj + dk$.

1. $j = 1, 2, 3$ için $e_j$, $i, j, k$ kuaterniyonlarının $j$-incisi olsun.
2. İki Hamilton çarpımıyla $v = q e_j \bar{q}$ hesaplayın.
3. $v$'nin $i, j, k$ koordinatlarını $j$-inci sütuna yazın.

çıktı: $\rho(q)$'nun @eq:lgp-rotation-matrix matrisi.
:::

```go file=examples/G4/liegroup/liegroup.go region=su2so3
// Quat is the quaternion a + b i + c j + d k.
type Quat [4]float64

// QMul returns the Hamilton product pq, with i^2 = j^2 = k^2 = ijk = -1.
func QMul(p, q Quat) Quat {
    return Quat{
        p[0]*q[0] - p[1]*q[1] - p[2]*q[2] - p[3]*q[3],
        p[0]*q[1] + p[1]*q[0] + p[2]*q[3] - p[3]*q[2],
        p[0]*q[2] - p[1]*q[3] + p[2]*q[0] + p[3]*q[1],
        p[0]*q[3] + p[1]*q[2] - p[2]*q[1] + p[3]*q[0],
    }
}

// Conj returns the conjugate a - b i - c j - d k.
func Conj(q Quat) Quat { return Quat{q[0], -q[1], -q[2], -q[3]} }

// RotationOf returns the matrix of the map v -> q v q* on the pure quaternions, for a unit quaternion q. Its
// column j is q e_j q*, where e_1, e_2, e_3 are i, j, k.
func RotationOf(q Quat) Mat {
    r := Zero(3)
    for j := 0; j < 3; j++ {
        var e Quat
        e[j+1] = 1
        v := QMul(QMul(q, e), Conj(q))
        for i := 0; i < 3; i++ {
            r[i][j] = v[i+1]
        }
    }
    return r
}
```

Testler rastgele birim kuaterniyonlar için `RotationOf(q)` matrisinin ortogonal ve determinantının $1$ olduğunu, $q$ ve $-q$'nun aynı matrisi verdiğini ve $\rho(pq) = \rho(p) \rho(q)$ olduğunu kontrol eder. Bir eksen ve açı için ayrıca $\cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$'nin `RotationOf` değerini $\theta\mathbf{n}$ için @eq:lgp-rodrigues ile karşılaştırır. Bu, @thm:lgp-su2-so3 teoreminin 2. maddesinin kayan noktalı sayılarla test edilmesidir.

## Küçülmeyen bir döngü

$t \in [0, 2\pi]$ için $\gamma(t) = R(e_3, t)$, $SO(3)$ içinde $I$ noktasında bir döngü olsun ve $\gamma^2$, $t \in [0, 4\pi]$ için $R(e_3, t)$ döngüsü, yani iki kez dolaşan döngü olsun. Bunları karşılaştırmak için yolları $\rho$ üzerinden yükseltiriz. $g \in SO(3)$ için $\rho(q_g) = g$ olacak şekilde bir $q_g$ seçin ve şu kümeyi tanımlayın:
$$ V_g = \{ A \in SO(3) : \operatorname{tr}(g^{-1}A) > -1 \} , $$
bunlar $|\theta| < \pi$ olan $g \, R(\mathbf{n}, \theta)$ dönmeleridir. $V_I$ üzerinde $\rho$'nun bir tersini yazarız. $A \in V_I$ için $s(A) = a + bi + cj + dk$ olsun; burada
$$ a = \tfrac{1}{2}\sqrt{1 + \operatorname{tr} A} , \qquad (b, c, d) = \frac{(A_{32} - A_{23}, \; A_{13} - A_{31}, \; A_{21} - A_{12})}{4a} . $$ {#eq:lgp-section}
$V_I$ üzerinde $\operatorname{tr} A > -1$ olduğundan orada $a > 0$ olur ve $s$ süreklidir. $S^3$ içinde $q = a + bi + cj + dk$ için @eq:lgp-rotation-matrix, $\operatorname{tr} \rho(q) = 3a^2 - b^2 - c^2 - d^2 = 4a^2 - 1$ verir. Elemanlar ayrıca $\rho(q)_{32} - \rho(q)_{23} = 4ab$, $\rho(q)_{13} - \rho(q)_{31} = 4ac$ ve $\rho(q)_{21} - \rho(q)_{12} = 4ad$ verir. Dolayısıyla $\rho(q) = A \in V_I$ ise $a \ne 0$ olur ve $a > 0$ iken $s(A) = q$, $a < 0$ iken $s(A) = -q$ olur. $\rho$ örten olduğundan $\rho \circ s$, $V_I$'nın birim dönüşümüdür ve $\rho^{-1}(V_I)$, $a > 0$ olan $s(V_I)$ ile $a < 0$ olan $-s(V_I)$ kümelerinin ayrık birleşimidir. $\rho(q_g q) = g \rho(q)$ olduğundan $\rho^{-1}(V_g)$ ters görüntüsü $q_g \rho^{-1}(V_I)$'dır; bu da $\pm q_g \, s(V_I)$ açık kümelerinin ayrık birleşimidir. Bunların her birinde $\rho$, $V_g$ üzerine sürekli bir birebir örten dönüşümdür ve sürekli tersi $A \mapsto \pm q_g \, s(g^{-1}A)$'dır.

::: lemma lem:lgp-lifting (Çift örtü üzerinden yükseltme) {lean="none: this library has not stated it yet"}
$K$, $[a, b]$ aralığı ya da $[a, b] \times [c, d]$ dikdörtgeni olsun, $f \colon K \to SO(3)$ sürekli olsun, $k_0$, $K$'nın bir köşesi olsun ve $\rho(q_0) = f(k_0)$ olsun. O zaman $\rho \circ \tilde{f} = f$ ve $\tilde{f}(k_0) = q_0$ koşullarını sağlayan tek bir sürekli $\tilde{f} \colon K \to S^3$ vardır.
:::

::: proof
Teklik: $\tilde{f}_1$ ve $\tilde{f}_2$ böyle iki yükseltme ise @thm:lgp-su2-so3 teoreminin 3. maddesi gereğince her $k$ noktasında $\tilde{f}_2(k) = \pm \tilde{f}_1(k)$ olur. $\tilde{f}_2 = \tilde{f}_1$ olan küme ile $\tilde{f}_2 = -\tilde{f}_1$ olan küme kapalıdır, ayrıktır ve $K$'yı örter. $K$ bağlantılı olduğundan ve birincisi $k_0$'ı içerdiğinden birincisi $K$'nın tamamıdır. Varlık: $f^{-1}(V_g)$ kümeleri kompakt $K$'nın bir açık örtüsünü oluşturur. Bu örtünün bir Lebesgue sayısı $\lambda > 0$ vardır: $K$ içinde yarıçapı $\lambda$ olan her yuvar bir üyenin içinde kalır. Değilse, $k_m$ merkezli $1/m$ yarıçaplı yuvarın hiçbir üyede kalmadığı $k_m \in K$ noktaları vardır. Bir alt dizi bir $k$ noktasına yakınsar. Bu nokta, yarıçapı $r$ olan bir yuvarla birlikte bir $f^{-1}(V_g)$ üyesinde yer alır ve $1/m < r/2$ ile $|k_m - k| < r/2$ olduğunda bu yuvar $k_m$ merkezli yuvarı içerir. Şimdi $K$'yı çapı $\lambda$'dan küçük olan küçük aralıklara ya da karelere bölün ve bunları $k_0$ köşesinden başlayarak satır satır sırayla alın. Her $Q$ parçası için bir $g$ ile $f(Q) \subseteq V_g$ olur ve $Q$, önceki parçaların birleşimiyle bağlantılı bir kümede kesişir; ilk parça için yalnızca $k_0$'da kesişir. $Q$ üzerinde $\tilde{f} = \pm q_g \, s(g^{-1} f)$ olsun; işaret, kesişim kümesinin bir noktasında önceki yükseltmeyle uyuşacak şekilde seçilir. O bağlantılı küme üzerinde teklik gereğince hepsinde uyuşur ve parçalar sürekli bir yükseltme oluşturacak şekilde birbirine uyar.
:::

::: proposition prop:lgp-loop ($2\pi$ kadar dönmelerin döngüsü) {lean="none: the proof needs the lemma on lifting through the double cover, which this library has not stated yet"}
1. $\gamma$ döngüsü, uç noktalarına göre $I$ noktasındaki sabit döngüye homotop değildir.
2. $\gamma^2$ döngüsü, uç noktalarına göre $I$ noktasındaki sabit döngüye homotoptur.
:::

::: proof
1. @thm:lgp-su2-so3 gereğince $\tilde{\gamma}(0) = 1$ olan $\gamma$ yükseltmesi $\tilde{\gamma}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$'dır ve $\tilde{\gamma}(2\pi) = -1$ olur. $H \colon [0, 2\pi] \times [0, 1] \to SO(3)$, $\gamma$'dan sabit döngüye $\{0, 2\pi\}$'ye göre bir homotopi (@def:fsp-homotopy) olsun; yani her $u$ için $H(0, u) = H(2\pi, u) = I$ olsun. Bunu @lem:lgp-lifting ile $\tilde{H}(0, 0) = 1$ olacak şekilde yükseltin. $t = 0$ kenarında $H = I$ olur, dolayısıyla $\tilde{H}(0, u) \in \{\pm 1\}$ olur ve kenar bağlantılı olduğundan bu sabit $1$'dir. $u = 0$ kenarında $\tilde{H}$, $\gamma$'yı $1$'den yükseltir, dolayısıyla $\tilde{H} = \tilde{\gamma}$ olur ve $\tilde{H}(2\pi, 0) = -1$ olur. Aynı şekilde her $u$ için $\tilde{H}(2\pi, u) = -1$ olur. $u = 1$ kenarında $\tilde{H}$, sabit döngüyü $1$'den yükseltir, dolayısıyla teklik gereğince sabit $1$'dir ve $\tilde{H}(2\pi, 1) = 1$ olur. Bu, $\tilde{H}(2\pi, 1) = -1$ ile çelişir.
2. $\gamma^2$'nin $1$'den yükseltmesi, $t \in [0, 4\pi]$ için $\tilde{\delta}(t) = \cos\frac{t}{2} + \sin\frac{t}{2} k$'dır. Bu, $i$ noktasını ıskalayan kapalı bir büyük çemberdir. @sec:smf-examples içindeki bir stereografik harita $\sigma$, $i$'yi kuzey kutbuna götüren bir $\mathbb{R}^4$ dönmesiyle bileştirilirse $S^3 \setminus \{i\}$ kümesini $\mathbb{R}^3$ üzerine homeomorf olarak gönderir. $\mathbb{R}^3$ içindeki $G(t, u) = (1 - u)\,\sigma(\tilde{\delta}(t)) + u\,\sigma(1)$ doğrusal homotopisi, $\sigma \circ \tilde{\delta}$ ile sabit $\sigma(1)$'i birleştirir. Uç noktaları sabit kalır, çünkü $\tilde{\delta}(0) = \tilde{\delta}(4\pi) = 1$ olduğundan $G(0, u) = G(4\pi, u) = \sigma(1)$ olur. O zaman $\rho \circ \sigma^{-1} \circ G$, $SO(3)$ içinde istediğimiz homotopidir ve iki ucunda da değeri $I$'dır.
:::

G5'in diliyle $SO(3)$'ün temel grubunun iki elemanı vardır ve $\gamma$ aşikâr olmayan elemandır. Kemer hilesi 2. maddeyi bir kemerle gösterir. Bir kemerin bir ucunu sabitleyin ve öbür ucunu kemerin doğrusu etrafında $2\pi$ kadar çevirin: serbest ucu çevirmeden hareket ettirerek bu bükülmeyi çözemezsiniz. $4\pi$ kadar çevirirseniz bükülme çözülebilir. Kemerin kesitleri $SO(3)$ içinde $I$'dan başlayan bir yol oluşturur ve serbest ucun hareketleri bir homotopi oluşturur. @fig:lgp-belt, ispattaki homotopiyi bir kemer olarak çizer.

::: figure fig:lgp-belt {fig=g4-lgp-belt width=1.0}
Kemer hilesi. (a) Bir ucu sabit, öbür ucu kemerin doğrusu etrafında $2\pi$ ve $4\pi$ kadar çevrilmiş iki kemer. $t$ yüksekliğindeki kesit $R(e_3, 2\pi t)$ ya da $R(e_3, 4\pi t)$ ile döndürülür. (b) @prop:lgp-loop önermesinin 2. maddesindeki homotopinin $4\pi$ kemerine uygulanan üç aşaması. Her aşamada $t$ yüksekliğindeki kesit $\rho \circ \sigma^{-1} \circ G$ dönmesiyle döndürülür ve son aşamada kemer düzdür.
:::

::: check chk:lgp-su2-so3
1. $q = (1 + j)/\sqrt{2}$ için $\rho(q)$ dönmesini bulun ve @eq:lgp-rotation-matrix ile kontrol edin.
2. Hangi birim kuaterniyonlar $\mathbf{n}$ etrafında $\pi$ kadar dönmeyi verir? Hangileri birim dönüşümü verir?
3. $q = \cos\frac{\theta}{2} + \sin\frac{\theta}{2}\mathbf{n}$ olsun. $q = \exp(\frac{\theta}{2}\mathbf{n})$ olduğunu gösterin; burada $\exp$, $S^3 = SU(2)$ grubunun üstel dönüşümüdür. Ayrıca @thm:lgp-homomorphism teoreminin 1. maddesinin öngördüğü gibi $\rho(\exp(\frac{\theta}{2}\mathbf{n})) = \exp(\theta\hat{\mathbf{n}})$ olduğunu gösterin.
:::
