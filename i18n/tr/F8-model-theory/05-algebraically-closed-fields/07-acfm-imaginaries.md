---
title: "Kümeler için kodlar"
source: content/F8-model-theory/05-algebraically-closed-fields/07-acfm-imaginaries.md
source_hash: "696e42e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 1 her yapıya sanal elemanları, yani tanımlanabilir denklik bağıntılarının sınıflarını ekledi (@def:mstr-eq). Her sınıfın bir kodu, yani onu belirleyen ve onun belirlediği gerçek elemanlardan oluşan bir sıralısı varsa yapıda sanal elemanlar elenir (@def:mstr-elimination-imaginaries). @ex:mstr-codes-field, bir cismin elemanlarından oluşan $\{a, b\}$ çiftini $(a + b, ab)$ ile kodlamıştı. Bu kısım önce her sonlu nokta kümesini, sonra cebirsel kapalı bir cismin her sanal elemanını kodlar.

## Sonlu kümeler

$x \in K^n$ ve yeni $u = (u_1, \dots, u_n)$ değişkenleri için $x \cdot u = x_1 u_1 + \dots + x_n u_n$ yazın. $k$ elemanlı sonlu bir $F \subseteq K^n$ kümesi için şunu tanımlayalım:
$$ G_F(t, u) = \prod_{a \in F} (t - a \cdot u) \in K[t, u_1, \dots, u_n] . $$
Bu polinom $k$ dereceli homojendir ve $t$'ye göre $k$ dereceli moniktir. $t, u_1, \dots, u_n$ değişkenlerinde $t^k$ dışındaki $k$ dereceli tek terimlilerin bir listesini sabitleyin. $d_F$, $G_F$'nin bu tek terimlilerdeki katsayılarının sıralısı olsun. Aynı uzunlukta bir $w$ sıralısı için $W_w$, $t^k$ ile listedeki tek terimlilerin $w$ katsayılarıyla toplamı olsun.

$\psi_{n, k}(x, w)$, $u$'nun bir polinomu olarak $W_w(x \cdot u, u) = 0$ olduğunu söylesin. $W_w(x \cdot u, u)$'yu açtığımızda her katsayı, $x$ ile $w$'nin tam sayı katsayılı bir polinomudur. Demek ki $\psi_{n, k}$, parametresiz denklemlerin bir tümel evetlemesidir.

::: lemma lem:acfm-finite-sets (Sonlu kümeler için kodlar)
$K$ bir cisim ve $F \subseteq K^n$, $k$ elemanlı olsun.

1. Her $w$ için $\psi_{n, k}(K, w)$ kümesinin en çok $k$ elemanı vardır.
2. $\psi_{n, k}(K, d_F) = F$'dir ve $d_F$, $\psi_{n, k}(K, w) \supseteq F$ olan tek $w$'dir.
3. $E$, $K^n$'nin noktalarından oluşan iki sıralı $k$-liyi, bileşenlerinin kümesi aynıysa ve ikisinin de $k$ farklı bileşeni varsa ya da hiçbirinin $k$ farklı bileşeni yoksa ilişkilendirsin. O zaman $d_F$, $F$'nin noktalarının her listesinin sınıfının bir kodudur.
:::

::: proof
$K[u]$ halkası üzerindeki çarpan teoremi gereğince (@prop:pring-factor-theorem) $\psi_{n, k}(x, w)$, ancak ve ancak $K[u][t]$ içinde $t - x \cdot u$, $W_w$'yi bölüyorsa geçerlidir. $K[u]$ halkası bir tamlık bölgesidir (@prop:pring-several-domain) ve $x \neq y$ için $x \cdot u \neq y \cdot u$'dur.

$y_1, \dots, y_j$, $\psi_{n, k}(K, w)$'nin farklı noktaları olsun. $i \leq j$ üzerinde tümevarımla, $t$'ye göre $k - i$ dereceli monik bir $V_i$ polinomu için $W_w = (t - y_1 \cdot u) \cdots (t - y_i \cdot u) V_i$ olduğunu gösteririz. $i = 0$ için $V_0 = W_w$ alın. $W_w = (t - y_1 \cdot u) \cdots (t - y_i \cdot u) V_i$ olsun ve $t = y_{i + 1} \cdot u$ koyun. Sol taraf $0$ olur, ilk $i$ çarpan ise $K[u]$'nun sıfırdan farklı elemanlarına dönüşür. Demek ki $V_i(y_{i + 1} \cdot u, u) = 0$'dır ve $t - y_{i + 1} \cdot u$, $V_i$'yi böler; bölme sonucu monik bir $V_{i + 1}$'dir.

1. $t$'ye göre monik bir polinomun $k - j \geq 0$ derecesi vardır, dolayısıyla $j \leq k$ olur.
2. $a \in F$ için $t - a \cdot u$ polinomu $W_{d_F} = G_F$'yi böler. $x \notin F$ için $G_F(x \cdot u, u) = \prod_{a \in F} (x - a) \cdot u \neq 0$'dır, çünkü $K[u]$ tamlık bölgesinde her çarpan sıfırdan farklıdır. Demek ki $\psi_{n, k}(K, d_F) = F$ olur. $\psi_{n, k}(K, w) \supseteq F$ ise $y_i$'leri $F$'nin $k$ noktası olarak alın. O zaman $V_k$, $t$'ye göre $0$ dereceli monik olmak üzere $W_w = G_F V_k$'dir, dolayısıyla $V_k = 1$ ve $w = d_F$ olur.
3. $E$ bağıntısı parametresiz bir denklik bağıntısıdır ve $F$'nin bir listesinin $X$ sınıfı, $F$'nin farklı noktalarından oluşan bütün sıralı $k$-lilerin kümesidir. $\psi'(x_1, \dots, x_k, w)$, $\bigwedge_i \psi_{n, k}(x_i, w) \wedge \bigwedge_{i < j} x_i \neq x_j$ olsun. 2. madde gereğince $\psi'(K, d_F) = X$ olur. $\psi'(K, w) = X$ ise $\psi_{n, k}(K, w) \supseteq F$'dir, dolayısıyla $w = d_F$ olur. Demek ki @lem:mstr-codes gereğince $d_F$ bir koddur.
:::

::: example ex:acfm-code (İki ve üç noktanın kodları)
$K^2$ içindeki $F = \{(0, 1), (1, 0)\}$ için $G_F = (t - u_2)(t - u_1) = t^2 - t u_1 - t u_2 + u_1 u_2$ elde ederiz.

$K^2$ içindeki $F = \{(0, 1), (1, 0), (1, 1)\}$ için şu geçerlidir:
$$ G_F = t^3 - 2 t^2 u_1 - 2 t^2 u_2 + t u_1^2 + 3 t u_1 u_2 + t u_2^2 - u_1^2 u_2 - u_1 u_2^2 . $$
Kod bu katsayıları listeler; $u_1^3$ ve $u_2^3$ tek terimlilerinde $0$ vardır. Tek değişken için $\{a_1, \dots, a_k\}$'nin kodu, $\prod_i (t - a_i u_1)$'in katsayılarının sıralısıdır. Bunlar, işaret farkıyla temel simetrik polinomların değerleridir, dolayısıyla $k = 2$ için @ex:mstr-codes-field örneğindeki $(a + b, ab)$'yi geri buluruz.
:::

@fig:acfm-code örneği gösterir.

::: figure fig:acfm-code {fig=f8-acfm-code width=0.95}
Solda: @ex:acfm-code örneğindeki üç noktanın kümesi. Sağda: her $a$ noktası için $t - a \cdot u$ çarpanı, $(u_1, u_2, t)$ uzayındaki bir düzlem üzerinde $0$'dır; resim bunun $u_2 = 1$'deki doğrusunu gösterir ve bu doğru $t = a_1 u_1 + a_2$'dir. Kod, üç düzlem üzerinde $0$ olan polinomdur. Resim öteki kesitleri ve karmaşık noktaları göstermez.
:::

## Bütün sanal elemanlar

Sonlu kümelerden bütün sanal elemanlara geçen adım bir lemma daha gerektirir. Bu lemmada $\operatorname{acl}$, $K^{\mathrm{eq}}$ içindeki cebirsel kapanıştır. @prop:mstr-closure-rules önermesinin 2. ve 4. kuralları her yapıda geçerlidir, dolayısıyla $K^{\mathrm{eq}}$ içinde de geçerlidir.

::: lemma lem:acfm-algebraic-point (Cebirsel kapanış üzerinde bir nokta)
$K$ cebirsel kapalı bir cisim, $B$, $K^{\mathrm{eq}}$'nun elemanlarından oluşan bir küme ve $X \subseteq K^n$, $K^{\mathrm{eq}}$ içinde $B$ üzerinde tanımlanabilen boş olmayan bir küme olsun. O zaman $X$'in, bütün bileşenleri $\operatorname{acl}(B)$ içinde olan bir noktası vardır.
:::

::: proof
$n$ üzerinde tümevarım yaparız. $n = 1$ olsun. $B$ üzerindeki bir formül sonlu sayıda $\pi_{E_i}(c_i)$ sanal elemanını kullanır. @prop:mstr-eq-formulas gereğince $X$, parametreleri gerçek elemanlardan oluşan $c_i$ sıralıları olmak üzere $K$ içinde tanımlanabilirdir. Demek ki @cor:acfm-line gereğince $X$ sonlu ya da sonlu tümleyenlidir. $X$ sonluysa bütün noktaları $\operatorname{acl}(B)$ içindedir. $X$ sonlu tümleyenli ise $K$'nin asal cisim üzerinde cebirsel olan elemanlarının $Q$ kümesini kullanırız. Bu, cebirsel kapalı bir cisimdir (@prop:aclo-qbar-closed), dolayısıyla Kısım 5.2 gereğince sonsuzdur. @thm:acfm-closure gereğince $Q = \operatorname{acl}^{K}(\emptyset)$ olur. Niceleyicileri $P$ ile sınırlanmış bir $\mathcal{L}$-formülü, $K^{\mathrm{eq}}$ içinde $K$ içindekiyle aynı kümeyi tanımlar, dolayısıyla 2. kural gereğince $Q \subseteq \operatorname{acl}(\emptyset) \subseteq \operatorname{acl}(B)$ olur. Sonlu tümleyenli $X$ kümesi sonsuz $Q$ kümesiyle kesişir.

$n \geq 2$ olsun. $X$'in noktalarının ilk bileşenlerinin $X_1$ kümesi boş değildir ve $B$ üzerinde tanımlanabilirdir. $n = 1$ durumu gereğince bir $a_1 \in \operatorname{acl}(B)$ elemanını içerir. $\{ y \in K^{n - 1} : (a_1, y) \in X \}$ kümesi boş değildir ve $B \cup \{a_1\}$ üzerinde tanımlanabilirdir. Tümevarımla bu kümenin, bileşenleri $\operatorname{acl}(B \cup \{a_1\})$ içinde olan bir $y$ noktası vardır. 2. ve 4. kurallar gereğince bu kapanış $\operatorname{acl}(\operatorname{acl}(B)) = \operatorname{acl}(B)$'nin içindedir. Demek ki $(a_1, y)$ aradığımız noktadır.
:::

::: theorem thm:acfm-imaginaries (Sanal elemanların elenmesi)
$\operatorname{ACF}$ teorisinde sanal elemanlar elenir.
:::

::: proof
$K \models \operatorname{ACF}$ olsun ve $E$, sıralı $n$-liler üzerinde olmak üzere $e = a / E$ bir sanal eleman olsun. $a$'nın $X$ sınıfı, $e$ üzerinde $\pi_E(x) = e$ ile tanımlanır. @lem:acfm-algebraic-point gereğince bütün bileşenleri $\operatorname{acl}(e)$ içinde olan bir $b \in X$ vardır. Her $j$ için $e$ üzerinde tanımlanabilen ve $b_j$'yi içeren sonlu bir $S_j \subseteq K$ kümesi seçin. O zaman $F = (S_1 \times \dots \times S_n) \cap X$ sonludur, $b$'yi içerir ve $e$ üzerinde bir $\chi(x, e)$ formülüyle tanımlanır. $k = \lvert F \rvert$ ve $d = d_F$ olsun.

@lem:acfm-finite-sets lemmasının 2. maddesi gereğince $d$, bütün gerçek $x$'ler için $\psi_{n, k}(x, w) \leftrightarrow \chi(x, e)$ olacak biçimdeki gerçek elemanlardan oluşan tek $w$ sıralısıdır. Demek ki $d$'nin her bileşeni $\operatorname{dcl}(e)$ içindedir. $\emptyset \neq F \subseteq X$ olduğundan $e$, $\exists x \, (\psi_{n, k}(x, d) \wedge \pi_E(x) = z)$ olan tek $z$'dir. Demek ki $e \in \operatorname{dcl}(d)$'dir ve $d$, $e$'nin bir kodudur.
:::

İspat, sonsuz olabilen $X$'in kendisini kodlamaz. $X$'in içinde $e$ üzerinde tanımlanan sonlu bir küme bulur ve $e$, bu kümenin her noktasının sınıfıdır. Eleme ispata @cor:acfm-line ile girer. $Q \subseteq \operatorname{acl}(\emptyset)$ kapsaması ise yalnızca kökleri sayar.

::: example ex:acfm-imaginary-square (Kodu üzerinde noktası olmayan bir sınıf)
$K$'nin karakteristiği $2$'den farklı olsun ve $x \mathrel{E} y$, $x^2 = y^2$ desin. $a \neq 0$ için $a$'nın sınıfı $\{a, -a\}$'dır ve ispat, kodu $(0, -a^2)$ olan $G_F = t^2 - a^2 u_1^2$'yi verir. $\mathbb{C}$ içinde $a = i$ için kod $(0, 1)$'dir; bu $\operatorname{dcl}(\emptyset)$ içindedir, $\pm i$ ise değildir. Demek ki sınıfın $\operatorname{dcl}(e)$ içinde bir noktası olmayabilir ve ispat $\operatorname{acl}(e)$'yi kullanmak zorundadır.
:::

::: check chk:acfm-imaginaries
1. $K^2$ içindeki $F = \{(1, 2), (3, 4)\}$ için $t u_1, t u_2, u_1^2, u_1 u_2, u_2^2$ tek terimlileriyle $d_F$'yi hesaplayın.
2. $\mathbb{C}$ içinde $(x_1, x_2) \mathrel{E} (y_1, y_2)$, $x_1 - x_2 = y_1 - y_2$ desin. Genel ispatı kullanmadan $(a_1, a_2)$'nin sınıfının bir kodunu verin.
3. @lem:acfm-algebraic-point ispatı $K$'nin cebirsel kapalı olduğunu nerede kullanır?
:::
