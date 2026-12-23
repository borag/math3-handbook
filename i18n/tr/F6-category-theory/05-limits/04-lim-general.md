---
title: Bir diyagramın limiti
source: content/F6-category-theory/05-limits/04-lim-general.md
source_hash: "c9ed12c9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Çarpımlar, eşitleyiciler, geri çekmeler ve son nesneler ortak bir biçimi paylaşır. Her biri bazı nesnelerden ve morfizmalardan başlar ve hepsine giden, verilen morfizmalarla uyuşan morfizmaları olan en iyi nesneyi arar. Bu kısım bu biçimi, herhangi bir küçük indeks kategorisi için bir kez ifade eder.

## Diyagramlar ve koniler

::: definition def:lim-diagram (Diyagram)
$J$ küçük bir kategori ve $\mathcal{C}$ bir kategori olsun. Bir $D \colon J \to \mathcal{C}$ funktörüne bu **kategoride diyagram** (diagram in a category) denir ve $J$'ye diyagramın biçimi denir. $J$'nin sonlu sayıda morfizması varsa diyagram sonludur.
:::

::: lean def:lim-diagram
:::

Biçim, diyagramın hangi nesnelere ve morfizmalara sahip olduğunu söyler. $D$ funktörü bunları $\mathcal{C}$ içinde çizer. Önceki kısımların biçimleri şunlardır.

1. Boş kategori: boş diyagram.
2. Bir $I$ kümesi üzerindeki [[discrete-category|ayrık kategori]]: birim morfizmalar dışında morfizması olmayan, nesnelerin bir $(X_i)_{i \in I}$ ailesi.
3. Paralel çift $0 \rightrightarrows 1$ (@ex:cat-finite): iki morfizma $f, g \colon X \to Y$.
4. Kospan $0 \to 2 \leftarrow 1$: iki morfizma $f \colon X \to Z$ ve $g \colon Y \to Z$.
5. Span $1 \leftarrow 0 \to 2$: iki morfizma $f \colon A \to B$ ve $g \colon A \to C$.
6. $\mathbb{N}$ kısmi sıralı kümesi ya da onun karşıtı: bir $X_0 \to X_1 \to X_2 \to \cdots$ zinciri ya da bir $\cdots \to X_2 \to X_1 \to X_0$ kulesi.

::: definition def:lim-cone (Koni ve kokoni)
$D \colon J \to \mathcal{C}$ bir diyagram olsun. $J$'nin her $i$ nesnesi için bir $t_i \colon T \to D(i)$ morfizması olan ve $J$'nin her $u \colon i \to j$ morfizması için $D(u) \circ t_i = t_j$ koşulunu sağlayan bir $T$ nesnesine (tepe nesnesi) bu **diyagram üzerinde koni** (cone over a diagram) denir. $(T, t)$ konisinden $(T', t')$ konisine bir koni morfizması, her $i$ için $t'_i \circ m = t_i$ olan bir $m \colon T \to T'$ morfizmasıdır.

Her $u \colon i \to j$ için $s_j \circ D(u) = s_i$ olacak biçimde $s_i \colon D(i) \to S$ morfizmaları olan bir $S$ nesnesine de bu **diyagram üzerinde kokoni** (cocone over a diagram) denir.
:::

::: lean def:lim-cone
:::

$D$ üzerindeki koniler ve morfizmaları, $\mathcal{C}$'nin bileşkesiyle bir kategori oluşturur. Bir $D \colon J \to \mathcal{C}$ diyagramı üzerinde bir koni, $D^{\mathrm{op}} \colon J^{\mathrm{op}} \to \mathcal{C}^{\mathrm{op}}$ diyagramı üzerinde bir kokonidir.

Tepe nesnesi $T$ olan bir koni bir doğal dönüşümdür. $\Delta T \colon J \to \mathcal{C}$, $\Delta T(i) = T$ ve $\Delta T(u) = 1_T$ olan sabit funktör olsun. Bir $t \colon \Delta T \Rightarrow D$ doğal dönüşümünün bileşenleri $t_i \colon T \to D(i)$'dir ve $u \colon i \to j$ için karesi $D(u) \circ t_i = t_j \circ 1_T$ olur. Bu, bir koninin koşuludur.

## Limitler

::: definition def:lim-limit (Limit ve kolimit)
$D \colon J \to \mathcal{C}$ bir diyagram olsun. $D$ üzerindeki bir $(L, p)$ konisi için, $D$ üzerindeki her $(T, t)$ konisine karşılık $J$'nin her $i$ nesnesinde $p_i \circ u = t_i$ olan tek bir $u \colon T \to L$ morfizması varsa, $(L, p)$ konisine bu **diyagramın limiti** (limit of a diagram) denir. Bir $(S, s)$ kokonisi için, her $(T, t)$ kokonisine karşılık her $i$'de $v \circ s_i = t_i$ olan tek bir $v \colon S \to T$ varsa, $(S, s)$ kokonisine bu **diyagramın kolimiti** (colimit of a diagram) denir.
:::

::: lean def:lim-limit
:::

Yani bir limit, $D$ üzerindeki konilerin kategorisinin bir son nesnesidir; bir kolimit ise kokonilerin kategorisinin bir başlangıç nesnesidir. Bir limitin tepe nesnesine $\lim D$, bir kolimitin tepe nesnesine $\operatorname{colim} D$ yazarız. $p_i$ morfizmaları limitin izdüşümleridir, $s_i$ morfizmaları da kolimitin içermeleridir; bunlar kümeler arasındaki izdüşümler ya da içermeler olmasa bile böyle adlandırılır. @fig:lim-cone içindeki resim, kospan biçimi için bir koniyi, bir limiti ve çarpanlara ayırmayı çizer.

::: figure fig:lim-cone {fig=f6-lim-cone width=0.7}
$\bullet \to \bullet \leftarrow \bullet$ biçimindeki bir diyagram üzerinde bir koni ve onun çarpanlara ayrılması. Diyagram $f \colon X \to Z \leftarrow Y \colon g$'dir. Tepe nesnesi $T$ olan bir koninin $X$, $Y$ ve $Z$'ye bacakları vardır ve üçgenler değişmelidir. $Z$'ye giden bacak $f \circ t_X = g \circ t_Y$'dir. Bu yüzden çizim $T$ için onu atlar ve $L$ için $p_Z$'yi soluk çizer. Her koni, kesikli çizilen tek bir fonksiyonla $L$ limitinden geçer. Program $X = \{0, 1, 2, 3\}$, $Y = \{0, 1, 2\}$, $Z = \{0, 1\}$ kümelerini ve mod $2$ kalanlar olan $f$ ile $g$'yi alır. $L$'yi uyumlu $(x, y, z)$ aileleri olarak hesaplar, bunlardan $6$ tane bulur ve en çok iki elemanlı tepe nesnesi olan $43$ koninin her birinin $L$'den tek bir fonksiyonla geçtiğini kontrol eder.
:::

Önceki kısımlar @def:lim-limit tanımının özel durumlarıdır. Ayrık bir $(X_i)$ diyagramı üzerinde bir koni, koşulsuz bir $T \to X_i$ morfizmaları ailesidir. Bu yüzden bir limit bir çarpımdır (@def:lim-product). Paralel çift üzerinde bir koni, $f \circ t_0 = t_1$ ve $g \circ t_0 = t_1$ olan bir $t_0 \colon T \to X$, $t_1 \colon T \to Y$ çiftidir. Koniyi $t_0$ belirler ve $t_0$ için $f \circ t_0 = g \circ t_0$ olmalıdır, dolayısıyla bir limit bir eşitleyicidir (@def:lim-equalizer). Aynı biçimde bir kospanın limiti bir geri çekmedir ve boş diyagramın limiti bir son nesnedir. Bu biçimlerin kolimitleri koçarpımlar, koeşitleyiciler, ileri itmeler ve başlangıç nesneleridir.

::: theorem thm:lim-unique (Limitler tektir)
$(L, p)$ ve $(L', p')$, aynı $D$ diyagramının limitleri olsun. $p_i \circ m = p'_i$ eşitliğini her $i$ için sağlayan tek bir $m \colon L' \to L$ morfizması vardır ve $m$ bir izomorfizmadır. Aynısı iki kolimit için de geçerlidir.
:::

::: proof
İki limit, $D$ üzerindeki konilerin kategorisinin son nesneleridir. @prop:lim-terminal-unique gereğince tek bir $m \colon (L', p') \to (L, p)$ koni morfizması vardır ve bu bir koni izomorfizmasıdır. Tersi bir koni morfizmasıdır, dolayısıyla $\mathcal{C}$'de bir izomorfizmadır. Kolimitler için durum dual önermedir.
:::

::: lean thm:lim-unique
:::

Teorem iki limitin eşit olduğunu söylemez ve $L$ ile $L'$ arasında yalnızca bir izomorfizma olduğunu da söylemez. İzdüşümlere uyan bir izomorfizma olduğunu ve bunun tek olduğunu söyler. İki ya da daha çok elemanlı bir $X$ kümesinin $X \times X$ çarpımı için, iki koordinatın yerini değiştirmek izdüşümlere uymayan bir $X \times X$ izomorfizmasıdır.

## Temsil olarak limitler

Bölüm 4, bütün evrensel özellikler için teklik ispatını temsillerle bir kez daha verdi. Limitler bir örnektir. Bir $T$ nesnesi için $\operatorname{Cone}(T, D)$, tepe nesnesi $T$ olan $D$ üzerindeki konilerin kümesi olsun. Bir $h \colon T' \to T$ morfizması, bir $(T, t)$ konisini bacakları $t_i \circ h$ olan $(T', t \circ h)$ konisine gönderir. $\mathcal{C}$ yerel olarak küçükse bu, $\operatorname{Cone}(-, D)$'yi $\mathcal{C}$ üzerinde bir ön demet yapar.

::: proposition prop:lim-representation (Bir limit konileri temsil eder)
$\mathcal{C}$ yerel olarak küçük bir kategori ve $D \colon J \to \mathcal{C}$ bir diyagram olsun. Bir $(L, p)$ konisi, ancak ve ancak $\operatorname{Cone}(-, D)$ ön demetinin bir evrensel elemanı ise $D$'nin bir limitidir. O zaman $u \mapsto p \circ u$ fonksiyonları bir $\operatorname{Hom}(-, L) \cong \operatorname{Cone}(-, D)$ doğal izomorfizmasını oluşturur.
:::

::: proof
$\operatorname{Cone}(-, D)$'nin bir evrensel elemanı, her $t \in \operatorname{Cone}(T, D)$ elemanının tek bir $u \colon T \to L$ için $\operatorname{Cone}(u, D)(p) = p \circ u$ olduğu bir $L$ nesnesi ve bir $p \in \operatorname{Cone}(L, D)$ elemanıdır (@def:yon-universal-element). Bu, @def:lim-limit koşuludur. @prop:yon-universal gereğince bir evrensel eleman $u \mapsto p \circ u$ doğal izomorfizmasını verir.
:::

::: lean prop:lim-representation
:::

Bu önerme ile @thm:lim-unique teoremi, @thm:yon-unique teoreminin bir özel durumudur. Önerme ayrıca $\operatorname{Hom}(T, \lim D)$'nin tepe nesnesi $T$ olan konilerin kümesi olduğunu söyler. Bu anlamda limit, bütün konilerin nesnesidir.

## Kümelerin limitleri

$\mathsf{Set}$'te tepe nesnesi $\{\ast\}$ olan bir koni, her nesne için bir tane olmak üzere, her $u \colon i \to j$ için $D(u)(x_i) = x_j$ olan $x_i = t_i(\ast) \in D(i)$ elemanlarının bir ailesidir. Böyle bir aileye uyumlu aile diyelim. @prop:lim-representation gereğince bu aileler limitin elemanları olmalıdır.

::: proposition prop:lim-set (Kümelerin limitleri ve kolimitleri)
$D \colon J \to \mathsf{Set}$ bir diyagram olsun ve $J$ küçük olsun.

1. Uyumlu $(x_i) \in \prod_i D(i)$ ailelerinin $L$ kümesi, $p_i(x) = x_i$ izdüşümleriyle birlikte $D$'nin bir limitidir.
2. $\sim$, her $u \colon i \to j$ ve $x \in D(i)$ için $(i, x) \sim (j, D(u)(x))$ ile üretilen, $\coprod_i D(i)$ ayrık birleşimi üzerindeki denklik bağıntısı olsun. $s_i(x) = [(i, x)]$ ile birlikte $\coprod_i D(i) / {\sim}$ bölüm kümesi, $D$'nin bir kolimitidir.
:::

::: proof
1. Her $p_i$ bir fonksiyondur ve $D(u) \circ p_i = p_j$ uyumluluk koşuludur, dolayısıyla $(L, p)$ bir konidir. $(T, t)$ bir koni olsun. $\tau \in T$ için $(t_i(\tau))_i$ ailesi uyumludur, çünkü $D(u)(t_i(\tau)) = t_j(\tau)$. Demek ki $m(\tau) = (t_i(\tau))_i$, $p_i \circ m = t_i$ olan bir $T \to L$ fonksiyonudur. Bu eşitlikler $m(\tau)$'nun her koordinatını belirlediği için tek fonksiyon odur.
2. $s_i$ fonksiyonları bir kokoni oluşturur, çünkü $(i, x) \sim (j, D(u)(x))$. $(T, t)$ bir kokoni olsun. $(i, x)$ ve $(j, y)$ çiftleri üzerinde $t_i(x) = t_j(y)$ bağıntısı bir denklik bağıntısıdır ve üreten çiftleri içerir, çünkü $t_j(D(u)(x)) = t_i(x)$. Dolayısıyla $v([(i, x)]) = t_i(x)$ iyi tanımlıdır ve $v \circ s_i = t_i$ olur. Her sınıf bir $s_i(x)$ olduğundan böyle tek fonksiyon odur.
:::

::: lean prop:lim-set
:::

Bir kospan için bu, @ex:lim-pullbacks örneğindeki lif çarpımını verir. Paralel bir çift için @ex:lim-equalizers ve @ex:lim-coequalizers örneklerindeki eşitleyiciyi ve koeşitleyiciyi verir.

## Sonlu kümelerin limitlerini hesaplamak

`finlim` paketi, sonlu kümelerin bir diyagramını, Bölüm 1'deki `fincat` paketinin sonlu bir kategorisinden bir funktör olarak saklar. $i$ nesnesindeki küme $\{0, \dots, n_i - 1\}$'dir ve her morfizmanın kendi fonksiyonunun tablosu vardır. `Limit` fonksiyonu uyumlu aileleri bir aramayla listeler. Bileşenleri nesne nesne, $0, 1, 2, \dots$ sırasıyla sabitler ve bileşeni sabitlenmiş nesneler arasındaki bir morfizmanın koşulu bozulur bozulmaz kısmi aileyi bırakır.

::: algorithm alg:lim-finset (Sonlu kümelerin sonlu bir diyagramının limiti)
1. $x_0, \dots, x_{k-1}$ sabit ve uyumlu iken $k$ nesnesindeki bileşeni doldurmak için:
2. | bütün bileşenler sabitse aileyi saklayın ve dönün
3. | $D(k)$ içindeki her $v$ için:
4. | | $x_k = v$ olsun
5. | | $i, j \le k$ ve $k \in \{i, j\}$ olan her $u \colon i \to j$ morfizması için $D(u)(x_i) = x_j$ ise:
6. | | | $k + 1$ nesnesindeki bileşeni doldurun
:::

::: lean alg:lim-finset
:::

```go file=examples/F6/finlim/finlim.go region=limit
var fill func(k int)
fill = func(k int) { // the entries x_0, ..., x_{k-1} are fixed and compatible
    if k == C.Objects {
        out = append(out, append([]int{}, x...))
        return
    }
    for v := 0; v < d.Size[k]; v++ {
        x[k] = v
        ok := true
        for f := range C.Src { // test each morphism between fixed objects
            i, j := C.Src[f], C.Tgt[f]
            if i <= k && j <= k && (i == k || j == k) && d.Map[f][x[i]] != x[j] {
                ok = false
                break
            }
        }
        if ok {
            fill(k + 1)
        }
    }
}
fill(0)
```

Her morfizma, iki ucundan sonrakinin bileşeni belirlendiğinde bir kez test edilir. Böylece arama, tam da @prop:lim-set önermesindeki uyumlu aileleri saklar. `Colimit` fonksiyonu, @prop:lim-set önermesindeki kolimiti, @sec:lim-equalizers kısmında `Coequalizer` fonksiyonunun yaptığı gibi birleştir-bul ile hesaplar.

Arama @prop:lim-set önermesini kullanır, dolayısıyla cevabının yine de @def:lim-limit tanımına göre kontrol edilmesi gerekir. `IsLimitCone` fonksiyonu bir $(L, p)$ konisi ve bir $t$ boyutu alır. Tepe nesnesi $\{0, \dots, t - 1\}$ olan her koniyi ve bu tepe nesnesinden $L$'ye giden her fonksiyonu listeler ve her koninin çarpanlara ayrılışlarını sayar.

::: algorithm alg:lim-check (Bir limit konisinin özelliğini kontrol edin)
1. tepe nesnesi $\{0, \dots, t - 1\}$ olan, $D$ üzerindeki her $q$ konisi için:
2. | her $i$ nesnesi için $p_i \circ u = q_i$ olan, tepe nesnesinden $L$'ye giden $u$ fonksiyonlarını sayın
3. | sayı $1$ değilse $(L, p)$'nin bir limit olmadığını bildirin
:::

::: lean alg:lim-check
:::

```go file=examples/F6/finlim/finlim.go region=check
for _, q := range d.Cones(t) {
    found := 0
    for _, u := range us { // count the maps u with p_i ∘ u = q_i for each i
        ok := true
        for i := range q {
            for a := range u {
                if p[i][u[a]] != q[i][a] {
                    ok = false
                }
            }
        }
        if ok {
            found++
        }
    }
    if found != 1 {
        return false, fmt.Sprintf("a cone factors in %d ways", found)
    }
}
```

Kontrol kapsamlıdır ve yavaştır: $n$ boyutlu bir limit için $n^t$ tane $u$ fonksiyonu vardır. Bu, formülün değil, tanımın bir testidir. `TestProductOfTwoAndThree` testi, boyutları $2$ ve $3$ olan kümelerin çarpımını hesaplar ve `IsLimitCone` bunu $3$'e kadar her tepe nesnesi boyutu için kabul eder. Bir çifti eksik bırakan $5$ elemanlı bir koniyi ve $(1, 1)$ çiftini tekrarlayan $6$ elemanlı bir koniyi reddeder. `TestPullback` testi, bir nokta üzerindeki çarpım olan $\{0, 1\} \to \{\ast\} \leftarrow \{0, 1, 2\}$ kospanı için $6$ aile bulur ve @fig:lim-pullback içindeki parite lif çarpımını $2$'ye kadar tepe nesnesi boyutları için kontrol eder.

## Kuleler ve zincirler

Kulelerin limitleri, eski nesnelerden yeni nesneler kurar. Bir $p$ asalı sabitleyin ve $n \ge 1$ için, $\mathbb{Z}/p^{n+1} \to \mathbb{Z}/p^n$ indirgeme homomorfizmalarıyla birlikte $D(n) = \mathbb{Z}/p^n$ olsun. @prop:lim-set gereğince $\mathsf{Set}$'teki limit, $x_n \in \mathbb{Z}/p^n$ ve $x_{n+1} \equiv x_n \pmod{p^n}$ olan $(x_n)$ dizilerinin kümesidir. @fig:lim-padic içindeki resim, $p = 2$ için kulenin ilk üç kümesini çizer.

::: figure fig:lim-padic {fig=f6-lim-padic width=0.7}
$\mathbb{Z}/8 \to \mathbb{Z}/4 \to \mathbb{Z}/2$ kulesi ve uyumlu bir aile. Her kalan sınıfından, bir sonraki sütundaki kalanına bir çizgi gider. Uyumlu bir aile, her sütundan, çizgilerle birbirine bağlı birer kalan sınıfı seçer. Vurgu renkli aile, ikili basamaklarının hepsi $1$ olan $-1$'in görüntüsü $(7, 3, 1)$'dir. Program kulenin, mod $8$ her kalan için bir tane olmak üzere tam olarak $8$ uyumlu ailesi olduğunu kontrol eder. $\mathbb{Z}/2^{10}$'a kadar olan kule için $-1$'in ailesinin $(2^n - 1)_n$ olduğunu kontrol eder.
:::

İndirgemeler halka homomorfizması olduğundan diziler terim terim toplanabilir ve çarpılabilir. Bu işlemlerle limit bir halkadır ve @sec:lim-preservation kısmı bunun $\mathsf{Ring}$'teki limit olduğunu gösterir. Uyumlu bir dizinin $c_0, c_1, \dots$ taban-$p$ basamakları vardır ve $x_n = c_0 + c_1 p + \dots + c_{n-1} p^{n-1}$ mod $p^n$ olur. Bunlar, N3'ün $\mathbb{Z}_p$ [[p-adic-number|p-adik tam sayılarının]] basamaklarıdır (@def:cmpl-p-adic-numbers); bu sayıların kısmi toplamları $x_n$'lerdir. Demek ki limit, hiçbir uzaklık kullanılmadan kurulmuş bir $\mathbb{Z}_p$ kopyasıdır. $-1$ tam sayısı, @fig:lim-padic içindeki gibi bütün basamakları $p - 1$ olan $x_n = p^n - 1$ ailesini verir. `TestTwoAdic` testi $\mathbb{Z}/64$'e kadar olan kulenin limitini hesaplar: $\mathbb{Z}/64$'ün her elemanı için bir tane olmak üzere $64$ ailesi vardır ve $-1$'in ailesi $(2^n - 1)_n$'dir.

Sonlu bir $D(N) \to \dots \to D(1)$ kulesinin limiti, ilk terimi $D(N)$'dir. Bütün $n$'lerin kulesinin limiti her $D(n)$'den büyüktür ve aslında sayılamazdır, çünkü her basamak dizisi bir aile verir.

Zincirlerin kolimitleri birleşimlerdir. $X_0 \subseteq X_1 \subseteq X_2 \subseteq \cdots$ kümeler olsun ve fonksiyonlar içermeler olsun. @prop:lim-set gereğince kolimit, her $x \in X_n$ elemanının $X_{n+1}$ içindeki kopyasıyla özdeşleştirildiği $X_n$ kümelerinin ayrık birleşimidir. Yani $s_n$ fonksiyonları içermeler olmak üzere $\bigcup_n X_n$ birleşimidir. `TestChainColimit` testi, $\{0\} \subseteq \{0, 1\} \subseteq \{0, 1, 2\}$ zincirinin kolimitini hesaplar ve $3$ sınıf bulur. @sec:lim-filtered kısmı bu kolimitleri gruplarda inceler.

::: check chk:lim-general
1. Tek morfizması $f \colon X \to Y$ olan $\mathsf{2}$ biçimindeki bir diyagram üzerinde koni nedir? $(X, 1_X, f)$'in bir limit olduğunu gösterin.
2. $\mathbb{Z}/9 \to \mathbb{Z}/3$ kulesinin $\mathsf{Set}$'teki limitini ve bütün $\mathbb{Z}/3^n$ kulesinde $5$ tam sayısının uyumlu ailesini bulun.
3. $J$'nin tek bir nesnesi olsun ve morfizmaları bir $G$ grubunun elemanları olsun; böylece bir $D \colon J \to \mathsf{Set}$ diyagramı, $G$'nin bir $X$ kümesi üzerindeki etkisidir. $\lim D$'nin sabit noktaların kümesi, $\operatorname{colim} D$'nin yörüngelerin kümesi olduğunu gösterin.
:::
