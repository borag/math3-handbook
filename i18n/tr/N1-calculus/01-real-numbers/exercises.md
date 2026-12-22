---
title: Alıştırmalar
source: content/N1-calculus/01-real-numbers/exercises.md
source_hash: "7b16580c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:reals-abs-inequalities {level=1}
Her eşitsizliği sağlayan gerçek $x$ sayılarının kümesini bir aralık ya da aralıkların birleşimi olarak yazın.

1. $\lvert x + 1 \rvert < 3$.
2. $\lvert 3x - 2 \rvert \ge 4$.
3. $\lvert x \rvert < \lvert x - 4 \rvert$.
4. $\lvert x - 1 \rvert + \lvert x + 2 \rvert \le 5$.
:::

::: exercise exr:reals-sup-inf-sets {level=1}
Her kümenin varsa supremumunu ve infimumunu bulun ve bunların maksimum ya da minimum olup olmadığını söyleyin.

1. $\{ 1/n : n = 1, 2, 3, \dots \}$.
2. $\{ (n - 1)/(n + 1) : n = 1, 2, 3, \dots \}$.
3. $\{ x \in \mathbb{R} : x^2 < 3x \}$.
4. $\{ (-1)^n (1 - 1/n) : n = 1, 2, 3, \dots \}$.
5. $\{ x \in \mathbb{Q} : x^3 < 8 \}$.
:::

::: exercise exr:reals-order-axioms {level=1}
Her önermeyi @def:reals-ordered-field içindeki aksiyomlardan ve @prop:reals-order-rules içindeki kurallardan ispatlayın. Her adımda kullandığınız kuralın adını yazın.

1. $0 < x < 1$ ise $0 < x^2 < x$ olur.
2. $x < y$ ise $x < (x + y)/2 < y$ olur.
3. $x \ge 0$, $y \ge 0$ ve $x^2 < y^2$ ise $x < y$ olur.
:::

::: exercise exr:reals-floor {level=1}
1. $\lfloor 3.99 \rfloor$, $\lfloor -3.01 \rfloor$, $\lfloor 100/7 \rfloor$ ve $\lfloor -100/7 \rfloor$ değerlerini hesaplayın.
2. Her $x$ gerçek sayısı ve her $n$ tam sayısı için $\lfloor x + n \rfloor = \lfloor x \rfloor + n$ olduğunu gösterin.
3. $\lfloor x + y \rfloor \neq \lfloor x \rfloor + \lfloor y \rfloor$ olacak şekilde $x$ ve $y$ gerçek sayılarını bulun.
:::

::: exercise exr:reals-sup-sum {level=2}
Boş olmayan $A$ ve $B$ gerçek sayı kümeleri için $A + B = \{ a + b : a \in A, b \in B \}$ olsun. $A$ ve $B$ üstten sınırlı ise $\sup (A + B) = \sup A + \sup B$ olduğunu ispatlayın.
:::

::: exercise exr:reals-irrationals-dense {level=2}
İrrasyonel sayıların $\mathbb{R}$ içinde yoğun olduğunu ispatlayın: $x < y$ olan her $x, y$ gerçek sayısı için $x < z < y$ olan bir $z$ irrasyonel sayısı vardır. @thm:reals-rationals-dense içindeki sonucu $x/\sqrt{2}$ ve $y/\sqrt{2}$ sayılarına uygulayın.
:::

::: exercise exr:reals-reverse-triangle {level=2}
Her $x$ ve $y$ gerçek sayısı için $\bigl\lvert \lvert x \rvert - \lvert y \rvert \bigr\rvert \le \lvert x - y \rvert$ olduğunu ispatlayın. Eşitsizliğin kesin olduğu bir örnek verin ve eşitliğin ne zaman sağlandığını sözle söyleyin.
:::

::: exercise exr:reals-sup-scaled {level=2}
$A$ boş olmayan sınırlı bir gerçek sayı kümesi ve $c$ bir gerçek sayı olsun. $cA = \{ ca : a \in A \}$ olsun. $c > 0$ iken $\sup (cA) = c \sup A$ olduğunu, $c < 0$ iken $\sup (cA) = c \inf A$ olduğunu ispatlayın.
:::

::: exercise exr:reals-epsilon-room {level=2}
1. $x$ ve $y$ gerçek sayı olsun ve her $\varepsilon > 0$ için $x \le y + \varepsilon$ olsun. $x \le y$ olduğunu ispatlayın.
2. Her $\varepsilon > 0$ için $\lvert x - y \rvert < \varepsilon$ ise $x = y$ olduğunu çıkarın.
3. Birinci önerme, $x$, $y$ ve $\varepsilon$ rasyonel alınarak $\mathbb{Q}$ içinde de doğru mudur?
:::

::: exercise exr:reals-complex-not-ordered {level=2}
$\mathbb{C}$ karmaşık sayılar cisminin O1'den O4'e kadar olan kuralları sağlayan bir sıralaması olmadığını ispatlayın. $i$ sayısı için @prop:reals-order-rules içindeki madde 3'ü kullanın.
:::

::: exercise exr:reals-interval-uncountable {level=2}
$a < b$ olsun. $[a, b]$ ve $(a, b)$ aralıklarının sayılamaz olduğunu ispatlayın. $t \mapsto a + (b - a)t$ dönüşümünden ve @thm:reals-uncountable içindeki sonuçtan yararlanın.
:::

::: exercise exr:reals-sqrt-digits {level=2 compute=true}
1. @sec:real-roots içindeki Go fonksiyonu `SqrtBisect`'i ya da kesin rasyonel sayılarla yazdığınız kendi programınızı kullanarak $\sqrt{2}$ sayısını 30 ondalık basamağa kadar hesaplayın. $(b - a)/2^k$ sınırına göre $[1, 2]$ aralığından başlayarak kaç adım gerekir?
2. $m^2 < x$ testini $m^3 < x$ olarak değiştirin ve 2'nin küpkökünü 20 basamağa kadar hesaplayın.
3. 10, 50 ve 100 adımdan sonra sol uç noktanın paydasının basamak sayısını yazdırın. Bu sayı nasıl büyüyor?
:::

::: exercise exr:reals-bisection-proof {level=3}
$x > 0$ olsun ve $[a_k, b_k]$, $a_0 = 0$ ve $b_0 = 1 + x$ ile başlayan @alg:reals-bisection-sqrt içindeki aralıklar olsun. $y$, @prop:reals-nested-intervals ile verilen ortak nokta olsun. @thm:reals-nth-root içindeki sonucu kullanmadan $y^2 = x$ olduğunu ispatlayın. Önce $b_k^2 - a_k^2$ için bir sınır bulun.
:::

::: exercise exr:reals-nested-implies-complete {level=3}
$F$, Arşimet özelliğine sahip sıralı bir cisim olsun: her $x \in F$ için $n > x$ olan bir $n$ doğal sayısı vardır. $F$ içinde iç içe, kapalı ve sınırlı aralıklardan oluşan her zincirin bir ortak noktası olduğunu varsayın. $F$ cisminin tam olduğunu ispatlayın. Üstten sınırlı, boş olmayan bir $A$ kümesinden başlayın ve $a$ sayısı $A$ için bir üst sınır olmayan, $b$ sayısı bir üst sınır olan $[a, b]$ aralığını ikiye bölün.
:::

::: exercise exr:reals-rational-functions {level=3}
$F$, $q \neq 0$ olmak üzere gerçek katsayılı polinomların $p(t)/q(t)$ kesirlerinden oluşan cisim olsun. $p$ ve $q$ polinomlarının baş katsayıları aynı işaretliyse $p/q$ kesrine pozitif deyin ve $g - f$ pozitif olduğunda $f < g$ yazın.

1. Bunun iyi tanımlı olduğunu gösterin: $p/q$ yerine $(rp)/(rq)$ yazdığınızda işaret değişmez.
2. Bu sıralamanın O1'den O4'e kadar olan kuralları sağladığını gösterin.
3. Her $n$ doğal sayısı için $t > n$ olduğunu ve $\{1, 2, 3, \dots\}$ kümesinin $F$ içinde en küçük üst sınırı olmadığını gösterin.
:::

::: exercise exr:reals-diagonal {level=3}
Ondalık gösterimlerle @thm:reals-uncountable için ikinci bir ispat verin. $[0, 1)$ aralığındaki $x_1, x_2, \dots$ sayı listesinden, $x_n$ sayısının $n$. ondalık basamağı 5 değilse $d_n = 5$, 5 ise $d_n = 4$ alarak $y = 0.d_1 d_2 d_3 \dots$ sayısını tanımlayın. $y$ sayısının listede olmadığını ispatlayın. İspat, $y$ sayısında 0 ya da 9 basamağı bulunmadığını nerede kullanıyor?
:::

::: exercise exr:reals-unique-outline {level=3}
$F$ ve $G$ sıralı cisimler olsun ve $\phi : F \to G$, $\phi(x + y) = \phi(x) + \phi(y)$, $\phi(xy) = \phi(x)\phi(y)$ ve $\phi(1) = 1$ koşullarını sağlayan bir dönüşüm olsun.

1. $\phi(0) = 0$ ve $\phi(-x) = -\phi(x)$ olduğunu, $x \neq 0$ için de $\phi(x^{-1}) = \phi(x)^{-1}$ olduğunu ispatlayın.
2. $m$ ve $n \ge 1$ tam sayıları için $\phi(m/n) = m/n$ olduğunu ispatlayın. Burada soldaki $m/n$, $F$ cisminin elemanı, sağdaki $m/n$ ise $G$ cisminin elemanıdır.
3. $F = G = \mathbb{R}$ olsun. Ancak ve ancak $x$ bir kare ise $x \ge 0$ olduğunu kullanarak $\phi$ dönüşümünün sıralamayı koruduğunu, sonra da her $x$ için $\phi(x) = x$ olduğunu ispatlayın.
:::

::: exercise exr:reals-dedekind {level=4 source=rudin1976}
@sec:constructions-of-r kısmında anlatılan, $\mathbb{R}$'nin Dedekind kesimleriyle inşasını ayrıntılı olarak yapın. Kesimlerin sıralamasını, toplamını ve çarpımını tanımlayın. Kesimlerin tamlık aksiyomunu sağlayan sıralı bir cisim oluşturduğunu ve $r \mapsto r^*$ dönüşümünün toplamları, çarpımları ve sıralamayı koruduğunu ispatlayın. Rudin'in birinci bölümünün eki size yol gösterir [@rudin1976, Bölüm 1, ek].
:::

## Konuşalım

- Tamlık aksiyomunun neden sayılar hakkında değil de kümeler hakkında konuştuğunu bir arkadaşınızla tartışın. Tek bir sayı hakkındaki hangi önerme, varsa, onun yerini alabilir?
- $0.999\dots = 1$ eşitliğinin neden doğru olduğunu, sonsuz ondalık gösterimlerle aritmetik yapmadan, iç içe aralıklarla bir arkadaşınıza açıklayın.
- Bir bilgisayarın bir gerçek sayıyı saklayıp saklayamayacağını tartışın. `SqrtBisect` neyi saklar ve size $\sqrt{2}$ hakkında ne verir?
- Birine, iki gerçek sayı arasında her zaman bir rasyonel sayı bulunduğunun ispatını öğretin. $x = 0.3$ ve $y = 0.35$ için $1/n$ adımlı ızgarayı ona çizdirin.
- Küçük bir proje: Dedekind'in süreklilik üzerine yazdığı makaleyi okuyun [@dedekind1872]. Makalenin sonuna doğru, kesimlerden önce kimsenin $\sqrt{2} \cdot \sqrt{3} = \sqrt{6}$ eşitliğini ispatlamadığını söyler. Onun neyi eksik bulduğu üzerine yarım sayfa yazın ve bu eşitliği @thm:reals-nth-root ile ispatlayın.
