---
title: "Birman-Schwinger ilkesi"
source: content/N12-spectral-theory/11-trace-ideals-weyl-law/05-trid-birman-schwinger.md
source_hash: "5c67948f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$-\Delta + V$'nin $\mathbb{R}^3$'te kaç bağlı durumu vardır? Deneme fonksiyonları alt sınırlar verir. Burada bir üst sınır buluruz.

$V \le 0$, $L^1(\mathbb{R}^3) \cap L^\infty(\mathbb{R}^3)$'te olsun, $W = |V|^{1/2}$ olsun ve $H^2(\mathbb{R}^3)$ üzerinde $H = -\Delta + V$ olsun. @thm:essp-schrodinger gereğince $H$ öz-eşleniktir ve negatif spektrumu sonlu katlı özdeğerlerden oluşur. Formu, $H^1(\mathbb{R}^3)$ üzerinde $q(u) = \lVert \nabla u \rVert^2 - \lVert W u \rVert^2$'dir. $E > 0$ için $R_E = (-\Delta + E)^{-1}$, $e^{-\sqrt E |x|} / (4\pi |x|)$ ile evrişimdir (@prop:tdis-helmholtz). Birman-Schwinger operatörü şudur:
$$ K_E = W R_E W , \qquad k_E(x, y) = W(x) \, \frac{e^{-\sqrt E |x - y|}}{4\pi |x - y|} \, W(y) . $$ {#eq:trid-bs-kernel}
$\lVert V \rVert_R^2 = \int\!\!\int |V(x)| |V(y)| \, |x - y|^{-2} \, dx \, dy$ olsun. Bu sonludur: $|x - y| \ge 1$ olan parça en çok $\lVert V \rVert_1^2$, $|x - y| < 1$ olan parça ise en çok $4\pi \lVert V \rVert_\infty \lVert V \rVert_1$'dir. Demek ki $k_E \in L^2$'dir ve @prop:trid-kss-two önermesinin ispatındaki gibi $K_E \ge 0$ bir Hilbert-Schmidt operatörüdür ve şu geçerlidir:
$$ \lVert K_E \rVert_{\mathcal{S}_2}^2 = \frac{1}{16\pi^2} \int\!\!\int \frac{|V(x)| |V(y)|}{|x - y|^2} \, e^{-2\sqrt E |x - y|} \, dx \, dy \le \frac{\lVert V \rVert_R^2}{16\pi^2} . $$ {#eq:trid-bs-hs}

::: theorem thm:trid-birman-schwinger (Birman-Schwinger ilkesi)
$V$ yukarıdaki gibi ve $E > 0$ olsun.

1. $-E$'nin, $H$'nin katlılığı $m$ olan bir özdeğeri olması, ancak ve ancak $1$, $K_E$'nin katlılığı $m$ olan bir özdeğeri ise geçerlidir.
2. $H$'nin $-E$'nin altındaki özdeğerlerinin $N(-E, H)$ sayısı, $K_E$'nin $1$'in üstündeki özdeğerlerinin sayısına eşittir; ikisi de katlılıkla sayılır.
:::

::: proof
*Madde 1.* $u \in H^2$ ile $Hu = -Eu$ ise $(-\Delta + E) u = W^2 u$'dur, dolayısıyla $\varphi = W u$ ile $u = R_E W \varphi$ ve $K_E \varphi = W u = \varphi$ olur. Tersine, $K_E \varphi = \varphi$ ise $u = R_E W \varphi \in H^2$ olsun. O zaman $W u = \varphi$'dir, dolayısıyla $(-\Delta + E) u = W \varphi = W^2 u$ ve $Hu = -Eu$ olur. $u \mapsto Wu$ ve $\varphi \mapsto R_E W \varphi$ dönüşümleri, iki özuzay arasında birbirinin tersi olan birebir örten dönüşümlerdir.

*Madde 2.* $X = W R_E^{1/2}$ olsun; bu, $X X^* = K_E$ olan sınırlı bir operatördür. $\lVert X^* \varphi \rVert^2 = \langle \varphi, K_E \varphi \rangle$ olduğundan $K_E$ ile birlikte $X^*$ de kompakttır, dolayısıyla $X$ ve $X^* X$ de kompakttır. $\mu \ne 0$ için $X$, $X^* X$'in $\mu$'ye ait özuzayını $X X^*$'ınkinin içine birebir götürür, $X^*$ ise geri götürür; dolayısıyla $X^* X$ ile $K_E$'nin $1$'in üstündeki özdeğerleri aynıdır. Şimdi $R_E^{1/2}$, $L^2$'yi $H^1$'in üzerine götürür ve $u = R_E^{1/2} w$ için Plancherel teoremi $\lVert \nabla u \rVert^2 + E \lVert u \rVert^2 = \lVert w \rVert^2$ verir. Demek ki $q(u) + E \lVert u \rVert^2 = \lVert w \rVert^2 - \langle w, X^* X w \rangle$'dir. @lem:mmax-glazman gereğince $N(-E, H)$, $H^1$'in, üzerinde sol tarafın negatif olduğu bir alt uzayının en büyük boyutudur. Demek ki bu, $L^2$'nin, üzerinde $\langle w, X^* X w \rangle > \lVert w \rVert^2$ olan bir alt uzayının en büyük boyutudur; bu da, $-X^* X$ için aynı lemma gereğince, $X^* X$'in $1$'in üstündeki özdeğerlerinin sayısıdır.
:::

Buna **Birman-Schwinger ilkesi** (Birman-Schwinger principle) denir [@birman1961; @schwinger1961]. $K_E$'nin özdeğerleri $E$'ye göre azalır ve $E$'de $1$ değerinden her geçiş, $H$'nin $-E$ özdeğerini verir (@fig:trid-birman-schwinger).

::: figure fig:trid-birman-schwinger {fig=n12-trid-birman-schwinger width=0.95}
$\mathbb{R}^3$'te $V = -12 \cdot \mathbf{1}_{|x| < 1}$ kuyusu. (a) $E$'ye karşı $K_E$'nin en büyük iki radyal özdeğeri (düz çizgi) ve $1$ açısal momentumu için en büyüğü (kesikli, katlılığı $3$). (b) Aynısı $\log_{10} E$'ye karşı. $1$'den geçişler $E = 6.32$ ve $E = 1.12$'dedir, dolayısıyla $H$'nin katlılıkla dört negatif özdeğeri vardır; @ex:trid-square-well örneğinin sınırı ise $36$'dır.
:::

::: corollary cor:trid-bs-bound (Birman-Schwinger sınırı)
$H$'nin negatif özdeğerlerinin sayısı şunu sağlar:
$$ N(0, H) \le \frac{1}{16\pi^2} \int\!\!\int \frac{|V(x)| |V(y)|}{|x - y|^2} \, dx \, dy . $$ {#eq:trid-bs-bound}
:::

::: proof
Bir $K_E \ge 0$ operatörünün $1$'in üstünde en çok $\sum_k \mu_k(K_E)^2 = \lVert K_E \rVert_{\mathcal{S}_2}^2$ özdeğeri vardır. Teorem ve @eq:trid-bs-hs gereğince her $E > 0$ için $N(-E, H)$ en çok sağ taraftır. $E \downarrow 0$ iken $N(-E, H)$ artarak $N(0, H)$'ye yakınsar.
:::

İkisi de, $H$ bir form toplamı olmak üzere, $\lVert V \rVert_R < \infty$ olan her $V \le 0$ için, yani $L^{3/2}(\mathbb{R}^3)$'ü içeren Rollnik sınıfı için geçerlidir [@reedsimon1978, Kısım XIII.3]. Sınır bu sınıfa kesme ile geçer. $V_k = \max(V, -k) \mathbf{1}_{|x| < k}$ ve $H_k = -\Delta + V_k$ olsun; formu, $H^1(\mathbb{R}^3)$ üzerinde $q_k \ge q$'dur. $L$, $L \setminus \{0\}$ üzerinde $q < 0$ olan sonlu boyutlu bir alt uzay olsun. Monoton yakınsaklık gereğince $L$ üzerinde $q_k \to q$ olur ve $\dim L < \infty$ olduğundan bu, birim küresi üzerinde düzgündür; dolayısıyla büyük $k$ için $L$'nin birim küresi üzerinde $q_k < 0$'dır. $|V_k| \le |V|$ olduğundan @lem:mmax-glazman gereğince $N(0, H) \le \sup_k N(0, H_k) \le \lVert V \rVert_R^2 / (16\pi^2)$ olur. $V$'ye göre monotonluk bunu vermez, çünkü $V_k \ge V$'dir.

::: example ex:trid-square-well (Kare kuyu)
$g > 0$ ve $B_a$, yarıçapı $a$ olan yuvar olmak üzere $V = -g \mathbf{1}_{B_a}$ olsun. Yarıçapları $a$, merkezleri arasındaki uzaklık $r \le 2a$ olan iki yuvar, hacmi $\pi (4a + r)(2a - r)^2 / 12$ olan bir kümede kesişir. $z = x - y$'de kutupsal koordinatlarla $\int_{B_a}\!\int_{B_a} |x - y|^{-2} \, dx \, dy = \int_0^{2a} \frac{\pi (4a + r)(2a - r)^2}{12} \, 4\pi \, dr = 4\pi^2 a^4$'tür. Demek ki $N(0, H) \le g^2 a^4 / 4$'tür ve $g a^2 < 2$ için $H$'nin bağlı durumu yoktur; ilki $g a^2 = \pi^2 / 4$'te ortaya çıkar (@exr:trid-bs-ball). Büyük $g$ için sınır $g^2$ gibi, sayının gerçek değeri ise $g^{3/2}$ gibi büyür.
:::

::: theorem thm:trid-clr (Cwikel-Lieb-Rozenblum sınırı)
Öyle bir $C$ sabiti vardır ki $L^{3/2}(\mathbb{R}^3)$'teki her $V \le 0$ için $N(0, -\Delta + V) \le C \int_{\mathbb{R}^3} |V|^{3/2} \, dx$'tir.
:::

Bu sınırdaki kuvvet doğru kuvvettir. Cwikel, Lieb ve Rozenblum 1970'lerde üç ispat buldu [@cwikel1977; @lieb1976; @rozenblum1972]. Lieb'in ispatı, uygun bir $F$ için $\lVert K_E \rVert_{\mathcal{S}_2}^2$'nin yerine $\operatorname{tr} F(K_E)$'yi koyar [@franklaptevweidl2022, Bölüm 4].

::: check chk:trid-birman-schwinger
1. $\lambda > 0$ olmak üzere $V(x) \mapsto \lambda^2 V(\lambda x)$ altında @eq:trid-bs-bound neden değişmez? Bağlı durumların sayısı değişir mi?
2. $\lVert V \rVert_R < 4\pi$ ise $H$'nin bağlı durumu olmadığını gösterin.
:::
