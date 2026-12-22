---
title: Alıştırmalar
source: content/F6-category-theory/03-equivalences/exercises.md
source_hash: "568e501d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:eqv-exponent-two {level=1}
$A$, her $a \in A$ için $a + a = 0$ olan bir değişmeli grup olsun. $A$'nın iki elemanlı $\mathbb{F}_2$ cismi üzerinde tek bir biçimde vektör uzayı olduğunu gösterin. Sonra $\mathsf{Ab}$ kategorisinin bu gruplar üzerindeki tam alt kategorisinin $\mathsf{Vect}_{\mathbb{F}_2}$ ile izomorf olduğunu gösterin.
:::

::: exercise exr:eqv-two-one {level=1}
$\mathsf{1}$, tek nesnesi ve tek morfizması olan kategori, $\mathsf{2}$ ise $0 < 1$ kısmi sıralı kümesi olsun. Hiçbir $\mathsf{1} \to \mathsf{2}$ funktörünün ve hiçbir $\mathsf{2} \to \mathsf{1}$ funktörünün bir denklik olmadığını gösterin. Yani $\mathsf{1}$ ve $\mathsf{2}$ denk değildir.
:::

::: exercise exr:eqv-preorder-skeleton {level=1}
Tam sayıları bölünebilirlikle sıralayın: $a$, $b$'yi böldüğünde $a \le b$ olsun. Bunun bir ön sıralama olduğunu gösterin ve izomorf nesnelerin sınıflarını bulun. Bir iskelet tanımlayın. İskeletin en büyük elemanı hangi tam sayıdır?
:::

::: exercise exr:eqv-initial {level=1}
$\mathrm{Mat}_K$ ve $\mathsf{FinVect}_K$ kategorilerinin başlangıç ve son nesnelerini bulun. @thm:eqv-mat-vect içindeki $M$ funktörünün, @prop:eqv-preserves önermesinin söylediği gibi, bunları birbirine gönderdiğini kontrol edin.
:::

::: exercise exr:eqv-group-categories {level=1}
$G$ ve $H$ grup olsun. Ancak ve ancak $G \cong H$ ise $\mathsf{B}G \simeq \mathsf{B}H$ olduğunu gösterin.
:::

::: exercise exr:eqv-opposite-equivalence {level=2}
1. Bir $F \colon \mathcal{C} \to \mathcal{D}$ denkliğinin, nesneler ve morfizmalar üzerinde aynı etkiyle bir $\mathcal{C}^{\mathrm{op}} \to \mathcal{D}^{\mathrm{op}}$ denkliği verdiğini gösterin.
2. $(\mathbb{Z}, \le)$ kısmi sıralı kümesinin kendi karşıtıyla izomorf olduğunu gösterin.
3. $(\mathbb{N}, \le)$ kısmi sıralı kümesinin kendi karşıtına denk olmadığını gösterin. (@prop:eqv-preserves önermesini kullanın.)
:::

::: exercise exr:eqv-polynomials {level=2}
$K$ bir cisim olsun ve $n \ge 0$ için $P_n$, $K$ üzerinde derecesi $n$'den küçük polinomların uzayı olsun; $P_0 = \{0\}$.

1. $\mathsf{FinVect}_K$ kategorisinin $P_n$ uzayları üzerindeki tam alt kategorisinin bir iskelet olduğunu gösterin.
2. $1, t, \dots, t^{n-1}$ tabanlarıyla bu iskeletin $\mathrm{Mat}_K$ ile bir denkliğini tanımlayın. Bu, kategorilerin bir izomorfizması mıdır?
3. $P_3 \to P_3$ türevi hangi matrisi verir?
:::

::: exercise exr:eqv-bijections-skeleton {level=2}
$\mathcal{B}$, sonlu kümelerin ve aralarındaki birebir örten fonksiyonların grupoidi olsun. $\mathcal{S}$, nesneleri $0, 1, 2, \dots$ olan, $\mathcal{S}(n, n) = S_n$ olan ($S_n$, $\{1, \dots, n\}$ üzerindeki simetrik grup, $S_0$ ise aşikâr grup) ve farklı nesneler arasında morfizması olmayan kategori olsun. $\mathcal{B} \simeq \mathcal{S}$ olduğunu gösterin. Bunun @ex:eqv-bijections ile ilişkisi nedir?
:::

::: exercise exr:eqv-pointed {level=2}
Noktalı küme, seçilmiş bir $x_0$ elemanı olan bir $X$ kümesidir ve bir $(X, x_0) \to (Y, y_0)$ morfizması, $f(x_0) = y_0$ olan bir $f$ fonksiyonudur. Bir $X \rightharpoonup Y$ kısmi fonksiyonu, $D \subseteq X$ alt kümesinden gelen bir $g \colon D \to Y$ fonksiyonudur. $g \colon X \rightharpoonup Y$ ve $h \colon Y \rightharpoonup Z$ kısmi fonksiyonlarının bileşkesi, $g$, $x$ noktasında tanımlıysa ve $h$, $g(x)$ noktasında tanımlıysa $x$ noktasında tanımlıdır.

1. Kümelerin ve kısmi fonksiyonların bir $\mathsf{Par}$ kategorisi oluşturduğunu gösterin.
2. $(X, x_0) \mapsto X \setminus \{x_0\}$ kuralının noktalı kümelerden $\mathsf{Par}$'a bir funktör verdiğini gösterin; burada $f$, $f(x) \ne y_0$ olan $x$ noktalarına kısıtlanmış $f$'ye gider.
3. Bu funktörün bir denklik olduğunu gösterin. Kategorilerin bir izomorfizması mıdır?
:::

::: exercise exr:eqv-character-compute {level=2}
@prop:eqv-finite-abelian içindeki karakterleri kullanın.

1. $A = \mathbb{Z}/2 \times \mathbb{Z}/4$ grubunun karakterlerini, $(1, 0)$ ve $(0, 1)$ üzerindeki değerleriyle listeleyin. $\widehat{A} \cong A$ olduğunu gösterin.
2. $i \colon \mathbb{Z}/2 \to \mathbb{Z}/4$, $x \mapsto 2x$ olsun. $\widehat{i} \colon \widehat{\mathbb{Z}/4} \to \widehat{\mathbb{Z}/2}$ dönüşümünü hesaplayın. $i$'nin birebir, $\widehat{i}$'nin örten olduğunu gösterin.
:::

::: exercise exr:eqv-skeletons-iso {level=3}
1. İki iskeletsel kategori arasındaki bir denkliğin kategorilerin bir izomorfizması olduğunu gösterin.
2. $\mathcal{S}$, $\mathcal{C}$'nin bir iskeleti, $\mathcal{T}$ de $\mathcal{D}$'nin bir iskeleti olsun. Ancak ve ancak $\mathcal{S} \cong \mathcal{T}$ ise $\mathcal{C} \simeq \mathcal{D}$ olduğunu gösterin.
:::

::: exercise exr:eqv-unique-inverse {level=3}
$F \colon \mathcal{C} \to \mathcal{D}$ bir funktör olsun; $G$ ve $G'$ ikisi de $F$'nin ters denklikleri olsun, $G$ için doğal izomorfizmalar $\eta, \varepsilon$, $G'$ için $\eta', \varepsilon'$ olsun. $\eta$ ve $\varepsilon'$ ile kurulan bir doğal izomorfizma ile $G \cong G'$ olduğunu gösterin. Buradan, @thm:eqv-criterion ispatındaki $G$ funktörlerinin iki farklı seçim için doğal olarak izomorf olduğunu çıkarın.
:::

::: exercise exr:eqv-boolean-atoms {level=3}
1. $B$, $30$'un pozitif bölenlerinin kümesi olsun; $b \wedge c = \gcd(b, c)$, $b \vee c = \operatorname{lcm}(b, c)$, $b' = 30/b$, $0 = 1$ ve $1 = 30$ olsun. $B$'nin bir Boole cebiri olduğunu gösterin. Atomlarını ve $B \cong \mathcal{P}(X)$ olacak bir $X$ kümesini bulun.
2. Sonlu bir Boole cebirinin, bir $n \ge 0$ için $2^n$ elemanı olduğunu gösterin. Buradan, $12$'nin bölenlerinin $\gcd$ ve $\operatorname{lcm}$ ile hiçbir tümleyen için bir Boole cebiri oluşturmadığını çıkarın.
3. $6$'nın bölenlerinden $30$'un bölenlerine giden ve $2$'yi $2$'ye, $3$'ü $15$'e gönderen homomorfizma, @thm:eqv-boolean altında sonlu kümelerin hangi dönüşümüne karşılık gelir?
:::

::: exercise exr:eqv-groupoid-connected {level=3}
$\mathcal{G}$ bir grupoit olsun. İzomorf nesnelerin her $c$ sınıfı için sınıfın içinden bir $X_c$ nesnesi seçin ve $G_c$, $X_c$'nin otomorfizmalarının grubu olsun.

1. $\mathcal{G}$'nin, her $c$ sınıfı için tek bir nesnesi olan, $c$'den $c$'ye morfizmaları $G_c$'nin elemanları olan ve farklı nesneler arasında morfizması olmayan kategoriye denk olduğunu gösterin.
2. Buradan, iki grupoidin ancak ve ancak sınıfları arasında izomorf grupları eşleştiren birebir örten bir fonksiyon varsa denk olduğunu çıkarın.
:::

::: exercise exr:eqv-stone {level=4 source=stone1936}
Stone, Boole cebirlerinin her elemanı $x^2 = x$ sağlayan halkalarla aynı şey olduğunu gösterdi [@stone1936]. $1$ içeren böyle bir halkaya Boole halkası deyin.

1. Bir Boole halkasında $x + x = 0$ ve $xy = yx$ olduğunu gösterin. ($(x + x)^2$ ve $(x + y)^2$ ifadelerini açın.)
2. Bir Boole halkasında $x \wedge y = xy$, $x \vee y = x + y + xy$ ve $x' = 1 + x$ olsun. Bunun bir Boole cebiri olduğunu gösterin.
3. Bir Boole cebirinde $x + y = (x \wedge y') \vee (x' \wedge y)$ ve $xy = x \wedge y$ olsun. Bunun bir Boole halkası olduğunu gösterin.
4. İki geçişin birbirinin tersi olduğunu ve bir dönüşümün ancak ve ancak $1$'i koruyan bir halka homomorfizması ise Boole cebirlerinin bir homomorfizması olduğunu gösterin. Buradan, Boole cebirleri kategorisinin Boole halkaları kategorisine izomorf olduğunu çıkarın. $\mathcal{P}(X)$ içinde $x + y$ nedir?
:::

::: exercise exr:eqv-morita {level=4 source=andersonfuller1992}
$R$ bir halka, $n \ge 1$ ve $S = M_n(R)$, $R$ üzerinde $n \times n$ matrislerin halkası olsun. $e_{ij}$, $(i, j)$ konumunda $1$, başka yerde $0$ olan matris olsun [@andersonfuller1992].

1. $R$ üzerinde bir $M$ modülü için, $M^n$ sütunlarının bir matrisle bir sütunun çarpımıyla $S$ üzerinde bir modül oluşturduğunu gösterin. $M \mapsto M^n$ kuralının bir $\mathsf{Mod}_R \to \mathsf{Mod}_S$ funktörü olduğunu gösterin.
2. $S$ üzerinde bir $N$ modülü için, $e_{11} N$ kümesinin, $r$ elemanı $r e_{11}$ matrisi olarak etki edecek biçimde $R$ üzerinde bir modül olduğunu gösterin. $N \mapsto e_{11} N$ kuralının bir $\mathsf{Mod}_S \to \mathsf{Mod}_R$ funktörü olduğunu gösterin.
3. $e_{11}(M^n) \cong M$ olduğunu ve $u \mapsto (e_{11} u, e_{12} u, \dots, e_{1n} u)$ ile $N \cong (e_{11} N)^n$ olduğunu gösterin; bu izomorfizmaların doğal olduğunu da gösterin. Buradan $\mathsf{Mod}_R \simeq \mathsf{Mod}_S$ olduğunu çıkarın.
4. $R = K$ bir cisim ve $n = 2$ olsun. Modül kategorileri denk olduğu hâlde $K$ ve $M_2(K)$ halkalarının izomorf olmadığını gösterin.
:::

::: exercise exr:eqv-finset-count {level=2 compute=true}
`equiv` paketinin `FinSets(k)` fonksiyonu, $\mathsf{FinSet}$ kategorisinin $n \le k$ için $\{0, \dots, n - 1\}$ kümeleri üzerindeki tam alt kategorisini kurar.

1. `FinSets(4)` kategorisinin $499$ morfizması olduğunu elle gösterin.
2. Bunların kaçı izomorfizmadır?
3. `FinSets(4)` üzerinde `Classes` ve `Skeleton` çalıştırın. $5$ sınıf olduğunu ve iskeletin $499$ morfizması olduğunu kontrol edin. Neden?
:::

::: exercise exr:eqv-lean-faithful {level=2 lean=true}
Mathlib'de `F : C ⥤ D` funktörü, bir `F.Faithful` örneği varsa sadıktır ve o zaman `F.map_injective`, `F.map`'in her hom-kümesinde birebir olduğunu söyler. `F` ile `G`'nin bileşkesi `F ⋙ G` ile yazılır. İki sadık funktörün bileşkesinin sadık olduğunu ispatlayın:

```lean
import Mathlib.CategoryTheory.Equivalence
open CategoryTheory

example {C D E : Type*} [Category C] [Category D] [Category E] (F : C ⥤ D) (G : D ⥤ E)
    [F.Faithful] [G.Faithful] : (F ⋙ G).Faithful where
  map_injective := sorry
```

Mathlib bunu `Functor.Faithful.comp` olarak içerir. `C ≌ D` ile yazılan `Equivalence` yapısı, funktörleri ve `unitIso` ile `counitIso` doğal izomorfizmalarını tutar.
:::

::: lean exr:eqv-lean-faithful
:::

## Konuşalım

- Doğrusal cebir bilen bir arkadaşınıza “bir matris, bir doğrusal dönüşümle aynı şeydir” cümlesinin neden hem doğru hem yanlış olduğunu açıklayın. Bunun hangi yarısı @prop:eqv-mat-not-iso, hangi yarısı @thm:eqv-mat-vect ile ilgilidir?
- Denkliğin tanımı $G \circ F = 1$ değil, $G \circ F \cong 1$ ister. Funktörlerin eşitliklerinin neden gereğinden güçlü olduğunu, $\mathsf{FinSet}$ ve iskeletini örnek alarak tartışın.
- Bir iskeletin her türden tek bir nesnesi vardır ve izomorfizma farkıyla tektir. Matematikçiler yine de neden $\mathsf{FinVect}_K$'yi $\mathrm{Mat}_K$'ye, $\mathsf{FinSet}$'i de iskeletine tercih eder?
- “Bir uzay, üzerindeki fonksiyonlarla bilinir” savını tartışın. @sec:eqv-duality içindeki dualitelerden hangileri bunu destekler?
- Küçük bir proje: `equiv` paketiyle, en çok dört elemanlı sonlu kümelerin ve aralarındaki birebir örten fonksiyonların grupoidini kurun. İskeletini hesaplayın ve otomorfizma gruplarını @exr:eqv-groupoid-connected ile karşılaştırın.
