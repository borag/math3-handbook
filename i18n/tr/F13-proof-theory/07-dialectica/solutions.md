---
title: Çözümler
source: content/F13-proof-theory/07-dialectica/solutions.md
source_hash: "13ed4255"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dial-opening

1. Değerler $16, 9, 4, 1, 0, 0, \dots$'dır. İkinci ispat $i = 4$'te durur, çünkü $f(4) = 0 \le f(5) = 0$'dır ve önceki bütün adımlar aşağı gider. Birinci ispat her $i \ge 4$'ü verebilir, çünkü en küçük değer olan 0 bütün bu yerlerde durur.
2. $i = 0$: $K(0) = 1$ ve $f(1) = 6 < 7$, demek ki 1'e gidin. $i = 1$: $K(1) = 3$ ve $f(3) = 4 < 6$, demek ki 3'e gidin. $i = 3$: $K(3) = 7$ ve $f(7) = 4$, 4'ten küçük değildir. Yürüyüş $i = 3$'te durur.
3. $s$ girdisi için $e$'yi yalnızca $s$ adım çalıştırır ve sonra cevabını verir. $e$'nin durmasını hiçbir zaman beklemez.
:::

::: answer chk:dial-heyting

1. $\neg \forall x \, \neg \forall y \, (f(x) \le f(y))$. Şunu söyler: her $x$'in, en küçük değerin yeri olmakta başarısız olması olanaksızdır. Böyle bir yer söylemez.
2. RAA kuralı. İspat onu @prop:cuho-double-negation içindeki RAA durumuyla ele alır: $\bot$'nin $\neg A^N$ ile bir türetiminden $\neg \neg A^N$'yi elde ederiz ve @lem:dial-stable $A^N$'yi verir.
3. $\neg \neg B$, $\mathsf{HA}$'da $B$'den daha zayıftır. $B$'nin çürütülemeyeceğini söyler ve $B$ sonucunu çıkarmak için RAA gerekirdi. Bir teori hiçbir karşı örnek olmadığını ispatlayabilir ve yine de bir delili olmayabilir.
:::

::: answer chk:dial-realizability

1. $x$ girdisi için $\langle x \cdot x, 0 \rangle$ veren bir programın numarası. Birinci parça tanıktır ve 0 doğru eşitliği gerçekler.
2. Bütün sayılar. Madde 1 gereğince hiçbir sayı $A$'yı gerçeklemez, dolayısıyla madde 4'teki koşul hiçbir zaman test edilmez.
3. $\vee$'nin elemesi kuralında seçilmeyen dal tanımsız olabilir. $\rightarrow$'nin girişinde $\Lambda b . \, t_1(b)$ programı, $b$ hiçbir şeyi gerçeklemiyorsa sonsuza kadar çalışabilir. Tümevarımın $r$ fonksiyonunun tanımlı olduğu da yalnızca $\vec{a}$ gerçekleyicilerse kesindir.
:::

::: answer chk:dial-friedman

1. $\bigl( ((x = 0) \vee C) \rightarrow C \bigr) \rightarrow C$. Madde 3 gereğince, $P = \neg \neg (x = 0)$ için, bu $\neg \neg (x = 0) \vee C$'ye, dolayısıyla $x = 0 \vee C$'ye denktir.
2. 84'ün 84'ten küçük en büyük böleni 42'dir, sonra 21 ve 7 gelir. 7 sayısının $2 \le e < 7$ olan bir $e$ böleni yoktur. Demek ki çalışma $84, 42, 21, 7$'dir.
3. $\exists z \, (P \vee C)$'den $\exists z \, P \vee C$'ye adımda. Zaten çevirinin kendisi $C$'de geçmeyen bir $z$ ister. $z$, $C$'de serbest olsaydı $C$'yi niceleyicinin dışına alamazdık.
:::

::: answer chk:dial-modified

1. Öncülün delili $\mathbb{N} \to \mathbb{N}$ tipinde bir fonksiyon, sonucun delili bir sayıdır. Demek ki gerçekleyici, düzeyi 2 olan $(\mathbb{N} \to \mathbb{N}) \to \mathbb{N}$ tipinde bir terimdir.
2. $\mathbb{N} \to \mathbb{N}$'nin düzeyi 1'dir, $(\mathbb{N} \to \mathbb{N}) \to \mathbb{N}$'ninki 2'dir, dolayısıyla bütün tipin düzeyi 3'tür. Ağaç üç kez sola gider.
3. T sisteminin bir terimidir ve T sisteminin her teriminin bir normal biçimi vardır (@thm:indt-system-t-sn). Kleene'nin bir gerçekleyicisi herhangi bir programdır ve tanım yalnızca, delil olan girdilerde durmasını ister.
:::

::: answer chk:dial-interpretation

1. $A^D = \exists X \, \forall y \; \bigl( f (X y) = 0 \rightarrow g y = 0 \bigr)$. $g y \ne 0$ ise, yani $y$ sonuca bir karşı örnekse, $X y$ öncüle bir karşı örnektir: $f(X y) \ne 0$.
2. $A_D(u, x)$'i birinci $x$ için test edin. Sağlanmıyorsa ihtiyacımız olan itiraz bu $x$'tir. Sağlanıyorsa ikinci $x$'i alın.
3. $B = \lambda X . \, \underline{7}$. Bu $b$ bütün itirazlara karşı iyidir, bu yüzden $X$'e bakması gerekmez.
:::

::: answer chk:dial-soundness

1. Önce son iki itirazı birleştirirsek iki. Birinci test birinci itiraz ile geri kalanlar arasında, ikincisi öbür iki itiraz arasında seçim yapar.
2. $V$ terimi aşağı iner: $A$'nın $a$ tanığını $B$'nin $V a$ tanığına çevirir. $X$ terimi yukarı çıkar: $V a$'ya $y$ itirazını $a$'ya $X a y$ itirazına çevirir.
3. $S_i(S x, y)$ değeri $S_i(x, \cdot)$'yi $y$'den başka bir yerde, $p(x, U(x), y)$'de kullanır. Demek ki özyineleme $\lambda y . \, S_i(x, y)$ fonksiyonunun bütününü saklamalıdır, yalnızca değerlerinden birini değil.
:::

::: answer chk:dial-system-t

1. $\forall x \, \exists y \, Q(x, y)$ cümlesi; burada $Q(x, y)$, $y$'nin $t \, \underline{x}$'ten bir sayı terimine giden bir adım dizisi olduğunu söyler. Formüller $C_{\mathbb{N}}$, $t$ ve $\lambda r . \, S (S r)$ için $C_{\mathbb{N} \to \mathbb{N}}$ ve özyineleyicinin adım fonksiyonu için $C_{\mathbb{N} \to \mathbb{N} \to \mathbb{N}}$'dir.
2. Bütün $\sigma$ tipleri için birden bir tek $C(a, \sigma)$ formülü gerekirdi, ama $C_\sigma$ her okla yeni bir niceleyici alır. $s$'nin parçaları üzerindeki tümevarımın da böyle bir formül için $\mathsf{PA}$'nın içinde yapılması gerekirdi.
3. Hayır. $V$ böyle bir terim olsun. $\mathbb{N} \to \mathbb{N}$ tipindeki kapalı bir $t$ teriminin $n$ kodunu $t \, \underline{n}$'nin koduna götüren fonksiyon ilkel özyinelemelidir, dolayısıyla T sisteminde onun için bir $d$ terimi vardır. O zaman $t = \lambda n . \, S (V (d n))$ kapalı bir terimdir. Kodu $m$ ise $t \, \underline{m}$'nin değeri, $V (d m)$'nin değerinin 1 fazlasıdır, bu da $t \, \underline{m}$'nin değerinin 1 fazlasıdır.
:::

::: answer chk:dial-computing

1. $m$ üzerindeki özyineleme tümevarımdır. “$f(n) \le f(K n)$ midir?” sorusu @lem:dial-contraction lemmasının testidir, çünkü $h$ varsayımı adımda iki kez kullanılır. $K = \lambda n . \, S n$ terimi modus ponens yoluyla girer. $n = 0$ başlangıcı ve $f(0)$ sayısı ispatın son satırından, $\forall$'nin elemesinin bir kullanımından gelir.
2. Yürüyüş $n = 0$'da durur: 0'dan 5'e penceredeki bütün $a_i$'ler 1'dir. Ama $n = 0$, @eq:dial-cauchy koşulunu sağlamaz, çünkü $a_0 - a_{20} = 1$'dir. Pencere sakindir, dizi ise durulmamıştır.
3. $g$'nin, bütün $g$'ler için $f(Y(g)) \le f \bigl( g(Y(g)) \bigr)$ olan bir $Y$ fonksiyonelini ister. Bu, $K$ yerine $g$ konmuş @eq:dial-weak-minimum formülüdür.
:::

## Alıştırmalar

::: solution exr:dial-excluded-middle-negative
$(P \vee \neg P)^N$, $\neg (\neg P \wedge \neg \neg P)$'dir. $\neg P \wedge \neg \neg P$'yi varsayalım. Sağ parça $\neg P \rightarrow \bot$'dir ve sol parça onun öncülüdür. Demek ki $\bot$ çıkar ve varsayımı kapatırız. Bu türetim yalnızca $\wedge$ ve $\rightarrow$ kurallarını kullanır.
:::

::: solution exr:dial-swap
Kleene anlamında $\Lambda a . \, \langle (a)_1, (a)_0 \rangle$ sayısı cümleyi gerçekler. $a$, $A \wedge B$'yi gerçekliyorsa $(a)_1$ $B$'yi, $(a)_0$ da $A$'yı gerçekler.

Değiştirilmiş gerçekleyiciler listelerdir. $s$, $A$ için delilin, $t$ de $B$ için delilin yerini tutsun. Terimler $\lambda s . \lambda t . \, t$ ve $\lambda s . \lambda t . \, s$'dir.

Gödel'in yorumunda bu ikisi $V$ terimidir. $B \wedge A$'ya bir itiraz, $y$ $B$ için ve $x$ $A$ için olmak üzere bir $y, x$ ikilisidir. $X$ terimi onu $A \wedge B$'ye bir itiraza çevirmelidir: $X \, s \, t \, y \, x$, $x, y$ ikilisidir. O zaman $A_D(s, x) \wedge B_D(t, y)$ öncülü $B_D(t, y) \wedge A_D(s, x)$'i gerektirir.
:::

::: solution exr:dial-realizer-types

1. $\mathbb{N} \to \mathbb{N}$ tipinde bir terim, düzey 1.
2. $\exists x \, \forall y \, P$ için delil bir tek $x$ sayısıdır. Demek ki gerçekleyici $\mathbb{N} \to \mathbb{N}$ tipinde bir terimdir, düzey 1.
3. $\forall x \, \exists y \, P \rightarrow \exists z \, Q$ öncülünün delili $(\mathbb{N} \to \mathbb{N}) \to \mathbb{N}$ tipindedir. Demek ki gerçekleyici $\bigl( (\mathbb{N} \to \mathbb{N}) \to \mathbb{N} \bigr) \to \mathbb{N}$ tipindedir, düzey 3.
:::

::: solution exr:dial-forall-exists
$\exists y \, P(x, y)$ formülü, $y$ tanığıyla, kendi yorumudur. $\forall$ maddesi $A^D = \exists Y \, \forall x \, P(x, Y x)$'i verir. @eq:dial-double-negation gereğince
$$ (\neg A)^D = \exists X \, \forall Y \; \neg P \bigl( X Y, \, Y (X Y) \bigr) . $$
$\neg A$'nın bir tanığı bir $X$ fonksiyonelidir. Biri bir $Y$ fonksiyonunun her $x$ için bir $y$ bulduğunu iddia ettiğinde $X$, $Y$'den, $Y$'nin yanlış olduğu bir $x = X Y$ yeri hesaplar.
:::

::: solution exr:dial-equality-decidable
*Her sayı 0 ya da bir ardıldır.* $A(y)$, $y = 0 \vee \exists z \, (y = S(z))$ olsun. $0 = 0$ olduğundan $A(0)$ sağlanır. $A(S(y))$, $z = y$ ile sağlanır ve $A(y)$ varsayımına ihtiyacımız yoktur. Tümevarım kuralı gereğince $\mathsf{HA} \vdash A(y)$.

*İddia.* $B(x)$, $\forall y \, (x = y \vee \neg \, x = y)$ olsun. $x$ üzerinde tümevarım kullanırız. İki durumda da $A(y)$'ye $\vee$'nin elemesini uygularız.

$B(0)$ için: $y = 0$ ise $0 = y$. $y = S(z)$ ise $0 = y$, birinci aksiyomun çürüttüğü $S(z) = 0$'ı verirdi. Demek ki $\neg \, 0 = y$.

$B(S(x))$ için $B(x)$'i varsayalım. $y = 0$ ise $S(x) = y$, $S(x) = 0$'ı verirdi, demek ki $\neg \, S(x) = y$. $y = S(z)$ ise $B(x)$'i $z$ için kullanın. $x = z$ ise eşitlik kuralları gereğince $S(x) = S(z) = y$. $\neg \, x = z$ ise $S(x) = y$, $S(x) = S(z)$'yi ve ikinci aksiyom gereğince $x = z$'yi verirdi. Demek ki $\neg \, S(x) = y$.

$=$'in simetrisi eşitliğin iki kuralından çıkar. $s = t$ için $x$ ve $y$ yerine herhangi iki terim koyun.
:::

::: solution exr:dial-pa-not-ha
$\mathsf{PA}$'da $C \vee \neg C$ formülü her $C$ için bir teoremdir. $C = \neg H(e)$ alın.

$\mathsf{HA}$'nın cümleyi ispatladığını varsayalım. @thm:dial-realizability gereğince bir $d$ sayısı onu gerçekler. $c = \varphi_d(e)$ olsun. $(c)_0 = 0$ ise $\neg H(\bar{e})$ gerçeklenir, dolayısıyla $H(\bar{e})$ gerçeklenmez. @cor:dial-no-excluded-middle ispatındaki gibi $e$, $e$ girdisinde durmaz. $(c)_0 \ne 0$ ise $\neg \neg H(\bar{e})$ gerçeklenir. Demek ki $\neg H(\bar{e})$ gerçeklenmez ve bu, bir sayının $H(\bar{e})$'yi gerçeklediği anlamına gelir. O zaman $e$, $e$ girdisinde durur. Demek ki $e \mapsto (\varphi_d(e))_0$ durma problemine karar verir ve @thm:halt-halting bunu dışlar.
:::

::: solution exr:dial-exists-to-exists
İki yanın da itirazı yoktur. Demek ki $A^D = \exists Y \, \forall x \; \bigl( P(x) \rightarrow Q(Y x) \bigr)$. $Y \mathrel{\mathbf{mr}} A$ formülü $\forall x \, (P(x) \rightarrow Q(Y x))$'tir. İki okuma burada uyuşur. Yalnızca bir öncülün itirazları olduğunda ayrılırlar.

Örnek için $Y = \lambda x . \, x$ alın. $x \cdot x = n$ ise $x \cdot x \cdot x \cdot x = n \cdot n$.
:::

::: solution exr:dial-both-arguments

1. $A$, $\exists u \, \forall x \, (x \le u)$ olsun. Yanlıştır, dolayısıyla $\neg A$ doğrudur. $\neg A$'nın bir tanığı, bütün $u$'lar için $\neg (X u \le u)$ olan bir $X$'tir. $X = \lambda u . \, S u$ terimi böyledir. Bütün $u$'lar için $X u = c$ ise iddia $u = c$ için sağlanmaz.
2. Yorum, $f(X f y) = 0 \rightarrow f y = 0$ olan bir $X$ ister ve $X = \lambda f . \lambda y . \, y$ bir tanıktır. Kapalı bir $X$ teriminin bütün $f$ ve $y$ için $f(X f) = 0 \rightarrow f y = 0$'ı sağladığını varsayalım. Bir $e$ programı için $f_e(s)$, $\mathrm{Run}(e, e, s)$'nin karakteristik terimi olsun. Demek ki ancak ve ancak $e$, $e$ girdisinde durmuyorsa $f_e$ her yerde 0'dır. $c = X f_e$ sayısı, terimlerin adımlarıyla $e$'den hesaplanabilir. $f_e(c) \ne 0$ ise $e$, $e$ girdisinde durur. $f_e(c) = 0$ ise $f_e$ her yerde 0'dır ve $e$, $e$ girdisinde durmaz. Demek ki durma problemine karar verebilirdik; bu, @thm:halt-halting ile çelişir.
:::

::: solution exr:dial-induction-realizer
Öncülün delili bir ikilidir: $A(0)$ için $\sigma$ tipinde bir $a$ ve adım için $\mathbb{N} \to \sigma \to \sigma$ tipinde bir $g$. Sonuç $\mathbb{N} \to \sigma$ tipinde bir fonksiyon gerektirir. Şunu alın:
$$ r = \lambda a . \lambda g . \lambda x . \, R_\sigma \, a \, g \, x . $$
$\mathsf{HA}^\omega$'da şunu göstermeliyiz: $a \mathrel{\mathbf{mr}} A(0)$ ve $\forall x \, \forall v \, \bigl( v \mathrel{\mathbf{mr}} A(x) \rightarrow g x v \mathrel{\mathbf{mr}} A(S x) \bigr)$ ise bütün $x$'ler için $r a g x \mathrel{\mathbf{mr}} A(x)$. $x$ üzerinde tümevarım kullanırız. $r a g 0$ terimi $a$'ya çevrilebilir. $r a g (S x)$ de $g x (r a g x)$'e çevrilebilir. Hipotez gereğince $r a g x \mathrel{\mathbf{mr}} A(x)$, dolayısıyla $g x (r a g x) \mathrel{\mathbf{mr}} A(S x)$.
:::

::: solution exr:dial-choice-numbers

1. Öncül için delil, $\forall x \, \bigl( T x \mathrel{\mathbf{mr}} A(x, Y x) \bigr)$ olan bir $Y, T$ listesidir. Sonuç için delil, $\forall x \, A(x, Y' x)$ için bir $T'$ deliliyle birlikte bir $Y'$ fonksiyonudur ve bu, $\forall x \, \bigl( T' x \mathrel{\mathbf{mr}} A(x, Y' x) \bigr)$ demektir. Demek ki $Y' = Y$ ve $T' = T$ doğrudur.
2. $a$, $\forall x \, \exists y \, A(x, y)$'yi gerçeklesin. O zaman her $x$ için $\varphi_a(x)$ tanımlıdır, birinci parçası $y$ bir sayıdır ve ikinci parçası $A(\bar{x}, \bar{y})$'yi gerçekler. $e = \Lambda x . \, (\varphi_a(x))_0$ olsun. $a$'dan hesaplanabilir. $e$ programı her $x$'te durur. Demek ki bir arama, çalışmasının $s(x)$ kodunu bulur ve $U(s(x)) = (\varphi_a(x))_0$'dır. 0 sayısı doğru olan $\mathrm{Run}(e, x, s(x))$ eşitliğini gerçekler. Demek ki
$$ \bigl\langle e , \ \Lambda x . \, \langle s(x), \langle 0, (\varphi_a(x))_1 \rangle \rangle \bigr\rangle $$
sayısı sonucu gerçekler ve $a$'dan hesaplanabilir. Parametreli bir örnek için öne parametrelerin $\Lambda$'larını koyun.

3. $\mathsf{HA}$, şemanın sonlu sayıda cümlesiyle birlikte $\bot$'yi ispatlasaydı @thm:dial-realizability onların gerçekleyicilerinden $\bot$'nin bir gerçekleyicisini verirdi. $\mathsf{PA}$'da $A(x, y)$, “$y = 0$ ve $x$, $x$ girdisinde durur ya da $y = 1$ ve $x$, $x$ girdisinde durmaz” formülü olsun. $\mathsf{PA}$, $\forall x \, \exists y \, A(x, y)$'yi ispatlar. Tezle birlikte, durma problemine karar veren bir program olurdu. @thm:halt-halting ispatı bunu çürütür ve bu ispat $\mathsf{PA}$ içinde yazılabilir.
:::

::: solution exr:dial-markov-modified
$\exists s \, \mathrm{Run}(e, e, s)$ için delil, $\mathrm{Run}(e, e, s)$'yi sağlayan bir $s$ sayısıdır. Çifte değilleme için delil boş listedir ve iddia, $s$'lerin hepsinin birden başarısız olmadığıdır. Demek ki değiştirilmiş bir gerçekleyici, $\mathbb{N} \to \mathbb{N}$ tipinde ve şunu sağlayan kapalı bir $t$ terimidir:
$$ \forall e \; \bigl( \neg \forall s \, \neg \mathrm{Run}(e, e, s) \rightarrow \mathrm{Run}(e, e, t e) \bigr) . $$
$\mathsf{HA}^\omega$'nın bunu bir $t$ terimi için ispatladığını varsayalım. O zaman bu, standart modelde doğrudur. Demek ki ancak ve ancak $\mathrm{Run}(e, e, t e)$ sağlanıyorsa $e$ programı $e$ girdisinde durur. $t e$ değeri terimden adımlarla hesaplanabilir ve $\mathrm{Run}$'a karar verilebilir. Bu, durma problemine karar verirdi; bu, @thm:halt-halting ile çelişir.

$\mathsf{HA}^\omega$ iki ilkeyle birlikte cümleyi ispatlasaydı @thm:dial-modified böyle bir terim verirdi. $\mathsf{HA}$'nın her teoremi de $\mathsf{HA}^\omega$'nın bir teoremidir.
:::

::: solution exr:dial-closed-or
@thm:dial-realizability gereğince bir $e$ sayısı $A \vee B$'yi gerçekler ve ispat $e$'yi türetimden hesaplar. $(e)_0 = 0$ ise $(e)_1$ $A$'yı gerçekler. Değilse $(e)_1$ $B$'yi gerçekler. Program $e$'yi hesaplar ve $(e)_0$'a bakar. Bu, seçtiği cümleyi $\mathsf{HA}$'nın ispatladığını söylemez. Bunun için @exr:dial-disjunction-property alıştırmasına bakın.
:::

::: solution exr:dial-disjunction-property

1. $A$ üzerinde tümevarım. Doğru bir eşitlik bir teoremdir, çünkü $\mathsf{HA}$ iki yanı da hesaplayabilir. Hiçbir sayı için $e \Vdash \bot$ sağlanmaz. $\wedge$, $\vee$ ve $\exists$ için hipotezi ve bir giriş kuralını kullanın. $\rightarrow$ ve $\forall$ için bu, tanımın bir parçasıdır.
2. Fonksiyonlar öncekilerle aynıdır. $a_i \Vdash A_i(\bar{\vec{n}})$ olsun. Madde 1 gereğince $\mathsf{HA} \vdash A_i(\bar{\vec{n}})$. Demek ki bir türetimin açık varsayımları bunlarsa, $\vec{n}$ sayıları için sonucu $\mathsf{HA}$'nın bir teoremidir. Üç yerde kontrol etmemiz gereken budur. $\rightarrow$'nin girişinde $\mathsf{HA} \vdash (A \rightarrow B)(\bar{\vec{n}})$, $\forall$'nin girişinde $\vec{n}$ değerleri için $\mathsf{HA} \vdash \forall x \, A(x)$, $\rightarrow$ içeren aksiyomlar için de bunların teorem olması gerekir. Terimlerle ilgili açıklama geçerlidir, çünkü $n$ $t$'nin değeriyse $\mathsf{HA} \vdash t = \bar{n}$. $\bot$ kuralında yine istenen türden $\vec{a}$ sayıları yoktur. Öbür bütün durumlarda akıl yürütme, $\mathbf{r}$ yerine $\Vdash$ konmuş eski akıl yürütmedir.
3. $\mathsf{HA} \vdash A \vee B$ olsun. Madde 2 gereğince bir $e$ için $e \Vdash A \vee B$. $(e)_0 = 0$ ise $(e)_1 \Vdash A$ ve madde 1 gereğince $\mathsf{HA} \vdash A$. Değilse $\mathsf{HA} \vdash B$. *Varlık özelliği* şudur: bir cümle için $\mathsf{HA} \vdash \exists x \, A(x)$ ise bir $n$ için $\mathsf{HA} \vdash A(\bar{n})$. $n = (e)_0$ alın.
4. $\mathsf{PA}$'nın ne $G$'yi ne $\neg G$'yi ispatladığı bir $G$ cümlesi alın (@cor:inc-rosser). Ama $\mathsf{PA} \vdash G \vee \neg G$.
:::

::: solution exr:dial-fast-terms

1. $G = \lambda g . \lambda n . \, R_{\mathbb{N}} \, n \, (\lambda k . \lambda r . \, g r) \, (S n)$ alın. $j$ üzerinde tümevarımla, $R_{\mathbb{N}} \, n \, (\lambda k . \lambda r . \, g r) \, \underline{j}$ teriminin değeri $g^j(n)$'dir. Demek ki $G g n = g^{n + 1}(n)$. $F_0 = \lambda n . \, S n$ ile $F_2$ için terim $G (G F_0)$'dır. $F_1(n) = 2n + 1$'dir ve $F_2(3) = F_1^4(3)$, $3, 7, 15, 31, 63$'ten geçer. Demek ki $F_2(3) = 63$.
2. $\lambda k . \, R_{\mathbb{N} \to \mathbb{N}} \, F_0 \, (\lambda j . \, G) \, k$. Özyineleme fonksiyonlar üzerinde yürür, bu yüzden $\mathbb{N} \to \mathbb{N}$ tipi için özyineleyiciyi kullanır. Fonksiyon ilkel özyinelemeli değildir, çünkü her ilkel özyinelemeli $p$ için öyle bir $k$ vardır ki bütün büyük $n$'ler için $F_k(n) > p(n)$'dir (Bölüm 5).
3. $H = \lambda g . \lambda n . \, R_{\mathbb{N}} \, (g \, \underline{1}) \, (\lambda k . \lambda r . \, g r) \, n$ ve $\operatorname{ack} = \lambda m . \, R_{\mathbb{N} \to \mathbb{N}} \, (\lambda n . \, S n) \, (\lambda k . \, H) \, m$ olsun. $\operatorname{ack} \, 0 \, n$ terimi $S n$'ye gider. $\operatorname{ack} (S m)$ terimi $H (\operatorname{ack} \, m)$'ye gider. Demek ki $\operatorname{ack} (S m) \, 0$, $\operatorname{ack} \, m \, \underline{1}$'e ve $\operatorname{ack} (S m) (S n)$, $\operatorname{ack} \, m \, \bigl( \operatorname{ack} (S m) \, n \bigr)$'ye gider. Bunlar üç eşitliktir ve fonksiyonu, $m$ ve sonra $n$ üzerinde tümevarımla belirlerler. `extract` paketindeki bir test $\operatorname{ack}(2, 3) = 9$ ve $\operatorname{ack}(3, 3) = 61$ değerlerini ve $F_2$'nin ilk dört değerini kontrol eder.
:::

::: solution exr:dial-friedman-limit

1. $\neg B(e)$'yi varsayalım. $\mathrm{Run}(e, e, s)$ bir $s$ için sağlansaydı $y = s$, $\forall z \, P$'yi sağlardı ve $B(e)$ çıkardı. Demek ki her $s$ için $\neg \mathrm{Run}(e, e, s)$. Ama o zaman $P$, $y = 0$ ve her $z$ için sağlanır, çünkü öncülü yanlıştır. Demek ki yine $B(e)$; bu bir çelişkidir.
2. @lem:dial-friedman gereğince $\mathsf{HA}$, $(\neg \neg B)^C$'yi ispatlar ve bu $(B^C \rightarrow C) \rightarrow C$'dir. $B^C \rightarrow C$ koşullu önermesi gerekirdi. Lemmanın 3. maddesi gereğince $B^C$, bağlı değişkenlerin adları dışında, $\exists y \, \forall z \, (P \vee C)$'ye denktir. Demek ki gereken koşullu önerme $\exists y \, \forall z \, (P \vee C) \rightarrow C$'dir.
3. $\mathsf{HA}$ bu koşullu önermeyi ispatlasaydı $C = B(e)$'yi ve sonra $\forall e \, B(e)$'yi ispatlardı. @cor:dial-church-rule gereğince, her $e$ için $\forall z \, (\mathrm{Run}(\bar{e}, \bar{e}, z) \rightarrow \mathrm{Run}(\bar{e}, \bar{e}, \overline{f(e)}))$ gerçeklenecek biçimde hesaplanabilir bir $f$ fonksiyonu olurdu. Her $z$ için $\forall z$'nin altındaki formül niceleyicisizdir ve gerçeklenir, demek ki doğrudur. O zaman ancak ve ancak $\mathrm{Run}(e, e, f(e))$ ise $e$, $e$ girdisinde durur ve durma problemine karar verebilirdik.

Bir niceleyici için $\exists y \, (P \vee C)$'den $\exists y \, P \vee C$'ye geçtik. Bu, sezgici mantıkta doğrudur. Şimdi $\forall z \, (P \vee C)$'den $\forall z \, P \vee C$'ye geçmemiz gerekirdi. Birinci formülün bir ispatı bazı $z$'ler için $P$'yi, başkaları için $C$'yi seçebilir ve $C$'nin herhangi bir zaman seçilip seçilmeyeceğini önceden bilmez. Klasik mantıkta “$\neg P$ olan bir $z$ var mıdır?” diye sorulur ve bu sorunun hesaplanabilir bir cevabı yoktur.
:::

::: solution exr:dial-rising

1. Dizi artar, dolayısıyla $c \ge a_{m_r} - a_{n_1} \ge \sum_i (a_{m_i} - a_{n_i}) \ge r / k$. Hamleler arasındaki boşluklar toplamı yalnızca artırabilir. $a_n = \min(n / k, c)$ için $n < ck$ olan $n, n + 1$ ikilileri $ck$ hamledir.
2. $0 \le j \le ck$ olan bütün $h^j(0), h^{j + 1}(0)$ ikililerinin hamle olduğunu varsayalım. Bu, birbiri ardına gelen $ck + 1$ hamlenin bir listesidir ve madde 1 ile çelişir. $g(n) = 0$ ise $n, n$ ikilisi bir hamle değildir, çünkü fark 0'dır.
3. $+$ ve $\cdot$ için terimlerle $\Phi = \lambda c . \lambda k . \lambda g . \, R_{\mathbb{N}} \, 0 \, (\lambda i . \lambda n . \, n + g n) \, (c \cdot k)$.
4. $h^*(n) = n + g^*(n)$ olsun. Azalmaz ve $h(n) \le h^*(n)$'dir. $j$ üzerinde tümevarımla $h^j(0) \le (h^*)^j(0)$ elde ederiz: bu $j$ için sağlanıyorsa $h(h^j(0)) \le h^*(h^j(0)) \le h^*((h^*)^j(0))$. Demek ki madde 2'deki iyi sayı en çok $\Phi \, c \, k \, g^*$'dır.
5. $n \le N$ için $a_n = 0$, $n > N$ için $a_n = 1$ ve $g(n) = N + 1$ olsun. $n \le N$ için $n$'den $n + N + 1$'e pencere sıçramayı içerir ve $a_{n + g(n)} - a_n = 1 \ge 1/2$'dir. Demek ki $g$ fonksiyonu sınırın bir argümanı olmalıdır.
:::

::: solution exr:dial-division
*İspat.* $x = 0$ için $q = 0$ ve $r = 0$ alın. $x = q (b + 1) + r$ ve $r \le b$ olduğunu varsayalım. $r = b$ ise $x + 1 = (q + 1)(b + 1) + 0$. $r \ne b$ ise $x + 1 = q (b + 1) + (r + 1)$ ve $r + 1 \le b$.

*Fonksiyonlar.* Tümevarım ikili için bir özyineleme, $r = b$ kararı da durumlara ayırma olur:
$$ q(0) = r(0) = 0 , \qquad \bigl( q(x + 1), \, r(x + 1) \bigr) = \begin{cases} \bigl( q(x) + 1, \, 0 \bigr) & \text{eğer } r(x) = b , \\ \bigl( q(x), \, r(x) + 1 \bigr) & \text{aksi hâlde.} \end{cases} $$
$x = 23$ ve $b = 4$ için ikili $(4, 3)$'tür, çünkü $23 = 4 \cdot 5 + 3$.

*Türetim.* Bu, `extract` paketindeki ispattır.

```go file=examples/F13/extract/proofs.go region=division
// Division proves: for all x there are q and r with x = q(b + 1) + r and
// r <= b. In the step, r = b starts a new multiple of b + 1.
func Division(b *Term) *Deriv {
    x, q, r, t := newVar("x", Nat), newVar("q", Nat), newVar("r", Nat), newVar("t", Nat)
    body := func(x, q, r *Term) *Formula {
        return Conj(Equal(x, Add(Mul(q, S(b)), r)), LessEq(r, b))
    }
    inner := func(x, q *Term) *Formula { return Exists(r, body(x, q, r)) }
    claim := func(x *Term) *Formula { return Exists(q, inner(x, q)) }
    pair := func(x, q, r *Term, d *Deriv) *Deriv {
        return Witness(claim(x), q, Witness(inner(x, q), r, d))
    }
    zero := pair(O, O, O, ByFact(body(O, O, O)))
    full := Equal(r, b)
    c := Assume("c", body(x, q, r))
    next := pair(S(x), S(q), O,
        Use(ByFact(Then(body(x, q, r), Then(full, body(S(x), S(q), O)))), c, Assume("y", full)))
    same := pair(S(x), q, S(r),
        Use(ByFact(Then(body(x, q, r), Then(Not(full), body(S(x), q, S(r))))), c, Assume("n", Not(full))))
    step := Take(Assume("ih", claim(x)), q, "i", Take(Assume("i", inner(x, q)), r, "c",
        Either(ByCases(full), "y", next, "n", same)))
    return Gen(t, Induct(claim(x), x, zero, "ih", step, t))
}
```

Program, serbest değişkeni $b$ olan iki terim verir. Bir test onları bütün $x < 40$ ve bütün $b < 9$ için hesaplar ve Go'nun hesapladığı bölüm ve kalanla karşılaştırır. Türetimin yaprakları, ispattaki üç olgu ve $r = b$ kararıdır. Program onları test eder; biz onları yukarıda ispatladık.
:::

::: solution exr:dial-lean-implication
Aşağıdaki dosya Lean 4 ve Mathlib ile kontrol edildi. Dosyada `sorry` yoktur ve yalnızca Lean'in standart aksiyomlarını kullanır.

```lean
import Mathlib

theorem dialectica_implication {U X V Y : Type*} [Nonempty X] [Nonempty V]
    (A : U → X → Prop) (B : V → Y → Prop) :
    ((∃ u, ∀ x, A u x) → ∃ v, ∀ y, B v y) ↔
      ∃ (F : U → V) (G : U → Y → X), ∀ u y, A u (G u y) → B (F u) y := by
  classical
  constructor
  · intro h
    have step : ∀ u, ∃ v, ∀ y, ∃ x, A u x → B v y := by
      intro u
      by_cases hu : ∀ x, A u x
      · obtain ⟨v, hv⟩ := h ⟨u, hu⟩
        exact ⟨v, fun y => ⟨Classical.arbitrary X, fun _ => hv y⟩⟩
      · obtain ⟨x, hx⟩ := not_forall.mp hu
        exact ⟨Classical.arbitrary V, fun _ => ⟨x, fun hA => absurd hA hx⟩⟩
    choose F G hFG using step
    exact ⟨F, G, hFG⟩
  · rintro ⟨F, G, h⟩ ⟨u, hu⟩
    exact ⟨F u, fun y => h u y (hu (G u y))⟩
```

Sağdan sola yön klasik mantık kullanmaz. `u` öncülün bir tanığıysa `F u` sonucun bir tanığıdır ve `G u y`, öncülün kullanıldığı tek yerdir. Öbür yön, `∀ x, A u x`'in sağlanıp sağlanmadığını sorar. Birinci durumda `h` bir `v` verir (öncülden bağımsızlık), ikinci durumda `¬ A u x` olan bir `x` elde ederiz (Markov ilkesi). `choose` taktiği seçim aksiyomudur. Bunlar @eq:dial-principles içindeki üç ilkedir.
:::
