---
title: Alıştırmalar
source: content/G2-classical-geometry/11-disc-half-plane/exercises.md
source_hash: "29416673"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:pdh-invert-line {level=1}
$\operatorname{Re} z = 1$ doğrusunun birim çembere göre evirtim altındaki görüntüsünü, üçlüsüyle, merkeziyle ve yarıçapıyla birlikte bulun.
:::

::: exercise exr:pdh-distance-disc {level=1}
$\mathbb{D}$ içinde $d(0, 1/2)$ ve $d(-1/2, 1/2)$ uzaklıklarını bulun. İkincinin birincinin iki katı olduğunu test edin.
:::

::: exercise exr:pdh-distance-half {level=1}
$\mathbb{U}$ içinde $d(i, 2i)$ ve $d(i, 2 + i)$ uzaklıklarını bulun.
:::

::: exercise exr:pdh-cross-ratio-conjugate {level=2}
Bir $\iota$ evirtiminin dört farklı noktayı, çapraz oranı eşlenik olan dört noktaya götürdüğünü gösterin: $(\iota a, \iota b; \iota c, \iota d) = \overline{(a, b; c, d)}$.
:::

::: exercise exr:pdh-half-turn {level=2}
$0 < |a| < 1$ ve $h(z) = (a - z)/(1 - \overline{a} z)$ olsun. $h$'nin $0$ ile $a$'nın yerini değiştiren bir $\mathbb{D}$ izometrisi olduğunu ve $h \circ h$'nin özdeşlik dönüşümü olduğunu gösterin. Bu hangi izometridir?
:::

::: exercise exr:pdh-orthogonal-through-two {level=2}
$z \ne 0$ noktası $\mathbb{D}$ içinde olsun. $z$'den geçen bir çemberin ancak ve ancak $1 / \overline{z}$'den geçiyorsa birim çembere dik olduğunu gösterin. Bunu kullanarak $\mathbb{D}$'nin $1/2$ ve $(1 + i)/2$ noktalarından geçen doğrusunu bulun.
:::

::: exercise exr:pdh-circumference-half {level=2}
@thm:pdh-circles teoremini kullanarak $\mathbb{U}$ içinde merkezi $i$ ve yarıçapı $r$ olan hiperbolik çemberi $z = i \cosh r + \sinh r \, e^{it}$ biçiminde yazın. Uzunluğunu @def:pdh-length tanımından bulun. $a > |b|$ için $\int_0^{2\pi} dt / (a + b \sin t) = 2\pi / \sqrt{a^2 - b^2}$ eşitliğini kullanabilirsiniz.
:::

::: exercise exr:pdh-triangle-area {level=2}
Açıları $\pi/2$, $\pi/4$ ve $\pi/6$ olan bir hiperbolik üçgenin alanını ve en uzun kenarının uzunluğunu bulun.
:::

::: exercise exr:pdh-classify-half {level=2}
$z \mapsto (2z + 1)/(z + 1)$, $z \mapsto (z - 1)/z$ ve $z \mapsto z/(z + 1)$ dönüşümlerinin $\mathbb{U}$ içindeki ve sınırındaki sabit noktalarını bulun. Hangisinin eliptik, hangisinin parabolik, hangisinin öteleme olduğunu söyleyin.
:::

::: exercise exr:pdh-horocycle-length {level=2}
$\operatorname{Im} z = 1$ horosiklinin $i$'den $t + i$'ye giden yayının uzunluğunun $|t|$ olduğunu ve $d(i, t + i) = 2 \operatorname{arsinh}(|t|/2)$ olduğunu gösterin. Büyük $t$ için ikisini karşılaştırın.
:::

::: exercise exr:pdh-inversion-circles-proof {level=3}
Evirtim çemberi $C$'nin $O$ merkezinden geçmeyen bir $K$ çemberi için @thm:pdh-inversion-circles teoreminin ikinci bir ispatını bir noktanın kuvvetiyle (@prop:cir-power) verin. $\iota_C(K)$'nin, $K$'nin $O$ merkezli bir homoteti altındaki görüntüsü olduğunu gösterin.
:::

::: exercise exr:pdh-disc-isometric-proof {level=3}
@thm:pdh-disc-isometric teoremini hesapla ispatlayın. $n$ birim uzay benzeri bir vektör, $B = n_1 + i n_2$, $x$ bir $\mathbf{H}^2$ noktası, $z = \sigma(x)$ ve $k = (1 - |z|^2) \langle x, n \rangle$ olsun. $\sigma(r_n x) = (z - kB)/(1 - k n_3)$ olduğunu ve bunun $z$'nin $C_n$'ye göre evirtimi olduğunu gösterin.
:::

::: exercise exr:pdh-area-gauss {level=3}
$0 < \theta < \pi$ için, iki ideal köşesi ve açısı $\pi - \theta$ olan bir sonlu köşesi bulunan bir üçgenin alanı $f(\theta)$ olsun. Bir ideal üçgenin içine bir $P$ noktası koyup onu üç köşeye birleştirerek $\theta_1 + \theta_2 + \theta_3 = \pi$ olduğunda $f(\theta_1) + f(\theta_2) + f(\theta_3) = \pi$ olduğunu gösterin. $f$'nin sürekli olduğunu ve $\theta$, $0$'a yakınsarken $0$'a yakınsadığını varsayın. Buradan $f(\theta) = \theta$ olduğunu çıkarın; bu, @thm:pdh-area-defect teoremini bu üçgenler için @prop:pdh-ideal-area önermesinden, hiçbir integral kullanmadan ispatlar.
:::

::: exercise exr:pdh-tiling-angles {level=3}
$p \ge 3$ olsun. $\mathbb{D}$ içinde köşeleri $s e^{2\pi i k/p}$ olan düzgün $p$-genin açılarının, $s$ $0$'dan $1$'e büyürken $(p - 2)\pi/p$'den $0$'a sürekli olarak değiştiğini gösterin. Buradan, açılar için kosinüs teoremini kullanmadan, $1/p + 1/q < 1/2$ olduğunda $\{p, q\}$ için bir karonun var olduğunu çıkarın.
:::

::: exercise exr:pdh-tiling-count {level=3 compute=true}
@alg:pdh-tiling algoritmasını $\{7, 3\}$ için $5$ derinliğine kadar çalıştırın ve karoları sayın. Aynısını $\{5, 4\}$ ve $\{4, 5\}$ için yapın. Sayıların büyümesini, bir diskin $4\pi \sinh^2(r/2)$ alanının büyümesiyle karşılaştırın.
:::

::: exercise exr:pdh-fuchsian {level=4 source=poincare1882}
Poincaré, açıları $\pi/l$, $\pi/m$ ve $\pi/n$ olan bir hiperbolik üçgenin kenarlarına göre yansımaların ürettiği grupları inceledi. $\pi/l$ açısıyla kesişen iki kenara göre yansımaların çarpımının $l$ mertebeli bir dönme olduğunu gösterin. $(l, m, n) = (2, 3, 7)$ için üçgenin alanını ve $\{7, 3\}$ döşemesinin bir karosunu oluşturan kopya sayısını bulun.
:::

::: exercise exr:pdh-beltrami {level=4 source=beltrami1868}
Beltrami, hiperbolik düzlemi doğruların kiriş olduğu bir diskte çizdi. $\mathbf{H}^2$'nin $x_3 = 1$ düzlemine $x \mapsto (x_1, x_2)/x_3$ merkezî izdüşümünün her doğruyu birim diskin bir kirişine götürdüğünü ve $\mathbb{D}$ içinde bunun $z \mapsto 2z / (1 + |z|^2)$ dönüşümü olduğunu gösterin.
:::

::: exercise exr:pdh-circle-limit {level=4 source=coxeter1979}
Escher'in Circle Limit III adlı ağaç baskısındaki beyaz yaylar doğru değildir. Coxeter bunların eşuzaklık eğrileri olduğunu gösterdi. Bu yaylar sınırla yaklaşık $80^\circ$'lik bir $\omega$ açısıyla kesişir ve kesin değer $\cos \omega = (2^{1/4} - 2^{-1/4})/2$ ile verilir [@coxeter1979]. Bir doğruya $h$ uzaklığındaki bir eşuzaklık eğrisinin sınırla, $\cosh h = 1 / \sin \varphi$ olan $\varphi$ açısıyla kesiştiğini gösterin. Sonra $\omega$'yı derece cinsinden ve beyaz yayların doğrularına olan $h$ uzaklığını bulun.
:::

## Konuşalım

- Disk ve yarı düzlem, aynı düzlemin iki resmidir. Hangi olguları birinde görmek daha kolaydır, hangi formüller daha basittir?
- Horosikl çemberlerin limitidir, eşuzaklık eğrisinin uçları da bir doğrununkilerle aynıdır. Öklid düzleminin bu eğrilere neden ihtiyacı yoktur?
- Escher, Circle Limit baskılarını Coxeter'in bir döşeme çiziminden yaptı. Bütün hiperbolik düzlemin bir sayfadaki resmi neyi gizler?
