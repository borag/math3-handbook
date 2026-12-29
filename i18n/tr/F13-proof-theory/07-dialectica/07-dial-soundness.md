---
title: Her ispatın bir terimi vardır
source: content/F13-proof-theory/07-dialectica/07-dial-soundness.md
source_hash: "5885af5d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A^D$ formülü bir tanığın var olduğunu iddia eder. Şimdi $A$'nın bir ispatının, T sisteminin bir terimi olarak bir tanık sağladığını gösteriyoruz. Tanığın iyi olduğunu kontrol etmek için niceleyicilere ihtiyacımız yoktur. Terimlerle hesaplar ve hesaplanabilen formüller için tümevarım yeter.

## Bir eşitlikler teorisi

$\mathsf{T}$, $\mathsf{HA}^\omega$'nın şu parçası olsun. Formülleri, $\mathbb{N}$ tipindeki terimler arasındaki eşitliklerden $\wedge$, $\rightarrow$ ve $\bot$ ile kurulur. Niceleyici yoktur, ama her tipten değişkenler geçebilir. Terimleri birbirine çevrilebilen formüller aynı sayılır. Kurallar şunlardır:

- önerme mantığının bütün klasik yasaları, eşitlik kuralları ve $S$ ile ilgili iki aksiyom;
- *yerine koyma*: tipleri aynı olan bir değişken ve bir terim için $A(x)$'ten $A(t)$'yi çıkarın;
- *tümevarım*: $x$ ve $t$ $\mathbb{N}$ tipinde olmak üzere, $A(0)$ ve $A(x) \rightarrow A(S x)$'ten $A(t)$'yi çıkarın.

$\mathsf{T}$ için “T sisteminin eşitlikleri” deriz. Klasik yasalar zararsızdır, çünkü sayılar arasındaki eşitliklere karar verilebilir. $\mathsf{T}$, $\mathsf{PRA}$'nın niceleyicisiz hesaplarını içerir. Özel olarak $\mathsf{T}$'nin her $A$ formülünün $\chi_A$ karakteristik terimi vardır ve $\mathsf{T} \vdash A \leftrightarrow \chi_A = \underline{1}$, $\mathsf{T} \vdash \neg A \leftrightarrow \chi_A = 0$ geçerlidir: @lem:hilp-indicator ispatı yalnızca niceleyicisiz formüller kullanır.

Tümevarımla ispatlarda adım çoğu zaman iddiayı ikinci bir değişkenin başka bir değeri için kullanır. Yukarıdaki kural buna doğrudan izin vermez, çünkü iddiaya $\forall y$ yazamayız. Ama değerleri geriye doğru izleyebiliriz.

::: lemma lem:dial-parameter (Hareket eden bir parametreyle tümevarım) {lean="none: Mathlib has no System T"}
$y$ bir değişken listesi, $p(x, y)$ de aynı tiplerden bir terim listesi olsun. $\mathsf{T}$, $A(0, y)$'yi ve $A(x, p(x, y)) \rightarrow A(S x, y)$'yi ispatlıyorsa $A(x, y)$'yi de ispatlar.
:::

::: proof
$n$ ve $y$'yi sabitleyin. @lem:dial-lists gereğince $q(0) = y$ ve $q(S k) = p(n \mathbin{\dot -} S k, q(k))$ olan bir $q(k)$ terim listesi vardır. $x \le n \rightarrow A(x, q(n \mathbin{\dot -} x))$ olan $B(x)$'i $x$ üzerinde tümevarımla ispatlarız. $x = 0$ için birinci öncülün bir özel durumudur. $B(x)$ sağlansın ve $S x \le n$ olsun. $k = n \mathbin{\dot -} S x$ olsun. O zaman $n \mathbin{\dot -} x = S k$ ve $n \mathbin{\dot -} S k = x$'tir, dolayısıyla $q(n \mathbin{\dot -} x) = p(x, q(k))$. $B(x)$ gereğince $A(x, p(x, q(k)))$ sağlanır ve ikinci öncül $A(S x, q(k))$'yi verir. Bu, $B(S x)$'tir. $x = n$ için $A(n, q(0)) = A(n, y)$ elde ederiz.
:::

## İki kez kullanılan bir hipotez

$B$'nin $A$'dan bir türetiminde $A$ varsayımı iki yerde kullanılabilir. Her yer, $A$'nın $u$ tanığına kendi saldırısını yapar. Demek ki iki itirazımız, $s$ ve $s'$ olur, ama $\rightarrow$ maddesinde bir tek itiraza yer vardır. Hangisini almalıyız? $A_D$'nin kendisine sorun. $u$, $s$'de başarısız oluyorsa $s$ iyi bir saldırıdır ve onu alırız. $u$, $s$'den sağ çıkıyorsa $s'$'yi alırız.

::: lemma lem:dial-contraction (İki itiraz bir olur) {lean="none: Mathlib has no System T"}
$s$ ve $s'$, tipleri $A$'nın itirazlarının tipleri olan terim listeleri olsun. $s'' = \operatorname{if}(\chi_{A_D(u, s)}, s, s')$ koyun. O zaman
$$ \mathsf{T} \vdash A_D(u, s'') \rightarrow A_D(u, s) \wedge A_D(u, s') . $$
:::

::: proof
$\neg A_D(u, s)$ ise karakteristik terim 0'dır ve $A_D(u, s'')$, yanlış olan $A_D(u, s)$'ye denktir. $A_D(u, s)$ ise karakteristik terim $\underline{1}$'dir ve $A_D(u, s'')$, $A_D(u, s')$'ye denktir. İki durumda da koşullu önerme sağlanır.
:::

$A_D$'nin karar verilebilir olmasının önemli olduğu yer burasıdır. Lemma tekrar tekrar kullanılınca, aynı varsayıma yöneltilen itirazların boş olmayan her sonlu listesi bir tek itiraz olur. Hiç itiraz yoksa $0^\sigma$ alırız.

## Teorem

::: theorem thm:dial-soundness (Dialectica yorumunun sağlamlığı) {lean="none: Mathlib has no System T"}
$A$, @eq:dial-principles içindeki $\mathsf{MP}^\omega$, $\mathsf{IP}_\forall$ ve $\mathsf{AC}$ aksiyomlarıyla birlikte $\mathsf{HA}^\omega$'nın bir teoremi olsun. O zaman T sisteminin, serbest değişkenleri yalnızca $A$'nınkiler olan terimlerinden bir $t$ listesi vardır; öyle ki $\mathsf{T} \vdash A_D(t, x)$. $A$ bir cümleyse terimler kapalıdır.
:::

::: proof
Daha fazlasını gösteririz. *Teoremin teorisinde $A_1, \dots, A_m \vdash B$ olsun. O zaman öyle $t(\vec{u})$ ve $s_i(\vec{u}, y)$ terim listeleri vardır ki*
$$ \mathsf{T} \vdash (A_1)_D \bigl( u_1, s_1(\vec{u}, y) \bigr) \wedge \dots \wedge (A_m)_D \bigl( u_m, s_m(\vec{u}, y) \bigr) \rightarrow B_D \bigl( t(\vec{u}), y \bigr) . $$ {#eq:dial-sequent}
Demek ki $t$, varsayımların $\vec{u}$ tanıklarından yapılan ve $B$ için olan bir tanıktır ve her $s_i$, $t$'ye bir $y$ itirazını $u_i$'ye bir itiraza çevirir. @lem:dial-contraction gereğince her $i$ için, hepsi birlikte $B_D(t, y)$'yi gerektiren sonlu bir itiraz listesi vermek yeter. Demek ki birden çok öncülü olan bir kural için bütün öncüllerden gelen itirazları toplarız. Öncüllerin sonuçta geçmeyen serbest değişkenleri $0^\sigma$ değerini alır. Olanaklı olan yerlerde $\vec{u}$'yu yazmayız ve türetim üzerinde tümevarım kullanırız.

- *$A_i$ varsayımı.* $t = u_i$'yi ve $s_i(y) = y$ itirazını alın.
- *$\wedge$.* Giriş için iki tanığı birleştirin. $A \wedge B$'ye bir itiraz bir $x, y$ ikilisidir. $x$'i birinci, $y$'yi ikinci öncülde kullanın. $A$'nın $A \wedge B$'den elemesi için tanığın birinci parçasını alın ve öncülde $x, 0^\sigma$ itirazını kullanın. Öbür eleme aynıdır.
- *$\vee$'nin girişi.* $0, t, 0^\sigma$ ya da $\underline{1}, 0^\sigma, t$'yi alın ve itirazın, seçilen tarafa ait olan parçasını kullanın.
- *$\vee$'nin elemesi.* $z, a, b$, $A \vee B$ için tanık olsun. $C$'nin $A$'dan türetimi bir $c(v)$ tanığı ve, $w$ $C$'ye bir itiraz olmak üzere, $A$'ya bir $p(v, w)$ itirazı verir. $B$'den türetim $c'(v')$ ve $p'(v', w)$'yi verir. $C$ için tanık olarak $\operatorname{if}(z, c(a), c'(b))$'yi alın. $A \vee B$ öncülünde $p(a, w), p'(b, w)$ itirazını kullanın. $\mathsf{T}$'de $z = 0$'dır ya da değildir ve ikinci durumda, $z$ üzerinde bir tümevarımla, $z = S(\mathit{pred} \, z)$'dir. Burada $\mathit{pred} \, z = R_{\mathbb{N}} \, 0 \, (\lambda k . \lambda r . \, k) \, z$ önceldir. $z = 0$ ise öncül $A_D(a, p(a, w))$'yi verir ve bu $C_D(c(a), w)$'yi gerektirir. Öbür durum $B$ ile aynıdır.
- *$\rightarrow$'nin girişi.* $B$'nin $A$ ve $\Gamma$'dan türetimi $t(v)$'yi ve $A$'ya bir $p(v, y)$ itirazını verir. $V = \lambda v . \, t(v)$ ve $X = \lambda v . \lambda y . \, p(v, y)$ alın. O zaman öncül için @eq:dial-sequent, parantezler dışında, sonuç için @eq:dial-sequent olur.
- *$\rightarrow$'nin elemesi (modus ponens).* $V, X$ $A \rightarrow B$ için, $a$ da $A$ için tanık olsun. $B$ için $V a$'yı alın. $V a$'ya bir $y$ itirazı verilince $A \rightarrow B$ öncülünde $a, y$ itirazını, $A$ öncülünde $X a y$ itirazını kullanın. O zaman $A_D(a, X a y)$ ve $A_D(a, X a y) \rightarrow B_D(V a, y)$ sağlanır, dolayısıyla $B_D(V a, y)$ sağlanır.
- *$\bot$.* $\bot$ formülünün listeleri boştur. Demek ki öncülden $A_i$'lere gelen itirazlar hiçbir şeye bağlı değildir ve $(A_i)_D$'lerin tümel evetlemesi $\bot$'yi gerektirir. O zaman $B_D(0^\sigma, y)$'yi de gerektirir.
- *$\forall$.* $t(z)$ $A(z)$ için tanıksa $U = \lambda z . \, t(z)$ alın. $\forall z \, A(z)$'ye bir itiraz bir $z, x$ ikilisidir. $q$ terimiyle eleme için $U q$'yu alın ve $q, x$ itirazını kullanın.
- *$\exists$.* $t$ $A(q)$ için tanıksa $q, t$'yi alın. Eleme için $q, a$ $\exists z \, A(z)$ için tanık olsun. $C$'nin $A(z)$'den türetimi $c(z, v)$'yi ve $A(z)$'ye bir $p(z, v, w)$ itirazını verir. $c(q, a)$'yı alın ve birinci öncülde $p(q, a, w)$ itirazını kullanın.
- *Eşitlik ve aksiyomlar.* $q = q$ eşitliği $\mathsf{T}$'nin bir aksiyomudur. $q = q'$ ile, tanığı $a$ olan $A(q)$'dan, $\mathsf{T}$'deki eşitlik kuralıyla, aynı tanıkla ve aynı itirazla $A(q')$'yu elde ederiz. $S$ ile ilgili aksiyomlarda niceleyici yoktur, bu yüzden onlar kendi yorumlarıdır.
- *Üç ilke.* $\mathsf{MP}^\omega$, @ex:dial-markov içinde ele alındı. $\mathsf{AC}$ için hem $\forall x \, \exists y \, A$'nın hem $\exists Y \, \forall x \, A$'nın yorumu $\exists Y, U \, \forall x, w \, A_D(U x, w, x, Y x)$'tir. $\mathsf{IP}_\forall$ için iki yanın da yorumu $\exists y, u, X \, \forall w \, ( B(X w) \rightarrow A_D(u, w, y) )$'dir. Bir koşullu önermenin iki yanının yorumu aynıysa $V = \lambda u . \, u$ ve $X = \lambda u . \lambda y . \, y$ tanıktır.

*Tümevarım.* $A(0)$ öncülü $a$ tanığını ve $s_i(y)$ itirazlarını versin. $A(S x)$'in $A(x)$'ten türetimi $g(x, v)$ tanığını, $A(x)$'e $p(x, v, y)$ itirazını ve $A_i$'lere $r_i(x, v, y)$ itirazlarını versin. $A(x)$ için tanık şu özyinelemeden gelir:
$$ U(0) = a , \qquad U(S x) = g(x, U(x)) . $$
Şimdi $A_i$'lere $S_i(x, y)$ itirazları gerekir. $x$'ten $S x$'e adımda $A_i$ varsayımına iki yerde saldırılır: doğrudan $r_i$ ile ve $A(x)$'in ispatında. Bu yüzden @lem:dial-contraction lemmasındaki gibi birleştiririz:
$$ S_i(0, y) = s_i(y) , \qquad S_i(S x, y) = \operatorname{if} \bigl( \chi_{(A_i)_D(u_i, r)}, \, r , \, S_i(x, p(x, U(x), y)) \bigr) \quad \text{burada} \quad r = r_i(x, U(x), y) . $$ {#eq:dial-induction-challenge}
Bu, $\lambda y . \, S_i(x, y)$ fonksiyonu için bir özyinelemedir, dolayısıyla terimleri @lem:dial-lists gereğince vardır. $G(x, y)$, $\bigwedge_i (A_i)_D(u_i, S_i(x, y)) \rightarrow A_D(U(x), y, x)$ formülü olsun. Birinci öncül gereğince $\mathsf{T} \vdash G(0, y)$. $G(x, p(x, U(x), y)) \rightarrow G(S x, y)$'yi gösteririz. Bütün $(A_i)_D(u_i, S_i(S x, y))$'ler sağlansın. @lem:dial-contraction gereğince bütün $(A_i)_D(u_i, r_i(x, U(x), y))$'ler ve bütün $(A_i)_D(u_i, S_i(x, p(x, U(x), y)))$'ler sağlanır. İkinci grup ve $G(x, p(x, U(x), y))$, $A_D(U(x), p(x, U(x), y), x)$'i verir. Birinci grupla birlikte ikinci öncül $A_D(g(x, U(x)), y, S x)$'i verir. Bu, $G(S x, y)$'dir. @lem:dial-parameter gereğince $\mathsf{T} \vdash G(x, y)$ ve $x$ yerine sonucun terimini koyarız.
:::

@fig:dial-soundness küçük bir türetimin terimlerini gösterir. Tanıklar ileriye akan sonuçlardır, itirazlar ise her girdiden yalnızca kullanılanı ister.

::: figure fig:dial-soundness {fig=f13-dial-soundness width=0.95}
İki adımlı bir türetimin terimleri: önce modus ponens, sonra bir birleştirme. Tanıklar varsayımlardan sonuca, aşağı doğru gider. İtirazlar yukarı doğru gider. $C$ varsayımı iki kez kullanılır ve iki itiraz alır. “if” terimi, isabet edeni yukarı gönderir.
:::

::: remark rem:dial-extensionality (Genişleme aksiyomu neden eksiktir)
@eq:dial-extensionality aksiyomunu eklediğimizi varsayalım. Yorumu, şunu sağlayan bir $X$ terimi ister:
$$ f(X F f g) = g(X F f g) \rightarrow F f = F g . $$
$F f \ne F g$ ise $X$, $f$ ile $g$'nin ayrıldığı bir yer bulmalıdır. $g$ sıfır fonksiyonu olsun, $f_n$'nin değeri $n$'de 1, başka yerlerde 0 olsun ve $h$ sıfır fonksiyonuysa $F h$ 0, değilse 1 olsun. O zaman $X F f_n g$, $n$ olmalıdır. Ama T sisteminin kapalı terimleri bunu standart modelde yapamaz. W. A. Howard, her kapalı $X$ terimi için $X F f_n g$'nin yalnızca girdilerin sınırlarına bağlı bir sınırı olduğunu ispatladı [@troelstra1973, ek]. Bütün $f_n$'lerin sınırı 1'dir, dolayısıyla $X F f_n g$ bütün $n$'ler için birlikte sınırlı olurdu. Demek ki T sisteminin hiçbir kapalı terimi genişleme aksiyomunu yorumlamaz.
:::

## Peano aritmetiğinden terimlere

::: corollary cor:dial-peano (Peano aritmetiği) {lean="none: Mathlib has no System T"}

1. $\mathsf{PA} \vdash A$ ise T sisteminin terimlerinden, $\mathsf{T} \vdash (A^N)_D(t, x)$ olan bir $t$ listesi vardır.
2. $P(\vec{x}, y)$ niceleyicisiz olsun. $\mathsf{PA} \vdash \forall \vec{x} \, \exists y \, P(\vec{x}, y)$ ise T sisteminin, $\mathsf{T} \vdash P(\vec{x}, t \vec{x})$ olan kapalı bir $t$ terimi vardır.
3. $\mathsf{T}$, $0 = \underline{1}$'i ispatlamıyorsa $\mathsf{PA}$ tutarlıdır. Bu koşullu önermenin $\mathsf{PRA}$'da bir ispatı vardır.
:::

::: proof
*Madde 1.* @thm:dial-negative gereğince $\mathsf{HA} \vdash A^N$. Bu, $\mathsf{HA}^\omega$'nın bir teoremidir ve @thm:dial-soundness uygulanabilir.

*Madde 2.* $P$'yi $\vee$ olmadan, isterseniz bir eşitlik olarak yazarız. Negatif çeviri $\forall \vec{x} \, \neg \forall y \, \neg P$'dir. $\forall y \, \neg P$ formülünün itirazı $y$'dir ve tanığı yoktur. Demek ki değillemesinin tanığı $y$'dir ve bütünün yorumu $\exists Y \, \forall \vec{x} \; \neg \neg P(\vec{x}, Y \vec{x})$'tir. Madde 1 gereğince $Y$ için, $\mathsf{T} \vdash \neg \neg P(\vec{x}, t \vec{x})$ olan kapalı bir $t$ terimi vardır ve $\mathsf{T}$'nin önerme mantığı klasiktir.

*Madde 3.* $\mathsf{PA} \vdash \bot$ ise madde 1 gereğince $\mathsf{T} \vdash \bot$, çünkü $\bot$'nin listeleri boştur. $\bot$'den $0 = \underline{1}$ çıkar. Teoremin ispatı, $\mathsf{PA}$ içindeki bir türetimi terimlere ve $\mathsf{T}$ içindeki bir türetime çeviren ilkel özyinelemeli bir tariftir. Tarifin doğru olduğu, sonlu nesneler hakkında, kontrol edilebilen bir özellikle türetimler üzerinde tümevarımla ispatlanan bir ifadedir. Demek ki $\mathsf{PRA}$ bunu yapabilir.
:::

Madde 2'de Friedman'ın hilesine ihtiyacımız olmadı. @ex:dial-markov içinde gördüğümüz gibi $\neg \neg \exists y \, P$'nin yorumunda $y$ tanığı hâlâ vardır.

Madde 3'ü Gentzen teoremiyle (@thm:gent-consistency) karşılaştırın. Gentzen, $\mathsf{PA}$'nın tutarlılığını, kontrol edilebilen bir özellik için $\varepsilon_0$ boyunca bir tümevarıma indirger. Gödel onu, bütün sonlu tiplerdeki fonksiyonellerden söz eden niceleyicisiz bir teoriye indirger. Gödel'in ikinci teoremi (@thm:hilp-second) gereğince ikisi de bunun bedelini ödemek zorundadır: $\mathsf{PA}$, kendisi tutarlıysa, $\mathsf{T}$'nin tutarlı olduğunu ispatlayamaz. Bir sonraki kısım bedeli gösterir. $\mathbb{N}$ tipindeki her kapalı terimin bir değeri vardır ve $\mathsf{PA}$ bunu bütün terimler için birden ispatlayamaz.

::: check chk:dial-soundness

1. $B$'nin bir türetimi $A$ varsayımını üç kez kullanır. Birleştirilmiş itiraz $A_D$'nin kaç testini içerir?
2. Modus ponens'te $V$ ve $X$ terimlerinden hangisi aşağı inerken, hangisi yukarı çıkarken kullanılır?
3. @eq:dial-induction-challenge içindeki itiraz neden $\mathbb{N}$ tipinde değil, bir fonksiyon tipinde bir özyinelemeyle tanımlanır?
:::
