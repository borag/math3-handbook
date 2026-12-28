---
title: Etiketli ağaçlar ve dönüşümler
source: content/D2-combinatorics/08-labelled-structures/05-lbl-trees.md
source_hash: "9a1d32b3"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Köklü bir ağaç, bir kök ile ondan sarkan ağaçlardan oluşur ve bir köşeden sarkan ağaçların sırası yoktur. Etiketsiz ağaçlar için bu, çoklu küme yapısını ve $H(x^k)$ serilerini gerektirdi (@thm:smb-rooted-trees). Etiketli ağaçlarda işi küme yapısı görür ve denklem kısadır. Aynı ağaçlar devirler hâlinde birleştirildiğinde bir sonlu kümenin kendi içine bütün dönüşümlerini betimler.

## Köklü etiketli ağaçlar

$\mathcal{T}$, köşe kümesi bir $n \ge 1$ için $[n]$ olan [[rooted-tree|köklü ağaçların]] sınıfı olsun. Böyle bir ağacın kökünü çıkarın. Kökün her çocuğu bir alt ağacın kökü olur ve alt ağaçlar, geri kalan $n - 1$ etiketi parçalara ayıran etiket kümeleri üzerinde durur. Yani @fig:lbl-tree-equation içindeki gibi köklü bir ağaç, bir atom olan kök ile köklü ağaçlardan oluşan bir kümedir.

::: figure fig:lbl-tree-equation {fig=d2-lbl-tree-equation width=0.85}
$[9]$ üzerinde, kökü 6 olan ve kökü en üstte çizilmiş köklü bir ağaç. $\{1, 4, 8\}$, $\{2, 9\}$ ve $\{3, 5, 7\}$ etiket kümeleri üzerindeki üç alt ağacın her biri kendi rengindedir. Ağaç, kök ile üç alt ağacın kümesinin etiketli çarpımıdır.
:::

::: theorem thm:lbl-tree-equation (Ağaç denklemi) {lean="none: needs labelled rooted trees and Lagrange inversion"}
$t_n$, $[n]$ üzerindeki köklü ağaçların sayısı olsun ve $T(x) = \sum_{n \ge 1} t_n x^n/n!$ olsun. O zaman
$$ \mathcal{T} \cong \mathcal{Z} \star \operatorname{SET}(\mathcal{T}) , \qquad T(x) = x \exp T(x) , $$ {#eq:lbl-tree-equation}
ve $T(x)$, sabit terimi 0 olan ve bu denklemi sağlayan tek seridir. Ayrıca $t_n = n^{n-1}$.
:::

::: proof
Bir ağacı, kökü ile alt ağaçlarının kümesine gönderen dönüşüm bir eşlemedir, çünkü kök ve alt ağaçlar ağacı geri verir. Tersi, kökü her alt ağacın köküne bağlar. Böylece izomorfizma geçerlidir ve @thm:lbl-product ile @thm:lbl-set-cycle denklemi verir.

$S$, $s_0 = 0$ ve $S = x \exp S$ olan herhangi bir seri olsun. $x \exp S$ içindeki $x^n$ teriminin katsayısı, $\exp S$ içindeki $x^{n-1}$ teriminin katsayısıdır ve yalnızca $s_1, \dots, s_{n-1}$'e bağlıdır. Yani denklem $s_n$'yi önceki katsayılardan belirler ve $n$ üzerinden tümevarımla $S = T$.

Sayım için, Cayley formülü (@thm:cayley-formula) $n \ge 2$ için $[n]$ üzerinde $n^{n-2}$ ağaç verir. Her birinde kök için $n$ seçim vardır, bu yüzden $t_n = n^{n-1}$; ayrıca $t_1 = 1$ de bu formüle uyar.
:::

Denklem $T$'yi belirler, dolayısıyla $n^{n-1}$ sayılarını da belirler. Denklemi yinelemek $T = x + x^2 + \frac{3}{2} x^3 + \dots$ verir, yani $t_1, t_2, t_3 = 1, 2, 9$. Bölüm 12, Lagrange ters çevirme formülüyle $t_n = n^{n-1}$ değerini denklemden okur; bu da Cayley formülünün hiçbir eşleme kullanmayan bir ispatını verir.

$[n]$ üzerindeki köklü bir orman, $[n]$ kümesini parçalara ayıran etiket kümeleri üzerindeki köklü ağaçlardan oluşan bir kümedir. @thm:lbl-set-cycle gereğince serisi $\exp T(x)$'tir ve @eq:lbl-tree-equation, $\exp T(x) = T(x)/x$ olduğunu söyler. Yani $[n]$ üzerindeki köklü ormanların sayısı, $[n + 1]$ üzerindeki köklü ağaçların sayısının $n + 1$'e bölümüdür:
$$ \frac{(n + 1)^n}{n + 1} = (n + 1)^{n-1} . $$
Doğrudan bir eşleme, kök olarak yeni bir $n + 1$ köşesi ekler ve onu ormanın köklerine bağlar.

## Dönüşümler

::: definition def:lbl-mapping (Dönüşüm)
$[n]$ kümesinin bir dönüşümü, bir $f \colon [n] \to [n]$ fonksiyonudur. Her $i$ için $i$'den $f(i)$'ye bir yay olan, $[n]$ üzerindeki yönlü çizgeye $f$'nin **fonksiyon çizgesi** (functional graph) denir. Bir $k \ge 1$ için $f^k(i) = i$ ise $i$ noktası devirlidir.
:::

::: lean def:lbl-mapping
:::

D1'deki fonksiyon sayımı gereğince $[n]$ kümesinin $n^n$ dönüşümü vardır. @fig:lbl-mapping, $[12]$ kümesinin bir dönüşümünün fonksiyon çizgesini çiziyor. Her köşeden tek bir yay çıkar. Bir $i$ noktasından başlayıp yayları izleyin: $i, f(i), f^2(i), \dots$ noktaları sonlu bir kümede yer alır, bu yüzden bunlardan ikisi eşittir ve o andan sonra yol bir devir üzerinde döner.

::: figure fig:lbl-mapping {fig=d2-lbl-mapping width=0.9}
$[12]$ kümesinin bir dönüşümünün fonksiyon çizgesi. İki bileşeni vardır. 3, 7 ve 11 devirli noktaları bir devir oluşturur, 5 devirli noktası ise bir sabit noktadır. Her devirli nokta, ilk olarak ona ulaşan noktalardan oluşan bir ağacın köküdür ve her ağacın kendi rengi vardır. Yaylar devirlere doğru yönelir.
:::

::: theorem thm:lbl-mappings (Dönüşümler) {lean="none: this library has only the number of mappings, not the decomposition and the series"}
$\mathcal{M}$ dönüşümlerin sınıfı olsun; burada $m_n = n^n$. O zaman $\mathcal{M} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{T}))$ ve
$$ M(x) = \sum_{n \ge 0} n^n \frac{x^n}{n!} = \frac{1}{1 - T(x)} . $$ {#eq:lbl-mappings}
Bağlantılı dönüşümlerin, yani fonksiyon çizgesi yönsüz bir çizge olarak bağlantılı olanların serisi $\log \frac{1}{1 - T(x)}$'tir.
:::

::: proof
$f$, $[n]$ kümesinin bir dönüşümü ve $Z$, onun devirli noktalarının kümesi olsun. $i \in Z$ ve $f^k(i) = i$ ise $f(i)$ de devirlidir, çünkü $f^k(f(i)) = f(i)$. Yani $f$, $Z$'yi $Z$'ye gönderir. $i = f(f^{k-1}(i))$ olduğu için $f$, $Z$ üzerine örtendir ve bir sonlu kümeden kendi üzerine örten bir fonksiyon bir permütasyondur. Resimden önceki gözlem gereğince her $i$ noktası $Z$'ye ulaşır. $r(i)$, $i$'den başlayan yol üzerindeki ilk devirli nokta olsun.

$c \in Z$ için, $r(i) = c$ olan $i$ noktaları ve $i \ne c$ için $i$'den $f(i)$'ye giden yaylar, kökü $c$ olan bir ağaç oluşturur. Gerçekten, $i \ne c$ olan her böyle noktanın $c$'ye doğru tek bir yayı vardır ve $i$'den başlayan yol $c$'de biter. Böylece $f$, her devirli noktasının köklü bir ağaç taşıdığı bir devir kümesi, yani $f$'nin $Z$ üzerindeki devirlerini verir. Tersine, ağaçlardan oluşan devirlerin böyle bir kümesi $f$'yi geri verir: kök olmayan her noktayı ebeveynine, her kökü de kendi devri üzerindeki bir sonraki köke gönderin. Bu iki dönüşüm birbirinin tersidir. Yani $\mathcal{M} \cong \operatorname{SET}(\operatorname{CYC}(\mathcal{T}))$ ve seri $\exp \log \frac{1}{1 - T} = \frac{1}{1 - T}$'dir.

Fonksiyon çizgesinin bir bileşeni, ağaçlardan oluşan tek bir devirdir. Yani bağlantılı dönüşümler $\operatorname{CYC}(\mathcal{T})$ sınıfını oluşturur ve serileri $\log \frac{1}{1 - T}$'dir.
:::

$n = 3$ için @eq:lbl-mappings eşitliği $3! \, [x^3] (T + T^2 + T^3) = 6 \bigl( \frac32 + 2 + 1 \bigr) = 27 = 3^3$ verir. $[n]$ kümesinin bağlantılı dönüşümlerinin sayısı $n \le 5$ için $1, 3, 17, 142, 1569$'dur. `examples/D2/labelled` içinde `Mappings` fonksiyonu $T$'yi $T \gets x \exp T$ yinelemesiyle, ardından $1/(1 - T)$ serisinin katsayılarını hesaplar. Test bunları $n \le 11$ için $n^n$ ile karşılaştırır.

@thm:lbl-mappings teoremindeki yapı, tam sayıları çarpanlarına ayırmak için kullanılan [Pollard rho yöntemi]{.idx}nin arkasındaki rastgele dönüşümlerin incelenmesinin temelidir. $[n]$ kümesinin rastgele bir dönüşümünün ortalama olarak yaklaşık $\sqrt{\pi n/2}$ devirli noktası vardır ve Bölüm 11 bu tür kestirimler için gereken araçları verir.

::: check chk:lbl-trees
1. @eq:lbl-tree-equation denkleminde $x^4$ teriminin katsayılarını karşılaştırarak $t_4$'ü hesaplayın ve $4^3$ ile kontrol edin.
2. Tek satırlı gösterimle $f = (2, 3, 1, 1, 4, 6)$ olan, $[6]$ kümesinin $f$ dönüşümü için devirli noktaları ve her birinin ağacını bulun.
3. $[3]$ üzerindeki köklü ormanları ağaç sayılarına göre listeleyerek sayın.
:::
