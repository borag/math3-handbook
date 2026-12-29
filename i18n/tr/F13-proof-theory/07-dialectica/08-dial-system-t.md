---
title: T sisteminin fonksiyonları
source: content/F13-proof-theory/07-dialectica/08-dial-system-t.md
source_hash: "b6a3c8a2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayılar üzerindeki hangi fonksiyonlar T sisteminde yazılabilir? $R_{\mathbb{N}}$ özyineleyicisi bütün ilkel özyinelemeli fonksiyonları, $R_{\mathbb{N} \to \mathbb{N}}$ de Ackermann fonksiyonunu verir. Daha yüksek tipler daha fazlasını verir. @cor:dial-peano, $\mathsf{PA}$'nın tam olduğunu ispatladığı her fonksiyon için T sisteminde bir terim olduğunu söyler. Bu kısımda karşıtını ispatlar ve F7'nin verdiği bir sözü tutarız.

## Her terimin bir değeri vardır

$t$, $\mathbb{N}$ tipinde kapalı bir terim olsun. Bu kısımda bir *adım*, terimin içindeki herhangi bir yerde bir β-adımı ya da özyineleyicinin bir adımıdır. @thm:indt-system-t-sn gereğince $t$'den başlayan her adım dizisi sona erer.

Bir sayı teriminde sona erer. Bir adım tipi korur ve yeni bir serbest değişken getirmez, dolayısıyla son terim de kapalıdır ve $\mathbb{N}$ tipindedir. Bu yüzden $t$, $\mathbb{N}$ tipinde olan ve hiçbir adıma izin vermeyen kapalı bir terim olsun. $t$ üzerinde tümevarım kullanırız. $0$ terimi bir sayı terimidir ve $t = S s$ ise hipotez gereğince $s$ bir sayı terimidir. Öbür bütün durumlarda $t$, $\lambda y . \, s$ ile ya da $R_\tau \, a \, g \, s$ ile başlar ve arkasından argümanlar gelebilir. Başta bir değişken duramaz, çünkü $t$ kapalıdır. $\lambda y . \, s$'den sonra bir argüman vardır, çünkü $t$ $\mathbb{N}$ tipindedir ve bu, bir β-adımına izin verir. $R_\tau \, a \, g \, s$'de $s$ terimi hipotez gereğince bir sayı terimidir ve bu, özyineleyicinin bir adımına izin verir. Demek ki bu durumlar ortaya çıkmaz.

Bütün $t$'ler için bir adım dizisinin bir sayı terimine götürdüğünü ispatlamak için Tait'in yöntemi kullanılır. Her $\sigma$ tipi için, bu tipteki bir terimin hesaplanabilir olmasının ne demek olduğu tanımlanır. $\sigma \to \tau$ için tanımda, $\sigma$ tipindeki bütün hesaplanabilir terimler üzerinde bir niceleyici vardır. Demek ki formül tiple birlikte uzar ve aritmetiğin hiçbir formülü tek başına bütün tipleri kapsamaz. Ama bir tek $t$ teriminin yalnızca sonlu sayıda parçası, bunların da sonlu sayıda tipi vardır. Demek ki bir tek terim için yöntem, $\mathsf{PA}$ içinde bir ispattır.

::: lemma lem:dial-computable (Her seferinde bir terim) {lean="none: Mathlib has no System T"}
$t$, $\mathbb{N} \to \mathbb{N}$ tipinde kapalı bir terim olsun. O zaman $\mathsf{PA}$, “her $x$ için bir adım dizisi $t \, \underline{x}$'ten bir sayı terimine götürür” cümlesini ispatlar.
:::

::: proof
Terimlerin ve sonlu adım dizilerinin kodları vardır ve “$y$ dizisi $a$ teriminden $b$ terimine götürür”, $\mathsf{PRA}$'nın dilinde niceleyicisiz bir formüldür. Her $\sigma$ tipi için, $\sigma$ tipindeki kapalı $a$ terimlerinin kodları hakkında bir $C_\sigma(a)$ formülü tanımlarız:

- $C_{\mathbb{N}}(a)$, bir adım dizisinin $a$'dan bir sayı terimine götürdüğünü söyler;
- $C_{\sigma \to \tau}(a)$, $b$ $\sigma$ tipindeki kapalı terimler için olmak üzere, $\forall b \, \bigl( C_\sigma(b) \rightarrow C_\tau(a b) \bigr)$'dir.

*Adım 1.* Her $\sigma$ için $\mathsf{PA}$ şunu ispatlar: $a$ bir adımda $a'$'ya gidiyor ve $C_\sigma(a')$ sağlanıyorsa $C_\sigma(a)$ sağlanır. $\mathbb{N}$ için adımı dizinin önüne koyun. $\sigma \to \tau$ için $C_\sigma(b)$ olsun. O zaman $C_\tau(a' b)$ sağlanır ve $a b$ bir adımda $a' b$'ye gider, dolayısıyla $\tau$ için iddia gereğince $C_\tau(a b)$ sağlanır. $\mathsf{PA}$ içinde adımların sayısı üzerinde bir tümevarımla iddia adım dizileri için de sağlanır.

*Adım 2.* $s$, serbest değişkenleri $\sigma_1, \dots, \sigma_k$ tiplerindeki $x_1, \dots, x_k$ olan bir terim olsun. $\mathsf{PA}$'nın şunu ispatladığını gösteririz: $i = 1, \dots, k$ için $C_{\sigma_i}(b_i)$ ise, $s'$ $s$'de $x_i$ yerine $b_i$ konmuş biçimi olmak üzere, $C_\sigma(s')$. $s$'nin parçalarından içeriden dışarıya doğru geçeriz.

- Bir değişken için bu, varsayımdır. Bir uygulama için $C_{\sigma \to \tau}$'nun tanımıdır.
- $\lambda y . \, s$ için $C(c)$ sağlansın. $(\lambda y . \, s') c$ terimi bir adımda, $y$ yerine $c$ konmuş $s'$'ye gider. Bu terim, $s$ için iddia gereğince $C$'yi sağlar ve adım 1 iddiayı verir.
- $0$ bir sayı terimidir. Bir dizi $s'$'den bir sayı terimine götürüyorsa $S s'$'den de bir sonraki sayı terimine götüren bir dizi vardır.
- $R_\tau \, a \, g \, s$ için $C(a')$ ve $C(g')$ sağlansın. $\mathsf{PA}$ içinde bir tümevarımla, bütün $n$'ler için $C_\tau(R_\tau \, a' \, g' \, \underline{n})$'yi gösteririz. $n = 0$ için terim $a'$'ya gider. $n + 1$ için $g' \, \underline{n} \, (R_\tau \, a' \, g' \, \underline{n})$'ye gider ve sayı terimleri $C_{\mathbb{N}}$'yi sağladığından bu, hipotez gereğince $C_\tau$'yu sağlar. İki durumda da adım 1'i kullanın. Şimdi bir dizi $s'$'den bir $\underline{n}$ sayı terimine götürür. Aynı adımlar $R_\tau \, a' \, g' \, s'$'den $R_\tau \, a' \, g' \, \underline{n}$'ye götürür ve adım 1 iddiayı verir.

$t$ terimi için adım 2 $C_{\mathbb{N} \to \mathbb{N}}(t)$'yi verir. Sayı terimleri $C_{\mathbb{N}}$'yi sağladığından $\mathsf{PA}$, bütün $x$'ler için $C_{\mathbb{N}}(t \, \underline{x})$'i ispatlar.
:::

İspatta iki tür tümevarım vardır. $n$ üzerindeki ve adımların sayısı üzerindeki tümevarımlar $\mathsf{PA}$'nın içinde yapılır. Ama “her $\sigma$ için” ve “$s$'nin parçalarından geçerek” dışarıdaki tümevarımlardır. Verilen $t$ için $\mathsf{PA}$ içinde, $t$'ye bağlı $C_\sigma$ formülleriyle nasıl bir ispat yazılacağını bize söylerler.

## Teorem

::: theorem thm:dial-system-t (T sisteminin fonksiyonları) {lean="none: Mathlib has no System T"}
Bir $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonu için aşağıdakiler denktir.

1. $f$, $\mathsf{PA}$'da ispatlanabilir biçimde tamdır.
2. $f$, $\mathsf{HA}$'da ispatlanabilir biçimde tamdır.
3. $f$, T sisteminin kapalı bir $t$ terimiyle verilir: bütün $\vec{n}$'ler için $t \, \underline{n_1} \cdots \underline{n_k}$ teriminin değeri $f(\vec{n})$'dir.
:::

::: proof
$k = 1$ durumunu yazarız. Daha çok argüman hiçbir şeyi değiştirmez.

*1 ve 2.* “$\bar{e}$ programı her girdide durur”, $\forall x \, \exists s \, \mathrm{Run}(\bar{e}, x, s)$ cümlesidir. Demek ki denklik @thm:dial-pi2-conservation teoremidir.

*1'den 3'e.* $e$, $f$ için $\mathsf{PA} \vdash \forall x \, \exists s \, \mathrm{Run}(\bar{e}, x, s)$ olan bir program olsun. @cor:dial-peano sonucunun 2. maddesi gereğince $\mathsf{T} \vdash \mathrm{Run}(\bar{e}, x, r x)$ olan kapalı bir $r$ terimi vardır. $\mathsf{T}$'nin teoremleri standart modelde doğrudur, bu yüzden her $n$ için $r \, \underline{n}$'nin değeri, $n$ girdisinde duran bir çalışmanın kodudur. Çıktı, Kısım 5.2'deki ilkel özyinelemeli $U$ fonksiyonuyla $U(r n)$'dir. T sisteminde $U$ için bir terim vardır. Demek ki $t = \lambda x . \, U(r x)$, $f$ için bir terimdir.

*3'ten 1'e.* $t$, $f$ için bir terim olsun. $Q(x, y)$, “$y$, $t \, \underline{x}$'ten bir sayı terimine giden bir adım dizisinin kodudur” formülü ve $u(y)$ dizinin sonundaki sayı olsun. @lem:ptot-search gereğince öyle bir $e$ programı vardır ki $\mathsf{PRA}$, $\exists s \, \mathrm{Run}(\bar{e}, x, s) \leftrightarrow \exists y \, Q(x, y)$'yi ispatlar ve $e$'nin $x$'teki her çıktısı, $Q(x, y)$ olan bir $u(y)$'dir. @lem:dial-computable gereğince $\mathsf{PA} \vdash \forall x \, \exists y \, Q(x, y)$, dolayısıyla $\mathsf{PA}$, $e$'nin her girdide durduğunu ispatlar. Adımlar bir terimin standart modeldeki değerini değiştirmez. Demek ki $t \, \underline{n}$'den giden her dizinin sonundaki sayı terimi $f(n)$'dir ve $e$, $f$'yi hesaplar.
:::

Bu, F7'nin ispatsız verdiği @thm:indt-system-t-pa teoremini ispatlar. Orada “ispatlanabilir biçimde tam”, $f$'nin grafiğini tanımlayan, $\Sigma_1$ biçiminde bir $\varphi(\vec{x}, y)$ formülüyle söylenmişti. Bu, aynı kavramdır. $\mathsf{PA}$, bir $e$ programının her girdide durduğunu ispatlıyorsa $\exists s \, (\mathrm{Run}(\bar{e}, x, s) \wedge U(s) = y)$ böyle bir formüldür. Tersine, $\varphi(x, y)$, $\exists z \, \theta(x, y, z)$ olsun. $\theta$'yı sağlayan bir $\langle y, z \rangle$ ikilisi arayan ve $y$'yi veren bir program $f$'yi hesaplar ve @lem:ptot-search, $\mathsf{PA}$'nın onun tam olduğunu ispatladığını gösterir.

@thm:ptot-classification ile birlikte artık bir tek fonksiyon sınıfının dört betimlemesi vardır (@fig:dial-system-t). @cor:ptot-epsilon gereğince $F_{\varepsilon_0}$ fonksiyonunun T sisteminde bir terimi yoktur.

::: figure fig:dial-system-t {fig=f13-dial-system-t width=0.95}
Aynı fonksiyonların dört betimlemesi. $\mathsf{PA}$ içindeki bir ispatla ya da $\mathsf{HA}$ içindeki bir ispatla tamdırlar. T sisteminde kapalı bir terimleri vardır. $\alpha < \varepsilon_0$ olan bir $F_\alpha$ fonksiyonuyla sınırlı bir sürede hesaplanabilirler. Her ok, adımın nerede ispatlandığını söyler.
:::

## Bütün terimler birden

::: corollary cor:dial-termination (T sisteminin sona ermesi) {lean="none: Mathlib has no System T"}
$\mathbb{N}$ tipindeki her bir kapalı $a$ terimi için $\mathsf{PA}$, bir adım dizisinin $a$'dan bir sayı terimine götürdüğünü ispatlar. Ama $\mathsf{PA}$, “$\mathbb{N}$ tipindeki her kapalı $a$ terimi için bir adım dizisi $a$'dan bir sayı terimine götürür” cümlesini ispatlamaz.
:::

::: proof
@thm:indt-system-t-sn ve bu kısmın başındaki akıl yürütme gereğince bir adım dizisi $a$'dan bir sayı terimine götürür. Bir program bu tek diziyi kontrol edebilir, dolayısıyla birinci ifadeyi $\mathsf{PRA}$ bile bir hesaplamayla ispatlar.

İkincisi için $\mathsf{PA}$'nın cümleyi ispatladığını varsayalım. Şu $h$ fonksiyonuna bakın: $n$, $\mathbb{N} \to \mathbb{N}$ tipinde kapalı bir $t$ teriminin koduysa ve $v$, $t \, \underline{n}$'nin değeriyse $h(n) = v + 1$; $n$ böyle bir kod değilse $h(n) = 0$. $h$ için program, $t \, \underline{n}$'den bir sayı terimine giden bir adım dizisi arar. Varsayımımız ve @lem:ptot-search gereğince $\mathsf{PA}$ onun her girdide durduğunu ispatlar. @thm:dial-system-t gereğince $h$ için kapalı bir $t$ terimi vardır. Kodu $m$ olsun. O zaman $t \, \underline{m}$'nin değeri $h(m)$'dir ve $h$'nin tanımı gereğince bu değerin 1 fazlası $h(m)$'dir. Bu bir çelişkidir.
:::

Demek ki bu, $\forall \exists$ biçiminde olan ve $\mathsf{PA}$'nın ispatlamadığı bir doğru cümle daha verir. Bütün terimlerin değeri olduğunun ispatı ya bütün $C_\sigma$ formüllerini birden ya da $\varepsilon_0$ gibi bir ordinali gerektirir.

## Aritmetiğin ötesi

Yöntem $\mathsf{PA}$ ile biter mi? *Analiz* denen teori sayılardan ve sayı kümelerinden söz eder ve onda her formül için kavrama aksiyomu vardır. Onu yazmanın bir yolu, klasik mantıklı $\mathsf{HA}^\omega$ olan $\mathsf{PA}^\omega$ ile sayılar için seçim aksiyomu olan $\forall x^{\mathbb{N}} \, \exists y^\sigma \, A(x, y) \rightarrow \exists Y \, \forall x \, A(x, Y x)$'i birlikte almaktır. Klasik mantıkta bu aksiyom kavramayı verir: $A(x, y)$ için “ancak ve ancak $B(x)$ ise $y = 0$” formülünü alın. Negatif çeviriden sonra seçim aksiyomu artık bedava değildir, çünkü içinde çifte değillemeler durur. C. Spector onu yorumlayan yeni bir özyineleme buldu. *Bar özyinelemesi*, sonlu diziler üzerinde bir fonksiyonel tanımlar. Verilen bir $Y$ fonksiyoneli durma koşuluna henüz ulaşmadığı sürece diziyi sürdürür ve her sonsuz dizinin bu koşula ulaştığını varsayar.

::: theorem thm:dial-spector (Spector) {lean="none: stated without proof"}
$A$, $\mathsf{PA}^\omega$'nın sayılar için seçim aksiyomuyla ispatladığı bir cümle olsun. O zaman bütün tiplerde bar özyinelemesi eklenmiş T sisteminin öyle kapalı $t$ terimleri vardır ki $(A^N)_D(t, x)$, bar özyinelemesinin eşitlikleri ve zayıf bir genişleme kuralı eklenmiş $\mathsf{T}$'de ispatlanabilir.
:::

Bu teoremi ispatsız veriyoruz ve hiçbir yerde kullanmıyoruz [@spector1962; @kohlenbach2008, Bölüm 11]. Bar özyinelemesi bütün fonksiyonların modelinde geçerli değildir, çünkü süreksiz bir $Y$ koşuluna ulaşmayabilir. Sürekli fonksiyonellerin modellerinde geçerlidir. Demek ki Spector'un terimleri hesap yapar, ama durduklarını göstermek daha zordur. Ordinallerin diliyle, analiz $\varepsilon_0$'ın ve Bölüm 11'deki $\Gamma_0$ ordinalinin ötesindedir.

::: check chk:dial-system-t

1. $t = \lambda x . \, R_{\mathbb{N}} \, 0 \, (\lambda k . \lambda r . \, S (S r)) \, x$'in her $x$ için bir değeri olduğunu hangi cümle söyler? İspatında hangi $C_\sigma$ formülleri geçer?
2. Cümleyi bütün terimler için birden ispatlamaya çalışırsak @lem:dial-computable ispatı nerede bozulur?
3. $\mathbb{N}$ tipindeki kapalı bir terimin kodunu o terimin değerine götüren fonksiyon için T sisteminde bir terim var mıdır? Nedenini söyleyin.
:::
