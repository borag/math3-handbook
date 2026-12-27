---
title: Gerçek sayı kümelerinin sınıfları
source: content/F9-forcing/11-descriptive-determinacy/02-dsdt-classes.md
source_hash: "e6d6b8f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gerçek sayı kümelerini, onları tanımlamak için neye ihtiyaç duyduğumuza göre sınıflandırırız. Bu kısım, sayılabilir seçimle birlikte ZF'yi kullanır (@sec:cho-weak-forms).

## Uzaylar

Doğal sayıların bütün dizilerinin $\mathcal{N} = \omega^\omega$ uzayını (@def:cplt-baire-sequence-space) ve bunun, bit dizilerinden oluşan kapalı alt kümesi $\mathcal{C} = 2^\omega$'yı, yani *Cantor uzayı*nı kullanırız. Bu bölümde $\mathcal{N}$'nin bir elemanına *gerçek sayı* denir. Doğal sayıların sonlu dizilerinin kümesi $\omega^{<\omega}$'dır. $s \in \omega^{<\omega}$ dizisinin uzunluğu $\operatorname{len}(s)$, $s$ dizisinin ardından $t$ gelince oluşan dizi $s^\frown t$ ve $x$'in ilk terimlerinden oluşan dizi $x \restriction n$ ile gösterilir; burada $n$ tane terim, $x$ dizisinden alınır. $s \in \omega^{<\omega}$ için şu küme,

$$ [s] = \{x \in \mathcal{N} : s \subseteq x\} , $$

$s$ ile başlayan bütün $x$'lerin kümesi olsun. Bu kümeler temel açık kümelerdir. $[s]$'nin tümleyeni başka temel açık kümelerin bir birleşimidir, bu yüzden her $[s]$ aynı zamanda kapalıdır.

@thm:cplt-nn-irrationals gereğince $\mathcal{N}$ uzayı, $(0, 1)$ içindeki irrasyonel sayılara homeomorftur. Demek ki sayılabilir bir küme farkıyla doğrudan söz ediyoruz. $\mathcal{N}^k$ çarpımlarını da kullanırız. Bunlar $\mathcal{N}$'ye homeomorftur: iki $x$ ve $y$ dizisini tek bir $x_0, y_0, x_1, y_1, \dots$ dizisi olarak yazarız. Bir $m$ doğal sayısı $(m, 0, 0, \dots)$ dizisi sayılır. Aşağıda $X$ bu uzaylardan biridir.

## Borel kümeleri

Açık kümelerle başlar, sayılabilir birleşimlere ve tümleyenlere izin veririz. Bu, düzeyler verir.

::: definition def:dsdt-borel (Borel hiyerarşisi)
$1 \le \alpha < \omega_1$ için $X$'in alt kümelerinin $\boldsymbol{\Sigma}^0_\alpha$, $\boldsymbol{\Pi}^0_\alpha$ ve $\boldsymbol{\Delta}^0_\alpha$ sınıfları özyinelemeyle tanımlanır:

- bir küme açıksa $\boldsymbol{\Sigma}^0_1$ kümesidir;
- bir kümenin tümleyeni $\boldsymbol{\Sigma}^0_\alpha$ ise küme $\boldsymbol{\Pi}^0_\alpha$ kümesidir;
- $\alpha > 1$ için bir küme, her $A_i$ en az bir $\beta_i < \alpha$ için $\boldsymbol{\Pi}^0_{\beta_i}$ olmak üzere, bir $\bigcup_{i \in \omega} A_i$ birleşimiyse $\boldsymbol{\Sigma}^0_\alpha$ kümesidir;
- bir küme hem $\boldsymbol{\Sigma}^0_\alpha$ hem $\boldsymbol{\Pi}^0_\alpha$ ise $\boldsymbol{\Delta}^0_\alpha$ kümesidir.

Buna **Borel hiyerarşisi** (Borel hierarchy) denir ve üyeleri $X$'in *Borel kümeleri*dir.
:::

Demek ki $\boldsymbol{\Pi}^0_1$ kümeleri kapalıdır. $\boldsymbol{\Sigma}^0_2$ kümeleri kapalı kümelerin sayılabilir birleşimleri, $\boldsymbol{\Pi}^0_2$ kümeleri ise açık kümelerin sayılabilir kesişimleridir. $\beta < \alpha$ ise her $\boldsymbol{\Sigma}^0_\beta$ ya da $\boldsymbol{\Pi}^0_\beta$ kümesi $\boldsymbol{\Delta}^0_\alpha$ kümesidir. $\beta = 1$ için bu doğrudur, çünkü her açık küme kapalı $[s]$ kümelerinin sayılabilir bir birleşimidir.

Borel kümeleri sayılabilir birleşimler ve tümleyenler altında kapalıdır, bu yüzden $\omega_1$ adımında yeni küme gelmez. Bunu görmek için $A_i$'nin düzeyi $\alpha_i$ olsun. Sayılabilir seçim gereğince $\omega_1$ düzenlidir, bu yüzden $\alpha = \sup_i (\alpha_i + 1)$ sayılabilirdir ve $\bigcup_i A_i$ kümesinin düzeyi en çok $\alpha$'dır. Sürekli ters görüntüler düzeyi korur: $f : X \to Y$ sürekli ve $B \subseteq Y$ kümesi $\boldsymbol{\Sigma}^0_\alpha$ ise, tümevarımla $f^{-1}(B)$ de $\boldsymbol{\Sigma}^0_\alpha$ kümesidir. @fig:dsdt-hierarchy düzeyleri gösterir.

::: example ex:dsdt-infinitely-many (Sonsuz çoklukta bir)
$P \subseteq \mathcal{C}$, içinde sonsuz çoklukta bir bulunan dizilerin kümesi olsun. Demek ki her $n$ için $x_m = 1$ olan bir $m > n$ vardır ve şu eşitlik geçerlidir:
$$ P = \bigcap_{n \in \omega} \ \bigcup_{m > n} \{x \in \mathcal{C} : x_m = 1\} . $$ {#eq:dsdt-infinitely-many}
Ortadaki kümeler açıktır, bu yüzden $P$ bir $\boldsymbol{\Pi}^0_2$ kümesidir. $\boldsymbol{\Sigma}^0_2$ kümesi değildir. Kapalı $F_i$ kümeleriyle $P = \bigcup_i F_i$ olduğunu varsayalım. $P$'nin tümleyeni sayılabilirdir, bu yüzden tek noktalı sayılabilir sayıda kapalı kümenin birleşimidir. Bu kapalı kümeler birlikte $\mathcal{C}$'yi örter. Her birinin içi boştur, çünkü hem $P$ hem de tümleyeni her $[s]$ ile kesişir. Bu, Baire kategori teoremiyle (@thm:baire-category) çelişir.
:::

::: figure fig:dsdt-hierarchy {fig=f9-dsdt-hierarchy width=0.98}
Sınıflar. Her sınıf, sağındaki bütün sınıfların içindedir. Borel kümelerinin $\omega_1$ düzeyi vardır. Onlardan sonra projektif sınıflar gelir.
:::

Bir $U \subseteq \mathcal{N} \times X$ kümesinin *kesitleri* $U_a = \{x \in X : (a, x) \in U\}$ kümeleridir. $U$ kümesi, bir $\Gamma$ küme sınıfının içindeyse ve kesitleri tam olarak $X$'in $\Gamma$ içinde olan alt kümeleriyse, bu sınıf için *evrensel*dir. Böyle bir küme, düzeylerin farklı olduğunu gösterir.

$a \in \mathcal{N}$ için $(a)_i$, $m \mapsto a(\langle i, m \rangle)$ gerçek sayısı olsun; burada $\langle i, m \rangle$ ikililerin hesaplanabilir bir numaralandırmasıdır. Demek ki bir $a$ gerçek sayısı, gerçek sayıların bir $(a)_0, (a)_1, \dots$ dizisini kodlar.

::: proposition prop:dsdt-borel-strict (Düzeyler farklıdır)
$1 \le \alpha < \omega_1$ için $\boldsymbol{\Sigma}^0_\alpha$ sınıfının evrensel bir kümesi vardır ve gerçek sayıların en az bir $\boldsymbol{\Sigma}^0_\alpha$ kümesi $\boldsymbol{\Pi}^0_\alpha$ değildir.
:::

::: proof
*Evrensel kümeler.* $X = \mathcal{N}$ olsun ve $s_0, s_1, \dots$, $\omega^{<\omega}$ kümesinin bir listesi olsun. $\alpha = 1$ için, $a(i) = 1$ ve $s_i \subseteq x$ olan bir $i$ varsa $(a, x) \in U^1$ olsun. $\alpha > 1$ olsun ve $\beta_0, \beta_1, \dots$, $1 \le \beta < \alpha$ olan $\beta$ ordinallerinin, her $\beta$'nın sonsuz kez geçtiği bir listesi olsun. $((a)_i, x) \notin U^{\beta_i}$ olan bir $i$ varsa $(a, x) \in U^\alpha$ olsun. $(a, x) \mapsto ((a)_i, x)$ dönüşümü süreklidir, bu yüzden $U^\alpha$ bir $\boldsymbol{\Sigma}^0_\alpha$ kümesidir. Düzeyleri $\boldsymbol{\Pi}^0_{\gamma_j}$ olan $A_j$ kümelerinin her birleşimi bir kesittir: farklı $j$'ler için $\beta_i = \gamma_j$ olan farklı $i$'ler alın, $(a)_i$ olarak da $A_j$'nin tümleyeninin bir kodunu alın. Öbür $i$'ler için $(a)_i$ bütün uzayın bir kodu olsun.

*Köşegen.* $D = \{x : (x, x) \in U^\alpha\}$ olsun. Bu küme, sürekli bir ters görüntü olarak $\boldsymbol{\Sigma}^0_\alpha$ kümesidir. $D$'nin tümleyeni $\boldsymbol{\Sigma}^0_\alpha$ olsaydı bir $U^\alpha_a$ kesiti olurdu. O zaman $a \in D \iff (a, a) \in U^\alpha \iff a \notin D$ olurdu, bu bir çelişkidir.
:::

## İzdüşümler

Lebesgue 1905'te, düzlemdeki bir Borel kümesinin bir doğruya izdüşümünün bir Borel kümesi olduğunu yazdı [@lebesgue1905]. Bu yanlıştır. İzdüşümler yeni bir sınıf oluşturur (@fig:dsdt-analytic).

::: definition def:dsdt-projective (Analitik ve projektif kümeler)
Bir $A \subseteq X$ kümesi için şu koşulu sağlayan kapalı bir $F \subseteq X \times \mathcal{N}$ kümesi varsa, $A$'ya **analitik küme** (analytic set) ya da $\boldsymbol{\Sigma}^1_1$ kümesi denir:
$$ x \in A \quad \Longleftrightarrow \quad \text{öyle bir } y \in \mathcal{N} \text{ vardır ki } (x, y) \in F . $$ {#eq:dsdt-projection}
$n \ge 1$ için, tümleyeni $\boldsymbol{\Sigma}^1_n$ olan bir küme $\boldsymbol{\Pi}^1_n$ kümesidir. Bir $A \subseteq X$ kümesi, bir $\boldsymbol{\Pi}^1_n$ kümesi olan $B \subseteq X \times \mathcal{N}$'nin izdüşümüyse $\boldsymbol{\Sigma}^1_{n + 1}$ kümesidir; yani $x \in A$ ancak ve ancak en az bir $y$ için $(x, y) \in B$ ise geçerlidir. Bir küme hem $\boldsymbol{\Sigma}^1_n$ hem $\boldsymbol{\Pi}^1_n$ ise $\boldsymbol{\Delta}^1_n$ kümesidir. En az bir $n$ için $\boldsymbol{\Sigma}^1_n$ olan bir kümeye **projektif küme** (projective set) denir. $\boldsymbol{\Pi}^1_1$ kümelerine *koanalitik* denir. (Bu sözcüklerin analitik fonksiyonlarla bir bağlantısı yoktur.)
:::

::: figure fig:dsdt-analytic {fig=f9-dsdt-analytic width=0.8}
Bir $A$ analitik kümesi, kapalı bir $F$ kümesinin gölgesidir. Bir $x$ noktasının üstündeki doğru $F$ ile kesişiyorsa nokta $A$'dadır. Bu doğru üzerindeki $y$ noktası bir tanıktır. Bir $x'$ noktasının bütün doğrusu $F$'yi ıskalıyorsa nokta $A$'da değildir.
:::

Kâğıt üzerindeki bir resim burada yanıltabilir: düzlemdeki kapalı ve *sınırlı* bir kümenin gölgesi kapalıdır. Ama $\mathcal{N}$ kompakt değildir.

Birçok kitapta analitik küme, bir Polonya uzayının sürekli bir görüntüsüdür. Bu aynı şeydir. $A$ boş değilse ve sürekli bir $f$ için $A = f(\mathcal{N})$ ise, $f$'nin grafiği kapalıdır ve $A$ onun izdüşümüdür. Boş olmayan bir Polonya uzayı $\mathcal{N}$'nin sürekli bir görüntüsüdür (@thm:cplt-polish-image) ve kapalı $F$ kümesi, @eq:dsdt-projection içindeki hâliyle, bir Polonya uzayıdır.

## Bir makinenin yazabileceği kodlar

Kümeler teorisinin modelleri hakkındaki sorular için bir tanımın hangi *parametre*yi kullandığını bilmeliyiz. Bir $Z$ kümesi üzerinde bir *ağaç*, $Z$'nin elemanlarının sonlu dizilerinden oluşan ve her üyesinin her başlangıç dilimini içeren bir kümedir. Bir $T$ ağacının bir *dal*ı, bütün $n$'ler için $z \restriction n \in T$ koşulunu sağlayan sonsuz bir $z$ dizisidir; burada koşul her $n$ için istenir ve $[T]$ dalların kümesidir. İkililerin sonlu bir dizisini, aynı uzunlukta dizilerin bir $(s, t)$ ikilisi olarak yazarız. Demek ki $\omega \times \omega$ üzerindeki bir $T$ ağacı için şu geçerlidir:

$$ [T] = \{(x, y) \in \mathcal{N}^2 : (x \restriction n, y \restriction n) \in T \text{ her sayı için: } n\} . $$ {#eq:dsdt-branches}

$[T]$ kümesi kapalıdır. Her kapalı $F \subseteq \mathcal{N}^2$ kümesi bu biçimdedir; burada $T$, $(x, y) \in F$ olmak üzere bütün $(x \restriction n, y \restriction n)$ ikililerinin kümesidir. $\mathcal{N}^k$'nin alt kümeleri için aynı yolla $\omega^k$ üzerindeki ağaçları kullanırız.

$a \in \mathcal{N}$ olsun. Sayılar ile sonlu diziler arasındaki bir bağıntıya, ona karar veren bir program varsa *$a$'dan karar verilebilir* denir. Program $a(i)$ değerlerini sorabilir ve her girdide sonlu sayıda adımdan sonra durur.

::: definition def:dsdt-lightface (Parametreli sınıflar)
$a \in \mathcal{N}$ olsun. Bir $A \subseteq \mathcal{N}^k$ kümesi, $\omega^k \times \omega$ üzerinde $a$'dan karar verilebilir bir $T$ ağacı için $[T]$'nin izdüşümüyse $\Sigma^1_1(a)$ kümesidir. $\Pi^1_n(a)$, $\Sigma^1_{n + 1}(a)$ ve $\Delta^1_n(a)$ sınıfları, @def:dsdt-projective içindeki gibi, bundan tümleyenler ve izdüşümlerle elde edilir. $a = (0, 0, 0, \dots)$ ise $\Sigma^1_n$, $\Pi^1_n$ ve $\Delta^1_n$ yazarız. Bu ince harfler bir **ince yazılı sınıf**ın (lightface class) adıdır, kalın harfli sınıflar ise *kalın yazılı*dır.
:::

$\omega \times \omega$ üzerindeki her ağaç en az bir $a$'dan karar verilebilirdir, çünkü bir gerçek sayı ağacın elemanlarını listeleyebilir. Demek ki bir küme ancak ve ancak en az bir $a$ için $\Sigma^1_n(a)$ ise $\boldsymbol{\Sigma}^1_n$ kümesidir. Ama yalnızca sayılabilir sayıda küme $\Sigma^1_n$ kümesidir, çünkü yalnızca sayılabilir sayıda program vardır.

$x, y, \dots$ gerçek sayıları hakkındaki bir önermeyi, $x, y, \dots$ ve $a$ değerlerini kullanan bir programın karar verdiği bağıntılardan “ve”, “ya da”, “değil” ve doğal sayılar üzerindeki niceleyicilerle elde ediyorsak, bu önermeye *$a$'ya göre aritmetik* denir. @ex:dsdt-infinitely-many içindeki tanım bunlardan biridir: her $n$ için $x_m = 1$ olan bir $m > n$ vardır.

::: proposition prop:dsdt-closure (Sınıflar için kurallar)
$a \in \mathcal{N}$ ve $n \ge 1$ olsun.

1. $a$'ya göre aritmetik olan her küme $\Delta^1_1(a)$ kümesidir.
2. $\Sigma^1_n(a)$ ve $\Pi^1_n(a)$, sonlu birleşimler ve kesişimler altında, ayrıca “bir $m \in \omega$ vardır” ve “bütün $m \in \omega$ için” niceleyicileri altında kapalıdır.
3. $\Sigma^1_n(a)$, “bir $y \in \mathcal{N}$ vardır” altında, $\Pi^1_n(a)$ ise “bütün $y \in \mathcal{N}$ için” altında kapalıdır.
4. $A$ bu sınıflardan birindeyse ve bir program $f(x)$'in değerlerini $x$ ve $a$'nın değerlerinden hesaplıyorsa, $f^{-1}(A)$ aynı sınıftadır.
5. $\Sigma^1_n(a)$ ve $\Pi^1_n(a)$ içindeki kümeler $\Delta^1_{n + 1}(a)$ kümeleridir.

Kurallar kalın yazılı sınıflar için de geçerlidir. Orada $f$ herhangi bir sürekli dönüşüm olabilir ve sayılabilir birleşimler ile kesişimler $\boldsymbol{\Sigma}^1_n$ ve $\boldsymbol{\Pi}^1_n$ dışına çıkarmaz. Demek ki her Borel kümesi $\boldsymbol{\Delta}^1_1$ kümesidir.
:::

::: proof
*Bir normal biçim.* Bir $A$ kümesi ancak ve ancak şu koşulu sağlayan bir $R$ bağıntısı varsa $\Sigma^1_1(a)$ kümesidir:
$$ x \in A \iff \exists y \, \forall k \ R(x, y, k) , $$ {#eq:dsdt-normal-form}
burada bir program $R(x, y, k)$'ye, $k$'den ve $x$, $y$ ve $a$'nın değerlerinden karar verir. Her ağaç böyle bir $R$ verir. Tersine, programı aynı $n$ uzunluğunda dizilerin bir $(s, t)$ ikilisi üzerinde, her $k < n$ için ve en çok $n$ adım boyunca çalıştırın. $s$ ve $t$'nin dışında kalan bir terim sorarsa programı durdurun. $T$, programın hiçbir zaman “hayır” demediği ikililerin kümesi olsun. O zaman $T$, $a$'dan karar verilebilir bir ağaçtır. Bir $(x, y)$ ikilisi ancak ve ancak $R(x, y, k)$ bütün $k$'ler için geçerliyse bir daldır, çünkü bir “hayır” sonlu sayıda adımdan sonra gelirdi.

*$n = 1$ durumu.* Niceleyicileri birleştiririz. “Bir $m$ vardır” için $m$'yi $y$'nin önüne yazarız. “Bir $z$ vardır” için $y$ ve $z$'yi bir gerçek sayıda kodlarız. “Bütün $m$ için” niceleyicisinde şunu kullanırız:
$$ \forall m \, \exists y \, \forall k \ R(x, m, y, k) \iff \exists z \, \forall m \, \forall k \ R(x, m, (z)_m, k) , $$ {#eq:dsdt-skolem}
burada sayılabilir seçim her $m$ için $y$'yi seçer ve bir $(m, k)$ ikilisinin kodu iki niceleyiciden bir niceleyici yapar. (Kural 1 için seçim gerekli değildir: $y$ bir doğal sayıdır ve en küçüğünü alırız.) “Ya da” ve “ve”, $m \in \{0, 1\}$ üzerindeki niceleyicilerdir. Hesaplanabilir bir $f(x)$'i $R$'ye koyarsak bir program ona yine karar verir. Demek ki 2 ile 4 arasındaki kurallar $\Sigma^1_1(a)$ için, tümleyenlerle de $\Pi^1_1(a)$ için geçerlidir. Bir programın karar verdiği bağıntılar her iki sınıftadır, bu yüzden kural 2 ile her aritmetik küme de öyledir.

*$n$'den $n + 1$'e adım.* Bir $\Sigma^1_{n + 1}(a)$ kümesi, $B$ kümesi $\Pi^1_n(a)$ içinde olmak üzere $\exists y \, B(x, y)$ biçimindedir ve $\Pi^1_n(a)$ kuralları sağlar. Aynı formüller bunları $\Sigma^1_{n + 1}(a)$ için ispatlar.

*Kural 5.* Bir gerçek sayı üzerinde, formülde geçmeyen bir niceleyici ekleyebiliriz. Demek ki her $\Sigma^1_n(a)$ kümesi $\Pi^1_{n + 1}(a)$ kümesidir ve her $\Pi^1_n(a)$ kümesi $\Sigma^1_{n + 1}(a)$ kümesidir. $\forall k \, R$ kümesi aritmetiktir, bu yüzden $\Pi^1_1(a)$ kümesidir. Demek ki $\exists y \, \forall k \, R$ bir $\Sigma^1_2(a)$ kümesidir ve gerisi tümleyenler ve izdüşümlerle, tümevarımla çıkar.

*Kalın yazılı sınıflar.* Sürekli bir dönüşüm en az bir $a$'dan hesaplanabilirdir: bir gerçek sayı, $f([s]) \subseteq [t]$ olan $(s, t)$ ikililerini listeleyebilir. Her $m$ için $A_m$ bir $\Sigma^1_n(a_m)$ kümesi olsun. Bir $a$ gerçek sayısı bütün $a_m$'leri ve programların numaralarını kodlar. O zaman $\{(m, x) : x \in A_m\}$ bir $\Sigma^1_n(a)$ kümesidir ve kural 2 uygulanır. Açık ve kapalı kümeler, @eq:dsdt-normal-form biçiminin $y$ içermeyen durumu gereğince analitiktir, bu yüzden bütün Borel kümeleri analitiktir. Tümleyenleri Borel kümesidir, bu yüzden onlar da analitiktir.
:::

## Borel olmayan bir analitik küme

::: theorem thm:dsdt-analytic-not-borel (Suslin)
Analitik kümeler için evrensel olan bir $\Sigma^1_1$ kümesi $U \subseteq \mathcal{N} \times \mathcal{N}$ vardır. $D = \{x : (x, x) \in U\}$ kümesi analitiktir ve koanalitik değildir. Demek ki bir Borel kümesi değildir.
:::

::: proof
$(s, t) \mapsto \langle s, t \rangle$, aynı uzunluktaki sonlu dizilerin ikililerinin hesaplanabilir bir numaralandırması olsun. $a \in \mathcal{N}$ için $T_a$, $(s, t)$ ikililerinden, $a(\langle s \restriction i, t \restriction i \rangle) = 0$ eşitliğini bütün $i \le \operatorname{len}(s)$ için sağlayanların kümesi olsun. Her $T_a$ bir ağaçtır ve her ağaç en az bir $a$ için $T_a$'dır. Şu küme verilsin:
$$ U = \{(a, x) : \exists y \, \forall i \ a(\langle x \restriction i, y \restriction i \rangle) = 0\} . $$ {#eq:dsdt-universal}
Bu, @eq:dsdt-normal-form biçimindedir, bu yüzden $U$ bir $\Sigma^1_1$ kümesidir. Kesitleri $[T_a]$ kümelerinin izdüşümleridir. Bunlar gerçek sayıların bütün analitik kümeleridir.

Kural 4 gereğince $D$ kümesi analitiktir. Tümleyeninin analitik olduğunu varsayalım. O zaman tümleyen bir $U_a$ kesitidir ve şunu elde ederiz:
$$ a \in D \iff (a, a) \in U \iff a \in U_a \iff a \notin D , $$ {#eq:dsdt-diagonal}
bu bir çelişkidir. Bir Borel kümesinin tümleyeni Borel kümesidir, dolayısıyla analitiktir. Demek ki $D$ bir Borel kümesi değildir.
:::

Aynı ispat her düzey için işe yarar. $V$, $\boldsymbol{\Sigma}^1_n$ sınıfından olan $\mathcal{N}^2$ alt kümeleri için evrenselse, $(a, x)$ ikililerinden, en az bir $y$ için $(a, x, y) \notin V$ koşulunu sağlayanların kümesi $\boldsymbol{\Sigma}^1_{n + 1}$ için evrenseldir. Demek ki projektif hiyerarşinin her düzeyinde yeni kümeler vardır.

::: check chk:dsdt-classes
1. Her sayının en çok sonlu kez geçtiği $x \in \mathcal{N}$ dizilerinin kümesi için tanım hangi düzeyi verir?
2. Gerçek sayıların sayılabilir bir kümesi neden $\boldsymbol{\Sigma}^0_2$ kümesidir?
3. $(x, y)$ ikililerinden, $y$'nin $x$'in bir yeniden düzenlemesi olduğu ikililerin kümesi: bunu gerçek sayılar üzerinde bir niceleyiciyle yazın. Onu böyle bir niceleyici olmadan da yazabilir misiniz?
4. @thm:dsdt-analytic-not-borel ispatında, tümleyeni yerine $D$'nin kendisi için neden bir çelişki elde etmeyiz?
:::
