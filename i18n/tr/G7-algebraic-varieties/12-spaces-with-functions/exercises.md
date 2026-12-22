---
title: "Alıştırmalar"
source: content/G7-algebraic-varieties/12-spaces-with-functions/exercises.md
source_hash: "26d00d84"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kitapta her zaman olduğu gibi, $k$ cebirsel kapalı bir cisimdir.

::: exercise exr:vspc-two-origins {level=1}
$X$ iki orijinli doğru olsun. $\mathcal{O}_X(X)$'i bulun. @prop:vspc-affine-test ile $X$'in afin olmadığını gösterin.
:::

::: exercise exr:vspc-o-two {level=1}
$\mathbb{P}^1$ üzerinde $\mathcal{O}(2)$'nin geçiş fonksiyonlarını ve kesitlerinin bir tabanını iki sayfada da yazın. Tam olarak $t = 0$ ve $t = \infty$'da sıfır olan kesiti bulun.
:::

::: exercise exr:vspc-swap {level=1}
İki elemanlı grup $\mathbb{A}^2$ üzerinde $(x, y) \mapsto (y, x)$ ile etki eder. Değişmezlerin her karakteristikte $k[x + y, xy]$ olduğunu gösterin. Bölüm hangi varyetedir?
:::

::: exercise exr:vspc-not-prevariety {level=1}
$X$, ayrık topolojiyle sonsuz bir küme olsun ve her alt küme üzerindeki her fonksiyon regüler olsun. $X$'in bir fonksiyonlu uzay olduğunu ve bir ön varyete olmadığını gösterin. Sonra açık kümelerin boş küme ve tümleyeni sonlu olan kümeler olduğu ikinci bir örnek bulun.
:::

::: exercise exr:vspc-affine-intersection {level=2}
$X$ bir varyete, $U$ ve $V$ afin açık alt kümeler olsun. $U \cap V$'nin afin olduğunu gösterin. $k[U \cap V]$'nin her elemanının, $f \in k[U]$ ve $g \in k[V]$ olmak üzere, $f|_{U \cap V} \cdot g|_{U \cap V}$ çarpımlarının sonlu bir toplamı olduğunu gösterin.
:::

::: exercise exr:vspc-plane-two-origins {level=2}
$\mathbb{A}^2$'nin iki kopyasını $\mathbb{A}^2 \setminus \{ (0, 0) \}$ açık kümesi boyunca birim dönüşümle yapıştırın. Sonucun, kesişimi afin olmayan iki afin açık kümesi olduğunu gösterin. @exr:vspc-affine-intersection alıştırmasının hangi koşulu sağlanmaz?
:::

::: exercise exr:vspc-same-morphisms {level=2}
@prop:vspc-same-morphisms önermesini ispatlayın.
:::

::: exercise exr:vspc-ufd {level=2}
1. $X$, $k[X]$ bir tek türlü çarpanlama bölgesi olan indirgenemez bir afin varyete olsun. $X$'in normal olduğunu gösterin.
2. Karşıtının yanlış olduğunu gösterin: $V(xz - y^2)$ normal varyetesinin halkası bir tek türlü çarpanlama bölgesi değildir.
:::

::: exercise exr:vspc-quartic {level=2}
$y^2 = x^3(x + 1)$ eğrisinin normalleştirmesini her karakteristikte bulun. $\mathbb{A}^1$'e izomorf mudur? Orijinin üzerinde kaç nokta vardır?
:::

::: exercise exr:vspc-products {level=3}
@prop:vspc-products önermesinin ispatını tamamlayın: iki ön varyetenin çarpımını kurun ve iki çarpan da indirgenemez ise çarpımın indirgenemez olduğunu gösterin.
:::

::: exercise exr:vspc-cyclic-three {level=3}
$\operatorname{char} k \ne 3$ olsun ve $\omega \ne 1$, $\omega^3 = 1$ olsun. Mertebesi $3$ olan grup $\mathbb{A}^2$ üzerinde $(x, y) \mapsto (\omega x, \omega^2y)$ ile etki eder. Bölümün $\mathbb{A}^3$ içindeki $uv = w^3$ yüzeyi olduğunu gösterin. Tekil noktalarını bulun ve normal olduğunu gösterin.
:::

::: exercise exr:vspc-picard-pn {level=3}
$n \ge 1$ olsun. $d \mapsto \mathcal{O}(d)$'nin bir $\mathbb{Z} \to \operatorname{Pic}(\mathbb{P}^n)$ izomorfizması olduğunu gösterin. İpucu: indirgenemez bir $P$ formu için $P$'nin $g_{i1}$ rasyonel fonksiyonlarını kaç kez böldüğünü sayın.
:::

::: exercise exr:vspc-line-quotient {level=3}
Sonlu bir $G$ grubu $\mathbb{P}^1$ üzerinde otomorfizmalarla etki eder. $\mathbb{P}^1/G$'nin $\mathbb{P}^1$'e izomorf olduğunu gösterin. Bölümün varlığı için @exr:vspc-orbit-space alıştırmasını kullanabilirsiniz. $\omega$, $1$'in ilkel bir $n$'inci kökü ve $\operatorname{char} k \nmid n$ olmak üzere, $t \mapsto \omega t$ grubu için bölüm dönüşümünü verin.
:::

::: exercise exr:vspc-bijective {level=3}
$\operatorname{char} k = 0$ olsun ve $\varphi : X \to Y$, $Y$ normal olmak üzere, indirgenemez varyetelerin sonlu, birebir ve örten bir morfizması olsun. $\varphi$'nin bir izomorfizma olduğunu gösterin. $X$'in normal olduğunu varsaymanın yetmediğini ve ifadenin karakteristik $p$'de yanlış olduğunu örneklerle gösterin.
:::

::: exercise exr:vspc-hironaka {level=4 source=hironaka1962}
Koordinatları $x, y, z, w$ olan $\mathbb{P}^3$ içinde $c_1$, $c_2$ ve $c_3$; $x = w = 0$, $y = w = 0$ ve $z = w = 0$ doğruları olsun. Bunların herhangi ikisi tek bir noktada kesişir. $\mathbb{P}^3$'e bir morfizması olan, tam ve pürüzsüz bir $X$ varyetesi kuracağız ve projektif olmadığını göstereceğiz.

*Bir doğrunun patlatılması.* $B \subseteq \mathbb{A}^3 \times \mathbb{P}^1$, $a_1u_2 = a_2u_1$ olan $((a_1, a_2, a_3), [u_1 : u_2])$'lerin kümesi, $\beta$ da onun $\mathbb{A}^3$'e izdüşümü olsun. Doğru $a_1 = a_2 = 0$'dır ve $B$, bu doğrunun $\mathbb{A}^3$ içindeki patlatmasıdır.

1. $B$'nin $\mathbb{A}^3$'ün iki kopyasından yapıştırıldığını, $\beta$'nın doğrunun dışında bir izomorfizma olduğunu ve doğrunun her noktasının lifinin bir $\mathbb{P}^1$ olduğunu gösterin.
2. $V_3$, $z \ne 0$ sayfası olsun. $c_1$ ve $c_2$'nin kısımlarını içerir ve bunlar $q_3$ noktasında kesişir. $V_3$ içinde $c_1$'i patlatın, sonra $c_2 \setminus \{ q_3 \}$'ün ters görüntüsünün kapanışını patlatın. Aynısını $V_1 = \{ x \ne 0 \}$ ve $V_2 = \{ y \ne 0 \}$ sayfalarında yapın: $V_1$ üzerinde önce $c_2$ sonra $c_3$ ile, $V_2$ üzerinde önce $c_3$ sonra $c_1$ ile. Sonuçların ve $w \ne 0$ sayfasının tam ve pürüzsüz bir $X$ varyetesine yapıştırılabileceğini gösterin.
3. $l_i$, $c_i$'nin başka hiçbir doğru üzerinde olmayan bir noktasının $X$ içindeki lifi olsun. $q_3$ üzerindeki lifin, $\mathbb{P}^1$'e izomorf iki $m$ ve $l_1^0$ eğrisinden oluştuğunu gösterin. $m$'nin $l_2$ eğrilerinin bir limiti olduğunu ve $m$ ile $l_1^0$'ın birlikte $l_1$ eğrilerinin bir limiti olduğunu gösterin.
4. $\mathcal{L}$, $X$ üzerinde bir doğru demeti olsun. $l \cong \mathbb{P}^1$ olan bir $l \subseteq X$ eğrisi için $\deg(\mathcal{L}|_l)$, $\mathcal{L}|_l \cong \mathcal{O}(d)$ olan $d$ sayısı olsun. $\deg(\mathcal{L}|_{l_1})$'in $c_1$'in noktasına bağlı olmadığını ve $\deg(\mathcal{L}|_{l_1}) = \deg(\mathcal{L}|_{l_1^0}) + \deg(\mathcal{L}|_{l_2})$ olduğunu gösterin.
5. $X$'in projektif olmadığı sonucuna varın.
:::

::: exercise exr:vspc-orbit-space {level=4 source=serre1959}
Sonlu bir $G$ grubu kuazi projektif bir $X$ varyetesi üzerinde otomorfizmalarla etki etsin. Yörüngelerin $X/G$ kümesinin, bölüm topolojisiyle ve $X$ üzerinde regüler hâle gelen fonksiyonlarla bir varyete olduğunu ve @thm:vspc-quotient teoreminin 4. maddesini sağladığını gösterin. Önce her yörüngenin, $G$'nin kendisine gönderdiği bir afin açık küme içinde bulunduğunu gösterin.
:::

::: exercise exr:vspc-sign-invariants {level=2 compute=true}
$\operatorname{char} k \ne 2$ olsun. $(\mathbb{Z}/2)^2$ grubu $\mathbb{A}^3$ üzerinde çift sayıda koordinatın işaretini değiştirerek etki eder. Değişmezlerin üreteçlerini bulmak için @alg:vspc-invariants algoritmasını kullanın. Hangi bağıntıyı sağlarlar ve neden başkası yoktur? Bütün işaret değişikliklerinin grubuyla karşılaştırın.
:::

::: exercise exr:vspc-lean {level=2 lean=true}
Sonlu bir $G$ grubu değişmeli bir $B$ halkası üzerinde otomorfizmalarla etki etsin. Her $b \in B$'nin, başkatsayısı $1$ olan ve katsayıları $G$ tarafından sabit bırakılan bir polinomun sıfırı olduğunu gösterin. Sonra bunu Lean'de ispatlayın.

```lean
import Mathlib.RingTheory.Invariant.Basic

example {G B : Type*} [Group G] [Finite G] [CommRing B] [MulSemiringAction G B] (b : B) :
    ∃ f : Polynomial (FixedPoints.subring B G), f.Monic ∧ Polynomial.aeval b f = 0 := by
  sorry
```
:::

## Konuşalım

- Bir arkadaşınıza, iki düz sayfanın nasıl bir projektif doğru oluşturabildiğini ve aynı iki sayfanın neden iki orijinli bir doğru da oluşturabildiğini açıklayın.
- Grubunuzla tartışın: bir program bir varyetenin halkasını bilir, ama noktalarını bilmez. Yine de neyi bulabilir ve bu kitaptaki hangi soru zorlaşır?
- Ana fikri kendi sözlerinizle anlatın: tam bir kesir tekil bir eğriyi neden onarır ve bir yüzey üzerinde ne tekil kalabilir?
- Proje: $2$ boyutlu karmaşık matrislerden oluşan sonlu bir grup seçin; örneğin $(x, y) \mapsto (y, x)$ ve $(x, y) \mapsto (-x, y)$ tarafından üretilen grubu. Tek terimlilerin grup üzerinde ortalamasını alarak düşük dereceli değişmezler bulun ve üreteçleri ve bağıntıları tahmin edin. Başkalarına bölümün bir resmini gösterin.
