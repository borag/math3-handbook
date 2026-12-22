---
title: Alıştırmalar
source: content/F6-category-theory/01-categories/exercises.md
source_hash: "cb038bf6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:cat-divisors-of-6 {level=1}
$P = \{1, 2, 3, 6\}$ kümesi bölünebilirlik ile sıralanmış olsun. $P$'nin kategorisinin morfizmalarını listeleyin ve birim olmayan çiftler için bileşke tablosunu yazın. Çiziminde hangi kare değişmelidir ve neden değişmeli olmak zorundadır?
:::

::: exercise exr:cat-n-plus-isos {level=1}
$\mathsf{B}(\mathbb{N}, +)$, $\mathsf{B}(\mathbb{Z}, +)$ ve $\mathsf{B}(\mathbb{Z}, \cdot)$ kategorilerinin izomorfizmalarını bulun. Bu üç kategoriden hangileri grupoittir?
:::

::: exercise exr:cat-two-objects {level=1}
$a$ ve $b$ olmak üzere iki nesnesi olan ve $a$'dan $b$'ye ya da $b$'den $a$'ya hiç morfizması olmayan bütün kategorileri betimleyin. Bunlardan hangileri grupoittir? Hangilerinin tam olarak iki morfizması vardır?
:::

::: exercise exr:cat-opposite-poset {level=1}
$(P, \le)$ kısmi sıralı bir küme olsun. $P$'nin kategorisinin karşıt kategorisinin, $P$ üzerindeki ters sıralama $\ge$ için kategori olduğunu gösterin. $\mathsf{2}$'nin karşıt kategorisi nedir?
:::

::: exercise exr:cat-one-sided-identity {level=1}
$X$ bir kategorinin nesnesi olsun ve $e \colon X \to X$, hedefi $X$ olan her $f$ morfizması için $e \circ f = f$ eşitliğini sağlasın. $e = 1_X$ olduğunu gösterin. $e$ için iki birim kuralından yalnızca birine ihtiyacınız var.
:::

::: exercise exr:cat-left-right-inverse {level=1}
$f \colon X \to Y$ olsun ve $g, h \colon Y \to X$ morfizmaları $g \circ f = 1_X$ ve $f \circ h = 1_Y$ eşitliklerini sağlasın. $g = h$ olduğunu gösterin ve $f$'nin bir izomorfizma olduğunu çıkarın.
:::

::: exercise exr:cat-mono-ring {level=2}
Bir halka homomorfizmasının ancak ve ancak birebir ise $\mathsf{Ring}$ içinde bir monomorfizma olduğunu gösterin. $\mathbb{Z}[t]$ halkasının rolünü ayrıntılı yazın ve ispatın $\mathbb{Z}[t]$'nin hangi özelliğini kullandığını söyleyin.
:::

::: exercise exr:cat-epi-set {level=2}
Bir fonksiyonun ancak ve ancak örten ise $\mathsf{Set}$ içinde bir epimorfizma olduğunu gösterin. Sonra aynı şeyin $\mathsf{FinSet}$ içinde de geçerli olduğunu gösterin ve ispatın orada neden hâlâ işlediğini söyleyin.
:::

::: exercise exr:cat-gaussian {level=2}
Örten bir halka homomorfizmasının $\mathsf{Ring}$ içinde epimorfizma olduğunu gösterin. Sonra $\mathbb{Z} \to \mathbb{Z}[i]$ içerme dönüşümünün $\mathsf{Ring}$ içinde epimorfizma olmadığını gösterin ve @thm:cat-epi-ring ile karşılaştırın.
:::

::: exercise exr:cat-split-ab {level=2}
1. $\mathsf{Vect}_K$ içindeki her epimorfizmanın parçalandığını gösterin.
2. $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümünün $\mathsf{Ab}$ içinde parçalanmayan bir monomorfizma olduğunu gösterin.
3. $\mathsf{Ab}$ içinde parçalanmayan bir epimorfizma bulun.
:::

::: exercise exr:cat-fields-initial {level=2}
Bir kategorinin $I$ nesnesine, $I$'dan her nesneye tek bir morfizma varsa *başlangıç nesnesi* denir. $\mathbb{Z}$'nin $\mathsf{Ring}$ içinde başlangıç nesnesi olduğunu gösterin. Sonra cisimlerin ve halka homomorfizmalarının kategorisinin başlangıç nesnesi olmadığını gösterin. (İpucu: cisimler arasındaki bir homomorfizma karakteristiği korur.) Karakteristiği $p$ olan cisimlerin kategorisinin bir başlangıç nesnesini bulun.
:::

::: exercise exr:cat-monoids-three {level=2 compute=true}
Üç elemanlı bütün monoidleri izomorfizma farkıyla elle bulun; yani tek bir nesnesi ve üç morfizması olan kategorileri. $1$, $a$ ve $b$ elemanlarını kullanın ve durumları tersinir elemanların alt grubuna göre ayırın. Listenizi `fincat.Monoids(3)` ile bulunan $7$ monoid ile karşılaştırın. Sonra `fincat.Monoids(4)` çalıştırın ve mertebesi $4$ olan monoidleri sayın.
:::

::: exercise exr:cat-lean-iso-mono {level=2 lean=true}
Mathlib'de `g : Z ⟶ X` ile `f : X ⟶ Y` morfizmalarının bileşkesi `g ≫ f` diye yazılır: önce `g`, sonra `f`. Bir izomorfizmanın sadeleştirilebildiğini ispatlayın:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  sorry
```

Bu önerme, kitabın $g \circ f$ gösteriminde @def:cat-mono-epi içindeki iki sadeleştirme kuralından hangisini verir?
:::

::: lean exr:cat-lean-iso-mono
:::

::: exercise exr:cat-mono-divisible {level=3}
1. @thm:cat-mono-concrete ispatını $\mathsf{Grp}$ ve $\mathsf{Top}$ için tam olarak yazın.
2. Bir $D$ değişmeli grubuna, her $d \in D$ ve her $n \ge 1$ tam sayısı için $nx = d$ olacak şekilde bir $x \in D$ varsa *bölünebilir* denir. $\mathbb{Q}$ ve $\mathbb{Q}/\mathbb{Z}$'nin bölünebilir olduğunu ve bölünebilir bir grubun bir homomorfizma altındaki görüntüsünün bölünebilir olduğunu gösterin.
3. $\mathsf{Ab}$'nin bölünebilir gruplardan oluşan tam alt kategorisinde, $\mathbb{Q} \to \mathbb{Q}/\mathbb{Z}$ bölüm dönüşümünün bir monomorfizma olduğunu gösterin. Demek ki bir monomorfizmanın birebir olması gerekmez ve madde 1 bu kategoride geçersizdir.
:::

::: exercise exr:cat-epi-dense {level=3}
@prop:cat-epi-hausdorff önermesinin karşıtını ispatlayın: $\mathsf{Haus}$ içindeki bir $e \colon X \to Y$ epimorfizmasının görüntüsü yoğundur. (İpucu: $C$, $e(X)$'in kapanışı olsun. $Y$'nin iki kopyasını $C$ boyunca yapıştırın, sonuç olan $Z$'nin Hausdorff olduğunu gösterin ve $Y \to Z$ olan iki içerme dönüşümünü karşılaştırın.)
:::

::: exercise exr:cat-localization {level=3}
$R$ bir tamlık bölgesi ve $S$, $0 \notin S$ olan bir çarpımsal küme olsun (A4, @def:idom-ring-of-fractions). $R \to S^{-1}R$, $a \mapsto a/1$ dönüşümünün $\mathsf{CRing}$ içinde hem monomorfizma hem epimorfizma olduğunu gösterin. Bu dönüşüm ne zaman izomorfizmadır?
:::

::: exercise exr:cat-slice-iso {level=3}
$X$ bir küme olsun.

1. $\mathsf{Set}/X$ içinde $p \colon A \to X$'ten $q \colon B \to X$'e giden bir $f$ morfizmasının ancak ve ancak $f$ birebir örten ise $\mathsf{Set}/X$ içinde bir izomorfizma olduğunu gösterin.
2. $p$ ve $q$'nun ancak ve ancak her $x \in X$ için $p^{-1}(x)$ ve $q^{-1}(x)$ liflerinin kardinalitesi aynı ise $\mathsf{Set}/X$ içinde izomorf nesneler olduğunu çıkarın.
3. $\mathsf{Set}/\{0, 1\}$'in, nesneleri en çok $3$ elemanlı kümelerden gelen dönüşümler olan tam alt kategorisinde kaç izomorf nesne sınıfı vardır?
:::

::: exercise exr:cat-linderholm {level=4 source=linderholm1970}
Bu alıştırma @thm:cat-epi-grp teoremini adım adım işler.

1. $H = S_3$ ve $K = A_3$ olsun. İspattaki $X$ kümesinin elemanlarını listeleyin ve $h = (1\,2)$ için $g_1(h)$ ile $g_2(h)$'yi $X$'in permütasyonları olarak yazın. $g_1$ ile $g_2$'nin $A_3$ üzerinde aynı olduğunu kontrol edin.
2. $\mathsf{Ab}$ içinde bir epimorfizmanın örten olduğunu daha kısa bir ispatla gösterin: $H \to H/K$ bölüm dönüşümünü sıfır dönüşümüyle karşılaştırın. Bu ispat $\mathsf{Grp}$ içinde neden işlemez?
3. @thm:cat-epi-grp ispatının sonlu grupların tam alt kategorisinde de işlediğini gösterin.
:::

::: exercise exr:cat-freyd-outline {level=4 source=freyd1970}
$\mathsf{hTop}_*$, nesneleri noktalı uzaylar ve morfizmaları noktalı dönüşümlerin homotopi altındaki sınıfları olan kategori olsun (G1, @def:fsp-homotopy). Her nesneyi bir kümeye ve her morfizmayı bir fonksiyona gönderen bir yol varsa kategoriye *somut* denir. Bu eşleme bileşkeyi ve birimleri korumalı, aynı uçlara sahip farklı morfizmaları da farklı fonksiyonlara göndermelidir. Bölüm 2 bunu kesinleştirir. Freyd, $\mathsf{hTop}_*$ kategorisinin somut olmadığını ispatladı [@freyd1970].

1. $\mathsf{Set}$, $\mathsf{Grp}$ ve @ex:cat-concrete içindeki her kategorinin neden somut olduğunu açıklayın.
2. Her $X$ nesnesini hedefi $X$ olan bütün morfizmaların kümesine göndererek her küçük kategorinin somut olduğunu gösterin.
3. Freyd'in makalesini ana hatlarıyla okuyun. Somut bir kategorinin sahip olduğu ve $\mathsf{hTop}_*$ kategorisinin sahip olmadığı morfizma özelliğini belirtin.
:::

## Konuşalım

- $\mathsf{B}(\mathbb{Z}/3)$ kategorisinde grubun elemanları oklar oldu ve nesne hiçbir bilgi taşımıyor. Bir arkadaşınızla $\mathsf{B}(\mathbb{Z}/3)$ ile $\mathbb{Z}/3$ grubunun aynı şey olup olmadığını ve neyin bir cevap sayılacağını tartışın.
- $\mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü halkaların bir epimorfizmasıdır. “Epimorfizma” bunun için kötü bir ad mı, yoksa örnek halkalar hakkında doğru bir şey mi söylüyor? Tartışmada $f(m/n) = f(m) f(n)^{-1}$ formülünü kullanın.
- Dualite bir teoremin bedeline iki teorem ispatlar. A3 ya da G1'de doğru bir duali olan bir teorem ve duali yanlış olan bir teorem bulun, farkı açıklayın.
- $12$'nin bölenlerinin kategorisini, bölünebilirliği bilen ama kategorileri bilmeyen birine öğretin. Hasse diyagramını çizmesine izin verin, sonra @fig:cat-divisors içindeki resmi göstermeden önce birim ve bileşkeler dahil bütün okları saymasını isteyin.
- Küçük proje: `fincat` paketiyle her $n \le 200$ için $n$'nin bölenlerinin kategorisini kurun ve morfizma sayısını $\sum_{e \mid n} d(e)$ ile karşılaştırın; burada $d(e)$, $e$'nin bölen sayısıdır. Sonra bu sayı için $n$'nin asal çarpanlara ayırmasındaki üslere bağlı bir formül bulun.
