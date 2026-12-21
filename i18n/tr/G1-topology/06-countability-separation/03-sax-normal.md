---
title: Normal uzaylar
source: content/G1-topology/06-countability-separation/03-sax-normal.md
source_hash: "3427a252"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Normal uzaylar Bölüm 7'deki teoremleri taşır. Urysohn lemması, bir kapalı kümede $0$, başka bir kapalı kümede $1$ olan sürekli bir fonksiyon kurar. Tietze teoremi ise sürekli fonksiyonları kapalı kümelerden genişletir. Bu yüzden normal uzaylara çok örnek istiyoruz. Bu kısım dört geniş sınıf verir.

::: theorem thm:sax-compact-normal (Kompakt Hausdorff uzayları)
Kompakt bir Hausdorff uzayı normaldir.
:::

::: proof
Bir Hausdorff uzayı bir $T_1$ uzayıdır. $F$ ve $G$ ayrık kapalı kümeler olsun. İkisi de @thm:tcpt-closed-subset gereğince kompakttır. Her $y \in G$ için @thm:tcpt-compact-closed teoremi ayrık $U_y \supseteq F$ ve $V_y \ni y$ açık kümelerini verir. Sonlu sayıda $V_{y_1}, \dots, V_{y_k}$ kümesi $G$'yi örter. $U = U_{y_1} \cap \dots \cap U_{y_k}$ ve $V = V_{y_1} \cup \dots \cup V_{y_k}$ alın. O zaman $U \supseteq F$ ve $V \supseteq G$ açıktır ve kesişmezler, çünkü $V_{y_i}$ kümesi $U_{y_i}$ ile kesişmez.
:::

::: lean thm:sax-compact-normal
:::

İspat kompaktlığı iki kez kullanır: bir kez @thm:tcpt-compact-closed teoreminde $F$'nin noktaları için, bir kez de burada $G$'nin noktaları için. Bir Lindelöf uzayı sonlu örtülerin yerine sayılabilir örtüler verir. Açık kümelerin sayılabilir birleşimleri açıktır, sayılabilir kesişimleri ise açık olmayabilir. Bu yüzden ispat yeni bir adım ister.

::: theorem thm:sax-lindelof-normal (Regüler Lindelöf uzayları)
Regüler bir Lindelöf uzayı normaldir.
:::

::: proof
$F$ ve $G$, $X$'in ayrık kapalı kümeleri olsun. Her $x \in F$ için @prop:sax-regular-nbhd önermesi $x$'i içeren ve $\overline{U}$ kümesi $G$ ile ayrık olan bir açık $U$ verir. Bu kümeler ve $X \setminus F$, $X$'in bir açık örtüsünü oluşturur. Bu yüzden bunların sayılabilir tanesi, $U_1, U_2, \dots$, $F$'yi örter. Aynı biçimde $V_1, V_2, \dots$ açık kümeleri $G$'yi örter ve her $\overline{V_n}$ kümesi $F$ ile kesişmez. Şu kümeleri tanımlayın:
$$U_n' = U_n \setminus (\overline{V_1} \cup \dots \cup \overline{V_n}), \qquad V_n' = V_n \setminus (\overline{U_1} \cup \dots \cup \overline{U_n}).$$
Bu kümeler açıktır. $U_n'$ kümelerinin birleşimi $U'$, $F$'yi içerir, çünkü hiçbir $\overline{V_k}$ kümesi $F$ ile kesişmez. Aynı biçimde $V_m'$ kümelerinin birleşimi $V'$, $G$'yi içerir. Bir $z$ noktası hem $U_n'$ hem $V_m'$ içinde olsun, diyelim ki $n \le m$. O zaman $z \in U_n \subseteq \overline{U_n}$ olur ve $\overline{U_n}$, $V_m'$ kümesinden çıkarılmıştır. Bu mümkün değildir. $m \le n$ durumu aynıdır. Demek ki $U'$ ve $V'$ ayrıktır.
:::

::: lean thm:sax-lindelof-normal
:::

@prop:sax-sorgenfrey ve @thm:sax-second-countable gereğince, Sorgenfrey doğrusu ve her ikinci sayılabilir regüler uzay Lindelöf uzayıdır. Sorgenfrey doğrusu regülerdir: $[a, b)$ temel kümesi kapalıdır, çünkü tümleyeni $(-\infty, a)$ ve $[b, \infty)$ açık kümelerinin birleşimidir. Böylece @prop:sax-regular-nbhd önermesinin koşulu $V = \overline{V} = [x, b)$ ile sağlanır. Demek ki Sorgenfrey doğrusu normaldir.

::: theorem thm:sax-metric-normal (Metrik uzaylar)
Bir metrik uzay normaldir.
:::

::: proof
Bir metrik uzay Hausdorff uzayıdır, dolayısıyla $T_1$ uzayıdır. @cor:mcont-closed-sets sonucunun 3. maddesi gereğince ayrık kapalı kümeler ayrık açık kümelerin içinde yer alır.
:::

::: lean thm:sax-metric-normal
:::

N3'teki ispat $\{ x : d(x, F) < d(x, G) \}$ ve $\{ x : d(x, G) < d(x, F) \}$ açık kümelerini kullanır. Son sınıfın metriği yoktur. İyi sıralı bir küme, @def:tsp-order-topology tanımındaki sıralama topolojisine sahiptir, $[0, \omega_1)$ da böyledir.

::: proposition prop:sax-well-ordered-normal (İyi sıralı kümeler)
Sıralama topolojisiyle donatılmış iyi sıralı bir küme normaldir.
:::

::: proof
$a < b$ için $(a, b]$, $a < z \le b$ koşulunu sağlayan $z$ noktalarının kümesini göstersin. Bu küme açıktır: $(a, b^+)$ kümesine eşittir, burada $b^+$, $b$'nin üstündeki en küçük noktadır. $b$ en büyük nokta ise küme, $a$'nın üstündeki noktaların açık ışınıdır. Bir sıralama topolojisi Hausdorff uzayıdır, dolayısıyla $X$ bir $T_1$ uzayıdır.

$F$ ve $G$ ayrık kapalı kümeler olsun. $a \in F$ olsun. $a$, $X$'in en küçük noktası ise $U_a = \{ a \}$ alın, bu açıktır. Değilse $a$ noktasını içeren $X \setminus G$ açık kümesi, $y_a < a$ olan bir $(y_a, a]$ aralığını içerir ve $U_a = (y_a, a]$ alırız. Aynı biçimde $b \in G$ için $V_b = \{ b \}$ ya da $V_b = (z_b, b]$ alın; bu küme $F$ ile kesişmez. $U$, $U_a$ kümelerinin birleşimi ve $V$, $V_b$ kümelerinin birleşimi olsun.

Bir $c$ noktası hem $U_a$ hem $V_b$ içinde olsun. O zaman $a \ne b$ olur, örneğin $a < b$. Bu durumda $c \le a < b$ olur, yani $b$ en küçük nokta değildir ve $z_b < c$ olur. Böylece $a \in (z_b, b]$ olur, ama bu küme $F$ ile kesişmez. $b < a$ durumu, $F$ ile $G$'nin rolleri değiştirilerek aynıdır. Demek ki $U$ ve $V$, $F$ ve $G$'yi içeren ayrık açık kümelerdir.
:::

::: lean prop:sax-well-ordered-normal
:::

Demek ki $[0, \omega_1)$ ve $[0, \omega_1]$ normaldir. $[0, \omega_1]$ için bu, kompakt olduğundan @thm:sax-compact-normal teoreminden de çıkar. $[0, \omega_1)$ uzayı kompakt değildir ve Lindelöf de değildir: $\alpha < \omega_1$ için $[0, \alpha)$ kümeleri onu örter ve bunlardan oluşan sayılabilir bir ailenin sayılabilir bir $\gamma$ supremumu vardır, bu yüzden aile $\gamma$ noktasını örtmez. Uzayın metriği yoktur, çünkü @prop:tcpt-omega-one gereğince dizisel kompakttır ve kompakt değildir.

::: check chk:sax-normal
1. Bir Lindelöf uzayının kapalı bir alt kümesinin Lindelöf uzayı olduğunu gösterin.
2. $\mathbb{R}$'de uzaklığı $0$ olan iki ayrık kapalı küme ve onları içeren iki ayrık açık küme verin.
3. @thm:sax-lindelof-normal ispatında neden $U_n$ kümesinden $\overline{V_1} \cup \dots \cup \overline{V_n}$ kümesini çıkarıyoruz da bütün $\overline{V_k}$ kümelerinin birleşimini çıkarmıyoruz?
:::
