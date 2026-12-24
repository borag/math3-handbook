---
title: Çözümler
source: content/G9-differential-topology/02-transversality/solutions.md
source_hash: "7bbf31ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:trnv-opening
1. Ortak noktalarda $x^3 = tx$ olur. $x = 0$ noktasında eğimler $0$ ve $t$'dir. $t > 0$ için $x = \pm\sqrt{t}$ noktalarında eğimler $3t$ ve $t$'dir. Demek ki doğru eğriye ancak ve ancak $t \neq 0$ ise transversaldir.
2. $\varepsilon > 0$ olmak üzere $x^2 + \varepsilon$ fonksiyonunun sıfırı yoktur. $|g' - f'| < 1$ ise $g'(1) > 2 - 1 > 0$ ve $g'(-1) < -2 + 1 < 0$ olur. Ara değer teoremi gereğince $g'$ fonksiyonunun $[-1, 1]$ içinde bir sıfırı vardır.
3. $Z$'nin koboyutu $3$'tür ve $\dim S^2 = 2 < 3$ olur. Demek ki $f \pitchfork Z$, $f(S^2)$'nin $Z$ ile kesişmediğini söyler.
:::

::: answer chk:trnv-preimages
1. $f^{-1}(Z) = \{0, 1\}$ ve $f'(0) = 1$, $f'(1) = -1$ olur, bu yüzden $f \pitchfork Z$. $\partial X = \{0, 1\}$ sınırının boyutu $0$'dır ve $\partial f$ her iki noktayı da $Z$'nin içine gönderir. Demek ki $\partial f$, $Z$'ye transversal değildir. Teorem uygulanamaz: $f^{-1}(Z)$, sınırı boş olan $0$ boyutlu bir manifolddur, ama $\partial X$'in içindedir.
2. Silindir $x = 3 - b$'den $x = 3 + b$'ye kadar uzanır. $b < 2$ için kesişim boştur. $b = 2$ için kesişim $(1, 0, 0)$ noktasıdır. $2 < b < 4$ için tek bir kapalı eğridir. $b = 4$ için $(-1, 0, 0)$ noktasıdır, $b > 4$ için ise yine boştur ve küre silindirin içindedir. Yüzeyler $2 = |1 - 3|$ ve $4 = |1 + 3|$ dışındaki bütün $b$ değerleri için transversaldir.
3. $X$ ve $S$'nin haritaları, $X \times S$'nin değerleri $\mathbb{H}^m \times \mathbb{R}^p$ içinde olan haritalarını verir ve bu bir yarı uzaydır. $S$'nin bir sınırı olsaydı, çarpımın $\partial X \times \partial S$ noktalarında köşeleri olurdu.
:::

::: answer chk:trnv-approximation
1. $y \in S^{n-1}$ noktasındaki normal doğru, $\mathbf{0}$ ve $y$'den geçen doğrudur. Doğru parçaları içeriye doğru, $\mathbf{0}$ hariç olmak üzere $\mathbf{0}$'a kadar, dışarıya doğru ise sınırsızca gidebilir. Demek ki $\rho(u) = u/|u|$ ile $U = \mathbb{R}^n \setminus \{\mathbf{0}\}$ alınabilir. Bu, en büyük olanıdır. $\mathbf{0}$ noktası bütün $y$ noktalarının normal doğruları üzerindedir ve $\rho$ orada yalnız bir değer alabilir.
2. Basamak, $H'$ dönüşümünü $t \leq 1/3$ için ve $t \geq 2/3$ için $t$'ye göre sabit yapar. Demek ki $H'$, $f_0$ ve $f_1$'in değişmeden kalması gereken $X \times ((-\infty, 0] \cup [1, \infty))$ kapalı kümesinin yakınında pürüzsüzdür.
3. $E$, $C$ üzerinde birebir ise uygulanır, yani tam olarak uzunluğu $2\pi$'den küçük olan aralıklar için.
:::

::: answer chk:trnv-theorem
1. $\dim X < \operatorname{codim} Z$ ise transversal bir dönüşüm $Z$ ile kesişmez. Demek ki $f$, kendisine yakın olan ve görüntüsü $Z$ ile kesişmeyen bir dönüşüme homotoptur.
2. $\gamma$'nın bir sıfırında $\gamma^2$'nin türevi $2\gamma \, d\gamma = 0$ olur. Demek ki orada $dG$'nin itmeden gelen bir kısmı yoktur ve $X$'in yönlerinde $dG$, $df_x$'e eşittir. $\gamma^2$ yerine $\gamma$ alınırsa aynısı geçerlidir, çünkü $\gamma \geq 0$ fonksiyonunun sıfırlarında bir minimumu vardır; ama $\partial X$ üzerinde bir minimum türevi $0$ yapmaz ve kare bu durumu ortadan kaldırır.
3. @cor:trnv-smooth-homotopy gereğince $f$'den $g$'ye pürüzsüz bir homotopi vardır. $M \times [0, 1]$ üzerinde bu homotopinin sınır dönüşümü, $Z$'ye transversal olan $f$ ve $g$ ile verilir. Şimdi @cor:trnv-fixed-boundary onu içeride değiştirir.
:::

::: answer chk:trnv-complement
1. $L$'nin koboyutu $n - 1$'dir. $n = 1$ için tümleyen boştur, $n = 2$ için iki bileşeni vardır. $n \geq 3$ için bağlantılıdır. $n = 3$ için grubu $\mathbb{Z}$'dir, çünkü tümleyen $L$'nin çevresindeki bir çembere retrakte edilebilir. $n \geq 4$ için basit bağlantılıdır.
2. Kapalı bir kümenin tümleyeni açıktır, bu yüzden $M \setminus Z$ bir manifolddur ve küçük değişiklikler onun içinde kalır. Ayrıca @thm:trnv-extension kapalı bir $Z$ gerektirir; böylece $C$ üzerinde $Z$ ile kesişmeyen bir dönüşümün $C$'nin yakınında iyi olduğu bilinir.
3. Bir öteleme bütün noktaları aynı biçimde hareket ettirir. $N = \mathbb{R}^n$ için $f(x) + \mathbf{a} = f(y) + \mathbf{a}$ ancak ve ancak $f(x) = f(y)$ ise doğrudur, bu yüzden hiçbir çift nokta yok olmaz.
:::

::: answer chk:trnv-stability
1. Hayır. Çemberin özdeşlik dönüşümü için $g_n(x) = x + \tfrac2n \sin nx$ dönüşümleri $d_0(f, g_n) \leq 2/n$ eşitsizliğini sağlar ve bunlar daldırma değildir.
2. İspat, $g(M_0)$'ın $N_0$ içinde açık olduğunu kullanır. Bu, bir sınır noktasında geçerli olmayabilir. Kapalı disk için $x \mapsto (1 - \varepsilon) x$ dönüşümleri özdeşliğe istediğimiz kadar yakındır ve örten değildir.
3. Evet. $0$ sayısı ancak ve ancak $g \pitchfork \{0\}$ ise $g$'nin regüler değeridir ve $\{0\}$, $\mathbb{R}$'nin kapalı bir altmanifoldudur.
:::

::: answer chk:trnv-jets
1. $2 + \binom{4}{2} = 8$. Koordinatlar $x_1$, $x_2$, $y$ değeri, iki birinci türev ve üç ikinci türevdir.
2. Her iki türev koordinatının da $0$ olduğu küme. Bu küme kapalıdır ve koboyutu $2$'dir. Çemberin boyutu $1$'dir, bu yüzden transversal bir 2-jet bu kümeyle kesişmez. Çember üzerinde böyle noktaları olmayan fonksiyonlar açık ve yoğundur.
3. Sabit bir itme $f$'nin değerini değiştirir, birinci türevlerini değiştirmez. Demek ki $(x, p) \mapsto j^1 f_p(x)$ bir batırma değildir ve aile, $j^1 f(x)$'in yakınındaki 1-jetlerin hepsine ulaşmaz.
:::

::: answer chk:trnv-generic
1. Koboyut $(3 - 1)(3 - 1) = 4 > 3$'tür. Demek ki genel konumdaki bir dönüşümün rankı $1$ olan noktası yoktur.
2. $(x, y^2 + xy)$ için $g_y = 0$ ve $g_{yy} = 2$ olur, bu yüzden $\mathbf{0}$ bir katlanma noktasıdır. $(x, y^4 + xy)$ için $g_{xy} = 1$ ve $g_{yy} = g_{yyy} = 0$ olur. 1-jet transversaldir, ama nokta ne bir katlanma noktası ne de bir sivri noktadır. $(x, y^3)$ için $g_{xy} = g_{yy} = 0$ olur, bu yüzden 1-jet transversal değildir ve nokta ikisi de değildir.
3. Katlanma noktalarıdır. Ekvatorun bir noktasındaki çekirdek $z$ yönüdür ve ekvator yataydır, bu yüzden çekirdek ekvatora teğet değildir. 1-jet orada transversaldir: $(1, 0, 0)$ yakınında dönüşüm, koordinatların sırası farkıyla $(y, z) \mapsto (y, \sqrt{1 - y^2 - z^2})$ biçimindedir ve $z$'ye göre ikinci türevi bu noktada $-1$'dir. $z$ ekseni etrafındaki dönmeler sayesinde bu, ekvatorun tamamında geçerlidir.
:::

::: answer chk:trnv-computing
1. Birbirine değen çemberler için cevap her $w$ için “kararsız” olur. Merkezleri yaklaştıran bir itme, sertifikalı iki kesişme verir. Uzaklaştıran bir itme boş bir liste verir ve bu, çemberlerin buluşmadığını ispatlar.
2. $B$'nin bir ayrıtı üzerindeki bir sıfır hiçbir zaman $B$'nin içinde değildir, bu yüzden $B$ için hiçbir sertifika onu bulamaz. $B'$ içinde ise o bir iç noktadır.
3. $F$ dönüşümü her bileşende en çok $2 \cdot 10^{-4} \leq \mu$, her kısmi türev de en çok $10^{-4}$ kadar değişir. Demek ki bu çiftin de kesişme sayısı tam 6'dır ve çift transversaldir.
:::

::: answer chk:trnv-g29-link
1. Burada $g_y = 4y^3 + x + 2\varepsilon y$, $g_{yy} = 12y^2 + 2\varepsilon$, $g_{yyy} = 24y$ ve $g_{xy} = 1$ olur. $\varepsilon > 0$ için $g_{yy} > 0$ olur, bu yüzden yalnızca katlanma noktaları vardır. $\varepsilon < 0$ için $y = \pm\sqrt{-\varepsilon/6}$ değerlerinde iki sivri nokta vardır ve orada $g_{yyy} \neq 0$ olur. Diğer bütün tekil noktalar katlanma noktalarıdır.
:::

## Alıştırmalar

::: solution exr:trnv-line-plane
Teğet uzaylar $\mathbb{R}\mathbf{v}$ ve $\{ \mathbf{w} : \mathbf{a} \cdot \mathbf{w} = 0 \}$'dır. Bunlar $\mathbb{R}^3$'ü ancak ve ancak $\mathbf{a} \cdot \mathbf{v} \neq 0$ ise gerer. $\mathbf{a} \cdot \mathbf{v} = 0$ ise $\mathbf{a} \cdot (\mathbf{p} + t\mathbf{v})$, $t$'ye bağlı değildir. Demek ki doğru ya $E$'nin içindedir ve transversal değildir ya da $E$ ile kesişmez ve transversaldir.

İki doğru için teğet uzaylar en çok bir düzlem gerer. Demek ki iki doğru ancak ve ancak ortak noktaları yoksa transversaldir.
:::

::: solution exr:trnv-diagonal
Ortak bir nokta, $f(x) = x$ olmak üzere $(x, x)$ biçimindedir. Oradaki teğet uzaylar $(1, f'(x))$ ve $(1, 1)$ tarafından gerilir. Bunlar $\mathbb{R}^2$'yi ancak ve ancak $f'(x) \neq 1$ ise gerer.

$f(x) = x^2 + c$ için kötü bir noktada $2x = 1$ ve $x = x^2 + c$ olur, bu yüzden $x = 1/2$ ve $c = 1/4$. Grafik köşegene ancak ve ancak $c \neq 1/4$ ise transversaldir. $c < 1/4$ için iki sabit nokta vardır, $c > 1/4$ için hiç yoktur.
:::

::: solution exr:trnv-subspaces
Doğrusal bir alt uzayın her noktasındaki teğet uzayı, alt uzayın kendisidir. $\mathbf{0}$ noktası $V$ ve $W$'nin ortak noktasıdır, bu yüzden transversallik $V + W = \mathbb{R}^n$ olmasını gerektirir. Tersine, $V + W = \mathbb{R}^n$ ise koşul her ortak noktada sağlanır.

Afin alt uzayların ancak ve ancak $\mathbf{q} - \mathbf{p} \in V + W$ ise ortak bir noktası vardır. Demek ki bunlar ancak ve ancak $V + W = \mathbb{R}^n$ ya da $\mathbf{q} - \mathbf{p} \notin V + W$ ise transversaldir. İkinci durumda ayrıktırlar.
:::

::: solution exr:trnv-sphere-hyperboloid
Ortak bir noktadaki normal vektörler $(x, y, z)$ ve $(x, y, -z)$'dir. Bunlar ancak ve ancak $z = 0$ ya da $x = y = 0$ ise paraleldir. Hiperboloidin $x = y = 0$ olan bir noktası yoktur. $z = 0$ ise $x^2 + y^2 = 1$ olur ve nokta ancak ve ancak $r = 1$ ise küre üzerindedir. Demek ki yüzeyler ancak ve ancak $r \neq 1$ ise transversaldir.

Kesişim üzerinde $x^2 + y^2 = 1 + z^2$ ve $1 + 2z^2 = r^2$ olur. $r < 1$ için kesişim boştur. $r = 1$ için $x^2 + y^2 = 1$, $z = 0$ çemberidir ve yüzeyler orada birbirine değer. $r > 1$ için $z = \pm\sqrt{(r^2 - 1)/2}$ yüksekliklerindeki iki çemberdir.
:::

::: solution exr:trnv-lean-dimension
Mathlib'de iki alt uzayın toplamı ve kesişimi için boyut formülü vardır. Varsayımı bu formülün içine koyarız.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.LinearAlgebra.Dimension.Constructions
import Mathlib.LinearAlgebra.FiniteDimensional.Lemmas

example {n : ℕ} (V W : Submodule ℝ (Fin n → ℝ)) (h : V ⊔ W = ⊤) :
    Module.finrank ℝ ↥(V ⊓ W) + n = Module.finrank ℝ V + Module.finrank ℝ W := by
  have key := Submodule.finrank_sup_add_finrank_inf_eq V W
  rw [h, finrank_top, Module.finrank_fin_fun] at key
  omega
```

Koboyutlarla söylenirse bu, $\operatorname{codim}(V \cap W) = \operatorname{codim} V + \operatorname{codim} W$ demektir. Bu, @thm:trnv-preimage-boundary ile verilen teoremin doğrusal durumudur.
:::

::: solution exr:trnv-near-homotopic
1. $\rho \colon U \to N$, @lem:trnv-retraction ile verilen retraksiyon olsun. $y \in N$ noktasını $\mathbb{R}^K \setminus U$ kapalı kümesine olan uzaklığına gönderen fonksiyon sürekli ve pozitiftir, bu yüzden kompakt $N$ kümesi üzerinde bir $\varepsilon > 0$ minimumu vardır. ($U = \mathbb{R}^K$ ise $\varepsilon = 1$ alın.) $|f(x) - g(x)| < \varepsilon$ olsun. $(1 - t) f(x) + t g(x)$ noktalarının $f(x)$'e uzaklığı $\varepsilon$'dan küçüktür, bu yüzden bu noktalar $U$'nun içindedir. Demek ki $H(x, t) = \rho((1 - t) f(x) + t g(x))$, $f$'den $g$'ye bir homotopidir. $f(x) = g(x)$ ise $H(x, t) = \rho(f(x)) = f(x)$ olur. $f$ ve $g$ pürüzsüz ise $H(x, h(t))$, $X \times \mathbb{R}$ üzerinde pürüzsüzdür; burada $h$, @lem:pou-step ile verilen basamaktır.
2. $S^n$ için $U = \mathbb{R}^{n+1} \setminus \{\mathbf{0}\}$ ve $\rho(u) = u/|u|$ alın. $|f(x) - g(x)| < 2$ ise $f(x)$ ve $g(x)$ antipodal değildir. Demek ki aralarındaki doğru parçası $\mathbf{0}$'ı içermez ve $H$ tanımlıdır. $S^1$'in iki noktası arasındaki uzaklık en çok $2$'dir. Demek ki $\varepsilon > 2$ için $S^1$'e giden bütün dönüşümler birbirine homotop olurdu. Ama $S^1$'in özdeşlik dönüşümünün derecesi $1$, sabit bir dönüşümün derecesi $0$'dır, bu yüzden bunlar homotop değildir (@prop:fgrp-circle-classes).
:::

::: solution exr:trnv-composite
$f(x) \in Z$ olsun, yani $g(f(x)) = c$. $f(x)$ noktasındaki $dg$ doğrusal dönüşümü örtendir ve çekirdeği $T_{f(x)}Z$'dir. Örten bir $A \colon V \to W$ doğrusal dönüşümü ve bir $V' \subseteq V$ alt uzayı için $A(V') = W$ ancak ve ancak $V' + \ker A = V$ ise doğrudur. $V' = df_x(T_xM)$ alınırsa bu şunu söyler: $d(g \circ f)_x$ ancak ve ancak $df_x(T_xM) + T_{f(x)}Z = T_{f(x)}N$ ise örtendir. $f(x) \in Z$ olan $x$ noktaları, $(g \circ f)(x) = c$ olan noktalardır. Demek ki iki koşul aynıdır.
:::

::: solution exr:trnv-special-linear
$\det$'in tersinir bir $A$'daki türevi $B \mapsto \det(A) \operatorname{tr}(A^{-1}B)$'dir. Demek ki $SL(n, \mathbb{R})$, $1$ regüler değerinin seviye kümesidir ve $A$'daki teğet uzayı, koboyutu $1$ olan $\{ B : \operatorname{tr}(A^{-1}B) = 0 \}$ uzayıdır. $A \in V \cap SL(n, \mathbb{R})$ olsun. $B = A$ matrisi, $V$'nin $A$'daki teğet uzayı olan $V$'nin içindedir ve $\operatorname{tr}(A^{-1}A) = n \neq 0$ olur. Demek ki $V$, $SL(n, \mathbb{R})$'nin teğet uzayının içinde değildir ve iki uzay birlikte bütün matrisleri gerer.

@thm:trnv-preimage-boundary gereğince kesişim boştur ya da boyutu $\dim V - 1$'dir. Köşegen matrisler için bu $n - 1$'dir ve $I$ ortak bir noktadır. Ters simetrik matrisler için $\tfrac12 n(n - 1) - 1$'dir. $n$ tek ise $\det A = \det(-A^{\mathsf T}) = -\det A$ olur, bu yüzden $\det A = 0$ ve kesişim boştur. $n$ çift ise köşegeninde $\begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}$ blokları olan blok matris ters simetriktir ve determinantı $1$'dir.
:::

::: solution exr:trnv-sphere-off
@thm:trnv-whitney-approximation gereğince dönüşüm pürüzsüz bir dönüşüme homotoptur, @thm:trnv-homotopy gereğince de bu, bir $g \pitchfork Z$ dönüşümüne homotoptur. $k < c$ olduğundan $g$ dönüşümü $Z$ ile kesişmez.

$k + 1 < c$ olsun ve $f_0, f_1 \colon S^k \to N \setminus Z$, $N$ içinde homotop olsun. $Z$ kapalı olduğundan $N \setminus Z$ bir manifolddur ve onun içinde $f_0$ ile $f_1$ pürüzsüz dönüşümlere homotoptur. Demek ki onları pürüzsüz alabiliriz. @cor:trnv-smooth-homotopy gereğince $N$ içinde $f_0$'dan $f_1$'e pürüzsüz bir $G$ homotopisi vardır. Onu $X = S^k \times [0, 1]$ manifoldu üzerinde bir dönüşüm olarak görürüz. Sınır dönüşümü $Z$ ile kesişmez, bu yüzden $Z$'ye transversaldir. @cor:trnv-fixed-boundary gereğince $X$ üzerinde, sınır dönüşümü aynı olan bir $G' \pitchfork Z$ dönüşümü vardır. $\dim X = k + 1 < c$ olduğundan $G'$ dönüşümü $Z$ ile kesişmez. Bu, $N \setminus Z$ içinde $f_0$'dan $f_1$'e bir homotopidir.
:::

::: solution exr:trnv-sphere-null
@thm:trnv-whitney-approximation gereğince $f \colon S^k \to S^n$ dönüşümünü pürüzsüz alabiliriz. $k < n$ olduğundan $S^k$'nin her noktası bir kritik noktadır. Sard teoremi (@thm:pou-sard) gereğince $f(S^k)$ sıfır ölçülüdür, bu yüzden onun dışında bir $q \in S^n$ noktası vardır. $q$'dan stereografik izdüşüm bir $S^n \setminus \{q\} \to \mathbb{R}^n$ homeomorfizmasıdır. $\mathbb{R}^n$ içinde $t \mapsto (1 - t) u$ dönüşümü her $u$ noktasını $\mathbf{0}$'a taşır. Demek ki $f$, $S^n \setminus \{q\}$ içinde sabit bir dönüşüme homotoptur.

İlk adım gereklidir. Peano'nun eğrilerinin gösterdiği gibi, sürekli bir $S^k \to S^n$ dönüşümü örten olabilir.
:::

::: solution exr:trnv-compute-cubic
1. Ancak ve ancak $4a^3 + 27b^2 < 0$ ise üç kök vardır, yani $u > 0$ olmak üzere $a = -u$ ve $|b| < 2u^{3/2}/\sqrt{27}$ için. $u \leq c \leq 27/4$ için $2u^{3/2}/\sqrt{27} \leq c$ olur, bu yüzden bölge karenin içindedir. Alanı şudur:
$$ \int_0^c \frac{4 u^{3/2}}{\sqrt{27}} \, du = \frac{8 \, c^{5/2}}{5 \sqrt{27}} . $$
Karenin alanı $4c^2$'dir. Demek ki pay $\dfrac{2 \sqrt c}{5\sqrt{27}} \approx 0.0770 \sqrt c$'dir.
2. Bunu `examples/G9/transversality/cubic.go` içindeki `ShareOfThree` fonksiyonu yapar. $y^3 + ay + b$ fonksiyonunun ancak ve ancak $a < 0$ ise ve fonksiyon $-\sqrt{-a/3}$ noktasında pozitif, $\sqrt{-a/3}$ noktasında negatif ise üç kökü vardır. Tablo, her $c$ için $1000$ ikiliyle yapılan bir çalıştırmayı gösterir. Hiçbir ikili $4a^3 + 27b^2$'nin işaretiyle çelişmedi. Üç çalıştırma aynı rastgele sayıları kullanır, bu yüzden hataları aynı yöndedir. Sayılan payların standart sapmaları $0.006$, $0.008$ ve $0.011$'dir.

| $c$ | üç kök | beklenen pay |
| --- | --- | --- |
| $1/4$ | $0.049$ | $0.0385$ |
| $1$ | $0.097$ | $0.0770$ |
| $4$ | $0.178$ | $0.1540$ |

3. Kökler, $(-a, -b)$'nin @ex:trnv-cusp içindeki $(x, y) \mapsto (x, y^3 - xy)$ dönüşümü altındaki ters görüntüleridir. Çift katlı bir kök, $(-a, -b)$'nin $S(f)$'nin görüntüsü üzerinde, yani kritik değerlerden oluşan bir küme üzerinde olması demektir. Sard teoremi (@thm:pou-sard) gereğince bu küme sıfır ölçülüdür, bu yüzden rastgele bir ikili $1$ olasılıkla onun dışındadır.
:::

::: solution exr:trnv-noncompact
$\beta \colon \mathbb{R} \to [0, 1]$ pürüzsüz olsun, $\beta(0) = 1$ ve $|x| \geq 1$ için $\beta(x) = 0$ olsun. $q(x) = 1/(1 + x^2)$ ve $g_n(x) = (x, \, q(x)(1 - \beta(x - n)))$ olsun. İkinci bileşen en az $0$'dır ve $x = n$ noktasında $0$'dır. Demek ki oradaki türevi $0$'dır ve $g_n$, $n$ noktasında $x$ eksenine transversal değildir. $g_n - f$ farkının ikinci bileşeni $-q(x) \beta(x - n)$'dir ve bu, $[n - 1, n + 1]$ dışında $0$'dır. $q$ ve $q'$ sonsuzda $0$'a gittiğinden ve $\beta$, $\beta'$ sınırlı olduğundan, fark ve türevi düzgün olarak $0$'a gider.

Demek ki kapalı $Z$ kümesine transversal olan dönüşümler, ne kompakt kümeler üzerindeki düzgün sınırlar için ne de $\mathbb{R}$ üzerinde bir düzgün sınır için açıktır. $\delta(x) = q(x)/2$ olsun. $|g - f| < \delta$ ise $g$'nin ikinci bileşeni $q/2 > 0$'dan büyüktür. Demek ki $g$, $Z$ ile kesişmez ve ona transversaldir.
:::

::: solution exr:trnv-embeddings-open
1. Önce, $|g'(t)| > 1 - 2/\pi > 0$ olur, bu yüzden $g$ bir daldırma tanımlar. $s < t$ farklı noktaların parametreleri olsun. Birine bir periyot ekleyip adlarını değiştirerek $d = t - s \in (0, \pi]$ alabiliriz. O zaman $|\gamma(t) - \gamma(s)| = 2 \sin(d/2) \geq 2d/\pi$ olur, çünkü sinüs $[0, \pi/2]$ üzerinde içbükeydir. $u = g - \gamma$ ile $|u(t) - u(s)| \leq \int_s^t |u'| < 2d/\pi$ olur. Demek ki $g(t) - g(s) \neq \mathbf{0}$. Kompakt çemberin birebir bir daldırması bir gömmedir.
2. $c > 2/\pi$ olsun. Periyodu $2\pi$ olan, $|\lambda| \leq c$ koşulunu sağlayan, $[0, \pi]$ üzerindeki integrali $2$ ve $[\pi, 2\pi]$ üzerindeki integrali $-2$ olan pürüzsüz bir $\lambda$ fonksiyonu seçin. $c\pi > 2$ olduğundan bu mümkündür: $[0, \pi]$ aralığının büyük kısmında $2/\pi$ ile $c$ arasında bir sabit, uçlarının yakınında $0$'a pürüzsüz bir iniş ve $[\pi, 2\pi]$ üzerinde bunun negatifini alın. $g(t) = \gamma(t) + \bigl( \int_0^t \lambda, \, 0 \bigr)$ olsun. Periyodu $2\pi$'dir ve $|g' - \gamma'| \leq c$ olur. Ama $g(0) = (1, 0)$ ve $g(\pi) = (-1 + 2, 0) = (1, 0)$ olur, bu yüzden $g$ birebir değildir.
3. *$a$ sayısı.* Böyle bir sayı yoksa $|f(x_j) - f(y_j)|/|x_j - y_j| \to 0$ olacak şekilde $x_j \neq y_j$ noktaları vardır. Bir alt diziye geçtikten sonra $x_j \to x$ ve $y_j \to y$ olur. O zaman $f(x) = f(y)$ olur, bu yüzden $x = y$. @eq:trnv-difference-quotient içindeki gibi, bir haritada bölümler, alttan sınırlı bir çarpan farkıyla, bir $u \neq \mathbf{0}$ vektörü için $|df_x(u)|$'ya gider. Demek ki $df_x(u) = \mathbf{0}$ olur, bu bir çelişkidir. *$C$ sayısı.* Görüntüleri $\overline{B_i}$ kapalı yuvarlarını içeren ve açık yuvarları $M$'yi örten sonlu sayıda harita alın. Bir Lebesgue sayısı yardımıyla, öyle bir $\eta > 0$ vardır ki $M$'nin $|x - y| < \eta$ olan noktaları ortak bir yuvarın içindedir. *Köşegenin yakınında:* $|x - y| < \eta$ ise $u$'nun türevini yuvarın içindeki doğru parçası boyunca integralleyin. Bu türev en çok bir sabit çarpı $d_1(f, g)$'dir ve haritadaki uzaklık en çok bir sabit çarpı $|x - y|$'dir. *Köşegenden uzakta:* $|x - y| \geq \eta$ ise $|u(x) - u(y)| \leq 2 d_1(f, g) \leq (2/\eta) \, d_1(f, g) \, |x - y|$ olur. Büyük olan sabit $C$'dir. Şimdi $d_1(f, g) < \delta = a/(2C)$ olsun. O zaman $|g(x) - g(y)| \geq (a - a/2)|x - y|$ olur, bu yüzden $g$ birebirdir. $M$ içinde $x$'ten $v$ hızıyla geçen bir eğri için aynı kestirim $|dg_x(v)| \geq (a/2)|v|$ verir. Demek ki $g$ birebir bir daldırmadır ve bir gömmedir.
:::

::: solution exr:trnv-symmetric-rank
$A_0$, rankı $i$ olan simetrik bir matris olsun. $A_0$'ın görüntüsü, $\ker A_0$'ın ortogonal tümleyenidir. Son $n - i$ vektörü $\ker A_0$'ı geren bir ortonormal tabanda $A_0$ matrisinin blokları $P_0$, $0$, $0$, $0$'dır; burada $P_0$, $i$ boyutunda tersinir simetrik bir matristir. Başka bir ortonormal tabana geçiş, simetrik matrisler uzayının doğrusal bir izomorfizmasıdır ve rankı korur. $A_0$'ın yakınındaki simetrik bir $A$'nın bloklarına $P$, $Q$, $Q^{\mathsf T}$, $S$ deyin. @eq:trnv-block gereğince rank ancak ve ancak şu koşul sağlanıyorsa $i$'dir:
$$ \Psi(A) = S - Q^{\mathsf T} P^{-1} Q = 0 . $$
$\Psi(A)$ matrisi $n - i$ boyutunda simetrik bir matristir ve $S$ serbest olduğundan $\Psi$, bu matrislerin uzayına bir batırmadır. Bu uzayın boyutu $\tfrac12(n - i)(n - i + 1)$'dir ve koboyut budur.

$A_0$'da $Q = 0$ olur, bu yüzden $\Psi$'nin türevi $B$'yi, $S$'nin yerindeki bloğuna gönderir. Çekirdeği, bu bloğu $0$ olan simetrik $B$ matrislerinden oluşur. Bu, bütün $\mathbf{v}, \mathbf{w} \in \ker A_0$ için $\mathbf{v}^{\mathsf T} B \mathbf{w} = 0$ demektir.

Boyutu $1$, $2$, $3$ olan çekirdekler için koboyutlar $1$, $3$, $6$'dır. Bütün bu altmanifoldlara transversal olan bir ya da iki parametreli bir ailede yalnızca çekirdeğinin boyutu en çok $1$ olan matrisler vardır. Üç parametreli bir ailede boyutu $2$ olan bir çekirdek yalıtılmış noktalarda ortaya çıkabilir ve bir itmeden sonra da orada kalabilir.
:::

::: solution exr:trnv-distinct-values
Alıştırmadaki fonksiyonlara iyi diyelim.

*Yoğun.* @cor:trnv-generic gereğince, verilen bir fonksiyonun yakınında, $p_1, \dots, p_l$ kritik noktalarındaki Hesse matrisleri tersinir olan bir $f$ vardır. Destekleri ayrık olan ve $p_i$'nin bir $V_i$ komşuluğunda $\beta_i = 1$ koşulunu sağlayan pürüzsüz $\beta_i \geq 0$ fonksiyonları seçin. $f_{\mathbf{c}} = f + \sum c_i \beta_i$ olsun. Kompakt $M \setminus \bigcup V_i$ kümesi üzerinde $df$ diferansiyelinin sıfırı yoktur. Demek ki küçük $|\mathbf{c}|$ için $f_{\mathbf{c}}$'nin diferansiyelinin de orada sıfırı yoktur. $V_i$ üzerinde $df_{\mathbf{c}} = df$ olur. Demek ki $f_{\mathbf{c}}$'nin kritik noktaları aynıdır, Hesse matrisleri de aynıdır ve değerler $f(p_i) + c_i$'dir. İstenildiği kadar küçük $\mathbf{c}$'ler için bunların hepsi farklıdır. $\mathbf{c} \to \mathbf{0}$ iken her $q$ için $d_q(f_{\mathbf{c}}, f) \to 0$ olur.

*Açık.* $f$ iyi olsun. Her $p_i$'nin çevresinde bir harita ve onun içinde $p_i$ merkezli küçük bir $K_i$ kapalı yuvarı alın; öyle ki $A = \operatorname{Hess} f(p_i)$ matrisi, operatör normu için, $K_i$ üzerinde $|\operatorname{Hess} f(x) - A| \leq \tfrac14 |A^{-1}|^{-1}$ eşitsizliğini sağlasın. $d_2(f, g)$ küçükse $K_i$ üzerinde $|\operatorname{Hess} g(x) - A| \leq \tfrac12 |A^{-1}|^{-1}$ olur. Ortalama değer teoremi gereğince $|\nabla g(x) - \nabla g(y) - A(x - y)| \leq \tfrac12 |A^{-1}|^{-1} |x - y|$ ve ayrıca $|A(x - y)| \geq |A^{-1}|^{-1}|x - y|$ olur. Demek ki $\nabla g$, $K_i$ üzerinde birebirdir ve $g$'nin $K_i$ içinde en çok bir kritik noktası vardır. Oradaki Hesse matrisi tersinirdir. $K_i$'lerin içlerinin dışında, kompakt bir küme üzerinde $df$ diferansiyelinin sıfırı yoktur, bu yüzden küçük $d_1(f, g)$ için $dg$'nin de sıfırı yoktur. $K_i$'leri, $f(K_i)$ aralıkları ayrık olacak kadar küçük seçin. Küçük $d_0(f, g)$ için $g(K_i)$ kümeleri de ayrıktır. Demek ki $g$'nin farklı kritik noktalarının değerleri farklıdır.
:::

::: solution exr:trnv-circle-maps
Koşulu sağlayan $f$'ye iyi diyelim. Her dönüşümün yakınında iyi bir dönüşüm vardır. Önce, koboyutu $1$ olan $L_0(S^1, S^1)$ için @thm:trnv-jet, dönüşümün yakınında, her kritik noktasında ikinci türevi $0$ olmayan bir dönüşüm verir. Sonra değerleri @exr:trnv-distinct-values alıştırmasının çözümündeki gibi farklı yaparız. $f$ kararlı ise, iyi bir $g$ ile $\psi$, $\varphi$ difeomorfizmaları için $f = \psi \circ g \circ \varphi$ olur. $f$'nin kritik noktaları, $g$'nin $q$ kritik noktaları için $\varphi^{-1}(q)$ noktalarıdır. Zincir kuralı gereğince orada $f'' \neq 0$ olur, çünkü $g'(q) = 0$ içeren terimler sıfır olur. Değerler $\psi(g(q))$'dur ve bunların hepsi farklıdır. Demek ki $f$ iyidir.

Şimdi $f$ iyi olsun ve $g$, $f$'nin yakınında olsun.

*Kritik nokta yoksa.* $F, G \colon \mathbb{R} \to \mathbb{R}$, $F(x + 2\pi) = F(x) + 2\pi d$ olmak üzere yükseltmeler olsun. $F'$ ve $G'$ türevlerinin sıfırı yoktur ve işaretleri aynıdır. $f$ ve $g$ dönüşümlerinin derecesi aynı $d$'dir, çünkü yakın dönüşümler homotoptur (@exr:trnv-near-homotopic). Burada $F$ monoton olduğundan $d \neq 0$ olur. Demek ki $F$ ve $G$, $\mathbb{R}$'nin difeomorfizmalarıdır. $\Phi = F^{-1} \circ G$ olsun. O zaman $F(\Phi(x) + 2\pi) = G(x) + 2\pi d = G(x + 2\pi)$ olur, bu yüzden $\Phi(x + 2\pi) = \Phi(x) + 2\pi$. Buna göre $\Phi$, $S^1$'in $g = f \circ \varphi$ koşulunu sağlayan bir $\varphi$ difeomorfizmasını tanımlar.

*Kritik noktalar varsa.* $p_1, \dots, p_l$, $f$'nin döngüsel sıradaki kritik noktaları olsun. @exr:trnv-distinct-values alıştırmasının ispatı gereğince $g$'nin her $p_i$'nin yakınında en çok bir kritik noktası vardır ve başka kritik noktası yoktur. $f'$, $p_i$'de işaret değiştirdiğinden $g'$ de $p_i$'nin yakınında işaret değiştirir. Demek ki $p_i$'nin yakınında $g$'nin tek bir $q_i$ kritik noktası vardır. $w_i = g(q_i)$ değerleri, birbirinden farklı $v_i = f(p_i)$ noktalarının yakınındadır, bu yüzden $S^1$ üzerindeki döngüsel sıraları aynıdır. $S^1$'in, özdeşliğin yakınında olan ve bütün $i$'ler için $\psi(v_i) = w_i$ koşulunu sağlayan bir $\psi$ difeomorfizması vardır: $v_i$'leri küçük ayrık yayların içinde hareket ettirin. $f$'nin yerine $\psi \circ f$ koyarız ve $v_i = w_i$ alabiliriz.

Birbirine yakın $F$ ve $G$ yükseltmeleri seçin. O zaman $F(p_i) = G(q_i)$ olur, çünkü her ikisi de $v_i$'nin yükseltmesidir ve birbirine yakındır. $p_i$'den $p_{i+1}$'e giden yay üzerinde $F$ fonksiyonu kesin monotondur, $q_i$'den $q_{i+1}$'e giden yay üzerinde $G$ de öyledir ve uç değerleri aynıdır. $\varphi$ her yay üzerinde, $F$'nin kısıtlamasının tersi alınarak, $F^{-1} \circ G$ olsun. Bu dönüşümler birleşerek $S^1$'in $f \circ \varphi = g$ koşulunu sağlayan bir $\varphi$ homeomorfizmasını oluşturur. Bu, yayların içinde $\varphi' > 0$ ile pürüzsüzdür. $p_i$'nin yakınında Taylor formülü gereğince pürüzsüz bir $k > 0$ ile $F(x) = v \pm (x - p_i)^2 k(x)$ olur, bu yüzden $u = (x - p_i)\sqrt{k(x)}$ pürüzsüz koordinatıyla $F = v \pm u^2$ olur. Aynı biçimde $q_i$'nin yakınında bir $w$ koordinatıyla $G = v \pm w^2$ olur ve ikinci türevler yakın olduğundan işaret aynıdır. $\varphi$ dönüşümü kritik noktaların taraflarını korur, bu yüzden $u = w$ ile verilir. Buna göre $\varphi$, $q_i$'de de $\varphi' > 0$ ile pürüzsüzdür. Demek ki bir $\varphi$ difeomorfizması ile $g = f \circ \varphi$ olur ve $f$ kararlıdır.
:::

::: solution exr:trnv-triple-points
*Aile.* $j \colon S \to \mathbb{R}^a$ bir gömme olsun ve $\mathcal{P}$, derecesi en çok $3$ olan $\mathbb{R}^a \to \mathbb{R}^3$ polinom dönüşümlerinin uzayı olsun. $g_p = f + p \circ j$ olsun. @thm:trnv-stability gereğince, küçük $p$ için bu, her $d_q$'ya göre $f$'nin yakınında olan bir daldırmadır.

*Farklı noktalardaki değerler.* $u_1, \dots, u_4 \in \mathbb{R}^a$ farklı olsun. Her $i$ için, derecesi en çok $3$ olan ve $u_i$'de $1$, diğer üç noktada $0$ olan bir polinom vardır. Bu, üç afin fonksiyonun çarpımıdır. Bunların her biri $u_i$'de $1$, diğer noktalardan birinde $0$'dır. Demek ki $p \mapsto (p(u_1), \dots, p(u_4))$, $(\mathbb{R}^3)^4$ üzerine örtendir. Aynısı iki nokta ve üç nokta için de geçerlidir.

*Transversallik.* $S^{(k)}$, $S$'nin farklı noktalarından oluşan $k$'lilerin $2k$ boyutlu manifoldu olsun. $S^{(k)} \times \mathcal{P}$'den $(\mathbb{R}^3)^k$'ye giden $(x_1, \dots, x_k, p) \mapsto (g_p(x_1), \dots, g_p(x_k))$ dönüşümü $k \leq 4$ için bir batırmadır. Demek ki @thm:trnv-parametric gereğince, hemen her $p$ için $S^{(k)} \to (\mathbb{R}^3)^k$ dönüşümü, $k = 2, 3, 4$ için $\Delta_k = \{ (y, \dots, y) \}$ altmanifolduna transversaldir. $\Delta_k$'nin koboyutu $3(k - 1)$'dir. Böyle küçük bir $p$'yi sabit tutalım ve $g = g_p$ olsun.

*Dört nokta.* Burada $8 < 9$ olur, bu yüzden hiç yoktur.

*Kompaktlık.* $g$ bir daldırma olduğundan $S$'nin her noktasının, üzerinde $g$'nin birebir olduğu bir komşuluğu vardır. Bir Lebesgue sayısı yardımıyla, öyle bir $\eta > 0$ vardır ki $g(x) = g(y)$ ve $x \neq y$ ise $x$ ile $y$ arasındaki uzaklık en az $\eta$'dır. Demek ki $S^{(k)}$ içindeki, değerleri eşit olan $k$'lilerin $W_k$ kümesi, $S$'nin $k$ kopyasının çarpımında kapalıdır ve kompakttır.

*Üç nokta.* $S^{(3)}$'ün boyutu $6$'dır ve bu, $\Delta_3$'ün koboyutudur. Demek ki $W_3$, $0$ boyutlu kompakt bir manifolddur, yani sonlu bir kümedir.

*İki nokta.* $W_2$ kümesi, boyutu $4 - 3 = 1$ olan kompakt bir altmanifolddur. $(x, y) \in W_2$ noktasında transversallik, $(dg_x(v), dg_y(w))$ ve $(z, z)$ vektörlerinin $\mathbb{R}^3 \times \mathbb{R}^3$'ü gerdiğini söyler. Örten olan ve çekirdeği $T\Delta_2$ olan $(a, b) \mapsto a - b$ altında bu, $dg_x(T_xS) + dg_y(T_yS) = \mathbb{R}^3$ demektir. Demek ki iki teğet düzlem farklıdır ve yapraklar bir açıyla kesişir.
:::

::: solution exr:trnv-cusp-form
*Hazırlık.* Hedefteki $Y$ koordinatının yerine $Y - g_x(\mathbf{0}) X$ koyarız. O zaman $g_x(\mathbf{0}) = 0$ olur ve $\mathbf{0}$'daki $g_y = g_{yy} = 0$, $g_{xy} \neq 0$, $g_{yyy} \neq 0$ koşulları korunur. Demek ki $g$'nin $\mathbf{0}$'daki Taylor serisinde derecesi en çok $1$ olan terim yoktur, $y^2$ terimi yoktur, bir $g_{xy} \, xy$ terimi ve $e = g_{yyy}/6 \neq 0$ olmak üzere bir $e y^3$ terimi vardır.

*Bölme.* Verilen önermeyi $u = y^3$ için şöyle yazarız:
$$ y^3 = 3a(f) \, y^2 + b(f) \, y + c(f) $$
Burada $a$, $b$, $c$, $(X, Y)$'nin $\mathbf{0}$ yakınında pürüzsüz fonksiyonlarıdır. $\mathbf{0}$'daki Taylor katsayılarını karşılaştırırız; burada $f = (x, g)$'dir.

- Sabit terim $c(\mathbf{0}) = 0$ verir. $y$ terimi $b(\mathbf{0}) = 0$, $y^2$ terimi de $a(\mathbf{0}) = 0$ verir, çünkü $g$'de ikisi de yoktur.
- $x$ terimi $c_X(\mathbf{0}) = 0$ verir.
- $y^3$ terimi $1 = c_Y(\mathbf{0}) \, e$ verir. $a(f)y^2$ ve $b(f)y$ çarpımları $y^3$ içermez, çünkü $g(0, y)$, $e y^3$ ile başlar. Demek ki $c_Y(\mathbf{0}) \neq 0$.
- $xy$ terimi $0 = b_X(\mathbf{0}) + c_Y(\mathbf{0}) \, g_{xy}$ verir. $c$'nin $2$. dereceden terimleri yalnızca $x^2$ ve derecesi en az $3$ olan terimler katar. Demek ki $b_X(\mathbf{0}) \neq 0$.

*Küpe tamamlama.* $y' = y - a(f)$ koyun. $y^3 - 3a y^2 - b y - c = 0$ ve $y = y' + a$ olduğundan şunu elde ederiz:
$$ y'^3 - (b + 3a^2) \, y' - (c + ab + 2a^3) = 0 . $$
$b' = b + 3a^2$ ve $c' = c + ab + 2a^3$, $(X, Y)$'nin iki fonksiyonu olsun. Denklem $c'(f) = y'^3 - b'(f) \, y'$ olduğunu söyler.

*Koordinatlar.* Hedefte $X' = b'(X, Y)$ ve $Y' = c'(X, Y)$ alın. $\mathbf{0}$'da $a$, $b$ ve $c$ fonksiyonları sıfırdır, bu yüzden $b'_X = b_X \neq 0$, $c'_X = c_X = 0$ ve $c'_Y = c_Y \neq 0$ olur. Jacobi determinantı $b_X c_Y \neq 0$'dır. Kaynakta $x' = b'(f(x, y))$ ve $y' = y - a(f(x, y))$ alın. $f$'nin $\mathbf{0}$'daki kısmi türevleri $(1, 0)$ ve $(0, 0)$ olduğundan, $x'$'nün kısmi türevleri $b_X$ ve $0$'dır ve $\partial y'/\partial y = 1$ olur. Determinant $b_X \neq 0$'dır. Ters fonksiyon teoremi gereğince her iki çift de $\mathbf{0}$ yakınında koordinattır. Bu koordinatlarda $f$ dönüşümü şudur:
$$ X' = x' , \qquad Y' = y'^3 - x' y' . $$
:::
