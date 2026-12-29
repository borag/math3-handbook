---
title: "Tarski teoremi"
source: content/F8-model-theory/06-real-closed-fields/06-rcfm-tarski.md
source_hash: "6c16d439"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi bölümün ana teoremini ispatlıyoruz: gerçek kapalı sıralı cisimler teorisinde niceleyici eleme vardır. İspat, Bölüm 4'teki testi, Kısım 6.5'teki gerçek kapanışı ve ara değer özelliğini birleştirir. Tamlık ve karar verilebilirlik buradan çıkar; kümelerin izdüşümleri hakkında bir teorem de öyle.

## Teori

$\mathcal{L}_{\mathrm{or}} = \{0, 1, +, -, \cdot, <\}$ sıralı halkalar dili olsun. *Gerçek kapalı sıralı cisimlerin* $\operatorname{RCF}$ teorisinin aksiyomları şunlardır.

1. Sıralı cisimlerin aksiyomları (@def:reals-ordered-field).
2. $\forall a \, \exists x \, (a \leq 0 \vee x^2 = a)$.
3. Her $n$ tek sayısı için: $\forall c_0 \dots \forall c_{n-1} \, \exists x \, (x^n + c_{n-1} x^{n-1} + \dots + c_0 = 0)$.

@thm:rcfm-equivalents teoreminin 2. koşulu gereğince $\operatorname{RCF}$'nin modelleri, her biri tek sıralamasıyla (@cor:rcfm-intermediate) gerçek kapalı cisimlerdir. Bir program aksiyomları listeleyebilir. Bir modelin bir alt yapısı, modelin sıralamasını taşıyan bir alt halkadır. Bu bir *sıralı tamlık bölgesi*dir: $x < y$ iken $x + z < y + z$, $0 < x$, $0 < y$ iken $0 < xy$ olan bir doğrusal sıralaması bulunan bir tamlık bölgesidir.

::: theorem thm:rcfm-tarski (Tarski)
$\operatorname{RCF}$ teorisinde $\mathcal{L}_{\mathrm{or}}$ dilinde niceleyici eleme vardır.
:::

::: proof
@thm:qelm-test teoreminin 2. koşulunu doğrularız. $\mathfrak{M}$ ve $\mathfrak{N}$, ortak bir $A$ alt yapısı olan gerçek kapalı cisimler olsun. $\varphi(x, a)$, $a$ parametreleri $A$ içinde olan literallerin bir tümel evetlemesi, $b \in M$ de $\varphi$'nin $\mathfrak{M}$ içindeki bir çözümü olsun. $\mathfrak{N}$ içinde bir çözüm buluruz.

*1. adım: ortak bir gerçek kapalı cisim.* $A$'nın $k$ kesirler cismi, $A$ üzerinde $M$'ye ve $N$'ye gömülür (@thm:idom-fraction-field). $k$'nin, $A$'nın sıralamasını genişleten sıralaması tektir: $u/v = uv \cdot (1/v)^2$ olduğundan $u/v$ elemanı ancak ve ancak $uv > 0$ ise pozitiftir. Demek ki $k$, aynı sıralamayla hem $M$'nin hem $N$'nin sıralı bir alt cismidir. $M_0 \subseteq M$ ve $N_0 \subseteq N$, $k$ üzerinde cebirsel olan elemanların kümeleri olsun. @cor:rcfm-algebraic-part gereğince ikisi de $k$'nin gerçek kapanışıdır. @thm:rcfm-real-closure gereğince $k$ üzerinde sıralamayı koruyan bir $M_0 \to N_0$ izomorfizması vardır. $N_0$'ın elemanlarını onunla yeniden adlandırırız. O zaman $R_0 = M_0 = N_0$, hem $M$'nin hem $N$'nin sıralı bir alt cismidir.

*2. adım: literaller.* $x$ değişkenli ve $a$ parametreli bir $t_1 = t_2$ ya da $t_1 < t_2$ atomik formülü alın. Sıralı bir halkada bu, katsayıları $A$ içinde olan bir $f$ polinomu için $f(x) = 0$'a ya da $f(x) > 0$'a denktir. Değillemeleri $f(x) > 0 \vee -f(x) > 0$'a ve $f(x) = 0 \vee -f(x) > 0$'a denktir. $\wedge$'yi $\vee$ üzerine dağıtın. $b$ çözümü tümel evetlemelerden birini sağlar. Demek ki şunu varsayabiliriz:
$$ \varphi = \bigwedge_{i} f_i(x) = 0 \;\wedge\; \bigwedge_{j} g_j(x) > 0 , \qquad f_i, g_j \in A[x] . $$
Sıfır polinomu olan her $f_i$'yi atarız. $g_j(b) > 0$ olduğundan hiçbir $g_j$ sıfır polinomu değildir.

*3. adım: bir denklem.* Bir $f_i$ bulunduğunu varsayalım. O zaman $b$, $f_i \neq 0$'ın bir köküdür, dolayısıyla $b$, $k$ üzerinde cebirseldir ve $b \in R_0 \subseteq N$ olur. $f_i(b)$ ve $g_j(b)$ değerleri $R_0$ içindedir ve işaretleri $M$'de ve $N$'de aynıdır. Demek ki $b$, $\mathfrak{N}$ içinde bir çözümdür.

*4. adım: yalnızca eşitsizlikler.* $c_1 < \dots < c_s$, bütün $g_j$'lerin $M$ içindeki kökleri olsun. Bunlar $k$ üzerinde cebirseldir, dolayısıyla $R_0$ içindedir. $b$ bunlardan biriyse $b \in R_0$'dır ve 3. adımdaki gibi bitiririz. Aksi hâlde $b$, $M$'nin $(-\infty, c_1)$, $(c_l, c_{l+1})$, $(c_s, \infty)$ aralıklarından birindedir ya da $s = 0$'dır. Bu aralıkta hiçbir $g_j$'nin kökü yoktur, dolayısıyla @cor:rcfm-intermediate sonucunun 3. maddesi gereğince her $g_j$ aralığın tamamında pozitiftir. Aynı aralıkta bir $d \in R_0$ seçin: $c_1 - 1$ ya da $(c_l + c_{l+1})/2$ ya da $c_s + 1$ ya da $s = 0$ ise $0$. O zaman her $j$ için $M$ içinde $g_j(d) > 0$ olur. Bu değerler $R_0$ içindedir, dolayısıyla $N$ içinde de $g_j(d) > 0$'dır ve $d$, $\mathfrak{N}$ içinde bir çözümdür.
:::

İspat çözümü $\mathfrak{N}$'nin kendi içinde buldu, dolayısıyla elemanter bir genişleme gerekmedi. Bölüm 5 cebirsel kapalı cisimler için teoremi aynı testle ispatlar. Orada bir $\neq$ koşulu sonlu sayıda noktayı dışarıda bırakır. Burada bir $>$ eşitsizliği aralıkları bütünüyle dışarıda bırakır ve ara değer özelliği bunların hangileri olduğunu söyler.

## Tamlık ve karar

::: corollary cor:rcfm-decidable (Tam, model tam ve karar verilebilir)

1. $\operatorname{RCF}$ teorisi tamdır. Demek ki $\mathcal{L}_{\mathrm{or}}$'nin bir cümlesi, ancak ve ancak her gerçek kapalı cisimde geçerliyse sıralı $\mathbb{R}$ cisminde geçerlidir.
2. $R \subseteq S$ gerçek kapalı cisimler ise $R \preccurlyeq S$ olur.
3. $\mathcal{L}_{\mathrm{or}}$'nin her cümlesi için onun $\mathbb{R}$ içinde geçerli olup olmadığına karar veren bir algoritma vardır.
:::

::: proof
1. Sıralı bir cisimde her $n \geq 1$ tam sayısı için $n \cdot 1 > 0$'dır. Demek ki $n \mapsto n \cdot 1$ dönüşümü, sıralı $\mathbb{Z}$ halkasını $\operatorname{RCF}$'nin her modeline gömer. @thm:rcfm-tarski ve @prop:qelm-complete önermesinin 1. maddesi gereğince teori tamdır. $\mathbb{R}$ cismi bir modeldir, dolayısıyla teorisi $\operatorname{RCF}$'dir.

2. Bu, @prop:qelm-elementary önermesinin 2. maddesidir.

3. $\mathcal{L}_{\mathrm{or}}$'nin niceleyicisiz bir cümlesi $0$ ve $1$'den kurulan iki tam sayıyı karşılaştırır ve bir program bunları hesaplayabilir. Kısım 6.9 niceleyicileri eleyen bir algoritma verir. @rem:qelm-decision gereğince ikisi birlikte $\operatorname{RCF} \models \sigma$ olup olmadığına karar verir ve 1. madde gereğince bu, $\sigma$'nın $\mathbb{R}$ içindeki doğruluğudur.
:::

Bu, @ex:qelm-real-field örneğinde verilen sözü tutar. Orada, sıralama için sembolü olmayan $\mathbb{R}$ cisminin teorisinin, sıralı $\mathbb{R}$ cisminde niceleyici eleme varsa model tam olduğu gösterilmişti. Artık vardır. $\mathbb{R}$ bir model olduğundan 1. madde, Kısım 6.1'deki dördüncü dereceden polinom koşulunu her gerçek kapalı cisimde de ispatlar: iki maddenin denkliği $\mathcal{L}_{\mathrm{or}}$'nin bir cümlesidir.

## İzdüşümler

Gerçek kapalı bir $R$ cismi için $R^n$'nin bir **yarı cebirsel küme**si (semialgebraic set), $f, g_1, \dots, g_m \in R[x_1, \dots, x_n]$ polinomlarıyla verilen
$$ \{x \in R^n : f(x) = 0, \; g_1(x) > 0, \dots, g_m(x) > 0\} $$
biçimindeki kümelerin sonlu bir birleşimidir.

::: corollary cor:rcfm-tarski-seidenberg (Tarski ve Seidenberg)
$R$ gerçek kapalı bir cisim olsun.

1. $R^n$'nin bir alt kümesi, ancak ve ancak sıralı $R$ cisminde parametrelerle tanımlanabilirse yarı cebirseldir.
2. $R^{n+1}$'in yarı cebirsel bir alt kümesinin, son koordinatı unutan $R^{n+1} \to R^n$ izdüşümü altındaki görüntüsü yarı cebirseldir.
:::

::: proof
1. Yarı cebirsel bir küme, parametreleri katsayıları olan bir formülle tanımlanır. Tersine, $c$ parametreli bir $\psi(x, c)$ formülü kümeyi tanımlasın. @thm:rcfm-tarski gereğince bu, $R$ içinde aynı parametreleri olan niceleyicisiz bir formüle denktir. Onun atomik formülleri, $f$'ler $R$ üzerinde polinom olmak üzere $f > 0$'a ya da $f = 0$'a denktir. Değillemeler, yukarıdaki 2. adımdaki gibi $f < 0 \vee f > 0$ ve $f = 0 \vee f < 0$ olur. Bir disjonktif normal biçim, tümel evetlemelerle tanımlanan kümelerin sonlu bir birleşimini verir. Bir tümel evetlemede $f_1 = 0 \wedge \dots \wedge f_r = 0$ yerine $f_1^2 + \dots + f_r^2 = 0$ yazarız; biçimsel olarak gerçek bir cisimde bu aynı kümedir.

2. $S$, $\psi(x, y, c)$ ile tanımlanıyorsa görüntüsü $\exists y \, \psi(x, y, c)$ ile tanımlanır. 1. maddeyi kullanın.
:::

Bu, geometrik biçimiyle **Tarski-Seidenberg teoremi**dir (Tarski-Seidenberg theorem). $\mathbb{R}$ üzerinde onu resimlerde görebiliriz.

::: example ex:rcfm-shadows (İki gölge)
1. Kapalı $x^2 + y^2 \leq 1$ diskinin $x$ ekseni üzerindeki gölgesi $x^2 \leq 1$ kümesidir. $x^2 + y^2 \leq 1$ ise $x^2 \leq 1$'dir ve $x^2 \leq 1$ ise $y = 0$ işe yarar.
2. $B$, kapalı $x^2 + y^2 + z^2 \leq 1$ yuvarının $(1, 0, 0)$ noktası çıkarılmış hâli olsun. $x^2 + y^2 < 1$ ise $(x, y, 0) \in B$'dir. $x^2 + y^2 = 1$ ise yuvarın $(x, y)$ üzerindeki tek noktası $(x, y, 0)$'dır ve $(x, y) = (1, 0)$ olmadıkça bu nokta $B$ içindedir. Demek ki $B$'nin gölgesi, kapalı diskin $(1, 0)$ noktası çıkarılmış hâlidir; yani $x^2 + y^2 \leq 1 \wedge (x \neq 1 \vee y \neq 0)$ ile tanımlanan kümedir.
:::

2\. maddedeki gölge ne açık ne de kapalıdır. Sonucun 2. maddesinin söz verdiği gibi yarı cebirseldir, ama betimlemesi $\leq$'in yanında $\neq$ de kullanır. @fig:rcfm-shadow onu gösterir. Aynı hesap her gerçek kapalı cisimde geçerlidir.

::: figure fig:rcfm-shadow {fig=f8-rcfm-shadow width=0.72}
Yalnızca dış çizgisiyle çizilmiş, $(1, 0, 0)$ noktası çıkarılmış $x^2 + y^2 + z^2 \leq 1$ yuvarı ve $z = 0$ düzlemi üzerindeki gölgesi. Gölge, kapalı diskin $(1, 0)$ noktası çıkarılmış hâlidir; bu nokta sınır çemberi üzerinde içi boş bir nokta olarak gösterilmiştir. Kesikli çizgi yuvarın bir noktasını gölgesine bağlar. En üstteki $(0, 0, 1)$ noktasının gölgesi diskin merkezidir. Resim yuvarın iç noktalarını göstermez.
:::

::: check chk:rcfm-tarski

1. Gerçek kapalı bir cisim üzerinde $\exists x \, (x^2 + bx + c < 0)$ formülünden niceleyiciyi eleyin. @thm:rcfm-tarski ispatının hangi adımı bu formülü ele alır?
2. İspatın 1. adımı neden yalnızca $k$ cismini değil de gerçek kapanışı gerektirir? $A = \mathbb{Z}$ ile $\exists x \, (x^2 = 2)$ formülüne bakın.
3. $F : R^n \to R^m$, koordinatları polinom olan bir dönüşüm olsun. Yarı cebirsel bir kümenin $F$ altındaki görüntüsünün yarı cebirsel olduğunu gösterin.
:::
