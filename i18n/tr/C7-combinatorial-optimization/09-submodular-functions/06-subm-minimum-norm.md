---
title: "En kısa vektör"
source: content/C7-combinatorial-optimization/09-submodular-functions/06-subm-minimum-norm.md
source_hash: "263e6ad6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Önceki kısmın teoremi, $B(f)$'nin negatif elemanlarının toplamı en büyük olan bir noktasını ister. Böyle birçok nokta olabilir. Atölye için $(-2, -1, 1)$ bunlardan biridir, $(-\tfrac32, -\tfrac32, 1)$ de bir başkasıdır. İkinci nokta özeldir: $B(f)$'nin hiçbir noktası orijine ondan daha yakın değildir. Bu nokta soruyu bütün en küçük kümeler için birden cevaplar.

$B(f)$ kümesi boş değildir, kapalıdır ve dışbükeydir. Demek ki $\lVert x^* \rVert$ uzunluğu en küçük olan tam olarak bir $x^*$ noktası vardır (@thm:cvxs-projection). $x^*$'a $B(f)$'nin **en küçük normlu nokta**sı (minimum norm point) deriz. Bir $x^*$ noktasının bu nokta olduğunu ispatlamak için, o teoremin $y = 0$ için 2. maddesi gereğince, bütün $z \in B(f)$ için $x^* z \ge \lVert x^* \rVert^2$ gerekir. Köşeleri kontrol etmek yeter. Atölye için $\lVert x^* \rVert^2 = \tfrac94 + \tfrac94 + 1 = \tfrac{11}{2}$'dir ve dört köşe $\tfrac{11}{2}$, $\tfrac{11}{2}$, $\tfrac{31}{2}$ ve $\tfrac{31}{2}$ verir. @fig:subm-norm noktayı gösterir.

::: figure fig:subm-norm {fig=c7-subm-norm width=0.85}
Atölyenin taban politopu kendi düzleminde. $O$ noktası, orijinden bu düzleme inen dikmenin ayağıdır ve çevresindeki kesikli çember politopa $x^* = (-\tfrac32, -\tfrac32, 1)$'de değer. 1-4 numaralı noktalar, aşağıdaki yöntemin $x_1, \dots, x_4$ noktalarıdır. Noktalı çizgiler onları bu sırayla birleştirir.
:::

::: theorem thm:subm-minimum-norm (Fujishige: en kısa vektör en küçük kümeleri bilir) {lean="none: Mathlib has no base polytopes; checked by the Go tests"}
$f$, sonlu bir $E$ kümesinin alt kümeleri üzerinde, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon ve $x^*$, $B(f)$'nin en küçük normlu noktası olsun. Şöyle koyun:
$$ S^- = \{e : x^*_e < 0\}, \qquad S^0 = \{e : x^*_e \le 0\} . $$
İki kümenin de değeri $f$'nin en küçük değeridir. Değeri en küçük olan her $S$ kümesi $S^- \subseteq S \subseteq S^0$ koşulunu sağlar.
:::

::: proof
*Düzey kümeleri sıkıdır.* Bir $t$ gerçek sayısı için $A = \{e : x^*_e \le t\}$ olsun. $A$'nın $x^*$ için sıkı olduğunu iddia ediyoruz. $e \in A$ ve $a \notin A$ olsun; o zaman $x^*_e < x^*_a$'dır. $e$'yi içerip $a$'yı içermeyen hiçbir sıkı küme olmasaydı, küçük her $\delta > 0$ için $x' = x^* + \delta (\chi^{\{e\}} - \chi^{\{a\}})$ noktası $B(f)$'de olurdu (@lem:subm-tight). Ama
$$ \lVert x' \rVert^2 = \lVert x^* \rVert^2 - 2 \delta (x^*_a - x^*_e) + 2 \delta^2 < \lVert x^* \rVert^2 \qquad \text{şunlar için: } 0 < \delta < x^*_a - x^*_e , $$
ve $x^*$ en kısa vektördür. Demek ki bütün $e \in A$ ve $a \notin A$ için böyle bir sıkı küme vardır ve lemmanın 2. maddesi gereğince $A$ sıkıdır.

*İki en küçük küme.* $t = 0$ için $S^0$'ın sıkı olduğunu elde ederiz. $S^- \neq \emptyset$ ise $t$ en büyük negatif eleman olsun. O zaman $A = S^-$'dir, dolayısıyla $S^-$ de sıkıdır; $\emptyset$ ise her zaman sıkıdır. İki küme de bütün negatif elemanları içerir ve hiçbir pozitif elemanı içermez. Demek ki $f(S^-) = f(S^0) = x^{*-}(E)$'dir ve @eq:subm-easy-half gereğince bu, bütün değerler için bir alt sınırdır.

*Bütün en küçük kümeler.* $f(S) = x^{*-}(E)$ olsun. O zaman $x = x^*$ için @eq:subm-easy-half eşitsizliklerinin her yerinde eşitlik vardır. Birinci eşitlik $S$'nin bütün negatif elemanları içerdiğini söyler. İkincisi $S$'nin hiçbir pozitif elemanı içermediğini söyler.
:::

Atölyede $S^- = S^0 = \{1, 2\}$'dir, dolayısıyla bu en iyi seçim tektir. İspat daha fazlasını gösterir: *her* $t$ sayısı için, $t$'ye kadar olan elemanların kümesi sıkıdır. Atölye sahibinin her proje için $t$ kadar vergi ödemek zorunda olduğunu, yani $f$'nin $f(S) + t \lvert S \rvert$'ye dönüştüğünü varsayın. Taban politopu $(t, \dots, t)$ vektörü kadar ötelenir. $x(E)$ toplamı onun üzerinde sabittir, dolayısıyla en kısa vektör de aynı biçimde ötelenir. Demek ki $\{e : x^*_e \le -t\}$, $t$ vergisiyle en büyük en iyi seçimdir. Bir vektör soruyu bütün vergiler için cevaplar.

## Noktaya yaklaşmak

$x^*$'ı nasıl buluruz? $\tfrac12 \lVert x \rVert^2$'yi $B(f)$ üzerinde minimize ederiz. Bu politopun $n!$ köşesi olabilir, ama açgözlü algoritma her doğrusal fonksiyonu onun üzerinde minimize eder. C4'teki Frank-Wolfe yöntemi başka bir şey gerektirmez (@eq:gdes-frank-wolfe). $x_k$ noktasında $\tfrac12 \lVert x \rVert^2$'nin gradyanı $x_k$'nin kendisidir. Demek ki bir adım şudur:

- elemanları, $x_k$'nin elemanları artacak biçimde sıralayın ve $s_k$ bu sıranın açgözlü vektörü olsun;
- $\gamma_k = 2/(k + 2)$ olmak üzere $x_{k+1} = (1 - \gamma_k) x_k + \gamma_k s_k$ koyun.

Fazla büyük olan elemanlar sırada geç gelir, dolayısıyla küçük bir ek değer alırlar. Yöntem bir $x_0 \in B(f)$'de başlar. $\gamma_0 = 1$ olduğundan ilk adım $x_1 = s_0$ verir. Atölye için $x_0 = (-4, 1, 1)$ alın; o zaman $x_1 = (2, -5, 1)$'dir. Elemanlarının artan sırası 2, 3, 1'dir, bu sıranın köşesi $(-8, 1, 5)$'tir ve $x_2 = \tfrac13 x_1 + \tfrac23 (-8, 1, 5) = (-\tfrac{14}{3}, -1, \tfrac{11}{3})$ olur. Sonraki noktalar $(-\tfrac43, -3, \tfrac73)$ ve $(-\tfrac{12}{5}, -\tfrac75, \tfrac95)$'tir.

$\tfrac12 \lVert x \rVert^2$'nin gradyanının Lipschitz sabiti 1'dir. $D$, $B(f)$'nin iki noktası arasındaki en büyük uzaklık olsun. Bir $x_0 \in B(f)$ başlangıcı için @prop:gdes-frank-wolfe şunu söyler:
$$ \tfrac12 \lVert x_k \rVert^2 - \tfrac12 \lVert x^* \rVert^2 \le \frac{2 D^2}{k + 2} \qquad (k \ge 1) . $$ {#eq:subm-fw-rate}

## Yakın bir noktadan bir kümeye

$x^*$'a yakın bir nokta $x^*$ değildir. Küçük elemanlarının işareti yanlış olabilir, dolayısıyla $S^-$'yi ondan okuyamayız. Ama elemanları sıralayabilir ve verdikleri $n$ kümenin değerlerini sorabiliriz. En iyisi ne kadar iyidir? $x$'in ne kadar iyi olduğunu, @eq:gdes-fw-gap içinde kullanılan boşlukla ölçeriz.

::: proposition prop:subm-rounding (Boşluktan bir kümeye) {lean="none: Mathlib has no base polytopes; checked by the Go tests"}
$f$, $f(\emptyset) = 0$ olan alt modüler bir fonksiyon ve $\lvert E \rvert = n \ge 1$ olsun. $x \in B(f)$ için
$$ \varepsilon = \max \{x (x - s) : s \in B(f)\} $$ {#eq:subm-gap}
sayısı, $\tfrac12 \lVert x \rVert^2$'nin $x$'teki dualite boşluğu olsun. Elemanları $x_{e_1} \le \dots \le x_{e_n}$ olacak biçimde sıralayın. O zaman $E_0 = \emptyset, E_1, \dots, E_n$ kümelerinden biri şunu sağlar:
$$ f(E_i) \le x^-(E) + \sqrt{n \varepsilon / 2} \le \min f + \sqrt{n \varepsilon / 2} . $$ {#eq:subm-rounding}
$f$'nin değerleri tam sayıysa ve $\varepsilon < 2/n$ ise bu kümenin değeri $f$'nin en küçük değeridir.
:::

::: proof
*Bir alan olarak boşluk.* @eq:subm-gap içindeki maksimuma, $s(E_i) = f(E_i)$ olan, bu sıranın $s$ açgözlü vektörü ulaşır. $d_i = f(E_i) - x(E_i) \ge 0$ koyun. O zaman $d_0 = d_n = 0$ ve $x_{e_i} - s_{e_i} = d_{i-1} - d_i$ olur. Demek ki
$$ \varepsilon = \sum_{i=1}^{n} x_{e_i} (d_{i-1} - d_i) = \sum_{i=1}^{n-1} (x_{e_{i+1}} - x_{e_i}) d_i . $$
Bir $t$ gerçek sayısı için $A_t = \{e : x_e \le t\}$ ve $d(t) = f(A_t) - x(A_t)$ olsun. $x_{e_i} \le t < x_{e_{i+1}}$ için $A_t = E_i$'dir, dolayısıyla $\varepsilon = \int_{-\infty}^{\infty} d(t) \, dt$'dir.

*Alan büyüktür.* $\delta$, $f(E_i) - x^-(E)$ sayılarının en küçüğü olsun. @eq:subm-easy-half gereğince negatif değildir. $m$ negatif elemanların, $p$ pozitif elemanların sayısı olsun. $m = 0$ ise $E_0$ kümesi $\delta = 0$ olduğunu gösterir. $p = 0$ ise $E_n$ kümesi $\delta = 0$ olduğunu gösterir, çünkü $f(E) = x(E) = x^-(E)$'dir. Şimdi $m, p \ge 1$ olsun. Bütün $A_t$ kümeleri $E_i$'lerin arasındadır, dolayısıyla
$$ d(t) \ge \delta - \bigl( x(A_t) - x^-(E) \bigr) . $$
$t \ge 0$ için parantez, $t$'ye kadar olan pozitif elemanların toplamıdır ve en çok $pt$'dir. $t < 0$ için $t$ ile 0 arasındaki elemanlar üzerinden $\lvert x_e \rvert$'lerin toplamıdır ve en çok $m \lvert t \rvert$'dir. Demek ki sağda $d(t) \ge \delta - pt$, solda $d(t) \ge \delta - m \lvert t \rvert$ ve her zaman $d(t) \ge 0$'dır. $d$'nin altındaki alan, en az, yüksekliği $\delta$, genişlikleri $\delta / p$ ve $\delta / m$ olan iki üçgenin alanı kadardır:
$$ \varepsilon \ge \frac{\delta^2}{2} \Bigl( \frac1p + \frac1m \Bigr) \ge \frac{\delta^2}{2} \cdot \frac{4}{p + m} \ge \frac{2 \delta^2}{n} . $$
Burada ikinci adımı $(p + m)^2 \ge 4pm$ verir. Demek ki $\delta \le \sqrt{n \varepsilon / 2}$'dir. $x^-(E) \le \min f$ olduğundan bu, @eq:subm-rounding eşitsizliklerini ispatlar.

*Tam sayılar.* $\varepsilon < 2/n$ ise $f(E_i) < \min f + 1$'dir, dolayısıyla $f(E_i) = \min f$'dir.
:::

Atölyenin $x_4$ noktası için artan sıra 1, 2, 3'tür ve $E_2 = \{1, 2\}$ kümesinin değeri $-3$'tür. Sertifika $x_4^-(E) = -\tfrac{12}{5} - \tfrac75 = -3.8$'dir. Bütün değerler tam sayıdır, dolayısıyla hiçbir değer $-3$'ün altında değildir. $x_4$, $x^*$ olmadığı hâlde, her birinde $3$ soru olan dört tur bunu ispatlar.

Wolfe 1976'da bir politopun en yakın noktası için farklı bir yöntem verdi [@wolfe1976]. Bach'ın kitabı onu betimler ve bu türden birkaç yöntemi karşılaştırır [@bach2013]. Biz Frank-Wolfe yönteminde kalıyoruz, çünkü turları kısadır ve @eq:subm-fw-rate, tur sayısı için bir sınırdır.

::: check chk:subm-minimum-norm
1. @ex:subm-hexagon içindeki altıgenin en küçük normlu noktası nedir ve hangi en küçük kümeleri verir?
2. Atölyenin $(2, -5, 1)$ köşesinde $\varepsilon$ boşluğunu hesaplayın. İspattaki $\delta$'yı $\sqrt{n \varepsilon / 2}$ ile karşılaştırın.
3. $x^*$'ın elemanlarının hiçbiri 0 değil. En küçük kümeler hakkında ne bilirsiniz?
4. Atölyenin en küçük normlu noktası $(-\tfrac32, -\tfrac32, 1)$'dir. Hangi $t$ vergileri için hiçbir proje almamak en iyisidir?
:::
