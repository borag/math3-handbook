---
title: Çözümler
source: content/F6-category-theory/01-categories/solutions.md
source_hash: "4e02708d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:cat-opening
1. $\varphi(ab) = \varphi(a)\varphi(b) = (1\,2)(1\,2\,3)$. A3'teki gibi sağdan sola çarparsak $1 \mapsto 2 \mapsto 1$, $2 \mapsto 3 \mapsto 3$ ve $3 \mapsto 1 \mapsto 2$ buluruz, yani $\varphi(ab) = (2\,3)$.
2. $\mathbb{Z}/7$ içinde $\Phi(x^3 + 2x) = 27 + 6 = 33 = 5$.
3. $2 \vee 3 = 6$ ve $2 \le c$, $3 \le c$ koşullarını sağlayan $c$ değerleri $6$ ve $12$'dir. İkisi de $6 \le c$ koşulunu sağlar.
:::

::: answer chk:cat-definition
1. $\mathbb{Z}/3$'ün birim fonksiyonu. Bu bir homomorfizmadır, çünkü $a + b$'yi $a + b$'ye gönderir.
2. Ancak ve ancak $g \circ f = 1_X$ ise.
3. Hayır. Değerleri aynıdır ama hedefleri $\{0\}$ ve $\{0, 1\}$ farklıdır, bu yüzden farklı morfizmalardır.
:::

::: answer chk:cat-small
1. $1, 2, 4, 8$ bölenleri bir zincir oluşturur, bu yüzden her $d \le e$ çifti için $d \to e$ biçiminde bir morfizma vardır: $4 + 3 + 2 + 1 = 10$ morfizma.
2. $2$'den $0$'a bir morfizma vardır, boş $0 \times 2$ matrisi. $3 \times 2$ boyutunda bir matris $2$'den $3$'e gider.
3. Hayır. İki birimi ve $x \to y$ ile $y \to x$ morfizmaları vardır, yani $4$ morfizması vardır; $\mathsf{2}$'nin ise $3$ morfizması vardır. Bu kategorinin iki nesnesi izomorftur, $\mathsf{2}$'nin nesneleri ise değildir.
4. $1 \circ 1 = 1$ ve $1 \circ 0 = 0 \circ 1 = 0 \circ 0 = 0$.
:::

::: answer chk:cat-isomorphisms
1. $(\mathbb{Z}/6, \cdot)$ içindeki tersinir elemanlar: $1$ ve $5$, çünkü $5 \cdot 5 = 25 = 1$.
2. $\mathsf{Set}$ içinde evet: ters fonksiyonu $x \mapsto \sqrt[3]{x}$ olan birebir örten bir fonksiyondur. $\mathsf{Top}$ içinde evet: küpkök sürekli olduğundan dönüşüm bir homeomorfizmadır. $\mathsf{Vect}_{\mathbb{R}}$ içinde soru ortaya çıkmaz: dönüşüm doğrusal değildir, dolayısıyla bir morfizma değildir.
3. $f(n) = n + 1$ ve $g(n) = \max(n - 1, 0)$ olsun. O zaman $g \circ f = 1_{\mathbb{N}}$ olur, ama $(f \circ g)(0) = 1$.
:::

::: answer chk:cat-mono-epi
1. İnce bir kategoride her morfizma monomorfizma ve epimorfizmadır, bu yüzden $2 \to 4$ hem monomorfizma hem epimorfizmadır. Parçalanmaz: bir retraksiyon ya da kesit $4 \to 2$ morfizması olurdu ve $4$, $2$'yi bölmez.
2. Evet. @thm:cat-epi-ring ispatı işler: $\mathbb{Z}[\tfrac12]$'den çıkan bir $f$ halka homomorfizması için $f(1/2^k) = f(2)^{-k}$ olur, yani $f$, $\mathbb{Z}$ üzerindeki değerleriyle belirlenir.
3. $\varnothing \to \{0\}$ içerme dönüşümü.
:::

::: answer chk:cat-constructions
1. “$f \circ g$ bir epimorfizmadır, o halde $f$ bir epimorfizmadır.” Bu doğrudur: $a \circ f = b \circ f$ ise $a \circ f \circ g = b \circ f \circ g$ olur, yani $a = b$.
2. $3 \cdot 6 = 18$, $\mathsf{2}$'nin bir morfizması ile $\mathsf{3}$'ün bir morfizmasından oluşan her çift için bir tane.
3. $6$'nın bölenleri: $1$, $2$, $3$ ve $6$ nesneleri, her birinin $6$'ya giden bir morfizmasıyla.
:::

::: answer chk:cat-size
1. Evet. $\mathbb{R}$'nin açık kümeleri $\mathbb{R}$'nin kuvvet kümesinin elemanlarıdır, bu yüzden bir küme oluştururlar.
2. Evet. Her monoid $M$ için $\mathsf{B}M$'nin tek bir nesnesi vardır.
3. $V \to W$ doğrusal dönüşümleri, $V \to W$ fonksiyonları kümesinin bir alt kümesini oluşturur.
:::

## Alıştırmalar

::: solution exr:cat-divisors-of-6
$9$ morfizma vardır: $1, 2, 3, 6$'nın birimleri ile $1 \to 2$, $1 \to 3$, $1 \to 6$, $2 \to 6$, $3 \to 6$. Birim içermeyen bileşkeler şunlardır:
$$ (2 \to 6) \circ (1 \to 2) = (1 \to 6), \qquad (3 \to 6) \circ (1 \to 3) = (1 \to 6) . $$
Diğer bütün bileşkeler bir birim içerir ve birim yasalarıyla verilir. Köşeleri $1, 2, 3, 6$ olan kare değişmelidir. Olmak zorundadır, çünkü kategori incedir ve iki yol da $1 \to 6$ morfizmalarıdır.
:::

::: solution exr:cat-n-plus-isos
$\mathsf{B}M$'nin bir izomorfizması, $M$'nin tersinir bir elemanıdır. $(\mathbb{N}, +)$ içinde yalnızca $0$'ın tersi vardır, çünkü $m + n = 0$ ise $m = n = 0$ olur. $(\mathbb{Z}, +)$ içinde her eleman tersinirdir. $(\mathbb{Z}, \cdot)$ içinde yalnızca $1$ ve $-1$ tersinirdir. Demek ki yalnızca $\mathsf{B}(\mathbb{Z}, +)$ bir grupoittir.
:::

::: solution exr:cat-two-objects
Tek bileşkeler $\mathcal{C}(a, a)$ içinde ve $\mathcal{C}(b, b)$ içindedir ve her biri bileşke altında bir monoiddir. Tersine, iki monoid $M$ ve $N$, $\mathcal{C}(a, a) = M$ ve $\mathcal{C}(b, b) = N$ olan böyle bir kategori verir. Yani bu kategoriler monoid ikilileridir; her biri $\mathsf{B}M$ ve $\mathsf{B}N$ olarak yan yana çizilir. Bunlardan biri ancak ve ancak $M$ ve $N$ grup ise bir grupoittir. Ancak ve ancak $M$ ve $N$ aşikâr ise tam iki morfizması vardır ve o zaman $\{a, b\}$ üzerindeki ayrık kategoridir.
:::

::: solution exr:cat-opposite-poset
Karşıt kategorinin nesneleri aynıdır ve karşıt kategorinin bir $x \to y$ morfizması, $P$'nin bir $y \to x$ morfizmasıdır. Böyle bir morfizma ancak ve ancak $y \le x$, yani $x \ge y$ ise vardır. İki kategori de incedir, bu yüzden bileşkeler ve birimler örtüşür. $\mathsf{2}$'nin karşıt kategorisi, $1 < 0$ sıralamasının kategorisidir; bu, nesnelerin adları yer değiştirmiş olarak $\mathsf{2}$ ile aynı şekle sahiptir.
:::

::: solution exr:cat-one-sided-identity
$f = 1_X$ alın. Varsayım $e \circ 1_X = 1_X$ verir. $1_X$ için birim yasası $e \circ 1_X = e$ verir. Demek ki $e = 1_X$.
:::

::: solution exr:cat-left-right-inverse
$g = g \circ 1_Y = g \circ (f \circ h) = (g \circ f) \circ h = 1_X \circ h = h$. Böylece $g$, hem $g \circ f = 1_X$ hem de $f \circ g = 1_Y$ koşulunu sağlar ve $f$'nin bir tersidir.
:::

::: solution exr:cat-mono-ring
$m \colon A \to B$ birebir ise ve $m \circ g = m \circ h$ ise, her $w$ için $g(w) = h(w)$ olur, yani $g = h$. Tersine, $m$ bir monomorfizma olsun ve $A$ içinde $a \neq a'$ olsun. Polinom halkasının evrensel özelliğine (A4, @prop:pring-universal) göre $g(t) = a$ ve $h(t) = a'$ olan $g, h \colon \mathbb{Z}[t] \to A$ halka homomorfizmaları vardır ve $g \neq h$. $m(a) = m(a')$ olsaydı, $m \circ g$ ve $m \circ h$, $t$'yi aynı elemana gönderen $\mathbb{Z}[t] \to B$ halka homomorfizmaları olurdu. Aynı özelliğin teklik kısmına göre bunlar eşittir ve $m$ bir monomorfizma olduğundan $g = h$ olur, bu yanlıştır. Demek ki $m(a) \neq m(a')$. İspat, $\mathbb{Z}[t]$'den çıkan bir halka homomorfizmasının $t$'nin görüntüsüyle belirlendiğini ve her görüntünün ortaya çıkabileceğini kullanır. Bu, $A$ değişmeli olmadığında da geçerlidir, çünkü tam sayılar her elemanla değişmelidir.
:::

::: solution exr:cat-epi-set
$e \colon X \to Y$ örten ise ve $g \circ e = h \circ e$ ise, her $y$ bir $x$ için $e(x)$'tir, dolayısıyla $g(y) = g(e(x)) = h(e(x)) = h(y)$. $e$, $y_0$'ı kaçırıyorsa, $g \colon Y \to \{0, 1\}$ fonksiyonunu $y_0$'da $1$, başka yerde $0$ alacak biçimde seçin ve $h$ sabit $0$ fonksiyonu olsun. O zaman $g \circ e = h \circ e = 0$ olur, ama $g \neq h$. $\mathsf{FinSet}$ içinde, $X$ ve $Y$ sonlu olduğunda aynı ispat işler, çünkü $\{0, 1\}$ test nesnesi sonludur, dolayısıyla $g$ ve $h$ birer $\mathsf{FinSet}$ morfizmasıdır.
:::

::: solution exr:cat-gaussian
Örten bir halka homomorfizması, örten bir fonksiyon gibi sağdan sadeleşir. $\iota \colon \mathbb{Z} \to \mathbb{Z}[i]$ içerme dönüşümü için, $g$ $\mathbb{Z}[i]$'nin birim fonksiyonu olsun ve $h$ karmaşık eşlenik alma olsun: $h(a + bi) = a - bi$. İkisi de halka homomorfizmasıdır, $\mathbb{Z}$ üzerinde örtüşürler ve $g(i) \neq h(i)$. Demek ki $\iota$ bir epimorfizma değildir. $\mathbb{Z} \to \mathbb{Q}$ ile fark şudur: $1/n$, tersi olarak $n$ ile belirlenir; $i$ ise $\mathbb{Z}$ tarafından yalnızca $-1$'in bir karekökünün seçimi farkıyla belirlenir.
:::

::: solution exr:cat-split-ab
1. $e \colon V \to W$ örten ve doğrusal olsun. $W$'nin bir tabanını $(w_j)$ ve $e(v_j) = w_j$ olan $v_j$ vektörlerini seçin. $s(w_j) = v_j$ olan doğrusal dönüşüm $s$, $e \circ s = 1_W$ koşulunu sağlar, çünkü iki taraf bir taban üzerinde örtüşür.
2. İçerme dönüşümü birebirdir, bu yüzden bir monomorfizmadır. Bir retraksiyon, $r(1) = 1$ olan bir $r \colon \mathbb{Q} \to \mathbb{Z}$ homomorfizması olurdu. Ama $r(1) = 2^k r(1/2^k)$ her $k$ için $2^k$'ye bölünür, yani $r(1) = 0$.
3. $\mathbb{Z} \to \mathbb{Z}/2$ bölüm dönüşümü. Bir kesit, $s(1) \neq 0$ olan bir $s \colon \mathbb{Z}/2 \to \mathbb{Z}$ homomorfizması olurdu, ama $2s(1) = s(0) = 0$ olduğundan $s(1) = 0$ olur.
:::

::: solution exr:cat-fields-initial
Bir halka homomorfizması $\mathbb{Z} \to R$, $1$'i $1$'e göndermek zorundadır, bu yüzden $n$'yi $n \cdot 1$'e gönderir ve bu dönüşüm bir halka homomorfizmasıdır. Demek ki tek bir tane vardır ve $\mathbb{Z}$, $\mathsf{Ring}$ içinde başlangıç nesnesidir. Bir $F$ cisminin cisimler kategorisinde başlangıç nesnesi olduğunu varsayalım. O zaman $F \to \mathbb{Q}$ ve $F \to \mathbb{F}_2$ homomorfizmaları vardır. Cisim homomorfizması birebirdir ve $p \cdot 1 = 0$ eşitliği ancak ve ancak hedefte geçerli ise kaynakta geçerlidir. Bu yüzden $F$'nin karakteristiği hem $0$ hem $2$ olurdu, bu imkânsızdır. Karakteristiği $p$ olan cisimlerde asal cisim $\mathbb{F}_p$ başlangıç nesnesidir: her böyle cisim onun bir kopyasını içerir ve $\mathbb{F}_p$'den çıkan bir homomorfizma $1 \mapsto 1$ ile belirlenir.
:::

::: solution exr:cat-monoids-three
Tersinir elemanların grubunu $G$ ile gösterin.

1. $G$'nin $3$ elemanı vardır: $\mathbb{Z}/3$ grubu.
2. $G = \{1, a\}$ ve $a^2 = 1$ olur, $b$ tersinir değildir. O zaman $ab$ ve $ba$ tersinir değildir, yani $b$'ye eşittir ve $b^2 = b$. Bu, bir sıfır $b$ eklenmiş $\mathbb{Z}/2$'dir.
3. $G = \{1\}$ olur ve $\{a, b\}$ çarpım altında kapalıdır. O zaman $\{a, b\}$, mertebesi $2$ olan bir yarı gruptur. İzomorfizma farkıyla bunlardan beş tane vardır ve her biri $1$ eklenerek bir monoid verir. Bunlar şunlardır: $\mathbb{Z}/2$ grubu (kendi birimiyle, $1$ ile değil); $a^2 = a$, $b^2 = b$ ve $ab = ba = b$ olan zincir; $xy = x$ çarpımları; $xy = y$ çarpımları; ve $a^2 = ab = ba = b^2 = b$ olan sıfır yarı grubu.

Durum 2 ve 3'te $ab = 1$ olamaz, çünkü o zaman $a$ tersinir olurdu: sonlu bir monoidde tek yanlı tersi olan bir eleman tersinirdir. $G = \{1, a\}$ olan durum 2'de $b^2$ çarpımı $1$ ya da $a$ olamaz. Bu, $1 + 1 + 5 = 7$ monoid verir; `Monoids(3)` bu sayıyı bulur. $xy = x$ ve $xy = y$ yarı grupları, her biri ötekinin karşıtı olsa da izomorf değildir. `Monoids(4)`, mertebesi $4$ olan $35$ monoid bulur.
:::

::: solution exr:cat-lean-iso-mono
`w`'nin iki tarafının sağdan `inv f` ile bileşkesini alın ve `IsIso.hom_inv_id` ile birleşme yasasıyla sadeleştirin:

```lean
import Mathlib.CategoryTheory.Iso
open CategoryTheory

example {C : Type*} [Category C] {X Y Z : C} (f : X ⟶ Y) [IsIso f] (g h : Z ⟶ X)
    (w : g ≫ f = h ≫ f) : g = h := by
  simpa using congrArg (· ≫ inv f) w
```

`congrArg (· ≫ inv f) w` terimi `(g ≫ f) ≫ inv f = (h ≫ f) ≫ inv f` tipindedir ve `simp` iki tarafı sırasıyla `g` ve `h` biçimine getirir. Kitabın gösteriminde `w`, $f \circ g = f \circ h$ der. Yani önerme, @def:cat-mono-epi tanımının ilk yasasıdır: bir izomorfizma bir monomorfizmadır.
:::

::: solution exr:cat-mono-divisible
1. $\mathsf{Grp}$ içinde: $m$ birebir ise sadeleşir, tıpkı $\mathsf{Set}$ içinde olduğu gibi. $m(x) = m(x')$ ise, $g, h \colon \mathbb{Z} \to X$ homomorfizmalarını $g(n) = x^n$ ve $h(n) = x'^n$ olarak alın. O zaman $m \circ g$ ve $m \circ h$ ikisi de $n$'yi $m(x)^n$'e gönderir, yani eşittirler ve $g = h$ olur, dolayısıyla $x = g(1) = h(1) = x'$. $\mathsf{Top}$ içinde: tek noktalı $T$ uzayını ve değerleri $x$ ile $x'$ olan sabit $g$, $h$ dönüşümlerini kullanın, bunlar süreklidir; $m \circ g = m \circ h$ ise $g = h$ ve $x = x'$ olur.
2. $q \in \mathbb{Q}$ ve $n \ge 1$ için, $x = q/n$ için $nx = q$ olur. $q/n$'nin sınıfı $\mathbb{Q}/\mathbb{Z}$ içinde aynısını yapar. $\varphi \colon D \to E$ ve $d = \varphi(y)$ ise, $nx = y$ olan bir $x$ seçin; o zaman $n\varphi(x) = d$.
3. $D$ bölünebilir olsun ve $\pi \circ g = \pi \circ h$ olan $g, h \colon D \to \mathbb{Q}$ verilsin. O zaman $g - h$, değerleri $\mathbb{Z}$ içinde olan bir $D \to \mathbb{Q}$ homomorfizmasıdır. Görüntüsü $\mathbb{Z}$'nin bölünebilir bir alt grubudur. Sıfırdan farklı bir $k \in \mathbb{Z}$, hiçbir tam sayı $x$ için $2|k| \cdot x$ değildir, bu yüzden $\mathbb{Z}$'nin tek bölünebilir alt grubu $0$'dır. Dolayısıyla $g = h$. $\pi$ birebir değildir, çünkü $\pi(1) = \pi(0)$. Madde 1 burada bozulur, çünkü $\mathbb{Z}$ test nesnesi bölünebilir değildir, yani kategoride yer almaz.
:::

::: solution exr:cat-epi-dense
$C$, $e(X)$'in kapanışı olsun. $Z$, $Y$'nin iki kopyasından oluşan $Y_1 \sqcup Y_2$ uzayının, $C$'nin her noktasının iki kopyası özdeşleştirilerek elde edilen bölüm uzayı olsun. $i_1, i_2 \colon Y \to Z$ de sürekli olan iki içerme dönüşümü olsun.

$Z$ Hausdorff'tur. $Z$'nin, $Y$'nin farklı $y \neq y'$ noktalarından gelen iki noktasının, $Y$ içinde ayrık açık komşulukları $U \ni y$ ve $V \ni y'$ vardır. $U_1 \sqcup U_2$ ve $V_1 \sqcup V_2$'nin görüntüleri $Z$ içinde açıktır, çünkü ters görüntüleri açıktır, ve ayrıktırlar. $y \notin C$ noktasının iki kopyası $y_1$ ve $y_2$, $(Y \setminus C)_1$ ve $(Y \setminus C)_2$'nin görüntülerinde bulunur. $C$ kapalı olduğundan bunlar açıktır ve ayrıktırlar.

Şimdi $e(X) \subseteq C$ olduğundan $i_1 \circ e = i_2 \circ e$. $e$, $\mathsf{Haus}$'un bir epimorfizması olduğundan $i_1 = i_2$. Ama $y \notin C$ için $i_1(y) \neq i_2(y)$. Demek ki $C = Y$ ve $e(X)$ yoğundur.
:::

::: solution exr:cat-localization
Dönüşüm birebirdir, çünkü kesirler cisminde $a/1 = 0$ yalnızca $a = 0$ olduğunda geçerlidir. Bu yüzden @exr:cat-mono-ring yöntemiyle bir monomorfizmadır; bu yöntem $\mathsf{CRing}$ içinde $\mathbb{Z}[t]$ test halkasıyla işler. $f, g \colon S^{-1}R \to T$, $R$'nin görüntüsü üzerinde örtüşsün. $s \in S$ için $f(s/1) f(1/s) = 1$, yani $f(s/1)$ tersinirdir ve tersi $f(1/s)$'dir; $g$ için de aynı şekilde. $f(s/1) = g(s/1)$ ve terslerin tekliği nedeniyle $f(1/s) = g(1/s)$. O zaman $f(a/s) = f(a/1) f(1/s) = g(a/1) g(1/s) = g(a/s)$. Demek ki dönüşüm bir epimorfizmadır. Ancak ve ancak örten ise, yani her $1/s$ $R$ içinde ise, yani $S$'nin her elemanı $R$'nin bir birimi ise bir izomorfizmadır.
:::

::: solution exr:cat-slice-iso
1. $f$'nin $\mathsf{Set}/X$ içinde bir tersi $g$ varsa, $g$ bir ters fonksiyondur, yani $f$ birebir örtendir. Tersine, $f$, $q \circ f = p$ olan birebir örten bir fonksiyon olsun ve $g = f^{-1}$ alın. O zaman $p \circ g = q \circ f \circ g = q$, yani $g$, $q$'dan $p$'ye bir $\mathsf{Set}/X$ morfizmasıdır ve $f$'nin tersidir.
2. $p$'den $q$'ya bir morfizma, her $x$ için $p^{-1}(x)$'i $q^{-1}(x)$ içine gönderir. Dolayısıyla $q \circ f = p$ olan birebir örten bir fonksiyon, her lifin birebir örten bir kısıtlamasını verir. Tersine, her $x$ için $p^{-1}(x) \to q^{-1}(x)$ birebir örten fonksiyonları birleşerek $q \circ f = p$ olan birebir örten bir $f \colon A \to B$ verir.
3. Madde 2'ye göre bir sınıf, iki lifin $(n_0, n_1)$ büyüklükleriyle belirlenir, $n_0 + n_1 \le 3$. Böyle $1 + 2 + 3 + 4 = 10$ çift vardır.
:::

::: solution exr:cat-linderholm
1. $K = A_3$'ün $K$ ve $(1\,2)K$ olmak üzere iki yan kümesi vardır, yani $X = \{K, (1\,2)K, \infty\}$. $h = (1\,2)$ için $g_1(h)$, $K$ ile $(1\,2)K$'nin yerlerini değiştirir ve $\infty$'u sabit tutar. $\sigma$, $K$ ile $\infty$'un yer değiştirmesi olsun; $g_2(h) = \sigma g_1(h) \sigma^{-1}$, $\infty$ ile $(1\,2)K$'nin yerlerini değiştirir ve $K$'yi sabit tutar. $k \in A_3$ için $g_1(k)$ üç noktayı da sabit tutar, çünkü $A_3$ normaldir, ve $g_2(k)$ de öyle.
2. $\mathsf{Ab}$ içinde her alt grup $K$ normaldir, bu yüzden $H/K$ bir gruptur ve $q$ bölüm dönüşümü ile $0 \colon H \to H/K$ sıfır dönüşümü $K = f(G)$ üzerinde sıfırdır. Yani $q \circ f = 0 \circ f$. $f$ bir epimorfizma ise $q = 0$, dolayısıyla $H/K = 0$ ve $K = H$. $\mathsf{Grp}$ içinde $f$'nin görüntüsü normal olmak zorunda değildir ve o zaman $H/K$ bir grup değildir. Onun yerine $X$'in permütasyon grubu kullanılır.
3. $H$ sonluysa $X$ sonludur, bu yüzden $\operatorname{Sym}(X)$ sonlu bir gruptur. Dolayısıyla $g_1$ ve $g_2$ morfizmaları sonlu grupların alt kategorisinde yer alır ve ispat orada da işler.
:::

::: solution exr:cat-freyd-outline
1. Yapılı her kümeyi alttaki kümesine, her morfizmayı da alttaki dönüşümüne gönderin. Aynı uçlara sahip farklı morfizmalar farklı dönüşümlerdir.
2. $\mathcal{C}$ küçük olsun. $X$'i, hedefi $X$ olan bütün morfizmaların $U(X)$ kümesine, $f \colon X \to Y$ morfizmasını da $U(X) \to U(Y)$, $a \mapsto f \circ a$ fonksiyonuna gönderin. Bu, aksiyomlar gereğince bileşkeleri ve birimleri korur. $f \neq f'$ ise $f \circ 1_X \neq f' \circ 1_X$, yani iki fonksiyon $1_X$'te farklıdır.
3. Bir $f \colon X \to Y$ morfizması için, $f \circ a = f \circ b$ olan $a, b \colon W \to X$ ikililerinin sınıfına $f$'nin *genelleştirilmiş çekirdeği* deyin. Somut bir kategoride bu sınıf, $X$'in gönderildiği küme üzerindeki “$f$ altında aynı görüntü” denklik bağıntısıyla belirlenir. Dolayısıyla $X$'ten çıkan morfizmaların genelleştirilmiş çekirdekleri bir küme oluşturur. Freyd, $\mathsf{hTop}_*$ içinde, $X$'ten çıkan morfizmaların bir öz sınıf kadar farklı genelleştirilmiş çekirdeğe sahip olduğu bir $X$ nesnesi kurar. Bu yüzden $\mathsf{Set}$'e giden sadık bir funktör yoktur. Madde 2, büyüklüğün neden önemli olduğunu gösterir: sav $\mathsf{hTop}_*$'ın büyük olduğunu kullanmak zorundadır.
:::
