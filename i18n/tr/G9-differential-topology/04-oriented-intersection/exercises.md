---
title: Alıştırmalar
source: content/G9-differential-topology/04-oriented-intersection/exercises.md
source_hash: "1a762d0f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:oint-sine {level=1}
$X$, düzlemde $y = \sin x$ fonksiyonunun sağa doğru yönlendirilmiş grafiği, $Z$ de sağa doğru yönlendirilmiş $x$ ekseni olsun.

1. $X$ ile $Z$'nin her kesişme noktasının işaretini @eq:oint-sign yardımıyla bulun.
2. $X$'in $[-10, 10]$ üzerindeki parçasını alın. İşaretlerin toplamı kaçtır? Bu toplam neden $0$ olmak zorunda değildir ve böyle bir parça üzerindeki toplam neden yalnızca $-1$, $0$ ya da $1$ olabilir?
:::

::: exercise exr:oint-double {level=1}
$V(x, y) = (x^2 - y^2, 2xy)$ olsun.

1. $\mathbf{0}$ sıfırının indisini, $V$'nin birim çember üzerindeki açısından bulun.
2. $(x^2 - y^2 - \varepsilon, 2xy)$ alanının sıfırlarını $\varepsilon > 0$ için ve $\varepsilon < 0$ için bulun, indislerini de determinanttan bulun. Madde 1 ile karşılaştırın.
:::

::: exercise exr:oint-gradients {level=1}
1. $xy$'nin gradyanının ve $x^3 - 3xy^2$'nin gradyanının $\mathbf{0}$ noktasındaki indisini bulun.
2. $f$, $n \geq 2$ için $z^n$'nin gerçek kısmı olsun. Gradyanının $n \bar{z}^{n-1}$ olduğunu gösterin ve indisi bulun.
3. $f$'nin grafiğinin $\mathbf{0}$ noktasından aşağıya kaç vadi iner? İndisi bu sayıyla ifade edin.
:::

::: exercise exr:oint-square-plus-one {level=1}
$f(z) = z^2 + 1$ ve $f(\infty) = \infty$ olsun. Bu, $\mathbb{C} \cup \{\infty\}$ küresinden kendisine bir dönüşümdür.

1. $f$'nin $\infty$ yakınında pürüzsüz olduğunu gösterin ve derecesini $0$'ın ters görüntülerinden bulun.
2. $z \mapsto \bar{z}^2 + 1$ dönüşümünün derecesi kaçtır?
3. $f$'nin sabit noktalarını bulun ve @eq:oint-lefschetz eşitliğini kontrol edin.
:::

::: exercise exr:oint-lean-index {level=1 lean=true}
$z^k$ alanının $0$ noktasındaki indisi, $0$ çevresindeki bir çember üzerinde $\frac{1}{2\pi i} \oint \frac{(z^k)'}{z^k} \, dz$ sayısıdır. Her $k$ tam sayısı için bu sayının $k$ olduğunu Lean'de ispatlayın. $k < 0$ için $z^k$ alanı, $\bar{z}^{|k|}$ ile pozitif bir fonksiyonun çarpımıdır.

```lean
import Mathlib.MeasureTheory.Integral.CircleIntegral
import Mathlib.Analysis.Calculus.Deriv.ZPow

open Complex Real

example (k : ℤ) (R : ℝ) (hR : 0 < R) :
    (2 * π * I)⁻¹ * ∮ z in C(0, R), deriv (fun w : ℂ => w ^ k) z / z ^ k = k := by
  sorry
```
:::

::: exercise exr:oint-circle-self {level=2}
$N$ sınırı olmayan, bağlantılı, yönlendirilmiş bir yüzey, $C \subset N$ de çember olan ve bir yönlendirme taşıyan bir altmanifold olsun.

1. $C \cdot C = 0$ olduğunu @prop:oint-symmetry kullanmadan gösterin: $C$'ye homotop olan ve $C$ ile kesişmeyen bir eğri bulun.
2. $N \setminus C$'nin ancak ve ancak $N$ içinde $I(f, C) = 1$ olan bir $f$ ilmeği varsa bağlantılı olduğunu gösterin.
:::

::: exercise exr:oint-symmetry-linear {level=2}
$V$ yönlendirilmiş bir vektör uzayı, $A, B \subseteq V$ de $A + B = V$ olan, koboyutları $\alpha$ ve $\beta$ olan yönlendirilmiş alt uzaylar olsun. $A \cap B$'yi, $B$'nin $A \to V$ kapsama dönüşümü altındaki ters görüntüsü olarak yönlendirin.

1. Yönlendirilmiş uzaylar olarak $A \cap B = (-1)^{\alpha\beta} \, B \cap A$ olduğunu gösterin.
2. @prop:oint-symmetry önermesinin hangi maddesi $\alpha + \beta = \dim V$ durumudur?
3. $\mathbb{R}^3$ içinde $A$, $(\mathbf{e}_1, \mathbf{e}_2)$ tabanıyla $z = 0$ düzlemi, $B$ de $(\mathbf{e}_2, \mathbf{e}_3)$ tabanıyla $x = 0$ düzlemi olsun. $A \cap B$'nin yönünü ve $B \cap A$'nın yönünü bulun.
:::

::: exercise exr:oint-outward-ball {level=2}
$D \subset \mathbb{R}^m$ kapalı birim yuvar, $m \geq 1$, ve $V \colon D \to \mathbb{R}^m$ sürekli olsun.

1. $\partial D$ üzerinde $V(\mathbf{x}) \cdot \mathbf{x} > 0$ olsun. $V/|V|$'nin $\partial D$ üzerindeki derecesini kullanarak $V$'nin bir sıfırı olduğunu gösterin.
2. $V(\mathbf{x})$'in $\partial D$ üzerinde, $c \geq 0$ olmak üzere $-c\mathbf{x}$ biçiminde olmamasının yeterli olduğunu gösterin.
3. Brouwer teoremini çıkarın: her sürekli $f \colon D \to D$ dönüşümünün bir sabit noktası vardır.
4. Madde 1'de $V$'nin sonlu sayıda sıfırı olsun. Bunların indislerinin toplamı kaçtır?
:::

::: exercise exr:oint-hairy-sphere {level=2}
1. $n \geq 1$ için $S^{2n}$ üzerindeki her sürekli vektör alanının bir sıfırı olduğunu @thm:oint-poincare-hopf ile gösterin.
2. $S^2$ üzerinde tek bir sıfırı olan bir alan ve bu sıfırın indisini bulun.
3. $S^2$ üzerinde bütün sıfırlarının indisi $-1$ olan bir alan var mıdır? Bütün sıfırlarının indisi $1$ olan ve üç sıfırı bulunan bir alan var mıdır?
:::

::: exercise exr:oint-product-field {level=2}
1. $S^1 \times S^2$ üzerinde sıfırı olmayan bir alan yazın.
2. $M$ ve $N$ kapalı manifoldlar olsun. $M \times N$ üzerindeki $(V(x), W(y))$ alanını kullanarak $\chi(M \times N) = \chi(M)\chi(N)$ olduğunu @thm:oint-poincare-hopf yardımıyla gösterin.
3. $M$ ve $N$ bağlantılı olsun ve $M \times N$ üzerinde sıfırı olmayan bir alan bulunsun. $M$ ya da $N$ üzerinde böyle bir alan var mıdır?
:::

::: exercise exr:oint-link-direction {level=2}
$K$ ve $L$, $\mathbb{R}^3$ içinde ayrık, kapalı, yönlendirilmiş eğriler olsun.

1. Eğrilerden biri yönünü değiştirirse $\operatorname{lk}(K, L)$ nasıl değişir, her ikisi de değiştirirse nasıl değişir?
2. $\rho$, $\mathbb{R}^3$'ün bir yansıması olsun. $\operatorname{lk}(\rho(K), \rho(L)) = - \operatorname{lk}(K, L)$ olduğunu gösterin.
3. $\mathbb{R}^3$'ün sürekli bir hareketi, özdeşlikten başlayan bir homeomorfizmalar ailesidir. Böyle bir hareketin, yönleriyle birlikte, $K$'yi ayna görüntüsü $\rho(K)$'ye ve $L$'yi $\rho(L)$'ye götürdüğünü varsayın. $\operatorname{lk}(K, L)$ kaçtır?
:::

::: exercise exr:oint-surface-sphere {level=2}
$\Sigma$ kapalı, bağlantılı, yönlendirilmiş bir yüzey olsun.

1. Bir $f \colon \Sigma \to S^2$ dönüşümünün ancak ve ancak $S^2$'nin $\sigma$ alan formu için $\int_\Sigma f^* \sigma = 0$ ise sabit bir dönüşüme homotop olduğunu gösterin.
2. $\Sigma \subset \mathbb{R}^3$ olsun ve $n \colon \Sigma \to S^2$, $\mathbb{R}n(x) \oplus T_x\Sigma = \mathbb{R}^3$ olan birim normal vektör olsun. $\pm \mathbf{v}$, $n$'nin regüler değerleri olsun. $V(x) = \mathbf{v} - (\mathbf{v} \cdot n(x)) \, n(x)$'in $\Sigma$ üzerinde yozlaşmamış sıfırları olan bir alan olduğunu ve $\deg n = \chi(\Sigma)/2$ olduğunu gösterin.
3. Hangi $\Sigma \subset \mathbb{R}^3$ yüzeyleri için $n$ sabit bir dönüşüme homotoptur?
:::

::: exercise exr:oint-gauss-random {level=2 compute=true}
$\mathbb{R}^3$ içinde, katsayıları $1/f$ standart sapmasıyla normal dağılan rastgele $x(t) = \sum_{f=1}^3 (\mathbf{a}_f \cos ft + \mathbf{b}_f \sin ft)$ kapalı eğrilerini alın.

1. Aralarındaki uzaklık en az $0.15$ olan $50$ eğri çifti için, yamuk kuralıyla hesaplanan Gauss integralini, eğriler üzerindeki çokgenler için @alg:oint-linking ile bulunan sayıyla karşılaştırın. Hangi kenetlenme sayıları ortaya çıkıyor? Her eğri üzerinde $400$ nokta için integralin hatası ne kadar büyüktür?
2. Birbirine yaklaşan iki eğri için ne ters gider? Kenetlenme sayısının eğrininkiyle aynı olması için çokgenin neye ihtiyacı vardır?
:::

::: exercise exr:oint-torus-fixed {level=3}
$A$, $\det(1 - A) \neq 0$ olan bir $n \times n$ tam sayı matrisi, $f_A$ da $T^n = \mathbb{R}^n/\mathbb{Z}^n$'nin bu matrisle verilen dönüşümü olsun. @thm:lef-torus gereğince bu dönüşümün $|\det(1 - A)|$ sabit noktası vardır. $f \colon T^n \to T^n$ sürekli ve $f_A$'ya homotop olsun.

1. $f$'nin, $\mathbb{R}^n$'nin bir $F(x) = Ax + g(x)$ dönüşümüyle verildiğini gösterin; burada $g$ süreklidir ve periyotları $\mathbb{Z}^n$'dir.
2. $F(x) = x + c$ denkleminin her $c \in \mathbb{Z}^n$ için bir çözümü olduğunu gösterin.
3. $f$'nin en az $|\det(1 - A)|$ sabit noktası olduğunu çıkarın.
4. $f$ pürüzsüz ve sabit noktaları yozlaşmamış olsun. İşaretlerinin toplamı kaçtır?
:::

::: exercise exr:oint-odd-euler {level=3}
$M$, boyutu $m$ olan kapalı bir manifold olsun.

1. $V$ ile $-V$'nin indislerini karşılaştırın ve tek $m$ için $\chi(M) = 0$ olduğunu, mod $2$ katsayılı homoloji kullanmadan ispatlayın. Bir yönlendirme gerekli midir?
2. $M$ bağlantılı ve yönlendirilmiş olsun. $M \times M$ içinde $\Delta \cdot \Delta = \chi(M)$ olduğunu gösterin ve tek $m$ için ikinci bir ispat verin.
3. $\phi_t$, $\chi(M) \neq 0$ olan kapalı bir $M$ manifoldu üzerinde sürekli bir akış olsun. Bütün $\phi_t$'lerin hep birlikte ortak bir sabit noktası olduğunu gösterin.
:::

::: exercise exr:oint-hopf-map {level=3}
$S^3 = \{(z, w) \in \mathbb{C}^2 : |z|^2 + |w|^2 = 1\}$ olsun ve $p \colon S^3 \to S^2 = \mathbb{C} \cup \{\infty\}$, $p(z, w) = z/w$, Hopf dönüşümü olsun. $S^3$ içindeki iki ayrık yönlendirilmiş eğri için her ikisinin de dışında bir nokta alın. Kenetlenme sayısı, eğrilerin bu noktadan yapılan ve yönü koruyan stereografik izdüşüm altındaki görüntülerinin kenetlenme sayısı olsun. Noktanın seçiminin önemli olmadığını ispatsız kullanın.

1. $p^{-1}(0)$ ile $p^{-1}(\infty)$'un kenetlenme sayısının $\pm 1$ olduğunu gösterin. $p$'nin herhangi iki farklı lifinin, ters görüntü yönlendirmeleriyle, aynı $h = \pm 1$ kenetlenme sayısına sahip olduğunu gösterin.
2. $q \colon S^2 \to S^2$ pürüzsüz ve derecesi $d$ olsun, $a \neq b$ de $q$'nun regüler değerleri olsun. $(q \circ p)^{-1}(a)$ ile $(q \circ p)^{-1}(b)$'nin kenetlenme sayısının $d^2 h$ olduğunu gösterin.
:::

::: exercise exr:oint-cp2-maps {level=3}
1. $d \geq 2$ ve $\mathbb{C}P^2$ üzerinde $f([x, y, z]) = [x^d, y^d, z^d]$ olsun. Bütün sabit noktaları bulun, bunların yozlaşmamış ve $+1$ işaretli olduğunu gösterin ve onları sayın.
2. $f \colon \mathbb{C}P^2 \to \mathbb{C}P^2$ sürekli olsun. G5 gereğince $f$, $H^2$ üzerinde bir $d$ tam sayısı olarak, $H^4$ üzerinde de $d^2$ olarak etki eder. $f$'nin bir sabit noktası olduğunu gösterin (@prop:lef-even-projective ile karşılaştırın). Ayrıca sabit noktaları yozlaşmamış ve $d \neq 0, -1$ olan pürüzsüz bir $f$'nin en az üç sabit noktası olduğunu gösterin.
3. $\mathbb{C}P^2$'den kendisine derecesi $-1$ olan bir dönüşüm bulunmadığını gösterin.
:::

::: exercise exr:oint-calugareanu {level=4 source=fuller1971}
Bir şerit, $\mathbb{R}^3$ içinde çift noktası olmayan, yay uzunluğu $s \in \mathbb{R}/\ell\mathbb{Z}$ olan pürüzsüz bir kapalı $x(s)$ eğrisi ile $u \perp T = x'$ koşulunu sağlayan birim vektörlerin pürüzsüz bir $u(s)$ alanıdır. Küçük $\varepsilon > 0$ için $K$ eğrisi ile şeridin ikinci kenarı $K_\varepsilon$, yani $x + \varepsilon u$, ayrıktır. $\operatorname{Lk} = \operatorname{lk}(K, K_\varepsilon)$ olsun ve şunları tanımlayalım:
$$ \operatorname{Tw} = \frac{1}{2\pi} \oint \det(T, u, u') \, ds , \qquad \operatorname{Wr} = \frac{1}{4\pi} \oint \oint \frac{\det \bigl( x(s) - x(t), \, x'(s), \, x'(t) \bigr)}{|x(s) - x(t)|^3} \, ds \, dt . $$
Bunlar kenetlenme sayısı, *büküm* ve *kıvrılma*dır. Şu Călugăreanu formülünü ispatlayın:
$$ \operatorname{Lk} = \operatorname{Wr} + \operatorname{Tw} . $$ {#eq:oint-calugareanu}

1. $A$, $s \leq t \leq s + \ell$ olan $(s, t)$ ikililerinin kümesi olsun; burada $(s, t)$ ile $(s + \ell, t + \ell)$ özdeşleştirilir. $e(s, t) = (x(t) - x(s))/|x(t) - x(s)|$'nin, $e(s, s) = T(s)$ ve $e(s, s + \ell) = -T(s)$ olacak şekilde pürüzsüz bir $A \to S^2$ dönüşümüne genişlediğini gösterin. $4\pi \operatorname{Wr} = \int_A e^*\sigma$'nın sonlu olduğunu çıkarın.
2. $c(s, \varphi) = \cos\varphi \, u(s) + \sin\varphi \, T(s)$, $|\varphi| \leq \pi/2$, için $\int c^* \sigma = 4\pi \operatorname{Tw}$ olduğunu gösterin.
3. $\lambda_\varepsilon$, $K$ ve $K_\varepsilon$ için @eq:oint-linking ile verilen dönüşüm, $h > 0$ da küçük olsun. $\int \lambda_\varepsilon^*\sigma$ integralini $|t - s| \geq h$ parçası üzerinde ve $|t - s| \leq h$ şeridi üzerinde inceleyin, önce $\varepsilon \to 0$, sonra $h \to 0$ alın ve @eq:oint-calugareanu eşitliğini ispatlayın.
4. Bir düzlemde bulunan bir eğri için $\operatorname{Wr}$ değerini hesaplayın. Üç sayıdan hangileri yalnızca $x$ eğrisine bağlıdır ve hangileri tam sayıdır?
:::

## Konuşalım

- Bir kemeri elinize alın, onda bir tam büküm yapın ve tokasını kapatın. Şimdi kapalı kemeri, bir ilmekle birlikte düz duracak şekilde bir masanın üzerine koyun. Büküm nereye gitti? @exr:oint-calugareanu alıştırmasındaki sözcükleri kullanın.
- Yeryüzündeki rüzgârın bir haritası, rüzgârsız bazı noktalar gösteriyor. Bir arkadaşınız üç sakin nokta sayıyor ve bunların her birinin, çevresinde çemberler olan bir fırtınanın merkezi olduğunu söylüyor. Bu mümkün müdür? Başka hangi türden bir sakin nokta bulunmak zorundadır?
- İki kişi aynı diyagramda iki kapalı eğrinin kesişme noktalarını sayıyor ve her kesişme noktası için farklı işaretler buluyor. Kullandıkları kurallarda ne farklı olabilir? Bu bölümün hangi önermeleri her ikisi için de doğru kalır?

*Proje.* Düzlemdeki bir alanın çizimini, yani oklardan oluşan bir ızgarayı okuyan bir program yazın. Program, küçük karelerin sınırları üzerindeki okların dönüşlerinden, indisi $0$'dan farklı olan kareleri bulsun. Programı, her oka küçük bir hata ekleyerek @ex:oint-powers üzerinde deneyin. Bütün kareler üzerindeki toplam hâlâ doğru olduğu hâlde, kaba bir ızgara ne zaman yanlış bir indis verir?
