---
title: İç çarpımlar
source: content/A1-linear-algebra/10-orthogonality/01-inner-products.md
source_hash: "c51b3c09"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[0, 1]$ aralığında $f(x) = 1$ ve $g(x) = x$ fonksiyonları birbirinden ne kadar uzaktır? İkisi $x = 1$ noktasında aynıdır, $x = 0$ noktasında ise 1 farkları vardır. Bu yüzden en büyük fark, işin tamamını anlatmaz. Daha iyi bir ölçü, farkın karesini bütün aralık boyunca toplar: $\int_0^1 (1 - x)^2 \, dx = \tfrac13$. Bu, $\mathbb{R}^n$ içindeki bir vektörün uzunluğunun elemanların karelerini toplamasına benzer. Bu durumda $\int_0^1 f(x) g(x) \, dx$ integrali standart iç çarpımın yerini alır. Bölüm 1, uzunluklar ve açılarla ilgili bilgileri standart iç çarpımın dört kuralından ispatladı ve integral aynı dört kurala uyar. Bu yüzden o bilgilerin hepsi fonksiyonlar için de geçerlidir. Bu kısım kuralları adlandırır ve üç uzayda kontrol eder.

## Kurallar

::: definition def:inner-product (İç çarpım)
$V$ gerçek bir vektör uzayı olsun. $V$ üzerinde bir **iç çarpım** (inner product), $V$'nin her $\mathbf{u}$, $\mathbf{v}$ vektör çiftine bir $\langle \mathbf{u}, \mathbf{v} \rangle$ gerçek sayısı karşılık getirir ve $V$'nin bütün $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vektörleri ile her $c$ gerçek sayısı için şunlar sağlanır:

1. $\langle \mathbf{u}, \mathbf{v} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle$ (simetri);
2. $\langle \mathbf{u} + \mathbf{w}, \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{w}, \mathbf{v} \rangle$ ve $\langle c\mathbf{u}, \mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$ (doğrusallık);
3. $\langle \mathbf{v}, \mathbf{v} \rangle \ge 0$ ve $\langle \mathbf{v}, \mathbf{v} \rangle = 0$ yalnızca $\mathbf{v} = \mathbf{0}$ için (pozitiflik).
:::

::: lean def:inner-product
:::

2\. kural birinci yuvada doğrusallık ister. Simetri bunu ikinci yuvaya taşır: $\langle \mathbf{u}, \mathbf{v} + \mathbf{w} \rangle = \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{u}, \mathbf{w} \rangle$ ve $\langle \mathbf{u}, c\mathbf{v} \rangle = c \langle \mathbf{u}, \mathbf{v} \rangle$. $c = 0$ alınca 2. kural her $\mathbf{v}$ için $\langle \mathbf{0}, \mathbf{v} \rangle = 0$ verir.

::: definition def:inner-product-space (İç çarpım uzayı)
Üzerinde bir iç çarpım verilmiş gerçek bir $V$ vektör uzayına **iç çarpım uzayı** (inner product space) denir. Bir $\mathbf{v}$ vektörünün uzunluğu $\lVert \mathbf{v} \rVert = \sqrt{\langle \mathbf{v}, \mathbf{v} \rangle}$ sayısıdır. $\mathbf{u}$'dan $\mathbf{v}$'ye uzaklık $\lVert \mathbf{u} - \mathbf{v} \rVert$ sayısıdır. $\langle \mathbf{u}, \mathbf{v} \rangle = 0$ olduğunda $\mathbf{u}$ ve $\mathbf{v}$ [[orthogonal]] vektörlerdir.
:::

::: lean def:inner-product-space
:::

Uzunluğa $\mathbf{v}$'nin [norm]{.idx}u da denir. Pozitiflik karekökü mümkün kılar ve uzunluğu 0 olan tek vektörün $\mathbf{0}$ olmasını sağlar. Uzunluğu 1 olan vektör bir [[unit-vector|birim vektör]]dür. $\mathbf{v} \neq \mathbf{0}$ için $\mathbf{v} / \lVert \mathbf{v} \rVert$ bir birim vektördür, çünkü $\lVert c\mathbf{v} \rVert = \sqrt{c^2 \langle \mathbf{v}, \mathbf{v} \rangle} = |c| \, \lVert \mathbf{v} \rVert$.

## İç çarpımlı üç uzay

::: example ex:orth-dot-product (Standart iç çarpım)
$\mathbb{R}^n$ üzerinde Bölüm 1'deki [[dot-product|standart iç çarpım]], yani $\langle \mathbf{u}, \mathbf{v} \rangle = \mathbf{u} \cdot \mathbf{v} = u_1 v_1 + \dots + u_n v_n$, bu tanımın anlamında bir iç çarpımdır. 1. ve 2. kurallar @prop:dot-product-rules ile gelir. 3. kural geçerlidir, çünkü $\mathbf{v} \cdot \mathbf{v} = v_1^2 + \dots + v_n^2$ bir kareler toplamıdır ve bu toplam ancak her $v_i$ sıfır olduğunda 0 olur. Matris biçiminde $\mathbf{u} \cdot \mathbf{v} = \mathbf{u}^{\mathsf T}\mathbf{v}$. Bu bölüm $\mathbb{R}^n$ içinde çalışırken başka bir iç çarpım adı vermezse bunu kullanır.
:::

::: example ex:orth-weighted (Ağırlıklı çarpım)
$w_1, \dots, w_n$ pozitif sayılar olsun. O zaman
$$ \langle \mathbf{u}, \mathbf{v} \rangle_w = w_1 u_1 v_1 + w_2 u_2 v_2 + \dots + w_n u_n v_n $$ {#eq:orth-weighted}
ifadesi $\mathbb{R}^n$ üzerinde bir iç çarpımdır. 1. ve 2. kurallar, standart iç çarpımdaki nedenlerle geçerlidir. 3. kural için $\langle \mathbf{v}, \mathbf{v} \rangle_w = \sum w_i v_i^2$ negatif olmayan terimlerin toplamıdır. Her $w_i > 0$ olduğundan bu toplam yalnızca her $v_i$ sıfır olduğunda 0 olur. Ağırlıklı çarpım, elemanları farklı ağırlıklarla sayılan verileri ölçer: Bölüm 11'de daha çok güvendiğimiz bir ölçüme daha büyük bir ağırlık verilir.
:::

::: example ex:orth-functions (Bir aralıkta fonksiyonlar)
$V$, $[0, 1]$ üzerindeki sürekli fonksiyonların uzayı olsun. Sürekli fonksiyonların toplamları ve katları süreklidir, bu yüzden $V$, @prop:function-space içindeki $\mathcal{F}([0, 1])$ uzayının bir alt uzayıdır. Şunu tanımlayın:
$$ \langle f, g \rangle = \int_0^1 f(x) g(x) \, dx . $$ {#eq:orth-integral}
1\. ve 2. kurallar integralin kurallarından çıkar. 3. kural için $\langle f, f \rangle = \int_0^1 f(x)^2 \, dx \ge 0$. $f$ sıfır fonksiyonu değilse bir $x_0$ noktasında $f(x_0) \neq 0$ olur. $f$ sürekli olduğundan, $x_0$ çevresinde uzunluğu bir $\delta > 0$ olan bir aralıkta $f(x)^2 > \tfrac12 f(x_0)^2$ olur. Böylece integral en az $\tfrac12 \delta f(x_0)^2 > 0$ olur.
:::

Fonksiyon uzayında iç çarpım bir alandır: $f g$ grafiğinin altındaki alandır ve eksenin altında kalan kısımlar negatif sayılır. $f(x) = 1$ ve $g(x) = x$ alın. O zaman
$$ \langle f, g \rangle = \int_0^1 x \, dx = \tfrac12, \qquad \lVert f \rVert^2 = \int_0^1 1 \, dx = 1, \qquad \lVert g \rVert^2 = \int_0^1 x^2 \, dx = \tfrac13 . $$
@fig:function-angle içindeki (a) resmi $\tfrac12$ alanını gösterir. $x$ yerine $g(x) = x - \tfrac12$ alınırsa, (b) resminin gösterdiği gibi eksenin üstündeki alan altındaki alanı götürür ve $\langle 1, x - \tfrac12 \rangle = \tfrac12 - \tfrac12 = 0$ olur. İki fonksiyon ortogonaldir.

::: figure fig:function-angle {fig=a1-function-angle width=0.95}
$[0, 1]$ üzerinde iki fonksiyonun iç çarpımı, çarpımlarının altındaki işaretli alandır. (a) $f = 1$ ve $g = x$ için çarpım $x$'tir ve boyalı alan $\tfrac12$'dir. (b) $f = 1$ ve $g = x - \tfrac12$ için eksenin altındaki gri alan, üstündeki boyalı alanı götürür. Böylece iç çarpım 0 olur ve fonksiyonlar ortogonaldir.
:::

::: example ex:orth-not-inner (İç çarpım olmayan çarpımlar)
1. $\mathbb{R}^2$ üzerinde $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 - u_2 v_2$ ifadesi 3. kuralı bozar, çünkü $\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = -1$.
2. $\mathbb{R}^2$ üzerinde $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1$ ifadesi de 3. kuralı bozar, çünkü $\mathbf{e}_2 \neq \mathbf{0}$ iken $\langle \mathbf{e}_2, \mathbf{e}_2 \rangle = 0$.
3. Derecesi en çok 1 olan polinomlar üzerinde $\langle p, q \rangle = p(0) q(0)$ için $\langle x, x \rangle = 0$ olur, yani aynı biçimde 3. kuralı bozar. Bu çarpım polinomları yalnızca tek bir noktada ölçer ve $x$ orada 0'dır.
:::

## Uzunluklar ve açılar

Bölüm 1'deki Cauchy-Schwarz eşitsizliğinin, üçgen eşitsizliğinin ve Pisagor bağıntısının ispatları yalnızca üç kuralı kullandı. Bu yüzden her iç çarpım uzayında geçerlidirler. Bölümün geri kalanı bunlara dayandığı için ispatları yeni dille yeniden veriyoruz.

::: proposition prop:orth-pythagoras (İç çarpım uzayında Pisagor)
$\mathbf{u}$ ve $\mathbf{v}$ bir iç çarpım uzayının vektörleri olsun. O zaman $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2$. Özel olarak, $\mathbf{u}$ ve $\mathbf{v}$ ortogonal ise $\lVert \mathbf{u} + \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{v} \rVert^2$.
:::

::: proof
Her yuvadaki doğrusallıktan ve simetriden,
$$ \langle \mathbf{u} + \mathbf{v}, \mathbf{u} + \mathbf{v} \rangle = \langle \mathbf{u}, \mathbf{u} \rangle + \langle \mathbf{u}, \mathbf{v} \rangle + \langle \mathbf{v}, \mathbf{u} \rangle + \langle \mathbf{v}, \mathbf{v} \rangle = \lVert \mathbf{u} \rVert^2 + 2\langle \mathbf{u}, \mathbf{v} \rangle + \lVert \mathbf{v} \rVert^2 . $$
$\langle \mathbf{u}, \mathbf{v} \rangle = 0$ ise ortadaki terim 0 olur.
:::

::: lean prop:orth-pythagoras
:::

::: theorem thm:orth-cauchy-schwarz (İç çarpım uzayında Cauchy-Schwarz)
$\mathbf{u}$ ve $\mathbf{v}$ bir iç çarpım uzayının vektörleri olsun. O zaman $|\langle \mathbf{u}, \mathbf{v} \rangle| \le \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert$ olur. Eşitlik ancak ve ancak iki vektörden biri ötekinin katı ise sağlanır. Ayrıca $\lVert \mathbf{u} + \mathbf{v} \rVert \le \lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$.
:::

::: proof
$\mathbf{u} = \mathbf{0}$ ise iki taraf da 0'dır ve $\mathbf{u} = 0\mathbf{v}$. $\mathbf{u} \neq \mathbf{0}$ olsun ve $t = \langle \mathbf{v}, \mathbf{u} \rangle / \langle \mathbf{u}, \mathbf{u} \rangle$ ile $\mathbf{r} = \mathbf{v} - t\mathbf{u}$ alalım. O zaman $\langle \mathbf{r}, \mathbf{u} \rangle = \langle \mathbf{v}, \mathbf{u} \rangle - t \langle \mathbf{u}, \mathbf{u} \rangle = 0$, yani $t\mathbf{u}$ ile $\mathbf{r}$ ortogonaldir. @prop:orth-pythagoras gereğince,
$$ \lVert \mathbf{v} \rVert^2 = t^2 \lVert \mathbf{u} \rVert^2 + \lVert \mathbf{r} \rVert^2 \ge t^2 \lVert \mathbf{u} \rVert^2 = \frac{\langle \mathbf{u}, \mathbf{v} \rangle^2}{\lVert \mathbf{u} \rVert^2} . $$
$\lVert \mathbf{u} \rVert^2$ ile çarpın ve karekök alın. Eşitlik ancak ve ancak $\mathbf{r} = \mathbf{0}$, yani $\mathbf{v} = t\mathbf{u}$ ise sağlanır. Tersine, $\mathbf{v} = c\mathbf{u}$ ise iki taraf da $|c| \, \lVert \mathbf{u} \rVert^2$ olur. $\mathbf{u} \neq \mathbf{0}$ iken $\mathbf{u} = c\mathbf{v}$ ise $c \neq 0$ ve $\mathbf{v} = c^{-1}\mathbf{u}$ olur.

Üçgen eşitsizliği için @prop:orth-pythagoras ve birinci iddia $\lVert \mathbf{u} + \mathbf{v} \rVert^2 \le \lVert \mathbf{u} \rVert^2 + 2\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert + \lVert \mathbf{v} \rVert^2 = (\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert)^2$ verir.
:::

::: lean thm:orth-cauchy-schwarz
:::

Böylece sıfırdan farklı $\mathbf{u}$ ve $\mathbf{v}$ için $\langle \mathbf{u}, \mathbf{v} \rangle / (\lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert)$ oranı $-1$ ile $1$ arasındadır ve @def:angle içindeki gibi $[0, \pi]$ aralığındaki tek bir $\theta$ [[angle|açısının]] kosinüsüdür. $[0, 1]$ üzerinde $f = 1$ ve $g = x$ için,
$$ \cos \theta = \frac{1/2}{1 \cdot (1/\sqrt3)} = \frac{\sqrt3}{2}, \qquad \theta = 30^\circ . $$
İki fonksiyon arasındaki açının kendine ait bir resmi yoktur ama düzlemdeki açıların bütün yasalarına uyar, çünkü herhangi iki vektör en çok 2 boyutlu bir uzayı gerer.

::: example ex:orth-make-orthogonal (Bir polinomu 1'e ortogonal yapmak)
Derecesi en çok 2 olan polinomlar üzerinde $\langle p, q \rangle = \int_{-1}^{1} p(x) q(x) \, dx$ iç çarpımını kullanın. @ex:orth-functions içindeki ispat $[-1, 1]$ üzerinde de çalışır. $x^2 - c$, 1 sabitine hangi $c$ sayısı için ortogonaldir? Şu gerekir:
$$ \langle x^2 - c, 1 \rangle = \int_{-1}^{1} (x^2 - c) \, dx = \tfrac23 - 2c = 0, $$
yani $c = \tfrac13$. $x^2 - \tfrac13$, $x$'e de ortogonal mi? $x^3 - \tfrac13 x$ çarpımı tek fonksiyondur, bu yüzden $[-1, 1]$ üzerindeki integrali 0'dır. Ayrıca $\langle 1, x \rangle = \int_{-1}^1 x \, dx = 0$. Demek ki $1$, $x$ ve $x^2 - \tfrac13$ birbirine ortogonaldir. @exr:orth-legendre bu listeyi sürdürür.
:::

::: pitfall pit:orth-depends-on-product
Ortogonallik iç çarpıma bağlıdır. $\mathbf{u} = (1, 1)$ ve $\mathbf{v} = (3, -2)$ vektörleri için $\mathbf{u} \cdot \mathbf{v} = 1$, yani standart iç çarpıma göre ortogonal değildirler. $w_1 = 2$ ve $w_2 = 3$ olan ağırlıklı çarpımda $\langle \mathbf{u}, \mathbf{v} \rangle_w = 2 \cdot 3 + 3 \cdot (-2) = 0$ olur ve vektörler ortogonaldir. “Ortogonal” demeden önce hangi iç çarpımı kullandığınızı söyleyin.
:::

::: pitfall pit:orth-length-not-additive
Uzunluklar toplanmaz: $\lVert \mathbf{u} + \mathbf{v} \rVert$ en çok $\lVert \mathbf{u} \rVert + \lVert \mathbf{v} \rVert$ kadardır ve eşitlik yalnızca bir vektör ötekinin negatif olmayan bir katı olduğunda sağlanır. Toplanan, uzunlukların kareleridir ve yalnızca ortogonal vektörler için.
:::

::: check chk:inner-products
1. $\langle \mathbf{u}, \mathbf{v} \rangle = u_1 v_1 + u_1 v_2 + u_2 v_1 + u_2 v_2$ ifadesi $\mathbb{R}^2$ üzerinde bir iç çarpım mıdır? $\mathbf{u} = \mathbf{v} = (1, -1)$ ile deneyin.
2. $[0, 1]$ üzerinde @eq:orth-integral iç çarpımıyla $x^2$ fonksiyonunun uzunluğunu bulun.
3. $w_1 = 2$ ve $w_2 = 3$ olan ağırlıklı çarpıma göre $(1, 1)$'e ortogonal, sıfırdan farklı bir vektör bulun.
:::
