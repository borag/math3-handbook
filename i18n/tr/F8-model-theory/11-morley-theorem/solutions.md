---
title: "Çözümler"
source: content/F8-model-theory/11-morley-theorem/solutions.md
source_hash: "69f928cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:mcat-opening

1. Üç sınıfın üçünün de büyüklüğü $\aleph_0$ olduğundan $I(T, \aleph_0) = 1$ olur. $\aleph_1$ büyüklüğünde her sınıfın büyüklüğü $\aleph_0$ ya da $\aleph_1$'dir ve en az birinin büyüklüğü $\aleph_1$'dir. Büyüklüğü $\aleph_1$ olan sınıfların sayısı $1$, $2$ ya da $3$'tür. Demek ki $I(T, \aleph_1) = 3$ olur.
2. Boyutları $1, 2, 3, \dots$ ve $\aleph_0$ olan uzayların hepsinin $\aleph_0$ elemanı vardır. $\aleph_1$ elemanı olan bir uzayın $\aleph_1$ elemanlı bir tabanı vardır.
3. Birincisi ve üçüncüsü. Adım 2 ve 4 yalnızca $T$'nin ω-kararlı olduğunu ve Vaught çifti olmadığını kullanır.
:::

::: answer chk:mcat-ehrenfeucht-mostowski

1. $\mathcal{L}$'nin formülleri için $\langle X \rangle$ kümesi, bir tanık olduğunda her zaman bir tanık içerir, dolayısıyla $\mathcal{L}$ dili için bir elemanter alt yapıdır. Yeni fonksiyonları içeren bir formül için tanık veren bir fonksiyon yoktur. Demek ki $\langle X \rangle$ daha büyük dil için bir elemanter alt yapı olmayabilir.
2. @thm:mcat-ehrenfeucht-mostowski teoreminin 2. maddesi gereğince büyüklüğü $\aleph_1$'dir.
3. Sonlu bir $j$ ordinalinin yeri “$j$'ye eşit”tir. Sonsuz bir ordinal $X$'in bütün elemanlarının üstündedir ve yeri $\infty$'dur. Demek ki $\aleph_0$ yer vardır. “$x$'in hemen altında” yeri ortaya çıkmaz.
4. $x \geq j_k$ olan en küçük $x \in X$ elemanı için. Bu eleman, $j_k$'nin içinde bulunduğu boşluğa bir ad verir. En küçük elemanlar olmadan bir boşluk bir kesimdir ve sayılabilir bir kümenin $2^{\aleph_0}$ kesimi olabilir.
:::

::: answer chk:mcat-omega-stable

1. Gerçekleyenler $\kappa$ büyüklüğünde bir modele sığmalıdır. $\aleph_1 \leq \kappa$ olduğunu biliyoruz, ama $2^{\aleph_0} \leq \kappa$ olduğunu bilmiyoruz.
2. Hayır. @ex:mcat-not-stable örneğindeki gibi, asal sayıların her $P$ kümesi için $\emptyset$ üzerinde, her $p$ asalı için $p$'nin $x$'i bölüp bölmediğini söyleyen bir tip vardır. Demek ki $S_1(\emptyset)$ sayılamazdır ve teori ω-kararlı değildir.
3. Üçüncü adım. Model büyürken bir sonsuz sınıf aynı kalabilir.
:::

::: answer chk:mcat-prime

1. $A$ kümesinin kendisi. @thm:morr-dimension-model gereğince bir kümenin her sonsuz alt kümesi bir elemanter alt yapıdır. Demek ki bir $f \colon A \to N$ kısmi elemanter dönüşümü zaten $A$'nın bir elemanter gömmesidir.
2. $a_\alpha$'nın görüntüsünü seçerken $f_\alpha$ dönüşümü $A_\alpha$ üzerinde zaten tanımlıdır. Yeni dönüşüm, $a_\alpha$'yı daha önceki $a_\beta$ elemanlarıyla birlikte içeren formülleri korumalıdır. Demek ki görüntünün $f_\alpha(A_\alpha)$'nın tamamı üzerindeki tipi doğru tip olmalıdır.
3. $\kappa$'dan az elemanı olan bir $B \subseteq M$ kümesi, $\alpha < \kappa$ olan bir $M_\alpha$ içinde bulunmalıdır. $\kappa = \aleph_\omega$ için sayılabilir bir $B$ kümesinin $\aleph_0, \aleph_1, \aleph_2, \dots$ adımlarında giren elemanları olabilir ve o zaman $B$ hiçbir $M_\alpha$ içinde değildir.
:::

::: answer chk:mcat-vaughtian

1. $\varphi(\mathfrak{M})$'nin $k$ elemanı varsa “$\varphi$'nin tam olarak $k$ çözümü vardır”, $\mathfrak{M}$ içinde ve dolayısıyla $\mathfrak{N}$ içinde doğru olan bir $\mathcal{L}(M)$-cümlesidir. $\varphi(\mathfrak{M}) \subseteq \varphi(\mathfrak{N})$ olduğundan kümeler eşittir.
2. $\mathfrak{M}$'nin $\aleph_0$ büyüklüğünde $\aleph_0$ sınıfı olsun, $\mathfrak{N}$, $\mathfrak{M}$'ye $\aleph_0$ büyüklüğünde bir sınıf daha eklenerek elde edilsin ve $\varphi(x)$, $a \in M$ olmak üzere $x \mathrel{E} a$ olsun. @exr:mcat-which-pairs alıştırmasının çözümü $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olduğunu gösterir.
3. Madde 1, $N'$'nün verilen her sıralısının tipini taşıyan bir sıralıyı $M'$ içine koyar. Öbür yön, $\mathfrak{M}' \preccurlyeq \mathfrak{N}'$ olduğundan geçerlidir.
4. $\omega_1$ adımdan sonraki birleşim sayılamazdır, dolayısıyla sayılabilir $\mathfrak{M}$ modeline izomorf değildir. O zaman çiftin bir kopyasını onun üstüne koyamayız.
:::

::: answer chk:mcat-stretch

1. $\varphi(x) \wedge \neg (x \neq m)$ formülünün en çok bir çözümü vardır, dolayısıyla büyük değildir.
2. Sayılabilir bir modelde hiçbir formül büyük değildir, dolayısıyla başlanacak bir yer yoktur. Lemma her sayılabilir $\mathfrak{M}$ için yanlıştır bile: $m \in M$ için $x \neq m$ formüllerinden oluşan sayılabilir küme her has genişlemede gerçeklenir, $\mathfrak{M}$ içinde ise gerçeklenmez.
3. Bir izomorfizma sayılabilir $\varphi(\mathfrak{K})$ kümesini, aynı formülün başka parametrelerle tanımladığı bir kümeye götürür. Bu parametreleri bilmiyoruz. Demek ki karşılaştırma ancak hiçbir parametre seçimi sayılabilir sonsuz bir küme vermiyorsa işler.
:::

::: answer chk:mcat-strongly-minimal

1. $y \neq 0$ için $y$ ve $2y$ olmak üzere iki çözüm, $y = 0$ için bir çözüm vardır. Küme hiçbir zaman sonsuz değildir, dolayısıyla $n$ en az $2$ olmalıdır ve $n = 2$ bu özelliği taşır.
2. $T$'nin ω-kararlı olması asal modeli ve aralarından en küçüğünü seçtiğimiz rankları ve dereceleri verir. Vaught çifti olmaması, bir ayrılmayı $\mathfrak{N}$'den $\mathfrak{M}_0$'a taşıyan $n$ sayısını verir.
3. $20$'nin üstünde duran dört eleman: $10$, $12$, $30$ ve $32$.
:::

::: answer chk:mcat-theorem

1. Madde 1 bunu doğrudan kullanır. Madde 2, 1. maddeyi iki kez kullanır: $\mathfrak{M}$'nin $A$ üzerinde kurulmuş olduğunu görmek için ve $G$'nin örten olduğunu görmek için. Madde 3, 1. maddeyi bir kez kullanır. Ayrıca $\varphi(x, a)$ formülü, bunu kullanan @prop:mcat-minimal-formula önermesinden gelir.
2. İki model birbirinin içine elemanter olarak gömülebilir ve yine de izomorf olmayabilir. Örneğin $\mathbb{R}$ ve $\mathbb{R} \setminus \{0\}$ sıralamaları yoğundur ve uç noktasızdır. Her biri öbürünün içine gömülür ve bütün gömmeler elemanterdir. Ama $\mathbb{R}$'de boş olmayan her sınırlı kümenin bir en küçük üst sınırı vardır, $\mathbb{R} \setminus \{0\}$'da ise negatif sayılar kümesinin yoktur.
3. Teorem gereğince izomorfturlar. Kümeler eşit olamaz, çünkü o zaman $\mathfrak{M}$, $\mathfrak{N}$'nin $D(\mathfrak{N}, a')$'nü ve $a'$'nü içeren bir has elemanter alt yapısı olurdu; bu, @lem:mcat-dimension-decides lemmasının 1. maddesine aykırıdır.
:::

::: answer chk:mcat-beyond

1. Bütün sonsuz büyüklüklerde. Tek bir sayılabilir modeli olduğundan $\aleph_0$'da kategoriktir.
2. Hayır. @thm:mcat-one-or-all gereğince sayılabilir modellerin sayısı $1$ ya da $\aleph_0$ olurdu.
3. Boyutu $d \geq 1$ olan bir uzayın büyüklüğü ancak ve ancak $d \leq \aleph_1$ ise $\aleph_1$'dir. Demek ki boyutlar $1, 2, 3, \dots, \aleph_0, \aleph_1$'dir ve $\aleph_0$ uzay vardır. Bu bir çelişki değildir, çünkü dilin büyüklüğü $\aleph_1$'dir ve teorem $\lvert \mathcal{L} \rvert$'nin üstündeki büyüklüklerden söz eder.
:::

## Alıştırmalar

::: solution exr:mcat-which-pairs

1. *Hayır.* Bir $M$ kümesinin tek değişkenli sonsuz bir tanımlanabilir alt kümesi sonlu tümleyenlidir, dolayısıyla her yeni eleman onun içindedir. Bütün değişken sayıları için @thm:mcat-baldwin-lachlan teoremini kullanın: teori her sayılamaz büyüklükte kategoriktir, dolayısıyla Vaught çifti yoktur.
2. *Evet.* $\mathfrak{M}$, $x < 1$ olan rasyonel sayılar ve $\mathfrak{N} = \mathbb{Q}$ olsun. İkisi de uç noktasız yoğun sıralamadır ve bu teoride niceleyici eleme vardır, dolayısıyla $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur. $x < 0$ formülü ikisinde de aynı sonsuz kümeyi tanımlar.
3. *Evet.* $\mathfrak{M}$'nin $\aleph_0$ büyüklüğünde $\aleph_0$ sınıfı olsun, $\mathfrak{N}$'nin de böyle bir $C$ sınıfı daha olsun. Tarski ile Vaught'un testini kullanırız. $b$ $M$ içinde ve $c \in C$ olmak üzere $\mathfrak{N} \models \psi(c, b)$ olsun. $C'$, $\mathfrak{M}$'nin, $b$'nin hiçbir bileşenini içermeyen bir sınıfı olsun. $N$'nin, $C$ ile $C'$'nün yerlerini değiştiren ve öbür bütün noktaları sabit bırakan bir permütasyonu, $b$'yi sabit bırakan bir otomorfizmadır. $c$'yi $M$ içine götürür ve görüntü $\psi(x, b)$'yi sağlar. Demek ki $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olur. $a \in M$ için $x \mathrel{E} a$ formülü ikisinde de aynı sonsuz kümeyi tanımlar.
4. *Hayır*, çünkü $\operatorname{ACF}_0$ her sayılamaz büyüklükte kategoriktir (@cor:mcat-no-pair).
5. *Hayır*, aynı nedenle (@ex:mcat-group-four).
:::

::: solution exr:mcat-two-classes-count

1. Bir modeli sınıfların $\lambda \leq \mu$ büyüklükleri belirler ve büyüklüğü $\mu$'dür. $\aleph_1$ için ikililer $(\aleph_0, \aleph_1)$ ve $(\aleph_1, \aleph_1)$'dir. $\aleph_3$ için $(\aleph_0, \aleph_3)$, $(\aleph_1, \aleph_3)$, $(\aleph_2, \aleph_3)$ ve $(\aleph_3, \aleph_3)$'tür.
2. Üç büyüklük, artan sırada, $(\aleph_0, \aleph_0, \aleph_1)$, $(\aleph_0, \aleph_1, \aleph_1)$ ya da $(\aleph_1, \aleph_1, \aleph_1)$'dir. Demek ki üç model vardır.
:::

::: solution exr:mcat-two-sides
Uç noktasız yoğun doğrusal sıralamaların teorisi Cantor'un teoremi gereğince $\aleph_0$-kategoriktir. ω-kararlı değildir, dolayısıyla @thm:mcat-omega-stable gereğince hiçbir sayılamaz büyüklükte kategorik değildir. İki sonsuz sınıfın teorisi ikinci bir örnektir.

$\operatorname{ACF}_0$ teorisi her sayılamaz $\kappa$ için $\kappa$-kategoriktir. $\aleph_0$-kategorik değildir, çünkü $\mathbb{Q}$'nun ve $\mathbb{Q}(t)$'nin cebirsel kapanışları sayılabilirdir ve aşkınlık dereceleri $0$ ve $1$'dir.

Son soruyu Morley teoremi, yani @thm:mcat-morley cevaplar.
:::

::: solution exr:mcat-vector-prime
*$\mathbb{Q}$ üzerinde.* $A$'nın bir $v \neq 0$ vektörü içerdiğini varsayalım. O zaman $A$'nın $W$ gereni sonsuzdur ve kendi cebirsel kapanışıdır. Demek ki $W$ bir elemanter alt yapının evrenidir (@thm:morr-dimension-model, 3. madde). $W$'nin her elemanı, bir terimin $A$'nın $b$ elemanlarındaki $t(b)$ değeridir. Demek ki $A$ üzerindeki ve daha büyük her küme üzerindeki tipini $x = t(b)$ yalıtır. $W \setminus A$'nın elemanlarını herhangi bir sırada listelersek $W$'nin $A$ üzerinde kurulmuş olduğunu görürüz. Demek ki $W$, $A$ üzerindeki asal modeldir.

$A \subseteq \{0\}$ ise herhangi bir $v \neq 0$ seçin. Doğrusal bir otomorfizma gereğince sıfırdan farklı bütün vektörlerin $\emptyset$ üzerindeki tipi aynıdır. Demek ki $x \neq 0$ formülü $v$'nin tipini yalıtır. O zaman $\mathbb{Q} v$, $A$ üzerinde kurulmuştur: önce $v$, sonra $v$'nin katları. Asal model, boyutu $1$ olan bir uzaydır.

*$\mathbb{F}_2$ üzerinde.* $A$ sonsuzsa gereni sonsuzdur ve önceki gibi asal modeldir. $A$ sonluysa gereni sonludur ve bir model değildir. $W$, $A$'yı içeren ve boyutu $\aleph_0$ olan bir uzay olsun ve elemanlarını $w_0, w_1, \dots$ olarak listeleyin. $w_i$'nin sonlu $A \cup \{w_j : j < i\}$ kümesi üzerindeki tipi yalıtılmıştır. $U$ bu kümenin sonlu gereni olsun. $w_i \in U$ ise bir terim kullanın. Değilse “her $u \in U$ için $x \neq u$” formülünü kullanın, çünkü $U$ dışındaki bütün vektörlerin $U$ üzerindeki tipi aynıdır. Demek ki $W$, $A$ üzerinde kurulmuştur ve asal modelin boyutu $\aleph_0$'dır.
:::

::: solution exr:mcat-skolem-rationals

1. Skolem aksiyomu yalnızca, $x < y$ olan bir $y$ varsa $x < f(x)$ olmasını ister. $f(x) = x + 1$ için bu geçerlidir. $g(x) = 2x$ dönüşümü $(\mathbb{Q}, <)$'nun bir otomorfizmasıdır. $f$'nin grafiği parametresiz tanımlanabilir olsaydı $g$ grafiği kendisine götürürdü ve bütün $x$'ler için $g(f(x)) = f(g(x))$ olurdu. Ama $g(f(x)) = 2x + 2$ ve $f(g(x)) = 2x + 1$'dir.
2. $\varphi(x, y) = (y = y)$ formülü için her eleman bir tanıktır. Demek ki her $h \colon \mathbb{Q} \to \mathbb{Q}$ fonksiyonu onun için bir Skolem fonksiyonudur. $x \in S$ için $h(x) = 0$, $x \notin S$ için $h(x) = 1$ olsun. O zaman $h(x) = 0$ formülü $S$'yi $0$ parametresiyle tanımlar. Öbür formüller için olan fonksiyonlar izin verilen herhangi bir yolla seçilebilir. Demek ki $(\mathbb{Q}, <)$'nun, $S$'nin tanımlanabilir olduğu bir Skolem zenginleştirmesi vardır. $(\mathbb{Q}, <)$'nun kendisinde yalnızca aralıkların ve noktaların sonlu birleşimleri tanımlanabilir.
:::

::: solution exr:mcat-continuum-types
$(a_r)_{r \in \mathbb{R}}$, $\mathfrak{M}$'yi üreten dizi olsun. $x_1 < x_2$ formülü bütün $m < n$ için $(b_m, b_n)$ hakkında doğrudur. Demek ki @thm:cpct-indiscernibles gereğince bütün $r < s$ için $a_r < a_s$ olur. $A = \{a_q : q \in \mathbb{Q}\}$ olsun; bu sayılabilir bir kümedir. $r < s$ olan iki gerçek sayı için $r < q < s$ olan bir $q$ rasyonel sayısı vardır. $x < a_q$ formülü $a_r$ hakkında doğru, $a_s$ hakkında yanlıştır. Demek ki $r \in \mathbb{R}$ olan $a_r$ elemanlarının $A$ üzerinde $2^{\aleph_0}$ farklı tipi vardır. Sayılabilir bir dilde sayılabilir bir küme üzerinde $2^{\aleph_0}$'dan çok tip yoktur.

Çelişki yoktur, çünkü $(\mathbb{R}, <)$ bir iyi sıralama değildir. Örneğin $q > \sqrt{2}$ rasyonel sayılarının kümesinin en küçük elemanı yoktur, dolayısıyla $a_{\sqrt{2}}$'nin, $A$'nın bir elemanıyla adlandırılan bir yeri yoktur.
:::

::: solution exr:mcat-definable-size

1. $\varphi(x, b)$, $\mathfrak{M}$ içinde sonsuz bir $X$ kümesi tanımlasın ve $\lvert X \rvert < \lvert M \rvert$ olduğunu varsayalım. @thm:mstr-downward gereğince, $b$'nin bileşenlerini ve $X$'in bütün elemanlarının bileşenlerini içeren ve en çok $\lvert X \rvert + \aleph_0 < \lvert M \rvert$ elemanı olan bir $\mathfrak{M}_1 \preccurlyeq \mathfrak{M}$ vardır. Demek ki $M_1 \neq M$ ve $\varphi(\mathfrak{M}_1, b) = X = \varphi(\mathfrak{M}, b)$ olur. Bu bir Vaught çiftidir. @cor:mcat-no-pair gereğince böyle bir çift yoktur; bu bir çelişkidir.
2. $T$'nin bir Vaught çifti olsaydı @thm:mcat-two-cardinal gereğince sayılabilir sonsuz bir tanımlanabilir kümesi olan $\aleph_1$ büyüklüğünde bir model olurdu. Bu, varsayıma aykırıdır. Demek ki $T$ ω-kararlıdır ve Vaught çifti yoktur; @thm:mcat-baldwin-lachlan gereğince her sayılamaz $\lambda$ için $\lambda$-kategoriktir.
:::

::: solution exr:mcat-indiscernible-prime
*Bağımsızlık.* $a_i$'lerin cebirsel bağımsız olmadığını varsayalım. $n \geq 1$, $\mathbb{Q}[X_1, \dots, X_n]$ içindeki bir $h \neq 0$ polinomu bazı $i_1 < \dots < i_n$ için $h(a_{i_1}, \dots, a_{i_n}) = 0$'ı sağlayacak biçimdeki en küçük sayı olsun. $h(x_1, \dots, x_n) = 0$ denklemi bir formüldür. Ayırt edilemezlik gereğince bütün $j_1 < \dots < j_n$ için $h(a_{j_1}, \dots, a_{j_n}) = 0$ olur. $h$'yi şöyle yazın:
$$ h = \sum_k h_k(X_1, \dots, X_{n-1}) \, X_n^k . $$
En az bir $h_k$, $0$ değildir. $n$'nin seçimi gereğince $h_k(a_0, \dots, a_{n-2}) \neq 0$ olur. ($n = 1$ için bu, sıfırdan farklı bir sayıdır.) Demek ki $h(a_0, \dots, a_{n-2}, X)$ tek değişkenli, sıfırdan farklı bir polinomdur. Ama $j \geq n - 1$ olan bütün $a_j$'ler onun kökleridir ve bunlar sonsuz sayıdadır. Bu bir çelişkidir.

*Asal model.* $k = \mathbb{Q}(a_0, a_1, a_2, \dots)$ ve $L$, bunun $K$ içindeki cebirsel kapanışı olsun. $L$ cismi cebirsel kapalıdır, dolayısıyla $L \preccurlyeq K$ olur. Sayılabilirdir. @ex:mcat-acf-prime örneğindeki gibi, $A = \{a_i : i \in \mathbb{N}\}$ dışındaki elemanları listeleyin. Her biri $k$ üzerinde cebirseldir, dolayısıyla $A$ ve öncekiler üzerindeki tipi yalıtılmıştır. Demek ki $L$, $A$ üzerinde kurulmuştur ve $A$ üzerindeki asal modeldir. $a_i$'ler $L$'nin bir aşkınlık tabanıdır, dolayısıyla aşkınlık derecesi $\aleph_0$'dır.
:::

::: solution exr:mcat-successor

1. Bir modelde $S$, sonlu döngüsü olmayan birebir örten bir dönüşümdür. Demek ki model, her biri $(\mathbb{Z}, S)$'ye izomorf olan zincirlerin ayrık bir birleşimidir ve onu zincirlerinin $\nu \geq 1$ sayısı belirler. @ex:morr-dimensions gereğince her $\nu \geq 1$ ortaya çıkar. $\nu$ zinciri olan bir modelin $\nu \cdot \aleph_0$ elemanı vardır. Demek ki sayılabilir modellerin $1, 2, 3, \dots$ ya da $\aleph_0$ zinciri vardır ve bunlardan $\aleph_0$ tane vardır. $\aleph_1$ büyüklüğünde bir modelin $\aleph_1$ zinciri vardır, dolayısıyla tek bir model vardır.
2. Asal model, tek zincirli $(\mathbb{Z}, S)$'dir. $\mathfrak{M}$ bir model ve $A \subseteq M$ boş olmayan bir küme olsun. $A$ ile kesişen zincirlerin $U$ birleşimi $A$'nın cebirsel kapanışıdır ve sonsuzdur. Demek ki @thm:morr-dimension-model teoreminin 3. maddesi gereğince $U$ bir elemanter alt yapıdır. $U$'nun her elemanı, $a \in A$ ve $k \in \mathbb{N}$ olmak üzere $S^k(a)$ ya da $S^{-k}(a)$ biçimindedir, dolayısıyla tipini bir $x = S^k(a)$ ya da $S^k(x) = a$ formülü yalıtır. Demek ki $U$, $A$ üzerinde kurulmuştur ve $A$ üzerindeki asal modeldir. $A = \emptyset$ için önce $\mathbb{Z}$'nin bir $c$ elemanını alın. Zincirlerin kaydırmaları ve iki zincirin yer değiştirmeleri otomorfizma olduğundan bir modelin bütün elemanlarının $\emptyset$ üzerindeki tipi aynıdır. Demek ki $x = x$, $c$'nin tipini yalıtır ve $\mathbb{Z}$, $\emptyset$ üzerinde kurulmuştur.
:::

::: solution exr:mcat-chain-classes

1. *Modeller.* Küme zincirlere, yani $(\mathbb{Z}, S)$'nin kopyalarına ayrılır ve $E$'nin her sınıfı zincirlerin bir birleşimidir. Sonsuz sayıda sınıf vardır. Demek ki bir modeli şu veriler belirler: her $\nu \geq 1$ kardinali için tam olarak $\nu$ zinciri olan sınıfların sayısı. Sayılabilir bir modelin $\aleph_0$ sınıfı ve her sınıfının $\aleph_0$ zinciri varsa ona *dolu* diyelim. Bütün dolu modeller izomorftur.

   *Her sayılabilir $\mathfrak{M}$ modelinin dolu bir elemanter genişlemesi vardır.* $a \in M$ için $x \mathrel{E} a$ formülünü ve bütün $b \in M$ ve $k \in \mathbb{N}$ için $S^k(x) \neq b$, $x \neq S^k(b)$ formüllerini alın. Bunlardan alınan herhangi sonlu sayıda formülün, $l$ yeterince büyük olmak üzere, ortak bir $S^l(a)$ çözümü vardır. Demek ki bu bir kısmi tiptir. @prop:mtyp-realize gereğince $\mathfrak{M}$'nin sayılabilir bir elemanter genişlemesinde her $a \in M$'nin sınıfında yeni bir zincir vardır. Bunu $\omega$ kez yinelersek birleşimin her sınıfında $\aleph_0$ zincir olur. Demek ki birleşim doludur.

   *Tam.* $T$'nin her modeli sonsuzdur ve sayılabilir bir elemanter alt yapısı vardır. Herhangi iki sayılabilir model, dolu modele elemanter denktir. Demek ki bütün modeller elemanter denktir.

   *ω-kararlı.* Her sayılabilir küme sayılabilir bir $\mathfrak{W}$ modelinin içindedir, dolayısıyla $S_1(W)$'nin sayılabilir olduğunu göstermek yeter. $p, q \in S_1(W)$ yeni elemanların tipleri olsun. $\mathfrak{W}$'nin, $p$'nin bir $c$ ve $q$'nun bir $d$ gerçekleyenini içeren sayılabilir bir $\mathfrak{N}$ elemanter genişlemesi vardır ve $\mathfrak{N}$'nin dolu olduğunu varsayabiliriz. $c$'nin ve $d$'nin zincirleri $W$ ile kesişmez. $c$ ve $d$ aynı $w \in W$'nin sınıfındaysa, zincirlerinin $c$'yi $d$'ye götüren yer değiştirmesi ya da bir zincirin bir kaydırması, $W$'nin her elemanını sabit bırakan bir otomorfizmadır. Demek ki $p = q$ olur. Ne $c$'nin ne de $d$'nin $W$'nin bir elemanının sınıfında olduğunu varsayalım. Sınıfları farklıysa ikisinin de $\aleph_0$ zinciri vardır. Bu iki sınıfın $c$'yi $d$'ye götüren bir yer değiştirmesi, $W$'nin her elemanını sabit bırakan bir otomorfizmadır. Aynı sınıftalarsa zincirlerin yerlerini değiştirin ya da kaydırın. Demek ki yine $p = q$ olur. Dolayısıyla $S_1(W)$ içinde her $w \in W$ için bir, $\mathfrak{W}$'nin her sınıfı için bir ve bir tane daha tip vardır.
2. Boş olmayan her $Y \subseteq \{1, 2, 3, \dots\}$ kümesi için $\mathfrak{M}_Y$'nin, her $n \in Y$ için tam olarak $n$ zincirli $\aleph_0$ sınıfı olsun ve başka sınıfı olmasın. Bu, $T$'nin sayılabilir bir modelidir. $\mathfrak{M}_Y$'den $Y$'yi, bir sınıftaki zincir sayılarının kümesi olarak geri elde ederiz. Demek ki en az $2^{\aleph_0}$ sayılabilir model vardır. Sayılabilir bir dilin evreni $\mathbb{N}$ olan en çok $2^{\aleph_0}$ yapısı vardır.
3. $\mathfrak{M}$ dolu olsun ve $\mathfrak{N}$, $\mathfrak{M}$'ye $\aleph_0$ zincirli bir $C$ sınıfı daha eklenerek elde edilsin. @exr:mcat-which-pairs alıştırmasının çözümündeki gibi, $C$'nin, $\mathfrak{M}$'nin verilen bir $b$ sıralısının hiçbir bileşenini içermeyen bir sınıfıyla yer değiştirmesi $\mathfrak{M} \preccurlyeq \mathfrak{N}$ olduğunu gösterir. $a \in M$ için $x \mathrel{E} a$'nın tanımladığı sonsuz küme ikisinde de aynıdır.
:::

::: solution exr:mcat-finite-classes

1. $\chi(y)$'nin bunu $T$'nin bütün modellerinde söylediğini varsayalım. $\mathfrak{M}$ içinde bütün sınıflar sonludur, dolayısıyla $\mathfrak{M} \models \forall y \, \neg \chi(y)$ olur. Bu cümle $T$ içindedir, dolayısıyla $T$'nin hiçbir modelinin sonsuz sınıfı yoktur. Şimdi bir $c$ sabiti ekleyin ve $\Sigma$, bütün $k$'ler için “$c$'nin sınıfının en az $k$ elemanı vardır” cümleleriyle birlikte $T$ olsun. $c$ büyük bir sınıfın bir elemanıysa $\Sigma$'nın sonlu bir parçası $\mathfrak{M}$ içinde doğrudur. Kompaktlık gereğince $T$'nin sonsuz bir sınıfı olan bir modeli vardır. Bu bir çelişkidir.
2. Aynı yolla, iki $c_1, c_2$ sabiti ve $\neg (c_1 \mathrel{E} c_2)$ cümlesiyle, $T$'nin $C_1$ ve $C_2$ olmak üzere iki farklı sonsuz sınıfı olan bir $\mathfrak{M}_1$ modeli vardır. $\mathfrak{N}$, $\mathfrak{M}_1$'e $C_2$ sınıfında yeni bir $d$ noktası eklenerek elde edilsin. $b$ $M_1$ içinde olmak üzere $\mathfrak{N} \models \psi(d, b)$ olsun. $b$'nin bir bileşeni olmayan bir $d' \in C_2$ alın. $d$ ile $d'$'nün transpozisyonu, $\mathfrak{N}$'nin $b$'yi sabit bırakan bir otomorfizmasıdır, dolayısıyla $\mathfrak{N} \models \psi(d', b)$ olur. Tarski ile Vaught'un testi gereğince $\mathfrak{M}_1 \preccurlyeq \mathfrak{N}$ olur. $x \mathrel{E} c_1$ formülü ikisinde de sonsuz $C_1$ kümesini tanımlar. Bu bir Vaught çiftidir.
:::

::: solution exr:mcat-one-predicate
Bir yapıyı, $P$'nin $\lambda$ büyüklüğü ile tümleyeninin $\mu$ büyüklüğü belirler ve bunlardan biri sonsuzsa yapı sonsuzdur. Her $n \in \mathbb{N}$ için $T_{n, \infty}$, $P$'nin tam olarak $n$ elemanı olduğunu ve tümleyenin sonsuz olduğunu söylesin. $T_{\infty, n}$ iki kümenin yerleri değiştirilmiş olarak aynısını söylesin, $T_{\infty, \infty}$ da iki kümenin de sonsuz olduğunu söylesin. Her sonsuz yapı bu teorilerin tam olarak birinin modelidir. Bu teorilerin hiçbirinin sonlu modeli yoktur ve her birinin tek bir sayılabilir modeli vardır. Demek ki @thm:mstr-vaught gereğince her biri tamdır. Sonsuz modelleri olan bütün tam teoriler bunlardır.

- $T_{n, \infty}$ ve $T_{\infty, n}$: sonsuz $\kappa$ büyüklüğünde bir modelde sonsuz kümenin büyüklüğü $\kappa$'dır. Demek ki her sonsuz büyüklükte kategoriktirler ve $\aleph_1$ büyüklüğünde tek modelleri vardır.
- $T_{\infty, \infty}$: $\kappa$ büyüklüğünde bir model, sonsuz kardinallerin en büyüğü $\kappa$ olan bir $(\lambda, \mu)$ ikilisidir. $\kappa = \aleph_0$ için bir ikili vardır. $\kappa = \aleph_1$ için üç ikili vardır: $(\aleph_0, \aleph_1)$, $(\aleph_1, \aleph_0)$ ve $(\aleph_1, \aleph_1)$. Her sayılamaz $\kappa$ için $(\aleph_0, \kappa)$ ve $(\kappa, \kappa)$ ikilileri farklıdır. Demek ki teori yalnızca $\aleph_0$'da kategoriktir.

Bir denklik bağıntısının iki sonsuz sınıfı için bu sayı $3$ değil $2$'dir, çünkü $E$ iki sınıfı birbirinden ayırt etmez.
:::

::: solution exr:mcat-not-complete

1. $T'$, bütün $n \in \mathbb{N}$ için “en az $n$ eleman vardır” cümleleriyle birlikte $T$ olsun. $T'$'nün modelleri $T$'nin sonsuz modelleridir. Demek ki $T'$'nün bir modeli vardır, sonlu modeli yoktur ve $\kappa$-kategoriktir. @thm:mstr-vaught gereğince tamdır. @thm:mcat-morley gereğince her sayılamaz $\lambda$ için $\lambda$-kategoriktir. $T$'nin $\lambda$ büyüklüğündeki modelleri $T'$'nün $\lambda$ büyüklüğündeki modelleridir. Demek ki $T$ $\lambda$-kategoriktir.
2. $T$, $\mathbb{F}_2$ üzerindeki bütün vektör uzaylarının teorisi olsun. Her sonsuz büyüklükte kategoriktir. $0$ ve $\mathbb{F}_2$ modelleri vardır ve $\forall x \, (x = 0)$ cümlesi birinde doğru, öbüründe yanlıştır. Demek ki $T$ tam değildir.
:::

::: solution exr:mcat-atomic

1. @thm:mcat-prime-over teoreminin 1. maddesi gereğince $A$'yı içeren ve $A$ üzerinde kurulmuş olan bir $\mathfrak{M}_1 \preccurlyeq \mathfrak{M}$ vardır. $A$'nın özdeşliği $\mathfrak{M}$'den $\mathfrak{M}_1$'e bir kısmi elemanter dönüşümdür. $\mathfrak{M}$, $A$ üzerinde asal olduğundan özdeşlik, $A$'nın her elemanını sabit bırakan bir $g \colon \mathfrak{M} \to \mathfrak{M}_1$ elemanter gömmesine genişler. $b$, $M$ içinde sonlu bir sıralı olsun. Her $\psi$ $\mathcal{L}(A)$-formülü için, ancak ve ancak $\mathfrak{M}_1 \models \psi(g(b))$ ise $\mathfrak{M} \models \psi(b)$ olur. Demek ki $\operatorname{tp}(b / A) = \operatorname{tp}(g(b) / A)$ olur ve bu tip @thm:mcat-prime-over teoreminin 3. maddesi gereğince yalıtılmıştır.
2. İki modeli de $A$'nın elemanları için sabitlerle zenginleştirin. $\mathcal{L}(A)$ dili sayılabilirdir. $A$'nın özdeşliği kısmi elemanterdir, dolayısıyla $\mathfrak{M}_A$ ve $\mathfrak{N}_A$ aynı tam teorinin modelleridir. @thm:mcat-prime-over teoreminin 4. maddesi gereğince ikisi de sayılabilirdir. 1. madde gereğince ikisi de atomiktir. @thm:omty-prime-atomic gereğince sayılabilir bir dildeki tam bir teorinin sayılabilir iki atomik modeli izomorftur. Zenginleştirilmiş yapıların bir izomorfizması $A$'nın her elemanını sabit bırakır.
:::

::: solution exr:mcat-rank-two
*Yan kümeler.* $N_2$ grubu @ex:morr-components gereğince güçlü minimaldir. Tanımlanabilir birebir örten $x \mapsto x + w$ dönüşümü, her elemanter genişlemede de, onu $w + N_2$ yan kümesine götürür. Demek ki her yan küme güçlü minimaldir. Güçlü minimal bir kümeden sonlu sayıda elemanla ayrılan tanımlanabilir bir küme güçlü minimaldir, çünkü sonlu kümelerin rankı en çok $0$'dır ve $1$ rankını ve $1$ derecesini değiştirmezler.

*Başka küme yoktur.* $X \subseteq N$, $N$ üzerinde bir $\varphi$ formülüyle tanımlanan güçlü minimal bir küme olsun. Örnekteki otomorfizmalar her model üzerinde işler. Demek ki $S_1(N)$, her $w \in N$'nin tipini ve iki tip türü daha içerir. Her $w + N_2$ yan kümesi için, $x \in w + N_2$ olduğunu ve bütün $n \in N$ için $x \neq n$ olduğunu söyleyen tek bir $p_w$ tipi vardır. Bir de $N$'nin elemanlarının bütün yan kümelerinin dışındaki elemanların tek bir $q$ tipi vardır. $X$ kümesi sonsuzdur. Demek ki $\varphi$, bütün $n \in N$ için $x \neq n$ ile birlikte bir kısmi tiptir ve $\varphi$ bir $p_w$'nin ya da $q$'nun içindedir.

*$q$ tipi olanaklı değildir.* $\varphi \in q$ olduğunu varsayalım. $\mathfrak{N}' \succcurlyeq \mathfrak{N}$, $q$'nun bir $c$ gerçekleyenini içersin ve $N'_2 = \{x \in N' : 2x = 0\}$ olsun. Bir $w \in N \setminus N_2$ alın. $c + N'_2$ ve $c + w + N'_2$ yan kümeleri farklıdır ve hiçbiri $N$'nin bir elemanını içermez. Demek ki bütün elemanlarının tipi $q$'dur ve hepsi $\varphi$'yi sağlar. Böylece $\varphi(\mathfrak{N}')$ iki ayrık sonsuz tanımlanabilir küme içerir. Bu, $\varphi$'nin güçlü minimal olmasıyla çelişir.

Demek ki bir $w \in N$ için $\varphi \in p_w$ olur. O zaman $X \cap (w + N_2)$ sonsuzdur, çünkü aksi hâlde $p_w$, $\neg \varphi$'yi içerirdi. $X$ ve $w + N_2$'nin ikisi de güçlü minimaldir ve her birinin sonsuz bir tanımlanabilir alt kümesi onun içinde sonlu tümleyenlidir. Demek ki $X \setminus (w + N_2)$ ve $(w + N_2) \setminus X$ sonludur.
:::

::: solution exr:mcat-lindstrom
*Adım 1: $\kappa$ büyüklüğündeki model varlıksal kapalıdır.* $T$ teorisi tümevarımsaldır (@def:cpct-inductive-theory). $\mathfrak{M}$, $T$'nin $\kappa$ büyüklüğünde bir modeli olsun. @thm:qelm-existentially-closed gereğince $T$'nin $\lvert N \rvert \leq \kappa + \lvert \mathcal{L} \rvert = \kappa$ olan varlıksal kapalı bir $\mathfrak{N} \supseteq \mathfrak{M}$ modeli vardır. Demek ki $\lvert N \rvert = \kappa$ olur. $T$ $\kappa$-kategorik olduğundan $\kappa$ büyüklüğündeki her model $\mathfrak{N}$'ye izomorftur ve dolayısıyla varlıksal kapalıdır.

*Adım 2: her model varlıksal kapalıdır.* $\mathfrak{K} \subseteq \mathfrak{M}$'nin $T$'nin modelleri olduğunu ve $a$ $K$ içinde olmak üzere bir $\exists y \, \theta(a, y)$ ilkel formülünün $\mathfrak{M}$ içinde doğru, $\mathfrak{K}$ içinde yanlış olduğunu varsayalım. $\mathcal{L}$'ye tekli bir $P$ yüklemi, $a$ sıralısı için $c$ sabitlerini ve $i < \kappa$ için $d_i$ sabitlerini ekleyin. $\Sigma$ şu cümleleri içersin:

- $T$'nin aksiyomları ve $T$'nin her $\forall x \, \exists y \, \chi(x, y)$ aksiyomu için, bütün niceleyicileri $P$'ye kısıtlanmış cümle;
- $P$, $\mathcal{L}$'nin sabitlerini ve $c$'nin bileşenlerini içerir ve $\mathcal{L}$'nin fonksiyonları altında kapalıdır;
- $\exists y \, \theta(c, y)$ doğrudur ve bileşenleri $P$ içinde olan hiçbir $y$ sıralısı $\theta(c, y)$'yi sağlamaz;
- $P(d_i)$ ve bütün $i \neq j$ için $d_i \neq d_j$.

$\Sigma$'nın sonlu bir parçası sonlu sayıda $d_i$'den söz eder. $K$ sonsuz olduğundan $P = K$ ve $c = a$ ile $\mathfrak{M}$ içinde doğrudur. Kompaktlık gereğince $\Sigma$'nın bir modeli vardır. Dilin büyüklüğü $\kappa$'dır, dolayısıyla @thm:mstr-downward gereğince büyüklüğü en çok $\kappa$ olan bir $\mathfrak{M}'$ modeli vardır. $K'$ onun içindeki $P$ kümesi olsun. Bu, $T$'nin bir modeli olan bir $\mathfrak{K}'$ alt yapısının evrenidir. $d_i$'ler $\lvert K' \rvert = \kappa$ olduğunu gösterir. $\theta$ formülü niceleyicisizdir, dolayısıyla $\mathfrak{K}'$ içinde ve $\mathfrak{M}'$ içinde anlamı aynıdır. Demek ki $\exists y \, \theta(c, y)$, $\mathfrak{M}'$ içinde doğru, $\mathfrak{K}'$ içinde yanlıştır. Bu, 1. adımla çelişir.

*Adım 3.* 2. adım gereğince $T$'nin her modeli, $T$'nin daha büyük her modelinde varlıksal kapalıdır. Robinson testi (@thm:qelm-robinson-test) gereğince $T$ model tamdır.
:::

::: solution exr:mcat-infinitely-many
Teori ω-kararlıdır ve Vaught çifti yoktur. @lem:mcat-dimension-decides ispatı yalnızca formülün güçlü minimal olduğunu ve parametrelerinin asal modelde olduğunu kullanır. Demek ki, $a$ olarak boş sıralıyla, $\varphi(x)$ için geçerlidir.

1. Bir izomorfizma $D(\mathfrak{M})$'yi $D(\mathfrak{N})$'ye, tabanları da tabanlara götürür. Tersine, eşit boyutlar lemmanın 2. maddesi gereğince bir izomorfizma verir.
2. $\mathfrak{K}$ sayılamaz bir model olsun. Lemmanın 3. maddesi gereğince $D(\mathfrak{K})$'nin sayılamaz bir tabanı vardır. $\mathfrak{M} \preccurlyeq \mathfrak{K}$ sayılabilir olsun ve bu tabanın $\aleph_0$ elemanını içersin. Bağımsız bir kümenin sonsuz bir alt kümesi bağımsızdır ve dolayısıyla $\dim \mathfrak{M} = \aleph_0$ olur. Bütün sayılabilir modellerin boyutu $\aleph_0$ olsaydı 1 gereğince hepsi izomorf olurdu ve $T$ $\aleph_0$-kategorik olurdu. Demek ki en az bir sayılabilir modelin boyutu sonludur.
3. $D(\mathfrak{M})$'nin her elemanı bir $B_0$ tabanı üzerinde cebirseldir ve $\lvert B_0 \rvert = m$'dir. $\varphi$ güçlü minimal olduğundan $D(\mathfrak{M})$ kümesi sonsuzdur.
4. $B$ üzerinde bir $\theta(x)$ formülünün $q$'yu yalıttığını varsayalım. $\theta$'nın $\varphi$'yi gerektirdiğini varsayabiliriz. $\theta$ formülünün $\mathfrak{N}$ içinde sonsuz sayıda çözümü vardır: aksi hâlde $\theta$'nın bütün çözümleri $B$ üzerinde cebirsel olurdu, oysa $q$, $B$ üzerinde sonlu sayıda çözümü olan her formülün değillemesini içerir. $\varphi$ güçlü minimal olduğundan $D(\mathfrak{N})$'nin sonlu sayıda elemanı dışında hepsi $\theta$'yı sağlar.

   $B' \subseteq B$'nin $m$ elemanı olsun. @lem:morr-independent-type gereğince birebir örten bir $B_0 \to B'$ dönüşümü $\mathfrak{M}$'den $\mathfrak{N}$'ye bir kısmi elemanter dönüşümdür. $\sigma$, $B_0$ üzerinde $D(\mathfrak{M})$ içinde tam olarak $k$ çözümü olan bir formülse, $B'$ üzerinde ona karşılık gelen formülün $D(\mathfrak{N})$ içinde tam olarak $k$ çözümü vardır. 3 gereğince bu biçimde, istediğimiz kadar çok elemanı olan sonlu kümeler vardır. Demek ki $D(\mathfrak{N})$'nin sonsuz sayıda elemanı $B'$ üzerinde, dolayısıyla $B$ üzerinde cebirseldir. Bunlardan biri, bir $d$, $\theta$'yı sağlar. $\sigma$, $B$ üzerinde sonlu sayıda çözümü olan ve $d$ hakkında doğru olan bir formül olsun. O zaman $\neg \sigma \in q$, dolayısıyla $\theta$, $\neg \sigma$'yı gerektirir. Bu, $d$'de bir çelişkidir.
5. Sayılamaz bir $\mathfrak{N}$ modelinde $n$ elemanlı böyle bir $B$ alın. @thm:mcat-prime-over gereğince $B$ üzerinde kurulmuş, sayılabilir bir $\mathfrak{M}_n \preccurlyeq \mathfrak{N}$ modeli vardır ve her elemanının $B$ üzerindeki tipi yalıtılmıştır. $M_n$'nin bir alt kümesinin cebirsel kapanışı $\mathfrak{M}_n$ içinde ve $\mathfrak{N}$ içinde aynıdır, dolayısıyla $B$, $D(\mathfrak{M}_n)$ içinde bağımsızdır. Bir $c \in D(\mathfrak{M}_n)$, $B$ üzerinde cebirsel olmasaydı @prop:morr-sm-tests önermesinin 4. maddesi gereğince $B$ üzerindeki tipi $q$ olurdu. Ama $q$ yalıtılmış değildir. Demek ki $B$ bir tabandır ve $\dim \mathfrak{M}_n = n$ olur.

1 gereğince $n \geq m$ olan $\mathfrak{M}_n$ modellerinin herhangi ikisi izomorf değildir. Demek ki $T$'nin sonsuz sayıda sayılabilir modeli, @cor:mcat-countable-models gereğince de tam olarak $\aleph_0$ sayılabilir modeli vardır.
:::

::: solution exr:mcat-lean
Bu, iki tabanın birebir örten bir dönüşümünden, ürettikleri yapıların bir izomorfizmasına geçiş adımıdır. Vektör uzayları için güçlü minimal küme uzayın tamamıdır, dolayısıyla @lem:mcat-dimension-decides lemmasının öbür adımlarına gerek yoktur. Mathlib dönüşümü `Module.Basis.equiv` olarak verir ve `Module.Basis.equiv_apply` onun tabandaki değerlerini verir. İspat, test makinemizde Lean ve Mathlib ile kontrol edildi.

```lean
import Mathlib.LinearAlgebra.Basis.Basic

example {K V V' ι ι' : Type*} [Field K] [AddCommGroup V] [Module K V]
    [AddCommGroup V'] [Module K V'] (b : Module.Basis ι K V)
    (b' : Module.Basis ι' K V') (e : ι ≃ ι') :
    ∃ f : V ≃ₗ[K] V', ∀ i, f (b i) = b' (e i) :=
  ⟨b.equiv b' e, fun i => b.equiv_apply i b' e⟩
```
:::
