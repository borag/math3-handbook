---
title: Asal modeller
source: content/F8-model-theory/08-omitting-types/04-omty-prime.md
source_hash: "d5fa77d3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Aritmetiğin standart modeli, doğru aritmetiğin her modeli içine elemanter olarak gömülür. Bu kısım hangi tam teorilerin böyle bir en küçük modeli olduğunu sorar. Cevap, tip atlama teoreminin iki yarısını kullanır. Bir en küçük model yalnızca yalıtılmış tipleri gerçekler ve bu özelliği olan sayılabilir bir model en küçüktür.

## Asal ve atomik modeller

::: definition def:omty-prime (Asal model, atomik model)
$T$ tam bir $\mathcal{L}$-teorisi ve $\mathfrak{M} \models T$ olsun.

1. $\mathfrak{M}$, $T$'nin her modeli içine elemanter olarak gömülüyorsa $T$'nin bir **asal model**idir (prime model).
2. Her $n \geq 1$ ve her $a \in M^n$ için $\operatorname{tp}^{\mathfrak{M}}(a) \in S_n(T)$ tipi yalıtılmışsa $\mathfrak{M}$, $T$'nin bir **atomik model**idir (atomic model).
:::

“Atomik” sözcüğü Boole cebirlerinden gelir ve atomik formüllerle bir bağı yoktur. $\theta(x)$, $\operatorname{tp}(a)$'yı yalıtıyorsa, Kısım 8.2'nin gösterdiği gibi, $\theta \in \operatorname{tp}(a)$ olur. Kısım 8.1 gereğince $\mathfrak{N}$, doğru aritmetiğin bir asal modelidir ve atomiktir, çünkü $x = \bar{n}$, $n$'nin tipini yalıtır.

Aşağıdaki ispatlar kısmi elemanter dönüşümleri (@def:mstr-partial-elementary) her seferinde bir elemanla genişletir. Sıradaki adım hepsinin özüdür. $n = 0$'a izin veririz; o zaman boş sıralının iki tipi de $T$'dir. $\mathfrak{M}$ ve $\mathfrak{N}$ tam bir $T$'nin modelleri, $a \in M^n$ ve $a' \in N^n$, $\operatorname{tp}(a) = \operatorname{tp}(a')$ ve $b \in M$ olsun. $\theta(x, y)$'nin $\operatorname{tp}(a, b)$'yi yalıttığını varsayalım. O zaman $\exists y \, \theta(a, y)$, $\mathfrak{M}$ içinde doğrudur, dolayısıyla $\exists y \, \theta(x, y) \in \operatorname{tp}(a) = \operatorname{tp}(a')$ olur ve $\mathfrak{N} \models \theta(a', b')$ olan bir $b' \in N$ vardır. $\theta$, $T$ modülünde $\operatorname{tp}(a, b)$'nin her formülünü gerektirdiğinden $(a', b')$ sıralısı bu tipi gerçekler, dolayısıyla $\operatorname{tp}(a', b') = \operatorname{tp}(a, b)$ olur. Buna *ileri adım* deriz.

::: theorem thm:omty-prime-atomic (Asal, sayılabilir ve atomik demektir)
$\mathcal{L}$ sayılabilir bir dil ve $T$ tam bir $\mathcal{L}$-teorisi olsun.

1. $T$'nin her asal modeli sayılabilir ve atomiktir.
2. $T$'nin her sayılabilir atomik modeli asaldır.
3. $\mathfrak{M}$ ve $\mathfrak{N}$, $T$'nin sayılabilir atomik modelleri olsun. O zaman $M$'nin sonlu bir alt kümesinden $N$'ye her kısmi elemanter dönüşüm bir izomorfizmaya genişler. Özel olarak $\mathfrak{M} \cong \mathfrak{N}$ olur ve $T$'nin herhangi iki asal modeli izomorftur.
:::

::: proof
1. $\mathfrak{M}$ asal olsun. $T$ teorisinin sayılabilir bir $\mathfrak{K}_0$ modeli vardır: sonlu bir model ya da @thm:mstr-downward gereğince sonsuz bir modelin sayılabilir bir elemanter alt yapısı. O zaman $\mathfrak{M}$, $\mathfrak{K}_0$ içine elemanter olarak gömülür, dolayısıyla $\mathfrak{M}$ sayılabilirdir. $a \in M^n$ olsun ve $p = \operatorname{tp}(a)$'nın yalıtılmış olmadığını varsayalım. @thm:omty-omitting-types gereğince $T$'nin en az bir $\mathfrak{K}$ modeli $p$'yi atlar. Bir $h \colon \mathfrak{M} \to \mathfrak{K}$ elemanter gömmesi $a$'yı $p$'nin bir $h(a)$ gerçeklenişine götürür. Bu bir çelişkidir, dolayısıyla $\mathfrak{M}$ atomiktir.

2. $\mathfrak{M}$ sayılabilir ve atomik olsun, $M$'yi $m_0, m_1, m_2, \dots$ olarak listeleyin ve $\mathfrak{N} \models T$ olsun. $f_0$ boş dönüşüm olsun. $T$'nin tamlığı gereğince $\mathfrak{M} \equiv \mathfrak{N}$ olduğundan bu dönüşüm kısmi elemanterdir. Tanım kümesi $\{m_0, \dots, m_{k-1}\}$ olan bir $f_k$ kısmi elemanter dönüşümü verildiğinde $(m_0, \dots, m_k)$'nin tipi yalıtılmıştır. İleri adım, $f_{k+1} = f_k \cup \{(m_k, b')\}$ kısmi elemanter olacak biçimde bir $b' \in N$ verir. $f_k$ dönüşümlerinin birleşimi, tanım kümesi $M$ olan bir kısmi elemanter dönüşüm, yani bir elemanter gömmedir. $M$ sonluysa liste durur ve son dönüşüm gömmedir.

3. $f_0$, $M$'nin sonlu bir alt kümesinden $N$'ye bir kısmi elemanter dönüşüm olsun ve $M$ ile $N$'yi yukarıdaki gibi listeleyin. $2k$ adımında dönüşümü, $\mathfrak{M}$ içindeki ileri adımla, $M$'nin henüz tanım kümesinde olmayan ilk elemanına genişletin. $2k+1$ adımında onu, ters dönüşüm için ileri adımla, $N$'nin henüz görüntüsünde olmayan ilk elemanına genişletin; bu, $\mathfrak{N}$'nin atomik olmasını kullanır. Birleşim kısmi elemanterdir, tanım kümesi $M$ ve görüntüsü $N$'dir. Demek ki bir izomorfizmadır. Son cümle için madde 1'i ve boş dönüşümü kullanın.
:::

## Bir asal modelin ne zaman var olduğu

::: theorem thm:omty-prime-exists (Asal modellerin varlığı)
$\mathcal{L}$ sayılabilir bir dil ve $T$ tam bir $\mathcal{L}$-teorisi olsun. O zaman $T$'nin, ancak ve ancak her $n \geq 1$ için yalıtılmış tipler $S_n(T)$ içinde yoğunsa, yani boş olmayan her $[\varphi]$ temel kümesi yalıtılmış bir tip içeriyorsa bir asal modeli vardır.
:::

::: proof
$\mathfrak{M}$ asal ve $[\varphi] \neq \emptyset$ olsun. O zaman $T \cup \{\exists x \, \varphi\}$'nin bir modeli vardır, dolayısıyla $\exists x \, \varphi \in T$ olur ve en az bir $a$ için $\mathfrak{M} \models \varphi(a)$ olur. @thm:omty-prime-atomic teoreminin 1. maddesi gereğince $\operatorname{tp}(a)$ yalıtılmıştır ve $[\varphi]$ içindedir.

Tersine, yalıtılmış tiplerin yoğun olduğunu varsayalım. Her $n$ için $\Sigma_n(x_1, \dots, x_n)$, $\theta$'nın $S_n(T)$ içinde bir tipi yalıttığı $\neg \theta$ formüllerinin kümesi olsun. $T$'nin bir modelindeki bir $a$ sıralısı, ancak ve ancak $\operatorname{tp}(a)$ yalıtılmış değilse $\Sigma_n$'yi gerçekler. Gerçekten de $\theta$, $\operatorname{tp}(a)$'yı yalıtıyorsa $\theta \in \operatorname{tp}(a)$ olur ve $a$, $\neg \theta$'yı sağlamaz. $a$, bir $p$ tipini yalıtan bir $\theta$'yı sağlıyorsa $a$, $p$'yi gerçekler ve iki tip de tam olduğundan $\operatorname{tp}(a) = p$ olur.

$\Sigma_n$'nin bir kısmi tip olduğunu ve $\varphi$'nin onu $T$ üzerinde yalıttığını varsayalım. O zaman $[\varphi] \neq \emptyset$ olur, dolayısıyla $[\varphi]$, bir $\theta$'nın yalıttığı bir $p$ tipini içerir. @prop:omty-isolated-realized gereğince $T$'nin her modeli $p$'yi gerçekler ve bir gerçeklenişi $\varphi \wedge \theta$'yı sağlar. Ama $\neg \theta \in \Sigma_n$ olduğundan $T \models \forall x \, (\varphi \to \neg \theta)$ olur. Bu bir çelişkidir. Demek ki kısmi tip olan hiçbir $\Sigma_n$ yalıtılmış değildir. @thm:omty-omitting-types gereğince $T$'nin bu $\Sigma_n$'leri atlayan sayılabilir bir $\mathfrak{M}$ modeli vardır ve öbür $\Sigma_n$'leri her model atlar. O zaman $\mathfrak{M}$'nin her sıralısının tipi yalıtılmıştır, dolayısıyla $\mathfrak{M}$ atomiktir ve @thm:omty-prime-atomic teoreminin 2. maddesi gereğince asaldır.
:::

Yoğunluk geçerli değilse tip uzayı büyüktür. Sıradaki lemma bir formül ağacının dallarını sayar ve Kısım 8.8 onu yeniden kullanır.

::: lemma lem:omty-binary-tree (İkili bir formül ağacı)
$\mathcal{L}$ sayılabilir bir dil, $T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi ve $n \geq 1$ olsun. Sıfır ve birlerden oluşan her sonlu $s$ dizisi için şu koşulları sağlayan bir $\varphi_s(x)$ formülü olduğunu varsayalım:

1. $T \cup \{\exists x \, \varphi_s\}$'nin bir modeli vardır;
2. $T \models \forall x \, (\varphi_{s0} \to \varphi_s)$ ve $T \models \forall x \, (\varphi_{s1} \to \varphi_s)$;
3. $T \models \neg \exists x \, (\varphi_{s0} \wedge \varphi_{s1})$.

O zaman $|S_n(T)| = 2^{\aleph_0}$ olur.
:::

::: proof
Sıfır ve birlerden oluşan sonsuz bir $g = (g_0, g_1, \dots)$ dizisi için $g|k = (g_0, \dots, g_{k-1})$ olsun. $\{\varphi_{g|k} : k \in \mathbb{N}\}$'nin sonlu bir parçasını, koşul 2 gereğince, parçadaki en büyük $k$ için $\varphi_{g|k}$ gerektirir. Demek ki koşul 1 gereğince parçanın $T$'nin bir modelinde bir çözümü vardır. Kompaktlık gereğince $T$'nin en az bir modeli bütün kümeyi gerçekler ve bir gerçeklenişin $p_g \in S_n(T)$ tipi her $\varphi_{g|k}$'yi içerir. $g \neq h$ ve $k$, farklı oldukları ilk yer olsun, diyelim $g_k = 0$ ve $h_k = 1$. $s = g|k = h|k$ ile $p_g$ tipi $\varphi_{s0}$'ı, $p_h$ ise $\varphi_{s1}$'i içerir. Koşul 3 gereğince bu formüllerin ortak çözümü yoktur, dolayısıyla $p_g \neq p_h$ olur. Bu, $2^{\aleph_0}$ farklı tip verir. Tersine, $\mathcal{L}$'nin sayılabilir çoklukta formülü vardır ve bir tip bir formül kümesidir, dolayısıyla $|S_n(T)| \leq 2^{\aleph_0}$ olur.
:::

@fig:omty-tree ağacı gösterir.

::: figure fig:omty-tree {fig=f8-omty-tree width=0.8}
İkili bir formül ağacı. Her $\varphi_s$ düğümünün, onu gerektiren ve birbiriyle çelişen iki çocuğu vardır. Her sonsuz dal bir $p_g$ tipi verir ve bir düğümde ayrılan iki dal farklı tipler verir. Resim dört düzeyi gösterir.
:::

::: corollary cor:omty-no-prime-many (Asal model yoksa çok sayıda tip vardır)
$\mathcal{L}$ sayılabilir bir dil ve $T$, asal modeli olmayan tam bir $\mathcal{L}$-teorisi olsun. O zaman $|S_n(T)| = 2^{\aleph_0}$ olan bir $n$ vardır.
:::

::: proof
@thm:omty-prime-exists gereğince bir $S_n(T)$'nin boş olmayan bir $[\varphi]$ temel kümesi hiç yalıtılmış tip içermez. $\varphi_{\emptyset} = \varphi$ olsun. $[\varphi_s] \neq \emptyset$ olan ve $[\varphi_s]$'nin hiç yalıtılmış tip içermediği bir $\varphi_s$ verildiğinde, $[\varphi_s]$ kümesi @prop:omty-isolated-point gereğince tek nokta değildir. İçinde iki $p \neq q$ tipi ve bir $\psi \in p \setminus q$ formülü alın; $\varphi_{s0} = \varphi_s \wedge \psi$ ve $\varphi_{s1} = \varphi_s \wedge \neg \psi$ olsun. $[\varphi_{s0}] \ni p$ ve $[\varphi_{s1}] \ni q$ kümeleri boş değildir ve hiç yalıtılmış tip içermez. @lem:omty-binary-tree lemmasının koşulları sağlanır.
:::

Demek ki sayılabilir bir dilde, her $n$ için sayılabilir çoklukta $n$-tipi olan tam bir teorinin bir asal modeli vardır.

## Örnekler

::: example ex:omty-prime-fields (Cisimlerin asal modelleri)
*Cebirsel kapalı cisimler.* $\overline{\mathbb{Q}}$, $\mathbb{Q}$ üzerinde cebirsel olan karmaşık sayıların cismi olsun. @cor:acfm-complete gereğince tam olan $\operatorname{ACF}_0$'ın bir modelidir. $K \models \operatorname{ACF}_0$ olsun. Asal cismi $\mathbb{Q}$'nun bir kopyasıdır. $\overline{\mathbb{Q}}$, $\mathbb{Q}$ üzerinde cebirsel olduğundan @thm:aclo-uniqueness teoreminin 1. maddesi, $\mathbb{Q}$'nun $K$ içine gömmesini $\overline{\mathbb{Q}}$'nun $K$ içine bir gömmesine genişletir. @cor:acfm-complete sonucunun 2. maddesi gereğince cebirsel kapalı cisimlerin bir içermesi elemanterdir. Demek ki $\overline{\mathbb{Q}}$, $\operatorname{ACF}_0$'ın asal modelidir.

*Gerçek kapalı cisimler.* $\mathbb{R}_{\mathrm{alg}}$, $\mathbb{Q}$ üzerinde cebirsel olan gerçek sayıların sıralı cismi olsun. @cor:rcfm-algebraic-part gereğince $\mathbb{Q}$'nun bir gerçek kapanışıdır ve @cor:rcfm-decidable gereğince $\operatorname{RCF}$ tamdır. $K \models \operatorname{RCF}$ olsun. $K$, $\mathbb{Q}$'yu sıralamasıyla birlikte içerir ve aynı sonuç gereğince $K$'nin $\mathbb{Q}$ üzerinde cebirsel olan elemanları $\mathbb{Q}$'nun bir gerçek kapanışını oluşturur. Gerçek kapanışlar, sıralamayı koruyan bir izomorfizma farkıyla tektir (@thm:rcfm-real-closure). Demek ki $\mathbb{R}_{\mathrm{alg}}$, $K$ içine gömülür ve gerçek kapalı cisimlerin bir içermesi elemanter olduğundan (@cor:rcfm-decidable) gömme elemanterdir. Demek ki $\mathbb{R}_{\mathrm{alg}}$, $\operatorname{RCF}$'nin asal modelidir.
:::

@fig:omty-prime birinci durumu gösterir.

::: figure fig:omty-prime {fig=f8-omty-prime width=0.8}
$\operatorname{ACF}_0$'ın $\overline{\mathbb{Q}}$ asal modeli, üç başka modelin içinde: $\mathbb{Q}(t)$'nin cebirsel kapanışı, $\mathbb{C}$ cismi ve iki bağımsız aşkın elemanı olan bir cismin cebirsel kapanışı. Her ok bir elemanter gömmedir.
:::

Bir asal modelin gömmesinin tek olması gerekmez. Karmaşık eşlenik alma $\overline{\mathbb{Q}}$'yu kendisi üzerine götürür ve onun üzerinde birim dönüşüm değildir, dolayısıyla $\overline{\mathbb{Q}}$'nun $\mathbb{C}$ içine ikinci bir gömmesini verir.

::: example ex:omty-independent (Bağımsız yüklemler)
Tekli bağıntı sembolleriyle $\mathcal{L} = \{P_0, P_1, P_2, \dots\}$ olsun. Ayrık sonlu $I, J \subseteq \mathbb{N}$ kümeleri için $\gamma_{I, J}(x)$, $\bigwedge_{i \in I} P_i(x) \wedge \bigwedge_{j \in J} \neg P_j(x)$ olsun. $T$, böyle bütün $I, J$ ve her $k \geq 1$ için en az $k$ elemanın $\gamma_{I, J}$'yi sağladığını söylesin.

*$T$ tamdır.* $m$'yi sabit tutun ve $T_m$, $T$'nin $I \cup J \subseteq \{0, \dots, m-1\}$ olan aksiyomlarının kümesi olsun. $\{P_0, \dots, P_{m-1}\}$ dilinde $T_m$'nin sayılabilir bir modeli, $I \cup J = \{0, \dots, m-1\}$ olan $\gamma_{I, J}$'lerin tanımladığı $2^m$ kümeye ayrılır ve bunların her biri sayılabilir sonsuzdur. Böyle iki model, bu parçaları eşleştiren bir dönüşümle izomorftur. Demek ki $T_m$, $\aleph_0$ büyüklüğünde kategoriktir ve sonlu modeli yoktur; Vaught testi (@thm:mstr-vaught) gereğince tamdır. $\mathcal{L}$'nin bir cümlesi, bir $m$ için yalnızca $P_0, \dots, P_{m-1}$'den söz eder, dolayısıyla $T_m \subseteq T$ ona karar verir.

*Hiçbir $1$-tip yalıtılmış değildir.* $\varphi(x)$, $T$'nin sayılabilir bir $\mathfrak{M}$ modelinde bir $b$ çözümü olan bir formül olsun ve $P_0, \dots, P_{m-1}$, $\varphi$'nin sembollerini içersin. $M$'nin, $I \cup J = \{0, \dots, m-1\}$ olan bir $\gamma_{I, J}$ ile tanımlanan ve $b$'yi içeren $D$ parçası sonsuzdur ve $P_m$ içinde elemanlar ile $P_m$ dışında elemanlar içerir. $M$'nin, böyle her parçayı kendisi üzerine götüren birebir ve örten bir dönüşümü, $\{P_0, \dots, P_{m-1}\}$'e indirgemenin bir otomorfizmasıdır, dolayısıyla $\varphi$'yi korur. Bunlardan biri $b$'yi, $P_m(b) \leftrightarrow \neg P_m(b')$ olan bir $b'$ elemanına götürür. Demek ki $\varphi$, $T$ modülünde ne $P_m(x)$'i ne de $\neg P_m(x)$'i gerektirir ve $\varphi$, $S_1(T)$ içinde hiçbir tipi yalıtmaz.

Demek ki $[x = x]$ hiç yalıtılmış tip içermez ve @thm:omty-prime-exists gereğince $T$'nin asal modeli yoktur. Gerçekten de $S_1(T)$'nin $2^{\aleph_0}$ noktası vardır: $P_i(x)$ olan $i$ indislerinin her $X \subseteq \mathbb{N}$ kümesi için bir tane.
:::

::: check chk:omty-prime

1. $(\mathbb{Q}, <)$'nun uç noktasız yoğun sıralamaların teorisinin bir asal modeli olduğunu gösterin.
2. $\mathbb{R}$, $\operatorname{RCF}$'nin bir asal modeli midir? $\mathbb{C}$, $\operatorname{ACF}_0$'ın bir asal modeli midir?
3. @ex:omty-independent örneğinde teorinin, asal modeli olmadığı hâlde, neden sayılabilir bir modeli vardır?
:::
