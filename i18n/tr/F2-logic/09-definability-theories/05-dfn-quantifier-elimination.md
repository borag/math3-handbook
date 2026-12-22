---
title: Niceleyici eleme
source: content/F2-logic/09-definability-theories/05-dfn-quantifier-elimination.md
source_hash: "9602e8bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Niceleyicisi olmayan bir formülü anlamak kolaydır: doğruluğu yalnızca serbest değişkenleri hakkındaki atomik olgulara bağlıdır. Bazı teorilerde her formül, niceleyicisi olmayan bir formüle denktir. Bu kısım, bunu bir algoritmayla $\mathrm{DLO}$ için ispatlar ve üç sonuç çıkarır.

## Tanım

::: definition def:dfn-quantifier-elimination (Niceleyici eleme)
$\mathcal{L}$ dilindeki bir $T$ teorisi için şu koşul sağlanıyorsa, $T$ teorisinde **niceleyici eleme** (quantifier elimination) vardır: her $\varphi(x_1, \dots, x_n)$ formülü için, niceleyicisi olmayan ve aşağıdaki bağıntıyı sağlayan bir $\psi(x_1, \dots, x_n)$ formülü vardır:
$$
T \models \forall x_1 \, \cdots \, \forall x_n \, (\varphi \leftrightarrow \psi) .
$$
:::

$\varphi$ bir cümleyse $\psi$, niceleyicisi olmayan bir cümledir. $\mathcal{L}$ dilinde sabit sembolü yoksa tek atomik cümle $\bot$ olur. Bu durumda $\psi$, $\bot$ ya da $\neg \bot$ ile denktir. Sonraki lemma, niceleyici elemeyi her seferinde tek bir niceleyiciye indirger. Bir atomik formüle ya da bir atomik formülün değillemesine *literal* denir.

::: lemma lem:dfn-qe-one (Tek niceleyici yeter)
$T$ bir teori olsun. $\exists y \, \psi$, $\psi$'nin literallerin bir tümel evetlemesi olduğu herhangi bir formül olsun. Serbest değişkenlerin her değeri için $T \models \exists y \, \psi \leftrightarrow \chi$ olacak biçimde, niceleyicisi olmayan ve serbest değişkenleri $\exists y \, \psi$ formülünün serbest değişkenleri arasında bulunan bir $\chi$ formülü her zaman varsa, $T$ teorisinde niceleyici eleme vardır.
:::

::: proof
$\varphi$ formülü üzerinde tümevarım yapalım. Atomik bir formülün niceleyicisi yoktur. $\varphi$ ve $\varphi'$, niceleyicisiz $\psi$ ve $\psi'$ formüllerine denkse, $\neg \varphi$ ve $(\varphi \circ \varphi')$ formülleri sırasıyla $\neg \psi$ ve $(\psi \circ \psi')$ formüllerine denktir. $\forall y \, \varphi$ formülü $\neg \exists y \, \neg \varphi$ formülüne denktir, bu yüzden $\exists y \, \varphi$ durumunu ele almak yeter. Tümevarım hipoteziyle $\varphi$, niceleyicisiz bir $\psi$ formülüne denktir. $\psi$ formülünün atomik formüllerini önerme değişkenleri olarak okuyalım. @thm:bool-normal-form gereğince $\psi$, literallerin tümel evetlemelerinden oluşan bir $\delta_1 \vee \dots \vee \delta_r$ tikel evetlemesine denktir. $\exists y$ niceleyicisi $\vee$ üzerine dağılır, bu yüzden $\exists y \, \varphi$ formülü $\exists y \, \delta_1 \vee \dots \vee \exists y \, \delta_r$ formülüne denktir ve hipotez her $\exists y \, \delta_i$ için geçerlidir.
:::

## Yoğun doğrusal sıralamalar

::: theorem thm:dfn-dlo-qe (DLO niceleyici eleme özelliğine sahiptir)
$\mathrm{DLO}$ teorisinde niceleyici eleme vardır.
:::

::: proof
@lem:dfn-qe-one lemmasının hipotezini kontrol edelim. $\psi$, $y, x_1, \dots, x_n$ değişkenlerindeki literallerin bir tümel evetlemesi olsun. Doğrusal bir sıralamada $\neg (u < v)$ formülü $(v < u \vee u = v)$ formülüne, $\neg (u = v)$ formülü ise $(u < v \vee v < u)$ formülüne denktir. Bu değiştirmelerden ve dağılma özelliğinden sonra $\psi$, $u < v$ ve $u = v$ biçimindeki atomik formüllerin tümel evetlemelerinin bir tikel evetlemesidir. $\exists y$ yine $\vee$ üzerine dağılır, bu yüzden $\psi$'yi atomik formüllerin bir tümel evetlemesi alabiliriz. $y$ içermeyen bileşenler $\exists y$ niceleyicisinin kapsamının dışına alınabilir. Bu durumda:

- $y < y$ bir bileşense, $\exists y \, \psi$ formülü $\bot$ ile denktir. $y = y$ bileşeni atılabilir.
- $y = x_i$ ya da $x_i = y$ bir bileşense, $\exists y \, \psi$ formülü, niceleyicisi olmayan $\psi[x_i / y]$ formülüne denktir.
- Aksi hâlde $\psi$, iki $I, J$ indis kümesi için $\bigwedge_{i \in I} x_i < y \wedge \bigwedge_{j \in J} y < x_j$ biçimindedir.

Son durumda $\exists y \, \psi$ formülünün $\mathrm{DLO}$ içinde $\bigwedge_{i \in I, \, j \in J} x_i < x_j$ formülüne denk olduğunu öne sürüyoruz. $I$ ya da $J$ boşsa bu formül $\neg \bot$ olur. $y$ varsa, $x_i < y < x_j$ ifadesi geçişkenlikle $x_i < x_j$ verir. Tersine, her $i \in I$ ve $j \in J$ için $x_i < x_j$ olsun. $I$ ve $J$ ikisi de boş değilse, $x_i$ ($i \in I$) değerlerinin en büyüğünü ve $x_j$ ($j \in J$) değerlerinin en küçüğünü alalım. O zaman $x_i < x_j$ olur ve yoğunluk, bunların arasında bir $y$ verir. $J$ boşsa, en büyük eleman olmadığı için en büyük $x_i$ değerinin üstünde bir $y$ vardır. $I$ boşsa, en küçük eleman olmadığı için en küçük $x_j$ değerinin altında bir $y$ vardır. İkisi de boşsa herhangi bir eleman işe yarar.
:::

@fig:dfn-qe-step son durumu gösteriyor. İspat bir algoritmadır, çünkü her adım bir formülün sonlu bir yeniden yazımıdır.

::: figure fig:dfn-qe-step {fig=f2-dfn-qe-step width=0.95}
Yoğun bir sıralamada bir niceleyicinin kaldırılması: $\exists y \, (x_1 < y \wedge x_2 < y \wedge y < x_3 \wedge y < x_4)$. Alt sınırlar $x_1, x_2$ hepsi üst sınırlar $x_3, x_4$ değerlerinin altında olmalıdır. O zaman yoğunluk, en büyük alt sınırla en küçük üst sınır arasındaki boşluğa bir $y$ noktası koyar. Böylece formül, $i \in \{1, 2\}$ ve $j \in \{3, 4\}$ için $x_i < x_j$ biçimindeki dört koşula denktir.
:::

::: algorithm alg:dfn-dlo-qe (Yoğun sıralamalar için niceleyici eleme)
Girdi: $\{<\}$ dilinde bir $\varphi$ formülü. Çıktı: niceleyicisi olmayan, serbest değişkenleri $\varphi$ formülünün serbest değişkenleri arasında bulunan ve $\mathrm{DLO}$ teorisinin her modelinde $\varphi$ formülüne denk olan bir formül.

1. $\varphi$ atomik ya da $\bot$ ise $\varphi$ formülünü döndürün. $\varphi$, $\neg \varphi_1$ ya da $(\varphi_1 \circ \varphi_2)$ biçimindeyse algoritmayı parçalara uygulayın
2. $\varphi$, $\forall y \, \varphi_1$ biçimindeyse 3. adımı $\exists y \, \neg \varphi_1$ formülüne uygulayın ve sonucun değillemesini döndürün
3. $\varphi$, $\exists y \, \varphi_1$ biçimindeyse algoritmayı $\varphi_1$ formülüne uygulayın ve sonucu, $u < v$ ve $u = v$ biçimindeki atomik formüllerin tümel evetlemelerinin bir tikel evetlemesi olarak yazın
4. Her tümel evetlemede: $y < y$ varsa tümel evetlemeyi atın. Her $y = y$ bileşenini atın. $x \neq y$ olmak üzere $y = x$ ya da $x = y$ varsa her yerde $y$ yerine $x$ koyun. Aksi hâlde $y$ içeren bileşenleri, her $u < y$ bileşeni ve her $y < w$ bileşeni için $u < w$ ile değiştirin
5. Tümel evetlemelerin tikel evetlemesini döndürün. Hiçbiri kalmadıysa $\bot$ döndürün
:::

examples/F2/efgame içindeki `Eliminate` fonksiyonu algoritmayı uygular. Bir tümel evetleme için 4. adımı şöyledir:

```go file=examples/F2/efgame/qe.go region=exists
var rest conj
var below, above []string // the y with y < x, and the z with x < z
for _, a := range c {
    switch {
    case a.U == x && a.V == x:
        if a.Less { // x < x is false
            return nil, false
        }
    case !a.Less && (a.U == x || a.V == x): // x = y: put y for x everywhere
        y := a.U
        if y == x {
            y = a.V
        }
        return substitute(c, x, y)
    case a.Less && a.V == x:
        below = append(below, a.U)
    case a.Less && a.U == x:
        above = append(above, a.V)
    default:
        rest = append(rest, a)
    }
}
// some x lies above each y and below each z exactly when each y lies below each z
for _, y := range below {
    for _, z := range above {
        rest = append(rest, atom{true, y, z})
    }
}
return clean(rest)
```

::: example ex:dfn-qe-run (İki eleme)
$\exists z \, (x < z \wedge z < y)$ formülünde tümel evetlemede $x$, $z$'nin altında ve $y$ onun üstündedir, bu yüzden 4. adım $x < y$ verir. Yoğun bir sıralamada $x$ ile $y$ arasında bir nokta, ancak ve ancak $x < y$ ise vardır.

$\forall z \, (z < x \to z < y)$ formülü için 2. adım $\exists z \, \neg (z < x \to z < y)$ formülüne, yani $\exists z \, (z < x \wedge \neg (z < y))$ formülüne geçer. Değillenmiş atom $y < z \vee y = z$ olur, böylece iki tümel evetleme elde edilir. Birincisi, $z < x \wedge y < z$, $y < x$ verir. İkincisi, $z < x \wedge y = z$, $z$ yerine $y$ konunca $y < x$ verir. Çıktı $\neg (y < x)$ olur. Sözle: $x$'in altındaki bütün noktaların $y$'nin altında olması, $x \leq y$ olmasına denktir.
:::

Testler çıktıyı cümleler üzerinde ve en çok üç serbest değişkenli formüller üzerinde kontrol eder. Bir cümle için çıktıda değişken yoktur ve doğruluk değeri, cümlenin $(\mathbb{Q}, <)$ içindeki doğruluk değeridir. Bir formül için çıktı ile girdi, serbest değişkenlere $0, 1, 2, 3$ değerlerinin her atanışında $(\mathbb{Q}, <)$ içinde aynı değeri alır. Bu atamalar serbest değişkenlerin her sıralanışını verir ve @thm:dfn-automorphism gereğince bir formülün $(\mathbb{Q}, <)$ içindeki doğruluğu yalnızca bu sıralanışa bağlıdır.

## Üç sonuç

Birincisi, niceleyici eleme @prop:dfn-dlo-complete için bir algoritmayla ikinci bir ispat verir. $\{<\}$ dilindeki bir $\sigma$ cümlesi $\mathrm{DLO}$ içinde, $\bot$ üzerinden bağlaçlarla kurulmuş, niceleyicisiz bir cümleye denktir. Yani $\bot$ ya da $\neg \bot$ ile denktir ve $\mathrm{DLO} \models \sigma$ ya da $\mathrm{DLO} \models \neg \sigma$ olur. @alg:dfn-dlo-qe hangisinin olduğunu hesaplar.

İkincisi, $\mathbb{Q}$ içindeki tanımlanabilir alt kümeleri buluruz. $\mathbb{Q}$ içindeki bir *aralık*, $c, d \in \mathbb{Q} \cup \{-\infty, \infty\}$ olmak üzere $\{ x : c < x < d \}$ kümesidir.

::: proposition prop:dfn-dlo-definable (Rasyonel sayıların tanımlanabilir alt kümeleri)
$\mathbb{Q}$'nun bir alt kümesi, ancak ve ancak noktaların ve aralıkların sonlu bir birleşimi ise $(\mathbb{Q}, <)$ içinde parametrelerle tanımlanabilir.
:::

::: proof
Bir $c$ noktası $x = c$ ile, bir aralık ise sonsuz uç için olan bileşen atılarak $c < x \wedge x < d$ ile tanımlanır. Dolayısıyla noktaların ve aralıkların sonlu birleşimleri tanımlanabilir. Tersine, $\varphi(x, y_1, \dots, y_m)$ ve $b_1, \dots, b_m$ parametreleri $X$ kümesini tanımlasın. @thm:dfn-dlo-qe ve @prop:dfn-dlo-complete gereğince $\varphi$, $(\mathbb{Q}, <)$ içinde niceleyicisiz bir $\psi$ formülüne denktir. $\psi$'nin atomik formülleri $x$ ile bir $b_j$ değerini, iki parametreyi ya da $x$ ile kendisini karşılaştırır. Sıraya konmuş $c_1 < \dots < c_k$ parametreleri, @fig:dfn-intervals içinde görüldüğü gibi, $\mathbb{Q}$'yu $c_i$ noktalarına ve aralarındaki $k + 1$ aralığa böler. Bu parçaların her birinde $\psi$'nin her atomik formülünün doğruluk değeri sabittir, dolayısıyla $\psi$'nin de sabittir. Böylece $X$, bu parçalardan bazılarının birleşimidir.
:::

::: figure fig:dfn-intervals {fig=f2-dfn-intervals width=0.95}
$c_1 < c_2 < c_3$ parametreleri $\mathbb{Q}$'yu üç noktaya ve dört aralığa böler. $x$ değişkenini ve bu parametreleri kullanan niceleyicisiz bir formülün doğruluk değeri her parçada sabittir. Kalın çizilen küme $((x < c_1 \vee x = c_2) \vee c_3 < x)$ ile tanımlanır: ilk aralığın, $c_2$ noktasının ve son aralığın birleşimi.
:::

Üçüncüsü, yöntem başka teorilere de uygulanır. $\mathcal{L}_P = \{0, S, +, <\} \cup \{ \equiv_m : m \geq 2 \}$ olsun. Burada $x \equiv_m y$, $m$ sayısının $x$ ile $y$'nin farkını böldüğü anlamına gelir. $\mathfrak{P}$, bu işlemler ve bağıntılarla $\mathbb{N}$ olsun ve *Presburger aritmetiği* $\operatorname{Th}(\mathfrak{P})$ olsun. M. Presburger bunda niceleyici eleme olduğunu ispatladı [@presburger1929]. Bunu ispatsız veriyoruz. Bu modüler denklikler gereklidir: onlar olmadan $\exists y \, (x = y + y)$ formülünün niceleyicisiz bir denki yoktur.

Bir $X \subseteq \mathbb{N}$ kümesi, her $x \geq N$ için ancak ve ancak $x + p \in X$ ise $x \in X$ olacak biçimde $N$ ve $p \geq 1$ varsa, *bir noktadan sonra periyodiktir*.

::: proposition prop:dfn-presburger-periodic (Presburger aritmetiğinin tanımlanabilir kümeleri)
Bir $X \subseteq \mathbb{N}$ kümesi, ancak ve ancak bir noktadan sonra periyodik ise $(\mathbb{N}, +)$ içinde parametrelerle tanımlanabilir.
:::

::: proof
$(\mathbb{N}, +)$ yapısı $0$'ı $x + x = x$ ile, sıralamayı $\exists z \, (\neg (z = 0) \wedge x + z = y)$ ile, $1$ sayısını $0$'ın üstündeki en küçük eleman olarak ve $x \equiv_m y$ bağıntısını $\exists z \, (x = y + m z \vee y = x + m z)$ ile tanımlar. Burada $m z$, $m$ tane $z$ teriminin toplamıdır. Dolayısıyla $\mathfrak{P}$ ile aynı kümeleri tanımlar. $\mathfrak{P}$ için niceleyici eleme gereğince, parametrelerle $\varphi(x)$ ile tanımlanan bir $X$ kümesi, niceleyicisiz bir formülle tanımlanır. Bu formülün atomik formülleri, $k, k', c, c' \in \mathbb{N}$ olmak üzere $k x + c$ ve $k' x + c'$ terimlerini $=$, $<$ ya da $\equiv_m$ ile karşılaştırır. $=$ ya da $<$ ile yapılan bir karşılaştırmanın doğruluk değeri, $c + c'$ değerinden büyük $x$ için sabittir, çünkü $x$'in katsayısı büyük olan taraf kazanır. $\equiv_m$ ile yapılan bir karşılaştırma $m$ periyoduyla periyodiktir. İki küme $N$ ve $N'$ noktasından sonra $p$ ve $p'$ periyotlarıyla periyodikse, kesişimleri, birleşimleri ve tümleyenleri $\max(N, N')$ noktasından sonra $p p'$ periyoduyla periyodiktir. Böylece $X$ bir noktadan sonra periyodiktir.

Tersine, $X$ kümesi $N$ noktasından sonra $p$ periyoduyla periyodik olsun. O zaman $X$, sonlu $X \cap \{0, \dots, N + p - 1\}$ kümesinin ve $N \leq r < N + p$ olan her $r \in X$ için $\{ x \geq N : x \equiv_p r \}$ kümelerinin birleşimidir. Her sayı tanımlanabilir olduğundan her parça tanımlanabilir.
:::

::: lean prop:dfn-presburger-periodic
:::

Dolayısıyla kareler kümesi $(\mathbb{N}, +)$ içinde tanımlanamaz. Her $N$ sayısının ötesinde, ardışık iki $n^2$ ve $(n + 1)^2$ karesi arasındaki fark $2n + 1$'dir ve bu sınırsız büyür, bu yüzden hiçbir $p$ periyodu işe yaramaz. Çarpma, toplamadan tanımlanamaz. Bölüm 10 ve 11, çarpma eklenince tanımlanabilir kümelerin çok daha zengin olduğunu gösterir.

::: check chk:dfn-qe
1. $\mathrm{DLO}$ içinde $\exists y \, (y < x \wedge y < z)$ formülündeki niceleyiciyi kaldırın.
2. $\operatorname{Th}(\mathbb{Z}, <)$ teorisinde $\{<\}$ dilinde niceleyici eleme var mıdır? İpucu: $\exists z \, (x < z \wedge z < y)$ formülüne $(0, 1)$ ve $(0, 2)$ çiftlerinde bakın.
3. Çift sayılar kümesi $(\mathbb{N}, +)$ içinde tanımlanabilir mi? $2$'nin kuvvetleri kümesi tanımlanabilir mi?
:::
