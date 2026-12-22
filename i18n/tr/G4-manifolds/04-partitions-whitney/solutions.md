---
title: Çözümler
source: content/G4-manifolds/04-partitions-whitney/solutions.md
source_hash: "9b7ccc82"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pou-bumps
1. $p_2(s) = s^4 - 2s^3$ ve $p_2'(s) = 4s^3 - 6s^2$ ile @lem:pou-flat kuralı $p_3(s) = s^2 (s^4 - 6s^3 + 6s^2) = s^6 - 6s^5 + 6s^4$ verir. Derecesi $6$'dır.
2. $h(2t + 1)$ çarpanı $t \le -1/2$ için $0$, $t \ge 0$ için $1$'dir. $h(1 - 2t)$ çarpanı $t \le 0$ için $1$, $t \ge 1/2$ için $0$'dır. Bu yüzden çarpım pürüzsüzdür, $(-1/2, 1/2)$ dışında $0$'dır ve $t = 0$ noktasında $h(1)^2 = 1$ olur. $t \ne 0$ için çarpanlardan biri $1$'den küçüktür, çünkü $s < 1$ için $h(s) < 1$'dir. Demek ki çarpım yalnızca $t = 0$ noktasında $1$'dir.
3. Fonksiyon $\lVert \mathbf{x} \rVert \le 1$ olan yerde $1$'dir, yani $\mathbf{0}$ yakınında sabittir. $\mathbf{0}$'dan uzakta norm pürüzsüzdür, bileşke de pürüzsüzdür.
:::

::: answer chk:pou-partitions
1. $h(t) + h(1 - t) = 1$ olduğundan $\psi_2(x) = h(x + 1/2)$ ve $\psi_1(x) = 1 - \psi_2(x) = h(1/2 - x)$ alın. O zaman $\operatorname{supp} \psi_1 = (-\infty, 1/2] \subseteq U_1$ ve $\operatorname{supp} \psi_2 = [-1/2, \infty) \subseteq U_2$ olur. $\psi_2(x) = h\big( (x + 1)/2 \big)$ seçimi işe yaramaz: desteği $[-1, \infty)$, $U_2$ içinde değildir.
2. $K_j = \{ \lVert \mathbf{x} \rVert \le 1 - 1/(j + 1) \}$ kapalı disklerini alın. Her biri kompakttır, $K_j$ yarıçapı $1 - 1/(j + 2)$ olan açık diskin içindedir, bu disk $\operatorname{int} K_{j+1}$ içindedir ve birleşim açık disktir.
3. Desteği $\{ (1, 0) \}$ içinde olan bir fonksiyon bu nokta dışında $0$'dır, süreklilikten her yerde $0$'dır. O zaman öbür fonksiyon $(1, 0)$ noktasında $1$'dir, yani desteği $(1, 0)$ noktasını içerir ve yayın içinde kalmaz. $\{ (1, 0) \}$ kümesi açık değildir, bu yüzden bu örtü bir açık örtü değildir.
:::

::: answer chk:pou-uses
1. $\psi(x) = h(3 - 2\lvert x \rvert)$ alın. $\lvert x \rvert \le 1$ için $1$, $\lvert x \rvert \ge 3/2$ için $0$'dır ve $0$ yakınında sabit olduğundan pürüzsüzdür. Desteği $[-3/2, 3/2]$, $(-2, 2)$ içindedir. $h(2 - \lvert x \rvert)$ fonksiyonunun desteği $[-2, 2]$'dir ve $(-2, 2)$ içinde değildir.
2. Birincisi bir tüketme fonksiyonudur: $f(x, y) \le c$ ise $\lvert x \rvert \le \sqrt{c}$ ve $\lvert y \rvert \le c^{1/4}$ olur, yani alt seviye kümesi kapalı ve sınırlıdır. İkincisi değildir: $\{ x^2 \le 1 \}$ kümesi $\lvert x \rvert \le 1$ şeridi olup sınırlı değildir.
3. $M$ üzerinde $f \le c$ ise $M = f^{-1}\big( (-\infty, c] \big)$ kompakttır.
:::

::: answer chk:pou-sard
1. $A = \{ \mathbf{a}_1, \mathbf{a}_2, \dots \}$ olsun. $\varepsilon > 0$ verildiğinde, $\mathbf{a}_j$ çevresinde hacmi $\varepsilon / 2^{j+1}$ olan kapalı bir küp alın. Küpler $A$'yı örter ve hacimleri toplamı $\varepsilon / 2 < \varepsilon$ olur.
2. $f'(x) = 3x^2 - 3$ ifadesi $x = \pm 1$ noktalarında sıfırdır ve $f(1) = -2$, $f(-1) = 2$'dir. Kritik değerler $\pm 2$'dir.
3. Bütün noktalar kritiktir ve tek kritik değer $c$ sabitidir. @thm:pou-sard teoreminin söylediği gibi, $\{ c \}$ kümesi sıfır ölçülüdür. Sard teoremi kritik noktalardan değil, kritik değerlerden söz eder.
:::

::: answer chk:pou-whitney
1. Burada $n = 1$ ve $k = 2$ olduğundan dönüşümün değerleri $\mathbb{R}^4$ içindedir. Haritalar $\varphi_N(x, y) = x/(1 - y)$ ve $\varphi_S(x, y) = x/(1 + y)$'dir. $V_N = \{ y < 1/2 \}$ ve $V_S = \{ y > -1/2 \}$ için $\rho_N = h(3 - 4y)$ ve $\rho_S = h(3 + 4y)$ alın. O zaman $F = (\rho_N \varphi_N, \ \rho_S \varphi_S, \ \rho_N, \ \rho_S)$ olur. Burada $\rho_N \varphi_N$, kuzey kutbunda $0$ olarak okunur.
2. Birim vektör $\mathbf{a} = (a_1, a_2, a_3)$ boyunca $\mathbf{a}^\perp$ düzlemine izdüşümün çekirdeği $\mathbb{R}\mathbf{a}$'dır. $a_3 \ne 0$ ise çekirdek $z = 0$ düzlemini yalnızca $\mathbf{0}$ noktasında keser, yani izdüşüm bu düzlemde birebirdir ve çemberin bir gömmesidir. $a_3 = 0$ ise çember bir doğru parçasına gider: dönüşüm ikiye birdir ve teğetin $\pm \mathbf{a}$ olduğu iki noktada daldırma değildir. Demek ki birebir izdüşümlerle daldırmalar aynıdır: $a_3 \ne 0$ olanlar.
3. $G(1, 0, 0) = (1, 0, 0, 0)$, $G(0, 1, 0) = (-1, 0, 0, 0)$ ve $G(0, 0, 1) = \mathbf{0}$.
:::

::: answer chk:pou-transversality
1. Birincisi $x$ eksenini $t = 0$ ve $t = \pm 1$ noktalarında, $(1, -1)$ ve $(1, 2)$ hızlarıyla keser. Bunlar eksen üzerinde değildir, bu yüzden eksenle birlikte $\mathbb{R}^2$'yi gererler ve dönüşüm transversaldır. Parabol, ekseni $t = 0$ noktasında, eksen içinde kalan $(1, 0)$ hızıyla keser. Bu yüzden transversal değildir.
2. $S^2 \cap Z = \{ (0, 0, \pm 1) \}$. Bu noktalarda $T S^2$ düzlemi $xy$-düzlemidir, $TZ$ $z$ eksenidir ve toplam $\mathbb{R}^3$'tür.
3. Farklı oldukları zaman. $\mathbf{0}$'dan geçen iki farklı düzlem $\mathbb{R}^3$'ü gerer, bir düzlemin kendisiyle toplamı ise yalnızca o düzlemi verir.
:::

::: answer chk:pou-degree-mod-2
1. Antipodal dönüşüm bir difeomorfizmadır, bu yüzden her değer regülerdir ve tek bir ters görüntüsü vardır, $\deg_2 = 1$.
2. $2\theta \equiv \pi \pmod{2\pi}$ çözümleri $\theta = \pi/2$ ve $\theta = 3\pi/2$'dir. İki çözüm vardır, çift bir sayı, bu da $\deg_2 = 0$ ile uyumludur.
3. İkisi de $\mathbf{0}$'ı sabit tutar. $2\pi$'nin katı olmayan bir açıyla dönme başka hiçbir noktayı sabit tutmaz.
:::

::: answer chk:pou-link-g3
1. $4$ köşesi, $6$ ayrıtı ve $4$ üçgeni vardır, yani $V - E + F = 2$.
2. Her üçgenin $3$ ayrıtı vardır ve her ayrıt $2$ üçgende bulunur, bu yüzden $E = 3F/2 = 27$. Ya da ızgaranın $9$ yatay, $9$ düşey ve $9$ köşegen ayrıtını sayın.
3. Evet. $t$ dönüşümü bir homeomorfizmadır, çünkü tersi çember üzerindeki bir noktayı, ondan geçen ışının kareyi kestiği noktaya götürür. $x = 1$ ayrıtında $t(1, s) = (1, s)/\sqrt{1 + s^2}$, $x = 1$ doğrusunun tamamına genişler ve hızı $\mathbf{0}$ değildir: açısı $\arctan s$'dir ve türevi $1/(1 + s^2) > 0$'dır. Öbür ayrıtlar simetriyle gelir.
:::

## Alıştırmalar

::: solution exr:pou-flat-bump
İki pürüzsüz fonksiyonun çarpımı pürüzsüzdür. $0 < t < 1$ için iki çarpan da pozitiftir ve
$$ f(t) = \exp\Big( -\frac{1}{t} - \frac{1}{1 - t} \Big) = \exp\Big( -\frac{1}{t(1 - t)} \Big) . $$
$(0, 1)$ dışında çarpanlardan biri $0$'dır. Üs, $t(1 - t)$ ifadesinin en büyük olduğu $t = 1/2$ noktasında en büyüktür. Bu yüzden en büyük değer $f(1/2) = e^{-4} \approx 0.0183$'tür.
:::

::: solution exr:pou-line-partition
$S$ fonksiyonu pürüzsüz ve artandır, $x \le -1/4$ için $0$, $x \ge 1/4$ için $1$'dir. Bu yüzden $\psi_k \ge 0$. $x \le k - 3/4$ ise $\psi_k(x)$'in iki terimi de $0$, $x \ge k + 3/4$ ise ikisi de $1$'dir. Böylece $\operatorname{supp} \psi_k \subseteq [k - 3/4, k + 3/4] \subseteq U_k$. Her nokta bu aralıkların en çok ikisinde bulunur, yani aile yerel sonludur. Sabit bir $x$ ve büyük $N$ için toplam sadeleşir:
$$ \sum_{k = -N}^{N} \psi_k(x) = S(x + N + 1/2) - S(x - N - 1/2) = 1 - 0 = 1 . $$
$\psi_k$ fonksiyonu, $S(x - k + 1/2) = 1$ ve $S(x - k - 1/2) = 0$ olduğunda, yani $[k - 1/4, k + 1/4]$ üzerinde $1$'dir.
:::

::: solution exr:pou-cube-map
Açı cinsinden $F$, $\theta \mapsto 3\theta$ dönüşümüdür. $w = e^{i\phi}$ noktasının ters görüntüleri $j = 0, 1, 2$ için $e^{i(\phi + 2\pi j)/3}$'tür. Türev $3 \ne 0$'dır, bu yüzden her nokta regülerdir. Demek ki $\deg_2 F = 1$ ve işaretli sayım $3$'tür. $G$ dönüşümü $\theta \mapsto -3\theta$'dır. $w$ noktasının ters görüntüleri $e^{-i(\phi + 2\pi j)/3}$'tür, yine üç tanedir ve regülerdir, ama her birinin işareti $-1$'dir. Demek ki $\deg_2 G = 1$ ve işaretli sayım $-3$'tür.
:::

::: solution exr:pou-height-squared
$f$'nin $\mathbf{p}$ noktasındaki diferansiyeli, $\mathbf{v} \mapsto 2z v_3$ dönüşümünün $T_{\mathbf{p}}S^2 = \mathbf{p}^\perp$ üzerine kısıtlamasıdır. $z = 0$ olduğunda $0$'dır. $z \ne 0$ için $\mathbf{p}^\perp$ düzlemi $xy$-düzlemi olduğunda, yani kutuplarda $0$'dır. Demek ki kritik noktalar ekvator ile iki kutuptur ve kritik değerler $0$ ve $1$'dir.

$c < 0$ ve $c > 1$ için seviye kümesi boştur. $c = 0$ için ekvatordur. $0 < c < 1$ için $z = \pm \sqrt{c}$ olan iki çemberdir, regüler bir seviye kümesidir. $c = 1$ için iki kutuptur. Beş küme de pürüzsüz altmanifolddur. Regüler seviye kümesi teoremi yalnızca $0 < c < 1$ durumunu verir. $c = 1$ için küme $1$ değil $0$ boyutludur ve $c = 0$ için hiçbir teorem çemberi öngörmez.
:::

::: solution exr:pou-graph-null
$\varepsilon > 0$ olsun. $f$ düzgün sürekli olduğundan, $\lvert x - y \rvert \le 1/N$ iken $\lvert f(x) - f(y) \rvert \le \varepsilon$ olacak şekilde $N \ge 1/\varepsilon$ tam sayısı vardır. Her $[j/N, (j + 1)/N]$ aralığı üzerinde grafik, genişliği $1/N$ ve yüksekliği $2\varepsilon$ olan bir dikdörtgen içinde kalır. Bu dikdörtgen kenarı $1/N$ olan $2\varepsilon N + 2$ kapalı kareyle örtülür. Böylece grafik, toplam alanı en çok $N (2\varepsilon N + 2)/N^2 = 2\varepsilon + 2/N \le 4\varepsilon$ olan karelerle örtülür. $\mathbb{R}$ üzerinde bir fonksiyon için grafik, $k \in \mathbb{Z}$ olmak üzere $[k, k + 1]$ aralıkları üzerindeki grafiklerin birleşimidir ve sıfır ölçülü kümelerin sayılabilir birleşimi sıfır ölçülüdür.
:::

::: solution exr:pou-proper-maps
$x \mapsto x^2$ dönüşümü hastır: $K \subseteq [-c, c]$ kompakt kümesinin ters görüntüsü kapalıdır ve $[-\sqrt{c}, \sqrt{c}]$ içindedir. Aynı sınırla bir tüketme fonksiyonudur. $x \mapsto e^x$ dönüşümü has değildir, çünkü $[0, 1]$'in ters görüntüsü $(-\infty, 0]$'dır ve aynı nedenle tüketme fonksiyonu değildir. $S^1$'in içerme dönüşümü hastır, çünkü $K \cap S^1$, kompakt $S^1$'in kapalı bir alt kümesidir. İzdüşüm has değildir, çünkü $\{ 0 \}$'ın ters görüntüsü $y$ eksenidir.

Bir tüketme fonksiyonu $f \colon M \to \mathbb{R}$ her zaman hastır, çünkü $f^{-1}([a, b])$, kompakt $f^{-1}\big( (-\infty, b] \big)$ kümesinin kapalı bir alt kümesidir. Karşıtı yanlıştır: $x \mapsto -x^2$ hastır ama tüketme fonksiyonu değildir.
:::

::: solution exr:pou-homotopy-relation
Yansıyan: $H(p, t) = F(p)$. Simetrik: $H$, $F$'den $G$'ye gidiyorsa $(p, t) \mapsto H(p, 1 - t)$, $G$'den $F$'ye gider. Geçişken: $H$, $F$'den $G$'ye ve $H'$, $G$'den $K$'ya gitsin. İkisini de @sec:pou-transversality içindeki gibi durağan yapın, öyle ki $t \ge 2/3$ için $H(p, t) = G(p)$ ve $t \le 1/3$ için $H'(p, t) = G(p)$ olsun. Şunu tanımlayın:
$$ L(p, t) = H(p, 2t) \ \text{ şu değerler için: } t \le 1/2 , \qquad L(p, t) = H'(p, 2t - 1) \ \text{ şu değerler için: } t \ge 1/2 . $$
$1/3 < t < 2/3$ için iki formül de $G(p)$ verir. Bu yüzden $M \times (1/3, 2/3)$ açık kümesi üzerinde $L = G \circ \mathrm{pr}_1$ olur ve $L$, $M \times \mathbb{R}$'yi örten $t < 1/2$, $t > 1/2$ ve $1/3 < t < 2/3$ açık kümelerinin her birinde pürüzsüzdür. $F$'den $K$'ya gider.
:::

::: solution exr:pou-veronese
1. $V(\mathbf{p}) = V(\mathbf{q})$ ise kareler $\varepsilon_i = \pm 1$ için $q_i = \varepsilon_i p_i$ verir. Çarpımlar $p_i p_j = \varepsilon_i \varepsilon_j p_i p_j$ verir, yani $p_i p_j \ne 0$ olduğunda $\varepsilon_i = \varepsilon_j$ olur. Böylece sıfırdan farklı bütün koordinatlar aynı $\varepsilon$ işaretiyle değişir ve $\mathbf{q} = \varepsilon \mathbf{p}$ olur. $V$ kuadratik olduğundan karşıtı açıktır.
2. $V(\mathbf{p})$'nin altı koordinatı $\mathbf{p}\mathbf{p}^{\mathsf T}$ simetrik matrisinin elemanlarıdır, bu yüzden $dV_{\mathbf{p}}(\mathbf{v})$, $\mathbf{v}\mathbf{p}^{\mathsf T} + \mathbf{p}\mathbf{v}^{\mathsf T}$ matrisinin elemanlarını taşır. Bu matris bir $\mathbf{v} \perp \mathbf{p}$ için $0$ ise onu $\mathbf{p}$'ye uygulayın: sonuç $\mathbf{v} \lVert \mathbf{p} \rVert^2 + \mathbf{p} \langle \mathbf{v}, \mathbf{p} \rangle = \mathbf{v}$ olur, yani $\mathbf{v} = \mathbf{0}$.
3. $V(-\mathbf{p}) = V(\mathbf{p})$ olduğundan, bir $W \colon \mathbb{R}P^2 \to \mathbb{R}^6$ dönüşümü için $V = W \circ \pi$ olur. @prop:pou-rp2-r4 ispatındaki gibi $\pi$ bir yerel difeomorfizmadır, yani $W$ pürüzsüzdür ve madde 2 gereğince diferansiyeli birebirdir. Madde 1 gereğince $W$ birebirdir. Kompakt $\mathbb{R}P^2$ uzayından birebir sürekli bir dönüşüm, görüntüsü üzerine bir homeomorfizmadır (@thm:tcpt-homeomorphism). Böylece $W$ bir pürüzsüz gömmedir. Görüntüsü $u_1 + u_2 + u_3 = 1$ hiperdüzleminde olduğundan $\mathbb{R}P^2$, $\mathbb{R}^5$ içine de gömülür.
:::

::: solution exr:pou-degree-powers
$k \ne 0$ için her değerin $\lvert k \rvert$ ters görüntüsü vardır ve hepsi regülerdir, $F_0$ ise sabittir. Bu yüzden $\deg_2 F_k = k \bmod 2$. O zaman $\deg_2 F_2 = 0 \ne 1 = \deg_2 \mathrm{id}$ ve $\deg_2 F_3 = 1 \ne 0$ olur, ikincisi sabit bir dönüşümün derecesidir. @thm:pou-mod2-degree iki iddiayı verir. $F_3$ ve $\mathrm{id}$ dönüşümlerinin ikisi için de $\deg_2 = 1$ olur, bu yüzden $\deg_2$ onları ayırt edemez. İşaretli sayımları $3$ ve $1$'dir ve Bölüm 10'un tam sayı derecesi onların homotop olmadığını gösterir.
:::

::: solution exr:pou-torus-curves
Hız $\gamma_k'(t) = (i e^{it}, \ ik e^{ikt})$'dir ve $Z$'nin bir $(z, 1)$ noktasında $Z$'nin teğet uzayı $T_z S^1 \times \{ 0 \}$'dır. $T Z + \mathbb{R} \gamma_k'$ toplamı, ancak ve ancak ikinci bileşen $ik e^{ikt}$ sıfır değilse, yani $k \ne 0$ ise $T T^2$'nin tamamıdır. $k = 0$ için eğri $Z$ içinde kalır ve transversal değildir. $k \ne 0$ için $\gamma_k^{-1}(Z) = \{ t : e^{ikt} = 1 \}$ kümesi, $j = 0, \dots, \lvert k \rvert - 1$ için $2\pi j/\lvert k \rvert$ olan $\lvert k \rvert$ açıdan oluşur.
:::

::: solution exr:pou-compute
1. Paketin testi $0.3821$, $0.2050$ ve $0.1067$ oranlarını verir. Uzunluğu $L$ olan eğriler çevresinde genişliği $2\varepsilon$ olan iki bandın alanı yaklaşık $4\varepsilon L$'dir, yani oran yaklaşık $4\varepsilon L/(4\pi) = \varepsilon L/\pi$'dir. Bu, $L \approx 12.0$, $12.9$ ve $13.4$ verir. Geniş bantlar üst üste bindiği için $\varepsilon$ küçüldükçe tahmin iyileşir. Birim teğetler eğrisinin uzunluğu, $\int \kappa \lVert \gamma' \rVert \, dt \approx 13.95$ olan toplam eğriliktir. Oran, sıfır ölçülü bir küme için olması gerektiği gibi, $\varepsilon$ ile birlikte $0$'a yakınsar.
2. Eğri üzerinde $600$ nokta ve $200$ rastgele yönle yapılan test, $3$ kesişmeyi $65$ kez, $4$ kesişmeyi $58$ kez, $5$ kesişmeyi $39$ kez, $6$ kesişmeyi $34$ kez ve $7$ kesişmeyi $4$ kez buldu. En küçük sayı $3$'tür. Kesişmesiz bir izdüşüm düzlemde gömülü bir çember olurdu ve düğüm onun üzerine itilebilirdi. Düğüm teorisi yonca düğümünün düğümlü olduğunu ve her izdüşümünün en az $3$ kesişmesi olduğunu gösterir.
3. `Folded` fonksiyonunun kritik değerleri yaklaşık $0.677$, $2.464$, $3.819$ ve $5.606$'dır. $y = 1.5$ gibi $(0.677, 2.464)$ ve $(3.819, 5.606)$ içindeki değerlerin $3$ ters görüntüsü vardır, $y = 3$ gibi öbür regüler değerlerin ise $1$ ters görüntüsü vardır. İki durumda da işaretli sayım $1$'dir.
:::

::: solution exr:pou-lean
Lemma, model olarak $\mathbb{R}$'nin kendisi alınarak uygulanır.

```lean
open Manifold Set ContDiff in
example {s t : Set ℝ} (hs : IsClosed s) (ht : IsClosed t) (hd : Disjoint s t) :
    ∃ f : C^∞⟮𝓘(ℝ, ℝ), ℝ; 𝓘(ℝ, ℝ), ℝ⟯, EqOn f 0 s ∧ EqOn f 1 t ∧ ∀ x, f x ∈ Icc 0 1 :=
  exists_contMDiffMap_zero_one_of_isClosed 𝓘(ℝ, ℝ) hs ht hd
```

Mathlib ispatı, @prop:pou-cutoff ispatındaki gibi, fonksiyonu $\mathbb{R}$'nin $s$ ile $t$'nin tümleyenleriyle örtüsüne bağlı bir pürüzsüz birimin ayrışımından kurar.
:::

::: solution exr:pou-sard-line
$\varepsilon > 0$ olsun. $f'$ türevi $[0, 1]$ üzerinde düzgün süreklidir, bu yüzden $\lvert x - y \rvert \le 1/N$ iken $\lvert f'(x) - f'(y) \rvert < \varepsilon$ olacak şekilde bir $N$ tam sayısı vardır. $[0, 1]$ aralığını $I_j = [j/N, (j + 1)/N]$ aralıklarına bölün. $I_j$ bir kritik nokta $c$ içeriyorsa $I_j$ üzerinde $\lvert f' \rvert = \lvert f' - f'(c) \rvert < \varepsilon$ olur. Ortalama değer teoremine göre $f(I_j)$ o zaman uzunluğu en çok $\varepsilon/N$ olan bir aralıktır. Bu aralıklar $f(C)$'yi örter ve toplam uzunlukları en çok $N \cdot \varepsilon/N = \varepsilon$'dur. Demek ki $f(C)$ sıfır ölçülüdür. $f$'nin $\mathbb{R}$ üzerindeki kritik değerleri, aynı argümanla sıfır ölçülü olan $f(C \cap [k, k + 1])$ kümelerinin, $k \in \mathbb{Z}$, birleşimidir.
:::

::: solution exr:pou-algebra
1. $z$ haritasında $F = p$ holomorftur ve $\mathbb{R}^2$ dönüşümü olarak Jacobi determinantı $\lvert p'(z) \rvert^2$'dir. Bu yüzden $\mathbb{C}$ içindeki kritik noktalar $p'$ polinomunun kökleridir, sonlu sayıdadır. $w = 1/z$ ile $F$, $w = 0$ yakınında $w \mapsto 1/p(1/w) = w^d/(a_d + a_{d-1} w + \dots + a_0 w^d)$ biçiminde okunur ve bu en çok $\infty$ noktasını ekler. Stereografik haritalar $z$ ve $1/z$'den en çok bir karmaşık eşlenik alma kadar farklıdır ve bu kritik noktaları değiştirmez.
2. Kritik değerler sonlu bir küme oluşturur ve $S^2$'den sonlu bir küme çıkarınca bağlantılı kalır. @lem:pou-stack gereğince, $\# F^{-1}(y)$ sayısı her regüler değer yakınında sabittir. Bağlantılı bir küme üzerinde yerel sabit bir fonksiyon sabittir.
3. Bu sabit $0$ olsaydı $F(S^2)$, kritik değerlerin sonlu kümesi içinde kalırdı. Ama $F(S^2)$ bağlantılıdır ve $p$ sabit değildir, yani $F(S^2)$ sonsuzdur. Demek ki sabit pozitiftir, her regüler değer görüntüdedir ve her kritik değer tanımı gereği görüntüdedir. Böylece $F$ örtendir. $F^{-1}(\infty) = \{ \infty \}$ olduğundan, $0$ değeri bir $z \in \mathbb{C}$ için $p(z)$'dir.
:::

::: solution exr:pou-perron
1. Bir iç noktayı $\mathbf{0}$'a taşıyın, öyle ki $B_r \subseteq K \subseteq B_R$ olsun. $\mu(\mathbf{x}) = \inf \{ s > 0 : \mathbf{x} \in sK \}$ olsun. Dışbükeylik $\mu(\mathbf{x} + \mathbf{y}) \le \mu(\mathbf{x}) + \mu(\mathbf{y})$ ve $\lVert \mathbf{x} \rVert/R \le \mu(\mathbf{x}) \le \lVert \mathbf{x} \rVert/r$ verir. Böylece $\lvert \mu(\mathbf{x}) - \mu(\mathbf{y}) \rvert \le \lVert \mathbf{x} - \mathbf{y} \rVert/r$ olur ve $\mu$ süreklidir. $K$ kapalı olduğundan $K = \{ \mu \le 1 \}$. $\Phi(\mathbf{0}) = \mathbf{0}$ olmak üzere $\Phi(\mathbf{x}) = \mu(\mathbf{x}) \mathbf{x}/\lVert \mathbf{x} \rVert$ dönüşümü sınırlar sayesinde süreklidir ve $K$'yı $\bar{B}^k$ üzerine, tersi $\mathbf{y} \mapsto \lVert \mathbf{y} \rVert \mathbf{y}/\mu(\mathbf{y})$ olacak şekilde götürür. $g \colon K \to K$ sürekli ise @thm:pou-brouwer gereğince $\Phi \circ g \circ \Phi^{-1}$'in bir sabit noktası vardır ve onun $\Phi^{-1}$ altındaki görüntüsü $g$'nin bir sabit noktasıdır.
2. $\Delta$ simpleksi, $\sum_i x_i = 1$ hiperdüzleminde, $\mathbb{R}^{n-1}$'in bir kopyasında kompakt ve dışbükeydir ve $(1/n, \dots, 1/n)$ orada bir iç noktadır. $\mathbf{x} \in \Delta$ için $\mathbf{x} \ge \mathbf{0}$ ve $\mathbf{x} \ne \mathbf{0}$ olduğundan $A\mathbf{x}$'in elemanları pozitiftir. Bu yüzden $T(\mathbf{x}) = A\mathbf{x}/\sum_i (A\mathbf{x})_i$, $\Delta \to \Delta$ sürekli bir dönüşümdür. Bir sabit nokta $\lambda = \sum_i (A\mathbf{x})_i > 0$ ile $A\mathbf{x} = \lambda \mathbf{x}$ eşitliğini sağlar ve $\mathbf{x} = A\mathbf{x}/\lambda$ vektörünün elemanları pozitiftir.
:::

::: solution exr:pou-intersection-mod-2
1. @prop:pou-transversality gereğince $F^{-1}(Z)$, $M$'nin koboyutu $\dim N - \dim Z = \dim M$ olan gömülü bir altmanifoldudur, yani noktaları yalıtılmıştır. $Z$ kapalı olduğundan, kompakt $M$ içinde kapalıdır, dolayısıyla sonludur.
2. Uçlara yakın durağan olan, $F$'den $G$'ye bir $H$ homotopisi alın. $M \times (-\infty, 1/3)$ üzerinde $H$, $Z$'ye transversal olan $F \circ \mathrm{pr}_1$'dir ve $t = 1$ yakınında da durum aynıdır. @prop:pou-approximation önermesinin madde 3'ünün, $H$'yi yalnızca bu uçlardan uzakta değiştiren göreli biçimiyle, $H \pitchfork Z$ varsayabiliriz [@guillemin1974, Bölüm 2]. O zaman $W = H^{-1}(Z)$, $M \times \mathbb{R}$ içinde $1$ boyutlu bir altmanifolddur ve $t < 1/3$ için $F^{-1}(Z) \times \mathbb{R}$'ye, $t > 2/3$ için $G^{-1}(Z) \times \mathbb{R}$'ye eşittir. Böylece $W \cap (M \times [0, 1])$, sınırı $F^{-1}(Z) \times \{ 0 \} \cup G^{-1}(Z) \times \{ 1 \}$ olan kompakt bir $1$-manifolddur. @prop:pou-one-manifolds gereğince sınırının nokta sayısı çifttir, dolayısıyla $I_2(F, Z) = I_2(G, Z)$.
3. $\gamma_1$ eğrisi $Z$'ye transversaldır ve $\gamma_1^{-1}(Z)$ tek bir noktadan oluşur, yani $I_2(\gamma_1, Z) = 1$. Değeri $Z$ dışında olan sabit bir dönüşüm $Z$'ye transversaldır ve hiç noktası yoktur, yani $I_2$ değeri $0$'dır. $T^2$ bağlantılı olduğundan bütün sabit dönüşümler homotoptur, bu yüzden $\gamma_1$ hiçbirine homotop değildir.
:::

::: solution exr:pou-sard-paper
Sard, $\mathbb{R}^m$'nin bir açık kümesinden $\mathbb{R}^n$'ye $C^q$ sınıfından dönüşümleri ve Jacobi matrisinin rankı $n$'den küçük olan noktaların kümesini ele alır. Teoremi, $q \ge m - n + 1$ olduğunda ve $m < n$ iken $q \ge 1$ olduğunda bu kümenin görüntüsünün sıfır ölçülü olduğunu söyler. Daha küçük bir $q$ için önerme yanlıştır. Düzlemde, kritik noktalardan oluşan bağlantılı bir yay üzerinde sabit olmayan $C^1$ sınıfından bir fonksiyon için Whitney'nin 1935 tarihli örneğine [@whitney1935b] başvurur. $n = 1$ durumunu daha önce A. P. Morse ispatlamıştı ve Sard bunu bütün $n$ değerlerine genişletir.
:::

::: solution exr:pou-brouwer-paper
Brouwer, simpleksler hâlinde kesilmiş aynı $n$ boyutlu kapalı manifoldlar arasındaki sürekli dönüşümlerle çalışır. Bir dönüşümü, her küçük simpleksi bir simpleksin üzerine doğrusal olarak götüren bir simpleksel yaklaştırmayla değiştirir ve hedefte seçilen bir simpleksi örten simplekslerin sayısını yönlendirme işaretleriyle sayar. Sayının seçimlere bağlı olmadığını ve dönüşümün sürekli bir deformasyonu altında değişmediğini gösterir. Bu sayı derecedir. Kullanımları arasında, $n$ boyutlu bir yuvarın kendi içine her sürekli dönüşümünün bir sabit noktası olduğunu ispatlar. Sabit noktası olmayan $S^n$ küresi dönüşümü antipodal dönüşüme homotoptur, bu yüzden derecesi $(-1)^{n+1}$'dir. Sabit noktasız bir yuvar dönüşümü bu türden bir küre dönüşümü verirdi, ama derecesi $0$ olurdu. @thm:pou-brouwer ispatı sürekli dönüşümü polinomlarla yaklaştırır ve pürüzsüz dönüşümlerle mod 2 dereceyi kullanır. Brouwer simpleksler üzerinde doğrusal olan dönüşümlerle yaklaştırır ve tam sayı dereceye ihtiyaç duyar.
:::
