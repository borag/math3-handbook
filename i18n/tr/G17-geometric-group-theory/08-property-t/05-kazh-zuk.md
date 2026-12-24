---
title: Sonlu bir çizgeyle bir ölçüt
source: content/G17-geometric-group-theory/08-property-t/05-kazh-zuk.md
source_hash: "e1f89683"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda sonlu bir hesap, sonsuz bir grup için (T) özelliğini ispatlar: köşeleri üreteçler olan bir çizgenin özdeğerleri.

## Link çizgesi

$G$ bir grup ve $S$, $1 \notin S$ olan sonlu simetrik bir üreteç kümesi olsun. *Link çizgesi* $L(S)$'nin köşe kümesi $S$'dir ve $s^{-1}t \in S$ ise bir ayrıt $s$ ile $t$'yi birleştirir. $S$ simetrik olduğundan bu, $s$ ile $t$'nin sırasına bağlı değildir. Bir ayrıt, $1$, $s$, $t$'nin Cayley çizgesinde bir üçgenin köşeleri olduğu anlamına gelir. $n(s)$, $s$'deki ayrıtların sayısı olsun. Ortalama alma operatörü şudur:
$$ (Af)(s) = \frac{1}{n(s)} \sum_{t \,\text{komşu}\, s} f(t) \qquad (f \colon S \to \mathbb{C}) . $$
Ağırlıklı iç çarpım $\langle f, h \rangle_n = \sum_s n(s) f(s)\overline{h(s)}$ ile şunu elde ederiz:
$$ \langle (1 - A)f, f \rangle_n = \sum_s n(s)|f(s)|^2 - \sum_{(s,t)} f(t)\overline{f(s)} = \sum_{\{s, t\}} |f(s) - f(t)|^2 , $$ {#eq:kazh-link-energy}
burada $(s, t)$ sıralı komşu ikililerini, $\{s, t\}$ ise ayrıtları dolaşır. Demek ki $1 - A$ bu iç çarpıma göre öz-eşleniktir ve özdeğerleri $\geq 0$ olur. $L(S)$ bağlantılıysa $0$ özdeğeri yalnızca sabit fonksiyonlara aittir. Bu durumda $\lambda_1$ en küçük pozitif özdeğer olsun.

::: theorem thm:kazh-zuk (Spektral bir ölçüt)
$S$, $G$'yi üreten ve $1 \notin S$ olan sonlu simetrik bir küme olsun. $L(S)$'nin en az bir ayrıtı olduğunu, bağlantılı olduğunu ve $\lambda_1 > \frac12$ olduğunu varsayalım. O zaman $G$ (T) özelliğini taşır ve $(S, \varepsilon)$ şu sayı için bir Kazhdan çiftidir:
$$ \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} . $$ {#eq:kazh-zuk-constant}
:::

Buna **Żuk ölçütü** (Żuk's criterion) denir. Ölçüt, daha büyük olmayan $\frac{2}{\sqrt3}(2 - \frac{1}{\lambda_1})$ sayısıyla [@zuk2003] içinde yer alır. @eq:kazh-zuk-constant ile verilen biçim [@bekka2008, Teorem 5.6.1] içindedir. İspat, Kısım 8.8'de yeniden kullanacağımız bir lemma gerektirir.

::: lemma lem:kazh-gap (Bir eşitsizlikten bir boşluğa)
$T$, $\mathcal{H}$ üzerinde, bütün $v$'ler için $\langle Tv, v \rangle \geq 0$ olan sınırlı bir öz-eşlenik operatör ve $c > 0$ olsun. Bütün $v$'ler için $\|Tv\|^2 \geq c\,\langle Tv, v \rangle$ ise şu eşitsizlik geçerlidir:
$$ \langle Tv, v \rangle \geq c\,\|v\|^2 \qquad \text{bütün şu vektörler için: } v \perp \ker T . $$
:::

::: proof
$R$, $T$'nin pozitif karekökü olsun (@prop:gelf-square-root). O zaman $\|Rv\|^2 = \langle Tv, v \rangle$ olur, dolayısıyla $\ker R = \ker T$. Bir $v = Ru$ vektörü için şunu elde ederiz:
$$ \langle Tv, v \rangle = \langle TRu, Ru \rangle = \langle Tu, R^2u \rangle = \|Tu\|^2 \geq c\,\langle Tu, u \rangle = c\,\|Ru\|^2 = c\,\|v\|^2 . $$
$Ru$ vektörleri $\ker R$'nin tümleyeninde yoğundur (@prop:sptr-kernel-range) ve her iki taraf $v$'ye göre süreklidir.
:::

::: proof
(@thm:kazh-zuk için) $\pi$, $G$'nin $\mathcal{H}$ üzerinde üniter bir temsili olsun. $N = \sum_s n(s)$ olsun.

*Adım 1: değerleri $\mathcal{H}$ içinde olan fonksiyonlar.* $f \colon S \to \mathcal{H}$ için $m = \frac1N \sum_s n(s)f(s)$ ağırlıklı ortalama olsun. O zaman şu geçerlidir:
$$ \sum_{\{s,t\}} \|f(s) - f(t)\|^2 \geq \lambda_1 \sum_s n(s)\|f(s) - m\|^2 = \lambda_1 \Big( \sum_s n(s)\|f(s)\|^2 - N\|m\|^2 \Big) . $$ {#eq:kazh-poincare}
$\mathbb{C}$'ye giden fonksiyonlar için bu, @eq:kazh-link-energy gereğince geçerlidir, çünkü $f - m$ sabitlere ortogonaldir ve orada $1 - A \geq \lambda_1$ olur. Genel durumda $f$'nin değerlerinin sonlu boyutlu germesinin bir ortonormal tabanını alın ve koordinatlar için eşitsizlikleri toplayın.

*Adım 2: bir vektörün yörüngesi.* $v \in \mathcal{H}$ ve $f(s) = \pi(s)v$ olsun. $M = \frac1N \sum_s n(s)\pi(s)$ operatörü için ortalama $m = Mv$ olur. $u \in S$ için $s^{-1}t = u$ olan sıralı $(s, t)$ komşu ikililerini sayarız. Bunlar, $su \in S$ olan $s \in S$ elemanlarına karşılık gelir. $r = s^{-1}$ koyalım. Bunlar $u^{-1}r \in S$ olan $r \in S$ elemanları, yani $u$'nun komşularıdır. Demek ki $n(u)$ tane ikili vardır. $r \mapsto u^{-1}r$ dönüşümü $u$'nun komşularını $u^{-1}$'in komşularına gönderir, dolayısıyla $n(u^{-1}) = n(u)$ olur ve $M$ öz-eşleniktir. Böyle her ikili için $\|\pi(s)v - \pi(t)v\| = \|v - \pi(u)v\|$ olur. Bir ayrıtın iki sıralı ikilisi vardır, dolayısıyla şunu buluruz:
$$ \sum_{\{s,t\}} \|\pi(s)v - \pi(t)v\|^2 = \frac12 \sum_{u \in S} n(u)\|v - \pi(u)v\|^2 = N\big( \|v\|^2 - \langle Mv, v \rangle \big) . $$ {#eq:kazh-zuk-count}
$T = 1 - M$ operatörü öz-eşleniktir ve @eq:kazh-zuk-count gereğince $\langle Tv, v \rangle \geq 0$ olur. Şimdi $\|v\|^2 - \|Mv\|^2 = 2\langle Tv, v \rangle - \|Tv\|^2$ eşitliği vardır. Bütün bunları @eq:kazh-poincare içinde yerine koyar ve $N$'ye böleriz:
$$ \langle Tv, v \rangle \geq \lambda_1 \big( 2\langle Tv, v \rangle - \|Tv\|^2 \big) , \qquad \text{yani} \qquad \|Tv\|^2 \geq c\,\langle Tv, v \rangle \quad \text{burada } c = 2 - \frac{1}{\lambda_1} . $$

*Adım 3: çift.* Burada $c > 0$ olur, çünkü $\lambda_1 > \frac12$. @eq:kazh-zuk-count gereğince şu geçerlidir:
$$ \langle Tv, v \rangle = \frac{1}{2N} \sum_{s \in S} n(s)\|\pi(s)v - v\|^2 \leq \frac12 \max_{s \in S} \|\pi(s)v - v\|^2 . $$
Bütün $n(s)$ sayıları pozitiftir ve $S$, $G$'yi üretir, dolayısıyla $\ker T$ sabit vektörlerin uzayıdır. Bu uzay $0$ ise @lem:kazh-gap gereğince bütün $v$'ler için $\langle Tv, v \rangle \geq c\|v\|^2$ olur. Buna göre bir $s \in S$, $v$'yi en az $\sqrt{2c}\,\|v\|$ kadar hareket ettirir.
:::

::: example ex:kazh-zuk-first (Sabitin iki testi)
*Sonlu bir grup.* $G$'nin $m \geq 3$ elemanı olsun ve $S = G \setminus \{ 1 \}$ olsun. O zaman $L(S)$, $m - 1$ köşeli tam çizgedir ve $\lambda_1 = \frac{m - 1}{m - 2}$ olur. $\varepsilon^2 = 2\big( 2 - \frac{m-2}{m-1} \big) = \frac{2m}{m - 1}$ elde ederiz. Bu, @prop:kazh-finite içindeki olabilecek en iyi sayıdır. Demek ki $\lambda_1$ cinsinden daha iyi hiçbir formül bütün çizgeler için geçerli değildir.

*Tam sayılar.* $G = \mathbb{Z}$ ve $S = \{ -2, -1, 1, 2 \}$ olsun. Link çizgesi $-2, -1, 1, 2$ yoludur ve onun $\lambda_1$ değeri kesin olarak $\frac12$'dir. Grup (T) özelliğini taşımaz. Demek ki $\lambda_1 > \frac12$ koşulunun yerine $\lambda_1 \geq \frac12$ konamaz [@bekka2008, Açıklama 5.6.2].
:::

## Uzunluğu üç olan bağıntılar

Bir sunumdan, üreteçlerin hangi çarpımlarının üreteç olduğunu ya da iki üretecin grupta eşit olup olmadığını hemen göremeyiz. Bu yüzden şimdi bağıntılardan, biçimsel harflerle bir çizge tanımlıyoruz.

$X$ sonlu bir küme, $R$ de $X \sqcup X^{-1}$ harfleriyle yazılmış, uzunluğu $3$ olan $xyz$ kelimelerinin sonlu bir listesi olsun. Bunların devirli olarak indirgenmiş olduğunu varsayıyoruz: $x, y, z, x$ devirli sırasında art arda gelen hiçbir iki harf birbirinin tersi değildir. $L(X, R)$, $2|X|$ köşesi $X \sqcup X^{-1}$ olan ve listedeki her $xyz$ kelimesinin şu üç ayrıtı verdiği çizge olsun:
$$ \{ x^{-1}, y \} , \qquad \{ y^{-1}, z \} , \qquad \{ z^{-1}, x \} . $$
İki köşe arasında birkaç ayrıt olabilir ve komşular üzerinden toplamlar her ayrıtı sayar.

::: corollary cor:kazh-triangular (Bağıntılarının uzunluğu üç olan sunumlar)
$X$ ve $R$ yukarıdaki gibi olmak üzere $G = \langle X \mid R \rangle$ olsun. $L(X, R)$ bağlantılıysa ve onun $\lambda_1$ değeri $\frac12$'den büyükse, @eq:kazh-zuk-constant ile verilen $\varepsilon$ sayısı için $(X, \varepsilon)$, $G$'nin bir Kazhdan çiftidir.
:::

::: proof
$n(a)$, $a$ köşesindeki ayrıtların sayısı olsun. Bir bağıntının herhangi bir yerindeki bir $a$ harfi, $a$'da kendinden önceki harfin tersine giden bir ayrıt ve $a^{-1}$'de kendinden sonraki harfe giden bir ayrıt verir. Demek ki $n(a)$ ve $n(a^{-1})$ sayılarının her ikisi de listede $a$ ve $a^{-1}$ harflerinin bulunduğu yerleri sayar. $\pi$, $G$'nin üniter bir temsili olsun. $N = \sum_a n(a)$ olmak üzere $f(a) = \pi(a)v$ ve $M = \frac1N \sum_a n(a)\pi(a)$ koyalım. $xyz$ bağıntısının $x^{-1}$ ile $y$ arasındaki ayrıtı şunu verir:
$$ \|\pi(x^{-1})v - \pi(y)v\| = \|v - \pi(xy)v\| = \|v - \pi(z^{-1})v\| = \|\pi(z)v - v\| . $$
Aynı şekilde öbür iki ayrıt $x$ ve $y$ harflerini verir. Demek ki bütün ayrıtlar üzerinden toplam, harflerin bütün yerleri üzerinden $\|\pi(a)v - v\|^2$ toplamıdır ve bu, $a$ elemanı $X \sqcup X^{-1}$ içinde olmak üzere $\frac12\sum_a n(a)\|\pi(a)v - v\|^2$ olur. Bu, @eq:kazh-zuk-count eşitliğidir. @thm:kazh-zuk ispatının öbür adımları değişmez.
:::

## Yedi üreteçli bir grup

::: example ex:kazh-seven (Yedi noktalı düzlem)
$G$'nin üreteçleri $x_0, \dots, x_6$ ve yedi bağıntısı, indisler mod $7$ alınmak üzere, $x_ix_{i+1}x_{i+3} = 1$ olsun. $i$ numaralı bağıntı şu ayrıtları verir:
$$ \{ x_i^{-1}, x_{i+1} \} , \qquad \{ x_{i+1}^{-1}, x_{i+3} \} , \qquad \{ x_{i+3}^{-1}, x_i \} . $$
Demek ki $x_j^{-1}$; $x_{j+1}$, $x_{j+2}$ ve $x_{j+4}$ ile, her biriyle birer kez birleşir (@fig:kazh-heawood). $x_0, \dots, x_6$ elemanlarına nokta deyin ve $x_j^{-1}$'in üç komşusuna bir doğru deyin. $1, 2, 4$ sayılarından ikisinin farkları mod $7$ olarak $1, \dots, 6$'dır ve her biri bir kez ortaya çıkar. Demek ki herhangi iki doğrunun tek bir ortak noktası vardır ve herhangi iki nokta tek bir doğru üzerindedir: bu, yedi noktalı projektif düzlemdir.

$B$, bir doğru üzerindeki bir nokta için elemanı $1$, başka yerlerde $0$ olan $7 \times 7$ matris olsun. O zaman $BB^{\mathsf T}$'nin elemanları köşegen üzerinde $3$, başka yerlerde $1$'dir. Özdeğerleri bir kez $9$ ve altı kez $2$'dir. Şimdi $A$, köşegenin yanında $B$ ve $B^{\mathsf T}$ blokları olan matrisin $\frac13$'üdür. Özdeğerleri, $\frac19BB^{\mathsf T}$'nin özdeğerlerinin her iki işaretle alınan karekökleridir: $\pm 1$ ve $\pm\frac{\sqrt2}{3}$. Çizge bağlantılıdır ve şunu buluruz:
$$ \lambda_1 = 1 - \frac{\sqrt2}{3} = 0.5286 > \frac12 , \qquad \varepsilon = \sqrt{2\Big( 2 - \frac{1}{\lambda_1} \Big)} = 0.4652 . $$
Demek ki $G$ (T) özelliğini taşır. Bölüm 9'daki @ex:catz-seven gereğince sonsuzdur. Bu, bu özelliği taşıyan ilk sonsuz grubumuzdur.

@cor:kazh-abelian, değişmelileştirmenin sonlu olduğunu söyler. $\mathbb{Z}^7$ içinde bağıntılar, determinantı $24$ olan dolaşımlı bir matrisin satırlarıdır ve $G/[G, G] \cong (\mathbb{Z}/2)^3 \times \mathbb{Z}/3$ olur.
:::

::: figure fig:kazh-heawood {fig=g17-kazh-heawood width=0.8}
Yedi üretecin link çizgesi: yedi nokta $x_j$ (dolu), yedi doğru $x_j^{-1}$ (çemberler), her köşede üç ayrıt. Üç kalın ayrıt $x_0x_1x_3 = 1$ bağıntısından gelir.
:::

Aradaki fark küçüktür, $0.5$'e karşı $0.5286$, ama yeterlidir. Hatta $0.4652$ sayısı, yedi üreteç için olabilecek en büyük $\varepsilon$ değeridir [@bekka2008, Örnek 5.7.10]. Żuk'un makalesindeki formül $0.1249$ verir. Her doğrusunda $q + 1$ nokta bulunan her sonlu projektif düzlem için, noktaların ve doğruların çizgesinde $\lambda_1 = 1 - \frac{\sqrt q}{q + 1} > \frac12$ olur (@exr:kazh-plane).

::: algorithm alg:kazh-link (Link çizgesi ve sabit)
Girdi: üreteçlerin sayısı $k$ ve $\pm1, \dots, \pm k$ harfleriyle yazılmış $xyz$ bağıntılarının bir listesi. Çıktı: $\lambda_1$ ve $\lambda_1 > \frac12$ ise $\varepsilon$.

1. Her bağıntı için $2k \times 2k$ boyutlu bir $W$ matrisinin $(-x, y)$, $(-y, z)$, $(-z, x)$ yerlerindeki ve devrik yerlerdeki elemanlarına $1$ ekleyin.
2. $n(a)$, $W$'nin $a$ satırının toplamı olsun. Çizge bağlantılı değilse durun.
3. Elemanları $W_{ab}/\sqrt{n(a)n(b)}$ olan simetrik matrisin özdeğerleri $A$'nınkilerle aynıdır. Bunları Jacobi dönmeleriyle hesaplayın. $\mu$ bunların ikinci en büyüğü olsun.
4. $\lambda_1 = 1 - \mu$ değerini ve $\lambda_1 > \frac12$ ise $\varepsilon = \sqrt{2(2 - 1/\lambda_1)}$ değerini döndürün.
:::

Program, yedi üreteç için $1 - \frac{\sqrt2}{3}$ değerini $10^{-10}$ hatayla bulur. Adım 1 şöyledir.

```go file=examples/G17/property_t/link.go region=link
// LinkGraph returns the matrix W of the link graph: W[a][b] is the number of
// the edges between a and b.
func LinkGraph(k int, relations []Relation) [][]float64 {
    w := newMatrix(2 * k)
    for _, r := range relations {
        for i := range r {
            a := vertex(-r[i], k)
            b := vertex(r[(i+1)%3], k)
            w[a][b]++
            w[b][a]++
        }
    }
    return w
}
```

Ölçüt $SL(3, \mathbb{Z})$'ye uygulanamaz: ölçütün işe yaradığı bir grup, daha geniş bir uzay sınıfı üzerindeki her etkide de bir noktayı sabit bırakır, $SL(3, \mathbb{Z})$ ise bırakmaz [@bekka2008, Açıklama 5.6.2]. Bu grup için onun alt gruplarını kullanırız.

::: check chk:kazh-zuk
1. $G = \mathbb{Z}$ ve $S = \{ -1, 1 \}$ için $L(S)$'yi hesaplayın. @thm:kazh-zuk teoreminin hangi varsayımı sağlanmaz?
2. Hangi $\lambda_1$ için @eq:kazh-zuk-constant içinde $\varepsilon = 1$ olur?
3. $aab = 1$ bağıntısının verdiği harfleri ve ayrıtları bulun. Bu bağıntı grup hakkında ne söyler?
:::
