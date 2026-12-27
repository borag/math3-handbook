---
title: Alıştırmalar
source: content/G9-differential-topology/11-immersions-h-principle/exercises.md
source_hash: "094640a3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:hpri-limacon {level=1}
$c(t) = (\cos t + 2 \cos 2t, \ \sin t + 2 \sin 2t)$, periyodu $2\pi$ olan bir eğri olsun. $c$'nin regüler olduğunu gösterin, dönme sayısını bulun ve iki kez geçtiği noktayı bulun.
:::

::: exercise exr:hpri-one-double-point {level=1}
Düzlemde regüler bir kapalı eğri, bir noktadan iki farklı teğet doğruyla iki kez, diğer her noktadan ise en çok bir kez geçiyor. Dönme sayısının $0$, $2$ ya da $-2$ olduğunu ve bu üç sayının hepsinin ortaya çıktığını gösterin. G3'ün basit kapalı eğriler hakkındaki teoremini kullanın: teğet toplamda $2\pi$ ya da $-2\pi$ kadar döner; burada bir köşe, $-\pi$ ile $\pi$ arasındaki dış açısıyla sayılır.
:::

::: exercise exr:hpri-det-ample {level=1}
$M$ ve $N$ yüzey olsun.

1. $\det L \neq 0$ bağıntısının dilimlerini koordinatlarla betimleyin. Bu bağıntı bol mudur?
2. $L \neq 0$ bağıntısı bol mudur?
3. @thm:hpri-ample, kapalı bir yüzeyden $\mathbb{R}^2$'ye dönüşümler için madde 2 hakkında ne söyler? $S^2$ küresi için bir çözüm verin.
:::

::: exercise exr:hpri-half-circle {level=1}
$B = \{e^{i\theta} : |\theta| \leq \pi/2\}$ bir yarım çember olsun.

1. Bir ilmek, sabit hızla $B$ boyunca $-i$'den $i$'ye gidip geri dönüyor. Ortalamasını bulun.
2. $B$ içindeki ilmeklerin ortalaması olan bütün noktaları bulun.
:::

::: exercise exr:hpri-eight-disc {level=2}
$\overline{D} \subset \mathbb{R}^2$ kapalı birim disk olsun ve $f \colon \overline{D} \to \mathbb{R}^2$, $\overline{D}$'nin bir komşuluğunun bir daldırmasının kısıtlaması olsun. $c(s) = f(e^{2\pi i s})$ olsun.

1. $c$'nin regüler olduğunu ve $\operatorname{tn}(c) = 1$ ya da $\operatorname{tn}(c) = -1$ olduğunu gösterin. Demek ki sekiz eğrisi, daldırılmış bir diskin sınırı değildir.
2. $p$, $c$ üzerinde olmayan bir nokta olsun. $c$'nin $p$ etrafındaki dolanım sayısının, $f^{-1}(p)$'nin noktalarının sayısı ya da bu sayının ters işaretlisi olduğunu ve işaretin bütün $p$'ler için aynı olduğunu gösterin.
3. $c(\theta) = (\cos \theta, \sin 3\theta)$ eğrisinin dönme sayısının $1$ olduğunu ve bu eğrinin daldırılmış bir diskin sınırı olmadığını gösterin.
:::

::: exercise exr:hpri-rank-ample {level=2}
1. $S \subset \mathbb{R}^n$, koboyutu en az $2$ olan sonlu sayıda afin alt uzayın birleşimi olsun. $\mathbb{R}^n \setminus S$'nin bağlantılı olduğunu ve dışbükey örtüsünün $\mathbb{R}^n$ olduğunu gösterin.
2. $1 \leq r \leq \min(m, n)$ olsun. $M$'den $N$'ye dönüşümler için $\operatorname{rank} L \geq r$ bağıntısının açık olduğunu ve ancak ve ancak $r < n$ ise bol olduğunu gösterin.
:::

::: exercise exr:hpri-genus-two {level=2}
1. $\Sigma$, cinsi $2$ olan kapalı, yönlendirilmiş bir yüzey olsun ve $q \in \Sigma$ olsun. @ex:hpri-torus-point örneğindeki daldırmadan yola çıkarak $\Sigma \setminus \{q\}$'nun düzleme bir daldırmasını kurun.
2. Açık Möbius şeridinin düzleme hiçbir daldırması olmadığını gösterin. Biçimsel taraftaki hangi varsayım sağlanmaz?
:::

::: exercise exr:hpri-loop-plane {level=2}
$\Omega \subseteq \mathbb{R}^2$ açık ve bağlantılı, $b \in \Omega$ ve $g \in \operatorname{conv} \Omega$ olsun. @lem:hpri-loop lemmasını bu durumda, bir ilmek için ve hız değişikliği olmadan, aşağıdaki gibi ispatlayın. $\Omega$ içinde $b$'den başlayan kapalı bir çokgen, sonlu sayıda $q_1, \dots, q_r$ noktasından geçer. İlmek çokgeni kısa bir $\varepsilon$ süresinde dolaşır ve her $q_i$ noktasında $\tau_i$ süresi kadar *bekler*.

1. $q_i$ noktalarını seçin ve ortalamayı $\tau_i$ ile $\varepsilon$ cinsinden hesaplayın.
2. $\varepsilon$ ve $\tau_i$ sayılarının, ortalama $g$ olacak şekilde seçilebileceğini gösterin.
3. İlmeği, ortalamasını değiştirmeden pürüzsüz yapın.
4. İspat, $\Omega$'nın bağlantılı olduğunu nerede, açık olduğunu nerede kullanır?
:::

::: exercise exr:hpri-torus-curves {level=2}
$T = \mathbb{R}^2 / \mathbb{Z}^2$ olsun. $TT$ demeti, $\mathbb{R}^2$'nin koordinatları sayesinde aşikârdır.

1. $S^1 \to T$ biçimsel daldırmalarının homotopi sınıflarının $\mathbb{Z}^2 \times \mathbb{Z}$'nin elemanlarına karşılık geldiğini gösterin.
2. Buradan $S^1 \to T$ daldırmalarının düzenli homotopi farkıyla sınıflarını çıkarın.
3. $T$ içinde ilmek olarak homotop olan ama düzenli homotop olmayan iki daldırma verin. $k \neq 0$ ve $(a, b) = (0, 0)$ için, ayrıca $k = 0$ ve $(a, b) \neq (0, 0)$ için $(a, b, k)$ sınıfına ait bir daldırma bulun.
:::

::: exercise exr:hpri-diffeo-turning {level=2}
$\psi \colon \mathbb{R}^2 \to \mathbb{R}^2$ bir difeomorfizma ve $c$ regüler bir kapalı eğri olsun. $\operatorname{tn}(\psi \circ c) = \operatorname{tn}(c)$ eşitliğinin $\det d\psi > 0$ ise, $\operatorname{tn}(\psi \circ c) = -\operatorname{tn}(c)$ eşitliğinin de $\det d\psi < 0$ ise sağlandığını gösterin.

*İpucu.* Önce $\psi_t(x) = \bigl( \psi(tx) - \psi(\mathbf{0}) \bigr)/t$ ifadesinin $t = 0$'a pürüzsüz biçimde genişlediğini gösterin.
:::

::: exercise exr:hpri-frames {level=2 compute=true}
@prop:hpri-explicit önermesindeki $F_{t,1}$ dönüşümleri, $|t| \leq 3/2$ için, içini dışına çevirmenin orta bölümüdür. $F_{t,1}$'in bir *üçlü noktası*, kürenin üç ya da daha fazla noktasının görüntüsü olan bir uzay noktasıdır.

1. $F_{t,1} = E \circ C \circ G_{t,1}$ olsun. $F_{t,1}$'in, kutupların görüntüleri dışındaki üçlü noktalarının $G_{t,1}$'in üçlü noktalarına karşılık geldiğini gösterin. $-t$ için üçlü nokta sayısının $t$ için olanla aynı olduğunu gösterin.
2. $t = 0$ için $(w, z)$ uzayının orijininin, silindirin dört noktasının görüntüsü olduğunu gösterin.
3. $G_{t,1}$'in üçlü noktalarını birçok başlangıç noktasından Newton yöntemiyle bulan bir program yazın. Programı $i = 1, \dots, 100$ olmak üzere $t = 0.015 \, i$ biçimindeki $100$ değer için ve $t = 0$ için çalıştırın. Kaç nokta buluyorsunuz? Program neyi ispatlar, neyi ispatlamaz?
:::

::: exercise exr:hpri-lean-loop {level=2 lean=true}
$g \in \mathbb{R}^3$ olsun. Üçüncü eksenin tümleyeninde, ortalaması $g$ olan pürüzsüz bir ilmek bulunduğunu Lean'de ispatlayın. (Bu, başlangıç noktası üzerindeki koşul olmadan @ex:hpri-line-complement örneğidir.)

```lean
import Mathlib.Analysis.SpecialFunctions.Integrals.Basic
import Mathlib.Analysis.SpecialFunctions.Trigonometric.Deriv

open Real

example (g : ℝ × ℝ × ℝ) : ∃ γ : ℝ → ℝ × ℝ × ℝ,
    ContDiff ℝ ⊤ γ ∧ (∀ s, γ (s + 1) = γ s) ∧
    (∀ s, (γ s).1 ≠ 0 ∨ (γ s).2.1 ≠ 0) ∧
    ∫ s in (0 : ℝ)..1, (γ s).1 = g.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.1 = g.2.1 ∧
    ∫ s in (0 : ℝ)..1, (γ s).2.2 = g.2.2 := by
  sorry
```
:::

::: exercise exr:hpri-space-classes {level=3}
1. @thm:hpri-smale-hirsch teoremini kullanarak, her $n \geq 3$ için bütün $S^1 \to \mathbb{R}^n$ daldırmalarının düzenli homotop olduğunu gösterin.
2. $N$, boyutu $n \geq 3$ olan paralelleştirilebilir bir manifold olsun. İki $S^1 \to N$ daldırmasının, ancak ve ancak taban noktası hareket edebilen ilmekler olarak homotop iseler düzenli homotop olduğunu gösterin. $N$ içindeki her ilmeğin bir daldırmaya homotop olduğunu gösterin.
3. $S^1$'in $S^3$ içine, $SO(3)$ içine ve $S^1 \times \mathbb{R}^2$ içine daldırmalarının kaç sınıfı vardır?
:::

::: exercise exr:hpri-sphere-two-classes {level=3}
$S^2$ üzerindeki iki regüler kapalı eğri, ancak ve ancak @ex:hpri-sphere-curves örneğindeki $\varepsilon$ işaretleri aynı ise düzenli homotoptur. Bunu aşağıdaki adımlarla ispatlayın. $\psi(z) = \bigl( 2z, |z|^2 - 1 \bigr) / (|z|^2 + 1)$, kuzey kutbundan yapılan stereografik izdüşümün tersi olsun.

1. $\psi(1/z)$'nin, $\psi(z)$'nin kürenin bir dönmesi altındaki görüntüsü olduğunu gösterin. Buradan, $\mathbb{C} \setminus \{0\}$ içindeki regüler bir kapalı $c$ eğrisi için $\psi \circ c$ ve $\psi \circ (1/c)$ eğrilerinin küre üzerinde düzenli homotop olduğu sonucunu çıkarın.
2. $\operatorname{tn}(1/c) = \operatorname{tn}(c) - 2w$ olduğunu gösterin; burada $w$, $c$'nin $0$ etrafındaki dolanım sayısıdır.
3. $|k| \geq 2$ olsun. Dönme sayısı $k$ ve $0$ etrafındaki dolanım sayısı $1$ olan bir eğri, bir de dönme sayısı $k$ ve dolanım sayısı $-1$ olan bir eğri bulun.
4. İspatı bitirin. Kuzey kutbundan geçen eğriler için ne yaparsınız?
:::

::: exercise exr:hpri-twice-dimension {level=3}
$M$, boyutu $m \geq 1$ olan, sınırı olmayan, kompakt olan ya da olmayan bir manifold olsun. $f \colon M \to \mathbb{R}^{2m}$ pürüzsüz ve $\delta \colon M \to (0, \infty)$ sürekli olsun.

1. $M$ kompakt olsun. Bölüm 2'nin hangi sonucu $f$'ye yakın daldırmalar verir ve bu yakınlık hangi uzaklığa göredir?
2. $M$'nin $\mathbb{R}^{2m}$ içine bir $g_0$ daldırması olduğunu gösterin. $M \subseteq \mathbb{R}^K$ alın ve $\mathbb{R}^K \to \mathbb{R}^{2m}$ doğrusal dönüşümlerini $M$'ye kısıtlayın.
3. @thm:hpri-ample teoreminden, $|g - f| < \delta$ olan bir $g$ daldırması bulunduğunu çıkarın.
4. $f \colon S^1 \to \mathbb{C}$ pürüzsüz, $k$ bir tam sayı ve $\varepsilon > 0$ olsun. $|c - f| < \varepsilon$ ve $\operatorname{tn}(c) = k$ olan regüler bir kapalı $c$ eğrisi bulunduğunu gösterin. $f$ regüler ve dönme sayısı farklı ise, bu neden madde 1 ile çelişmez?
:::

::: exercise exr:hpri-corrugation-constant {level=3}
@prop:hpri-corrugation önermesindeki durumda $\chi = 1$ olsun ve bütün $q \in K$ ve bütün $s$ için $|\gamma_q(s)| \leq \ell$ olduğunu varsayın.

1. Bütün $u$ için $|\Gamma(q, u)| \leq \frac{1}{2} \int_0^1 |\gamma_q(s) - \partial_jf(q)| \, ds$ olduğunu gösterin.
2. Buradan $|f_N(q) - f(q)| \leq \frac{1}{2N} \sqrt{\ell^2 - |\partial_jf(q)|^2}$ olduğunu çıkarın.
3. $\mathbb{R}$ içindeki pürüzsüz ilmeklerden oluşan bir diziyle, madde 2'deki $\frac{1}{2}$ sayısının yerine daha küçük bir sayı konamayacağını gösterin.
4. Madde 2'yi, @ex:hpri-long-curve örneğindeki $\ell = 6\pi$ olan çembere uygulayın ve tabloyla karşılaştırın. Hangi $N$'ler için $c_N$ eğrisi çembere kesinlikle $0.01$ uzaklığından daha yakındır?
:::

::: exercise exr:hpri-stable-range {level=3}
$M$, boyutu $m \geq 1$ olan, sınırı olmayan bir manifold ve $n \geq 2m + 1$ olsun. Herhangi iki $f_0, f_1 \colon M \to \mathbb{R}^n$ daldırmasının düzenli homotop olduğunu, Smale ve Hirsch teoremini kullanmadan gösterin. Özel olarak bu, $M = S^m$ için geçerlidir ve $m = 1$, $n = 3$ için @prop:hpri-space-curves önermesinin ikinci bir ispatını verir.

*İpucu.* $M \subseteq \mathbb{R}^K$ alın ve $B \colon \mathbb{R}^K \to \mathbb{R}^n$ doğrusal dönüşümleri için $f_t(x) = (1 - t)f_0(x) + tf_1(x) + t(1 - t)Bx$ ifadesine bakın. Sonra $m = 1$ ile, $2m + 1$ yerine $2m$ konamayacağını gösterin.
:::

::: exercise exr:hpri-boy {level=4 source=francismorin1980}
Boy, $\mathbb{RP}^2 = S^2/\{\pm 1\}$ projektif düzleminin $\mathbb{R}^3$ içine bir daldırmasını 1903'te buldu [@boy1903].

1. $x \in S^2$ ve $v \in T_xS^2$ için $A_x(v) = x \times v$ olsun. $A$'nın, $\mathbb{RP}^2$'nin $\mathbb{R}^3$ içine bir biçimsel daldırmasını verdiğini gösterin. Buradan $\mathbb{RP}^2$'nin $\mathbb{R}^3$ içine bir $b$ daldırması olduğu sonucunu çıkarın.
2. $g \colon S^2 \to \mathbb{R}^3$, $S^2 \to \mathbb{RP}^2$ izdüşümünün $b$ ile bileşkesi olsun. $H_t$, $\iota$ kapsama dönüşümünden $g$'ye bir düzenli homotopi olsun. $H_t$'yi kullanarak kürenin içini dışına çevirin; bu çevirmenin ortasında $g$ bulunsun.
3. $\nu$, $g$'nin @eq:hpri-normal ile verilen birim normal vektörü olsun. $\nu(-x) = -\nu(x)$ olduğunu gösterin. Küçük $|\varepsilon|$ için $g_\varepsilon = g + \varepsilon \nu$ dönüşümünün, $g_\varepsilon(-x) = g_{-\varepsilon}(x)$ eşitliğini sağlayan bir daldırma olduğunu gösterin. $\varepsilon$ pozitif bir sayıdan negatif bir sayıya giderken $g_\varepsilon$'un iki yaprağının ne yaptığını betimleyin.
4. @prop:hpri-explicit önermesindeki içini dışına çevirmenin de simetrik bir ortası vardır. Oradaki simetriyi madde 2'deki simetriyle karşılaştırın.
:::

## Konuşalım

- Bir arkadaşınız şöyle diyor: “Düzlemdeki çemberin içi dışına çevrilemez. Küreyi bir düzlemle keserseniz bir çember görürsünüz, öyleyse uzaydaki kürenin de içi dışına çevrilemez.” Bu akıl yürütmede yanlış olan nedir? Bir düzlem daldırılmış bir küreyi kestiğinde küre nasıl görünür?
- Uçları birleştirilip halka yapılmış, bir masanın üzerinde duran ince bir ip alın. İpin hangi hareketleri düzenli homotopidir ve sürtünme ya da keskin bir büküm kurallara ne ekler? Sekiz eğrisini masanın üzerinde bir çembere dönüştürmeyi deneyin, sonra da bunu bir parçasını masadan kaldırarak deneyin.
- Kendi alanınızdaki hangi koşulların, herkesin görebildiği biçimsel çözümleri ve bulunması zor gerçek çözümleri vardır? Küçük bir dalga orada işe yarar mı?

*Proje.* @sec:hpri-computing kısmındaki içini dışına çevirmenin bir filmini yapın: @exr:hpri-frames alıştırmasındaki $100$ kareyi çizin ya da aşamalardan bazılarını yazdırın. Üçlü noktaları ve dörtlü noktayı görünür kılan bir renk kuralı bulun. Sonra filminizi, başka bir kaynaktan alınan bir içini dışına çevirmenin ilk yarısıyla karşılaştırın ve çift eğrilerin sayısının değiştiği kareleri listeleyin.
