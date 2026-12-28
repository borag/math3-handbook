---
title: Homotopi sınıfları
source: content/G5-algebraic-topology/01-homotopy/02-htpy-classes.md
source_hash: "09b1e513"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Homotopi, $X$'ten $Y$'ye giden dönüşümleri sınıflara ayırır. Bu kısımda sınıfların iyi tanımlı olduğunu, bileşkenin sınıflara uyduğunu ve dışbükey bir kümeye giden dönüşümlerin tek bir sınıfı olduğunu göstereceğiz.

## Bir denklik bağıntısı

::: theorem thm:htpy-equivalence-relation (Homotopi bir denklik bağıntısıdır)
$X$ ve $Y$ uzaylar olsun. $X$'ten $Y$'ye giden dönüşümlerin kümesinde $f \simeq g$ bağıntısı bir denklik bağıntısıdır.
:::

::: proof
Yansımalılık: $H(x, t) = f(x)$, $f$'den $f$'ye bir homotopidir. Simetri: $H$, $f$'den $g$'ye bir homotopi ise $\bar{H}(x, t) = H(x, 1 - t)$, $g$'den $f$'ye bir homotopidir. Geçişkenlik: $F$, $f$'den $g$'ye ve $G$, $g$'den $h$'ye giden homotopiler olsun. Şunu tanımlayın:
$$ H(x, t) = \begin{cases} F(x, 2t) & 0 \le t \le \tfrac12 , \\ G(x, 2t - 1) & \tfrac12 \le t \le 1 . \end{cases} $$
$X \times [0, \tfrac12]$ ve $X \times [\tfrac12, 1]$ kümeleri kapalıdır ve $X \times I$'yı örter. $t = \tfrac12$ için iki formül de $g(x)$ verir. Böylece $H$, yapıştırma lemması (@thm:tmap-pasting) gereğince süreklidir ve $f$'den $h$'ye gider.
:::

::: lean thm:htpy-equivalence-relation
:::

İspat, önce $F$'nin filmini, sonra $G$'nin filmini iki kat hızla oynatır. G1'deki $C(X, Y)$ içinde yollarla yapılan ispatın tersine, $X$ üzerinde hiçbir koşul gerektirmez.

::: proposition prop:htpy-composition (Bileşke homotopiyle uyumludur)
$f_0 \simeq f_1 \colon X \to Y$ ve $g_0 \simeq g_1 \colon Y \to Z$ olsun. O zaman $g_0 f_0 \simeq g_1 f_1$ olur.
:::

::: proof
$F$, $f_0$'dan $f_1$'e ve $G$, $g_0$'dan $g_1$'e giden homotopiler olsun. O zaman $K(x, t) = G(F(x, t), t)$, $X \times I$'dan $Y \times I$'ya giden $(x, t) \mapsto (F(x, t), t)$ dönüşümünün $G$ ile bileşkesidir, bu yüzden süreklidir. $K$, $g_0 f_0$'dan $g_1 f_1$'e gider.
:::

::: lean prop:htpy-composition
:::

Çoğu zaman bir homotopinin, Bölüm 2'deki bir yolun uç noktaları gibi bazı noktaları sabit tutması gerekir.

::: definition def:htpy-rel (Bir alt uzaya göre homotopi)
$A \subseteq X$ olsun ve $f, g \colon X \to Y$ dönüşümleri $A$ üzerinde aynı olsun. Her $a \in A$ ve $t \in I$ için $H(a, t) = f(a)$ koşulunu sağlayan, $f$'den $g$'ye giden bir $H$ homotopisine, $f$'den $g$'ye $A$ **alt uzaya göre homotopi** (homotopy relative to a subspace) denir. Bu durumda $f \simeq g \ \mathrm{rel}\ A$ yazarız.
:::

::: lean def:htpy-rel
:::

@thm:htpy-equivalence-relation ispatındaki üç homotopi, $F$ ve $G$ $A$'yı sabit tutuyorsa $A$'yı sabit tutar. Yani $A$'ya göre homotopi de bir denklik bağıntısıdır.

## Sınıfların kümesi

$f$'nin $\simeq$ altındaki $[f]$ sınıfına, $f$'nin **homotopi sınıfı** (homotopy class) denir ve $[X, Y]$, $X$'ten $Y$'ye giden dönüşümlerin homotopi sınıflarının kümesidir. @prop:htpy-composition gereğince $[g] \circ [f] = [g \circ f]$ kuralı, $[Y, Z] \times [X, Y]$'den $[X, Z]$'ye iyi tanımlıdır. İki durumu hesaplamak kolaydır.

- Bir $\{ * \}$ noktasından $Y$'ye giden dönüşüm $Y$'nin bir noktasıdır ve bu tür iki dönüşüm arasındaki homotopi bir yoldur (@def:mcon-path, @def:tcon-path-connected). Yani $[\{ * \}, Y]$, $Y$'nin yol bileşenlerinin kümesidir (@def:tcon-path-component).
- $\mathbb{R}^n$'ye giden herhangi iki dönüşüm doğru homotopisiyle homotoptur. Yani $[X, \mathbb{R}^n]$ kümesinin tek bir elemanı vardır.

İkinci durum her dışbükey küme için geçerlidir ve homotopi, iki dönüşümün aynı olduğu noktaları sabit tutar.

::: proposition prop:htpy-convex (Dışbükey bir kümeye giden dönüşümler)
$C \subseteq \mathbb{R}^n$ dışbükey olsun ve $f, g \colon X \to C$ dönüşümler olsun. $A$, $f(x) = g(x)$ olan $x$ noktalarının kümesi olsun. O zaman $f \simeq g \ \mathrm{rel}\ A$ olur; bunu şu doğru homotopisi verir:
$$ H(x, t) = (1 - t) f(x) + t g(x) . $$
:::

::: proof
Toplama ve skalerle çarpma sürekli olduğundan $H$, $\mathbb{R}^n$'ye bir dönüşüm olarak süreklidir. Her $x$ ve $t$ için $H(x, t)$, $f(x)$'ten $g(x)$'e giden doğru parçası üzerindedir. $C$ dışbükey olduğundan bu doğru parçası $C$ içindedir. Yani $H$, $C$'ye giden bir dönüşümdür. $H_0 = f$ ve $H_1 = g$ olur ve $x \in A$ için her $t$'de $H(x, t) = (1 - t) f(x) + t f(x) = f(x)$ olur.
:::

::: lean prop:htpy-convex
:::

Örneğin @exr:fsp-homotopy-plane alıştırmasındaki iki dönüşüm doğru homotopisiyle homotoptur. @fig:htpy-straight-line içindeki resim, çemberin dışbükey olan $D^2$ diskine giden iki dönüşümünü ve aralarındaki doğru homotopisini gösteriyor.

::: figure fig:htpy-straight-line {fig=g5-htpy-straight-line width=0.8}
Çemberin $D^2$ diskine giden iki dönüşümü: küçük bir çember olan $f(s) = (-0.45 + 0.3 \cos s, 0.3 \sin s)$ ve kendini kesen bir eğri olan $g(s) = (0.4 + 0.35 \cos s, 0.35 \sin 2s)$. Gri doğru parçaları, $s$'nin on iki değeri için $f(s)$ ile $g(s)$'i birleştirir ve kesikli eğriler $H_{1/3}$ ile $H_{2/3}$'tür. Her $f(s)$ noktası kendi doğru parçası boyunca $g(s)$'e gider.
:::

İspat, dışbükeylikten daha azını gerektirir. $C$'nin her noktası için $c$'den o noktaya giden doğru parçası $C$ içinde kalıyorsa $C$ kümesine $c$ noktasına göre yıldız biçimli denir. O zaman her $f \colon X \to C$ dönüşümü, $H(x, t) = (1 - t) f(x) + t c$ ile sabit $c$ dönüşümüne homotoptur. İki kesişen doğru parçası olarak çizilen X harfi, merkezine göre yıldız biçimlidir.

## Sıfıra homotop dönüşümler

::: definition def:htpy-nullhomotopic (Sıfıra homotop dönüşüm)
Sabit bir dönüşüme homotop olan bir $f \colon X \to Y$ dönüşümüne **sıfıra homotop dönüşüm** (nullhomotopic map) denir.
:::

::: lean def:htpy-nullhomotopic
:::

Dışbükey ya da yıldız biçimli bir kümeye giden her dönüşüm sıfıra homotoptur. Örten olmayan her $f \colon X \to S^n$ dönüşümü de sıfıra homotoptur. $f$'nin görüntüsü $p$ noktasını içermiyorsa $f$, $S^n \setminus \{ p \}$ kümesine gider. Bu küme, bir dönmeden sonra @prop:tcpt-sphere ispatındaki stereografik izdüşümle $\mathbb{R}^n$'ye homeomorftur ve $\mathbb{R}^n$'de homotopiyi doğru parçası verir. Küreden çıkan dönüşümler için genişletmeyle bir test vardır.

::: proposition prop:htpy-nullhomotopic-extends (Kürelerin sıfıra homotop dönüşümleri) {lean="none: the proof needs the disc as the cone on the sphere, which Mathlib does not have"}
$f \colon S^n \to Y$ dönüşümü, ancak ve ancak bir $F \colon D^{n+1} \to Y$ dönüşümüne genişliyorsa sıfıra homotoptur.
:::

::: proof
$F$, $f$'yi genişletiyorsa $H(x, t) = F((1 - t) x)$, $f$'den $F(0)$ sabit dönüşümüne giden bir homotopidir.

Tersine, $H$, $f$'den $y_0$ sabit dönüşümüne giden bir homotopi olsun. $p \colon S^n \times I \to D^{n+1}$, $p(x, t) = (1 - t) x$ olsun. $p$ süreklidir ve örtendir. Tanım kümesi kompakttır ve $D^{n+1}$ Hausdorff'tur, bu yüzden $p$ kapalıdır (@thm:tcpt-homeomorphism) ve dolayısıyla bir bölüm dönüşümüdür (@prop:spq-closed-surjection). $z \neq 0$ için $p^{-1}(z)$ kümeleri tek noktadır ve $p^{-1}(0) = S^n \times \{ 1 \}$ üzerinde $H$, $y_0$ değerini alır. Böylece @thm:spq-quotient-universal gereğince $F((1 - t) x) = H(x, t)$ olan bir $F \colon D^{n+1} \to Y$ dönüşümü vardır. $t = 0$ için bu, $S^n$ üzerinde $F(x) = f(x)$ verir.
:::

Yani $S^1$'in birim dönüşümünün sıfıra homotop olup olmadığı sorusu, @sec:htpy-retraction anlamında diskin sınır çemberine bir retraksiyonunun olup olmadığı sorusudur. Bölüm 2 böyle bir retraksiyonun olmadığını gösterir.

::: check chk:htpy-classes
1. $f, g \colon S^1 \to S^1$ dönüşümleri karmaşık gösterimde $f(z) = z$ ve $g(z) = -z$ olsun. $\mathbb{R}^2$'deki doğru homotopisi neden $S^1$'e giden dönüşümler için bir homotopi vermez?
2. $[\{ * \}, S^0]$ kaç elemanlıdır? $[\{ * \}, S^1 \vee S^1]$ kaç elemanlıdır?
3. $D^2$ üzerinde $F(x) = |x|^2$ olduğunda, @prop:htpy-nullhomotopic-extends ispatındaki $F(0)$ hangi sabit dönüşümdür?
:::
