---
title: "Projektif teğet uzaylar ve Bertini teoremi"
source: content/G7-algebraic-varieties/05-tangent-spaces-of-varieties/06-tspc-bertini.md
source_hash: "1f1a99fa"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Projektif uzayda teğet uzay

$X \subseteq \mathbb{P}^n$ projektif bir varyete ve $a \in k^{n + 1}$ olmak üzere $p = [a]$, $X$'in bir noktası olsun. *Harita* da dediğimiz bir standart afin $U_i \cong \mathbb{A}^n$ parçasına geçebilirdik. Ama homojen koordinatlar haritaya bağlı olmayan bir formül verir.

::: definition def:tspc-projective (Projektif teğet uzay)
$X$'in $p = [a]$'daki **projektif teğet uzay**ı (projective tangent space) şu doğrusal alt uzaydır:
$$ \mathbb{T}_pX = \Big\{ [v] \in \mathbb{P}^n : \sum_{j = 0}^n \frac{\partial F}{\partial x_j}(a) \, v_j = 0 \text{, şu formların her biri için: } F \in I(X) \Big\} . $$
:::

::: lean def:tspc-projective
:::

$p$ için başka bir $a$ vektörü her denklemi bir sabitle çarpar. Önceki gibi, $I(X)$'i üreten formlar yeter. Euler özdeşliği gereğince $p$ noktası $\mathbb{T}_pX$'in içindedir: derecesi $d$ olan bir $F$ formu şunu sağlar:
$$ \sum_{j = 0}^n x_j \frac{\partial F}{\partial x_j} = d \cdot F . $$ {#eq:tspc-euler}
Bir tek terimli için sol taraf onun değişkenlerini sayar ve bunlardan $d$ tane vardır.

::: lemma lem:tspc-chart (Bir haritada teğet uzay) {lean="none: Mathlib has no projective closure of an affine subspace, so the comparison of the projective and affine tangent spaces has no statement there"}
$p \in X \cap U_0$ olsun. O zaman $\mathbb{T}_pX$, $U_0 = \mathbb{A}^n$ içindeki $p + T_p(X \cap U_0)$ afin uzayının projektif kapanışıdır. Özel olarak $\dim \mathbb{T}_pX = \dim T_pX$ olur.
:::

::: proof
$a = (1, a_1, \dots, a_n)$ olsun. $X \cap U_0$'ın ideali, $F \in I(X)$ formları için $f(x_1, \dots, x_n) = F(1, x_1, \dots, x_n)$ polinomlarından oluşur. Gerçekten de böyle bir $f$, $X \cap U_0$ üzerinde sıfırdır. Tersine, $f$ orada sıfırsa $x_0f^{\mathrm{h}}$, $X$ üzerinde sıfırdır. $j \ge 1$ için $\partial f/\partial x_j(a_1, \dots, a_n) = \partial F/\partial x_j(a)$'dır. @eq:tspc-euler ve $F(a) = 0$ gereğince $\partial F/\partial x_0(a) = -\sum_{j \ge 1} a_j \, \partial F/\partial x_j(a)$ elde ederiz. Demek ki @def:tspc-projective içinde $F$'nin denklemi şudur:
$$ \sum_{j = 1}^n \frac{\partial f}{\partial x_j}(a_1, \dots, a_n) \, (v_j - a_jv_0) = 0 . $$
$v_0 = 1$ için bunlar $p + T_p(X \cap U_0)$'ın denklemleridir. Denklemler $\mathbb{P}^n$'nin, $p \in U_0$'ı içeren bir doğrusal alt uzayını tanımlar, dolayısıyla bu alt uzay, $U_0$ içindeki kısmının kapanışıdır.
:::

Demek ki $X$, ancak ve ancak $\dim \mathbb{T}_pX = \dim_p X$ ise $p$'de pürüzsüzdür ve bunu homojen koordinatlarla test edebiliriz. Tek bir denklem için bu, aşağıdakini verir. $x_0, \dots, x_n$ değişkenli, derecesi $d \ge 1$ olan bir $F$ formuna, $F$'nin ve bütün kısmi türevlerinin $\mathbb{P}^n$ içinde ortak sıfırı yoksa *pürüzsüz form* deriz. Aksi hâlde bir *tekil formdur*.

::: proposition prop:tspc-smooth-form (Pürüzsüz formlar) {lean="none: Mathlib has no Jacobian criterion for hypersurfaces and no smooth hypersurfaces in P^n, so this criterion has no statement there"}
$n \ge 1$ ve $F$, derecesi $d \ge 1$ olan bir form olsun. O zaman $F$, ancak ve ancak katlı çarpanı yoksa ve $V(F)$ hiperyüzeyi pürüzsüz bir varyete ise bir pürüzsüz formdur. Pürüzsüz bir form için $I(V(F)) = (F)$'dir ve $V(F)$'nin saf boyutu $n - 1$'dir.
:::

::: proof
$\deg G \ge 1$ olmak üzere $F = G^2H$ ise $F$ ve türevleri, boş olmayan $V(G)$ üzerinde sıfırdır. Demek ki pürüzsüz bir formun katlı çarpanı yoktur. Şimdi $F$'nin katlı çarpanı olmasın. O zaman $V(F)$ boş değildir ve saf boyutu $n - 1$'dir (@thm:vdim-hypersurface). @thm:pvar-nullstellensatz gereğince $I(V(F))$ ideali $(F)$'nin radikalidir. $k[x_0, \dots, x_n]$ içinde tek türlü çarpanlama gereğince bu, $(F)$'dir. Demek ki $\mathbb{T}_pV(F)$ tek bir denklemle verilir ve boyutu, ancak ve ancak bir $\partial F/\partial x_j$, $p$'de $0$ değilse $n - 1$'dir.
:::

::: example ex:tspc-fermat (Fermat kübik yüzeyi)
$F = x^3 + y^3 + z^3 + w^3$ olsun. Türevler $3x^2, 3y^2, 3z^2, 3w^2$'dir. $\operatorname{char} k \ne 3$ ise bunların $\mathbb{P}^3$ içinde ortak sıfırı yoktur. Demek ki $F$ bir pürüzsüz formdur ve $V(F)$ pürüzsüz bir yüzeydir. $\operatorname{char} k = 3$ ise $F = (x + y + z + w)^3$ olur. Form $V(F)$'nin her noktasında tekildir. $V(F)$ kümesi o zaman bir düzlemdir. Demek ki Fermat kübiği ancak ve ancak karakteristik $3$ değilse pürüzsüzdür.
:::

$d$, $k$ içinde $0$ değilse türevlerin bir ortak sıfırı $F$'nin de bir sıfırıdır (@exr:tspc-euler). Aksi hâlde bu yanlış olabilir.

::: pitfall pit:tspc-euler (Karakteristik p'de Euler özdeşliği)
$\operatorname{char} k = 2$ ve $\mathbb{P}^2$ içinde $F = x^2 + yz$ olsun. Kısmi türevler $0$, $z$ ve $y$'dir. Bunların $[1 : 0 : 0]$ ortak sıfırı vardır. Ama orada $F = 1$'dir, dolayısıyla nokta koniğin üzerinde değildir ve $F$ bir pürüzsüz formdur. Karakteristik dereceyi bölüyorsa her zaman $F = 0$'ı da test edin.
:::

## Genel hiperdüzlem kesitleri

Genel bir düzlem, $\mathbb{P}^3$ içindeki pürüzsüz bir kuadrik yüzeyi pürüzsüz bir konikte keser. Yalnızca teğet düzlemler kötüdür: onu iki doğruda keserler (@fig:tspc-bertini). Kötü düzlemler, her nokta için bir tane olmak üzere, boyutu $2$ olan bir aile oluşturur; bütün düzlemlerin ailesinin boyutu ise $3$'tür.

$\mathbb{P}^n$'nin bir $c_0x_0 + \dots + c_nx_n = 0$ hiperdüzlemi, $\mathbb{P}^n$'nin başka bir kopyası olan $\check{\mathbb{P}}^n$ *dual projektif uzayının* bir $[c_0 : \dots : c_n]$ noktasıdır. $\check{\mathbb{P}}^n$'nin, içindeki bütün hiperdüzlemlerin bir özelliği taşıdığı, boş olmayan bir açık alt kümesi varsa *genel* bir hiperdüzlemin bu özelliği taşıdığını söyleriz.

::: figure fig:tspc-bertini {fig=g7-tspc-bertini width=0.95}
$x^2 + y^2 - z^2 = 1$ kuadriğinin düzlem kesitleri. Solda: genel bir düzlem onu pürüzsüz bir konikte keser. Sağda: $p$'deki teğet düzlem onu $p$'de kesişen iki doğruda keser.
:::

::: theorem thm:tspc-bertini (Bertini teoremi) {lean="none: Mathlib has no theorem on the dimension of fibres and no incidence varieties of hyperplanes, which Bertini's theorem needs"}
$X \subseteq \mathbb{P}^n$, boyutu $r \ge 1$ olan pürüzsüz, indirgenemez bir projektif varyete olsun. Her $H \in U$ hiperdüzlemi için $X \cap H$ varyetesinin boş olmadığı, pürüzsüz olduğu ve saf boyutunun $r - 1$ olduğu, boş olmayan bir $U \subseteq \check{\mathbb{P}}^n$ açık kümesi vardır.
:::

**Bertini teoremi** (Bertini's theorem) her karakteristikte geçerlidir. İspat, bir nokta ile kötü bir hiperdüzlemden oluşan ikilileri sayar.

::: proof
$Z = \{ (p, H) \in X \times \check{\mathbb{P}}^n : \mathbb{T}_pX \subseteq H \}$ olsun.

*$Z$ kümesi kapalıdır.* $F_1, \dots, F_m$, $I(X)$'i üreten formlar ve $J(a)$, bunların $p = [a]$'daki kısmi türevlerinin matrisi olsun. $X$ pürüzsüz olduğundan rankı $n - r$'dir. Katsayı vektörü $c$ olan hiperdüzlem, ancak ve ancak $c$, $J(a)$'nın satırlarının bir bileşimi ise $\mathbb{T}_pX$'i içerir. Bu, $J(a)$ matrisinin $c$ satırı eklenmiş hâlinin rankının en çok $n - r$ olduğunu söyler. Demek ki $n - r + 1$ boyundaki bütün minörler sıfırdır ve bunlar $a$'ya göre ve $c$'ye göre homojen olan polinomlardır. @prop:mrat-product gereğince $X \times \check{\mathbb{P}}^n$'nin kapalı bir alt kümesini tanımlarlar.

*Boyutu.* $Z \to X$'in $p$ üzerindeki lifi, $J(a)$'nın satır uzayındaki $c \ne 0$ vektörlerinden oluşur. Bu, boyutu $n - r - 1$ olan bir doğrusal uzaydır. $r = n$ ise boştur. $Z'$, $Z$'nin bir bileşeni olsun. $Z'$'den, onun $X$ içindeki görüntüsünün kapanışına giden dönüşüm için @thm:vdim-fibres gereğince $\dim Z' \le r + (n - r - 1) = n - 1$ olur. Demek ki $\dim Z \le n - 1$'dir.

*Kötü hiperdüzlemler.* $Z$'nin $\check{\mathbb{P}}^n$ içindeki görüntüsü kapalıdır (@cor:mrat-image) ve boyutu en çok $n - 1$'dir. Demek ki $U$ tümleyeni açıktır ve boş değildir.

*İyi hiperdüzlemler.* $H \in U$ olsun. O zaman $X \not\subseteq H$'dir, çünkü aksi hâlde her $p \in X$ için $\mathbb{T}_pX \subseteq H$ olurdu. @thm:vdim-hypersurface gereğince $X \cap H$ boş değildir ve saf boyutu $r - 1$'dir. $p \in X \cap H$ olsun. $\mathbb{T}_pX$ uzayı $H = \mathbb{T}_pH$'nin içinde değildir. Bir haritada bu, $T_pX$'in, $T_p\mathbb{P}^n$'nin $T_pH$ hiperdüzleminin içinde olmadığını söyler. Demek ki toplamları $T_p\mathbb{P}^n$'dir ve $X$ ile $H$, $p$'de transversal kesişir. @prop:tspc-transversal gereğince $p$, $X \cap H$'nin pürüzsüz bir noktasıdır.
:::

$X$ bir nokta ise genel bir hiperdüzlem onunla kesişmez, dolayısıyla $r \ge 1$ varsayarız. $X$ bir $H_0$ hiperdüzleminin içindeyse $H_0$ kötü hiperdüzlemlerden biridir. Teorem, $X \cap H$'nin indirgenemez olduğunu söylemez. Genel bir doğru pürüzsüz bir konikle iki noktada kesişir ve bunlar, boyutu $0$ olan pürüzsüz bir varyetedir. $r \ge 2$ için kesit yine indirgenemezdir [@hartshorne1977], ama bunu kullanmıyoruz.

$X$ üzerinde derecesi $d$ olan formlar, Veronese gömmesinden sonra doğrusal formlardır (@prop:mrat-veronese). Demek ki teorem, derecesi $d$ olan genel bir hiperyüzeyle alınan kesitler için de geçerlidir.

## Genel hiperyüzeyler

$x_0, \dots, x_n$ değişkenli, derecesi $d$ olan formlar, sabit çarpan farkıyla, $N = \binom{n + d}{d} - 1$ olmak üzere bir $\mathbb{P}^N$ projektif uzayının noktalarıdır. Bunların kaçı tekildir?

::: proposition prop:tspc-general-hypersurface (Pürüzsüz formlar geneldir) {lean="none: Mathlib has no discriminant of forms of degree d and no incidence variety of singular forms, so this statement is not there"}
$n \ge 1$ ve $d \ge 1$ olsun. Pürüzsüz formlar $\mathbb{P}^N$'nin boş olmayan bir açık alt kümesidir. $d \ge 2$ ise tekil formlar, boyutu $N - 1$ olan indirgenemez kapalı bir alt kümedir ve katsayıların tek bir polinomunun sıfır kümesidir.
:::

::: proof
$d = 1$ için bütün formlar pürüzsüzdür. $d \ge 2$ ve $\Sigma \subseteq \mathbb{P}^n \times \mathbb{P}^N$, $F$'nin ve bütün türevlerinin $p$'de sıfır olduğu $(p, F)$ ikililerinin kümesi olsun. Bu küme kapalıdır. $p = [1 : 0 : \dots : 0]$ üzerindeki lifi ele alın. $p$'deki değer, $F$'de $x_0^d$'nin katsayısıdır ve $i \ge 1$ için $\partial F/\partial x_i$'nin değeri $x_0^{d - 1}x_i$'nin katsayısıdır. $\partial F/\partial x_0$'ın değeri birinci sayının $d$ katıdır. Demek ki lif, $n + 1$ katsayının sıfır olmasıyla verilir. Bu, her karakteristikte, boyutu $N - n - 1 \ge 0$ olan bir doğrusal uzaydır. Koordinatların doğrusal bir değişikliği her noktayı her başka noktaya götürür ve koşulu korur. Demek ki bütün lifler indirgenemezdir ve boyutları budur. @thm:vdim-irreducible gereğince $\Sigma$ indirgenemezdir ve $\dim \Sigma = n + N - n - 1 = N - 1$ olur.

Tekil formların $D \subseteq \mathbb{P}^N$ kümesi $\Sigma$'nın görüntüsüdür. Demek ki kapalı ve indirgenemezdir ve $\dim D \le N - 1$ olur. Bu nedenle her $n \ge 1$ ve $d \ge 1$ için pürüzsüz formlar vardır.

*$D$'nin boyutu.* Tam olarak bir tekil noktası olan bir form arıyoruz. $G$, $x_1, \dots, x_n$ değişkenli, derecesi $d$ olan pürüzsüz bir form olsun ve $F = G$'yi $x_0, \dots, x_n$ değişkenli bir form olarak alın. $n = 1$ için $G = x_1^d$ alırız. $F$, $[v_0 : v_1 : \dots : v_n]$'de tekil ise $G$ ve türevleri $(v_1, \dots, v_n)$'de sıfırdır. Demek ki bu vektör $0$'dır ve nokta $[1 : 0 : \dots : 0]$'dır. Bu nedenle $\Sigma \to D$'nin $F$ üzerindeki lifi tek bir noktadır. @thm:vdim-fibres teoreminin 1. maddesi gereğince boyutu en az $\dim \Sigma - \dim D$'dir. Demek ki $\dim D = N - 1$ olur. @exr:vdim-codimension-one gereğince kapalı $D$ kümesi, $\mathbb{P}^N$ üzerindeki tek bir formun sıfır kümesidir.
:::

$n = 1$ ve $d = 2$ için form $ax^2 + bxy + cy^2$'dir. Ancak ve ancak bir kare ise tekildir ve $D$'nin denklemi $b^2 - 4ac = 0$'dır. Karakteristik $2$'de bu $b^2 = 0$'dır, dolayısıyla $D$, $\mathbb{P}^2$ içindeki $b = 0$ doğrusudur ve boyutu yine $N - 1 = 1$'dir. Genel olarak $D$'nin polinomuna *diskriminant* denir. Bir program, koordinatları sonlu bir cisim içinde olan tekil noktaları arayabilir.

::: algorithm alg:tspc-singular (Sonlu bir cisim üzerinde tekil noktalar)
*Girdi:* $\mathbb{F}_p$ üzerinde $n + 1$ değişkenli, terimleriyle verilen bir $F$ formu. *Çıktı:* formun, koordinatları $\mathbb{F}_p$ içinde olan tekil noktaları.

1. $\mathbb{P}^n(\mathbb{F}_p)$'nin noktalarını, her birinin sıfırdan farklı ilk koordinatı $1$ olacak biçimde dolaşın.
2. $F$ ve bütün kısmi türevleri orada sıfırsa noktayı saklayın.
:::

`Points(n, p)` noktaları listeler, `Partial(f, i)` ise $x_i$'ye göre türevdir.

```go file=examples/G7/tangent/tangent.go region=singular
var sing [][]int
for _, a := range Points(n, p) {
    ok := Eval(f, a, p) == 0
    for i := range a {
        ok = ok && Eval(Partial(f, i), a, p) == 0
    }
    if ok {
        sing = append(sing, a)
    }
}
return sing
```

Fermat kübik yüzeyi için program $\mathbb{F}_2$, $\mathbb{F}_5$ ve $\mathbb{F}_7$ üzerinde hiç tekil nokta bulmaz, $\mathbb{F}_3$ üzerinde ise $x + y + z + w = 0$ düzleminin $13$ noktasının hepsini bulur. Boş bir yanıt pürüzsüzlüğün ispatı değildir. @exr:tspc-cubic-count alıştırmasındaki gibi, tekil bir noktanın koordinatları daha büyük bir cisim içinde olabilir.

::: check chk:tspc-bertini
1. $X = V(xz - y^2) \subseteq \mathbb{P}^2$ olsun. Karakteristik $\ne 2$ iken $p = [1 : 1 : 1]$'deki $\mathbb{T}_pX$'i ve $X \cap H$'nin tek bir nokta olduğu bütün $H$ doğrularını bulun.
2. $x^d + y^d + z^d$ hangi $d$'ler ve hangi karakteristikler için bir pürüzsüz formdur?
3. $X \subseteq \mathbb{P}^3$, $xz = y^2$ kuadrik konisi olsun. $X$ tekil olduğu hâlde, genel bir düzlem kesitinin pürüzsüz olduğunu gösterin. @thm:tspc-bertini teoreminin ispatı neden uygulanmaz?
:::
