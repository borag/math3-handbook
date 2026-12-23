---
title: Monomorfizmalar ve epimorfizmalar
source: content/F6-category-theory/01-categories/05-cat-mono-epi.md
source_hash: "13c62590"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir fonksiyon, farklı noktaları farklı noktalara gönderiyorsa birebirdir. Bu tanım noktaları kullanır, oysa bir kategorinin nesnesinin noktaları olmak zorunda değildir. Bu kısım “birebir” ve “örten” kavramlarının yerine yalnızca oklar kullanan sadeleştirme yasalarını koyar. $\mathsf{Set}$ içinde yeni kavramlar eskileriyle aynıdır. Başka kategorilerde farklı olabilirler ve bu farklar her kategorinin neyi gördüğünü gösterir.

## Sadeleştirme

::: definition def:cat-mono-epi (Monomorfizma ve epimorfizma)
$\mathcal{C}$ bir kategori olsun.

1. Her $W$ nesnesi ve tüm $g, h \colon W \to X$ için $m \circ g = m \circ h$ ifadesi $g = h$ sonucunu veriyorsa, $m \colon X \to Y$ morfizmasına **monomorfizma** (monomorphism) denir.
2. Her $Z$ nesnesi ve tüm $g, h \colon Y \to Z$ için $g \circ e = h \circ e$ ifadesi $g = h$ sonucunu veriyorsa, $e \colon X \to Y$ morfizmasına **epimorfizma** (epimorphism) denir.
:::

::: lean def:cat-mono-epi
:::

$m$ için *mono* ya da *monik*, $e$ için *epi* ya da *epik* de deriz. Monomorfizma soldan, epimorfizma sağdan sadeleşir (@fig:cat-mono-epi).

::: figure fig:cat-mono-epi {fig=f6-cat-mono-epi width=0.9}
İki sadeleştirme yasası. Solda: $m \circ g = m \circ h$ ifadesi $g = h$ sonucunu veriyorsa $m$ bir monomorfizmadır. Sağda: $g \circ e = h \circ e$ ifadesi $g = h$ sonucunu veriyorsa $e$ bir epimorfizmadır. Program iki ve üç elemanlı kümeler arasındaki bütün dönüşümler için iki yasayı da kontrol eder ve birebir olmayan bir dönüşümün sadeleşmediğini gösterir.
:::

Her izomorfizma ikisidir de: $m \circ g = m \circ h$ ise soldan $m^{-1}$ ile bileşke alın. Bölüm sonundaki Lean alıştırması bunu Mathlib içinde ispatlar. Monomorfizmaların bileşkesi de monomorfizmadır, çünkü $(m' \circ m) \circ g = (m' \circ m) \circ h$ eşitliği $m \circ g = m \circ h$ verir, sonra $g = h$ gelir. $m' \circ m$ bir monomorfizma ise $m$ de monomorfizmadır.

Sonlu bir kategoride tanım sonlu bir testtir ve `fincat` bunu çalıştırır.

::: algorithm alg:cat-mono-epi (Bir morfizma monomorfizma mıdır?)
1. kaynakları aynı olan ve hedefi $m$'nin kaynağı olan her $g \neq h$ morfizma çifti için
2. | $m \circ g = m \circ h$ ise “monomorfizma değil” döndürün
3. “monomorfizma” döndürün
:::

::: lean alg:cat-mono-epi
:::

```go file=examples/F6/fincat/fincat.go region=mono
for g := range c.Src {
    for h := range c.Src {
        if g != h && c.Tgt[g] == c.Src[m] && c.Tgt[h] == c.Src[m] && c.Src[g] == c.Src[h] &&
            c.Comp[m][g] == c.Comp[m][h] {
            return false
        }
    }
}
```

Epimorfizma testi, bileşkelerin öbür tarafta alınması dışında aynıdır. İnce bir kategoride her morfizma hem mono hem epidir, çünkü uçları verilen en çok bir $g$ vardır. @ex:cat-finite içindeki paralel çiftte $u$ morfizması mono ve epidir ve tersi yoktur. $a^2 = 0$ olan $\{1, a, 0\}$ monoidinde $a$ elemanı ne mono ne de epidir, çünkü $a \circ a = a \circ 0$ ve $a \circ a = 0 \circ a$. `TestMonoEpiInAMonoid` testi bunu doğrular.

## Yapılı kümelerin kategorilerinde

Bir $X$ kümesinin bir noktası, tek noktalı bir kümeden $X$'e giden bir dönüşümdür. Başka kategorilerde bir nesne aynı işi görür ve o zaman monomorfizmalar birebirdir.

::: theorem thm:cat-mono-concrete (Monomorfizmalar birebir dönüşümlerdir)
$\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Ring}$, $\mathsf{Vect}_K$, $\mathsf{Mod}_R$ ve $\mathsf{Top}$ içinde bir morfizma, ancak ve ancak birebir ise monomorfizmadır.
:::

::: proof
$m \colon X \to Y$ birebir olsun ve $m \circ g = m \circ h$ olsun. O zaman her $w$ için $m(g(w)) = m(h(w))$ olur, yani $g(w) = h(w)$ ve $g = h$ dönüşüm olarak eşittir. Bu kategorilerin her birinde bir morfizma kendi dönüşümüyle belirlenir, bu yüzden $g = h$ morfizma olarak da eşittir.

Karşıtı için $m$ bir monomorfizma olsun ve $X$ içinde $x \neq x'$ olsun. Bir test nesnesi $T$ ve $x$ ile $x'$ elemanlarını seçen $g, h \colon T \to X$ morfizmalarını alın:

1. $\mathsf{Set}$ ve $\mathsf{Top}$ içinde $T$ tek noktalı bir küme ya da uzaydır, $g$ ve $h$ değerleri $x$ ve $x'$ olan sabit dönüşümlerdir;
2. $\mathsf{Grp}$ ve $\mathsf{Ab}$ içinde $T = \mathbb{Z}$, $g(n) = x^n$ ve $h(n) = x'^n$ olur; toplamsal gösterimde bunlar $nx$ ve $nx'$ diye yazılır;
3. $\mathsf{Ring}$ içinde $T = \mathbb{Z}[t]$ olur ve $g$ ile $h$, $x$ ve $x'$ noktalarında değerlendirme homomorfizmalarıdır (A4, @prop:pring-universal; hedef değişmeli olmadığında da ispat işler, çünkü $\mathbb{Z}$'nin görüntüsü her elemanla değişmelidir);
4. $\mathsf{Vect}_K$ ve $\mathsf{Mod}_R$ içinde $T$, $K$ ya da $R$ olur ve $g(\lambda) = \lambda x$, $h(\lambda) = \lambda x'$ alınır.

O zaman $g \neq h$ olur, dolayısıyla $m \circ g \neq m \circ h$. Bu iki dönüşüm $T$'nin üretecini $m(x)$ ve $m(x')$ noktalarına gönderir ve bu değerle belirlenirler. Demek ki $m(x) \neq m(x')$.
:::

::: lean thm:cat-mono-concrete
:::

Epimorfizmalar için böyle tek tip bir ispat yoktur ve cevaplar değişir. $\mathsf{Set}$ içinde epimorfizma örtendir: $e \colon X \to Y$ dönüşümü $y$ noktasını kaçırıyorsa, $y$'de $1$ ve başka her yerde $0$ olan $g \colon Y \to \{0, 1\}$ dönüşümü ile sabit $h = 0$ dönüşümü $g \circ e = h \circ e$ eşitliğini sağlar ama $g \neq h$ olur. Aynı fikir $\mathsf{Vect}_K$ içinde $Y \to Y / e(X)$ bölüm dönüşümü ve sıfır dönüşümüyle, $\mathsf{Ab}$ içinde de $Y \to Y/e(X)$ ile işler. $\mathsf{Top}$ içinde hedef $\{0, 1\}$ aşikâr topolojiyle donatılarak işler, çünkü aşikâr bir uzaya giden her dönüşüm süreklidir. $\mathsf{Ring}$ içinde işlemez.

::: theorem thm:cat-epi-ring (Z'den Q'ya içerme dönüşümü bir epimorfizmadır)
$\mathsf{Ring}$ içinde $i \colon \mathbb{Z} \to \mathbb{Q}$ içerme dönüşümü bir monomorfizma ve bir epimorfizmadır ve izomorfizma değildir.
:::

::: proof
İçerme dönüşümü birebirdir, bu yüzden @thm:cat-mono-concrete gereğince monomorfizmadır. Örten olmadığı için ters fonksiyonu yoktur ve izomorfizma değildir.

$f \circ i = g \circ i$ olan $f, g \colon \mathbb{Q} \to R$ halka homomorfizmaları alın; yani $f$ ve $g$, $\mathbb{Z}$ üzerinde aynıdır. $n \neq 0$ bir tam sayı olsun. O zaman $f(n) f(1/n) = f(n \cdot 1/n) = f(1) = 1$ olur ve $n$ ile $1/n$, $\mathbb{Q}$ içinde değişmeli olduğu için $f(1/n) f(n) = 1$ de aynı biçimde gelir. Böylece $f(n)$, $R$ içinde tersinirdir ve tersi $f(1/n)$'dir; bu, $R$ değişmeli olmadığında da geçerlidir. Aynısı $g$ için de geçerlidir ve $f(n) = g(n)$ olur. Bir elemanın tek tersi vardır, bu yüzden $f(1/n) = g(1/n)$. O zaman her $m$ ve $n \neq 0$ için şu eşitlik geçerlidir:
$$ f(m/n) = f(m) f(n)^{-1} = g(m) g(n)^{-1} = g(m/n) $$
Yani $f = g$. @fig:cat-z-to-q bu savın iki yarısını çizer.
:::

::: lean thm:cat-epi-ring
:::

::: figure fig:cat-z-to-q {fig=f6-cat-z-to-q width=0.9}
$\mathbb{Z} \to \mathbb{Q}$ dönüşümünün neden bir halka epimorfizması olduğu. Solda: $\mathbb{Q}$'dan çıkan $f$ ve $g$, $i$ içerme dönüşümünden sonra aynıdır. Sağda: $3/4$ noktasındaki değer, $3$ ve $4$ noktalarındaki değerlerle belirlenir: $f(3/4) = f(3) f(4)^{-1}$. Program bu formülü, $q \mapsto (q, q)$ ile $\mathbb{Q} \times \mathbb{Q}$ içine giden homomorfizma için küçük kesirler üzerinde kontrol eder.
:::

Aynı ispat, bir $R$ tamlık bölgesinin her $S^{-1}R$ kesirler halkasının $R$'den bir epimorfizma aldığını gösterir (A4, @def:idom-ring-of-fractions). Topolojide yoğun bir alt küme, $\mathbb{Q}$ içindeki $\mathbb{Z}$'nin işini görür. Hausdorff uzaylarının ve sürekli dönüşümlerin kategorisini $\mathsf{Haus}$ ile gösterelim.

::: proposition prop:cat-epi-hausdorff (Yoğun görüntü bir epimorfizma verir)
$\mathsf{Haus}$ içinde, görüntüsü $Y$ içinde yoğun olan sürekli bir $e \colon X \to Y$ dönüşümü bir epimorfizmadır. Dolayısıyla $\mathbb{Q} \to \mathbb{R}$ içerme dönüşümü $\mathsf{Haus}$ içinde bir epimorfizmadır ve örten değildir.
:::

::: proof
$Z$ Hausdorff olmak üzere $g, h \colon Y \to Z$ ve $g \circ e = h \circ e$ olsun. $E = \{y : g(y) = h(y)\}$ alın. $y \notin E$ ise $g(y) \neq h(y)$ noktalarının ayrık $U$ ve $V$ açık komşulukları vardır. $W = g^{-1}(U) \cap h^{-1}(V)$ kümesi açıktır, $y$'yi içerir ve $E$ ile kesişmez. Yani $E$ kapalıdır. $E$, yoğun olan $e(X)$'i içerir, bu yüzden $E = Y$ ve $g = h$ olur.
:::

::: lean prop:cat-epi-hausdorff
:::

$\mathsf{Top}$ içinde aynı $\mathbb{Q} \to \mathbb{R}$ içerme dönüşümü, yukarıdaki aşikâr $\{0, 1\}$ uzayı yüzünden bir epimorfizma değildir. Bir morfizmanın epi olup olmadığı kategoriye bağlıdır. Daha küçük bir kategoride daha az test oku $g$, $h$ vardır, bu yüzden sadeleştirme daha kolaydır.

Gruplar için cevap yine “örten”dir ama ispat yeni bir fikir ister, çünkü bir alt grup normal olmak zorunda değildir ve $H/K$ bir grup olmak zorunda değildir.

::: theorem thm:cat-epi-grp (Grupların epimorfizmaları örtendir)
$\mathsf{Grp}$ içinde bir morfizma, ancak ve ancak örten ise epimorfizmadır.
:::

::: proof
Örten bir homomorfizma, $\mathsf{Set}$ içindeki gibi sağdan sadeleşir. Karşıtı için $f \colon G \to H$ bir homomorfizma olsun ve görüntüsü $K = f(G)$, $H$'nin tamamı olmasın. $H$'den çıkan, $K$ üzerinde aynı olan ama birbirinden farklı iki $g_1, g_2$ homomorfizması kuracağız [@linderholm1970].

$X$, $K$'nin $H$ içindeki $yK$ sol yan kümelerinin kümesi ile yeni bir $\infty$ noktasının birleşimi olsun. $\operatorname{Sym}(X)$, $X$'in birebir örten dönüşümlerinin grubu olsun. $g_1 \colon H \to \operatorname{Sym}(X)$ dönüşümünü $g_1(h)(yK) = hyK$ ve $g_1(h)(\infty) = \infty$ ile tanımlayın. Bu, $H$'nin kendi yan kümeleri üzerindeki etkisidir, bu yüzden $g_1$ bir homomorfizmadır. $\sigma \in \operatorname{Sym}(X)$, $K$ yan kümesi ile $\infty$ noktasının yerlerini değiştirsin ve öbür noktaları sabit bıraksın. $g_2(h) = \sigma \, g_1(h) \, \sigma^{-1}$ olsun. Bir homomorfizmanın eşleniği yine bir homomorfizmadır.

$k \in K$ için $g_1(k)$ birebir örten dönüşümü $K$'yi ve $\infty$'u sabit bırakır ve öbür yan kümeleri kendi aralarında eşler. Bu yüzden $\sigma$ ile değişmelidir ve $g_2(k) = g_1(k)$ olur. Dolayısıyla $g_1 \circ f = g_2 \circ f$.

$h \notin K$ olan bir $h \in H$ alın. O zaman $hK \neq K$, yani $\sigma$, $hK$'yi sabit bırakır ve şu geçerlidir:
$$ g_2(h)(\infty) = \sigma(g_1(h)(K)) = \sigma(hK) = hK \neq \infty = g_1(h)(\infty) . $$
Böylece $g_1 \neq g_2$ ve $f$ bir epimorfizma değildir.
:::

::: lean thm:cat-epi-grp
:::

## Parçalanan monomorfizmalar ve parçalanan epimorfizmalar

Sol tersi olan bir fonksiyon birebirdir, sağ tersi olan bir fonksiyon örtendir. Bu olguların ok biçimleri mono ve epiden daha güçlüdür.

::: definition def:cat-split (Parçalanan monomorfizma ve parçalanan epimorfizma)
$r \circ m = 1_X$ olacak biçimde bir $r \colon Y \to X$ varsa $m \colon X \to Y$ morfizmasına **parçalanan monomorfizma** (split monomorphism) denir. O zaman $r$, $m$'nin bir *retraksiyonu*dur. $e \circ s = 1_Y$ olacak biçimde bir $s \colon Y \to X$ varsa $e \colon X \to Y$ morfizmasına **parçalanan epimorfizma** (split epimorphism) denir. O zaman $s$, $e$'nin bir *kesiti*dir.
:::

::: lean def:cat-split
:::

Parçalanan bir monomorfizma bir monomorfizmadır: $m \circ g = m \circ h$ ifadesinin iki yanını $r$ ile bileşke alırsak $g = h$ buluruz. Aynı biçimde parçalanan bir epimorfizma bir epimorfizmadır. Tanımda $r$, kesiti $m$ olan parçalanan bir epimorfizmadır. `fincat` içindeki `Retraction` ve `Section` fonksiyonları $r$ ya da $s$ için ters yöndeki hom-kümesini tarar.

::: example ex:cat-split (Parçalanmak ve parçalanamamak)
1. $\mathsf{Vect}_K$ içinde her monomorfizma ve her epimorfizma parçalanır. Birebir doğrusal bir $m \colon V \to W$ dönüşümünün retraksiyonu vardır: $m(V)$'nin bir tabanını $W$'nin bir tabanına genişletin ve yeni taban vektörlerini $0$'a gönderin.
2. $\mathsf{Ab}$ içinde $\mathbb{Z} \to \mathbb{Z}$, $n \mapsto 2n$ dönüşümü parçalanmayan bir monomorfizmadır. Bir $r$ retraksiyonu $1 = r(2) = 2r(1)$ verirdi ve $1$ çift sayı değildir.
3. $\mathsf{Ab}$ içinde $\mathbb{Z} \to \mathbb{Z}/2$ bölüm dönüşümü parçalanmayan bir epimorfizmadır. Bir kesit $\mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması olurdu ve tek homomorfizma $0$'dır.
4. $\mathsf{Top}$ içinde $S^1$ çemberinden kapalı $D^2$ diskine içerme dönüşümü bir monomorfizmadır. Parçalanmaz: $D^2 \to S^1$ retraksiyonu yoktur. Bu, Brouwer sabit nokta teoreminin arkasındaki teoremdir ve ispatı cebirsel topoloji ister.
:::

$\mathsf{Set}$ içinde parçalanma, seçimle ilgili bir önermedir.

::: proposition prop:cat-split-choice (Set içinde parçalanma)
$\mathsf{Set}$ içinde kaynağı boş olmayan her birebir fonksiyon, parçalanan bir monomorfizmadır. “Her örten fonksiyon parçalanan bir epimorfizmadır” önermesi seçim aksiyomuna denktir.
:::

::: proof
$m \colon X \to Y$ birebir olsun ve $x_0 \in X$ seçin. $y$ görüntüde ise $r(y)$'yi $m(x) = y$ olan tek $x$ olarak, değilse $x_0$ olarak tanımlayın. O zaman $r \circ m = 1_X$ olur.

Seçim aksiyomunu (F3, @def:zfc-choice) kabul edin ve $e \colon X \to Y$ örten olsun. $e^{-1}(y)$ lifleri, boş olmayan kümelerden oluşan bir küme oluşturur. Bir seçim fonksiyonu $s(y) \in e^{-1}(y)$ seçer ve o zaman $e \circ s = 1_Y$ olur. Tersine, $\mathcal{F}$ boş olmayan kümelerden oluşan bir küme olsun. $X = \{(A, a) : A \in \mathcal{F}, a \in A\}$ ve $e(A, a) = A$ alın. O zaman $e \colon X \to \mathcal{F}$ örtendir. Bir $s$ kesiti için $s(A) = (A, a)$ ve $a \in A$ olur ve $A \mapsto a$ bir seçim fonksiyonudur.
:::

::: lean prop:cat-split-choice
:::

Monomorfizmalar için istisna boş kümedir: $\varnothing \to \{0\}$ dönüşümü birebirdir ama $\{0\} \to \varnothing$ dönüşümü yoktur.

## Mono ve parçalanan epi birlikte

@thm:cat-epi-ring, mono ve epinin bir izomorfizma vermediğini gösterir. Bunlardan birinin parçalanması yeter.

::: theorem thm:cat-split-iso (Mono olan parçalanan bir epimorfizma bir izomorfizmadır)
$f \colon X \to Y$ bir monomorfizma ve parçalanan bir epimorfizma olsun. O zaman $f$ bir izomorfizmadır. Aynı biçimde, parçalanan bir monomorfizma olan bir epimorfizma da bir izomorfizmadır.
:::

::: proof
$s$ bir kesit olsun, yani $f \circ s = 1_Y$. O zaman şu eşitlik geçerlidir:
$$ f \circ (s \circ f) = (f \circ s) \circ f = f = f \circ 1_X . $$
$f$ bir monomorfizma olduğu için $s \circ f = 1_X$. Demek ki $s$, $f$'nin tersidir. İkinci önermenin ispatı, her bileşke ters çevrilerek aynıdır.
:::

::: lean thm:cat-split-iso
:::

İspatın son cümlesi, konusu @sec:cat-constructions olan dualitenin ilk örneğidir.

::: pitfall pit:cat-epi-not-surjective (Epi, örten demek değildir)
“Epimorfizma” ve “örten”, $\mathsf{Set}$, $\mathsf{Grp}$, $\mathsf{Ab}$, $\mathsf{Vect}_K$ ve $\mathsf{Top}$ içinde aynıdır, $\mathsf{Ring}$ ve $\mathsf{Haus}$ içinde farklıdır. Bir epimorfizmanın örten olduğunu varsaymayın ve hem mono hem epi olan bir morfizmanın tersi olduğunu varsaymayın. Kategoriyi kontrol edin.
:::

::: check chk:cat-mono-epi
1. $12$'nin bölenlerinin kategorisinde $2 \to 4$ morfizması bir monomorfizma mıdır? Epimorfizma mıdır? Parçalanır mı?
2. $\mathbb{Z} \to \mathbb{Z}[\tfrac12]$ içerme dönüşümü $\mathsf{Ring}$ içinde bir epimorfizma mıdır?
3. $\mathsf{Set}$ içinde parçalanmayan bir monomorfizma verin.
:::
