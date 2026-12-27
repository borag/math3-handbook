---
title: Çözümler
source: content/F9-forcing/03-choice-gch-in-l/solutions.md
source_hash: "b5a80c08"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:gchl-opening
1. Hayır. Böyle bir $L_\alpha$ sayılabilirdir ve $\mathbf{V} = \mathbf{L}$ altında bütün gerçek sayılar $\mathbf{L}$ içindedir, dolayısıyla bunlar sayılamaz çokluktadır.
2. En çok $\aleph_1$, çünkü $|L_{\omega_1}| = \aleph_1$. @sec:gchl-gch gereğince, $\mathbf{V} = \mathbf{L}$ ise tam $\aleph_1$ tane gerçek sayı içerir.
3. Parametreler de sayılmalıdır. Bunlar sayılabilir $L_\omega$ kümesinin elemanlarıdır, dolayısıyla onların yalnızca sayılabilir çoklukta sonlu dizisi vardır. Toplamda, bir formül ile bir diziden oluşan sayılabilir çoklukta ikili vardır.
:::

::: answer chk:gchl-order
1. İlk eleman $0$'dır, $L_1$'in yalnız bu elemanı vardır. İkincisi $1 = \{0\}$'dır, $L_2$'nin yalnız bu yeni elemanı vardır. Üçüncüsü, @exr:gchl-order-v3 alıştırmasının gösterdiği gibi, $\{1\}$'dir.
2. Durum 4'te ve $a_x$'in seçiminde. Parametreler $L_\alpha$'nın elemanlarıdır ve onların dizileri $<_\alpha$ ile karşılaştırılır.
3. Bir alt kümedir, çünkü bütün $z <_{\mathbf{L}} x$ elemanları $L_{\alpha + 1}$ içindedir. Her zaman bir eleman değildir. $x$, aşamasının ilk yeni kümesi değilse $\{z : z <_{\mathbf{L}} x\}$ kümesi, $L_\alpha$ içinde olmayan bir küme içerir. $L_{\alpha + 1}$'in bir elemanı ise $L_\alpha$'nın bir alt kümesidir.
4. Hayır. Bir kodun numarası, parçalarının numaralarıyla birlikte karmaşık bir biçimde büyür. İspatlar için yalnızca kodların sıralamasının bir iyi sıralama ve mutlak olmasına ihtiyacımız vardır.
:::

::: answer chk:gchl-condensation
1. $X$'in $\omega_1 + 5$'ten küçük ordinalleri, $\alpha$'dan küçük olanlar ile $\omega_1, \dots, \omega_1 + 4$ ordinalleridir. Dolayısıyla $\pi(\omega_1 + 5) = \alpha + 5$. $X$'in $\omega_1$ ile $\omega_1 \cdot 2$ arasındaki ordinalleri, $\gamma \in X \cap \omega_1$ olmak üzere $\omega_1 + \gamma$ ordinalleridir. Dolayısıyla $\pi(\omega_1 \cdot 2) = \alpha + \alpha = \alpha \cdot 2$.
2. Hayır, çünkü $\omega_1 \not\subseteq \{\omega_1\}$. Madde 2, $\omega_1$ hakkında hiçbir şey söylemez. Gerçekte $\pi$ onu hareket ettirir.
3. $L_{\omega_1}$'in her elemanı sayılabilirdir, dolayısıyla $X$ içinde ise $X$'in bir alt kümesidir. Böylece $X$ geçişkendir, çöküş özdeşliktir ve sayılabilir bir $\beta$ için $X = L_\beta$ olur.
4. Hayır. Çöküş sayılabilirdir, $V_\beta$ ise her $\beta > \omega$ için sayılamazdır. Çöküş $\omega + 1$'i içerir, dolayısıyla $\beta \le \omega$ olan bir $V_\beta$ da değildir.
:::

::: answer chk:gchl-gch
1. Sonda: bir $\kappa$ kardinali için $|\beta| = \kappa$, $\beta < \kappa^+$ verir. $\omega + \omega$ için kanıtlama, büyüklüğü $\aleph_0$ olan $X$ ile işler ve $\omega_1 = |\omega + \omega|^+$ aşamasını verir.
2. O zaman $\pi(A)$ tanımlı değildir ve $A$ hakkında hiçbir şey öğrenmeyiz. Çöküş yine bir aşamadır ama $A$'nın onun içinde olması gerekmez.
3. $\omega$'dan $\omega$'ya bir fonksiyon $\omega \times \omega$'nın bir alt kümesidir ve bu küme, ikililerin parçalarını eklememizden sonra sayılabilir geçişken bir kümedir. @ex:gchl-powers örneğinden sonraki kanıtlama gereğince bütün bu fonksiyonlar $L_{\omega_1}$ içindedir.
4. Yalnızca $\sigma$'nın $L_\delta$ içinde doğru olduğunu biliyoruz. $\delta$ ordinali yansımadan gelir ve herhangi bir büyüklükte olabilir. $A \in L_\delta$ olan bir aşamaya ihtiyacımız vardır ve ispattan önce bunun için hiçbir sınırımız yoktur.
:::

::: answer chk:gchl-consistency
1. O zaman @thm:gchl-consistency gereğince ZF tutarsızdır. Teoremin ispatı, çelişkiyi ZF içindeki bir çelişkiye dönüştürür bile.
2. Modellerle değil, ispatlarla çalışır. ZF'nin, her aksiyomun $\mathbf{L}$ sınıfına görelileştirmesini ispatladığını kullanır.
3. Hayır. $\mathbf{L}$'nin bir kardinali $\mathbf{V}$ içinde sayılabilir olabilir. $\kappa$'yı zorlamayla çökertirsek, $\mathbf{L}$ içinde erişilemez kalır, çünkü $\mathbf{L}$ değişmez.
4. “Limit” kısmı. $\omega$ kardinali $\omega_1$'den küçüktür ve aralarında hiçbir kardinal yoktur. $\mathbf{L}$ içinde, $\mathbf{V}$'nin $\omega_1$ kardinali bir limit kardinal olabilir ama olması gerekmez.
:::

::: answer chk:gchl-diamond
1. Evet. Durağan bir kümeden sonlu sayıda noktayı çıkarırsak küme durağan kalır, çünkü daha büyük bütün ordinallerin oluşturduğu club ile kesişir. Ardıl ordinaller de değiştirilebilir: limit ordinaller bir club oluşturur, dolayısıyla $A$'nın yakalandığı limit yerler yine durağan bir küme oluşturur.
2. Sayılabilir model, ilk $(A, C)$ *ikilisinden* söz eder. $A_\alpha$ tahmini $A$'nın görüntüsü olmalıdır ve $A$ bir club ile birlikte seçilmiştir. $C_\alpha$ kümeleri tahmin değildir ve sonunda onları unuturuz.
3. Evet. @prop:gchl-diamond-ch ispatı, her gerçek sayı için yalnızca bir $\alpha \ge \omega$ yerini kullanır.
4. Dizinin tanımında ilk ikili yalnızca limit ordinallerde alınır. $\alpha$ içinde bir club da yalnızca limit ordinaller için tanımlanır. $X \cap \omega_1$ ordinali her zaman bir limittir.
:::

::: answer chk:gchl-suslin
1. Yükseklik $\omega$'dır, çünkü uzunluklar doğal sayılardır. $1, 01, 001, 0001, \dots$ dizileri sonsuz bir antizincir oluşturur. $000\dots$ dizisinin başlangıç dilimleri kofinal bir dal oluşturur.
2. Düzey, sayılamaz bir antizincir olurdu.
3. $\alpha$'daki tahmin yalnızca $A \cap \alpha$, $\alpha$'nın altında maksimal bir antizincir ve $T \restriction \alpha = \alpha$ ise işe yarar. Bu, $C$ club'ındaki $\alpha$'lar için doğrudur. Yerlerin durağan bir kümesi $C$ ile kesişir, bir tek yerin ise $C$ içinde olması gerekmez.
4. $I_\alpha$, $I_\gamma$'nın bir uç noktasını içerseydi, iki aralık, biri öbürünün içinde olmadan örtüşebilirdi. O zaman kapsamaya göre sıralama bir ağaç olmazdı. Uç noktalardan kaçınıldığı için sonraki aralık ya öncekinin içindedir ya da ondan ayrıktır.
:::

::: answer chk:gchl-relative
1. $X \cap \omega_1 = \alpha$ kümesi bir ordinaldir, dolayısıyla $\pi(A) = A \cap \alpha$ yalnızca $A$'ya ve $\alpha$'ya bağlıdır. $A \subseteq \omega_2$ için $\pi(A)$ görüntüsü $X \cap \omega_2$'nin tamamına bağlıdır ve bu küme için çok fazla olanak vardır.
2. $\alpha \ge \omega$ için $a \cap \alpha = a$ olur. Dolayısıyla $\mathbf{L}[a]$'nın gerçek sayıları, $\gamma = \omega_1^{\mathbf{L}[a]}$ için $\bigcup_\beta L_\beta[a] = L_\gamma[a]$ içindedir.
3. Hayır. O, $\mathbf{L}[a]$'nın ilk sayılamaz ordinalidir. $\omega_1$'den küçükse $\mathbf{V}$ içinde sayılabilirdir ve bir kardinal değildir.
4. $\mathbf{L}[b] \subseteq \mathbf{L}[a]$, dolayısıyla $\mathbf{L}[b]$ içinde sayılabilir olan her ordinal $\mathbf{L}[a]$ içinde sayılabilirdir. Böylece $\omega_1^{\mathbf{L}[b]} \le \omega_1^{\mathbf{L}[a]}$.
:::

::: answer chk:gchl-computing
1. $L_5$'in bir elemanlı ilk yeni kümesi. $L_4 \setminus L_3$'ün elemanları 4 koduyla başlar, dolayısıyla bu, tek bir elemanı olan ve bu elemanının kodu 4 olan kümedir. Kodu $2^4 = 16$'dır.
2. $\{1\}$'i, yani bir elemanlı bir kümeyi tanımlar. $E_1$ formülü onu $1$ parametresiyle zaten tanımlar, dolayısıyla dizi yeni bir şey vermez.
3. Her $k$ için $k - 1 \in A_k$. Dolayısıyla $A = \emptyset$.
4. Her $n \ge 1$ için. $k = 1$ yerinde yalnızca iki alt küme vardır: $\emptyset$ ve $\{0\}$. Her ikisini de tahmin edersek her küme orada yakalanır.
:::

## Alıştırmalar

::: solution exr:gchl-order-v3
$L_1 = \{0\}$ ve $L_2 = \{0, 1\}$, dolayısıyla $0$ birinci, $1$ ikinci gelir. $\{1\}$ ve $2$ kümeleri $L_3$'te yenidir, dolayısıyla $L_2$ üzerindeki ilk kodlara ihtiyacımız vardır.

$0$, $1$, $2$'nin numaraları $0$, $1$, $3$'tür. $(1, 1) = \{\{1\}\}$ olur. $\{1\}$'in numarası $2^1 = 2$'dir, dolayısıyla $\#(1, 1) = 2^2 = 4$. O zaman $(1, 1, 0) = \{\{(1,1)\}, \{(1,1), 0\}\}$ kümesinin numarası $2^{16} + 2^{17}$'dir, çünkü $\#\{(1,1)\} = 2^4 = 16$ ve $\#\{(1,1), 0\} = 16 + 1 = 17$. Aynı şekilde $\#(1, 1, 1) = 2^{16} + 2^{18}$.

*Daha küçük kodlar.* Bir kod, $u \ne v$ için numarası $2^{2^{\#u}} + 2^{2^{\#u} + 2^{\#v}}$ olan bir $(u, v)$ ikilisidir. $(0, 0, j)$ kodları için $u = (0, 0) = \{\{0\}\}$ ve $\#u = 2$ olur. $k \le 1$ olan öbür $(k, i)$ ikililerinin numaraları $\#(0, 1) = 10$, $\#(1, 0) = 12$, $\#(1, 1) = 4$ ve $i \ge 2$ için daha büyük sayılardır. $(2, \varphi)$, $(3, \varphi, \psi)$ ve $(4, i, \varphi)$ kodları $\varphi$'yi bir sıralı dizi içinde içerir. Her kod için $\#\varphi \ge 48$ olduğundan, numaraları en az $2^{2^{48}}$'dir. Dolayısıyla numarası $\#(1, 1, 0)$'dan küçük olan kodlar, $(0, 0, j)$ kodlarının bazılarıdır. Bunlar $x_0 \in x_j$ der. $j = 0$ için $\emptyset$'yi tanımlarlar. $j \ge 1$ için $L_2$'nin, $x_j$'nin değerinin kendisi olan bir alt kümesini tanımlarlar. Bu kümelerin hiçbiri yeni değildir.

*İki küme.* $(1, 1, 0)$ kodu $x_1 = x_0$ der. $a_1 = 1$ ile $\{1\}$'i tanımlar. Yalnızca bir elemanlı kümeleri tanımlar, dolayısıyla $2$'yi tanımlamaz. $\{1\}$'in kodu $(1, 1, 0)$'dır ve $2$'nin ilk kodu daha büyüktür. (Bu kod, $x_1 = x_1$ diyen $(1, 1, 1)$'dir.) Dolayısıyla sıralama $0, 1, \{1\}, 2$'dir.
:::

::: solution exr:gchl-contains-omega-one
$y \in X$ boş olmayan bir küme olsun. $L_{\omega_2} = H(\omega_2)$ içinde $\omega_1$'den $y$ üzerine örten bir fonksiyon vardır, çünkü $|y| \le \aleph_1$. Dolayısıyla böyle bir $f$ fonksiyonu $X$ içindedir, çünkü $\omega_1$ tanımlanabilir. Her $\gamma < \omega_1$ için $\gamma \in X$, dolayısıyla $f(\gamma) \in X$ olur. Böylece $y \subseteq X$ olur ve $X$ geçişkendir.

Geçişken bir kümenin çöküşü özdeşliktir. @thm:gchl-condensation gereğince $X = L_\beta$. Burada $\beta$, $\omega_1 < \beta < \omega_2$ olan bir limit ordinaldir, çünkü $|X| = \aleph_1$. Çöküş ne $\omega_1$'i ne de $\omega_1$'in bir $A \in X$ alt kümesini hareket ettirir.
:::

::: solution exr:gchl-subsets-omega-one
$\mathbf{L}$ içinde GCH geçerlidir (@thm:gchl-gch). Dolayısıyla $2^{\aleph_1} = \aleph_2$ olur ve $\mathbf{L}$ içinde $\omega_2$'den $\omega_1$'in alt kümelerinin kümesi üzerine birebir örten bir fonksiyon vardır. Fonksiyonların sayısı $\aleph_1^{\aleph_1} = 2^{\aleph_1} = \aleph_2$'dir: her fonksiyon $\omega_1 \times \omega_1$'in bir alt kümesidir ve $\omega_1$'in her alt kümesinin bir karakteristik fonksiyonu vardır.
:::

::: solution exr:gchl-konig
Sonsuz çoklukta düzeyde üstünde düğümler bulunan bir düğüme *iyi* diyelim. $T_0$ sonludur ve her düğüm $T_0$'ın bir düğümüne eşittir ya da onun üstündedir. Dolayısıyla bir $x_0 \in T_0$ düğümü iyidir. $x_n \in T_n$ iyi ise $n + 1$ düzeyinde sonlu sayıda ardılı vardır ve $x_n$'nin üstündeki her düğüm bunlardan birine eşittir ya da birinin üstündedir. Dolayısıyla bunlardan biri iyidir. $x_{n + 1}$ bu düğüm olsun. $\{x_0, x_1, \dots\}$ kümesi her düzeyle kesişen bir zincirdir.

$\omega_1$ yüksekliği için $x_n$'den $x_{n+1}$'e adım yine işler: sayılabilir çokluktaki düğümden birinin üstünde sayılamaz çoklukta düğüm vardır. Ama $\omega$ düzeyinde bir $x_0 <_T x_1 <_T \dots$ zincirimiz vardır ve bunların hepsinin üstünde bir düğüm bulunması gerekmez. İspat limit adımlarında başarısız olur.
:::

::: solution exr:gchl-l-omega-one
$\omega_1$ düzenli ve sayılamazdır, dolayısıyla ZF'nin kuvvet kümesi aksiyomu dışındaki bütün aksiyomları ve $\mathbf{V} = \mathbf{L}$, $L_{\omega_1}$ içinde doğrudur (@prop:cstr-l-kappa). Seçim: boş olmayan kümelerden oluşan bir $F \in L_{\omega_1}$ kümesi için, $<_{\mathbf{L}}$ sıralamasına göre ilk elemanı alan fonksiyon $L_{\omega_1}$ içinde tanımlanabilir, çünkü $\vartheta$ sıralamayı orada tanımlar. $L_{\omega_1}$ içinde yerine koyma gereğince bu fonksiyon $L_{\omega_1}$'in bir elemanıdır.

Kuvvet kümesi aksiyomu yanlıştır. @lem:gchl-subsets gereğince $\omega$'nın bütün alt kümeleri $L_{\omega_1}$ içindedir. Bunların hepsini eleman olarak içeren bir $p \in L_{\omega_1}$ kümesi sayılamaz olurdu. Ama $p$, sayılabilir bir aşamanın bir alt kümesidir.

Her $x \in L_{\omega_1}$ sayılabilirdir. $\omega$'dan $x \ne \emptyset$ üzerine örten bir fonksiyon $H(\omega_1) = L_{\omega_1}$ içindedir. Dolayısıyla “her küme sayılabilirdir” önermesi $L_{\omega_1}$ içinde doğrudur.
:::

::: solution exr:gchl-reals-order-type
$x$ bir gerçek sayı olsun. Sayılabilir bir $\alpha$ için $L_\alpha$ içindedir (@lem:gchl-subsets). Bütün $z <_{\mathbf{L}} x$ elemanları $L_\alpha$ içindedir, dolayısıyla sayılabilir çokluktadırlar. Böylece $(\mathcal{P}(\omega), <_{\mathbf{L}})$ sıralamasının her öz başlangıç dilimi sayılabilirdir ve tipi en çok $\omega_1$'dir. $\mathcal{P}(\omega)$ sayılamaz olduğundan tip $\omega_1$'dir. Aynı kanıtlama $L_{\omega_1}$ için de $\omega_1$ tipini verir. $\mathcal{P}(\omega_1) \subseteq L_{\omega_2}$ için her öz başlangıç diliminin en çok $\aleph_1$ elemanı vardır, bütün kümenin ise $\aleph_2$ elemanı vardır. Dolayısıyla tip $\omega_2$'dir.
:::

::: solution exr:gchl-diamond-functions
$h$, $\omega_1 \times \omega_1$'den $\omega_1$ üzerine birebir örten bir fonksiyon ve $(A_\alpha)$ bir elmas dizisi olsun. $E$, $h[\alpha \times \alpha] = \alpha$ olan $\alpha < \omega_1$ limit ordinallerinin kümesi olsun. Bu bir club'dır: kapalıdır ve her $\gamma_0$'ın üstünde, $h[\gamma_n \times \gamma_n] \subseteq \gamma_{n+1}$ ve $h^{-1}[\gamma_n] \subseteq \gamma_{n+1} \times \gamma_{n+1}$ olan bir $\gamma_0 < \gamma_1 < \dots$ dizisinin supremumu olarak bir eleman buluruz.

$h^{-1}[A_\alpha]$, $\alpha$'dan $\alpha$'ya bir fonksiyon ise $f_\alpha$ bu fonksiyon olsun. Değilse $f_\alpha$, sabit $0$ fonksiyonu olsun ($\alpha = 0$ için boş fonksiyon).

$f : \omega_1 \to \omega_1$ olsun ve $f$ bir ikililer kümesi olmak üzere $A = h[f]$ olsun. $f[\alpha] \subseteq \alpha$ olan bütün $\alpha \in E$ ordinallerinin $E'$ kümesi, aynı yöntemle, bir club'dır. $\alpha \in E'$ için $f \cap (\alpha \times \alpha) = f \restriction \alpha$ ve $A \cap \alpha = h[f \restriction \alpha]$ olur. $A \cap \alpha = A_\alpha$ olan $\alpha \in E'$ ordinallerinin kümesi, durağan bir kümenin bir club ile kesişimi olarak durağandır. Bu $\alpha$'lar için $h^{-1}[A_\alpha] = f \restriction \alpha$, dolayısıyla $f_\alpha = f \restriction \alpha$ olur.
:::

::: solution exr:gchl-diamond-injection
$i(x)$, $A_\alpha = x$ olan en küçük $\alpha \ge \omega$ olsun. @prop:gchl-diamond-ch ispatı gereğince vardır. $i(x) = i(y) = \alpha$ ise $x = A_\alpha = y$ olur. Dolayısıyla $i$ birebir bir fonksiyondur.

$x \subseteq \omega$ olsun. $\{\alpha : x \cap \alpha = A_\alpha\}$ kümesi durağandır, $\{\alpha : \alpha \ge \omega\}$ club'ı ile kesişimi de durağandır. $\alpha \ge \omega$ için $x \cap \alpha = x$ olur. Dolayısıyla $S_x = \{\alpha \ge \omega : A_\alpha = x\}$ durağandır. $x \ne y$ için $S_x$ ve $S_y$ kümeleri ayrıktır. Bunlardan $2^{\aleph_0} = \aleph_1$ tane vardır.
:::

::: solution exr:gchl-suslin-is-aronszajn
Bir düzey bir antizincirdir: $x <_T y$ ise $x$'in altındaki düğümler, $y$'nin altındaki düğümlerin bir öz başlangıç dilimidir, dolayısıyla yükseklikler farklıdır. Bir Suslin ağacında her antizincir sayılabilirdir, dolayısıyla düzeyler sayılabilirdir. Bir Aronszajn ağacının öbür koşulları, bir Suslin ağacının tanımının bir parçasıdır.

$T$'nin yüksekliği $\omega_1$ ve düzeyleri sayılabilir olsun. Kofinal bir dalın $\aleph_1$ düzeyin her birinde bir düğümü vardır, dolayısıyla sayılamazdır. Tersine, $B$ sayılamaz bir zincir olsun. $B$'nin düğümlerinin altındaki bütün düğümleri ekleyin. Elde edilen $B'$ bir zincirdir: $x, y \in B$ ve $x \le_T y$ olmak üzere $u \le_T x$ ve $v \le_T y$ olsun. O zaman $u$ ve $v$'nin her ikisi de $y$'ye eşit ya da onun altındadır, dolayısıyla karşılaştırılabilirler. Her düzey $B$'nin en çok bir düğümünü içerir, dolayısıyla $B$'nin düğümlerinin yükseklikleri $\omega_1$ içinde sınırsızdır. Böylece $B'$ her düzeyle kesişir. $B'$'yü içeren bir zincirin başka düğümü yoktur, çünkü bir düzeyde bir zincirin yalnızca bir düğümü bulunur. Dolayısıyla $B'$ kofinal bir daldır.
:::

::: solution exr:gchl-dense-orders
1. Bu, Cantor'un teoremidir (@thm:dfn-cantor ya da @exr:wo-embed-in-q).
2. $D$ sayılabilir yoğun bir alt küme olsun. Önce $D$'nin kendi sıralamasıyla yoğun olduğunu ve uç noktasının olmadığını gösterelim. $d < d'$ noktaları $D$ içindeyse $(d, d')$, $K$'nin boş olmayan bir açık aralığıdır, dolayısıyla $D$'nin bir noktasını içerir. $d \in D$ ise $K$ içinde $x < d$ ve $K$ içinde $w < x$ vardır ve $(w, d)$, $D$'nin bir noktasını içerir. Aynısı $d$'nin üstünde de geçerlidir. Dolayısıyla madde 1 gereğince bir $f : D \to \mathbb{Q}$ izomorfizması vardır. $x \in K$ için $F(x) = \sup \{f(d) : d \in D, \ d < x\}$ olsun. Bu bir gerçek sayıdır, çünkü $D$, $x$'in altında ve $x$'in üstünde noktalar içerir. $x < y$ ise $D \cap (x, y)$ içinde $d < d'$ vardır ve $F(x) \le f(d) < f(d') \le F(y)$ olur. Dolayısıyla $F$ artandır. $r \in \mathbb{R}$ olsun. $\{d \in D : f(d) < r\}$ kümesi boş değildir ve $K$ içinde sınırlıdır. $K$ tam olduğundan bu kümenin bir en küçük üst sınırı $x$ vardır ve $F(x) = r$ olur. Dolayısıyla $F$ bir izomorfizmadır.
3. $\mathbb{R} \setminus \{0\}$ yoğundur ve uç noktası yoktur, $0$'dan farklı rasyonel sayılar da sayılabilir yoğun bir alt kümedir. Sayılabilir değildir, dolayısıyla $\mathbb{Q}$'ya izomorf değildir. Negatif sayıların bir üst sınırı vardır ama en küçük üst sınırı yoktur, dolayısıyla $\mathbb{R}$'ye izomorf değildir.
:::

::: solution exr:gchl-special
$s \subset t$ düğümler, $s \in T_\alpha$ ve $\alpha > 0$ olsun. O zaman $t$'nin bir $t(\alpha)$ değeri vardır. $\sup s < \sup t$ olduğunu gösterelim. $s$ ve $s^\frown t(\alpha) = t \restriction (\alpha + 1)$ fonksiyonları (b) koşulu gereğince $T$ içindedir. Ardıl adımının tanımı gereğince $t(\alpha) > \sup s$. Dolayısıyla $\sup s < t(\alpha) \le \sup t$.

Her $q$ rasyonel sayısı için $A_q = \{s \in T : s \ne \emptyset, \ \sup s = q\}$ olsun. Karşılaştırılabilir iki farklı düğümün supremumları farklıdır, dolayısıyla $A_q$ bir antizincirdir. (a) koşulu gereğince her $s \ne \emptyset$ düğümü bir $A_q$ içindedir. Dolayısıyla $T$, $A_q$ kümeleri ile $\{\emptyset\}$ antizincirinin birleşimidir.
:::

::: solution exr:gchl-union-antichains
$A_n$'ler antizincir olmak üzere $T = \bigcup_n A_n$ olsun. Bir zincirin her $A_n$ içinde en çok bir düğümü vardır, dolayısıyla sayılabilirdir. $T$ ağacı sayılamazdır, çünkü $\omega_1$'in altındaki $\aleph_1$ düzeyin hiçbiri boş değildir. Dolayısıyla sayılabilir çokluktaki $A_n$ kümelerinden biri sayılamazdır. Bu, sayılamaz bir antizincirdir ve $T$ bir Suslin ağacı değildir.
:::

::: solution exr:gchl-first-sixteen
Kodlar $0, 1, 2, 3, 4, 8, 5, 9, 6, 10, 12, 7, 11, 13, 14, 15$'tir. Elle: $L_2$'nin sıralaması $0, 1$'dir. $L_2$ üzerinde $E_1$ formülü $\{0\} = 1$'i (eski) ve 2 koduyla $\{1\}$'i verir, $E_2$ ise 3 koduyla $\{0, 1\}$'i verir. $L_3 = \{0, 1, \{1\}, 2\}$ üzerinde $E_1$ formülü, kodları $2^2 = 4$ ve $2^3 = 8$ olan yeni kümeleri verir. Sonra $E_2$, $(0, 1)$ parametreleriyle eski bir küme, $(0, \{1\})$ ile $1 + 4 = 5$ kodunu ve $(0, 2)$ ile $1 + 8 = 9$ kodunu verir.

Şimdi ilk formül $x_1 \in x_0$ olsun. $L_2$ üzerinde $0$ parametresi $\{b \in L_2 : 0 \in b\} = \{1\}$ kümesini verir. Dolayısıyla $\{1\}$, $L_3$'ün ilk yeni kümesidir ve $L_3$'ün sıralaması değişmez. $L_3$ üzerinde $0$ parametresi, $2 + 8 = 10$ koduyla $\{b \in L_3 : 0 \in b\} = \{1, 2\}$ kümesini verir. Dolayısıyla kodu 10 olan küme $L_4$'ün ilk yeni kümesidir.
:::

::: solution exr:gchl-guesses-lean
```lean
import Mathlib

open Cardinal

example (I : Type) (hI : #I = ℵ₁) (A : I → Set ℕ) (h : ∀ x : Set ℕ, ∃ i, A i = x) :
    (𝔠 : Cardinal.{0}) = ℵ₁ := by
  apply le_antisymm
  · have h1 : #(Set ℕ) ≤ #I := mk_le_of_surjective h
    rwa [mk_set, mk_nat, two_power_aleph0, hI] at h1
  · rw [← succ_aleph0]
    exact Order.succ_le_of_lt aleph0_lt_continuum
```
İlk yarı, `I` üzerinde tanımlı örten bir fonksiyonun $2^{\aleph_0} \le |I|$ verdiğini kullanır. İkinci yarı Cantor'un teoremidir: $\aleph_0 < \mathfrak{c}$, dolayısıyla $\aleph_0$'ın ardılı en çok $\mathfrak{c}$'dir.
:::

::: solution exr:gchl-omega-one-inaccessible
$\mathbf{L}[a]$ modeliyle çalışırız. $\omega_1$, $\mathbf{V}$ içinde düzenli ve sayılamaz olduğundan, @prop:gchl-inaccessible ispatı gereğince $\mathbf{L}[a]$ içinde düzenli ve sayılamaz bir kardinaldir.

*Orada bir ardıl kardinaldir.* $\omega_1$'in $\mathbf{L}[a]$ içinde bir limit kardinal olduğunu varsayalım. $a$ kümesi $\omega_1$'in bir alt kümesidir, dolayısıyla GCH, $\mathbf{L}[a]$ içinde doğrudur (@thm:gchl-l-of-a). O zaman $\mathbf{L}[a]$'nın her sonsuz $\mu < \omega_1$ kardinali için model $2^\mu = \mu^+ < \omega_1$ der. Dolayısıyla $\omega_1$, $\mathbf{L}[a]$ içinde güçlü limittir ve erişilemezdir. Bu, varsayımla çelişir. Dolayısıyla $\mathbf{L}[a]$'nın en az bir sonsuz $\mu$ kardinali için $\omega_1 = (\mu^+)^{\mathbf{L}[a]}$ olur.

*$b$ gerçek sayısı.* $\mu$ ordinali $\omega_1$'den küçüktür, dolayısıyla $\mathbf{V}$ içinde sayılabilirdir. @ex:gchl-omega-one-la örneğindeki gibi öyle bir $c$ gerçek sayısı vardır ki $\mu$, $c$'yi içeren her iç modelde sayılabilirdir. $b = \{2n : n \in a\} \cup \{2n + 1 : n \in c\}$ olsun. O zaman $a, c \in \mathbf{L}[b]$ olur ve @thm:cstr-l-of-a gereğince $\mathbf{L}[a] \subseteq \mathbf{L}[b]$ olur.

*Son.* $\gamma < \omega_1$ sonsuz bir ordinal olsun. $\mathbf{L}[a]$ içinde $\mu$'den $\gamma$ üzerine örten bir fonksiyon vardır, çünkü orada $\omega_1$, $\mu$'den sonraki kardinaldir. Bu fonksiyon $\mathbf{L}[b]$ içinde de vardır. Ayrıca $\mathbf{L}[b]$ içinde $\omega$'dan $\mu$ üzerine örten bir fonksiyon vardır. Bileşke, $\gamma$'nın $\mathbf{L}[b]$ içinde sayılabilir olduğunu gösterir. Dolayısıyla $\omega_1^{\mathbf{L}[b]} \ge \omega_1$. Öbür eşitsizlik her zaman doğrudur.
:::

::: solution exr:gchl-diamond-stationary
$s(\alpha) = (A_\alpha, C_\alpha)$'yı @thm:gchl-diamond içindeki özyinelemeyle, $P$ özelliğinde bir değişiklik yaparak tanımlayın: her $\gamma \in C \cap S$ için $A \cap \gamma \ne A_\gamma$ ise $A$ kümesi $C$ üzerinde kaçar. Özyinelemeyi bütün $\alpha < \omega_1$ için kullanır ve tahminleri $\alpha \in S$ için tutarız. $P$ özelliğinin ve özyinelemenin artık $S$ parametresi vardır. Sayılabilir bir $\alpha$'da yalnızca $S \cap \alpha$ kullanılır.

Bir $A \subseteq \omega_1$ kümesinin yalnızca $\alpha \in S$ ordinallerinin durağan olmayan bir kümesi üzerinde yakalandığını varsayalım. O zaman $C$ bir club olmak üzere öyle bir $(A, C)$ ikilisi vardır ki her $\gamma \in C \cap S$ için $A \cap \gamma \ne A_\gamma$ olur. İlkini alın. Önceki gibi $s$, $A$ ve $C$, $L_{\omega_2}$ içinde $S$'den tanımlanabilir.

*$S$ içindeki bir yerde bir alt model.* $\mathbf{V} = \mathbf{L}$ olduğundan $L_{\omega_2} = H(\omega_2)$ olur. @prop:absm-submodels önermesinin 3 numaralı maddesi gereğince, $S \in X$ olan sayılabilir $X \preccurlyeq L_{\omega_2}$ için $X \cap \omega_1$ ordinalleri bir club içerir. $S$ kümesi durağandır, dolayısıyla $\alpha = X \cap \omega_1 \in S$ olan böyle bir $X$ vardır.

*Son.* $\pi : X \to L_\beta$ çöküş olsun. O zaman $\pi(S) = S \cap \alpha$, $\pi(A) = A \cap \alpha$, $\pi(C) = C \cap \alpha$ ve $\pi(s) = s \restriction \alpha$ olur. @thm:gchl-diamond ispatındaki gibi $(A \cap \alpha, C \cap \alpha)$, $S \cap \alpha$ ile alınan $P$ özelliği için, $\alpha$'nın altında kaçan ilk ikilidir. Dolayısıyla $A_\alpha = A \cap \alpha$. Ayrıca $\alpha \in C$, çünkü $C$ kapalıdır ve $\alpha$ içinde sınırsızdır. Dolayısıyla $\alpha \in C \cap S$ ve $A \cap \alpha \ne A_\alpha$ olur. Bu bir çelişkidir.
:::

::: solution exr:gchl-rigid-suslin
$(A_\alpha)$ bir elmas dizisi ve $(f_\alpha)$, @exr:gchl-diamond-functions alıştırmasındaki fonksiyonlar dizisi olsun. @thm:gchl-suslin-tree içindeki inşayı, $\omega \cdot \alpha = \alpha$ olan ve $f_\alpha$'nın $T \restriction \alpha$'nın özdeşlik olmayan bir otomorfizması olduğu $\alpha$ limitlerinde bir değişiklikle yineleriz. Öbür $\alpha$'lar için hiçbir şey değişmez.

*Değiştirilen limit adımı.* $x$, $f_\alpha(x) \ne x$ olan bir düğüm olsun. $T \restriction \alpha$'nın $x$'ten geçen kofinal bir $b$ dalını eski ispattaki gibi seçin. Mühürleme durumunda bu dal $A_\alpha$'nın bir elemanını içerir. $b' = f_\alpha[b]$ kümesi de kofinal bir daldır. Bir otomorfizma yükseklikleri korur, dolayısıyla $x$ ve $f_\alpha(x)$ aynı yükseklikte farklı düğümlerdir. Böylece $b' \ne b$ olur.

Şimdi her $y$ düğümü için $y$'den geçen, mühürleme durumunda $A_\alpha$'nın bir elemanını içeren ve $b_y \ne b'$ olan kofinal bir $b_y$ dalı seçeriz. Bu mümkündür. Eski ispatta, $y$'ye eşit ya da onun üstünde olan bir $y_0$ düğümünden başlarız. Bu düğümün iki farklı dolaysız ardılı vardır ve bunların en çok biri $b'$ içindedir. Öbüründen devam ederiz. $T_\alpha$'nın düğümleri $b_y$ dallarının ve $b$'nin üzerinde bulunsun. O zaman $b$'nin üstünde bir düğüm vardır ve $b'$'nün üstünde hiçbir düğüm yoktur. (E) koşulu ve mühürleme önceki gibi işler. Dolayısıyla $T$ bir Suslin ağacıdır.

*$T$ katıdır.* $F$, $T$'nin en az bir $x$ için $F(x) \ne x$ olan bir otomorfizması olsun. Düğümler sayılabilir ordinallerdir, dolayısıyla $F$, $\omega_1$'den $\omega_1$'e bir fonksiyondur. $\omega \cdot \alpha = \alpha$ olan $\alpha > x$ ordinallerinin kümesi bir club'dır. Dolayısıyla $f_\alpha = F \restriction \alpha$ olan böyle bir $\alpha$ vardır. $T \restriction \alpha = \alpha$ olduğundan ve $F$ yükseklikleri koruduğundan $f_\alpha$, $T \restriction \alpha$'nın bir otomorfizmasıdır ve özdeşlik değildir. Bu adımda $b$ dalının üstüne bir $z \in T_\alpha$ düğümü konmuştu. $F(z)$'nin altındaki düğümler $F[b] = b'$ kümesinin elemanlarıdır ve $F(z)$'nin yüksekliği $\alpha$'dır. Ama $\alpha$ yüksekliğindeki hiçbir düğüm $b'$'nün üstünde değildir. Bu bir çelişkidir.
:::

::: solution exr:gchl-kurepa
1. @exr:gchl-l-omega-one çözümündeki gibi $L_{\omega_1}$'in bütün elemanları sayılabilirdir. $\alpha + 1 \subseteq X$ olan sayılabilir bir $X \preccurlyeq L_{\omega_1}$ alın. Kısım 3.3'teki “Kendinizi sınayın” kutusunun 3 numaralı sorusu gereğince sayılabilir bir $\gamma$ için $X = L_\gamma$ ve $\gamma > \alpha$ olur. Dolayısıyla böyle bir $\gamma$ vardır ve bunların en küçüğü vardır. $\alpha \le \alpha'$ için $f(\alpha) \le f(\alpha')$ olduğuna dikkat edelim.

2. $y = B \cap \alpha$ olmak üzere $(\alpha, y) \in T$ olsun. $(\alpha, y)$'ye eşit ya da onun altında olan elemanlar, $\xi \le \alpha$ olmak üzere $(\xi, B \cap \xi)$ ikilileridir. Bunlar, $\xi$ ordinalleri gibi iyi sıralıdır. Dolayısıyla $T$ bir ağaçtır ve $(\alpha, y)$'nin yüksekliği $\alpha$'dır. $\emptyset \in \mathcal{F}$ olduğundan $\omega_1$'in altındaki hiçbir düzey boş değildir. $\alpha$'nın düzeyi $\{\alpha\} \times L_{f(\alpha)}$ tarafından kapsanır, dolayısıyla sayılabilirdir. $B \in \mathcal{F}$ için $\{(\alpha, B \cap \alpha) : \alpha < \omega_1\}$ kümesi her düzeyle kesişen bir zincirdir. $B \ne B'$ ise en az bir $\alpha$ için $B \cap \alpha \ne B' \cap \alpha$ olur, dolayısıyla dallar farklıdır.

3. $L_{\omega_1}$, $L_{\omega_2}$'nin orada tanımlanabilen bir elemanıdır, $f$ fonksiyonu da öyledir. $\omega_1$'in bütün alt kümeleri $L_{\omega_2}$ içindedir. Dolayısıyla $\mathcal{F}$, $L_{\omega_2}$ içinde tanımlanabilir. $\omega_1$'in alt kümelerinin bir $(B_\xi : \xi < \omega_1)$ listesi, geçişken kapanışının en çok $\aleph_1$ elemanı olan bir kümedir. Dolayısıyla $H(\omega_2) = L_{\omega_2}$ içindedir. $\mathcal{F}$'nin bütün elemanlarının ilk listesi, $L_{\omega_2}$ içinde parametresiz tanımlanabilir, çünkü sıralama orada tanımlanabilir. Dolayısıyla her $X \preccurlyeq L_{\omega_2}$ içindedir.

4. Bir $Y$ kümesini alt küme olarak içeren en küçük elemanter alt model, $L_{\omega_2}$ içinde $Y$'deki parametrelerle tanımlanabilen bütün elemanların kümesidir. Tarski ve Vaught'un testi gereğince bu bir elemanter alt modeldir: doğru bir $\exists y\, \varphi$ önermesinin bir ilk tanığı vardır ve bu tanık tanımlanabilir. $Y$ sayılabilir ise bu model sayılabilirdir. Dolayısıyla $X_\nu$'ler vardır ve sayılabilirdir, $(\alpha_\nu)$ dizisi de kesin artan ve süreklidir. Ancak ve ancak $\alpha_\nu \notin B_\nu$ ise $\alpha_\nu \in B$ olur. Dolayısıyla her $\nu < \omega_1$ için $B \ne B_\nu$ olur.

5. $\alpha = \alpha_\nu$ ve $\gamma = f(\alpha)$ olsun. $\pi : X_\nu \to L_\beta$ çöküş olsun. @ex:gchl-collapse-omega-two gereğince $\pi(\omega_1) = \alpha$ olur ve $L_\beta$, “$\alpha$ sayılamazdır” önermesini sağlar. $L_{\omega_1}$ içinde her küme sayılabilirdir ve $\alpha \in L_\gamma$ olmak üzere $L_\gamma \preccurlyeq L_{\omega_1}$ olur. Dolayısıyla $L_\gamma$, $\omega$'dan $\alpha$ üzerine örten bir fonksiyon içerir. $\gamma \le \beta$ olsaydı bu fonksiyon $L_\beta$ içinde olurdu. Dolayısıyla $\beta < \gamma$ ve $L_\beta \in L_\gamma$ olur.

   $\eta < \nu$ için $X_\eta \preccurlyeq X_\nu$ olur. Dolayısıyla $X_\eta$, $X_\nu$'nün içinde betimlenebilir: $X_0$, $X_\nu$'nün en küçük elemanter alt modelidir, $X_{\eta + 1}$, $X_\eta \cup \{\alpha_\eta\}$'yı içeren en küçüğüdür ve limitlerde birleşimler vardır. $\pi$ bir izomorfizma olduğundan $\pi[X_\eta]$ kümeleri $L_\beta$ içinde aynı şekilde betimlenir. $\alpha$'nın altındaki ordinaller için $\pi$ dönüşümü özdeşliktir, dolayısıyla $\pi[X_\eta] \cap \alpha = \alpha_\eta$ olur. Dolayısıyla $(\alpha_\eta : \eta < \nu)$ dizisi, $L_\beta$ kümesinden ve $\nu$ ordinalinden, $L_\beta$ içinde sağlamayı kullanan bir özyinelemeyle verilir. Bu özyineleme, ZF'nin kuvvet kümesi aksiyomu dışındaki aksiyomlarının doğru olduğu $L_{\omega_1}$ içinde yapılabilir. Dolayısıyla dizi, $L_{\omega_1}$ içinde $L_\beta$ ve $\nu$'den tanımlanabilir. $L_\beta, \nu \in L_\gamma$ ve $L_\gamma \preccurlyeq L_{\omega_1}$ olduğundan dizi $L_\gamma$ içindedir. (Burada $\nu \le \alpha_\nu = \alpha$ olur.)

   Madde 3 gereğince liste $X_\nu$ içindedir. @eq:gchl-restrict içindeki gibi, görüntüsü $(B_\xi \cap \alpha : \xi < \alpha)$'dır ve $L_\beta \subseteq L_\gamma$ içindedir. $\eta < \nu$ için $\eta \le \alpha_\eta < \alpha$ olur. Dolayısıyla $B \cap \alpha = \{\alpha_\eta : \eta < \nu, \ \alpha_\eta \notin B_\eta \cap \alpha\}$, $L_\gamma$ içinde $L_\gamma$'nın iki elemanından tanımlanabilir. Ayırma $L_\gamma$ içinde doğru olduğundan $B \cap \alpha \in L_\gamma$ elde ederiz.

6. $\alpha < \omega_1$ olsun. $\alpha \le \alpha_0$ ise $B \cap \alpha = \emptyset$ olur. En az bir $\nu$ için $\alpha = \alpha_\nu$ ise madde 5'i kullanırız. Öbür bütün durumlarda $\alpha_\nu < \alpha < \alpha_{\nu + 1}$ olan bir $\nu$ vardır, çünkü dizi sürekli ve sınırsızdır. O zaman $B \cap \alpha$, $B \cap \alpha_\nu$ ya da $(B \cap \alpha_\nu) \cup \{\alpha_\nu\}$ kümesidir. Madde 5 gereğince her iki küme de $L_{f(\alpha_\nu)} \subseteq L_{f(\alpha)}$ içindedir. Dolayısıyla $B \in \mathcal{F}$. Ama madde 4 gereğince $B$, $\mathcal{F}$'nin bütün elemanlarının listesinde değildir. Bu bir çelişkidir. Dolayısıyla $\mathcal{F}$'nin en az $\aleph_2$ elemanı vardır ve $T$ bir Kurepa ağacıdır.
:::
