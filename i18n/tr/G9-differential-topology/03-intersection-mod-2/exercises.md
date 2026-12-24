---
title: Alıştırmalar
source: content/G9-differential-topology/03-intersection-mod-2/exercises.md
source_hash: "9e1c09a5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:mint-great-circles {level=1}
$C_1 \neq C_2$, $S^2$ üzerinde iki büyük çember olsun.

1. Bunların transversal olduğunu gösterin ve $C_1 \cdot C_2$ ile $C_1 \cdot C_1$ sayılarını bulun.
2. Bunların $\mathbb{R}P^2$ içindeki görüntüleri, bir kez kesişen iki doğrudur. Bu, madde 1 ile neden çelişmez?
:::

::: exercise exr:mint-circle-plane {level=1}
$\mathbb{R}^3$ içinde bir çember ile bir düzlemin kaç ortak noktası olabilir? Hangi durumlarda bunlar transversaldir? @ex:mint-plane-curves ile karşılaştırın.
:::

::: exercise exr:mint-torus-self {level=1}
$f$, simit üzerinde $(2, 1)$ sınıfından bir ilmek olsun.

1. $I_2(f, f)$ sayısını hesaplayın ve düz $f$ için, $f$ ile homotop olan ve $f$ ile kesişmeyen bir ilmek bulun.
2. Hangi $(c, d)$ sınıfları için $f$ ile $(c, d)$ sınıfından bir ilmeğin kesişim sayısı $1$'e eşittir?
3. Hangi ilmeklerin her ilmekle kesişim sayısı $0$'dır?
:::

::: exercise exr:mint-two-colours {level=1}
Bir $f \colon S^1 \to \mathbb{R}^2$ kapalı eğrisi pürüzsüzdür, $f' \neq \mathbf{0}$ koşulunu sağlar ve kendisini sonlu sayıda noktada keser. Tümleyenin her bölgesine kırmızı ya da mavi bir renk verin; öyle ki eğrinin her yayı boyunca uzanan iki bölgenin renkleri farklı olsun. Kuralınızın işe yaradığını ispatlayın.
:::

::: exercise exr:mint-lean-parity {level=1 lean=true}
Uç noktaların sayısının ardındaki iki olguyu Lean'de ispatlayın.

1. Her köşesinin derecesi $1$ ya da $2$ olan sonlu bir çizgede, derecesi $1$ olan köşelerin sayısı çifttir.
2. $a_i < b_i$ olmak üzere sonlu sayıda ayrık $[a_i, b_i]$ kapalı aralığının uç noktalarının sayısı çifttir.

```lean
import Mathlib.Basic.Real.Basic
import Mathlib.Combinatorics.SimpleGraph.DegreeSum
import Mathlib.Order.Interval.Set.Basic

example {V : Type*} [Fintype V] (G : SimpleGraph V) [DecidableRel G.Adj]
    (h : ∀ v, G.degree v = 1 ∨ G.degree v = 2) :
    Even (Finset.univ.filter fun v => G.degree v = 1).card := by
  sorry

example {n : ℕ} (a b : Fin n → ℝ) (hab : ∀ i, a i < b i)
    (hd : Pairwise fun i j => Disjoint (Set.Icc (a i) (b i)) (Set.Icc (a j) (b j))) :
    Even (Finset.univ.image a ∪ Finset.univ.image b).card := by
  sorry
```
:::

::: exercise exr:mint-homotopy-point {level=2}
$X$ kompakt ve sınırı olmayan bir manifold, $\dim X = \dim N$ olsun ve $y$, homotop $g_0, g_1 \colon X \to N$ pürüzsüz dönüşümlerinin bir regüler değeri olsun.

1. @thm:mint-homotopy içindeki madde 1'i $Z = \{y\}$ için @cor:trnv-fixed-boundary kullanmadan ispatlayın. Homotopi yerine $y$ noktasını hareket ettirin; bunu @lem:pou-stack ve Sard teoremi yardımıyla yapın.
2. $X = S^1$, $N = \mathbb{R}$ ve $y = 0$ için öyle bir $G$ pürüzsüz homotopisi bulun ki $0$, $g_0$ ve $g_1$'in bir regüler değeri olsun ama $G^{-1}(0)$ bir manifold olmasın.
:::

::: exercise exr:mint-core-complement {level=2}
1. $E_1$ Möbius şeridinde özün tümleyeninin bağlantılı olduğunu gösterin.
2. $C$, bağlantılı bir $N$ yüzeyinde tek yanlı bir eğri olsun. $N \setminus C$'nin bağlantılı olduğunu gösterin.
:::

::: exercise exr:mint-mobius-sphere {level=2}
1. $S \subset S^3$ sınırı olmayan kompakt bir yüzey olsun. $S$'nin tek yanlı bir $C$ eğrisi içerdiğini varsayın. $C$'yi, $S$'nin $S^3$ içindeki normal demeti boyunca iterek $S$ ile tam olarak bir kez kesişen bir ilmek elde edin ve bir çelişkiye ulaşın. @thm:mint-separation sonucunu kullanmayın.
2. $S^1 \times S^2$'nin, Klein şişesi olan bir altmanifoldu bulunduğunu gösterin.
:::

::: exercise exr:mint-loops {level=2}
$N$ sınırı olmayan bir yüzey ve $f, g \colon S^1 \to N$, $I_2(f, g) = 1$ koşulunu sağlayan ilmekler olsun. Şunları gösterin:

1. ne $f$ ne de $g$ sabit bir dönüşüme homotoptur;
2. $f$'nin $z \mapsto h(z^2)$ dönüşümüne homotop olmasını sağlayan hiçbir $h$ ilmeği yoktur.
:::

::: exercise exr:mint-no-antipode {level=2}
$n \geq 1$ olsun ve $f \colon S^n \to S^n$ sürekli olup bütün $\mathbf{x}$'ler için $f(\mathbf{x}) \neq -\mathbf{x}$ koşulunu sağlasın. $\deg_2 f = 1$ olduğunu gösterin. Karşıtı doğru mudur?
:::

::: exercise exr:mint-antipodal {level=2}
$n \geq 1$ olsun. $S^n$'nin antipodal dönüşümünün sabit bir dönüşüme homotop olmadığını gösterin. Buradan, $\deg_2 f = 0$ koşulunu sağlayan her sürekli $f \colon S^n \to S^n$ dönüşümünün $f(\mathbf{x}) = \mathbf{x}$ olan bir noktası ve $f(\mathbf{x}) = -\mathbf{x}$ olan bir noktası bulunduğu sonucunu çıkarın.
:::

::: exercise exr:mint-square-root {level=2}
$m \geq 2$ bir tam sayı olsun. $m$ çift ise bütün $z$'ler için $s(z)^m = z$ koşulunu sağlayan hiçbir sürekli $s \colon S^1 \to S^1$ dönüşümünün bulunmadığını gösterin. Bu akıl yürütme $m = 3$ için ne verir?
:::

::: exercise exr:mint-ray-torus {level=2 compute=true}
$T$, $(\sqrt{x^2 + y^2} - 2)^2 + z^2 = 1$ koşulunu sağlayan bütün noktaların oluşturduğu simit olsun. İki açının oluşturduğu kareyi $n \times k$ dikdörtgene, bunların her birini de iki üçgene bölün. Bu, köşeleri $T$ üzerinde olan kapalı bir ağ verir.

1. $|x|, |y| \leq 3.2$, $|z| \leq 1.2$ kutusunda $10\,000$ rastgele nokta alın. $12 \times 6$, $24 \times 12$ ve $48 \times 24$ ağları için @alg:mint-ray-parity ile bulunan cevabı $(\sqrt{x^2 + y^2} - 2)^2 + z^2 - 1$ ifadesinin işaretiyle karşılaştırın. Kaç noktada fark vardır?
2. Ağ, simidin kendisi değildir. Her ağ için öyle bir $\delta$ bulun ki $T$'ye uzaklığı $\delta$'dan büyük olan her noktada iki cevap aynı olmak zorunda olsun ve bunu ispatlayın.
:::

::: exercise exr:mint-diagonal-euler {level=3}
$M$, boyutu $1$ ya da $2$ olan, sınırı olmayan kompakt bir manifold ve $\Delta \subset M \times M$ köşegeni olsun. $\Delta \cdot \Delta \equiv \chi(M) \pmod 2$ olduğunu gösterin. Bir yüzey için pürüzsüz bir üçgenleme alın ve her üçgen üzerinde, $b_0, b_1, b_2$ barisentrik koordinatlarıyla, şu eşitliği sağlayan vektör alanını alın:
$$ \dot b_i = b_i (b_i - b_0^2 - b_1^2 - b_2^2) . $$
:::

::: exercise exr:mint-projective-boundary {level=3}
$n \geq 2$ çift olsun. $\mathbb{R}P^n$'nin kompakt bir manifoldun sınırı olmadığını gösterin. $\mathbb{R}P^n = \partial W$ olduğunu varsayın, $W$'nin iki kopyasını sınır boyunca yapıştırın ve @prop:pdual-odd-euler sonucunu kullanın. $n = 1$ ve $n = 3$ için ne söylenebilir?
:::

::: exercise exr:mint-odd-polynomial {level=3}
1. @prop:mint-bezout yardımıyla, derecesi tek olan gerçek bir polinomun gerçek bir kökü bulunduğu sonucunu çıkarın.
2. $q_1, \dots, q_n$, $n$ değişkenli ve dereceleri $d_1, \dots, d_n$ tek olan gerçek polinomlar olsun. Bu en yüksek derecelerdeki homojen kısımların $\mathbb{R}^n$ içindeki ortak sıfırı yalnızca $\mathbf{0}$ olsun. $q_1, \dots, q_n$ polinomlarının $\mathbb{R}^n$ içinde ortak bir sıfırı bulunduğunu gösterin.
3. En yüksek dereceli kısımlar üzerindeki koşulun gerekli olduğunu bir örnekle gösterin.
:::

::: exercise exr:mint-lusternik {level=3}
1. $F_i$ kümeleri kapalı olmak üzere $S^2 = F_1 \cup F_2 \cup F_3$ olsun. Bunlardan birinin iki antipodal nokta içerdiğini gösterin. Aynı sonucu $S^n$ ve $n + 1$ kapalı küme için ifade edin ve ispatlayın.
2. $S^2$'yi, hiçbiri iki antipodal nokta içermeyen dört kapalı kümeyle örtün.
:::

::: exercise exr:mint-necklace {level=4 source=matousek2003}
Açık bir kolyede $m$ renkte boncuk vardır ve her renkteki boncukların sayısı çifttir. İki hırsız, kolyeyi boncukların arasından kesmek ve parçaları, her ikisi de her renkten aynı sayıda boncuk alacak şekilde paylaşmak istiyor. $m$ kesimin yeterli olduğunu gösterin. Önce boncukların içinden geçen kesimlere izin verin: bir $\mathbf{x} \in S^m$ noktası, uzunlukları $x_0^2, \dots, x_m^2$ olan $m + 1$ parça verir (uzunluğu $1$ olan bir kolye için) ve $x_j$'lerin işaretleri parçaların sahiplerini verir.
:::

## Konuşalım

- Arkadaşınız uzun, karmakarışık bir kapalı eğri çiziyor ve bir yere bir madenî para koyuyor. Kâğıdın üzerine yalnız bir düz çubuk yerleştirebilirsiniz. Paranın içeride olup olmadığını nasıl anlarsınız? Çubuk eğriye teğet olursa ya da bir kesişme noktasının üzerinden geçerse ne yaparsınız?
- Kâğıttan bir Möbius şeridini özü boyunca, sonra da bir dairesel halkayı özü boyunca kesin. Kaç parça elde edersiniz? Her iki sonucu da $C \cdot C$ ile açıklayın.
- Bir sandviçte ekmek, peynir ve jambon var. Bükülmüş bir kesime, örneğin ortak bir kenarı olan iki yarı düzleme izin verirseniz, yarıya bölme hakkındaki önermenin hangi kısmı değişir? Kaç kümeyi yarıya bölmeyi beklersiniz? Bir gerekçe verin ve bir ispat için neyin gerekeceğini söyleyin.

*Proje.* Düzlemdeki çokgenler için, kapalı bir eğrinin bölgelerini @fig:mint-winding içindeki gibi, piksel piksel, ışın testiyle boyayan bir program yazın. Köşeleri piksellerin üzerinde olan bir çokgen için, kesin itmenin süresini ve hatalarını kayan noktalı sayılarınkilerle karşılaştırın.
