---
title: Makineler olmadan polinom zaman
source: content/F13-proof-theory/09-bounded-arithmetic/04-barm-cobham.md
source_hash: "81d0a55e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir teori sayılardan ve fonksiyonlardan söz eder, şeritlerden ve durumlardan söz etmez. Bu kısım hızlı fonksiyonları makine olmadan betimler: birkaç temel fonksiyon, bileşke ve bir özyineleme biçimiyle.

## Polinom zamanlı fonksiyonlar

Makineler kelimeler üzerinde, bizim fonksiyonlarımız ise sayılar üzerinde çalışır. Bir sayıyı ikili tabanda, önüne sıfır koymadan yazarız, 0'ı da boş kelime olarak yazarız. Demek ki $x$, $|x|$ sembollü bir kelimedir. Birden çok sayının arasına virgül koyarız.

::: definition def:barm-fp (Polinom zamanlı fonksiyonlar) {lean="none: planned as a tie to the machines of Mathlib with polynomial time, not yet done"}
Bir ya da daha çok şeridi olan bir $M$ makinesi bir $f \colon \mathbb{N}^k \to \mathbb{N}$ fonksiyonunu hesaplıyorsa ve zaman sınırı olarak bir $p$ polinomu varsa $f$'ye *polinom zamanda hesaplanabilir* denir. Yani $M$, $x_1, \dots, x_k$ üzerinde en çok $p(|x_1| + \dots + |x_k|)$ adım sonra durur. $\mathsf{FP}$ bu fonksiyonların kümesidir.
:::

Birden çok şerit yalnızca bir kolaylıktır. @thm:turm-multitape gereğince bir şeritli bir makine aynı fonksiyonu $O((n + t)^2)$ adımda hesaplar. Burada $n$ girdinin uzunluğu, $t$ de ilk makinenin adım sayısıdır.

Toplama $\mathsf{FP}$'dedir: Sayıları iki şeride yazın ve sağdan başlayarak basamak basamak toplayın. Çarpma da öyledir. $2^x$ fonksiyonu $\mathsf{FP}$'de değildir, çünkü makinenin $x + 1$ basamak yazması gerekirdi.

## Basamaklar üzerinde özyineleme

İlkel özyineleme $f(z)$'yi $f(z - 1)$'den hesaplar. 100 basamaklı bir sayı için bu, yaklaşık $2^{100}$ adımlık bir zincirdir. Ama $z$'den $\lfloor z / 2 \rfloor$'ye de geçebiliriz. Bu kısımda bu sayı için $z'$ yazıyoruz. Bu, son basamağı atılmış $z$'dir, dolayısıyla $|z|$ adım sonra 0'a varırız. @fig:barm-cobham böyle bir zincir gösterir.

::: figure fig:barm-cobham {fig=f13-barm-cobham width=0.95}
$z = 99$'un basamakları üzerinde özyineleme. Aşağı inerken her adım son basamağı atar ve yedi adım 0'a götürür. Yukarı çıkarken $f$'nin değeri, yarının değerinden hesaplanır.
:::

Böyle her özyineleme hızlı mıdır? Adımı azdır, ama bir adım değeri çok uzatabilir.

::: example ex:barm-unbounded (Uzun değerli kısa bir özyineleme)
$f(0) = 1$ ve $z > 0$ için $f(z) = 2 \cdot f(z')^2$ olsun. Zincir boyunca değerler $1, 2, 8, 128, 32\,768, \dots$, yani ikinin üsleri $0, 1, 3, 7, 15, \dots$ olan kuvvetleridir. $|z| = n$ ise $f(z) = 2^{2^n - 1}$'dir ve bu, $2^n$ basamaklı bir sayıdır. $z = 99\,999$ için yalnızca 17 adım, 131 072 basamaklı bir sayıya götürür. Her kare alma uzunluğu iki katına çıkarır.
:::

Demek ki ikinci bir koşula ihtiyacımız vardır: Değer, bilinen bir sınırın altında kalmalıdır.

::: definition def:barm-bounded-recursion (Gösterim üzerinde sınırlı özyineleme) {lean="none: Mathlib has recursion on binary digits, but not this form with a bound"}
$g(\vec{x})$, $h(\vec{x}, z, v)$ ve $k(\vec{x}, z)$ fonksiyonlar olsun. Şu eşitlikler sağlanıyorsa $f$ fonksiyonu bunlardan **gösterim üzerinde sınırlı özyineleme** (bounded recursion on notation) ile elde edilir:
$$ f(\vec{x}, 0) = g(\vec{x}) , \qquad f(\vec{x}, z) = \min \bigl( h(\vec{x}, z, f(\vec{x}, z')), \; k(\vec{x}, z) \bigr) \quad \text{şunlar için: } z > 0 , \quad z' = \lfloor z / 2 \rfloor . $$
$\mathcal{C}$ kümesi, temel fonksiyonları içeren ve bileşke ile gösterim üzerinde sınırlı özyineleme altında kapalı olan en küçük fonksiyon kümesidir. Temel fonksiyonlar şunlardır: izdüşümler, $0$, $S(x)$, $2x$, $\lfloor x / 2 \rfloor$, $x \bmod 2$, $x \mathbin{\#} y$ ve $c(x, y, z)$ seçimi; bu seçimin değeri, $x = 0$ ise $y$, değilse $z$'dir.
:::

“Gösterim”, bir sayının basamakları için kullanılan eski bir sözcüktür. A. Cobham'ın biçiminde sınır bir koşuldur: Özyinelemeye yalnızca değerleri en çok $k(\vec{x}, z)$ ise izin verilir. O zaman fonksiyonu yazabilmeden önce bir olguyu bilmek gerekir. Bizim kırpmamızla bütün $g$, $h$, $k$'ler bir fonksiyon verir. Cobham'ın biçimi, kırpmanın hiç devreye girmediği durumdur.

::: example ex:barm-base-three (Kırpmayla ve kırpmasız)
$z$'nin ikili basamaklarını 3 tabanındaki basamaklar olarak okuyun. Bu, $f(0) = 0$ ve $f(z) = 3 \cdot f(z') + (z \bmod 2)$ özyinelemesidir. İkili tabanda 110 olan $z = 6$ için $9 + 3 + 0 = 12$ elde ederiz. $z \mathbin{\#} z$ sınırıyla kırpma hiç devreye girmez, çünkü $n \ge 2$ için $3^n \le 2^{n \cdot n}$'dir, $z = 1$ için de değer 1'dir.

Şimdi bunun yerine $2z$ sınırını alın. @fig:barm-bounded ne olduğunu gösterir. $z = 4$ için adım 9 verir ve sınır onu 8 yapar. Sonra $f(8)$ ve $f(9)$, 9'dan değil 8'den hesaplanır. Sonuç yine bir fonksiyondur, ama istediğimiz fonksiyon değildir. Demek ki bir sınırın yeterince büyük olduğunu ispatlamak gerekir.
:::

::: figure fig:barm-bounded {fig=f13-barm-bounded width=0.95}
@ex:barm-base-three içindeki özyinelemenin, $2z$ sınırıyla, 1'den 15'e kadar $z$'ler için değerleri. Her $z$ sayısı yarısının altında durur. Sınırın devreye girdiği yerde adımın verdiği değerin üstü çizilidir.
:::

## İki program

::: example ex:barm-addition (Kaydırma ve toplama)
*Kaydırma.* $x$ sınırıyla $\mathrm{sh}(x, 0) = x$ ve $\mathrm{sh}(x, z) = \lfloor \mathrm{sh}(x, z') / 2 \rfloor$ olsun. Bu, son $|z|$ basamağı atılmış $x$, yani $\lfloor x / 2^{|z|} \rfloor$'dir.

*Toplama.* Okulda sağdan toplar ve bir elde tutarız. Burada soldan gidiyoruz. $X$ ve $Y$, $x$ ve $y$'nin o ana kadar okuduğumuz kısımları olsun. İkisinin de birer basamağını daha okuyunca $X + Y$, $2 (X + Y)$ artı iki yeni basamak olur. İkili tabanda $101 + 011$ olan $5 + 3$ için toplamlar 0, sonra $0 + 1 + 0 = 1$, sonra $2 + 0 + 1 = 3$ ve $6 + 1 + 1 = 8$'dir.

Bunu bir özyineleme olarak yazmak için $w = (2x + 1) \mathbin{\#} (2y + 1)$ olsun. Bunun basamağı $x$'inkinden de $y$'ninkinden de çoktur, bu yüzden $x$ ve $y$'yi, önlerine sıfırlar koyarak, $|w|$ basamakla yazarız. $z$, $w$'nin ilk $j$ basamağının oluşturduğu sayı olsun. O zaman $u = \mathrm{sh}(w, z)$'nin $|w| - j$ basamağı vardır ve $X = \mathrm{sh}(x, u)$, $x$'in $j$ adım sonra okumuş olduğumuz kısmıdır. Son basamağı yeni basamaktır. Demek ki özyineleme şudur:
$$ a(0) = 0, \qquad a(z) = 2 \cdot a(z') + \bigl( \mathrm{sh}(x, u) \bmod 2 \bigr) + \bigl( \mathrm{sh}(y, u) \bmod 2 \bigr) , \qquad u = \mathrm{sh}(w, z) . $$
$x$, $y$ ve $w$ sayıları $a$'nın öbür argümanlarıdır. $v$'ye bir $i$ basamağını eklemek için $c(i, v, S(v))$'yi alın. Sınır $w$'dir, çünkü $x + y < 2^{(|x| + 1) \cdot (|y| + 1)} = w$'dir. O zaman $x + y = a(w)$'dir.
:::

Çarpma, @exr:barm-multiplication alıştırmasıdır. @sec:barm-computing böyle tanımları bir sayaçla çalıştırır.

## Cobham teoremi

::: theorem thm:barm-cobham (Cobham) {lean="none: the proof goes through the machines of F5"}
$\mathcal{C}$'deki fonksiyonlar, polinom zamanda hesaplanabilir fonksiyonlardır: $\mathcal{C} = \mathsf{FP}$.
:::

İspatın iki yarısı vardır. Uzunluklara dikkat edersek bir makine her tanımı uygulayabilir. $\mathcal{C}$ de her makineyi taklit edebilir: Bir konfigürasyon bir sayı olur ve bir özyineleme adımı tekrarlar.

::: proof
*Tanımlardan makinelere.* $f$'nin $\mathcal{C}$'deki tanımı üzerinde tümevarım kullanırız. Her temel fonksiyon $\mathsf{FP}$'dedir. $x \mathbin{\#} y$ için makine bir 1, sonra $x$'in her basamağı için $y$'nin basamakları kadar sıfır yazar.

$f(\vec{x}) = h(g_1(\vec{x}), \dots, g_m(\vec{x}))$ olsun. Makine $g_i(\vec{x})$ değerlerini ayrı şeritlerde hesaplar, sonra $h$'nin makinesini bunların üzerinde çalıştırır. Bir makine her adımda en çok bir sembol yazar, dolayısıyla bu değerlerin uzunlukları en çok $\vec{x}$'in uzunluğunun bir polinomu kadardır. Bir polinomun polinomu bir polinomdur, dolayısıyla $f$, $\mathsf{FP}$'dedir.

$f$, $g$, $h$, $k$'den gösterim üzerinde sınırlı özyinelemeyle elde edilsin. Makine $v = g(\vec{x})$'i hesaplar. $j = 1, \dots, |z|$ için $z_j$, $z$'nin ilk $j$ basamağının oluşturduğu sayı olsun. $j$ numaralı turda makine $h(\vec{x}, z_j, v)$ ve $k(\vec{x}, z_j)$'yi hesaplar ve küçük olanı yeni $v$ olur. $|z|$ turdan sonra $v$, $f(\vec{x}, z)$'dir. Bir tur ne kadar sürer? $v$ sayısı her zaman en çok, $g$'nin ya da $k$'nin, $\vec{x}, z$'den uzun olmayan argümanlardaki bir değeri kadardır. Demek ki $\vec{x}, z$'nin uzunluğunun, bütün turlarda $|v|$'yi sınırlayan ortak bir polinomu vardır. Dolayısıyla her turun süresi de bir polinomla sınırlıdır ve $f$, $\mathsf{FP}$'dedir.

*Makinelerden tanımlara.* Bir şeritli bir makine $f$'yi polinom zamanda hesaplasın. Makinenin en çok $d$ durumu ve en çok $d$ şerit sembolü olacak biçimde bir $d = 2^e$ seçin. Semboller, boş sembol 0 olmak üzere, $d$'nin altındaki sayılardır. F5'in Kısım 2.5'indeki gibi şerit bir sayı ikilisidir. $R$'nin $d$ tabanındaki basamakları kafadan sağa doğru sembollerdir ve son basamak kafanın altındaki semboldür. $L$'de kafanın solundaki semboller vardır ve son basamak en yakın olanıdır.

*(1) Adım.* Makinenin $a$'yı okuduğunu ve $b$'yi yazdığını varsayalım. @eq:turm-move-numbers gereğince yeni ikili şudur:
$$ \bigl( d L + b, \; \lfloor R / d \rfloor \bigr) \;\; \text{(sağa)}, \qquad \bigl( \lfloor L / d \rfloor, \; d \cdot (d \lfloor R / d \rfloor + b) + (L \bmod d) \bigr) \;\; \text{(sola)}. $$
$d$ ile çarpmak ya da $d$'ye bölmek için $2x$'i ya da $\lfloor x / 2 \rfloor$'yi tam olarak $e$ kez uygularız. $\lfloor x / 2 \rfloor$ ve $x \bmod 2$ ile bir sayının son $e$ ikili basamağını, böylece $a$'yı, durumu ve $L \bmod d$'yi buluruz. Sonlu sayıdaki durumun her biri için makinenin tablosu bir bileşke verir ve $c$ doğru durumu seçer. Makine durursa adım hiçbir şeyi değiştirmez.

*(2) Bir konfigürasyon için bir sayı.* Bir özyinelemenin tek bir değeri vardır, bizim ise üç sayımız vardır: $L$, $R$ ve $q$ durumu. $w$, $L, R < 2^{|w|}$ olan bir sayı olsun. $C = (L \cdot 2^{|w|} + R) \cdot d + q$'yu kullanırız. Bunu yazmak ve okumak için $\mathcal{C}$'de iki fonksiyona daha ihtiyacımız vardır. Birincisi $\mathrm{up}(x, w) = x \cdot 2^{|w|}$'dir: $x$'ten başlayın ve $(2x + 1) \mathbin{\#} (2w + 1)$ sınırıyla her adımda iki katını alın. İkincisi, $\mathrm{low}(x, 0) = 0$ olmak üzere $\mathrm{low}(x, w) = x \bmod 2^{|w|}$'dir. $w'$'den $w$'ye giden adımda öne $x$'in bir basamağı daha gelir. Bu, $\mathrm{sh}(x, w')$'nün son basamağıdır. 1 ise $2^{|w'|} = w' \mathbin{\#} 1$ ekleriz. Sınır $x$'tir. $\lfloor C / d \rfloor$'den $\mathrm{low}$ ile $R$'yi, $\mathrm{sh}$ ile $L$'yi elde ederiz. Demek ki $\mathcal{C}$'deki bir fonksiyon $C$'den sonraki konfigürasyonun sayısına götürür.

*(3) Çalışma.* Girdinin uzunluğu $n$ olsun ve $T$ adım sayısını sınırlasın. Kafa en çok $T$ yeni hücreyi ziyaret eder, dolayısıyla $L$ ve $R$'nin $d$ tabanında en çok $n + T$, ikili tabanda en çok $e (n + T)$ basamağı vardır. Bu, $\vec{x}$'in uzunluklarının bir polinomudur. @prop:barm-growth önermesinin ispatı gereğince $|w(\vec{x})| \ge e (n + T)$ olan bir $w(\vec{x})$ terimi vardır ve bu terim $x_i$'lerden yalnızca $0$, $S$, iki katını alma ve $\#$ ile yapılır. Bu $w$'yi hem kod için hem de saat olarak alırız: $\mathrm{run}(0)$, $C_0$ başlangıcıdır ve $\mathrm{run}(z)$, $\mathrm{run}(z')$'den sonraki konfigürasyondur. $z = w$ için bunlar $|w| \ge T$ adımdır ve makine durduktan sonra hiçbir şey değişmez. Demek ki $\mathrm{run}(w)$ son konfigürasyondur. Bütün $C$'ler $d \cdot 2^{2 |w|} = d \cdot (w \mathbin{\#} \bar{3})$'ün altındadır ve sınır budur.

*(4) Girdi.* Başlangıçta $L = 0$'dır ve girdi $R$'dedir. $x_1$'in ilk basamağı kafanın altındadır, dolayısıyla $R$'nin son basamağı olmalıdır. $\sigma_0$ ve $\sigma_1$, 0 ve 1 sembollerinin sayıları olsun. Şu fonksiyon
$$ \mathrm{in}(x, r, 0) = r , \qquad \mathrm{in}(x, r, z) = d \cdot \mathrm{in}(x, r, z') + \sigma_i , \quad i = \mathrm{sh}(x, z') \bmod 2 $$
$x$'in basamaklarını, $x$'in son basamağından başlayarak, birer birer $r$ kelimesinin önüne koyar. $z = x$ için bütün basamaklar bitmiştir. $r = 0$ ile başlar, bu fonksiyonu $x_k$ için kullanır, sonucun önüne bir virgül koyar, $x_{k - 1}$ ile devam eder ve böyle sürdürürüz. (3)'teki gibi bir terim sınırdır.

*(5) Çıktı.* Sonunda $R$'nin $d$ tabanındaki basamakları $y$ sonucunun sembolleridir ve $y$'nin ilk basamağı en sondadır. $\mathrm{rest}(z)$, $\mathrm{sh}$ gibi bir özyinelemeyle, $d$ tabanındaki son $|z|$ basamağı atılmış $R$ olsun. O zaman $y$'yi ilk basamağından başlayarak okuruz:
$$ \mathrm{out}(0) = 0 , \qquad \mathrm{out}(z) = \begin{cases} 2v & \text{eğer } \mathrm{rest}(z') \text{ sayısının son sembolü } \sigma_0 , \\ 2v + 1 & \text{eğer o sembol } \sigma_1 , \\ v & \text{öbür bütün durumlarda,} \end{cases} \qquad v = \mathrm{out}(z') . $$
$y$'nin $m \ge 1$ basamağı varsa bütün değerler $2^m$'nin altındadır ve $R \ge d^{m - 1} \ge 2^{m - 1}$'dir. Demek ki $2R$ bir sınırdır. $|w| \ge m$ olduğundan $\mathrm{out}(w)$ değeri $y = f(\vec{x})$'tir. Demek ki $f$, $\mathcal{C}$'dedir.
:::

$\mathcal{C}$'deki bir tanım hiçbir polinomdan ve hiçbir adım sayısından söz etmez. Polinom, bir sayıyı bir basamaktan fazla uzatan tek temel fonksiyon olan $\#$ sembolünde gizlidir.

## Üç araç

$\mathsf{FP}$ hakkındaki şu olguları sık sık kullanacağız.

::: corollary cor:barm-tools (Sınırlar, testler ve kısa aramalar) {lean="none: it follows from the theorem of Cobham, which has no Lean proof here"}
$f$, $g$ ve $s$, $\mathsf{FP}$'de olsun.

1. $0, S, +, \cdot, \#$ sembolleriyle yapılan ve bütün $\vec{x}$'ler için $f(\vec{x}) \le b(\vec{x})$ koşulunu sağlayan bir $b(\vec{x})$ terimi vardır.
2. $B(\vec{x})$, $f(\vec{x}) = g(\vec{x})$ ve $f(\vec{x}) \le g(\vec{x})$ biçimindeki eşitlik ve eşitsizliklerden $\neg$, $\wedge$ ve $\vee$ ile yapılmış olsun. O zaman $B(\vec{x})$ doğruysa 1, değilse 0 olan fonksiyon $\mathsf{FP}$'dedir.
3. $B(\vec{x}, u)$, 2. maddedeki gibiyse, $B(\vec{x}, u)$'yu sağlayan en küçük $u \le |s(\vec{x})|$'i, böyle bir $u$ yoksa 0'ı veren fonksiyon $\mathsf{FP}$'dedir.
:::

::: proof
$f(\vec{x})$'in uzunluğu en çok $\vec{x}$'in uzunluklarının bir polinomu kadardır ve 1. madde @prop:barm-growth ile çıkar. 2. madde için bir makine değerleri hesaplar ve karşılaştırır. 3. madde için sırayla $u = 0, 1, 2, \dots$ değerlerini dener. Bunlar en çok $|s(\vec{x})| + 1$ testtir ve her biri polinom zaman alır.
:::

Üçüncü maddede aramanın bir *uzunlukta* bitmesi önemlidir. $s(\vec{x})$'in kendisine kadar bir arama $2^n$ test gerektirebilir.

::: check chk:barm-cobham

1. $6 + 7$'yi @ex:barm-addition içindeki özyinelemeyle, öne sıfır koymadan hesaplayın.
2. $f(0) = 1$ ve $f(z) = f(z') + f(z')$ olsun. $f(z)$ ne kadar uzundur? $\#$ ile bir sınır verin.
3. İspatta, $k$ sınırı olmasaydı ilk yarı nerede yürümezdi?
:::
