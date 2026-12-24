---
title: "Hopf lemması ve güçlü maksimum ilkesi"
source: content/N11-elliptic-equations/05-maximum-principles/03-emx-strong.md
source_hash: "a661a3c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Sınırdaki türev

Bir iç maksimumu olan harmonik bir fonksiyon, bölgesi bağlantılıysa sabittir. Hopf bunun, yalnızca zayıf ilkeyi ve iyi bir karşılaştırma fonksiyonunu gerektiren bir ispatını buldu. İspat sınırda başlar. $u$'nun en büyük olduğu bir sınır noktasında, dışa doğru normal yönündeki türev negatif değildir. N9'daki [[hopf-boundary-lemma|Hopf lemmasının]] genel bir biçimi olan sıradaki lemma bu türevin pozitif olduğunu söyler.

::: lemma lem:emx-hopf (Hopf lemması)
$B = B_R(y)$ bir yuvar, $x_0 \in \partial B$ ve $\nu = (x_0 - y) / R$ olsun. $L$, $B$'de diverjans dışı biçimde, sınırlı katsayılı ve düzgün eliptik olsun. $u$, $B$ üzerinde $C^2$ sınıfından ve $B \cup \{ x_0 \}$ üzerinde sürekli olsun, $B$'de $Lu \le 0$ ve her $x \in B$ için $u(x) < u(x_0)$ olsun. Şunlardan birinin sağlandığını varsayın:

1. $B$'de $c = 0$'dır;
2. $B$'de $c \ge 0$ ve $u(x_0) \ge 0$'dır;
3. $u(x_0) = 0$'dır ve $c$'nin işareti ne olursa olsun.

O zaman
$$ \liminf_{t \to 0^+} \frac{u(x_0) - u(x_0 - t \nu)}{t} > 0 . $$ {#eq:emx-hopf}
:::

::: proof
*Hazırlık.* $B_{R/2}(x_0 - \frac R2 \nu)$ yuvarı $\partial B$'ye yalnızca $x_0$'da değer. $B$'nin yerine bu yuvarı koyarız. O zaman $u$, $\bar B$ üzerinde süreklidir ve $\bar B \setminus \{ x_0 \}$ üzerinde $u < u(x_0)$'dır. Merkezi $0$ olsun ve yarıçapına yine $R$ deyin.

*Üç durum için bir ortak operatör.* $m = u(x_0)$ ve $w = u - m$ olsun, dolayısıyla $B$'de $w < 0$'dır. $L_0 = L - c$ olmak üzere $L_+ = L_0 + c_+$ olsun. O zaman $B$'de $L_+ w \le 0$'dır. 1 ve 2 durumlarında $c_+ = c$ ve $L_+ w = Lu - cm \le 0$'dır. 3\. durumda $w = u \le 0$ ve $L_+ u = Lu + c_- u \le 0$'dır.

*Karşılaştırma fonksiyonu.* $D = \{ \frac R2 < |x| < R \}$ halkasında, bir $k > 0$ sayısıyla, $h(x) = e^{-k |x|^2} - e^{-k R^2}$ olsun (@fig:emx-hopf). O zaman $D$'de $h > 0$ ve $|x| = R$ için $h = 0$'dır. $\partial_i h = -2k x_i e^{-k|x|^2}$ ve $\partial_{ij} h = (4k^2 x_i x_j - 2k \delta_{ij}) e^{-k|x|^2}$'dir; burada $\delta_{ij}$, $i = j$ için $1$, başka durumlarda $0$'dır. $h \le e^{-k|x|^2}$ ve $a_{ii} \le a_1$ olduğundan
$$ L_+ h \le e^{-k|x|^2} \Big( -4k^2 a_0 \frac{R^2}4 + 2k \big( n a_1 + R \lVert b \rVert_\infty \big) + \sup_B c_+ \Big) . $$
Büyük $k$ için parantez negatiftir. Böyle bir $k$'yi sabit tutarız. O zaman $D$'de $L_+ h < 0$'dır.

*Karşılaştırma.* $|x| = \frac R2$ iç küresi üzerinde sürekli $w$ fonksiyonu, bir $\delta > 0$ için, en çok $-\delta$'dır. Orada $\varepsilon h \le \delta$ olan bir $\varepsilon > 0$ seçin. O zaman iki küre üzerinde de $w + \varepsilon h \le 0$'dır ve $D$'de $L_+ (w + \varepsilon h) \le 0$'dır. Demek ki @thm:emx-weak teoreminin 2. maddesi gereğince $D$'de $w \le -\varepsilon h$'dir. $w(x_0) = 0$ ile şunu elde ederiz:
$$ \frac{u(x_0) - u(x_0 - t\nu)}{t} \ge \varepsilon \, \frac{h(x_0 - t \nu)}{t} \longrightarrow 2 \varepsilon k R \, e^{-k R^2} > 0 \qquad (t \to 0^+) . $$
:::

::: figure fig:emx-hopf {fig=n11-emx-hopf width=0.95}
(a) $U$'da, sınıra $x_0$'da değen bir yuvar ve gölgeli $\frac R2 < |x - y| < R$ halkası. (b) $R = 1$ ve $k = 2, 4, 8$ için, bir yarıçap üzerinde, $\frac R2$'deki değerine bölünmüş $h$ fonksiyonu. $|x| = R$ için $0$'dır ve oradaki eğimi $0$ değildir. Büyük $k$ için halkanın tamamında yarıçap boyunca dışbükeydir ve bu, $L_+ h < 0$ verir.
:::

Lemma $x_0$'da bir *iç yuvar* gerektirir: $U$'da, sınırında $x_0$ bulunan bir yuvar. $C^2$ sınıfından bir sınır için her noktada vardır. Açısı $\pi$'den küçük bir köşede yoktur ve orada lemma yanlıştır (@exr:emx-corner). Üçüncü durumu unutmayın: değme noktasındaki değer $0$ ise $c$'nin işareti hiçbir rol oynamaz.

## İçeride maksimum yok

::: theorem thm:emx-strong (Güçlü maksimum ilkesi)
$U$ bağlantılı olsun, sınırlı olabilir ya da olmayabilir. $L$, $U$'da diverjans dışı biçimde, sınırlı katsayılı ve düzgün eliptik olsun. $u$, $U$ üzerinde $C^2$ sınıfından ve $Lu \le 0$ olsun ve $u$'nun $U$'da $M$ maksimumu olsun, yani $U$'da $u \le M$ ve bir $x_1 \in U$ için $u(x_1) = M$ olsun. $c = 0$ olduğunu, ya da $c \ge 0$ ve $M \ge 0$ olduğunu, ya da $M = 0$ olduğunu varsayın. O zaman $U$'da $u = M$'dir.
:::

::: proof
$K = \{ x \in U : u(x) = M \}$ ve $V = U \setminus K$ olsun. $V$ kümesi açıktır ve boş olmadığını varsayarız. $U$ bağlantılı olduğundan ve $K$ boş olmadığından $V$, $U$'da kapalı değildir. Demek ki $V$'nin kapanışında bir $p \in K$ noktası vardır. $B_{2r}(p) \subset U$ olan bir $r > 0$ ve $|y - p| < r$ olan bir $y \in V$ noktası seçin.

$R$, $B_R(y) \cap K = \emptyset$ olan en büyük yarıçap olsun. O zaman $0 < R \le |y - p| < r$'dir, dolayısıyla $\bar B_R(y) \subset U$'dur ve $\partial B_R(y)$ küresi üzerinde bir $x_0 \in K$ noktası vardır. Yuvarda $u < M = u(x_0)$'dır. @lem:emx-hopf gereğince $u$'nun $x_0$'da $x_0 - y$ yönündeki türevi pozitiftir. Ama $u$'nun $x_0$ iç noktasında bir maksimumu vardır, dolayısıyla $\nabla u(x_0) = 0$'dır. Bu bir çelişkidir ve $V$ boştur.
:::

Bir üst çözüm için teoremi $-u$'ya uygulayın. $M = 0$ durumunu ifade edelim.

::: corollary cor:emx-positive (Pozitif ya da sıfır)
$U$ bağlantılı olsun ve $L$, $c$'nin işareti ne olursa olsun, @thm:emx-strong teoremindeki gibi olsun. $u$, $U$ üzerinde $C^2$ sınıfından ve $u \ge 0$ ve $Lu \ge 0$ olsun. O zaman $U$'da $u > 0$'dır ya da $U$'da $u = 0$'dır. Birinci durumda $x_0 \in \partial U$'nun bir iç yuvarı olsun ve $u$, $U \cup \{ x_0 \}$ üzerinde $C^1$ sınıfından ve $u(x_0) = 0$ olsun. O zaman $u$'nun $x_0$'da, yuvarın dışa doğru normali yönündeki türevi negatiftir.
:::

::: proof
$u$, $U$'nun bir noktasında $0$ ise $-u$'nun orada $0$ maksimumu vardır ve @thm:emx-strong, $u = 0$ verir. Son iddia, yuvarda $-u$ için, 3. durumda, @lem:emx-hopf lemmasıdır.
:::

::: example ex:emx-ordered (Birbirinden farklı iki sıralı çözüm birbirine değemez)
$U$ bağlantılı olsun, $f$, $\mathbb{R}$ üzerinde $C^1$ sınıfından olsun ve $u \le v$, $-\Delta u = f(u)$'nun, $U$ üzerinde $C^2$ sınıfından iki sınırlı çözümü olsun. Farkları $w = v - u \ge 0$ şunu sağlar:
$$ -\Delta w = f(v) - f(u) = -c \, w , \qquad c(x) = -\int_0^1 f' \big( u(x) + s w(x) \big) \, ds . $$ {#eq:emx-difference}
$c$ fonksiyonu sınırlıdır, işareti bilinmez. @cor:emx-positive gereğince her yerde $w > 0$'dır ya da her yerde $w = 0$'dır. Demek ki birbirinden farklı iki sıralı çözüm birbirine hiçbir zaman değmez.
:::

::: check chk:emx-strong
1. @lem:emx-hopf lemmasının ispatında neden yuvarın tamamında değil de bir halkada çalışırız?
2. $U = \mathbb{R}^2$'deki $u = x_1^2$ fonksiyonunun bir doğru üzerinde $0$ minimumu vardır ve $-\Delta u = -2$'dir. Bu, @cor:emx-positive ile neden çelişmez? $-\Delta u + cu \ge 0$ olan sınırlı bir $c$ bulabilir misiniz?
3. $U$, ayrık iki yuvarın birleşimi olsun. Sabit olmayan, $\Delta u = 0$ olan ve $U$'da bir maksimumu olan bir fonksiyon verin.
4. Bağlantılı bir $U$'da $-1 \le u \le 1$ ile $-\Delta u = u - u^3$ olsun. $U$'da $u = 1$, $u = -1$ ya da $-1 < u < 1$ olduğunu gösterin.
:::
