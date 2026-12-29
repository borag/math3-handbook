---
title: "Seçim"
source: content/F8-model-theory/13-o-minimality/03-omin-choice.md
source_hash: "8a7ad029"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sıralı bir grupta bir kümenin bir noktası, örneğin bir aralığın orta noktası, sabit bir kuralla adlandırılabilir. O-minimallik bunu, tanımlanabilir bütün kümeler için aynı anda mümkün kılar.

$Z \subseteq M^{m+n}$ ve $x \in M^m$ için, $Z$'nin $x$ üzerindeki *lif*ini $Z_x = \{y \in M^n : (x, y) \in Z\}$ ile gösteririz. $Z$ tanımlanabilirse $Z_x$ kümeleri *tanımlanabilir bir aile* oluşturur.

::: definition def:omin-definable-choice (Tanımlanabilir seçim)
Tanımlanabilir her $Z \subseteq M^{m+n}$ için, $A = \{x \in M^m : Z_x \neq \emptyset\}$ kümesinden $M^n$'ye giden ve şu iki özelliği taşıyan tanımlanabilir bir $f$ fonksiyonu varsa $\mathfrak{M}$ yapısında **tanımlanabilir seçim** (definable choice) vardır: bütün $x \in A$ için $f(x) \in Z_x$'tir ve $Z_x = Z_{x'}$ olduğunda $f(x) = f(x')$'dür.
:::

*Sıralı bir grubun zenginleştirmesi*, $(M, <)$'yi sıralı bir grup yapan tanımlanabilir bir işlemi olan bir $\mathfrak{M}$ yapısıdır. O-minimal durumda grup @thm:omin-groups-fields gereğince değişmeli ve bölünebilirdir. İşlemi toplama olarak yazarız. Bir $1 > 0$ elemanı sabitleyin. Sıralı bir cisimde birim elemanı alırız.

::: theorem thm:omin-choice (Tanımlanabilir seçim)
$\mathfrak{M}$ sıralı bir grubun o-minimal bir zenginleştirmesi olsun. O zaman $\mathfrak{M}$ yapısında tanımlanabilir seçim vardır. $Z$ için olan $f$ fonksiyonunun, $Z$'nin parametreleri, grup işleminin parametreleri ve $1$ elemanı ile bir tanımı vardır. Özel olarak, tanımlanabilir bir $X \subseteq M^n$ kümesi üzerindeki tanımlanabilir her [[equivalence-relation|denklik bağıntısı]]nın tanımlanabilir bir temsilciler kümesi vardır.
:::

::: proof
Boş olmayan tanımlanabilir her $D \subseteq M$ için bir $e(D) \in D$ noktasını şöyle seçeriz.

1. $D$'nin bir en küçük elemanı varsa $e(D)$ bu eleman olsun.
2. Aksi hâlde $a \in M \cup \{-\infty\}$, $D$'nin en büyük alt sınırı olsun; $D$'nin alt sınırı yoksa $a = -\infty$'dur. @lem:omin-germs gereğince bir $(a, q)$ aralığı $D$'nin içindedir ya da $D$ ile kesişmez; $D$ ile kesişmemesi olanaksızdır. $b \in M_\infty$, $(a, q) \subseteq D$ olan bütün $q > a$'ların en küçük üst sınırı olsun. O zaman $(a, b) \subseteq D$ olur. Şöyle tanımlayın:
$$ e(D) = \begin{cases} \frac{a + b}{2} & \text{eğer } a, b \in M , \\ a + 1 & \text{eğer } a \in M \text{ ve } b = \infty , \\ b - 1 & \text{eğer } a = -\infty \text{ ve } b \in M , \\ 0 & \text{eğer } a = -\infty \text{ ve } b = \infty . \end{cases} $$

$e(D)$ noktası yalnızca $D$ kümesine bağlıdır. $n = 1$ için $f(x) = e(Z_x)$ olsun. Durumlar ile $a$ ve $b$ elemanları $x$ üzerindeki formüllerle betimlenir. Demek ki $f$ tanımlanabilirdir ve $1$ ile grup işleminin parametreleri dışında hiçbir parametre yeni değildir.

$n > 1$ için tümevarım kullanırız. $D \subseteq M^n$ tanımlanabilir ve boş olmayan bir küme olsun. $D' \subseteq M^{n-1}$, $D$'nin ilk $n - 1$ koordinata izdüşümü ve $c = e(D')$, tümevarımın verdiği nokta olsun. $D_c = \{y \in M : (c, y) \in D\}$ kümesi boş değildir. $e(D) = (c, e(D_c))$ olsun. $f(x) = e(Z_x)$ yine tanımlanabilirdir.

$X$ üzerindeki bir $E$ denklik bağıntısı için $Z = \{(x, y) \in X \times X : x E y\}$ alın. Burada $Z_x$, $x$'in sınıfıdır. Demek ki $f(x)$, $x$'in sınıfındadır ve $f(x) = f(x')$, ancak ve ancak $x E x'$ ise geçerlidir. $T = \{x \in X : f(x) = x\}$ kümesi tanımlanabilirdir ve her sınıfta tam olarak bir elemanı vardır.
:::

::: example ex:omin-choice-intervals (Bütün aralıklarda noktalar)
$Z$, $a < y < b$ olan bütün $(a, b, y) \in \mathbb{R}^3$'lerin kümesi olsun. Lifler sınırlı aralıklardır. Hiçbir aralığın en küçük elemanı yoktur, dolayısıyla kural $f(a, b) = \frac{a + b}{2}$ orta noktasını verir. $a$ parametreli $\{y : y > a\} \cup \{0\}$ kümelerinin ailesi için kural, $a \geq 0$ ise $0$, $a < 0$ ise $a + 1$ verir.
:::

@fig:omin-choice, sınırlı ve sınırsız lifleri olan bir aile için seçimi gösterir.

::: figure fig:omin-choice {fig=f8-omin-choice width=0.75}
Düzlemde tanımlanabilir bir $Z$ kümesi ve renkli olarak, kuralın her $Z_x$ lifinde seçtiği nokta. $x < 0$ için lif sınırlı bir aralıktır ve nokta onun orta noktasıdır. $0 \leq x \leq 2$ için lifin en küçük bir elemanı vardır ve nokta budur. $x > 2$ için lif açık bir yarı doğrudur ve nokta, uçtan uzaklığı $1$ olan noktadır. Fonksiyonun $0$'da ve $2$'de sıçramaları vardır ve yine de tanımlanabilirdir. Resim yarı doğruların geri kalanını göstermez.
:::

Grup gereklidir. Yalın $(\mathbb{R}, <)$ sıralamasında $(a, b)$ aralıklarından tanımlanabilir bir seçim yoktur. $f$'nin, $c_1, \dots, c_k$ parametreli böyle bir seçim olduğunu varsayalım. Hiçbir $c_i$, $(a, b)$ içinde olmayacak biçimde $a < b$ alın ve $y = f(a, b)$ olsun. $\mathbb{R}$'nin, $(a, b)$ dışındaki bütün noktaları sabit bırakan ve $y$'yi yerinden oynatan, artan birebir örten bir dönüşümü vardır. Bu, parametreleri, $a$'yı ve $b$'yi sabit bırakan bir otomorfizmadır. @thm:dfn-automorphism gereğince $f$'nin grafiğinin $(a, b, y)$ noktasını yine grafiğe gönderir. Demek ki $f(a, b)$'nin iki değeri vardır; bu bir çelişkidir.

::: corollary cor:omin-imaginaries (Sanal elemanların elenmesi)
$\mathfrak{M}$ sıralı bir grubun o-minimal bir zenginleştirmesi olsun; dilde bir $1 > 0$ elemanı için bir sabit sembolü ve grup işlemi için parametresiz bir formül bulunsun. O zaman $\mathfrak{M}$ yapısında [[elimination-of-imaginaries|sanal elemanların elenmesi]] vardır.
:::

::: proof
$E$, $M^n$ üzerinde parametresiz tanımlanabilir bir denklik bağıntısı ve $a \in M^n$ olsun. Teoremin ispatı, parametresiz tanımlanabilir bir $f \colon M^n \to M^n$ verir; $f(x) = f(x')$, ancak ve ancak $x E x'$ ise geçerlidir ve $f(x) E x$'tir. $d = f(a)$ olsun ve $\psi(x, w)$, “$x E w$ ve $f(w) = w$” desin. $f(d) = f(a) = d$ olduğundan $\psi(\mathfrak{M}, d)$ kümesi $a$'nın sınıfıdır. $\psi(\mathfrak{M}, w)$, $a$'nın sınıfıysa boş değildir, dolayısıyla $w = f(w)$ ve $w E a$'dır. Böylece $w = f(a) = d$ olur. @lem:mstr-codes gereğince $d$ sıralısı $a / E$'nin bir kodudur (@def:mstr-elimination-imaginaries).
:::

## Eğri seçimi

$\mathbb{R}^n$ içinde bir $X$ kümesinin kapanışındaki bir nokta, $X$ içindeki bir dizinin limitidir. Sıralı bir yapıda diziler işe yaramayabilir, çünkü $\neq a$ olan noktaların hiçbir dizisi $a$'ya yakınsamıyor olabilir. Bunların yerini bir aralık üzerindeki tanımlanabilir bir fonksiyon alır. $u \in M$ için $\lvert u \rvert = \max(u, -u)$ olsun.

::: corollary cor:omin-curve-selection (Eğri seçimi)
$\mathfrak{M}$ sıralı bir grubun o-minimal bir zenginleştirmesi olsun. $X \subseteq M^n$ tanımlanabilir olsun ve $a = (a_1, \dots, a_n)$, $X$'in kapanışında bulunsun. O zaman, bütün $t > 0$ ve bütün $i$'ler için $\lvert \gamma(t)_i - a_i \rvert < t$ olan tanımlanabilir bir $\gamma \colon (0, \infty) \to X$ dönüşümü vardır. Demek ki $t \to 0$ için $\gamma(t)$, $a$'ya yakınsar.
:::

::: proof
$Z$, $t > 0$, $y \in X$ ve bütün $i$'ler için $\lvert y_i - a_i \rvert < t$ olan bütün $(t, y) \in M^{1 + n}$'lerin kümesi olsun. $t > 0$ için $\lvert y_i - a_i \rvert < t$ olan $y$ noktaları $a$'nın çevresinde bir kutu oluşturur ve bu kutu $X$ ile kesişir. Demek ki $Z_t \neq \emptyset$'tir. $Z$ için tanımlanabilir bir $\gamma$ seçimi istenen özelliği taşır. $a$'nın çevresindeki her kutu, bir $t > 0$ için böyle bir kutu içerir, dolayısıyla $\gamma(t) \to a$ olur.
:::

$a$, $X$ içinde değilse ya da $X \setminus \{a\}$'nın kapanışındaysa $X$ yerine $X \setminus \{a\}$'yı kullanabilir ve bütün $t$'ler için $\gamma(t) \neq a$ elde edebiliriz. İspat, $\gamma$'nın sürekli olduğunu söylemez. Sıradaki kısım, bir $(0, \varepsilon)$ aralığında sürekli olduğunu gösterir (@rem:omin-continuous-curve).

::: check chk:omin-choice

1. Kural $\{(x, y) \in \mathbb{R}^2 : x^2 + y^2 < 1\}$ kümesinden hangi noktayı seçer?
2. Kural neden önce bir en küçük eleman sorar? İkinci durumdaki $b$ elemanının var olmadığı bir $D$ kümesi verin.
3. $X$, $\mathbb{R}^2$ içinde $1/x$'in $(0, \infty)$ üzerindeki grafiği olsun. $X$'in kapanışında olup $X$ içinde olmayan bir nokta var mıdır?
:::
