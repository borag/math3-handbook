---
title: "Alıştırmalar"
source: content/G5-algebraic-topology/07-exact-sequences-excision/exercises.md
source_hash: "fb504e1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:exc-disc-pair {level=1}
$n \ge 1$ olsun. $(D^n, S^{n-1})$ çiftinin indirgenmiş uzun tam dizisini yazın ve onu kullanarak bütün $k$ için $H_k(D^n, S^{n-1})$'i bulun. Sonucu @prop:exc-good-pair-quotient ve $D^n / S^{n-1} \cong S^n$ ile kontrol edin.
:::

::: exercise exr:exc-wedge-mv {level=1}
$X = S^1 \vee S^1$, kama noktası $x_0$ ile verilsin. $U$, birinci çember ile ikinci çemberin $x_0$ çevresindeki açık bir yayının birleşimi, $V$ ise ikinci çember ile birincinin açık bir yayının birleşimi olsun. $U$, $V$ ve $U \cap V$'nin homotopi tiplerini bulun ve $H_n(X)$'i @thm:exc-mayer-vietoris ile hesaplayın. @eq:exc-wedge ile karşılaştırın.
:::

::: exercise exr:exc-euler-sphere {level=1}
$\sum_k (-1)^k b_k(S^n)$ Euler karakteristiğini @thm:exc-spheres teoreminden hesaplayın. $(n + 1)$-simpleksin sınırı, uzayı $S^n$'ye homeomorf olan bir simpleksel komplekstir. Her boyuttaki simplekslerini sayın ve sayıların alterne toplamının aynı sayıyı verdiğini kontrol edin.
:::

::: exercise exr:exc-pair-point {level=1}
$A = \{ 1, -1 \} \subseteq S^1$ olsun. Çiftin dizisini kullanarak bütün $n$ için $H_n(S^1, A)$'yı hesaplayın. Sonra grupları $S^1 / A$ bölüm uzayından ve @prop:exc-good-pair-quotient önermesinden yeniden bulun.
:::

::: exercise exr:exc-lean-exact {level=1 lean=true}
$2$ ile çarpma ve ardından $2$ modülünde indirgeme olan $\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2$ dizisinin orta terimde tam olduğunu Lean'de ispatlayın. Mathlib'de `Function.Exact f g`, `f`'nin görüntüsünün `g`'nin çekirdeği olduğunu `∀ y, g y = 0 ↔ y ∈ Set.range f` biçiminde söyler.

```lean
import Mathlib.Algebra.Exact.Basic
import Mathlib.Data.ZMod.Basic

example : Function.Exact (fun n : ℤ => 2 * n) (fun n : ℤ => (n : ZMod 2)) := by
  sorry
```

`ZMod.intCast_zmod_eq_zero_iff_dvd` lemması $2$ modülünde indirgemeyi bölünebilirliğe çevirir.
:::

::: lean exr:exc-lean-exact
:::

::: exercise exr:exc-punctured-space {level=2}
$n \ge 2$ olsun ve $X$, $k \ge 1$ noktası çıkarılmış $\mathbb{R}^n$ olsun. $\tilde{H}_{n-1}(X) \cong \mathbb{Z}^k$ olduğunu ve öteki indirgenmiş grupların $0$ olduğunu gösterin. (Noktalardan yalnız birini içeren bir açık yarı uzayla, $k$ üzerinden tümevarım kullanın.) $n = 1$ için ne değişir?
:::

::: exercise exr:exc-knot-complement {level=2}
$C \subseteq S^3$ gömülü bir çember olsun. @prop:exc-complements önermesini kullanarak $S^3 \setminus C$'nin homolojisini bulun. Demek ki aşikâr düğümün tümleyeni ile yonca düğümünün tümleyeni aynı homolojiye sahiptir. @prop:svk-trefoil önermesinden temel gruplarının izomorf olmadığını gösterin ve iki grubun da değişmelileştirmesinin, @thm:shom-hurewicz teoreminin gerektirdiği gibi, $\mathbb{Z}$ olduğunu kontrol edin.
:::

::: exercise exr:exc-four-lemma {level=2}
Satırları tam olan @eq:exc-five-rows diyagramını alın.

1. $f_2$ ve $f_4$'ün örten, $f_5$'in birebir olduğunu varsayın. $f_3$'ün örten olduğunu gösterin.
2. $f_2$ ve $f_4$'ün birebir, $f_1$'in örten olduğunu varsayın. $f_3$'ün birebir olduğunu gösterin.
3. $0 \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to \mathbb{Z}/2 \to 0$ ve $0 \to \mathbb{Z} \to \mathbb{Z} \oplus \mathbb{Z}/2 \to \mathbb{Z}/2 \to 0$ satırlarının uç terimleri izomorftur, ama orta terimleri izomorf değildir. @prop:exc-five-lemma neden uygulanmaz?
:::

::: exercise exr:exc-disc-local {level=2}
Kapalı diskin $H_k(D^n, D^n - x)$ yerel homoloji gruplarını, $|x| < 1$ olan bir $x$ noktası ve $|x| = 1$ olan bir nokta için hesaplayın. $D^n$'nin kendisi üzerine bir homeomorfizmasının $S^{n-1}$'i $S^{n-1}$ üzerine gönderdiği ve $D^n$'nin $\mathbb{R}^n$'ye homeomorf olmadığı sonucuna varın.
:::

::: exercise exr:exc-rp2-mv {level=2}
$\mathbb{R}P^2$'yi, $U \cap V$ bir açık dairesel halka olmak üzere, bir açık $U$ Möbius şeridi ile bir açık $V$ diskinin birleşimi olarak yazın. $H_n(\mathbb{R}P^2)$'yi @thm:exc-mayer-vietoris ile hesaplayın ve @eq:exc-two-cell ile karşılaştırın.
:::

::: exercise exr:exc-subdivide-compute {level=2 compute=true}
Go paketi `mayervietoris`'in `Subdivide` ve `Betti` fonksiyonlarını kullanın. Bir dörtyüzlünün sınırının, $7$ köşeli simidin ve $6$ köşeli projektif düzlemin her birinin ikişer kez altbölüntüsünü alın. Her düzeyde, her boyuttaki simplekslerin sayılarını ve Betti sayılarını listeleyin. @alg:exc-subdivide için verilen yüz sayılarını ve Euler karakteristiğini kontrol edin.
:::

::: exercise exr:exc-mv-compute {level=2 compute=true}
Go paketi `mayervietoris`'in `Sequence` fonksiyonunu kullanın. $6$ köşeli projektif düzlemi, bir köşenin yıldızına ve bu köşeyi içermeyen üçgenlerin kapalı kümesine ayırın. Üç parçanın $b_n$ sayılarını ve $\varphi_n$ ranklarını yazın ve @eq:exc-mv-ranks eşitliğini kontrol edin. Rasyonel Betti sayılarının $H_1(\mathbb{R}P^2) \cong \mathbb{Z}/2$'yi neden göremediğini açıklayın.
:::

::: exercise exr:exc-natural {level=3}
@thm:exc-long-exact teoreminin 2. maddesini ispatlayın. Önce $\beta_*$ ve $\gamma_*$'ın $i_*$ ve $j_*$ ile değişmeli olduğunu gösterin. Sonra bir elemanı @eq:exc-connecting inşasında iki satırda da takip edin ve ikinci satırda yapılan seçimlerin sınıfı değiştirmediğini gösterin.
:::

::: exercise exr:exc-mv-from-excision {level=3}
$A, B \subseteq X$'in içleri $X$'i örtsün. @thm:exc-mayer-vietoris teoreminin 1. maddesini, küçük zincirler kullanmadan, eksizyondan ispatlayın. $(B, A \cap B)$ çiftinin dizisinden $(X, A)$ çiftinin dizisine giden dönüşümü kullanın. @thm:exc-excision gereğince her üçüncü dönüşüm bir izomorfizmadır. Uzun tam dizilerin böyle bir dönüşümünün, @thm:exc-mayer-vietoris teoremindeki biçimde bir uzun tam dizi verdiğini gösterin.
:::

::: exercise exr:exc-brouwer-variant {level=3}
1. $Y \subseteq \mathbb{R}^n$ kompakt, dışbükey ve bir iç noktası olan bir küme olsun. Her $Y \to Y$ dönüşümünün bir sabit noktası olduğunu gösterin.
2. $g \colon D^n \to \mathbb{R}^n$ sürekli ve $x \in S^{n-1}$ için $g(x) = x$ olsun. Bir $x$ için $g(x) = 0$ olduğunu gösterin.
3. $x \in S^{n-1}$ için $g(x) = x$ yerine $g(x) \cdot x > 0$ konduğunda da 2'nin geçerli olduğunu gösterin.
:::

::: exercise exr:exc-boundary-maps {level=3}
$M$, sınır noktalarının kümesi $\partial M$ olan, sınırı olan bir $n$-manifold olsun.

1. $\partial M$'nin $M$'de kapalı olduğunu ve sınır noktası olmayan bir $(n-1)$-manifold olduğunu gösterin.
2. $f \colon M \to N$, sınırı olan manifoldların bir homeomorfizması olsun. $f$'nin bir $\partial M \to \partial N$ homeomorfizmasına kısıtlandığını gösterin.
3. $S^1 \times [0, 1]$ kapalı dairesel halkasının ve kapalı Möbius şeridinin homeomorf olmadığını gösterin. Sınırlarını karşılaştırın.
:::

::: exercise exr:exc-brouwer-domain {level=4 source=brouwer1912}
Brouwer bölgenin değişmezliğini manifoldlar için ifade etti. $M$ ve $N$, sınır noktası olmayan $n$-manifoldlar olsun ve $f \colon M \to N$ sürekli ve birebir olsun.

1. $f$'nin açık olduğunu, dolayısıyla $N$'nin bir açık alt kümesi üzerine bir homeomorfizma olduğunu gösterin.
2. $M$ kompakt ve boş olmayan, $N$ bağlantılı olsun. $f$'nin örten olduğunu gösterin.
3. $S^n$'nin $\mathbb{R}^n$'ye gömülmediği ve $m < n$ için hiçbir $n$-manifoldun bir $m$-manifolda gömülmediği sonucuna varın.
:::

::: exercise exr:exc-eilenberg-steenrod {level=4 source=eilenbergsteenrod1952}
Eilenberg ve Steenrod anlamında bir homoloji teorisi, her çift için $h_n(X, A)$ gruplarını ve çiftlerin her dönüşümü için $f_*$ homomorfizmalarını, funktör kurallarına uyarak ve doğal bir $\partial \colon h_n(X, A) \to h_{n-1}(A, \varnothing)$ dönüşümüyle verir. Aksiyomlar şunlardır: çiftlerin homotop dönüşümleri aynı dönüşümleri indükler; her çiftin dizisi tamdır; eksizyon @thm:exc-excision teoremindeki gibi geçerlidir; ve $n \ne 0$ için $h_n(\text{nokta}) = 0$'dır.

1. Yalnızca aksiyomları kullanarak $h_n(D^k, S^{k-1})$ ve $h_n(S^k)$'yi $G = h_0(\text{nokta})$ cinsinden hesaplayın.
2. Aksiyomların, iki açık kalotla örtülen bir küre için bir Mayer-Vietoris dizisi verdiğini gösterin. (@exr:exc-mv-from-excision alıştırmasını kullanın.)
3. $X$ sonlu bir Delta kompleksi olsun. $h_n(X^k, X^{k-1})$'in, her $k$-simpleks için bir tane olmak üzere, $h_n(D^k, S^{k-1})$'in kopyalarının direkt toplamı olduğunu gösterin. @thm:shom-simplicial-singular teoreminin ispatının ilk adımını izleyin ve bunun yalnızca aksiyomları kullandığını kontrol edin.
:::
