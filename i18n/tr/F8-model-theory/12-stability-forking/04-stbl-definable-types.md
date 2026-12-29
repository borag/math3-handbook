---
title: "Tanımlanabilir tipler ve kararlı teoriler"
source: content/F8-model-theory/12-stability-forking/04-stbl-definable-types.md
source_hash: "3dfb0944"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bütün formüllerin aynı anda kararlı olduğunu varsayarız. O zaman bir tam tip, parametrelerine ilişkin bir formül listesiyle bilinir.

::: definition def:stbl-definable-type (Tanımlanabilir tip)
$\mathfrak{M} \models T$, $A \subseteq M$ ve $p \in S_n(A)$ olsun. $p$ tipi, her $\varphi(x, y)$ $\mathcal{L}$-formülü için, $A$ içindeki bütün $b$ sıralıları için aşağıdaki geçerli olacak biçimde bir $d_p \varphi(y)$ $\mathcal{L}(A)$-formülü varsa bir **tanımlanabilir tip**tir (definable type):
$$ \varphi(x, b) \in p \quad \text{ancak ve ancak} \quad \mathfrak{M} \models d_p \varphi(b) . $$
:::

$d_p \varphi$ formülünde $x$ yoktur. Bu, yalnızca parametreyle ilgili bir sorudur. $A = M$ bir modelse $d_p \varphi$ denklik farkıyla tektir: böyle iki formül $\mathfrak{M}$'nin aynı alt kümesini tanımlar, dolayısıyla $\mathfrak{M}$ içinde ve her elemanter genişlemede denktirler. Daha küçük bir $A$ kümesi üzerinde bu geçerli olmayabilir, çünkü koşul yalnızca $A$ içindeki sıralılardan söz eder.

::: example ex:stbl-classes (Üç tür tip ve tanımları)
$E$, sayılabilir bir $M$ kümesi üzerinde, hepsi sonsuz olan sonsuz sayıda sınıflı bir denklik bağıntısı olsun. @ex:morr-stable-examples gereğince $S_1(M)$ içinde üç tür tip vardır. $x = y$ ve $x \mathrel{E} y$ formülleri için tanımları şunlardır.

| $p$ tipi | $d_p(x = y)$ | $d_p(x \mathrel{E} y)$ |
|---|---|---|
| bir $m \in M$ elemanının tipi | $y = m$ | $y \mathrel{E} m$ |
| $m$'nin sınıfında yeni bir eleman | $y \neq y$ | $y \mathrel{E} m$ |
| yeni bir sınıfın bir elemanı | $y \neq y$ | $y \neq y$ |

Sayılabilir sayıda tip vardır: $M$'nin her elemanı için bir, her sınıf için bir ve bir tane daha. @fig:stbl-definable ikinci türü gösterir.
:::

::: figure fig:stbl-definable {fig=f8-stbl-definable width=0.72}
$m$'nin sınıfındaki yeni bir $a$ elemanının $p$ tipi. Sınıflar satırlardır. Gölgeli küme tanımdır: $(x \mathrel{E} b) \in p$ olan $b \in M$'lerden oluşur. Resim, her birinde birkaç nokta olan dört sınıf gösterir. İkisinden de sonsuz sayıda vardır.
:::

## Bütün tiplerin sayımı

Kısım 10.4'ten anımsayın: bir modelin $\lvert A \rvert \leq \kappa$ olan her $A$ alt kümesi için $\lvert S_1(A) \rvert \leq \kappa$ ise $T$ $\kappa$-kararlıdır.

::: theorem thm:stbl-stable-theories (Kararlı teoriler)
$T$, sonsuz modelleri olan tam bir teori olsun. Aşağıdakiler denktir.

1. $T$ kararlıdır.
2. $T$'nin bir modelinin her $A$ alt kümesi ve her $n \geq 1$ için, her $p \in S_n(A)$ tipi tanımlanabilirdir.
3. $T$'nin bir modelinin her $A$ alt kümesi ve her $n \geq 1$ için $\lvert S_n(A) \rvert \leq (\lvert A \rvert + \lvert \mathcal{L} \rvert)^{\lvert \mathcal{L} \rvert}$'dir.
4. $T$, en az bir sonsuz $\kappa$ kardinali için $\kappa$-kararlıdır.
:::

::: proof
*1'den 2'ye.* $p \in S_n(A)$ ve $\varphi(x, y)$ bir formül olsun. $b$, $A$ içinde olmak üzere $p$ içindeki $\varphi(x, b)$ ve $\neg \varphi(x, b)$ formülleri $A$ üzerinde bir φ-tipi oluşturur. @thm:stbl-equivalents teoreminin 5. maddesi gereğince bunun bir $\mathcal{L}(A)$-formülüyle bir tanımı vardır. Bu, $d_p \varphi$'dir.

*2'den 3'e.* Bir $p \in S_n(A)$ tipini, her $\varphi(x, y)$ formülünü $d_p \varphi$'ye götüren fonksiyon belirler. En çok $\lvert \mathcal{L} \rvert$ tane $\varphi$ formülü ve $A$ üzerinde en çok $\lvert A \rvert + \lvert \mathcal{L} \rvert$ formül vardır. Demek ki böyle en çok $(\lvert A \rvert + \lvert \mathcal{L} \rvert)^{\lvert \mathcal{L} \rvert}$ fonksiyon vardır.

*3'ten 4'e.* $\kappa = 2^{\lvert \mathcal{L} \rvert}$ olsun. $\lvert A \rvert \leq \kappa$ ise, @prop:crd-power-laws ve @thm:crd-hessenberg gereğince $\lvert S_1(A) \rvert \leq \kappa^{\lvert \mathcal{L} \rvert} = 2^{\lvert \mathcal{L} \rvert \cdot \lvert \mathcal{L} \rvert} = \kappa$ olur.

*4'ten 1'e.* $\varphi(x, y)$ sıralama özelliği taşısın ve $\kappa$ herhangi bir sonsuz kardinal olsun. $\lvert A \rvert \leq \kappa$ olan ve üzerinde $\kappa$'dan çok tip bulunan bir $A$ kümesi buluruz.

$\mu$, $2^\mu > \kappa$ olan en küçük kardinal olsun. O zaman $\mu$ sonsuzdur, $\mu \leq \kappa$'dır ve her $\alpha < \mu$ için $2^{\lvert \alpha \rvert} \leq \kappa$'dır. $I$, bütün $f \colon \mu \to \{0, 1\}$ fonksiyonlarının kümesi olsun. Onu bir sözlükteki kelimeler gibi sıralarız: farklı oldukları ilk $\alpha$ yerinde $f(\alpha) = 0$ ve $g(\alpha) = 1$ ise $f < g$'dir. $D$, $I$'nın, bir $\alpha < \mu$ yerinden sonra hep $0$ olan fonksiyonlarının kümesi olsun. Her $\alpha$ için bunlardan en çok $2^{\lvert \alpha \rvert} \leq \kappa$ tane vardır, dolayısıyla $\lvert D \rvert \leq \mu \cdot \kappa = \kappa$ olur.

$f < g$ ise $f < d \leq g$ olan bir $d \in D$ vardır. Bunu görmek için $\alpha$, $f$ ile $g$'nin farklı oldukları ilk yer olsun. $d$, $\alpha$'ya kadar ve $\alpha$'da $g$ ile aynı, $\alpha$'dan sonra $0$ olsun. O zaman $d \in D$'dir ve $d(\alpha) = 1$ olduğundan $f < d$'dir. $d \neq g$ ise farklı oldukları ilk yerde $d$'nin değeri $0$'dır, dolayısıyla $d < g$ olur.

@lem:stbl-staircases gereğince, bir modelde $f \in I$ için öyle $a_f, b_f$ sıralıları vardır ki $\varphi(a_f, b_g)$ ancak ve ancak $f < g$ ise doğrudur. $A$, $d \in D$ olan bütün $b_d$'lerin bileşenlerinin kümesi olsun. O zaman $\lvert A \rvert \leq \kappa$ olur. $f < g$ için $f < d \leq g$ olan bir $d \in D$ seçin. O zaman $\varphi(a_f, b_d)$ doğrudur ve $\varphi(a_g, b_d)$ yanlıştır. Demek ki $a_f$ sıralılarının $A$ üzerindeki tipleri farklıdır ve bunlardan $2^\mu > \kappa$ tane vardır. @lem:morr-stable-tuples gereğince $T$ $\kappa$-kararlı değildir.
:::

Bu ispattaki sıralamanın $\kappa$'dan çok noktası vardır ve küçük $D$ kümesi onları ayırır. $\kappa = \aleph_0$ için $\mu = \aleph_0$'dır ve resim, gerçek sayılar ile rasyonel sayıların resmidir.

Madde 3 gereğince kararlı bir teori, $\kappa^{\lvert \mathcal{L} \rvert} = \kappa$ olan her $\kappa$ için $\kappa$-kararlıdır. Tümüyle aşkın bir teori $\kappa = \lvert \mathcal{L} \rvert$ için $\kappa$-kararlıdır (@thm:morr-totally-transcendental), dolayısıyla 4. madde gereğince kararlıdır. Demek ki Bölüm 10'un rankı olan bütün örnekleri kararlıdır: sonsuz kümeler, vektör uzayları, cebirsel kapalı cisimler ve sonsuz sayıda sonsuz sınıfı olan denklik bağıntıları. Karşıtı yanlıştır. @exr:stbl-integers, $(\mathbb{Z}, +)$'nın kararlı olduğunu ve ω-kararlı olmadığını gösterir. Kararlı teorilerin iki büyük sınıfı, bu bölümde olandan daha çok cebir gerektirir. Bunlar ayrılabilir kapalı cisimler ve herhangi bir halka üzerindeki modüllerdir. Chernikov'un ders notları ikisini de kaynaklarıyla anar [@chernikov2015, Örnek 2.48].

## Dış kümelerin izleri

$\mathfrak{N}$, $\mathfrak{M}$'nin bir elemanter genişlemesi olsun ve $e$, $\mathfrak{N}$ içinde bir sıralı olsun. $\varphi(x, e)$ formülü $\mathfrak{N}$ içinde bir küme tanımlar. $\mathfrak{M}$'nin hangi alt kümesini keser? Genelde bu alt küme yenidir. Kararlı bir teoride yeni değildir.

::: corollary cor:stbl-external (Dışarıdan tanımlanan kümeler)
$\varphi(x, y)$, $T$'nin kararlı bir formülü olsun, $\mathfrak{M} \preccurlyeq \mathfrak{N}$, $T$'nin modelleri olsun ve $e$, $\mathfrak{N}$ içinde bir sıralı olsun. O zaman $\{a : a \text{, } M \text{ içinde bir sıralı ve } \mathfrak{N} \models \varphi(a, e)\}$ kümesi, $\mathfrak{M}$ içinde, $M$ içindeki parametrelerle tanımlanabilirdir.
:::

::: proof
@prop:stbl-boolean önermesinin 1. maddesi gereğince $\varphi^*(y, x)$ karşıt formülü kararlıdır. $e$ sıralısı $M$ üzerinde bir $p$ $\varphi^*$-tipini gerçekler. Bu tip $\varphi^*(y, a)$'yı ancak ve ancak $\mathfrak{N} \models \varphi(a, e)$ ise içerir. @thm:stbl-equivalents teoreminin 5. maddesi gereğince, $\varphi^*(y, a) \in p$'nin ancak ve ancak $\mathfrak{M} \models \delta(a)$ ise geçerli olduğu bir $\delta(x)$ $\mathcal{L}(M)$-formülü vardır. Demek ki $\delta$ kümeyi tanımlar.
:::

$(\mathbb{Q}, <) \preccurlyeq (\mathbb{R}, <)$ içinde $x < \sqrt{2}$ formülü, $\sqrt{2}$'nin altındaki rasyonel sayıları keser. Bu küme $\mathbb{Q}$ içinde tanımlanabilir değildir. Eleme gereğince (@thm:dfn-dlo-qe) $\mathbb{Q}$'nun tanımlanabilir bir alt kümesi, noktaların ve uçları $\mathbb{Q} \cup \{-\infty, \infty\}$ içinde olan aralıkların sonlu bir birleşimidir. Demek ki sonuç, sıralama özelliği taşıyan formüller için geçerli değildir.

::: example ex:stbl-curve-type (Boyutla bir tanım)
$\mathbb{C}$ cisminde $x = (x_1, x_2)$ ile çalışın ve $\varphi(x, z)$, $x_1 x_2 = z$ olsun. $C \subseteq \mathbb{C}^2$ derecesi $1$ olan tanımlanabilir bir küme olsun ve $p$, $\mathbb{C}$ üzerinde, $C$'yi içeren ve rankı $C$'nin rankı olan tip olsun. @prop:morr-type-formula önermesinin 1. maddesi gereğince böyle tam olarak bir tip vardır. Bu tip $\varphi(x, c)$'yi ancak ve ancak $C$'nin $x_1 x_2 = c$ olan parçasının rankı $C$'ninkiyle aynıysa içerir. Bu, her durumda tanımı verir.

1. $C = \{(a_1, a_2)\}$ noktası için tanım $z = a_1 a_2$'dir.
2. Denklemi $x_1 x_2 = 1$ olan $C$ hiperbolünün rankı $1$'dir. $x_1 x_2 = c$ olan parça $C$'dir ya da boştur, dolayısıyla tanım $z = 1$'dir.
3. $x_1 = x_2$ köşegeni için parçayı $x_1^2 = c$ verir. Bu parçanın en çok iki noktası vardır, dolayısıyla hiçbir $c$ mümkün değildir ve tanım $z \neq z$'dir.
4. Rankı $2$ olan $C = \mathbb{C}^2$ için her $x_1 x_2 = c$ parçasının rankı $1$'dir. Demek ki tanım yine $z \neq z$'dir.

Hiperbol $\mathbb{C} \setminus \{0\}$ ile, köşegen $\mathbb{C}$ ile tanımlanabilir birebir örten eşleme içindedir. Demek ki ikisinin de derecesi $1$'dir. Düzlemin derecesi de $1$'dir. @cor:morr-transcendence-degree gereğince $\mathbb{C}$ üzerinde rankı $2$ olan tek tip, cebirsel bağımsız iki elemanın tipidir.
:::

::: check chk:stbl-definable-types

1. $\mathfrak{M}$ boş dilde sonsuz bir küme olsun. Her $p \in S_1(M)$ için $d_p(x = y)$'yi verin.
2. $T$ sayılabilir bir dilde kararlı olsun. Sayılabilir bir $A$ kümesi için $S_1(A)$'nın en çok kaç tipi olabilir? Büyüklüğü $2^{\aleph_0}$ olan bir $A$ kümesi için kaç?
3. @ex:stbl-curve-type örneğinde $C$, $x_1 = 0$ doğrusu olsun. $p$'nin $\varphi$ için tanımını bulun.
:::
