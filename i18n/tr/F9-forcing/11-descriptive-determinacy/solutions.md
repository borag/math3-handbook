---
title: Çözümler
source: content/F9-forcing/11-descriptive-determinacy/solutions.md
source_hash: "59ef2b28"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:dsdt-opening
1. Oyuncu I kazanır. $1$ yazar ve II'nin bitine karşıt bitle cevap verir. O zaman iki tane bir vardır.
2. Oyuncu II kazanır. Karşıt bitlerle cevap verir, bu yüzden dört bitten sonra iki tane bir vardır. Son bitten sonra $2$ ya da $3$ tane bir vardır.
3. Oyuncu II her zaman $0$ yazar. O zaman ardışık hiçbir iki bitin ikisi birden $1$ olmaz.
4. Oyuncu II, oyundan önce $A$'nın bir listesini seçer ve bu listeyi korur. Listeyi I'e söylemesi gerekmez. Ama liste oyun sırasında değişmemelidir. Yoksa $A$'nın bir elemanı listede tekrar tekrar geriye kayabilir ve II onu hiçbir zaman ele almaz.
:::

::: answer chk:dsdt-classes
1. Her $m$ için öyle bir $n$ vardır ki bütün $k > n$ için $x_k \ne m$ olur. Sabit $m$ ve $n$ için bu, kapalı bir koşuldur. Demek ki küme, $\boldsymbol{\Sigma}^0_2$ kümelerinin sayılabilir bir kesişimidir ve düzeyi $\boldsymbol{\Pi}^0_3$'tür.
2. Tek bir noktası olan bir küme kapalıdır ve sayılabilir bir küme, böyle kümelerin sayılabilir bir birleşimidir.
3. Bir gerçek sayıyla: $\omega$'nın bir permütasyonu olan öyle bir $p \in \mathcal{N}$ vardır ki bütün $n$ için $y_n = x_{p(n)}$ olur. Gerçek sayı olmadan: bütün $m$ ve $k$ için $m$ sayısı $x$ içinde ancak ve ancak $y$ içinde en az $k$ kez geçiyorsa en az $k$ kez geçer. “En az $k$ kez”, yerlerin sonlu kümeleri üzerinde bir niceleyicidir ve bu kümelerin $\omega$ içinde kodları vardır. Demek ki bağıntı aritmetiktir.
4. $D$ kümesi bir kesittir, yani en az bir $a$ için $D = U_a$. O zaman $a \in D \iff (a, a) \in U \iff a \in U_a$. Bu yalnızca $a \in D \iff a \in D$ olduğunu söyler.
:::

::: answer chk:dsdt-trees
1. Düğümler $0 \cdots 0 1 \cdots 1$ dizileridir. Uzunluğu $n$ olan bir düğümde $0, 1, \dots, n$ tane bir vardır, bu yüzden $n$ düzeyinde $n + 1$ düğüm vardır.
2. $(0, 2, 7) <_{\mathrm{KB}} (0, 5) <_{\mathrm{KB}} (0) <_{\mathrm{KB}} (1) <_{\mathrm{KB}} \emptyset$.
3. İlk adım. Koanalitik bir kümenin, gittikçe küçülen ve bir dala götüren $A_{s, u}$ parçalarına sahip bir ağacı yoktur. Bu yüzden $x$ ve $x'$ noktalarını bulamayız.
4. $N$ kümesi için, yani bütün sayılabilir parçaların birleşimi için. $N$ sayılamaz olabilseydi, $x, x' \in A_{s, u} \setminus N$ noktalarını bulamazdık.
:::

::: answer chk:dsdt-regularity
1. $O = \mathcal{C}$ kümesi. $P$'nin tümleyeni sayılabilirdir, dolayısıyla birinci kategoridendir.
2. Özellik 2. $z \in \mathcal{C}$ için $B_z$, bütün $n$ için $x_{2n} = z_n$ olan $x$'lerin kümesi olsun. Bu kümeler kapalı, ayrık ve sayılamazdır ve onlardan sayılamaz çoklukta vardır. Özellik 1 doğrudur, çünkü sayılabilir bir küme Borel kümesidir.
3. $A^*$, $A$'yı kapsayan bir Borel kümesi olduğundan, $\hat{A}$ zarfının özelliği $\hat{A} \setminus A^* \in \mathcal{I}$ verir. Aynı yolla $A^* \setminus \hat{A} \in \mathcal{I}$.
4. İki yerde. $B_{t^\frown n}$ kümelerinin birleşimi bir Borel kümesi olmalıdır ve $N_t$ hatalarının $N$ birleşimi $\mathcal{I}$ içinde olmalıdır. Her ikisi de yalnızca sayılabilir çoklukta $t$ düğümü olmasını gerektirir.
:::

::: answer chk:dsdt-absoluteness
1. Evet. Şunu söyler: her $n$ girdisi için sonlu sayıda adımdan sonra $x(n)$ çıktısıyla duran bir program vardır. Bu, aritmetiktir.
2. @thm:dsdt-mostowski, bir kez $M$ için ve bir kez $M[G]$ için. “$B$ kümesi boştur” ifadesi, her $x$ gerçek sayısının $B$'nin dışında olduğu anlamına gelir. $B$, bir $a$ kodu için $\Delta^1_1(a)$ olduğundan bu, $\Pi^1_1(a)$'dır.
3. $N$'nin en küçük sayılamaz ordinali $M$'ninkinden büyük olabilir ve $M$'nin bir elemanı olması bile gerekmez. Demek ki “$\omega_1$” farklı ağaçlar anlamına gelirdi. İspat, sabit bir $\delta \in M$ ordinali kullanır.
4. Hayır. ZFC'nin, CH'nin bir $\Pi^1_2$ cümlesi $\psi$'ye denk olduğunu ispatladığını varsayalım. $\mathbf{V} = \mathbf{L}$ ile birlikte ZFC, CH'yi ispatlar, dolayısıyla $\psi$'yi ispatlar. @cor:dsdt-arithmetic gereğince ZF, $\psi$'yi ispatlar, dolayısıyla ZFC, CH'yi ispatlar. ZFC tutarlıysa bu yanlıştır. Aynı ispat bir $\Sigma^1_2$ cümlesi $\psi$ için de işler.
:::

::: answer chk:dsdt-reals-of-l
1. Koşullar artık gerekli değildir. Hiçbir $L_\kappa$ aşaması $x$'i içermez, bu yüzden bir $z$ kodu yoktur. Koşulların yeterli olduğu ise hâlâ doğrudur: bir kod varsa $x \in L_\delta$ olur.
2. Hayır. Her sınıf sayılabilirdir. $A$ sayılabilir olsaydı, $\mathcal{C}$ sayılabilir kümelerin sayılabilir bir birleşimi olurdu.
3. Evet. $z \in \mathcal{C}$ için $f(z)$, bütün başlangıç dilimlerinin art arda yazıldığı $z_0, \ z_0, z_1, \ z_0, z_1, z_2, \ \dots$ dizisi olsun. $z \ne z'$ ise $f(z)$ ile $f(z')$ sonsuz sayıda yerde farklıdır. $f$ dönüşümü sürekli ve birebirdir, bu yüzden $f(\mathcal{C})$ bir mükemmel kümedir.
4. Hayır. O, $\mathcal{N} \cap \mathbf{L}^{M[c]} = \mathcal{N} \cap M$ kümesinin bir iyi sıralamasıdır. $c$ gerçek sayısı bu kümede değildir.
:::

::: answer chk:dsdt-games
1. Oyuncu II kazanır: herhangi bir $x_1 \ne x_0 + 1$ yazar. Demek ki $\emptyset \notin W$ ve boş konumun rankı yoktur.
2. Oyuncu II, $G(\{a\})$ oyununu kazanır. İlk hamlesi $x_1 = a(1) + 1$'dir ve öbür hamleleri serbesttir.
3. Durum 2'nin sonunda: $x \in A$ olmasından $[x \restriction n] \subseteq A$ olan bir $n$ elde ederiz. Sonsuz sayıda bir içeren diziler için hiçbir sonlu konum kazanmayı garanti etmez. Bütün konumlar $W$'nin dışındadır ve yine de I kazanabilir.
4. Evet. Bir oynanış bittikten sonra oyuncular anlamı olmayan hamleler yapsın. I'in kazandığı sonsuz oynanışların kümesi açıktır, çünkü gerçek oynanış bittiğinde I'in kazandığı kesindir. Olanaklı hamlelerin kümesinin bir iyi sıralamaya ihtiyacı vardır. O zaman @thm:dsdt-gale-stewart uygulanır. Her oynanış için kazanan, sonlu sayıda hamleden sonra bilinir, bu yüzden küme aynı zamanda kapalıdır.
:::

::: answer chk:dsdt-determinacy
1. I'in her stratejisi bir kazanma stratejisidir, çünkü her sonuç $\mathcal{C}$ içindedir.
2. Bu kural olmasaydı her iki oyuncu da bir noktadan sonra hep boş diziyi yazabilirdi. O zaman sonsuz bir $x$ dizisi de kazanan da olmazdı.
3. $A$ kümesi Baire özelliğine sahip değildir. Yoksa bir $O$ açık kümesi için $A \mathbin{\triangle} O$ birinci kategoridendir. $O = \emptyset$ ise $A$ birinci kategoridendir ve II kazanır. Değilse en az bir $s$ için $[s] \subseteq O$ olur, $[s] \setminus A$ kümesi birinci kategoridendir ve I kazanır.
4. Hayır. $X$, bütün gerçek sayılardan ve gerçek sayıların bütün boş olmayan kümelerinden oluşsun. Oyuncu I, gerçek sayıların boş olmayan bir kümesini oynamalıdır, sonra II bu kümenin bir elemanını oynamalıdır. Oyuncu I'in kazanma stratejisi yoktur, çünkü oynadığı kümenin bir elemanı vardır. II'nin bir kazanma stratejisi, gerçek sayıların bütün boş olmayan kümeleri için bir seçim fonksiyonudur. Onunla gerçek sayıları iyi sıralayabiliriz. Demek ki $\mathsf{AD}$ altında bu oyun belirlenmiş değildir.
:::

::: answer chk:dsdt-large-cardinals
1. $H$ homojen kümesi. $\omega_1$ için Kısım 10.3'teki teoremler uygulanamaz. $\omega_1 \le 2^{\aleph_0}$ olduğundan, $2^{\aleph_0}$ renkli bir boyama $\omega_1$'in her sonlu alt kümesine farklı bir renk verebilir. O zaman iki elemanlı hiçbir küme homojen değildir.
2. Her $\kappa$ ordinali için. $T_x$'in herhangi bir ordinale sıra koruyan bir dönüşümü, $T_x$'in sıralamasının bir iyi sıralama olduğunu ispatlar. Ama küçük bir $\kappa$ için oyuncu II, $G^*$ oyununu daha seyrek kazanır ve Durum 2 daha sık ortaya çıkar.
3. “Borel” satırındaki ve mükemmel küme özelliği sütunundaki “ZFC” kaydı. Bir Borel kümesi analitiktir, bu yüzden onu @thm:dsdt-perfect-set ispatlar.
4. Öyle bir $\tau$ stratejisi vardır ki II'nin hamlelerinin bütün $y$ dizileri için oynanış $A$ içindedir. Stratejiler gerçek sayılarla kodlanır ve “oynanış $A$ içindedir” ifadesi $\tau$, $y$ ve $A$'nın ağacına göre aritmetiktir. Demek ki önerme, $M$ içinde bir parametreyle $\Sigma^1_2$'dir. @thm:dsdt-shoenfield gereğince $M$ ile $M[G]$ aynı cevabı verir.
:::

## Alıştırmalar

::: solution exr:dsdt-six-moves
Oyuncu II kazanır. I'in her bitine karşıt bitle cevap verir. O zaman tam olarak üç tane bir vardır ve $3$, $4$ ile bölünmez.

II başlasın. Yine kazanır ama başka bir planla. $0$ yazar, sonra I'in her bitine karşıt bitle cevap verir. Beş bitten sonra iki tane bir vardır. Son biti I yazar, bu yüzden sonunda iki ya da üç tane bir vardır.
:::

::: solution exr:dsdt-rationals
Her $\{q\}$ kümesi kapalıdır ve $\mathbb{Q}$, böyle kümelerin sayılabilir bir birleşimidir. Demek ki $\mathbb{Q}$, $\boldsymbol{\Sigma}^0_2$'dir.

$\mathbb{Q}$'nun $\boldsymbol{\Pi}^0_2$ olduğunu varsayalım. O zaman $F_i$ kapalı kümeleriyle $\mathbb{R} \setminus \mathbb{Q} = \bigcup_i F_i$ olur. Hiçbir $F_i$ bir aralığı kapsamaz, çünkü her aralık bir rasyonel sayı içerir. Demek ki her $F_i$ hiçbir yerde yoğun olmayan bir kümedir. $\{q\}$ kümeleriyle birlikte $F_i$ kümeleri $\mathbb{R}$'yi örter. Demek ki $\mathbb{R}$, hiçbir yerde yoğun olmayan kümelerin sayılabilir bir birleşimidir. Bu, @thm:baire-category ile çelişir.
:::

::: solution exr:dsdt-finite-win
$A = \{a_0, \dots, a_{k - 1}\}$ olsun. Bir hamle yeter: II, $a_0(1), \dots, a_{k - 1}(1)$ sayılarından büyük bir $x_1$ oynar. II'nin öbür bütün hamleleri serbesttir.

$A = \{a_0, a_1, \dots\}$ olsun. Oyuncu II, $n$ numaralı hamlesinde $x_{2n + 1} = a_n(2n + 1) + 1$ oynar. Demek ki her $n$ için $x \ne a_n$ olur ve II kazanır. Burada genel olarak her hamle önemlidir. $A$ kümesi her $[s]$ ile kesişiyorsa, sonlu sayıda hamleden sonra II'nin kazanacağı hiçbir zaman kesin değildir.
:::

::: solution exr:dsdt-singletons
$x \ne a$ olsun ve $n$, $x_n \ne a_n$ olan bir yer olsun. O zaman $[x \restriction (n + 1)]$ açık kümesi $x$'i içerir, $a$'yı içermez. Demek ki $\{a\}$'nın tümleyeni açıktır.

Ağaç $\{a \restriction n : n \in \omega\}$'dır. Her uzunlukta tek bir düğümü vardır.

Bu, aynı zamanda genel cevaptır: $[T]$'nin ancak ve ancak $T$'nin her uzunlukta tek bir düğümü varsa tek bir elemanı vardır. $T$ bu özelliğe sahipse düğümler birbirini genişletir, çünkü bir düğümün $m$ uzunluğundaki başlangıç dilimi, $m$ uzunluğundaki biricik düğümdür. Demek ki düğümlerin birleşimi biricik daldır. Tersine, $T$'nin tek bir $x$ dalı olsun. Her düğüm bir dalın başlangıç dilimidir, bu yüzden bir $x \restriction n$'dir ve bunların hepsi $T$ içindedir.
:::

::: solution exr:dsdt-countable-operations
$y \in \mathcal{N}$ için $y' = (y_1, y_2, y_3, \dots)$ olsun. Şu kümeleri alalım:
$$ F = \{(x, y) : (x, y') \in F_{y_0}\} , \qquad K = \{(x, y) : (x, (y)_i) \in F_i \text{, her indis için: } i \in \omega\} . $$
*Birleşim.* $F$ kümesi kapalıdır. $(x, y) \notin F$ ise $(x, y)$'ye yakın bütün $(\tilde{x}, \tilde{y})$ noktalarının ilk terimi aynıdır, $\tilde{y}_0 = y_0$, ve $(\tilde{x}, \tilde{y}')$, $F_{y_0}$'ın açık tümleyenindedir. Bir $x$ gerçek sayısı ancak ve ancak $(x, z) \in F_i$ olan bir $i$ ve bir $z$ varsa $F$'nin izdüşümündedir. Demek ki izdüşüm $\bigcup_i A_i$'dir.

*Kesişim.* $(x, y) \mapsto (x, (y)_i)$ dönüşümleri süreklidir. Demek ki $K$, kapalı kümelerin bir kesişimidir. $x$, $K$'nin izdüşümündeyse bütün $i$ için $x \in A_i$ olur. Tersine, bütün $i$ için $x \in A_i$ olsun. Her $i$ için $(x, y^i) \in F_i$ olan bir $y^i$ seçeriz. Sayılabilir seçime ihtiyaç duyduğumuz yer burasıdır. Bütün $i$ için $(y)_i = y^i$ olan $y$ gerçek sayısı $x$ için bir tanıktır. (Yalnızca $A_i$ kümeleri verilmişse, her iki kısımda da $F_i$ kümeleri için yine sayılabilir seçime ihtiyaç duyarız.)
:::

::: solution exr:dsdt-no-universal-borel
$U$'nun böyle bir küme olduğunu varsayalım. $x \mapsto (x, x)$ dönüşümü süreklidir, bu yüzden $\{x : (x, x) \in U\}$ bir Borel kümesidir. Tümleyeni $E$ de Borel kümesidir, bu yüzden en az bir $a$ için $E = U_a$ olur. O zaman $a \in E \iff (a, a) \in U \iff a \notin E$, bir çelişki.

@prop:dsdt-borel-strict, her bir düzey için bir $U^\alpha$ evrensel kümesi verir. Hiçbir sayılabilir düzey bütün Borel kümelerini içermez. Bütün $U^\alpha$'ları bir araya getirmek için $\omega_1$ adıma ihtiyacımız olurdu ve alıştırma, hiçbir Borel kümesinin bunu yapmadığını gösterir.
:::

::: solution exr:dsdt-borel-continuum
$B$ kümesi @prop:dsdt-closure gereğince analitiktir. @thm:dsdt-perfect-set gereğince mükemmel bir alt kümesi vardır ve bu küme, birebir bir $\mathcal{C} \to \mathcal{N}$ dönüşümünün görüntüsünü kapsar. Demek ki $\mathcal{C}$'den $B$'ye birebir bir fonksiyon vardır. $\mathcal{N}$'den $\mathcal{C}$'ye birebir bir fonksiyon vardır: $x$'i $x_0$ tane bir, bir sıfır, $x_1$ tane bir, bir sıfır diye yazın ve böyle sürdürün. Demek ki $\mathcal{N}$'den $B$'ye birebir bir fonksiyon vardır ve $B \subseteq \mathcal{N}$'dir. Cantor, Schröder ve Bernstein teoremi gereğince birebir örten bir fonksiyon vardır.

*Borel kümelerinin sayısı.* Her analitik küme, $\omega \times \omega$ üzerindeki bir $T$ ağacı için $[T]$'nin izdüşümüdür. Böyle bir ağaç sayılabilir bir kümenin alt kümesidir, bu yüzden en çok $2^{\aleph_0}$ analitik küme ve en çok o kadar Borel kümesi vardır. Tek elemanlı kümeler, en az $2^{\aleph_0}$ tane olduğunu gösterir. Gerçek sayıların bütün kümelerinin sayısı $2^{|\mathcal{N}|} = 2^{2^{\aleph_0}}$'dır. Cantor teoremi gereğince bu sayı daha büyüktür. Demek ki gerçek sayı kümelerinin çoğu Borel kümesi değildir.
:::

::: solution exr:dsdt-cantor-bendixson
1. $S' \subseteq S$ olduğundan $T_\alpha$ ağaçları azalır. Bütün $\alpha < \omega_1$ için $T_\alpha \ne T_{\alpha + 1}$ olduğunu varsayalım. $s_\alpha$, $\omega^{<\omega}$'nın sabit bir listesinde $T_\alpha \setminus T_{\alpha + 1}$ içinde olan ilk düğüm olsun. $\alpha < \beta$ için $s_\beta \in T_\beta \subseteq T_{\alpha + 1}$ olur, bu yüzden $s_\alpha \ne s_\beta$. Demek ki $\alpha \mapsto s_\alpha$, $\omega_1$'den sayılabilir bir kümeye birebir bir fonksiyondur, bir çelişki.

2. $x \in [T_\alpha] \setminus [T_{\alpha + 1}]$ olsun. O zaman bir $s = x \restriction n$ düğümü $T_\alpha \setminus T_{\alpha + 1}$ içindedir. Demek ki $s$'nin $T_\alpha$ içindeki herhangi iki genişlemesi karşılaştırılabilirdir ve $x$, $T_\alpha$'nın $s$'yi genişleten biricik dalıdır. Demek ki $s$, $x$'i belirler ve yalnızca sayılabilir çoklukta $s$ vardır.

3. $F$ kapalı olduğundan $F = [T]$'dir. $\gamma < \omega_1$, $T_\gamma = T_\infty$ olacak şekilde olsun.

   *$T_\infty = \emptyset$ durumu.* $x \in [T]$ olsun ve $\alpha$, $x \notin [T_\alpha]$ olan en küçük ordinal olsun. O zaman $\alpha \ne 0$. Bir $\lambda$ limit ordinali için $[T_\lambda] = \bigcap_{\alpha < \lambda} [T_\alpha]$ olur, bu yüzden $\alpha$ limit değildir. Demek ki $\alpha = \beta + 1$ ve $x \in [T_\beta] \setminus [T_{\beta + 1}]$. Demek ki $F$, sayılabilir çoklukta sayılabilir kümenin birleşimidir.

   *$T_\infty \ne \emptyset$ durumu.* $(T_\infty)' = T_\infty$ olduğundan, her $s \in T_\infty$ düğümünün $T_\infty$ içinde, hiçbiri öbürünü genişletmeyen iki genişlemesi vardır. Demek ki her düğümün bir öz genişlemesi vardır ve her düğüm bir dalın başlangıç dilimidir. $[T_\infty] \subseteq F$ kümesi kapalıdır ve boş değildir. $x \in [T_\infty]$ ve $n \in \omega$ olsun. $x \restriction n$'nin iki genişlemesinden biri $x$'in başlangıç dilimi değildir. Ondan geçen bir dal, $[T_\infty]$'un $y \restriction n = x \restriction n$ olan bir $y \ne x$ noktasıdır. Demek ki $x$ yalıtılmış değildir.

   *Örnek.* $T$'nin düğümleri $0^n$ (bu, $n$ tane sıfırdır) ve $0^n 1 0^k$'dir. $0^n$ düğümünün $0^n 1$ ve $0^{n + 1}$ genişlemeleri vardır, bu yüzden $T_1$ içindedir. $0^n 1 0^k$'nin bütün genişlemeleri karşılaştırılabilirdir, bu yüzden bu düğüm $T_1$ içinde değildir. Demek ki $T_1 = \{0^n : n \in \omega\}$ ve $T_2 = \emptyset$. Küme sayılabilirdir: sıfır dizisinden ve içinde tek bir $1$ olan dizilerden oluşur.
:::

::: solution exr:dsdt-codes-of-omega
Sonsuz $\omega$ kümesinin bir tam sıralamasının tipi ancak ve ancak her elemanın yalnızca sonlu sayıda öncülü varsa $\omega$'dır. Demek ki $x \in W$ ancak ve ancak $<_x$, $\omega$'nın bir tam sıralamasıysa ve şu koşul sağlanıyorsa doğrudur:
$$ \text{her sayı için: } n \text{, öyle bir sayı vardır: } m \text{, öyle ki her sayı için: } k : \ \text{eğer } k <_x n, \text{ ise } k \le m . $$
“$<_x$ bağıntısı bir tam sıralamadır” ifadesi, sayıların bütün ikilileri ve üçlüleri hakkında bir şey söyler ve bunların her biri için $x$'in sonlu sayıda terimine bakar. Demek ki bu, kapalı bir kümedir. Sabit $n$ ve $m$ için “her $k$ için” koşulu da kapalıdır. $m$ üzerinden birleşimle $\boldsymbol{\Sigma}^0_2$, $n$ üzerinden kesişimle $\boldsymbol{\Pi}^0_3$ elde ederiz. Demek ki $W$ bir $\boldsymbol{\Pi}^0_3$ kümesidir.

$\mathrm{WO}$ kümesi bir Borel kümesi değildir. Sabit bir tipi tanımak için sayılar yeter. $<_x$'in *herhangi* bir tipten bir iyi sıralama olduğunu tanımak için gerçek sayılar üzerinde bir niceleyici gereklidir.
:::

::: solution exr:dsdt-other-first
$G(A^+)$ içinde I'in ilk hamlesi $x_0$'ın bir anlamı yoktur. $y = (x_1, x_2, x_3, \dots)$ olsun. Oynanışın geri kalanında II, $y_0, y_2, \dots$ terimlerini, I ise $y_1, y_3, \dots$ terimlerini yazar. $y \in A$ ise oyuncu II kazanır. Demek ki ilk hamleden sonra II, $G(A)$'nın birinci oyuncusunun rolündedir.

- $\tau$, I'in $G(A)$ içindeki bir kazanma stratejisiyse II, $G(A^+)$ oyununu kazanır: $x_0$'ı yok sayar ve $y_{2k} = \tau(y \restriction 2k)$ oynar.
- $\rho$, II'nin $G(A)$ içindeki bir kazanma stratejisiyse I, $G(A^+)$ oyununu kazanır: $x_0 = 0$, sonra $y_{2k + 1} = \rho(y \restriction (2k + 1))$ oynar.
- $\rho^+$, II'nin $G(A^+)$ içindeki bir kazanma stratejisiyse I, $G(A)$ oyununu $\tau(p) = \rho^+(0^\frown p)$ ile kazanır.
- $\tau^+$, I'in $G(A^+)$ içinde ilk hamlesi $c$ olan bir kazanma stratejisiyse II, $G(A)$ oyununu $\rho(p) = \tau^+(c^\frown p)$ ile kazanır.

Demek ki oyunlardan biri ancak ve ancak öbürü belirlenmişse belirlenmiştir ve onları farklı oyuncular kazanır.

Son soru için $A = \{x : x_0 = 0\}$ olsun. Oyuncu I, $G(A)$ oyununu $x_0 = 0$ ile, $G(\mathcal{N} \setminus A)$ oyununu da $x_0 = 1$ ile kazanır. Demek ki tümleyeni almak yetmez. Oyuncular rollerini de değiştirmelidir.
:::

::: solution exr:dsdt-ad-no-wellorder
Gerçek sayıların bir iyi sıralaması olduğunu varsayalım ve $\kappa$, $\mathcal{C}$ ile eşgüçlü olan en küçük ordinal olsun. Bir $P \subseteq \mathcal{C}$ mükemmel kümesi $[T]$ biçimindedir ve $T$ ağacı bir gerçek sayıyla kodlanabilir. Demek ki $\mathcal{C}$'nin bütün mükemmel alt kümelerinin bir $(P_\alpha)_{\alpha < \kappa}$ listesi vardır. Her $P_\alpha$, $\mathcal{C}$'nin birebir bir görüntüsünü kapsar, bu yüzden $\kappa$ ile eşgüçlüdür.

$\alpha < \kappa$ üzerinde özyinelemeyle $a_\alpha$, $P_\alpha$'nın verilen iyi sıralamaya göre, $\beta < \alpha$ olan bütün $a_\beta$ ve $b_\beta$'lardan farklı en küçük elemanı olsun. $b_\alpha$, $P_\alpha$'nın $a_\alpha$'dan ve $\beta < \alpha$ olan bütün $a_\beta$ ve $b_\beta$'lardan farklı en küçük elemanı olsun. Bu olanaklıdır, çünkü $\kappa$'dan az noktadan kaçınırız. $A = \{a_\alpha : \alpha < \kappa\}$ olsun. Hiçbir $b_\alpha$, $A$ içinde değildir.

Her $P_\alpha$ mükemmel kümesi $b_\alpha \notin A$ noktasını ve $a_\alpha \in A$ noktasını içerir. Demek ki ne $A$'nın ne de $\mathcal{C} \setminus A$'nın mükemmel bir alt kümesi vardır. @thm:dsdt-perfect-set-game içindeki madde 1 gereğince I'in, $A$ ve $\mathcal{C} \setminus A$ için mükemmel küme oyunlarında kazanma stratejisi yoktur. $\mathsf{AD}$ gereğince II'nin her iki oyunda da bir kazanma stratejisi vardır. Madde 2 gereğince her iki küme de sayılabilirdir. Demek ki $\mathcal{C}$ sayılabilirdir, bir çelişki.
:::

::: solution exr:dsdt-ad-choice
I, ilk hamlesinde bir $n = x_0$ sayısı oynar. Sonraki hamlelerinin bir anlamı yoktur. II'nin hamlelerinin $(x_1, x_3, x_5, \dots)$ gerçek sayısı $A_n$ içindeyse oyuncu II kazanır.

Oyuncu I'in kazanma stratejisi yoktur. $\tau$'nun böyle bir strateji olduğunu varsayalım ve $n$ onun ilk hamlesi olsun. $A_n$ kümesinin bir $y$ elemanı vardır. II, $y$'nin terimlerini oynarsa $\tau$'ya karşı kazanır, bir çelişki. $\mathsf{AD}$ gereğince II'nin bir $\rho$ kazanma stratejisi vardır. $f(n)$, I $n, 0, 0, 0, \dots$ oynadığında $\rho$'nun verdiği II hamlelerinin gerçek sayısı olsun. O zaman $f(n) \in A_n$. Bu, $f$'yi başka hiçbir seçim olmadan tanımlar.

İndisleri gerçek sayı olan bir aile için I, $x$ gerçek sayısını sonsuz sayıda hamleyle, art arda oynamalıdır. O zaman II, $x$'in yalnızca sonlu sayıda terimini bilirken cevabının ilk terimlerini vermelidir. Ayrıca I, $x$'in sonraki terimlerini II'nin cevaplarına uydurabilir. Demek ki “I'in kazanma stratejisi yoktur” adımı işlemez: I'in bir stratejisi, II oynamadan önce $x$'i belirlemez. $A_n$ kümeleri gerçek sayılardan oluşmuyorsa II, $A_n$'nin bir elemanını sayılabilir çoklukta sayıyla adlandıramaz.
:::

::: solution exr:dsdt-real-in-l
@thm:dsdt-l-wellorder gereğince $\mathcal{N} \cap \mathbf{L}$ kümesi $\Sigma^1_2$'dir. Demek ki “$x \notin \mathbf{L}$”, $x$ hakkında bir $\Pi^1_2$ önermesidir ve “$x \notin \mathbf{L}$ olan bir $x$ gerçek sayısı vardır” önermesi $\Sigma^1_3$'tür. “Her gerçek sayı $\mathbf{L}$ içindedir” cümlesi bunun değillemesidir, bu yüzden $\Pi^1_3$'tür.

ZFC'nin, bu $\varphi$ cümlesinin $\Sigma^1_2$ ya da $\Pi^1_2$ olan bir $\psi$ cümlesine denk olduğunu ispatladığını varsayalım. ZFC'nin sayılabilir geçişken bir $N$ modeli olduğunu da varsayalım. O zaman $M = \mathbf{L}^N$, ZFC'nin ve $\mathbf{V} = \mathbf{L}$'nin sayılabilir geçişken bir modelidir (@thm:cstr-minimal, @thm:gchl-choice). $M[G]$, @ex:dsdt-changes içindeki genişleme olsun. Bu, ZFC'nin bir modelidir. Demek ki $\varphi$ ile $\psi$, $M$ içinde ve $M[G]$ içinde denktir. @ex:dsdt-changes gereğince $\varphi$, $M$ içinde doğru ve $M[G]$ içinde yanlıştır. Ama $M$ ile $M[G]$'nin ordinalleri aynıdır, bu yüzden @thm:dsdt-shoenfield gereğince $\psi$ için aynı cevabı verirler. Bu bir çelişkidir.
:::

::: solution exr:dsdt-coanalytic-thin
1. $t_\delta = t_\varepsilon$ olduğunu varsayalım. Demek ki $L_\delta$ içinde ve $L_\varepsilon$ içinde aynı cümleler doğrudur. $L_\delta$'nın $\varphi$ formülünün tanımladığı elemanını, $L_\varepsilon$'un $\varphi$'nin tanımladığı elemanına gönderin. “$\varphi(v)$ olan tek bir $v$ vardır”, “$\varphi$ ile $\psi$ aynı elemanı tanımlar” ve “$\varphi$'nin elemanı, $\psi$'nin elemanının bir elemanıdır” ifadeleri cümledir. Demek ki dönüşüm iyi tanımlıdır ve $(L_\delta, \in)$'den $(L_\varepsilon, \in)$'ye bir izomorfizmadır. İzomorf geçişken kümeler eşittir. Demek ki $L_\delta = L_\varepsilon$ ve $\delta = \varepsilon$.

2. $D$'nin $\omega_1$'in altında sınırlı olduğunu varsayalım ve $\gamma < \omega_1$, $D$'nin bütün elemanlarından büyük olan en küçük ordinal olsun. $L_{\omega_2}$ aşaması, $\sigma^+$'yı ve kuvvet kümesi aksiyomu olmadan ZF aksiyomlarını sağlar ve bütün sayılabilir aşamaları, bütün gerçek sayıları ve $\omega_1$'i içerir. Demek ki $D$ kümesini doğru tanımlar. $\gamma$ ordinali $L_{\omega_2}$ içinde parametresiz tanımlanabilirdir.

   $K$, $L_{\omega_2}$'nin kendi içinde parametresiz tanımlanabilir olan bütün elemanlarının kümesi olsun. $a_1, \dots, a_n \in K$ iken “$\varphi(v, a_1, \dots, a_n)$ olan bir $v$ vardır” önermesi $L_{\omega_2}$ içinde doğruysa, böyle $v$'lerin $<_{\mathbf{L}}$'ye göre en küçüğü tanımlanabilirdir, çünkü $a_i$'ler tanımlanabilirdir. Demek ki $K$ içindedir. Tarski ve Vaught testi gereğince $K$ bir elemanter alt modeldir. Sayılabilirdir, çünkü yalnızca sayılabilir çoklukta formül vardır. @thm:gchl-condensation gereğince $\pi$ çöküşü onu, $\eta < \omega_1$ olan bir $L_\eta$ üzerine örten olarak gönderir. $\sigma^+$ cümlesi $L_\eta$ içinde doğrudur. $\varphi$'nin $L_{\omega_2}$ içinde tanımladığı bir eleman, $\varphi$'nin $L_\eta$ içinde tanımladığı elemana gider. Demek ki $L_\eta$'nın her elemanı $L_\eta$ içinde tanımlanabilirdir ve $\eta \in D$.

   $\gamma \in K$'dir. $\omega$'dan $\gamma$'ya en küçük örten fonksiyon ($\gamma > 0$ ise) ve her sayı $K$ içindedir, bu yüzden $\gamma \subseteq K$. Demek ki $\pi(\gamma) = \gamma$ ve $\gamma < \eta$. Ama $\eta \in D$ olması $\eta < \gamma$ olmasını gerektirir, bir çelişki.

3. $t \in \mathcal{C}$ olsun. $t$, bir cümlenin numarasında $1$ değerini alıyorsa bu cümleye *$t$-doğru* diyelim. Şu koşulları ele alalım:

   - (a) $t$, bir cümlenin numarası olmayan her sayıda $0$ değerini alır. $t$-doğru cümlelerin kümesi ispatlar altında kapalıdır ve her $\varphi$ cümlesi için $\varphi$ ile $\neg \varphi$'den yalnız birini içerir. $\sigma^+$'yı ve genişleme aksiyomunu içerir;
   - (b) her $\varphi(v)$ formülü için “$\varphi(v)$ olan bir $v$ varsa, $\varphi(v)$ olan $v$'ler arasında $\vartheta$'ya göre en küçük olan tek bir $v$ vardır” cümlesi $t$-doğrudur.

   $t$ bunları sağlasın. “$\varphi(v)$ olan tek bir $v$ vardır” cümlesinin $t$-doğru olduğu $\varphi(v)$ formüllerini alın. “Aynı elemanı tanımlarlar” cümlesi $t$-doğruysa bunlardan ikisine eşit deyin ve her sınıftan numarası en küçük olan formülü alın. “$\varphi$'nin elemanı, $\psi$'nin elemanının bir elemanıdır” cümlesi $t$-doğruysa $\varphi \mathrel{E} \psi$ olsun. Bu, bir $H_t$ yapısı verir. Tanım kümesi sonsuzdur, çünkü her doğal sayı tanımlanabilirdir. Tanım kümesini numaralarız ve $\omega$ üzerinde $t$'ye göre aritmetik olan bir yapı elde ederiz. Formüller üzerinde tümevarımla, bazı elemanlar hakkındaki bir önerme $H_t$ içinde ancak ve ancak onların tanımlarından söz eden cümle $t$-doğruysa doğrudur. “Vardır” adımında (b) koşulu tanımlanabilir bir örnek verir. Demek ki $H_t$ içinde doğru olan cümleler $t$-doğru olanlardır ve $H_t$'nin her elemanı $H_t$ içinde tanımlanabilirdir.

   İddiamız şudur: $t \in A$ ancak ve ancak (a), (b) ve şu koşul sağlanıyorsa doğrudur:
   - (c) $H_t$ iyi temellidir.

   $\delta \in D$ ile $t = t_\delta$ olsun. O zaman (a) sağlanır. (b) koşulu sağlanır, çünkü $<_{\mathbf{L}}$, $L_\delta$'yı iyi sıralar ve $\vartheta$ onu orada tanımlar. Ayrıca $H_t$, $L_\delta$'ya izomorftur, bu yüzden iyi temellidir. Tersine, (a), (b) ve (c) sağlanıyorsa $H_t$'nin çöküşü, içinde $\sigma$'nın doğru olduğu geçişken bir kümedir. @thm:cstr-recognition gereğince bu küme, en az bir $\delta$ için $L_\delta$'dır. Sayılabilirdir, bu yüzden $\delta < \omega_1$. Elemanlarının her biri tanımlanabilirdir ve $\sigma^+$ onun içinde doğrudur. Demek ki $\delta \in D$ ve $t = t_\delta$.

   (a) ve (b) koşulları aritmetiktir. (c) koşulu, her $w$ gerçek sayısı için $w(n + 1) \mathrel{E} w(n)$ yanlış olacak şekilde bir $n$ olduğunu söyler. Demek ki $A$, $\Pi^1_1$'dir.

4. Bir mükemmel küme sayılamazdır. Her $\beta < \omega_1$ için $\delta < \beta$ olan yalnızca sayılabilir çoklukta $t_\delta$ vardır. Demek ki $t_\delta \in P$ olan $\delta$ ordinalleri $\omega_1$'in altında sınırlı değildir. $x$, $<_x$'in $\omega$'nın bir tam sıralaması olduğu bir gerçek sayı olsun. İddiamız şudur: $x \in \mathrm{WO}$ ancak ve ancak bir $t \in P$ ve bir $h$ gerçek sayısı şu özelliğe sahipse doğrudur: $h$, $\omega$'yı $H_t$'nin ordinallerinin içine gönderir ve $m <_x n$ olması $h(m) \mathrel{E} h(n)$ olmasını gerektirir.

   Böyle $t$ ve $h$ var olsun. $t \in A$ olduğundan $H_t$ yapısı iyi temellidir. Demek ki $<_x$'in sonsuz azalan bir dizisi yoktur. Tersine, $x \in \mathrm{WO}$ olsun ve $\varepsilon < \omega_1$, $<_x$'in tipi olsun. $\delta > \varepsilon$ olan bir $t_\delta \in P$ vardır. $L_\delta$'nın ordinalleri $\xi < \delta$ olanlardır. Demek ki $<_x$'ten $\varepsilon$'a olan izomorfizma, $H_t$'nin ordinallerinin içine bir $h$ dönüşümü verir.

   $P$ kümesi kapalıdır ve öbür koşullar $x$, $t$ ve $h$'ye göre aritmetiktir. Demek ki $\mathrm{WO}$ analitik olurdu. Bu, @prop:dsdt-wo ile çelişir. Demek ki $A$'nın mükemmel bir alt kümesi yoktur ve madde 1 ve 2 gereğince sayılamazdır.
:::

::: solution exr:dsdt-covering-game
1. Temel kümelerin sonlu birleşimlerini numaralarız. Oyuncu I herhangi bir sayı oynar ve bu sayının çift ya da tek oluşu biti verir. Oyuncu II, $O_n$'nin numarasını oynar. Bu numaralı küme izin verilenden büyükse kaybeder. Demek ki I, belli bir $B \subseteq \mathcal{N}$ kümesi üzerinde kazanır ve bu, bir $G(B)$ oyunudur.

2. $\rho$, II'nin bir kazanma stratejisi olsun. $n + 1$ bitlik bir $s$ dizisi için $O_s$, I $s$'nin bitlerini oynadıktan sonra $\rho$'nun $n$ numaralı hamledeki cevabı olsun. $O$, $s \ne \emptyset$ için bütün $O_s$'lerin birleşimi olsun. Bu küme açıktır ve uzunluğu $n + 1$ olan $2^{n + 1}$ dizi vardır. Demek ki şu sağlanır:
   $$ \mu(O) \le \sum_{n = 0}^{\infty} 2^{n + 1} \cdot \frac{\varepsilon}{4^{n + 1}} = \sum_{n = 0}^{\infty} \frac{\varepsilon}{2^{n + 1}} = \varepsilon . $$
   $x \in A$ olsun. I, $x$'in bitlerini oynarsa II, $\rho$ ile kazanır. Demek ki en az bir $n$ için $x \in O_{x \restriction (n + 1)}$. Demek ki $A \subseteq O$ ve $\mu^*(A) \le \varepsilon$.

3. $\tau$, I'in bir kazanma stratejisi olsun. $Z$, $\tau$'ya uyan ve II'nin bütün hamlelerinin izinli olduğu oynanışların bütün $x \in \mathcal{C}$ sonuçlarının kümesi olsun. O zaman $Z \subseteq A$. II'nin hamlelerinin listesi olan öyle bir $y$ gerçek sayısı varsa ki bütün bu hamleler izinlidir ve $\tau$ onlara $x$'in bitleriyle cevap verir, o zaman $x \in Z$ olur. İzinli hamlelerin kümesi bir gerçek sayıda kodlanabilir. Demek ki @prop:dsdt-closure gereğince $Z$ analitiktir.

   $Z$'nin sıfır ölçülü bir küme olduğunu varsayalım. O zaman $Z$, $\mu(V) \le \varepsilon / 4$ olan bir $V$ açık kümesinin içindedir. $V$'yi ayrık $[s_0], [s_1], \dots$ temel kümelerinin birleşimi olarak yazın. Ölçülerinin toplamı $\mu(V)$'dir. Her $n \ge 0$ için öyle bir $k_n$ vardır ki indisi $k_n$ ya da daha büyük olan kümelerin toplam ölçüsü en çok $\varepsilon / 4^{n + 1}$'dir; burada $k_0 = 0$ ve $k_n < k_{n + 1}$. II, $n$ numaralı hamlesinde $k_n \le i < k_{n + 1}$ olan $[s_i]$'lerin $O_n$ birleşimini oynasın. Bu izinlidir ve $V = \bigcup_n O_n$. I, $\tau$'ya uysun. $x$ sonucu $Z \subseteq V$ içindedir, bu yüzden II kazanır. Bu bir çelişkidir. ($V$ yalnızca sonlu sayıda temel kümenin birleşimiyse II önce hepsini, sonra da boş kümeyi oynar.)

4. Her $n \ge 1$ için $\mu(V_n) \le \mu^*(A) + 1/n$ olan bir $V_n \supseteq A$ açık kümesi seçin. Açık kümeler gerçek sayılarla kodlanır, bu yüzden @exr:dsdt-ad-choice bu seçimlere izin verir. $B = \bigcap_n V_n$ olsun. O zaman $B \supseteq A$, $\mu(B) = \mu^*(A)$ olan bir Borel kümesidir.

   Her $B' \supseteq A$ Borel kümesi $\mu(B') \ge \mu^*(A)$ eşitsizliğini sağlar, çünkü $B'$'yü ölçüsü neredeyse aynı olan açık kümelerle örtebiliriz. Demek ki $B$, @lem:dsdt-envelope içindeki gibi, sıfır ölçülü kümeler için $A$'nın bir zarfıdır. Onu Zorn lemması olmadan bulduk. Demek ki $\mathsf{AD}$ altında @thm:dsdt-baire-property için verilen ispat ölçü için de işler ve analitik kümeler ölçülebilirdir.

   $Z \subseteq B \setminus A$'nın analitik olduğunu ve sıfır ölçülü bir küme olmadığını varsayalım. O zaman $Z$ ölçülebilirdir ve $\mu(C) > 0$ olan bir $C$ Borel kümesini kapsar. $B \setminus C$ Borel kümesi $A$'yı kapsar ve ölçüsü $\mu^*(A)$'dan küçüktür, bir çelişki.

   Şimdi $B \setminus A$ kümesi ve herhangi bir rasyonel $\varepsilon > 0$ için örtme oyununu ele alalım. Madde 3 gereğince I'in kazanma stratejisi yoktur. $\mathsf{AD}$ gereğince II'nin bir kazanma stratejisi vardır ve madde 2 gereğince $\mu^*(B \setminus A) \le \varepsilon$. Demek ki $B \setminus A$ sıfır ölçülü bir kümedir ve $A$ ölçülebilirdir.
:::

::: solution exr:dsdt-delta-two
1. Boş konum $S$ içindedir, çünkü $G(A)$ belirlenmiş değildir. $S$'nin bir elemanının her başlangıç dilimi $S$ içindedir. $p \in S$ olsun ve hamle sırası I'de olsun. I'in en az bir $m$ için $G(A, p^\frown m)$ içinde bir kazanma stratejisi olsaydı, $G(A, p)$ içinde de olurdu. II'nin bütün $m$ için $G(A, p^\frown m)$ içinde bir kazanma stratejisi olsaydı, $G(A, p)$ içinde de olurdu. Her ikisi de yanlıştır. Demek ki en az bir $m$ için $G(A, p^\frown m)$ oyunu belirlenmiş değildir ve $p^\frown m \in S$. $p^\frown m \notin S$ ise $p^\frown m$ konumundaki oyun belirlenmiştir ve onu I kazanmaz. Demek ki II kazanır. Aynı yolla, $p \in S$ konumunda hamle sırası II'deyse ve $p^\frown m \notin S$ ise $p^\frown m$ konumunda I kazanır.

2. $[S]$ kümesi $\mathcal{N}$ içinde kapalıdır ve boş değildir, dolayısıyla bir tam metrik uzaydır. $A$, $\boldsymbol{\Delta}^0_2$ olduğundan hem $A$ hem de tümleyeni kapalı kümelerin sayılabilir birleşimleridir. Demek ki $[S]$, her biri $A$'nın ya da $A$'nın tümleyeninin içinde olan kapalı kümelerin sayılabilir bir birleşimidir. @thm:baire-category gereğince bunlardan biri $[S]$'nin boş olmayan açık bir alt kümesini kapsar. Bu alt küme, en az bir $p \in S$ için $[S] \cap [p]$'yi kapsar.

3. Konum $S$ içindeyken ve hamle sırası I'deyken I, $p'^\frown m \in S$ olan en küçük $m$'yi oynar. Oynanış sonsuza kadar $S$ içinde kalırsa sonuç $[S] \cap [p] \subseteq A$ içindedir ve I kazanır. II, $S$'den çıkan bir hamle yaparsa, adım 1 gereğince yeni $q$ konumunda I'in bir kazanma stratejisi vardır. O andan sonra I bu stratejiyi kullanır. (Yalnızca sayılabilir çoklukta $q$ konumu vardır. Oyundan önce her biri için bir kazanma stratejisi seçeriz.) Demek ki I, $G(A, p)$ oyununu kazanır. Ama $p \in S$, bu oyunun belirlenmiş olmadığını söyler.

4. $[S] \cap [p] \cap A = \emptyset$ ise, roller değiştirilerek aynı akıl yürütmeyle II, $G(A, p)$ oyununu kazanır. Demek ki adım 2'nin her iki durumu da olanaksızdır ve $G(A)$ belirlenmiştir.

   Bir $\boldsymbol{\Sigma}^0_2$ kümesi $A$ için tümleyen yalnızca açık kümelerin sayılabilir bir kesişimidir ve adım 2 işlemez. Örneğin $[S]$, $\mathcal{C}$ olabilir ve $A \cap [S]$, sonlu sayıda bir içeren dizilerin kümesi olabilir. O zaman hiçbir $[S] \cap [p]$, $A$'nın içinde ya da tümleyeninin içinde değildir. $\boldsymbol{\Sigma}^0_2$ kümeleri için ispat, sonluötesi uzunlukta bir özyinelemeyle ağaçtan daha fazla konum çıkarır.
:::

::: solution exr:dsdt-ones-program
`OnesWinner(n, m, 0)` fonksiyonu kazananı verir. I'in kazandığı, $1 \le n \le 20$ olan $n$ uzunlukları şunlardır:

| $m$ | $n$ |
| --- | --- |
| $1$ | bütün $n$ |
| $2$ | bütün tek $n$ |
| $3$ | $1, 5, 7, 11, 13, 17, 19$ |
| $4$ | $1, 7, 9, 15, 17$ |
| $5$ | $1, 9, 11, 19$ |
| $6$ | $1, 11, 13$ |
| $7$ | $1, 13, 15$ |
| $8$ | $1, 15, 17$ |

*Kural.* $m \ge 2$ olsun. Oyuncu I ancak ve ancak $n = 2k + 1$ tekse ve $m$, $k$'yi ya da $k + 1$'i bölüyorsa kazanır.

*Tek uzunluk.* $n = 2k + 1$ olsun. $m$, $b \in \{0, 1\}$ ile $k + b$'yi bölüyorsa I önce $b$ yazar, sonra karşıt bitlerle cevap verir. $k + b$ tane bir vardır ve I kazanır. $m$ ne $k$'yi ne de $k + 1$'i bölüyorsa II karşıt bitlerle cevap verir. $2k$ bitten sonra $k$ tane bir, sonunda da $k$ ya da $k + 1$ tane bir vardır. Demek ki II kazanır.

*Çift uzunluk.* $n = 2k \ge 2$ olsun. $m$, $k$'yi bölmüyorsa II her zaman karşıt bitle cevap verir ve $k$ tane bir vardır. $m$, $k$'yi bölüyorsa II ilk $k - 1$ ikilide karşıt bitlerle cevap verir ve I'in son bitini kopyalar. $k - 1$ ya da $k + 1$ tane bir vardır. $m \ge 2$ olduğundan bu sayıların hiçbiri $m$ ile bölünmez. Demek ki II kazanır.

Paketin testi, bütün $m \le 8$, bütün $n \le 20$ ve bütün kalanlar için bu kuralı programla karşılaştırır.
:::

::: solution exr:dsdt-lean
```lean
import Mathlib

/-- A finite game tree. At a leaf, `true` means that player I wins. -/
inductive GameTree
  | leaf (win : Bool)
  | node (n : Nat) (next : Fin (n + 1) → GameTree)

namespace GameTree

/-- Player I can force a win. The first argument says if I is to move. -/
def WinsI : Bool → GameTree → Prop
  | _, leaf w => w = true
  | true, node _ next => ∃ m, WinsI false (next m)
  | false, node _ next => ∀ m, WinsI true (next m)

/-- Player II can force a win. -/
def WinsII : Bool → GameTree → Prop
  | _, leaf w => w = false
  | true, node _ next => ∀ m, WinsII false (next m)
  | false, node _ next => ∃ m, WinsII true (next m)

theorem not_winsI (t : GameTree) : ∀ b, ¬ WinsI b t ↔ WinsII b t := by
  induction t with
  | leaf w => intro b; cases b <;> simp [WinsI, WinsII]
  | node n next ih => intro b; cases b <;> simp [WinsI, WinsII, ih]

/-- Exactly one of the two players can force a win. -/
theorem determined (b : Bool) (t : GameTree) :
    (WinsI b t ∨ WinsII b t) ∧ ¬ (WinsI b t ∧ WinsII b t) := by
  rw [← not_winsI t b]
  exact ⟨Classical.em _, fun h => h.2 h.1⟩

end GameTree
```

`Fin (n + 1)` tipinin en az bir elemanı vardır, bu yüzden her düğümün bir sonraki ağacı vardır. `WinsI` ve `WinsII` fonksiyonlarının ilk argümanı, hamle sırasının oyuncu I'de olup olmadığını söyler. Ağaç üzerinde tümevarımla, “I kazanmayı garantileyemez” ile “II kazanmayı garantileyebilir” aynı önermedir. “En az bir hamle için sağlanır” ifadesinin değillemesi “hiçbir hamle için sağlanmaz” ifadesidir ve tümevarım hipotezi sonraki ağaçları ele alır. Sonra üçüncü hâlin olmazlığı ilkesi iddiayı verir.

Oynanış sonlu bir ağaçtan çıktığında kazananın bilindiği sonsuz bir oyunu ele alalım. I'in kazandığı oynanışların kümesi açık ve kapalıdır. O zaman @thm:dsdt-gale-stewart için verilen ispatta bütün ranklar sonludur ve $W_\alpha$ kümeleri için özyineleme, ağaç üzerindeki özyinelemedir.
:::
