---
title: Alıştırmalar
source: content/G9-differential-topology/06-morse-theory/exercises.md
source_hash: "0a34e8a4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mrse-cosines {level=1}
$f(x, y) = \cos x + \cos y$, $(\mathbb{R}/2\pi\mathbb{Z})^2$ simidi üzerinde bir fonksiyon olsun.

1. Kritik noktaları, değerlerini ve indekslerini bulun. @eq:mrse-euler eşitliğini kontrol edin.
2. $M_{-1}$ ve $M_1$ alt düzey manifoldları nelerdir? @thm:mrse-cell, $0$ düzeyinde kaç hücre yapıştırır?
:::

::: exercise exr:mrse-cusp {level=1}
$f(x, y) = x^2 + y^3$, $\mathbb{R}^2$ üzerinde bir fonksiyon olsun.

1. $f$'nin bir Morse fonksiyonu olmadığını gösterin.
2. $f - \varepsilon y$ fonksiyonunun kritik noktalarını ve indekslerini $\varepsilon > 0$ için ve $\varepsilon < 0$ için bulun.
3. İki durumda, kritik noktalar üzerinden $(-1)^\lambda$ toplamı kaçtır?
:::

::: exercise exr:mrse-genus {level=1}
1. Kapalı yönlendirilebilir $M_g$ yüzeyinin cinsi $g$ olsun. Bu yüzey üzerindeki bir Morse fonksiyonunun en az kaç kritik noktası olmalıdır?
2. Aynı soruyu $N_h$ yüzeyi için, yani $h$ çapraz başlıklı yüzey için cevaplayın. Hangi cisim daha iyi sınırı verir, $\mathbb{Q}$ mu yoksa $\mathbb{Z}/2$ mi?
:::

::: exercise exr:mrse-negative {level=1}
$f$, boyutu $n$ olan sınırsız (sınırı boş) bir $M$ manifoldu üzerinde bir Morse fonksiyonu olsun ve $p$, indeksi $\lambda$ olan bir kritik nokta olsun.

1. $-f$ için $p$ noktasının indeksi nedir?
2. $\varphi \colon \mathbb{R} \to \mathbb{R}$ pürüzsüz ve $\varphi' > 0$ olsun. $f$ ile $\varphi \circ f$ fonksiyonlarının kritik noktalarını ve bunların indekslerini karşılaştırın.
3. $f$'nin hiç sıfırı olmasın. $f^2$ bir Morse fonksiyonu mudur ve hangi indeksleri vardır? $f$'nin bir sıfırında ne ters gider?
:::

::: exercise exr:mrse-one-variable {level=2}
$f$, $0$'ı içeren bir açık aralıkta pürüzsüz olsun ve $f(0) = f'(0) = 0$ ile $f''(0) > 0$ sağlansın.

1. $f(x) = x^2 g(x)$ olduğunu, burada $g(x) = \int_0^1 (1 - t) f''(tx) \, dt$ olmak üzere, gösterin. Ayrıca $y = x\sqrt{g(x)}$ fonksiyonunun $0$ yakınında $f = y^2$ sağlayan bir koordinat olduğunu gösterin.
2. $0$ yakınındaki başka hangi koordinatlar $f = y^2$ eşitliğini sağlar?
3. $f(x) = 1 - \cos x$ için ve $f(x) = \cosh x - 1$ için $y$'yi kısa bir formülle bulun. $0$ çevresindeki hangi aralıkta $y$ bir koordinattır?
:::

::: exercise exr:mrse-odd {level=2}
$f$, boyutu $n$ olan kapalı bir $M$ manifoldu üzerinde bir Morse fonksiyonu olsun.

1. $f$ ile $-f$ fonksiyonlarının kritik nokta sayılarını karşılaştırın. Poincaré dualitesini kullanmadan, tek $n$ için $\chi(M) = 0$ olduğu sonucunu çıkarın.
2. Tek $n$ için kritik nokta sayısının çift olduğunu gösterin.
3. Hangi kapalı yüzeyler için kritik nokta sayısı tektir?
:::

::: exercise exr:mrse-product {level=2}
$f$ ve $g$, kapalı $M$ ve $N$ manifoldları üzerinde Morse fonksiyonları olsun; kritik nokta sayıları $c_i(f)$ ve $c_j(g)$ olsun. $h(x, y) = f(x) + g(y)$, $M \times N$ üzerinde tanımlansın.

1. $h$'nin bir Morse fonksiyonu olduğunu ve $c_k(h) = \sum_{i + j = k} c_i(f) \, c_j(g)$ eşitliğini sağladığını gösterin. $\chi(M \times N) = \chi(M)\chi(N)$ sonucunu çıkarın.
2. $f$ ve $g$ bir $F$ cismi üzerinde mükemmel olsun. $h$'nin $F$ üzerinde mükemmel olduğunu gösterin.
3. $T^n = (S^1)^n$ simidi üzerindeki her Morse fonksiyonunun en az kaç kritik noktası vardır?
:::

::: exercise exr:mrse-spheres {level=2}
$p, q \geq 1$ olsun ve $f(x, y) = x_0 + 2y_0$, $S^p \times S^q$ üzerinde tanımlansın. Burada $x_0$ ve $y_0$, $x \in \mathbb{R}^{p+1}$ ve $y \in \mathbb{R}^{q+1}$ birim vektörlerinin ilk koordinatlarıdır.

1. $f$'nin kritik noktalarını, değerlerini ve indekslerini bulun.
2. Hangi $p$ ve $q$ için @cor:mrse-lacunary homolojiyi verir?
3. $H_k(S^p \times S^q; \mathbb{Z})$ gruplarını bütün $p, q \geq 1$ için bulun. Çarpanlara izdüşümler işe yarar.
:::

::: exercise exr:mrse-three {level=2}
$M$, tam üç kritik noktası olan bir Morse fonksiyonuna sahip kapalı bir yüzey olsun.

1. $M$'nin bağlantılı olduğunu gösterin.
2. İndekslerin $0$, $1$ ve $2$ olduğunu gösterin.
3. $M$'nin $\mathbb{R}P^2$ uzayına homeomorf olduğunu gösterin. $\mathbb{R}P^2$ üzerinde üç kritik noktası olan bir fonksiyon verin.
:::

::: exercise exr:mrse-focal {level=2}
$M \subseteq \mathbb{R}^N$ sınırsız (sınırı boş) bir altmanifold, $\nu_M = \{ (x, v) : x \in M, v \perp T_xM \}$ onun normal demeti ve $E \colon \nu_M \to \mathbb{R}^N$, $E(x, v) = x + v$ dönüşümü olsun. $L_p(x) = |x - p|^2$ olsun.

1. $x$'in, $L_p$ fonksiyonunun $M$ üzerinde bir kritik noktası olmasının ancak ve ancak $(x, p - x) \in \nu_M$ ise gerçekleştiğini gösterin.
2. Bu kritik noktanın ancak ve ancak $(x, p - x)$, $E$'nin bir kritik noktası ise yozlaşmış olduğunu gösterin. Sard teoreminden, $L_p$'nin hemen her $p$ için bir Morse fonksiyonu olduğu sonucunu çıkarın.
3. $M$ düzlemde bir eğri olsun ve $x(s)$ yay uzunluğuna göre bir parametrelendirme olsun; $n(s)$ bir birim normal vektör ve $\kappa(s) \neq 0$ olmak üzere $x''(s) = \kappa(s) n(s)$ sağlansın. $p = x(s) + \rho n(s)$ için $L_p$'nin $x(s)$ noktasındaki Hessiyenini bulun. Hangi $\rho$ için yozlaşmıştır ve indeks nerede $1$'dir?
4. $M$, $y = x^2$ parabolü ve $p = (0, t)$ olsun. $L_p$'nin kritik noktalarını ve indekslerini, $L_p$'nin bir Morse fonksiyonu olduğu her $t$ için bulun.
:::

::: exercise exr:mrse-strong {level=3}
$c_0, c_1, \dots$ ve $b_0, b_1, \dots$ tam sayılar olsun ve $k > n$ için $c_k = b_k = 0$ olsun.

1. Güçlü eşitsizliklerin, yani @eq:mrse-strong eşitsizliklerinin, bütün $k \geq 0$ için sağlandığını varsayın. $c_k \geq b_k$ zayıf eşitsizliklerini ve $\sum (-1)^k c_k = \sum (-1)^k b_k$ formülünü çıkarın.
2. Güçlü eşitsizliklerin bütün $k$ için ancak ve ancak @eq:mrse-polynomial eşitliğini sağlayan $r_k \geq 0$ tam sayıları varsa sağlandığını gösterin.
3. $f$, @thm:mrse-cw içindeki gibi bir Morse fonksiyonu olsun ve $c_{k-1} = c_{k+1} = 0$ olsun. $c_k = b_k$ olduğunu gösterin.
4. $f$, bağlantılı bir manifold üzerinde @thm:mrse-cw içindeki gibi bir Morse fonksiyonu olsun. $c_1 \geq c_0 - 1$ olduğunu gösterin.
:::

::: exercise exr:mrse-grassmannian {level=3}
$X$, boyutu $2$ olan $S \subset \mathbb{C}^4$ karmaşık alt uzaylarının kümesi olsun. Bu, gerçek boyutu $8$ olan kapalı bir manifolddur: haritaları, karmaşık doğrusal $A$ dönüşümleriyle @def:smf-grassmannian içindeki haritalardır. $S \in X$ için $P_S$, $S$ üzerine ortogonal izdüşümün matrisi olsun ve $D = \operatorname{diag}(1, 2, 3, 4)$ olmak üzere $f(S) = \operatorname{tr}(DP_S)$ olsun.

1. $Y$ ters Hermitsel bir matris, yani $Y^* = -Y$ olsun. $f(e^{tY}S)$ ifadesinin $t = 0$ noktasında türevini alın. Bir kritik noktada $P_S$'nin $D$ ile değişmeli olduğunu gösterin ve bunun sağlandığı altı alt uzayı bulun.
2. $S_0$, $i \in I$ için $\mathbf{e}_i$ vektörlerinin germesi olsun ve $J$, $I$'nın $\{1, 2, 3, 4\}$ içindeki tümleyeni olsun. $S_0$ yakınında, $j \in J$ ve $i \in I$ olmak üzere $A = (a_{ji})$ dönüşümünün $S$ grafiği için şunu gösterin:
$$ f(S) = f(S_0) + \sum_{i \in I, \, j \in J} (j - i) \, |a_{ji}|^2 + O(|A|^3) . $$
3. İndeksleri, $X$'in tam sayı katsayılı homolojisini ve $\chi(X)$ değerini bulun.
4. $X'$, gerçek Grassmann manifoldu $\mathrm{Gr}(2, \mathbb{R}^4)$ olsun. Aynı hesaplar $X'$ için ne verir?
:::

::: exercise exr:mrse-orthogonal {level=3}
$D$ gerçek bir $3 \times 3$ matris olsun ve $f(X) = \operatorname{tr}(DX)$, iki bileşeni olan $O(3)$ grubu üzerinde tanımlansın.

1. Tekil değer ayrışımı gereğince $D = U\Sigma V$ olur; burada $U, V \in O(3)$ ve $\Sigma = \operatorname{diag}(\sigma_1, \sigma_2, \sigma_3)$, $0 \leq \sigma_1 \leq \sigma_2 \leq \sigma_3$. $D = \Sigma$ durumunu incelemenin yeterli olduğunu gösterin.
2. $f$'nin ancak ve ancak üç $\sigma_i$ sayısı birbirinden farklı ise bir Morse fonksiyonu olduğunu gösterin.
3. Bu durumda $O(3)$ üzerindeki bütün kritik noktaları ve indekslerini bulun. İki bileşeni karşılaştırın.
4. Sonucu $O(n)$ için ifade edin. $SO(4)$ bileşeninin her indeksten kaç kritik noktası vardır?
:::

::: exercise exr:mrse-fundamental-group {level=3}
$M$ kapalı ve bağlantılı bir manifold olsun ve $f$, onun üzerinde $c_k$ tane $k$ indeksli kritik noktası olan bir Morse fonksiyonu olsun.

1. $\pi_1(M)$ grubunun $c_1 - c_0 + 1$ üreteçli ve $c_2$ bağıntılı bir sunumu olduğunu gösterin. Özel olarak $\pi_1(M)$ sonlu sunumludur.
2. $f$'nin tek bir yerel minimumu varsa ve indeksi $1$ olan hiçbir kritik noktası yoksa $M$'nin basit bağlantılı olduğunu gösterin.
3. $\dim M = 3$ olsun ve $f$'nin tek bir yerel minimumu ile tek bir yerel maksimumu olsun. $\pi_1(M)$ grubunun, bağıntı sayısı üreteç sayısına eşit olan bir sunumu olduğunu gösterin.
:::

::: exercise exr:mrse-hypersurface {level=3}
1. $V \subset \mathbb{C}^3$ tekil olmayan bir afin hiperyüzey olsun. $H_3(V; \mathbb{Z}) = H_4(V; \mathbb{Z}) = 0$ olduğunu ve $H_2(V; \mathbb{Z})$ grubunun serbest olduğunu gösterin.
2. $g$, $z_1$ ve $z_2$ değişkenlerinin sabit olmayan bir polinomu olsun ve $U = \{ (z_1, z_2) : g(z_1, z_2) \neq 0 \}$ olsun. $U$'nun, $w\,g(z_1, z_2) = 1$ ile verilen $\mathbb{C}^3$ içindeki hiperyüzeye difeomorf olduğunu gösterin. $U$'nun homolojisi için bundan ne çıkar?
3. $g = z_1z_2$ ile $H_2(U)$ grubunun $0$'dan farklı olabileceğini gösterin. $\mathbb{C}^2 \setminus \{ \mathbf{0} \}$ kümesinin hiçbir $g$ polinomu için $U$ biçiminde olmadığını gösterin.
4. $x_1^2 + x_2^2 + x_3^2 = 1$ gerçek hiperyüzeyi, $\mathbb{R}^3$ içinde bir polinomla verilen kapalı bir alt kümedir. $n = 2$ onun boyutunun yarısı değil, boyutunun kendisi olduğu hâlde $H_2 \neq 0$ sağlanır. @prop:mrse-half-index ispatının hangi adımının gerçek sayılar üzerinde bir karşılığı yoktur?
:::

::: exercise exr:mrse-lefschetz {level=4 source=andreottifrankel1959}
$W \subset \mathbb{C}P^N$ gerçek boyutu $2n$ olan kapalı bir altmanifold, $P$ bir hiperdüzlem, örneğin $z_0 = 0$, ve $A = W \cap P$ olsun. $V = W \setminus P$ kümesinin, $\mathbb{C}P^N \setminus P = \mathbb{C}^N$ içinde boyutu $n$ olan tekil olmayan bir afin varyete olduğunu ve $A$'nın $W$'nin bir altmanifoldu olduğunu varsayın. Lefschetz'in hiperdüzlem kesiti teoremini ispatlayın: $H_k(W, A; \mathbb{Z}) = 0$, $k < n$ için. Böylece $H_k(A) \to H_k(W)$, $k < n - 1$ için bir izomorfizmadır ve $k = n - 1$ için örtendir.

1. $L_p$, $V$ üzerinde has bir Morse fonksiyonu olsun ve $W_a = A \cup \{ x \in V : L_p(x) \geq a \}$ olsun. $W_a$'nın $W$'nin kapalı bir alt kümesi ve $A$'nın bir komşuluğu olduğunu ve $A$'nın her komşuluğunun büyük $a$ için $W_a$'yı içerdiğini gösterin.
2. $-L_p$'nin kritik noktalarının hangi indeksleri olabilir? @thm:mrse-cell ve eksizyon ile, $a$ bütün kritik değerlerden büyükse $k < n$ için $H_k(W, W_a) = 0$ olduğu sonucunu çıkarın.
3. $T$, $A$ çevresinde kapalı bir tüp olsun (@thm:tubn-tubular). $W_{a'} \subseteq T \subseteq W_a$ olacak şekilde $a < a'$ bulun. $A \to T$ ve $W_{a'} \to W_a$ içermelerinin homotopi denklikleri olduğunu gösterin ve $H_k(A) \to H_k(W_a)$ dönüşümünün bütün $k$ için bir izomorfizma olduğu sonucunu çıkarın.
4. İspatı bitirin. Teoremi, $P$ içinde kalmayan bir $W = \mathbb{C}P^n$ doğrusal alt uzayı için kontrol edin. Teorem, $\mathbb{C}P^3$ içindeki $z_0z_3 = z_1z_2$ yüzeyi ve onun içindeki bir $A$ koniği için ne söyler? Bu yüzey $\mathbb{C}P^1 \times \mathbb{C}P^1$ manifolduna difeomorftur.
:::

::: exercise exr:mrse-random {level=2 compute=true}
Simit üzerinde rastgele trigonometrik polinomlar alın: $a_{jk}\cos(jx + ky + \varphi_{jk})$ terimlerinin, $|j|, |k| \leq 2$ olan $(j, k) \neq (0, 0)$ ikilileri üzerinden toplamları; birbirinin ters işaretlisi olan iki ikiliden oluşan her çift için bir terim alınır. $a_{jk}$ genlikleri normal dağılımlıdır ve $\varphi_{jk}$ fazları düzgün dağılımlıdır.

1. Böyle $200$ fonksiyonun bütün kritik noktalarını @alg:mrse-critical-points ile bulun ve Morse eşitsizliklerini test edin.
2. Kaç kritik nokta ortaya çıkıyor ve hangi sıklıkla? Bu sayı neden her zaman çifttir?
3. Minimumların, eyer noktalarının ve maksimumların ortalama sayılarını karşılaştırın. Gördüğünüzü açıklayın.
:::

::: exercise exr:mrse-lean {level=3 lean=true}
Tek değişkenli Morse lemmasını Lean'de ispatlayın: $f(0) = f'(0) = 0$ ve $f''(0) > 0$ sağlayan pürüzsüz bir $f$, $0$ yakınında, $y(0) = 0$ ve $y'(0) > 0$ sağlayan pürüzsüz bir $y$ fonksiyonunun karesidir. Ters fonksiyon teoremi gereğince $y$ bu durumda bir yerel koordinattır.

```lean
import Mathlib.Analysis.Calculus.ContDiff.Deriv
import Mathlib.Analysis.Calculus.ParametricIntervalIntegral
import Mathlib.Analysis.SpecialFunctions.Sqrt
import Mathlib.MeasureTheory.Integral.IntervalIntegral.FundThmCalculus

open scoped ContDiff Topology

example (f : ℝ → ℝ) (hf : ContDiff ℝ ∞ f) (h0 : f 0 = 0) (h1 : deriv f 0 = 0)
    (h2 : 0 < deriv (deriv f) 0) :
    ∃ y : ℝ → ℝ, ContDiffAt ℝ ∞ y 0 ∧ y 0 = 0 ∧ 0 < deriv y 0 ∧
      ∀ᶠ x in 𝓝 0, f x = y x ^ 2 := by
  sorry
```
:::

## Konuşalım

- Kulplu bir fincanı elinize alın ve döndürün. Yükseklik, fincanın yüzeyi üzerinde bir fonksiyondur ve bu yüzey bir simittir. Fonksiyonun hangi konumlarda birçok kritik noktası vardır ve mümkün olan en küçük sayı kaçtır? Yüksekliğin bir Morse fonksiyonu olmadığı bir konum bulabilir misiniz?
- Bir arkadaşınız bir adanın haritasında zirveleri, geçitleri ve çanakların en alçak noktalarını sayıyor. Zirve sayısı kadar geçit buluyor ve hiç çanak bulmuyor. Kıyı, üzerinde yüksekliğin $0$ olduğu ve kritik noktasının bulunmadığı kapalı bir eğridir. Sayımda yanlış olan nedir ya da hangi varsayım sağlanmıyor?
- İki kişinin aynı manifold üzerinde farklı Morse fonksiyonları var. Fonksiyonlardan birinin $4$, öbürünün $30$ kritik noktası var. Her iki kişi manifold hakkında ne bilir ve yalnızca birinci kişi ne bilir?

*Proje.* Yeryüzünün gerçek bir bölgesinin yüksekliklerinden oluşan bir ızgara alın, örneğin ücretsiz bir sayısal yükseklik modelinin bir parçasını. Izgaranın sınırını, bütün öbürlerinden daha alçak olan yeni bir köşeye birleştirin; böylece yüzey bir küre olur. @alg:mrse-discrete-gradient ile bir ayrık gradyan hesaplayın ve kritik köşeleri, ayrıtları ve kareleri sayın. Bunların kaçı gerçek zirvelere ve geçitlere aittir ve kaçı verideki gürültüden gelir? Yükseklikleri yumuşatın ve yeniden sayın.
