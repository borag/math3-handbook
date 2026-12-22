---
title: Alıştırmalar
source: content/D3-graph-theory/08-turan/exercises.md
source_hash: "fcee7023"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:tur-small {level=1 compute=true}
$2 \le r \le 4$ ve $1 \le n \le 8$ için $t_r(n)$ değerini hesaplayın. Tablonuzu `examples/D3/extremal` içindeki `TuranEdges` ile kontrol edin.
:::

::: exercise exr:tur-saturated {level=1}
$n \ge r$ olsun. $T_r(n)$ çizgesine herhangi bir ayrıt eklemenin bir $K_{r+1}$ oluşturduğunu gösterin.
:::

::: exercise exr:tur-path-caro-wei {level=1 compute=true}
$n \ge 2$ köşeli $P_n$ yol çizgesinin Caro-Wei sınırını hesaplayın ve onu $\alpha(P_n)$ ile karşılaştırın. Sınırı $n = 8$ için `CaroWeiBound` ile kontrol edin.
:::

::: exercise exr:tur-triangle-count {level=2}
$n$ çift olsun. $K_{n/2, n/2}$ çizgesine bir ayrıt ekleyin. Yeni çizgenin tam olarak $n/2$ üçgeni olduğunu gösterin ve sonucu @prop:tur-triangle-count ile karşılaştırın.
:::

::: exercise exr:tur-path-p4 {level=2}
Dört köşeli $P_4$ yol çizgesi ve $n \ge 3$ için $\operatorname{ex}(n, P_4)$ değerini bulun. Ekstremal çizgeleri anlatın.
:::

::: exercise exr:tur-mantel-cs {level=2}
$G$ çizgesinde üçgen olmasın ve $n$ çift olmak üzere $n^2/4$ ayrıtı olsun. $G$ çizgesinin $\frac{n}{2}$-düzenli olduğunu ve $G = K_{n/2, n/2}$ olduğunu göstermek için @eq:tur-cs-degrees denkleminin ve $\deg u + \deg v \le n$ eşitsizliğinin eşitlik durumlarını kullanın.
:::

::: exercise exr:tur-caro-wei-equality {level=2}
@thm:tur-caro-wei içinde eşitliğin ancak ve ancak $G$ ortak köşesi olmayan tam çizgelerin birleşimi ise sağlandığını gösterin.
:::

::: exercise exr:tur-turan-unique {level=3}
@thm:tur-turan-unique teoremini $n$ üzerinden tümevarımla ispatlayın. @thm:tur-turan ispatındaki eşitlik durumlarını izleyin.
:::

::: exercise exr:tur-motzkin-straus {level=3}
@thm:tur-motzkin-straus içindeki üst sınırı ispatlayın. $f$ fonksiyonunun $\Delta$ üzerindeki, sıfırdan farklı girdisi en az olan bir maksimum noktasını $x$ alın. Desteğin bir klik olduğunu, desteğin komşu olmayan iki köşesi arasında ağırlık taşıyarak gösterin. Sonra destek üzerinde Cauchy-Schwarz eşitsizliğini kullanın.
:::

::: exercise exr:tur-odd-girth {level=3}
$k \ge 2$ olsun ve $G$, $n$ köşeli ve uzunluğu $2k + 1$'den küçük bir tek sayı olan döngüsü olmayan bir çizge olsun. $\delta(G) > \frac{2n}{2k + 1}$ koşulunun $G$ çizgesinin iki parçalı olmasını zorunlu kıldığını gösterin. $C_{2k+1}$ çizgesinin şişirilmesinin sınırı keskin yaptığını gösterin.
:::

::: exercise exr:tur-polarity {level=3}
@thm:tur-polarity teoreminin madde 1'ini ispatlayın. $x \cdot z = 0$ koşulunu sağlayan $z$ vektörlerinin $p + 1$ nokta oluşturduğunu gösterin ve mutlak noktaları, $x_1^2 + x_2^2 + x_3^2 = 0$ denkleminin çözümlerini sayarak sayın. Bu denklemin $\mathbb{F}_p^3$ içinde $p^2$ çözümü olduğunu kullanabilirsiniz.
:::

::: exercise exr:tur-reiman {level=3}
$G$ çizgesinin $n$ köşesi, $m$ ayrıtı olsun ve $C_4$ içermesin. $\sum_v \binom{\deg v}{2} \le \binom{n}{2}$ olduğunu gösterin ve $m \le \frac{n}{4}\left(1 + \sqrt{4n - 3}\right)$ sonucunu çıkarın. Sonucu $\operatorname{ER}_p$ ile karşılaştırın.
:::

::: exercise exr:tur-erdos-stone-paper {level=4}
Erdős ve Stone'u [@erdosstone1946] okuyun. İspatlarının bulduğu parçaların büyüklüğünü $n$'nin bir fonksiyonu olarak yazın ve bu büyüklüğün neden arttığını açıklayın.
:::

::: exercise exr:tur-andrasfai-paper {level=4}
Andrásfai, Erdős ve Sós'u [@andrasfai1974] okuyun. Teoremlerini $K_{r+1}$ için yazın ve sınırın keskin olduğunu gösteren çizgeleri anlatın.
:::

::: exercise exr:tur-motzkin-straus-paper {level=4}
Motzkin ve Straus'u [@motzkin1965] okuyun. İspatlarını @exr:tur-motzkin-straus ile verilen ispatla karşılaştırın ve maksimumun ulaşıldığı noktalar hakkında ne söylediklerini bulun.
:::

::: exercise exr:tur-kst-paper {level=4}
Kővári, Sós ve Turán'ı [@kovari1954] okuyun. $s \times t$ boyutunda 1'lerden oluşan bir bloğu olmayan, 0 ve 1'lerden oluşan $m \times n$ bir matristeki 1'lerin sayısı için verdikleri sınırı yazın ve ondan @thm:tur-kst sonucunu türetin.
:::
