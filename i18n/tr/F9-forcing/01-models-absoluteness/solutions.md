---
title: Çözümler
source: content/F9-forcing/01-models-absoluteness/solutions.md
source_hash: "a5216367"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:absm-opening
1. Üç. $\{a, b\}$ çifti ancak ve ancak $a, b \in V_2 = \{0, 1\}$ ise $V_3$'tedir. Çiftler $\{0\}$, $\{1\}$ ve $\{0, 1\}$ kümeleridir.
2. $V_3$'te yanlıştır: $0$, $1$, $\{1\}$ ve $2$ elemanlarının sırasıyla 0, 1, 1 ve 2 elemanı vardır. $V_4$'te doğrudur, örneğin $\{0, 1, 2\}$ için.
3. $1 = \{0\}$ ve $\{0, 2\}$ kümeleri. İkinci kümenin $2$ elemanı $\{0, 1, \{0, 2\}\}$ içinde değildir, bu yüzden her iki kümenin de orada yalnızca $0$ elemanı vardır.
:::

::: answer chk:absm-relativization
1. Önce $\varphi$ şudur: $\exists y\, \forall z\, (z \in y \leftrightarrow \forall u\, (u \in z \to u \in x))$. O hâlde $\varphi^M$ şudur:
$$ \exists y\, \Bigl( y \in M \wedge \forall z\, \bigl( z \in M \to ( z \in y \leftrightarrow \forall u\, (u \in M \to (u \in z \to u \in x)) ) \bigr) \Bigr) . $$
2. Evet. Cümle $\exists x \in M\ \forall y \in M\ (y \notin x)$ biçimindedir. $1 = \{0\}$ kümesi böyle bir $x$'tir, çünkü $0 \notin M$. İçeriden bakıldığında boş görünür.
3. $T$'nin $\exists x\, (x \in N)$ cümlesini ispatladığı varsayımı sağlanmaz. $N = \emptyset$ için $\forall$ ile başlayan her cümle doğrudur. Bu yüzden $\forall$ ile başlayan bütün aksiyomlar doğrudur. Sonsuzluk aksiyomu $\exists$ ile başlar ve yanlıştır. Mantığın ispatladığı $\exists x\, (x = x)$ cümlesi de bu $N$ için yanlıştır.
:::

::: answer chk:absm-axioms
1. Çiftleme doğrudur: $a, b \in \omega$ için $c = \max(a, b) + 1$ alın. Birleşim doğrudur, çünkü $\bigcup n \subseteq n$. Ayırma yanlıştır: $\{1\}$ kümesi, $2$'nin “$x$ boş değildir” ile tanımlanan alt kümesidir ve $\{1\}$ bir doğal sayı değildir.
2. $\mathbb{R}$ sayılamazdır, bu yüzden $H(\omega_1)$'de değildir. Bir kesim, rasyonel sayılardan oluşan bir kümedir. Her rasyonel sayı kalıtsal sayılabilirdir ve bir kesim bunlardan oluşan sayılabilir bir kümedir. O hâlde @lem:absm-h-kappa, madde 3 gereğince her gerçek sayı $H(\omega_1)$'dedir.
3. Yerine koyma. $A = \omega$ alın ve $\psi(n, y)$, $y = \omega + n$ desin. $V_{\omega + \omega}$'da her değer vardır, ama bunların hepsini içeren bir kümenin rankı en az $\omega + \omega$'dır. $H(\omega_1)$'de $\{\omega + n : n \in \omega\}$ kümesi, sayılabilir ordinallerden oluşan sayılabilir bir kümedir, bu yüzden oradadır.
:::

::: answer chk:absm-delta-zero
1. “$z = x \cap y$” şudur: $\forall u \in z\ (u \in x \wedge u \in y) \wedge \forall u \in x\ (u \in y \to u \in z)$. “$x$ tek elemanlı bir kümedir” şudur: $\exists y \in x\ \forall u \in x\ (u = y)$.
2. “$x$'ten $y$ üzerine birebir örten bir $f$ fonksiyonu vardır” önermesi $\Sigma_1$'dir, çünkü “$f$, $x$'ten $y$ üzerine birebir örten bir fonksiyondur” $\Delta_0$'dır. Bu yüzden yukarı doğru mutlaktır. ZFC'nin sayılabilir geçişken bir $M$ modelinin var olduğunu varsayalım. O zaman önerme $M$ için mutlak değildir, bu yüzden @cor:absm-sigma-one gereğince ZFC'de bir $\Pi_1$ formülüne denk değildir. Çünkü $M$, $\mathbf{V}$'de eşgüçlü olan ama $M$'de eşgüçlü olmayan sonsuz kümeler içerir, örneğin $\omega$ ve $\omega_1^M$.
3. Evet. “$\alpha$ bir kardinaldir” $\Pi_1$'dir. Bir $f \in M$ fonksiyonu $\alpha$'nın bir elemanını $\alpha$ üzerine örten olarak götürüyorsa $f \in N$ olur ve orada da aynısını yapar. O hâlde önerme $N$'den $M$'ye iner.
:::

::: answer chk:absm-recursion
1. En küçük tanım kümesi $\{x\} \cup \operatorname{TC}(x) = \{0, 1, \{1\}, \{\{1\}\}, x\}$ kümesidir. Yaklaşım şudur:
$$ \{(0, 0), \ (1, 1), \ (\{1\}, 2), \ (\{\{1\}\}, 3), \ (x, 4)\} . $$
2. Ordinallerin toplamı @prop:absm-recursive-notions gereğince mutlak bir fonksiyondur ve @def:absm-absolute gereğince $M$'nin elemanlarındaki değerleri $M$'dedir. $\omega \in M$ olduğundan $\omega + \omega \in M$ de olur.
3. İspat, $y \mathrel{R} x$ olduğu her durumda $\rho(y) < \rho(x)$ olan bir $\rho \in M$ fonksiyonu ister. Böyle bir fonksiyon ne $M$'de ne de dışında vardır, çünkü $\rho(0) > \rho(2) > \rho(4) > \cdots$ azalan bir ordinal dizisi olurdu. Başarısız olan adım, $M$ içindeki özyinelemedir. Onun ispatı yaklaşımlar kurar ve hiçbir yaklaşımın ulaşmadığı noktaların $X$ kümesini ayırır. $\mathbf{V}$'de bu $X$, çift sayıların kümesidir. $M$'de ne bu küme ne de yaklaşımlar vardır, bu yüzden ispat $M$'de yürütülemez.
:::

::: answer chk:absm-well-founded-sets
1. $\emptyset$, $\mathrm{WF}$'dedir. $a \cap b$ de boştur, çünkü $b \ne a$; bu yüzden $\mathrm{WF}$'dedir. $a$ kümesi ise değildir: $\{a, b\}$ kümesinin $\in$-minimal elemanı yoktur, çünkü $b \in a$ ve $a \in b$. $\{a, 1\}$ kümesinin $a \notin \mathrm{WF}$ elemanı vardır ve $\mathrm{WF}$ geçişkendir. O hâlde $\{a, 1\}$, $\mathrm{WF}$'de değildir.
2. @lem:absm-wf, madde 2'de; orada $x$'in elemanlarının rankları bir küme oluşturmalıdır. Ayırma, çiftleme, birleşim, kuvvet kümesi, yerine koyma ve seçim için olan adımlar bu maddeyi kullanır. Yerine koyma, $V_\alpha$ aşamalarının bütün ordinaller üzerinde özyinelemeyle tanımlanması için de gerekir.
3. ZF'nin her aksiyomunu $V_\alpha$'da ispatlayan bir $T$ teorisine ihtiyacımız var. Bir $\alpha$ ve bütün aksiyomlar için, temel aksiyomu olmadan ZF, tutarlıysa, böyle bir aşamanın var olduğunu ispatlamaz. Böyle bir ispat, Gödel'in ikinci teoremine aykırı olarak ZF'nin tutarlılığını verirdi.
:::

::: answer chk:absm-ctm
1. Çöküş. Mostowski teoremi genişlemeli bir bağıntı ister ve bu, $N$'deki genişleme aksiyomudur.
2. $\pi(0) = 0$, $\pi(\{0\}) = \{0\} = 1$ ve $\pi(\omega) = \{\pi(0), \pi(1)\} = 2$ olur, çünkü $\omega \cap N = \{0, 1\}$. $N$ bir elemanter alt model değildir. $\omega \in V_\beta$ olan her $V_\beta$'da $2$ kümesi tanımlanabilir, bu yüzden $N$'de olurdu.
3. $M$, doğal sayılardan oluşan her sonlu kümeyi içerir; bu, eleman sayısı üzerinde tümevarımla, $M$'deki çiftleme ve birleşimle görülür. Bir programın listelediği her kümeyi de içerir. “$p$ programı $n$'yi listeler” sonlu bir hesaplamanın var olduğunu söyler. Böyle bir hesaplama bir doğal sayıyla kodlanabilir, bu yüzden önerme $M$'de aynı anlama gelir ve ayırma kümeyi verir.
4. ZFC her sonlu liste için bu listenin bir modeli olduğunu ispatlar. Bu, her liste için bir teoremdir ve sonsuz sayıda ispat vardır. ZFC içindeki kompaktlık ise şu bir cümleyi ister: “ZFC aksiyomlarının her sonlu listesinin bir modeli vardır”. ZFC, sonsuz sayıda ayrı teoremden bu cümleyi bir sonlu ispatta elde etmez. @prop:absm-no-model gereğince, tutarlıysa onu ispatlayamaz.
:::

::: answer chk:absm-elementary-submodels
1. Hayır, $\delta_X \notin X$: $\delta_X = X \cap \omega_1$ sayılabilir bir ordinal olduğundan, $\delta_X \in X$ olsaydı $\delta_X \in \delta_X$ olurdu. $\mathcal{P}(\omega)$ kümesi ancak ve ancak $2^{\aleph_0} \le \aleph_1$ ise $H(\omega_2)$'dedir. O hâlde CH doğruysa $\mathcal{P}(\omega)$, $H(\omega_2)$'de tanımlanabilir ve $X$'tedir. CH yanlışsa $H(\omega_2)$'de bile değildir.
2. $\alpha < \delta_X$ olsun. O zaman $\alpha \in X$. $f(\alpha)$ kümesi $f$ ve $\alpha$'dan tanımlanabilir, bu yüzden $f(\alpha) \in X$. Ayrıca $f(\alpha) < \omega_1$, bu yüzden $f(\alpha) \in X \cap \omega_1 = \delta_X$.
3. $X$'in kendisidir. $X$'in her elemanı sayılabilirdir, bu yüzden @prop:absm-submodels, madde 1 gereğince $X$ geçişkendir ve geçişken bir kümenin çöküşü özdeşliktir.
:::

::: answer chk:absm-computing
1. $9 = 8 + 1 = 2^3 + 2^0$, bu yüzden küme $\{0, 2\}$'dir. Geçişken değildir, çünkü $1 \in 2$ ve $1$ bir eleman değildir.
2. $V_3$'te yanlıştır: $\{1\}$ boş değildir ve tek elemanı olan $1$ boş değildir. $\{0, 1\}$'de doğrudur, çünkü boş olmayan tek küme $1 = \{0\}$'dır.
3. $M$'nin boş olmayan bir elemanı vardır. Bunlar arasından rankı en küçük olan bir $x$ alın. $x$'in her elemanı $M$'dedir ve daha küçük ranklıdır, bu yüzden boştur. O hâlde $x = \{0\} = 1$.
:::

## Alıştırmalar

::: solution exr:absm-union
1. $V_3 = \{0, 1, \{1\}, 2\}$. Elemanlarının birleşimi $0 \cup \{0\} \cup \{1\} \cup \{0, 1\} = \{0, 1\} = 2$ kümesidir. Genel olarak $A \in V_4$ olsun. O zaman $A \subseteq V_3$ ve $A$'nın bir elemanının her elemanı $V_2$'dedir. O hâlde $\bigcup A$, $V_2$'nin bir alt kümesidir ve $V_3 \subseteq V_4$ içindedir. @prop:absm-axiom-tests, madde 4 gereğince aksiyom doğrudur.
2. $A = \{1, \{1\}\}$ olsun. O zaman $\bigcup A = \{0\} \cup \{1\} = \{0, 1\}$. Kümenin bir $u$ elemanı $0$'ı ve $1$'i içermelidir. Ama $0$'ın elemanı yoktur, $1$'in yalnızca $0$ elemanı vardır, $\{1\}$'in yalnızca $1$ elemanı vardır ve $\{1, \{1\}\}$, $0$'ı içermez. O hâlde böyle bir $u$ yoktur.
:::

::: solution exr:absm-code
$\{1\}$ kümesinin kodu 2'dir, bu yüzden $\{0, \{1\}\}$ kümesinin kodu $2^0 + 2^2 = 5$'tir. Öbür yön için $20 = 2^4 + 2^2$. 2 kodu $\{1\}$ kümesine, $4 = 2^2$ kodu $\{\{1\}\}$ kümesine aittir. O hâlde 20, $\{\{1\}, \{\{1\}\}\}$ kümesinin kodudur. İki kümenin hiçbiri geçişken değildir: her ikisinin de $\{1\}$ elemanı vardır ve $1$ onların bir elemanı değildir.
:::

::: solution exr:absm-natural
Bir doğal sayı, $\in$ ile tam sıralanan geçişken bir $x$ kümesidir; öyle ki $x$ ve $x$'in her elemanı boştur ya da bir ardıldır. $Z(y)$ şu formül olsun:
$$ \forall u \in y\ (u \ne u) \ \vee\ \exists u \in y\ \forall v \in y\ (v \in u \vee v = u) . $$
Bir $y$ ordinali için bu formül, $y$'nin boş olduğunu ya da en büyük bir elemanı olduğunu söyler. O hâlde formül şudur:
$$ \forall y \in x\ \forall z \in y\ (z \in x) \ \wedge\ \forall y \in x\ \forall z \in x\ (y \in z \vee y = z \vee z \in y) \ \wedge\ Z(x) \ \wedge\ \forall y \in x\ Z(y) . $$
Bütün niceleyiciler sınırlıdır. $x = \{1\}$ için birinci kısım yanlıştır: $y = 1$ ve $z = 0$ için $z \in y \in x$ ve $z \notin x$ olur. Öbür kısımlar doğrudur.
:::

::: solution exr:absm-pairing-infinity
$V_\omega$ böyle bir kümedir. $a, b \in V_n$ ise $\{a, b\} \in V_{n+1}$ olur, bu yüzden çiftleme doğrudur. Tümevarımsal bir küme sonsuzdur ve $V_\omega$'nın her elemanı sonludur, bu yüzden sonsuzluk yanlıştır.

Böyle bir küme sonlu ve boş olmayan bir küme olamaz. $a$, sonlu geçişken bir $M \neq \emptyset$ kümesinde rankı en büyük olan bir eleman olsun. $a \in c$ olan bir $c \in M$ kümesinin rankı daha büyük olurdu. O hâlde çiftleme $a, a$ için yanlıştır. Boş kümede çiftleme doğrudur, ama onu bir model saymayız.
:::

::: solution exr:absm-onto
“$f$ bir fonksiyondur” @prop:absm-basic-notions gereğince $\Delta_0$'dır. Genel olarak, $f$'deki bir ikilinin bir koordinatı üç sınır gerektirir. Formülün geri kalanı, $f$'deki her ikilinin $a$'dan $b$'ye gittiğini, her $x \in a$'nın bir değeri olduğunu ve her $y \in b$'nin bir değer olduğunu söyler:
$$ \begin{aligned} &\forall p \in f\ \exists x \in a\ \exists y \in b\ (p = (x, y)) \\ &\wedge\ \forall x \in a\ \exists p \in f\ \exists y \in b\ (p = (x, y)) \\ &\wedge\ \forall y \in b\ \exists p \in f\ \exists x \in a\ (p = (x, y)) . \end{aligned} $$
Burada sınırlar $a$ ve $b$'dir, çünkü üç kümenin üçü de verilmiştir.

Örnek için $a = b = 1$ ve $f = \{(0, 0)\}$ olsun; bu $f$, $1$'i $1$ üzerine örten olarak götürür. $M' = \{0, 1, f\}$ olsun. $f$'nin tek elemanı $(0, 0) = \{1\}$ ikilisidir ve bu ikili $M'$'de değildir. O hâlde $M'$'nin içinden bakıldığında $f$ kümesi boştur. $y = 0 \in b$ için $M'$'de hiçbir $p \in f$ yoktur ve son kısım yanlıştır.
:::

::: solution exr:absm-countable
1. “$x$ sayılabilirdir”, $x$'ten $\omega$ içine birebir bir $f$ fonksiyonunun var olduğunu söyler. $f \in M$, $M$'nin anlamında böyle bir fonksiyon olsun. “$x$'ten $\omega$ içine birebir fonksiyon” $M$ için ve $N$ için mutlaktır ve $f \in N$. O hâlde $f$, $x$'in $N$'de sayılabilir olduğunu gösterir.
2. $M$, ZFC'nin sayılabilir geçişken bir modeli olsun ve $x = \omega_1^M$, $M$'de sayılamaz olan en küçük ordinal olsun. Bu, sayılabilir $M$ kümesinin bir alt kümesidir, bu yüzden $\mathbf{V}$'de sayılabilirdir. Tanım gereği $M$'de sayılabilir değildir.
3. Yukarı doğru mutlak bir formülün değillemesi aşağı doğru mutlaktır. O hâlde “$x$ sayılamazdır” $N$'den $M$'ye iner.
:::

::: solution exr:absm-h-omega
@lem:absm-h-kappa, madde 1 gereğince, $\kappa = \omega$ ile, $H(\omega) \subseteq V_\omega$ olur. Öbür kapsama için $x \in V_\omega$ olsun. O zaman en az bir $n$ için $x \in V_n$. $V_n$ kümesi geçişkendir, bu yüzden $\operatorname{TC}(x) \subseteq V_n$. Tümevarımla $V_n$ sonludur, çünkü sonlu bir kümenin kuvvet kümesi sonludur. O hâlde $\operatorname{TC}(x)$ sonludur ve $x \in H(\omega)$.

Sonsuzluk aksiyomu yanlıştır, çünkü $V_\omega$'nın her elemanı sonludur. ZFC'nin öbür bütün aksiyomları orada doğrudur (@thm:zfc-hf-model). Bu, sayılamaz bir $\kappa$ gerektiren @thm:absm-h-kappa ile çelişmez.
:::

::: solution exr:absm-h-omega-one
*Alt sınır.* $\omega$'nın her alt kümesi $H(\omega_1)$'dedir, bu yüzden $|H(\omega_1)| \ge 2^{\aleph_0}$.

*Üst sınır.* $x \in H(\omega_1)$ olsun. $\{x\} \cup \operatorname{TC}(x)$ kümesi sayılabilirdir ve boş değildir, bu yüzden $\omega$'dan onun üzerine örten bir $f$ fonksiyonu vardır. $f$'yi $f(0) = x$ olacak şekilde alabiliriz. Şöyle tanımlayalım:
$$ E = \{(m, n) \in \omega \times \omega : f(m) \in f(n)\} . $$
$E$'nin $x$'i belirlediğini iddia ediyoruz. $\{x\} \cup \operatorname{TC}(x)$ kümesi elemanlarının elemanlarını içerir ve $f$ örtendir. O hâlde her $n$ için $f(n) = \{f(m) : m \mathrel{E} n\}$. $f'$ ve $x'$ aynı $E$ bağıntısına götürsün. $f \ne f'$ ise $f(n) \ne f'(n)$ olan ve $\operatorname{rank}(f(n))$ değeri olabildiğince küçük olan bir $n$ alın. $m \mathrel{E} n$ için $f(m)$'nin rankı daha küçüktür, bu yüzden $f(m) = f'(m)$. O zaman şu elde edilir:
$$ f(n) = \{f(m) : m \mathrel{E} n\} = \{f'(m) : m \mathrel{E} n\} = f'(n) , $$
bu ise bir çelişkidir. O hâlde $f = f'$ ve $x = f(0) = f'(0) = x'$.

Seçim aksiyomuyla her $x$ için bir $f$ seçeriz. Bu, $H(\omega_1)$'den $\mathcal{P}(\omega \times \omega)$ içine birebir bir fonksiyon verir ve bu kümenin $2^{\aleph_0}$ elemanı vardır.
:::

::: solution exr:absm-v-omega-one
$A$, $\omega$'yı iyi sıralayan bütün $W \subseteq \omega \times \omega$ bağıntılarının kümesi olsun. Rankı $\omega + \omega$'dan küçüktür, bu yüzden $A \in V_{\omega_1}$. $\psi(W, \alpha)$ şu formül olsun: “$\alpha$ bir ordinaldir ve $(\omega, W)$'den $(\alpha, \in)$ üzerine bir $f$ izomorfizması vardır”.

$W \in A$ için $\alpha$ sıra tipi sayılabilir bir ordinaldir, bu yüzden $\alpha \in V_{\omega_1}$. $f$ izomorfizması $\omega \times \alpha$'nın bir alt kümesidir, bu yüzden rankı sayılabilirdir ve $f \in V_{\omega_1}$. $\psi$'nin “vardır” ile varlığı söylenen $f$ hakkındaki kısmı bir $\Delta_0$ formülü olarak yazılabilir. O hâlde $\psi$, bu $W$'ler ve bütün $\alpha < \omega_1$ için $V_{\omega_1}$'de ve $\mathbf{V}$'de aynı anlama gelir. Her $W \in A$ için böyle tek bir $\alpha$ vardır.

Yerine koymanın $V_{\omega_1}$'de doğru olduğunu varsayalım. O zaman bir $B \in V_{\omega_1}$ bütün bu sıra tiplerini içerir. Her sonsuz $\alpha < \omega_1$ için $\omega$'dan $\alpha$ üzerine birebir örten bir fonksiyon, tipi $\alpha$ olan bir $W \in A$ bağıntısı verir. O hâlde $B$ bütün sonsuz sayılabilir ordinalleri içerir ve $\operatorname{rank}(B) \ge \omega_1$. Bu, $V_{\omega_1}$'in bir elemanı için yanlıştır.
:::

::: solution exr:absm-intersection
1. $M \cap N$ kümesi geçişkendir, çünkü $M$ ve $N$ geçişkendir. $a, b \in M \cap N$ olsun. O zaman $\{a, b\}$ hem $M$'de hem $N$'dedir, bu yüzden $M \cap N$'dedir. @prop:absm-axiom-tests, madde 3 gereğince çiftleme doğrudur.
2. $\omega$'da $c = \max(a, b) + 1$ alın. $N$ için, önce her $N_n$ geçişkendir: bu $N_0$ için doğrudur ve yeni $N_n$ elemanının elemanları $N_n$'dedir. O hâlde $N$ geçişkendir. $a, b \in N$ ise her ikisi de bir $N_n$'dedir ve $N_n \in N$. O hâlde çiftleme $N$'de doğrudur.

   $N$'nin bir $N_n$ elemanı, bir ordinal olmayan $\{1\}$'i içerir. O hâlde $N_n$ bir ordinal değildir ve $N_n \notin \omega$. Ayrıca $\{1\} \notin \omega$. O hâlde $\omega \cap N = \{0, 1\} = 2$. $2$'nin hiçbir elemanı $1$'i içermez, bu yüzden çiftleme $1, 1$ için yanlıştır. Bu çift için tanık $\omega$'da $2$, $N$'de $N_0$'dır ve iki modelin ortak bir tanığı yoktur.
:::

::: solution exr:absm-cofinality
1. $\mu = \operatorname{cf}^M(\lambda)$ olsun. $\mu$'den $\lambda$ içine, görüntü kümesi $\lambda$'da sınırsız olan bir $f \in M$ fonksiyonu vardır. Bu, $f$, $\mu$, $\lambda$ hakkında bir $\Delta_0$ önermesidir: her $\beta \in \lambda$ için $f$'nin bir değeri $\beta$'dan küçük değildir. O hâlde $N$'de doğrudur ve $f \in N$. $N$'deki kofinalite, $N$'de böyle bir fonksiyonu olan en küçük ordinaldir, bu yüzden $\operatorname{cf}^N(\lambda) \le \mu$.

   $\lambda$, $N$'de düzenli bir kardinalse $\lambda = \operatorname{cf}^N(\lambda) \le \operatorname{cf}^M(\lambda) \le \lambda$ olur. O hâlde $\operatorname{cf}^M(\lambda) = \lambda$ ve $\lambda$, $M$'de düzenli bir kardinaldir.
2. $M$, ZFC'nin sayılabilir geçişken bir modeli, $N = \mathbf{V}$ ve $\lambda = \omega_1^M$ olsun. $M$'de bu bir ardıl kardinaldir, bu yüzden $\operatorname{cf}^M(\lambda) = \lambda$. $\mathbf{V}$'de sayılabilir bir limit ordinaldir, bu yüzden kofinalitesi $\omega$'dır.
:::

::: solution exr:absm-height
1. $\beta \in M$ bir ordinal ve $\gamma < \beta$ ise $\gamma \in M$ olur, çünkü $M$ geçişkendir. O hâlde $M$'deki ordinaller tam olarak $\alpha$'nın altındaki ordinallerdir ve $M \cap \mathbf{Ord} = \alpha$. Bir $\beta$ ordinalinin rankı $\beta$'dır, bu yüzden ancak ve ancak $\beta < \omega + \omega$ ise $\beta \in V_{\omega + \omega}$ olur ve burada $\alpha = \omega + \omega$. $H(\omega_1)$ için @lem:absm-h-kappa, madde 2 gereğince $\alpha = \omega_1$ buluruz.
2. @prop:absm-recursive-notions gereğince üç fonksiyon $M$ için mutlaktır. O hâlde $M$'nin ordinallerindeki değerleri $M$'nin elemanlarıdır ve $\alpha$'nın altındaki ordinallerdir. $\omega \in M$ olduğundan $\omega^\omega \in M$ de olur, bu yüzden $\alpha > \omega^\omega$. $\alpha$ ordinali şunların her birinden de büyüktür: $\omega^{\omega^\omega}, \omega^{\omega^{\omega^\omega}}, \dots$
:::

::: solution exr:absm-compute
Böyle 111 küme vardır. Eleman sayısına göre şöyledirler:

| eleman | 1 | 2 | 3 | 4 | 5 | 6 |
|---|---|---|---|---|---|---|
| küme | 1 | 1 | 2 | 9 | 24 | 74 |

Genişleme ve temel aksiyomları 111 kümenin hepsinde doğrudur. Ayırma 15 kümede, birleşim 107 kümede, seçim 6 kümede, yerine koyma ise yalnızca $\{0\}$'da doğrudur. Burada seçim, seçim fonksiyonlu biçimdir. Ayrık aileler için olan biçim, kümelerin 107'sinde doğrudur. Çiftleme, kuvvet kümesi ve sonsuzluk hiçbirinde doğru değildir. Bu, @prop:absm-finite-models ile uyuşur.

En çok aksiyomu $\{0\}$ kümesi sağlar: dokuz aksiyomun altısını. Sonra beş aksiyomla $\{0, 1\}$ kümesi gelir: onda yerine koyma eksiktir. `examples/F9/models` paketindeki `TestSmall` fonksiyonu bu sayıları kontrol eder.
:::

::: solution exr:absm-lean
```lean
import Mathlib.SetTheory.ZFC.Rank

open Order

example (x y : ZFSet) :
    (ZFSet.pair x y).rank = succ (succ (max x.rank y.rank)) := by
  rw [ZFSet.pair, ZFSet.rank_pair, ZFSet.rank_singleton, ZFSet.rank_pair,
    ← succ_max, ← succ_max, max_eq_right (succ_le_succ (le_max_left _ _))]
```

İlk `rw` adımı ikiliyi açar. Sonraki üç adım, $\operatorname{rank}(x) + 2$ ile $\max(\operatorname{rank}(x) + 1, \operatorname{rank}(y) + 1) + 1$ ordinallerinin maksimumunu verir. `succ_max` lemması ardılları maksimumun dışına çıkarır ve son adım küçük olan terimi kaldırır.
:::

::: solution exr:absm-wrong-numbers
1. $E$ iyi temelli olsun. Genişleme aksiyomu $\Lambda$'da olduğundan, Mostowski teoremi $(M, E)$'den $N$ geçişken olmak üzere $(N, \in)$ üzerine bir $\pi$ izomorfizması verir. $(N, \in)$'de $\pi(\omega^M)$ elemanı “$x$ bir limit ordinaldir ve $x$'in hiçbir elemanı bir limit ordinal değildir” formülünü sağlar. Bu formül $\Delta_0$'dır, bu yüzden $\mathbf{V}$'de doğrudur ve $\pi(\omega^M) = \omega$. O hâlde $\pi$, $n \mathrel{E} \omega^M$ olan $n$'lerin kümesinden $\omega$ üzerine bir izomorfizmadır.
2. Dile yeni bir $c$ sabiti ekleriz. $T$, $\Lambda$ ile $c \in \omega$ cümlesinden ve $c \ne n$ cümlelerinden ($n = 0, 1, 2, \dots$ için) oluşsun; burada $n$ sayısının tanımını açıkça yazarız. @thm:absm-ctm gereğince $\Lambda$'nın geçişken bir $M_0$ modeli vardır. $T$'nin sonlu bir parçasında $c \ne n$ cümlelerinden yalnızca sonlu sayıda vardır. $c$'ye değer olarak büyük bir doğal sayı verirsek $M_0$'dan bu parçanın bir modelini elde ederiz. Kompaktlık teoremi (@thm:lsk-compactness) gereğince $T$'nin bir $(M, E)$ modeli vardır.

   $n^M$, $(M, E)$'nin $n$ için aldığı eleman olsun. $M$'nin yanlış doğal sayılara sahip olmadığını varsayalım ve $h$, $M$'nin sayılarından $\omega$ üzerine bir izomorfizma olsun. $\Lambda$, $n$'nin elemanlarının $0, \dots, n-1$ olduğunu ispatlar. $n$ üzerinde tümevarımla bu, $h(n^M) = n$ verir. O hâlde $n^M$ elemanları $\omega$'daki bütün değerleri alır. Ama $c^M \mathrel{E} \omega^M$ ve $c^M$ her $n^M$'den farklıdır, bu yüzden $h(c^M)$ için yer yoktur. Bu bir çelişkidir. O hâlde $M$ yanlış doğal sayılara sahiptir ve madde 1 gereğince $E$ bağıntısı iyi temelli değildir.
:::

::: solution exr:absm-inaccessible-ctm
$\kappa$ erişilemez olsun. @thm:cum-inaccessible-model gereğince $(V_\kappa, \in)$, ZFC'nin bir modelidir. @thm:lsk-downward gereğince $(N, \in) \preccurlyeq (V_\kappa, \in)$ olan sayılabilir bir $N$ vardır. ZFC'nin bütün aksiyomları $N$'de doğrudur. $\in$ bağıntısı $N$ üzerinde iyi temellidir ve orada genişlemelidir. $N$'nin çöküşü, $(N, \in)$'ye izomorf olan sayılabilir geçişken bir $M$ kümesidir. O hâlde ZFC'nin bütün aksiyomları $M$'de doğrudur.

İkinci adım bütün formüller için aynı anda bir $N$ kümesi alır. Bu yüzden “ZFC'nin bütün aksiyomları $V_\kappa$'da doğrudur” bir tek cümle olmalıdır ve $V_\kappa$ kümesinde sağlanma hakkında olmalıdır. Her aksiyom için bir teorem içeren bir şema burada yetmez: her sonlu liste için bir model verir, ama bütün aksiyomlar için bir $N$ vermez. Aynı ispat, $V_\alpha$'nın ZFC'nin bir modeli olduğu herhangi bir $\alpha$ ile başlayınca da geçerlidir.
:::

::: solution exr:absm-least-model
$\alpha$ ordinali bir limittir. $V_{\gamma + 1}$'de çiftleme yanlıştır, çünkü $V_{\gamma + 1}$'in hiçbir elemanı $V_\gamma$'yı içermez. $\operatorname{cf}(\alpha) > \omega$ olduğunu varsayalım.

*Bir adım.* $\beta < \alpha$ ve $\varphi(y, x_1, \dots, x_n)$ bir formül olsun. Şu özelliği olan bir $\gamma < \alpha$ bulunduğunu gösteririz: bütün $\bar{a} \in V_\beta$ için, $V_\alpha \models \exists y\, \varphi[\bar{a}]$ ise en az bir $b \in V_\gamma$ için $V_\alpha \models \varphi[b, \bar{a}]$ olur. $V_\beta$'dan alınan bütün $n$-lilerin $A$ kümesi $V_\alpha$'dadır. $\bar{a} \in A$'yı bir $b$ tanığının en küçük rankına, tanık yoksa $0$'a gönderen fonksiyon $V_\alpha$'da tanımlanabilir. $V_\alpha$'daki yerine koyma gereğince görüntü kümesi, $V_\alpha$'nın bir elemanının alt kümesidir. O hâlde görüntü kümesi $\alpha$'nın altındaki bir ordinalle sınırlıdır ve bu, $\gamma$'yı verir. $g_\varphi(\beta)$ böyle $\gamma$'ların en küçüğü olsun.

*Sonsuz sayıda adım.* $\beta_0 = \omega$ olsun ve $\beta_{n+1}$, $\beta_n + 1$ ile bütün $g_\varphi(\beta_n)$'lerin en küçük üst sınırı olsun. Sayılabilir sayıda formül vardır ve $\operatorname{cf}(\alpha) > \omega$. O hâlde $\beta_{n+1} < \alpha$ ve ayrıca $\beta = \sup_n \beta_n < \alpha$.

*Çelişki.* Tarski ve Vaught'un testini kullanırız. $\bar{a} \in V_\beta$ ve $V_\alpha \models \exists y\, \varphi[\bar{a}]$ olsun. Sonlu sayıdaki parametre bir $V_{\beta_n}$'dedir, bu yüzden $V_{\beta_{n+1}} \subseteq V_\beta$ içinde bir tanık vardır. O hâlde $V_\beta \preccurlyeq V_\alpha$ ve $V_\beta$, ZFC'nin bir modelidir. Ama $\beta < \alpha$ olması $\alpha$'nın seçimine aykırıdır. O hâlde $\operatorname{cf}(\alpha) \le \omega$ ve $\alpha$ bir limit olduğundan $\operatorname{cf}(\alpha) = \omega$.
:::

::: solution exr:absm-quine-atom
$F(0) = 1$, $F(1) = 0$ ve her $x$ için $F(F(x)) = x$ olur. $x \mathrel{E} y$ ise $x$'e $y$'nin bir *$E$-elemanı* diyelim. O hâlde $F(y)$, $y$'nin $E$-elemanlarının kümesidir.

1. $x \mathrel{E} 0$, $x \in F(0) = 1 = \{0\}$ demektir, bu yüzden $x = 0$. $1$ kümesinin $E$-elemanı yoktur, çünkü $F(1) = 0$. O hâlde $1$ yeni dünyanın boş kümesidir ve $0$ orada tek elemanı kendisi olan bir kümedir.
2. Bir $s$ kümesi için $y = F(s)$ alın. O zaman $x \mathrel{E} y$, $x \in F(F(s)) = s$ demektir. $y'$, $y$ ile aynı $E$-elemanlara sahipse $F(y') = F(y)$ olur, bu yüzden $y' = F(F(y')) = F(F(y)) = y$. Bu, $E$ için genişleme aksiyomudur. O hâlde her $s$ kümesinin yeni dünyada bir $F(s)$ adı vardır.
3. Her durumda ZF'de bir $s$ kümesi oluşturur ve onun $F(s)$ adını alırız.
   - *Çiftleme:* $s = \{a, b\}$.
   - *Birleşim:* $s = \bigcup \{F(y) : y \in F(A)\}$. O zaman ancak ve ancak en az bir $y \mathrel{E} A$ için $z \mathrel{E} y$ ise $z \in s$ olur.
   - *Kuvvet kümesi:* $x$'in her $E$-elemanı ancak ve ancak $F(x) \subseteq F(A)$ ise $A$'nın bir $E$-elemanıdır. O hâlde $s = \{F(t) : t \subseteq F(A)\}$; bu, kuvvet kümesi ve yerine koyma gereğince bir kümedir.
   - *Ayırma:* $s = \{x \in F(A) : \varphi^E(x, \bar{p})\}$.
   - *Yerine koyma:* $\psi^E$ her $x \in F(A)$ için tek bir $y$ versin. $\psi^E$ formülü için yerine koyma gereğince bu $y$'lerin $s$ kümesi vardır.
4. *Sonsuzluk.* $x_0 = 1$, yani yeni dünyanın boş kümesi, ve $x_{n+1} = F(F(x_n) \cup \{x_n\})$ olsun. $x_{n+1}$'in $E$-elemanları, $x_n$'nin $E$-elemanları ve $x_n$'nin kendisidir, bu yüzden $x_{n+1}$ yeni dünyada $x_n$'nin ardılıdır. $s = \{x_n : n \in \omega\}$ kümesinin adı orada tümevarımsal bir kümedir.

   *Seçim.* $A$'nın $y$ $E$-elemanları yeni dünyada boş olmayan ve ayrık kümeler olsun. O zaman $y \in F(A)$ olan $F(y)$ kümeleri boş değildir ve ayrıktır. Seçim gereğince bunların her biriyle tek bir ortak elemanı olan bir $s$ kümesi vardır ve $F(s)$ yeni dünyada aynısını yapar.
5. $S$, temel aksiyomu olmadan ZF'ye $\exists x\, (x = \{x\})$ cümlesi eklenerek elde edilen teori olsun. Madde 1 bu cümleyi $E$ için, $x = 0$ ile ispatlar ve madde 2, 3 ve 4 öbür aksiyomları $E$ için ispatlar. $S$'nin tutarsız olduğunu varsayalım. $S$'nin $\sigma_1, \dots, \sigma_k$ aksiyomlarından bir çelişkinin türetiminde her $x \in y$ atomik formülünün yerine $x \in F(y)$ formülünü koyarız. Mantık kuralları atomik formüllerin içine bakmaz, bu yüzden bu, gerekirse bağlı değişkenler değiştirildikten sonra, $\sigma_1^E, \dots, \sigma_k^E$ cümlelerinden bir türetimdir. ZF her $\sigma_i^E$'yi ispatlar, bu yüzden ZF tutarsızdır.

Bu, daha küçük bir sınıf yerine $\in$ için yeni bir anlamla @thm:absm-relative-consistency içindeki akıl yürütmedir. Temel aksiyomu $E$ için yanlıştır: $0$ kümesinin tek $E$-elemanı $0$'dır ve bu ikisinin ortak $E$-elemanı $0$'dır.
:::
