---
title: "Banach cebirleri"
source: content/N7-functional-analysis/11-banach-algebras/02-gelf-algebras.md
source_hash: "d7d61dd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Wiener cebirinin, bir Banach uzayı üzerindeki operatörlerin ve kompakt bir uzay üzerindeki sürekli fonksiyonların yapısı aynıdır: tam bir norm ve normun kontrol ettiği bir çarpım. Bu kısım bu yapıyı tanımlar ve Bölüm 8'in spektrumunu ve Gelfand formülünü ona genişletir.

::: definition def:gelf-banach-algebra (Banach cebiri)
Karmaşık bir $A$ Banach uzayının birleşmeli ve çift doğrusal bir $(a, b) \mapsto a b$ çarpımı varsa ve bu çarpım aşağıdaki eşitsizliği sağlıyorsa $A$'ya **Banach cebiri** (Banach algebra) denir:
$$ \lVert a b \rVert \le \lVert a \rVert \, \lVert b \rVert \qquad (a, b \in A) . $$
$A$'nın bir birimi, her $a$ için $1 a = a 1 = a$ ve $\lVert 1 \rVert = 1$ olan bir $1$ elemanıdır. Bütün $a, b$'ler için $a b = b a$ ise cebir değişmelidir. Bir $b \in A$ için $a b = b a = 1$ ise $a$ elemanı tersinirdir ve $b$ onun $a^{-1}$ tersidir.
:::

::: lean def:gelf-banach-algebra
:::

Birim tektir: $1$ ve $1'$ birim ise $1 = 1 \cdot 1' = 1'$ olur. Eşitsizlik çarpımı sürekli yapar: $\lVert a b - a' b' \rVert \le \lVert a - a' \rVert \lVert b \rVert + \lVert a' \rVert \lVert b - b' \rVert$. Bu bölümde, aksini söylemedikçe, her Banach cebirinin bir birimi vardır. $A$'nın $1$'i içeren kapalı bir alt cebiri yine bir Banach cebiridir.

## Dört örnek

1. Bir $X \ne \{0\}$ Banach uzayı için $B(X)$ sınırlı operatörleri, operatör normuyla ve $S T = S \circ T$ çarpımıyla, birimi $I$ olan bir Banach cebiri oluşturur. $\lVert S T \rVert \le \lVert S \rVert \lVert T \rVert$ eşitsizliği normun tanımı gereğince geçerlidir. $\dim X \ge 2$ ise $B(X)$ değişmeli değildir.
2. Kompakt bir $K$ Hausdorff uzayı için $C(K)$ sürekli fonksiyonları, maksimum normuyla ve noktasal çarpımla, değişmeli bir Banach cebiri oluşturur. Birim, $1$ sabit fonksiyonudur ve $\lVert f g \rVert_\infty \le \lVert f \rVert_\infty \lVert g \rVert_\infty$'dur.
3. $\ell^1(\mathbb{Z})$ uzayı,
$$ (x * y)_n = \sum_{k \in \mathbb{Z}} x_k \, y_{n - k} $$ {#eq:gelf-convolution}
evrişimiyle birlikte değişmeli bir Banach cebiridir. Kısım 11.1'deki kestirim $\lVert x * y \rVert_1 \le \lVert x \rVert_1 \lVert y \rVert_1$ eşitsizliğini verir. Birim $e_0$'dır ve $e_m * e_n = e_{m + n}$'dir. $x \mapsto \sum_n x_n e^{i n t}$ dönüşümü, $\ell^1(\mathbb{Z})$'den $W$ üzerine, normu koruyan doğrusal birebir örten bir dönüşümdür ve @eq:gelf-product gereğince $x * y$'yi fonksiyonların çarpımına gönderir. Demek ki $W$ ile $\ell^1(\mathbb{Z})$ aynı Banach cebiridir. $n < 0$ için $x_n = 0$ olan diziler kapalı bir $\ell^1(\mathbb{N})$ alt cebiri oluşturur, çünkü onlar için @eq:gelf-convolution içindeki toplam $0 \le k \le n$ üzerinden alınır.
4. $\overline{\mathbb{D}}$ kapalı birim disk olsun. $\mathcal{A}(\mathbb{D})$ disk cebiri, polinomların $C(\overline{\mathbb{D}})$ içindeki kapanışıdır. $C(\overline{\mathbb{D}})$'nin $1$'i içeren kapalı bir alt cebiridir, dolayısıyla değişmeli bir Banach cebiridir.

@fig:gelf-algebras içindeki resim, değişmeli dört örneği, her birini Kısım 11.3'ün ona bağladığı kompakt uzayla birlikte gösteriyor. Bu uzay $\ell^1(\mathbb{Z})$ için çember, $\ell^1(\mathbb{N})$ ve $\mathcal{A}(\mathbb{D})$ için kapalı disktir.

::: figure fig:gelf-algebras {fig=n7-gelf-algebras width=0.95}
Dört değişmeli Banach cebiri ve karakter uzayları: kompakt bir $K$ uzayıyla $C(K)$, burada kapalı bir aralık; birim çemberle $\ell^1(\mathbb{Z})$; her biri kapalı birim diskle $\ell^1(\mathbb{N})$ ve disk cebiri. Her panelde işaretli nokta bir karakterdir.
:::

## Tersinir elemanlar

$G(A)$, $A$'nın tersinir elemanlarının kümesi olsun. $a, b \in G(A)$ ise $a b \in G(A)$ olur ve tersi $b^{-1} a^{-1}$'dir. N3'ün Neumann serisi (@prop:cmap-neumann) her Banach cebirinde işler.

::: proposition prop:gelf-units-open (Tersinir elemanlar açık bir küme oluşturur)
1. $\lVert a \rVert < 1$ ise $1 - a$ tersinirdir, $(1 - a)^{-1} = \sum_{n=0}^{\infty} a^n$ ve $\lVert (1 - a)^{-1} \rVert \le 1/(1 - \lVert a \rVert)$ olur.
2. $a \in G(A)$ ve $\lVert b - a \rVert < 1 / \lVert a^{-1} \rVert$ olsun. O zaman $b \in G(A)$ olur. Demek ki $G(A)$ açıktır.
3. 2\. maddede $q = \lVert a^{-1} \rVert \lVert b - a \rVert$ olsun. O zaman $\lVert b^{-1} - a^{-1} \rVert \le \lVert a^{-1} \rVert \, q / (1 - q)$ olur. Demek ki $a \mapsto a^{-1}$ dönüşümü $G(A)$ üzerinde süreklidir.
:::

::: proof
Madde 1, operatörün yerine $a$ konarak, kelimesi kelimesine @prop:cmap-neumann önermesinin ispatıdır. $\lVert a^n \rVert \le \lVert a \rVert^n$ olduğundan $s_N = \sum_{n \le N} a^n$ kısmi toplamları bir Cauchy dizisi oluşturur ve $(1 - a) s_N = s_N (1 - a) = 1 - a^{N+1} \to 1$ olur.

Madde 2 için $c = a^{-1} (a - b)$ olsun. O zaman $\lVert c \rVert \le q < 1$ olur ve $b = a (1 - c)$, 1. madde gereğince iki tersinir elemanın çarpımıdır.

Madde 3 için $b^{-1} = (1 - c)^{-1} a^{-1}$'dir, dolayısıyla
$$ b^{-1} - a^{-1} = \big( (1 - c)^{-1} - 1 \big) a^{-1} = \sum_{n=1}^{\infty} c^n a^{-1} , $$
olur ve bunun normu en çok $\sum_{n \ge 1} q^n \lVert a^{-1} \rVert = \lVert a^{-1} \rVert q / (1 - q)$'dur.
:::

::: lean prop:gelf-units-open
:::

2\. maddedeki yuvar, tersinir olmayan elemanların kümesine ulaşabilir. @fig:gelf-units içindeki resim bunu, operatör normlu karmaşık $2 \times 2$ matrislerin cebirinde, $a = \operatorname{diag}(2, 1)$ için, yani $\lVert a^{-1} \rVert = 1$ iken gösteriyor. Resim, $\begin{pmatrix} 2 + s & t \\ t & 1 + s \end{pmatrix}$ gerçek simetrik matrislerinin düzlemini çiziyor. $a$'dan farkın özdeğerleri $s \pm t$'dir, dolayısıyla yuvar $|s| + |t| < 1$ karesidir. Tersinir olmayan matrisler $(2 + s)(1 + s) = t^2$ denklemini sağlar ve bu eğri kareye $s = -1$, $t = 0$'da değer.

::: figure fig:gelf-units {fig=n7-gelf-units width=0.6}
Köşegeni $(2 + s, 1 + s)$ olan ve köşegen dışındaki elemanları $t$ olan simetrik matrislerin düzlemi. Boyalı kare, @prop:gelf-units-open önermesinin 2. maddesindeki $\operatorname{diag}(2, 1)$ merkezli yuvardır. İki eğri, tersinir olmayan matrislerin kümesini oluşturur. Bu küme kareye bir köşede değer.
:::

## Spektrum

Spektrum, Bölüm 8'deki gibi tanımlanır. $a \in A$ için $\sigma(a)$, $z - a$'nın tersinir olmadığı $z \in \mathbb{C}$ sayılarının kümesidir ve $r(a) = \max \{ |z| : z \in \sigma(a) \}$ spektral yarıçaptır. $A = B(X)$ için bir operatör, sınırlı ters teoremi (@thm:omap-bounded-inverse) gereğince, ancak ve ancak birebir örten bir dönüşüm ise $B(X)$ içinde tersinirdir. Demek ki $\sigma(T)$, @def:sptr-spectrum tanımındaki spektrumdur. $\mathbb{C} \setminus \sigma(a)$ üzerinde $R(z) = (z - a)^{-1}$ olsun.

@exr:sptr-gelfand-ring alıştırması sonraki iki sonucu istemişti. Şimdi onları ispatlıyoruz. Kısım 8.4 ve 8.5'in ispatları üç değişiklikle geçerli kalır: $T$ yerine $a$, $I$ yerine $1$ ve $f(R(z) x)$ yerine $R(z)$'ye uygulanan bir $f \in A^*$ fonksiyoneli.

::: proposition prop:gelf-spectrum (Spektrum kompakttır ve boş değildir)
Her $a \in A$ için $\sigma(a)$, $|z| \le \lVert a \rVert$ diskinin kompakt ve boş olmayan bir alt kümesidir.
:::

::: proof
$|z| > \lVert a \rVert$ için $z - a = z (1 - a / z)$ yazın. Bu, @prop:gelf-units-open önermesinin 1. maddesi gereğince tersinirdir. 2. madde gereğince $\sigma(a)$'nın tümleyeni açıktır. Demek ki, @thm:sptr-closed-bounded teoreminde olduğu gibi, $\sigma(a)$ kapalı ve sınırlıdır ve rezolvent 3. madde gereğince süreklidir.

@prop:sptr-resolvent-identity rezolvent özdeşliği aynı ispatla geçerlidir. $f \in A^*$ için @lem:sptr-cauchy-riemann lemmasının 1. maddesi, $f(R(z)^2 x)$ yerine $f(R(z)^2)$ ile, $g(z) = f(R(z))$ için geçerlidir. $\sigma(a)$'nın boş olduğunu varsayalım. O zaman @thm:sptr-nonempty teoreminin ispatı her $f \in A^*$ için $f(a^{-1}) = 0$ verir. Burada $a a^{-1} = 1 \ne 0$ olduğundan $a^{-1} \ne 0$'dır. Normlayan bir fonksiyonel (@exr:hahn-complex-real), $f(a^{-1}) = \lVert a^{-1} \rVert \ne 0$ olan bir $f$ verir; bu bir çelişkidir.
:::

::: lean prop:gelf-spectrum
:::

::: proposition prop:gelf-radius (Gelfand formülü)
Her $a \in A$ için şu geçerlidir:
$$ r(a) = \lim_{n \to \infty} \lVert a^n \rVert^{1/n} = \inf_{n \ge 1} \lVert a^n \rVert^{1/n} . $$
:::

::: proof
@prop:sptr-polynomial-mapping önermesinin ispatı $z \in \sigma(a)$ için $z^n \in \sigma(a^n)$ verir, dolayısıyla $r(a)^n \le r(a^n) \le \lVert a^n \rVert$ olur. Öteki sınır için, @thm:sptr-gelfand teoreminin ispatını $h(z) = z^{n+1} f(R(z))$ ve $f \in A^*$ ile izleyin. $h$'nin büyük bir çember üzerindeki ortalaması $f(a^n)$'dir, dolayısıyla $|f(a^n)| \le C_\rho \rho^{n+1} \lVert f \rVert$ olur. $f(a^n) = \lVert a^n \rVert$ ve $\lVert f \rVert = 1$ olan normlayan bir fonksiyonel, her $\rho > r(a)$ için $\lVert a^n \rVert \le C_\rho \rho^{n+1}$ verir.
:::

::: lean prop:gelf-radius
:::

Spektrum cebire bağlıdır. $C(\mathbb{T})$ içinde $z$ fonksiyonunun $\overline{z}$ tersi vardır ve spektrumu $\mathbb{T}$'dir. Disk cebirinde ise spektrumu $\overline{\mathbb{D}}$'dir. @exr:sptr-gelfand-ring alıştırmasının 3. maddesi bunu polinomların $C(\mathbb{T})$ içindeki kapanışı için gösterdi; bu kapanış, maksimum modül ilkesi gereğince, disk cebirinin çembere kısıtlanmışıdır. Kısım 11.4 aynı olayı $\ell^1(\mathbb{Z})$ ve $\ell^1(\mathbb{N})$ içindeki $e_1$ için bulur.

## Gelfand-Mazur teoremi

Sıfırdan farklı her elemanı tersinir olan bir Banach cebirine Banach bölme cebiri denir. Sonraki sonuca **Gelfand-Mazur teoremi** (Gelfand-Mazur theorem) denir.

::: theorem thm:gelf-mazur (Gelfand-Mazur)
$A$, sıfırdan farklı her elemanı tersinir olan birimli bir Banach cebiri olsun. O zaman $A = \{ z 1 : z \in \mathbb{C} \}$ olur.
:::

::: proof
$a \in A$ olsun. @prop:gelf-spectrum gereğince bir $z \in \sigma(a)$ vardır. O zaman $z - a$ tersinir değildir, dolayısıyla $z - a = 0$ ve $a = z 1$ olur.
:::

::: lean thm:gelf-mazur
:::

Teorem karmaşık skalerler gerektirir. Gerçek sayılar üzerinde $\mathbb{C}$, boyutu $2$ olan bir Banach bölme cebiridir. Kısım 11.3, teoremi değişmeli bir Banach cebirinin bölüm cebirlerine uygular.

::: check chk:gelf-algebras
1. $\lVert a \rVert < 1$ olsun. $\lVert (1 - a)^{-1} - 1 \rVert \le \lVert a \rVert / (1 - \lVert a \rVert)$ olduğunu gösterin.
2. $C[-1, 2]$ içinde $f(s) = s^2$ için $\sigma(f)$ ve $r(f)$'yi bulun ve Gelfand formülünü kontrol edin.
3. $N$, köşegenin üstündeki köşede $1$, öteki yerlerde $0$ olan $2 \times 2$ matris olsun. $B(\mathbb{C}^2)$ içinde $\sigma(N)$, $r(N)$ ve $\lVert N \rVert$'yi bulun.
:::
