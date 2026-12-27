---
title: "Kapalı kategoriler"
source: content/F6-category-theory/10-monoidal-closed/06-mcc-closed.md
source_hash: "65b5a690"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathsf{Set}$'te bir $X \times A \to B$ fonksiyonu, bir $X \to B^A$ fonksiyonuyla aynı şeydir (@prop:adj-exponential). Bu kısım aynı özelliği monoidal bir kategoride ister: $- \otimes A$ funktörünün bir sağ eşleniği olmalıdır.

## İç hom

::: definition def:mcc-closed (Kapalı monoidal kategori)
Monoidal bir $\mathcal{C}$ kategorisinde, her $A$ nesnesi için $- \otimes A \colon \mathcal{C} \to \mathcal{C}$ funktörünün bir $[A, -]$ sağ eşleniği varsa, $\mathcal{C}$'ye **kapalı monoidal kategori** (closed monoidal category) denir. Yani $X$'te ve $Y$'de doğal olan şu birebir örten fonksiyonlar vardır:
$$ \mathcal{C}(X \otimes A, Y) \cong \mathcal{C}(X, [A, Y]) , $$ {#eq:mcc-closed}
$[A, Y]$ nesnesine $A$ ve $Y$'nin **iç hom**'u (internal hom) denir. Eşlenikliğin kobirimi $\operatorname{ev} \colon [A, Y] \otimes A \to Y$ değerlendirmesidir.
:::

::: lean def:mcc-closed
:::

@thm:adj-unique gereğince sağ eşlenik tek bir izomorfizma farkıyla tektir, dolayısıyla kapalı olmak monoidal bir kategorinin bir özelliğidir. Bir $u \colon A' \to A$ morfizması için $\operatorname{ev} \circ (1_{[A, Y]} \otimes u) \colon [A, Y] \otimes A' \to Y$ morfizmasının devriği bir $[A, Y] \to [A', Y]$ morfizmasıdır. Demek ki iç hom, hom-funktörü gibi bir $\mathcal{C}^{\mathrm{op}} \times \mathcal{C} \to \mathcal{C}$ funktörüdür. Mathlib bunun yerine $A \otimes -$ için bir sağ eşlenik ister. Simetrik bir monoidal kategoride örgü, bir biçimi ötekine çevirir.

::: theorem thm:mcc-vect-closed (Vektör uzayları kapalıdır)
$K$ bir cisim olsun. $(\mathsf{Vect}_K, \otimes, K)$ monoidal kategorisi kapalıdır; $[V, W] = \operatorname{Hom}(V, W)$, doğrusal dönüşümlerin uzayıdır ve $\operatorname{ev}(f \otimes v) = f(v)$'dir.
:::

::: proof
Tensör çarpımının evrensel özelliği gereğince (@thm:tp-universal) $U \otimes V \to W$ doğrusal dönüşümleri, $h \mapsto (u, v) \mapsto h(u \otimes v)$ yoluyla $\beta \colon U \times V \to W$ çift doğrusal dönüşümlerine karşılık gelir. Bir $\beta$ dönüşümü, ancak ve ancak her $\beta(u, -)$ doğrusal ve $u \mapsto \beta(u, -)$ bir $U \to \operatorname{Hom}(V, W)$ doğrusal dönüşümü ise çift doğrusaldır. Bileşke olan birebir örten fonksiyon şudur:
$$ \varphi(h)(u)(v) = h(u \otimes v) . $$
$a \colon U' \to U$ ve $k \colon W \to W'$ doğrusal dönüşümleri için hem $\varphi(k \circ h \circ (a \otimes 1_V))(u')(v)$ hem $(k \circ \varphi(h)(a(u')))(v)$, $k(h(a(u') \otimes v))$'ye eşittir. Bu, @eq:adj-natural eşitliğidir, dolayısıyla $\varphi$ bir eşlenikliktir. Kobirimi $\varphi^{-1}(1_{\operatorname{Hom}(V, W)})$, yani $f \otimes v \mapsto f(v)$ dönüşümüdür.
:::

::: lean thm:mcc-vect-closed
:::

Aynı ispat, $\operatorname{Hom}(A, B)$ ile değişmeli gruplar için ve değişmeli bir halka üzerindeki modüller için de geçerlidir. @fig:mcc-evaluation içindeki resim, $\mathbb{Q}^2$ için değerlendirmeyi bir matris olarak gösterir.

::: figure fig:mcc-evaluation {fig=f6-mcc-evaluation width=0.95}
$\mathsf{Set}$'teki bir üstel nesnenin ve $\mathsf{Vect}_{\mathbb{Q}}$'daki iç hom'un değerlendirme morfizması. (a) $Y = \{0, 1\}$ ve $Z = \{0, 1\}$ için $\operatorname{ev} \colon Z^Y \times Y \to Z$ fonksiyonu. Bir satır, $(g(0), g(1))$ ikilisi olarak yazılmış bir $g \colon Y \to Z$ fonksiyonudur ve $y$ sütunundaki eleman $\operatorname{ev}(g, y) = g(y)$'dir. (b) $2 \times 8$ boyutlu bir matris olarak $\operatorname{ev} \colon \operatorname{Hom}(\mathbb{Q}^2, \mathbb{Q}^2) \otimes \mathbb{Q}^2 \to \mathbb{Q}^2$ doğrusal dönüşümü. $E_{ij}$ matris birimi olmak üzere $E_{ij} \otimes e_k$ taban vektörü, $j = k$ olduğunda $e_i$'ye, aksi durumda $0$'a gider. Program, elemanları $-2$ ile $2$ arasında olan bütün $A$ tam sayı matrisleri ve $v$ vektörleri için $\operatorname{ev}(A \otimes v) = A v$ olduğunu kontrol eder. $\mathsf{Set}$'te ise $16$ tane $f \colon Y \times Y \to Z$ fonksiyonunun hepsi için $f = \operatorname{ev} \circ (\hat{f} \times 1_Y)$ olduğunu kontrol eder.
:::

Her monoidal kategori kapalı değildir. $(\mathsf{Set}, +, \varnothing)$'de $- + A$ funktörü bir sol eşlenik olurdu ve bir sol eşlenik, başlangıç nesnesi gibi kolimitleri korur (@thm:adj-preserves-limits). Ama $A$ boş olmadığında $\varnothing + A \cong A$ bir başlangıç nesnesi değildir.

Bir $1$ en büyük elemanı ve $a \wedge b$ en büyük alt sınırları olan bir kısmi sıralı küme, monoidal bir kategoridir, çünkü kısmi sıralı bir kümede bütün diyagramlar değişmelidir. Bu kategori, her $a$ ve $b$ için şu koşulu sağlayan bir $a \Rightarrow b$ elemanı olduğunda kapalıdır:
$$ c \wedge a \le b \iff c \le (a \Rightarrow b) . $$
Kısmi sıralı kümenin sonlu en küçük üst sınırları da varsa bu bir Heyting cebiridir. Bir Boole cebirinde $a \Rightarrow b = \neg a \vee b$ olur. Bir uzayın açık kümeleri, $U \Rightarrow V$'nin $(X \setminus U) \cup V$'nin içi olduğu bir Heyting cebiri oluşturur.

## Kartezyen kapalı kategoriler

$\mathsf{Set}$'te ve bir Heyting cebirinde tensör çarpımı, çarpımdır. Bu durumun kendi adı vardır.

::: definition def:mcc-cartesian-closed (Kartezyen kapalı kategori)
Sonlu çarpımları olan bir $\mathcal{C}$ kategorisinde, her $A$ nesnesi için $- \times A$ funktörünün bir sağ eşleniği varsa, $\mathcal{C}$'ye **Kartezyen kapalı kategori** (cartesian closed category) denir. Sağ eşleniğin bir $B$ nesnesindeki $B^A$ değerine **üstel nesne** (exponential object) denir ve kobirim $\operatorname{ev} \colon B^A \times A \to B$'dir. Açık olarak, her $f \colon X \times A \to B$ morfizması için şu eşitliği sağlayan tek bir $\hat{f} \colon X \to B^A$ morfizması vardır:
$$ \operatorname{ev} \circ (\hat{f} \times 1_A) = f . $$ {#eq:mcc-transpose}
:::

::: lean def:mcc-cartesian-closed
:::

Açık biçim, eşlenikliğin evrensel ok biçiminin (@thm:adj-universal-arrows) dualidir. Demek ki Kartezyen kapalı bir kategori, tensör çarpımı çarpım olan kapalı bir monoidal kategoridir.

::: theorem thm:mcc-set-ccc (Kümeler Kartezyen kapalıdır)
$\mathsf{Set}$ kategorisi Kartezyen kapalıdır; $B^A$, bütün $A \to B$ fonksiyonlarının kümesidir ve $\operatorname{ev}(g, a) = g(a)$'dır.
:::

::: proof
@prop:adj-exponential önermesinin 1. maddesi, $\hat{f}(x)(a) = f(x, a)$ olmak üzere $f \mapsto \hat{f}$ ile $- \times A \dashv (-)^A$ eşlenikliğini verir. @eq:adj-transpose gereğince kobirimi, $1_{B^A}$'nın devriği, yani $(g, a) \mapsto g(a)$ fonksiyonudur.
:::

::: lean thm:mcc-set-ccc
:::

@exr:mcc-prove-set-ccc alıştırması @eq:mcc-transpose eşitliğini elemanlarla kontrol eder. Bir bilgisayar, sonlu kümeler arasındaki bir fonksiyonu değerlerinin tablosu olarak saklar ve algoritma iki tablo arasında geçiş yapar.

::: algorithm alg:mcc-curry (Curry'leme ve ters curry'leme)
1. $f$, bir $X \times Y \to Z$ fonksiyonunun tablosu olsun; $f(x, y)$, $x |Y| + y$ yerindedir
2. $X$ içindeki her $x$ için:
3. | $\hat{f}(x)$, $y \mapsto f(x, y)$ fonksiyonunun $\sum_y f(x, y) |Z|^y$ kodu olsun
4. $\hat{f}$'yi döndürün; tersi için bütün $x$ ve $y$'ler için $\operatorname{ev}(g(x), y)$'yi listeleyin
:::

::: lean alg:mcc-curry
:::

```go file=examples/F6/monoidal/monoidal.go region=curry
g := make([]int, nx)
for x := 0; x < nx; x++ {
    g[x] = Code(f[x*ny:(x+1)*ny], nz) // the map y ↦ f(x, y), as an element of Z^Y
}
```

Kod $g(0) + g(1) |Z| + g(2) |Z|^2 + \dots$ sayısıdır, dolayısıyla $Z^Y$, $\{0, \dots, |Z|^{|Y|} - 1\}$ kümesidir. Testler, @fig:mcc-curry içindeki $81$ fonksiyon üzerinde `Curry`'nin `Uncurry`'nin tersi olduğunu kontrol eder.

Küçük kategorilerin $\mathsf{Cat}$ kategorisi Kartezyen kapalıdır. $\mathcal{B}^{\mathcal{A}}$ üsteli $[\mathcal{A}, \mathcal{B}]$ funktör kategorisidir (@def:fnt-functor-category) ve $\operatorname{ev}(F, a) = F(a)$'dır (@exr:mcc-cat-ccc).

## Ön demetler

Küçük bir $\mathcal{C}$ kategorisi üzerindeki ön demetler (@def:yon-presheaf) üçüncü örnektir. Çarpımları her nesnede ayrı ayrı hesaplanır (@thm:lim-pointwise). Bir $G^F$ üstelinin var olduğunu varsayalım. Yoneda lemması (@thm:yon-lemma) ve eşleniklik gereğince şu olur:
$$ G^F(c) \cong \operatorname{Nat}(y(c), G^F) \cong \operatorname{Nat}(y(c) \times F, G) . $$
Demek ki yalnızca bir aday vardır.

::: theorem thm:mcc-presheaf-ccc (Ön demetler Kartezyen kapalıdır)
$\mathcal{C}$ küçük bir kategori olsun. $\mathcal{C}$ üzerindeki ön demetlerin kategorisi Kartezyen kapalıdır; $G^F(c) = \operatorname{Nat}(y(c) \times F, G)$ ve $\operatorname{ev}_c(\theta, s) = \theta_c(1_c, s)$'dir. Bir $u \colon c' \to c$ morfizması $G^F$ üzerinde $\theta \mapsto \theta \circ (y(u) \times 1_F)$ ile etki eder.
:::

::: proof
$x \in X(c)$ için $\tilde{x} \colon y(c) \to X$, $\tilde{x}_c(1_c) = x$ olan doğal dönüşüm olsun (@thm:yon-lemma). $h \colon X \times F \to G$ için $\hat{h}_c(x) = h \circ (\tilde{x} \times 1_F)$ olsun. $g \colon X \to G^F$ için $\check{g}_c(x, s) = g_c(x)_c(1_c, s)$ olsun. Yoneda lemması gereğince iki fonksiyon birbirinin tersidir ve $\check{g} = \operatorname{ev} \circ (g \times 1_F)$ olur. @exr:mcc-prove-presheaf alıştırması ayrıntıları kontrol eder.
:::

::: lean thm:mcc-presheaf-ccc
:::

Yalnız bir nesnesi ve bir morfizması olan $\mathcal{C}$ için bu yine $\mathsf{Set}$'tir. Kategori olarak bir $H$ grubu için bir ön demet, $H$'nin bir küme üzerindeki bir $x \mapsto x h$ sağ etkisidir. $h \cdot x = x h^{-1}$ kuralı onu bir sol etkiye çevirir, dolayısıyla ön demetler $H$-kümeleridir. İki $H$-kümesinin üsteli, aralarındaki bütün fonksiyonların kümesidir ve $h$, bir $f$ fonksiyonu üzerinde $x \mapsto h f(h^{-1} x)$ ile etki eder.

## Uzaylar

$\mathsf{Top}$ kategorisi Kartezyen kapalı değildir. İspat, tam sayıları tek bir $\ast$ noktasında toplayan $q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$ bölüm dönüşümünü kullanır. Bu, $\mathbb{Z} \to \mathbb{R}$ içermesinin ve $0$ sabit fonksiyonunun koeşitleyicisidir (@ex:lim-coequalizers).

::: proposition prop:mcc-top-not-ccc (Uzaylar Kartezyen kapalı değildir) {lean="none: the proof that the product of the quotient map with the identity of the rationals is not a quotient map builds an explicit open set that is a union of fibres, which is long"}
$- \times \mathbb{Q} \colon \mathsf{Top} \to \mathsf{Top}$ funktörünün sağ eşleniği yoktur, çünkü $q \times 1_{\mathbb{Q}}$ bir bölüm dönüşümü değildir.
:::

::: proof
Bir sol eşlenik koeşitleyicileri korur (@thm:adj-preserves-limits). Bu yüzden $- \times \mathbb{Q}$'nun bir sağ eşleniği olsaydı, $q \times 1$, $\mathsf{Top}$'ta bir koeşitleyici ve dolayısıyla @ex:lim-coequalizers gereğince bir bölüm dönüşümü olurdu. $q \times 1$'in liflerinin bir birleşimi olan ve görüntüsü açık olmayan bir $U \subseteq \mathbb{R} \times \mathbb{Q}$ açık kümesi bulmak yeterlidir. $n \ge 1$ için $c_n = \sqrt{2} / (2 n)$ olsun; bu bir irrasyonel sayıdır. Şunları alalım:
$$ U_n = \{ (x, y) : |x - n| < 1/4 \text{ ve } |x - n| < |y - c_n| \} , \qquad U = ((-\infty, 1/2) \times \mathbb{Q}) \cup \bigcup_{n \ge 1} U_n . $$
$y$ rasyonel olmak üzere her $(n, y)$, $U_n$ içindedir, çünkü $y \ne c_n$. Demek ki $U$, $\mathbb{Z} \times \mathbb{Q}$'yu içerir ve $U$ liflerin bir birleşimidir. Kesin eşitsizlikler onu tanımladığından $U$ açıktır.

Görüntü $(\ast, 0)$'ı içerir. Görüntü açık olsaydı, $V$ açık ve $\ast \in V$ olmak üzere bir $V \times ((-\delta, \delta) \cap \mathbb{Q})$ kümesini içerirdi. O zaman $q^{-1}(V)$ açıktır ve her $n$ tam sayısını içerir, dolayısıyla bir $(n - \varepsilon_n, n + \varepsilon_n)$ aralığını içerir. $c_n < \delta / 2$ olan bir $n$ seçin ve $|y - c_n|$'si $\varepsilon_n$'den, $1/4$'ten ve $\delta / 2$'den küçük olan bir $y$ rasyonel sayısı seçin. $x = n + |y - c_n|$ alın.

O zaman $x \in q^{-1}(V)$ ve $|y| < \delta$ olur, dolayısıyla $(q(x), y)$ görüntüdedir. Ama $x$ bir tam sayı değildir, bu yüzden $(x, y)$'nin kendisi $U$'da olmalıdır. $|x - n| = |y - c_n|$ olduğundan $U_n$'de değildir. $x \in (n, n + 1/4)$ olduğundan $m \ne n$ için $U_m$'de de, $(-\infty, 1/2) \times \mathbb{Q}$'da da değildir. Bu çelişki görüntünün açık olmadığını gösterir.
:::

@fig:mcc-not-ccc içindeki resim $U$'yu dört tam sayının yakınında çizer.

::: figure fig:mcc-not-ccc {fig=f6-mcc-not-ccc width=0.95}
Bir bölüm dönüşümünün $\mathbb{Q}$ ile çarpımının bir bölüm dönüşümü olması gerekmez; ana hatlarıyla. (a) Tam sayıları tek bir $\ast$ noktasında toplayan $q \colon \mathbb{R} \to \mathbb{R}/\mathbb{Z}$ bölüm dönüşümü. $\mathbb{R}/\mathbb{Z}$ uzayı, her $[n, n + 1]$ aralığı için bir çember olmak üzere bir çember buketidir. (b) $\mathbb{R} \times \mathbb{Q}$'nun $\mathbb{Z} \times \mathbb{Q}$'yu içeren bir $U$ açık kümesi, $n = 1, 2, 3, 4$ için çizilmiştir. $\{n\} \times \mathbb{Q}$ yakınında $U$ kümesi, $c_n = \sqrt{2}/(2n)$ olmak üzere $|x - n| < |y - c_n|$ bölgesidir ve irrasyonel $c_n$ yüksekliğinde bir noktaya sıkışır. $U$ kümesi $q \times 1$'in liflerinin bir birleşimidir, ama görüntüsü $(\ast, 0)$ yakınında açık değildir: her $|y| < \delta$ şeridi, $|y - c_n| \le |x - n| < 1/4$ olan ve $U$'nun dışında kalan $(x, y)$ noktaları içerir. Program, kesin rasyonel aritmetikle, $U$'nun örnek yüksekliklerde $\{n\} \times \mathbb{Q}$'yu içerdiğini kontrol eder ve $k$ en çok $6$ olmak üzere $\delta = 1/2^k$ için $U$'nun dışında böyle noktalar bulur.
:::

G1'deki üstel yasa gereğince bazı uzayların yine de bir üsteli vardır.

::: proposition prop:mcc-exponential-law (Yerel kompakt uzaylar üstellenebilir)
$A$ yerel kompakt bir Hausdorff uzayı olsun. O zaman $- \times A \colon \mathsf{Top} \to \mathsf{Top}$ funktörünün sağ eşleniği, kompakt-açık topolojiyle $C(A, -)$'dir ve kobirimi değerlendirme dönüşümüdür.
:::

::: proof
Bu, G1, @thm:fsp-exponential-law teoremine dayanan @prop:adj-exponential önermesinin 2. maddesidir. Kobirim $(g, a)$'yı $g(a)$'ya gönderir ve G1, @thm:fsp-evaluation gereğince süreklidir.
:::

::: lean prop:mcc-exponential-law
:::

Kartezyen kapalı bir uzaylar kategorisi elde etmek için topologlar $\mathsf{Top}$'un yerine, değiştirilmiş bir çarpımla, @exr:lim-compactly-generated alıştırmasındaki kompakt üretilmiş uzayları koyar.

## Çarpımlar toplamlar üzerine dağılır

::: proposition prop:mcc-distributive (Dağılma özelliği)
$\mathcal{C}$, sonlu koçarpımları olan Kartezyen kapalı bir kategori olsun. O zaman $i_1 \times 1_C$ ve $i_2 \times 1_C$ ile verilen $(A \times C) + (B \times C) \to (A + B) \times C$ morfizması bir izomorfizmadır ve $0 \times C$ bir başlangıç nesnesidir.
:::

::: proof
$- \times C$ funktörü bir sol eşleniktir, dolayısıyla koçarpımları ve başlangıç nesnelerini korur (@thm:adj-preserves-limits). Demek ki $i_1 \times 1_C$ ve $i_2 \times 1_C$ ile $(A + B) \times C$, $A \times C$ ve $B \times C$'nin bir koçarpımıdır. Önermedeki morfizma iki koçarpımı karşılaştırır, dolayısıyla bir izomorfizmadır.
:::

::: lean prop:mcc-distributive
:::

Bir $0$ sıfır nesnesi olan bir kategoride son nesne $0$'dır, dolayısıyla $C \cong 0 \times C$ olur ve $0 \times C$ bir başlangıç nesnesi olurdu. Demek ki $\mathsf{Vect}_K$, $\mathsf{Ab}$ ve $\mathsf{Grp}$ Kartezyen kapalı değildir. Vektör uzayları $\otimes$ için kapalıdır, $\oplus$ çarpımı için değildir.

::: check chk:mcc-closed
1. $h \colon K^2 \otimes K^2 \to K$, $h(u \otimes v) = u_1 v_1 + u_2 v_2$ olan doğrusal dönüşüm olsun. Devriği olan $\varphi(h) \colon K^2 \to \operatorname{Hom}(K^2, K)$'yi bulun.
2. $f \colon \{0, 1, 2\} \times \{0, 1\} \to \{0, 1, 2\}$, $f(x, a) = x + a \bmod 3$ olsun. Her $x$ için $\hat{f}(x)$'i bir ikili olarak yazın.
3. $\mathbb{R}$'nin açık kümelerinin Heyting cebirinde $U = (0, \infty)$ için $U \Rightarrow \varnothing$'yi bulun ve $U \cup (U \Rightarrow \varnothing) \ne \mathbb{R}$ olduğunu kontrol edin.
:::
