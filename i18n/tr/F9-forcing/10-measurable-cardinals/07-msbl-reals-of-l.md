---
title: L ne kadar küçülür
source: content/F9-forcing/10-measurable-cardinals/07-msbl-reals-of-l.md
source_hash: "ecbfd5ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Scott teoremi, ölçülebilir bir kardinal varsa $\mathbf{L}$'nin her şey olmadığını söyler. İlk eksik kümenin nerede olduğunu söylemez. Bu kümenin rankı büyük olabilirdi. Bu kısımda onu en altta buluyoruz: hemen hemen bütün gerçek sayılar eksiktir. Daha önce olduğu gibi, bir *gerçek sayı* $\omega$'nın bir alt kümesidir ya da bu alt kümenin $2^\omega$ içindeki karakteristik fonksiyonudur.

## Küçük parçalı büyük alt modeller

Yöntem model teorisinden gelir. Büyüklüğü $\kappa$ olan ve küçük bir $P$ parçası bulunan bir yapı alın. Aşağı doğru Löwenheim-Skolem teoremiyle küçük elemanter alt yapılar bulabiliriz. Burada ise $\kappa$ elemanlı, yani *büyük* olan ve yine de $P$'nin yalnızca az sayıda elemanını içeren bir alt yapı istiyoruz. Ölçülebilir bir kardinal için bunu Kısım 10.3'teki bölüntü teoremi verir.

::: lemma lem:msbl-rowbottom-model (Sayılabilir parçalı büyük bir alt model)
$\kappa$ ölçülebilir bir kardinal olsun. $\mathfrak{A}$, sayılabilir bir dil için, evreni $A$'nın büyüklüğü $\kappa$ olan bir yapı olsun ve $P \subseteq A$ için $|P| < \kappa$ olsun. O zaman evreni $B$'nin büyüklüğü $\kappa$ olan öyle bir $\mathfrak{B} \preccurlyeq \mathfrak{A}$ elemanter alt yapısı vardır ki $B \cap P$ sayılabilirdir.
:::

::: proof
Bu, kısmın en zor ispatıdır. İlk okumada atlayabilirsiniz.

*Skolem fonksiyonları.* Dilin her $\varphi(y, x_1, \dots, x_n)$ formülü için öyle bir $h_\varphi : A^n \to A$ fonksiyonu seçin ki, $\mathfrak{A} \models \varphi[b, \bar{a}]$ olan bir $b$ varsa $h_\varphi(\bar{a})$ böyle bir $b$ olsun. $x_i$ değişkenleri olmayan bir formüle, içinde geçmeyen bir değişken verilir, böylece $n \ge 1$ olur. $T$, $n \ge 1$ olmak üzere $t : A^n \to A$ fonksiyonlarından oluşan, $t(a_1, \dots, a_n) = a_i$ izdüşümlerini ve bütün $h_\varphi$ fonksiyonlarını içeren ve bileşke altında kapalı olan en küçük küme olsun. $T$ kümesi sayılabilirdir. $X \subseteq A$ boş değilse, $t \in T$ ve $\bar{a}$ $X$'ten olmak üzere bütün $t(\bar{a})$ değerlerinin kümesi, Tarski-Vaught testi (@thm:lsk-tarski-vaught) gereğince bir elemanter alt yapının evrenidir.

*Renkler.* Birebir örten bir $e : \kappa \to A$ fonksiyonunu ve $\kappa$ üzerinde normal bir $U$ ultrafiltresini sabit tutalım. $n$ değişkenli her $t \in T$ için $[\kappa]^n$ içindeki kümeleri boyarız. $\xi_1 < \dots < \xi_n$ için şöyle tanımlayalım:
$$ F_t(\{\xi_1, \dots, \xi_n\}) = \begin{cases} t(e(\xi_1), \dots, e(\xi_n)) & \text{eğer bu eleman şu kümedeyse: } P, \\ * & \text{değilse,} \end{cases} $$ {#eq:msbl-term-color}
burada $*$ fazladan bir renktir. En çok $|P| + 1 < \kappa$ renk vardır. @thm:msbl-rowbottom gereğince $F_t$ için homojen olan bir $H_t \in U$ kümesi vardır. $H = \bigcap_{t \in T} H_t$ olsun. $T$ sayılabilir olduğundan $H \in U$ ve dolayısıyla $|H| = \kappa$ olur.

*Alt model.* $B$, $t \in T$ ve $\xi_1, \dots, \xi_n \in H$ olmak üzere bütün $t(e(\xi_1), \dots, e(\xi_n))$ değerlerinin kümesi olsun. O zaman $B$ bir $\mathfrak{B}$ elemanter alt yapısının evrenidir ve her $\xi \in H$ için $e(\xi) \in B$ olur. Demek ki $|B| = \kappa$.

*Sayılabilir parça.* $b \in B \cap P$ olsun, yani $b = t(e(\xi_1), \dots, e(\xi_n))$. $\xi_1, \dots, \xi_n$ ordinalleri herhangi bir sırada olabilir ve bazıları eşit olabilir. Farklı olanları artan sırayla $\eta_1 < \dots < \eta_m$ diye yazın. O zaman $b = t'(e(\eta_1), \dots, e(\eta_m))$ olur; burada $t'$, içine bazı izdüşümler konmuş $t$'dir. Bu $t'$, $T$'dedir. Demek ki $b = F_{t'}(\{\eta_1, \dots, \eta_m\})$ olur ve bu, $F_{t'}$'nün $[H]^m$ üzerinde aldığı tek renktir. Dolayısıyla $b$, $t'$ tarafından belirlenir ve $B \cap P$'nin en çok $|T| = \aleph_0$ elemanı vardır.
:::

## L'nin gerçek sayıları

Şimdi lemmayı $(L_\kappa, \in)$ yapısına ve $P = \mathcal{P}(\omega) \cap \mathbf{L}$ parçasına uyguluyoruz. Gerisini yoğunlaşma lemması yapar. Bu lemma, gerçek sayıları yerinden oynatmadan alt modeli bir araya çeker.

::: theorem thm:msbl-reals-of-l (Yalnızca sayılabilir çoklukta gerçek sayı inşa edilebilirdir)
Ölçülebilir bir kardinal varsa, $\mathbf{L}$'deki gerçek sayıların kümesi sayılabilirdir.
:::

::: proof
$\kappa$ ölçülebilir ve $P = \mathcal{P}(\omega) \cap \mathbf{L}$ olsun. $\mathbf{L}$ içinde uygulanan @lem:gchl-subsets gereğince $P$'nin her elemanı, $\delta = \omega_1^{\mathbf{L}} \le \omega_1 < \kappa$ için $L_\delta$'dadır. Demek ki $P \subseteq L_\kappa$. $|L_\kappa| = \kappa$ olur ve $\kappa$ güçlü limit olduğundan $|P| \le 2^{\aleph_0} < \kappa$ olur. @lem:msbl-rowbottom-model gereğince $(X, \in) \preccurlyeq (L_\kappa, \in)$ olan öyle bir $X$ vardır ki $|X| = \kappa$ olur ve $X \cap P$ sayılabilirdir.

@prop:cstr-l-kappa, madde 2 gereğince yoğunlaşma lemmasının $\sigma$ cümlesi $L_\kappa$'da doğrudur. Demek ki @thm:gchl-condensation gereğince $X$'in $\pi$ çöküşü, $X$'ten bir $L_\beta$'ya bir izomorfizmadır; burada $\beta \le \kappa$. $|L_\beta| = |X| = \kappa$ olduğundan $\beta = \kappa$ olur. Demek ki $\pi$, $(X, \in)$'dan $(L_\kappa, \in)$'nun tamamına bir izomorfizmadır.

$0, 1, 2, \dots$ sayıları ve $\omega$ kümesi $L_\kappa$'da tanımlanabilirdir. Demek ki bunlar $X$'tedir ve $\omega \cup \{\omega\}$, $X$'in geçişken bir alt kümesidir. Yoğunlaşma lemmasının 2. maddesi gereğince $\pi$ bu kümenin her elemanını sabit bırakır.

Şimdi $x \in P$ olsun. O zaman $x \in L_\kappa$ olur, dolayısıyla en az bir $y \in X$ için $x = \pi(y)$ olur. $x \subseteq \omega = \pi(\omega)$ ve $\pi$ bir izomorfizma olduğundan, “$y \subseteq \omega$” $X$'te ve dolayısıyla $L_\kappa$'da doğrudur. Demek ki $y \subseteq \omega \subseteq X$ ve $x = \pi(y) = \{\pi(n) : n \in y\} = y$ olur. Dolayısıyla $x \in X \cap P$. Bu, $P \subseteq X \cap P$ olduğunu gösterir ve $P$ sayılabilirdir.
:::

@fig:msbl-small-l durumu gösteriyor. $\mathbf{L}$'nin içinde $P$ kümesi gerçek doğrunun tamamıdır ve orada sayılamazdır. $\mathbf{V}$'de ise sayılabilir bir nokta kümesidir. Özel olarak Lebesgue ölçüsü $0$'dır ve $\mathbf{L}$'de olmayan bir gerçek sayı vardır.

::: figure fig:msbl-small-l {fig=f9-msbl-small-l width=0.85}
$\mathbf{V}$'nin gerçek doğrusunda sayılabilir bir nokta kümesi olarak $\mathbf{L}$'nin gerçek sayılarının kümesi. Sağda yükseklikler: $\omega_1^{\mathbf{L}}$ sayılabilir bir ordinaldir ve asıl $\omega_1$, $\mathbf{L}$'nin erişilemez bir kardinalidir.
:::

Aynı ispat daha fazlasını verir ve $\omega_1^{\mathbf{L}}, \omega_2^{\mathbf{L}}, \dots$ adlarının sayılabilir ordinallerin adları olduğu ortaya çıkar.

::: corollary cor:msbl-omega-one ($\omega_1$, L'de erişilemezdir)
Ölçülebilir bir kardinal var olsun. O zaman $\mathcal{P}(\alpha) \cap \mathbf{L}$ her sayılabilir $\alpha$ ordinali için sayılabilirdir ve “$\omega_1^{\mathbf{V}}$ erişilemez bir kardinaldir” önermesi $\mathbf{L}$'de doğrudur.
:::

::: proof
Sonlu bir $\alpha$ için $\mathcal{P}(\alpha)$ kümesi sonludur. $\omega \le \alpha < \omega_1$ olsun. Son ispatı $P = \mathcal{P}(\alpha) \cap \mathbf{L}$ ile yineleriz ve dile her $\xi \le \alpha$ için bir sabit ekleriz. Dil yine sayılabilirdir. $\omega_1$ ordinali $\mathbf{L}$'de bir kardinaldir ve $\alpha \subseteq \omega_1$ olur. Demek ki $\mathbf{L}$ içinde @lem:gchl-subsets gereğince $P \subseteq L_{\omega_2} \subseteq L_\kappa$ elde ederiz. $|P| \le 2^{\aleph_0} < \kappa$ olur. Lemmadaki $X$ kümesi, sabitler sayesinde $\alpha + 1$'i kapsar. Demek ki $\pi$, $\alpha \cup \{\alpha\}$ kümesinin her elemanını sabit bırakır ve önceki gibi her $x \in P$, $X$'tedir. Demek ki $P$ sayılabilirdir.

$\theta = \omega_1^{\mathbf{V}}$ olsun. Bu, $\mathbf{V}$'de ve dolayısıyla $\mathbf{L}$'de düzenli ve sayılamaz bir kardinaldir. $\mu < \theta$, $\mathbf{L}$'nin bir kardinali olsun. $\mathbf{L}$'de $\mathcal{P}(\mu) \cap \mathbf{L}$ kümesinden $(2^\mu)^{\mathbf{L}}$ ordinaline birebir örten bir fonksiyon vardır. İspatın birinci kısmına göre bu ordinal $\mathbf{V}$'de sayılabilirdir, dolayısıyla $(2^\mu)^{\mathbf{L}} < \theta$ olur. Demek ki $\theta$, $\mathbf{L}$'de bir güçlü limittir.
:::

Bunu Bölüm 6 ile karşılaştırın. Zorlama ile $\mathbf{L}$'ye gerçek sayılar ekleyebiliriz, ama Cohen'in kısmi sıralı kümesini kullanırsak $\omega_1^{\mathbf{L}}$ bir kardinal olarak kalır. Sürekliliğin çok üstündeki ölçülebilir bir kardinal, $\omega_1^{\mathbf{L}}$'yi sayılabilir yapar. Gerçek sayıların çok üstündeki bir küme hakkındaki bir önerme, gerçek sayılar hakkında bir şeyi karara bağlar.

## Sıfır diyez

Bu sonuçların daha keskin bir biçimi vardır ve bu biçim yalnızca doğal sayılardan oluşan bir kümeye ihtiyaç duyar. Onu ispatsız ifade ediyoruz; teorinin tamamı F16'dadır. $\lambda$ bir limit ordinal olsun. Bir $I \subseteq \lambda$ kümesine, her $\varphi(x_1, \dots, x_n)$ formülü ve $I$ içindeki bütün $\xi_1 < \dots < \xi_n$ ve $\eta_1 < \dots < \eta_n$ için aşağıdaki denklik sağlanıyorsa $L_\lambda$ için bir *ayırt edilemezler* kümesi denir:
$$ (L_\lambda, \in) \models \varphi[\xi_1, \dots, \xi_n] \iff (L_\lambda, \in) \models \varphi[\eta_1, \dots, \eta_n] . $$ {#eq:msbl-indiscernible}

::: definition def:msbl-zero-sharp (Sıfır diyez)
$L_\lambda$'nın sayılamaz bir ayırt edilemezler kümesi olacak şekilde bir $\lambda$ limit ordinali varsa, $0^\#$ *vardır* deriz. Bu durumda, bütün $n$'ler için, $(L_{\omega_\omega}, \in)$ içinde $x_1 = \omega_1, \dots, x_n = \omega_n$ için doğru olan bütün $\varphi(x_1, \dots, x_n)$ formüllerinin numaralarından oluşan $0^\#$ kümesine **sıfır diyez** (zero sharp) denir.
:::

Burada her formülün, sabit bir kodlamayla verilen bir numarası vardır, dolayısıyla $0^\#$ bir gerçek sayıdır. Ölçülebilir bir $\kappa$ kardinali böyle ayırt edilemezleri hemen verir. Her sonlu $\{\xi_1 < \dots < \xi_n\} \subseteq \kappa$ kümesini, $L_\kappa$'da $\xi_1, \dots, \xi_n$ için doğru olan formüllerin kümesiyle boyayın. En çok $2^{\aleph_0} < \kappa$ renk vardır. @thm:msbl-rowbottom, madde 2 gereğince büyüklüğü $\kappa$ olan homojen bir $H$ vardır ve $H$ bir ayırt edilemezler kümesidir.

::: theorem thm:msbl-silver (Silver)
$0^\#$'nin var olduğunu varsayalım. O zaman ordinallerden oluşan ve şu özellikleri taşıyan kapalı ve sınırsız bir $I$ sınıfı vardır. Bu sınıf $\mathbf{V}$'nin her sayılamaz kardinalini içerir ve her sayılamaz $\kappa$ kardinali için $I \cap \kappa$ kümesi, $L_\kappa$ için bir ayırt edilemezler kümesidir. Bütün sayılamaz $\kappa < \lambda$ kardinalleri için $(L_\kappa, \in) \preccurlyeq (L_\lambda, \in)$ olur ve $\kappa$ ile $\lambda$, $\mathbf{L}$'de erişilemezdir.
:::

Jack Silver bunu tezinde ispatladı [@silver1971]. İspat ve ayrıca karşıt yön, [@jech2003, Bölüm 18] ve [@kanamori2003, Kısım 9] kitaplarında vardır. Demek ki $0^\#$ varsa, $\mathbf{L}$, $\mathbf{V}$'nin $\aleph_1, \aleph_2, \dots$ kardinallerini birbirinden ayırt edemez. $0^\#$ gerçek sayısı $\mathbf{L}$'de değildir. $0^\#$ yoksa, Ronald Jensen'in bir teoremi $\mathbf{L}$'nin kesin bir anlamda $\mathbf{V}$'ye yakın olduğunu söyler [@jech2003, Bölüm 18]. Bu kitaptaki hiçbir ispat bunu kullanmaz.

::: check chk:msbl-reals-of-l
1. @thm:msbl-reals-of-l ispatında, olağan aşağı doğru Löwenheim-Skolem teoremi neden işe yaramaz? Bu teorem, $X \cap P$ sayılabilir olacak şekilde bir $X$ verir.
2. $\mathfrak{A} = (L_\kappa, \in)$ olsun ve $P$, $\kappa$'nın altındaki bütün ordinallerin kümesi olsun. Bu $P$ için lemmadaki gibi bir $\mathfrak{B}$ var mıdır? İspat nerede başarısız olur?
3. $0^\#$ varsa, $\aleph_\omega^{\mathbf{V}}$ $\mathbf{L}$'de düzenli bir kardinal midir? $\mathbf{V}$'de tekil olduğu hâlde bu nasıl olabilir?
:::
