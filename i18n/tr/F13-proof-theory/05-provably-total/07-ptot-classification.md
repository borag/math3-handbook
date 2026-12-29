---
title: Sınıflandırma
source: content/F13-proof-theory/05-provably-total/07-ptot-classification.md
source_hash: "ce6e327c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım bölümün iki yarısını birleştirir. Bir yanda $\mathsf{PA}$, $\alpha < \varepsilon_0$ olan her $F_\alpha$'nın tam olduğunu ispatlar. Öbür yanda $\mathsf{PA}$ içindeki bütün ispatlar durur ve bunların her birinin @sec:gent-names anlamında bir adı vardır. Böyle bir addan bir çalışma süresi okuyacağız.

## Bir ispatta tanık aramak

$\theta$'nın yalnızca sınırlı niceleyicileri olmak üzere, $\mathsf{PA}$'nın $\forall x \, \exists y \, \theta(x, y)$ cümlesini ispatladığını varsayalım. Verilen bir $x$ için bir $y$'yi nasıl bulabiliriz? Bir yol $y = 0, 1, 2, \dots$ değerlerini test etmektir. Bu işler, ama ne kadar beklememiz gerektiğini söylemez. Başka bir yol ispatın içine bakmaktır. İspat her örnek için bir neden içermelidir, demek ki bir tanık bilmelidir.

Bunun için en iyisi kesmesiz bir türetimdir. İşte küçük bir tanesi.

::: example ex:ptot-ladder (Merdiven nerede biter?)
0 sayısı 2'den küçüktür, 5 sayısı değildir. Demek ki $x < 2$ olan ve $x + 1 < 2$ olmayan bir $x$ vardır. Sekuent olarak bu şudur:
$$ \neg \, 0 < 2 , \quad \exists x \, (x < 2 \wedge \neg \, x + 1 < 2) , \quad 5 < 2 . $$
Bunu, @lem:gent-induction lemmasındaki tarağın bir dişi türetir. Bu dişte $\exists$ için, aşağıdan yukarıya 4, 3, 2, 1, 0 sayılarıyla beş adım vardır. $m$ sayılı adımdan sonra, parçaları $m < 2$ ve $\neg \, m + 1 < 2$ olan bir tümel evetleme gelir.

Son sekuentten yukarı çıkar ve doğruyu ararız. Birinci ve üçüncü formül yanlıştır, demek ki neden ikincide olmalıdır. Son adım “$x = 4$ alın” der. $4 < 2 \wedge \neg \, 5 < 2$ doğru mudur? Hayır, ilk parçası yanlıştır. Bu yüzden $4 < 2$ içeren öncüle gideriz. Orada son adım “3 alın” der ve ilk parça olan $3 < 2$ yine yanlıştır. Aynı biçimde 2'yi de geride bırakırız. Sonra adım “1 alın” der ve $1 < 2 \wedge \neg \, 2 < 2$ doğrudur. 1 tanığıyla dururuz. @fig:ptot-false-path yolu gösterir.
:::

::: figure fig:ptot-false-path {fig=f13-ptot-false-path width=1.0}
@ex:ptot-ladder içindeki dişin aşağıdan yukarıya geçilen yolu. Her kutuda, bütün sekuentlerde bulunmayan formüller ve kutunun ordinali vardır. Soldaki kutular varlık formülü için adımlar, sağdaki kutular bir parçası yanlış olan tümel evetlemelerdir. En üstteki kutuda, örneğin doğru olduğu 1 sayısı vardır.
:::

Bunu işleten neydi? Her sekuentte, $\exists x$ içeren dışında bütün formüller yanlıştı. Bir kuralın altında yanlış bir formül varsa, yeni formülün de yanlış olduğu bir öncülü vardır. Demek ki her zaman devam edebiliriz. Bir aksiyoma varamayız, çünkü bir aksiyom doğru bir formül içerir. Ordinaller de düşer, bu yüzden sonsuza kadar devam edemeyiz. Tek çıkış yolu, uygun bir sayıyla $\exists x$ için bir adımdır.

## Yanlışlar yolu

Şimdi bunu adlar için kesin hâle getiriyoruz. @def:gent-names tanımından, bir $h$ adının sonsuz dallı bir türetim için sonlu bir kod olduğunu hatırlayın. $h$'den son kuralı $\operatorname{rule}(h)$, son sekuenti $\operatorname{End}(h)$, bir $o(h)$ ordinali, yalnızca hiç kesme yoksa 0 olan bir $c(h)$ sayısı ve öncüllerin $h[j]$ adları hesaplanır.

$\mathcal{L}_A$'nın, başka serbest değişkeni olmayan, değilleme normal biçimindeki sınırlı bir $\theta(x, y)$ formülünü sabitleyin. Sınırlı bir $\forall z < t$ niceleyicisi $\forall z \, (\neg \, z < t \vee \dots)$ yerine, $\exists z < t$ de $\exists z \, (z < t \wedge \dots)$ yerine geçer. *Küçük formül* ile, $\theta$'nın bir alt formülünde serbest değişkenlerin yerine sayılar koyarak elde edilen, değer biçimindeki kapalı bir formülü kastediyoruz. Sonlu sayıda alt formül vardır ve bunların her biri, sayılar arasında bir bağıntı olarak okunduğunda ilkel özyinelemelidir. Demek ki küçük bir formülün doğru olup olmadığına, kodundan, ilkel özyinelemeli bir fonksiyon karar verir.

$n$ bir sayı olsun. $c(h) = 0$ ise ve $\operatorname{End}(h)$'nin her formülü ya $\exists y \, \theta(n, y)$ ya da yanlış bir küçük formülse $h$ adı $n$ *için iyidir*. $n$ için iyi bir $h$ adının *yanlışlar yolu*, şu kuralla verilen $h_0 = h, h_1, h_2, \dots$ dizisidir. $\operatorname{rule}(h_i)$, esas formülü $\exists y \, \theta(n, y)$ olan ve $\theta(n, k)$'nin doğru olduğu bir $k$ sayısıyla yapılan bir $\exists$ adımıysa yol biter ve $k$ onun *tanığıdır*. Değilse $h_{i + 1} = \operatorname{next}(h_i)$ olur; burada $\operatorname{next}$, son kurala göre bir öncül seçer:

| $\operatorname{rule}(h)$ | $\operatorname{next}(h)$ |
| --- | --- |
| tekrar, $\vee$, $\exists$ | tek parça olan $h[0]$ |
| esas formülü $A \wedge B$ olan $\wedge$ | $A$ yanlışsa $h[0]$, değilse $h[1]$ |
| esas formülü $\forall z \, (\neg \, z < t \vee A(z))$ olan ω-kuralı | $A(j)$'nin yanlış ve $j < t$ olduğu en küçük $j$ için $h[j]$ |

Öbür bütün durumlarda $\operatorname{next}(h) = h$ olsun. Tanım, $\exists y \, \theta(n, y)$ formülünün yanında neden yalnızca sınırlı niceleyiciler istediğimizi gösterir. ω-kuralında sonsuz sayıda öncül vardır ve en az birinin örneği yanlıştır. Onu $t$'nin altında bir aramayla buluruz.

::: lemma lem:ptot-false-path (Yanlışlar yolu) {lean="none: planned in math3-lean for a calculus as an inductive type"}
$h$, $n$ için iyi olsun.

1. $h$'nin yanlışlar yolundaki bütün adlar $n$ için iyidir. Yol sonludur ve $\theta(n, k)$'nin doğru olduğu bir $k$ tanığıyla biter.
2. Yolun uzunluğundan küçük bütün $i$'ler için $o(h_{i + 1}) < o(h_i)$.
3. Yalnızca $\theta$'ya bağlı olan, kesin artan ve ilkel özyinelemeli, şu özelliği taşıyan bir $g$ fonksiyonu vardır. $m$, $h$'nin koduysa, yoldaki her $i \ge 1$ için $h_i$'nin kodu ve $o(h_i)$'nin normu en çok $g^{(i)}(m)$'dir.
:::

::: proof

1. $h_i$, $n$ için iyi olsun ve yolun $h_i$'de bitmediğini varsayalım. Kuralları tek tek ele alır ve @thm:gent-names teoremini kullanırız. $\operatorname{End}(h_i[j])$'nin formülleri, yardımcı formül dışında, $\operatorname{End}(h_i)$'dedir. Demek ki yalnızca bu formüle bakmamız gerekir.

   - *Aksiyom.* Bu olanaksızdır. Burada $X$ yoktur, bu yüzden bir aksiyom doğru bir literal içerir. $\exists y \, \theta(n, y)$ formülü bir literal değildir ve öbür bütün formüller yanlıştır.
   - *Kesme.* $c(h_i) = 0$ olduğundan bu olanaksızdır.
   - *Tekrar.* Yardımcı formül yoktur.
   - *$\vee$.* Esas formül $A \vee B$ yanlış bir küçük formüldür. Demek ki $A$ ve $B$ yanlıştır ve küçüktür.
   - *$\wedge$.* Esas formül $A \wedge B$ yanlıştır. Demek ki $A$ ya da $B$ yanlıştır ve $\operatorname{next}$, yanlış olanı içeren bir öncülü alır.
   - *$\exists$.* Esas formül yanlış bir küçük formülse onun her örneği yanlış bir küçük formüldür. Esas formül, $k$ sayısıyla $\exists y \, \theta(n, y)$ ise yardımcı formül $\theta(n, k)$'dir. Bu, küçük bir formüldür ve yol burada bitmediği için yanlıştır.
   - *ω-kuralı.* Esas formül, yanlış bir küçük formül olan $\forall z \, (\neg \, z < t \vee A(z))$'dir. Demek ki $A(j)$'nin yanlış olduğu bir $j < t$ vardır. O zaman $\neg \, j < t \vee A(j)$ yanlış bir küçük formüldür ve $j$ numaralı öncülün yardımcı formülüdür.

   Her durumda $h_{i + 1}$, $h_i$'nin bir parçasıdır, $n$ için iyidir ve ordinali daha küçüktür. Kodlar iyi sıralıdır, bu yüzden yol sonludur. Yalnızca bir tanıkla bitebilir.

2. Bu, 1. maddenin ispatında gösterildi.
3. $\operatorname{rule}$, $\operatorname{End}$, $o$ ve $h, j \mapsto h[j]$ fonksiyonları ilkel özyinelemelidir, küçük formüllerin doğruluğu da öyledir. Demek ki $\operatorname{next}$, adların kodları üzerinde bir fonksiyon olarak, ilkel özyinelemelidir. ($z$ bir adın kodu değilse $\operatorname{next}(z) = 0$ olsun.) Şöyle tanımlayalım:
$$ g(x) = x + 1 + \sum_{z \le x} \bigl( \operatorname{next}(z) + N(o(\operatorname{next}(z))) \bigr) . $$ {#eq:ptot-speed}
$h_i$'nin $z$ kodunun en çok $g^{(i)}(m)$ olduğunu varsayalım. Bu, $i = 0$ için doğrudur. $h_{i + 1}$'in kodu ve ordinalinin normu, $g(z)$ toplamının iki terimidir. Demek ki ikisi de en çok $g(z) \le g^{(i + 1)}(m)$'dir.
:::

Demek ki $o(h) > o(h_1) > o(h_2) > \dots$, $g$ ve $m$ için denetimli bir azalan dizidir. Lemmanın ispatı yine merdivendir. Yeni olan, ordinalin düşmesi dışında hiçbir şeyin olmadığı yinelemelerdir. Kesmeli bir addan elde edilen kesmesiz bir adda bunlardan çok sayıda vardır.

## Bir teorem ve adı

Sınırları toplamadan önce bir teoremi ispatından bir tanığa kadar izleyelim. Fonksiyon $n \mapsto \lfloor n / 2 \rfloor$'dir. Teorem, her sayının çift sayı ya da tek sayı olduğunu söyler:
$$ \forall x \, \exists y \; \bigl( x = 2 \cdot y \; \vee \; x = S(2 \cdot y) \bigr) . $$ {#eq:ptot-half}

::: example ex:ptot-half (Bir sayının yarısı)
$\mathsf{PA}$, @eq:ptot-half cümlesini $x$ üzerinde tümevarımla ispatlar. $x = 0$ için $y = 0$ alın. $x = 2y$ ise $S(x) = S(2y)$ olur ve aynı $y$, $S(x)$ için iş görür. $x = S(2y)$ ise $S(x) = 2 \cdot S(y)$ olur ve $S(y)$ iş görür. Bu, $\exists y \, (\dots)$ formülü için tümevarım aksiyomunu ve $+$ ile $\cdot$ için dört aksiyomu kullanır.

*İspatın $g$ adı.* Önce, teoremin bu beş aksiyomun değillemelerinden sonlu bir türetimi gelir. Sonra bu beş aksiyom, $\mathsf{Ind}(B)$ ve $\mathsf{T}(B_j)$ adlarıyla kesilir. Sonucun son sekuenti @eq:ptot-half, ordinali $\omega + 9$, kesme rankı 7'dir. En büyük kesme formülü tümevarım aksiyomudur. Onun rankı 6'dır ve bir adın $c$ sayısı, kesme formüllerinin ranklarından büyüktür.

*Kesmesiz ad.* Öne yedi $\mathsf{E}$ işareti koyarız. $g_0 = \mathsf{E}^7 g$ adı için $c(g_0) = 0$'dır ve ordinali, en üstünde $\omega + 9$ olan, $\omega$'nın yedi kuvvetinden oluşan bir kuledir.

*Girdi.* Şimdiye kadar girdi yoktu. $n$ girdisi için, $C$ olarak @eq:ptot-half formülüyle $h = \mathsf{I}^n_C(g_0)$ terslenmesini alırız. Son sekuenti $\exists y \, (n = 2 \cdot y \vee n = S(2 \cdot y))$'dir ve hepsi budur. Demek ki $h$, $n$ için iyidir. Bir terslenme ordinali değiştirmez. Bu yüzden $o(h)$ bütün $n$ için aynı kuledir ve $n$ ile yalnızca $h$'nin kodu büyür.

*Yol.* Yanlışlar yolunu bir programla izleriz. $n = 0, 1, \dots, 6$ için yolda $16 n + 23$ ad vardır. Sonuncudan önceki bütün kurallar yinelemedir, son kural da $\lfloor n / 2 \rfloor$ sayısıyla bir $\exists$ adımıdır. $n = 6$ için 119 addan sonra 3 tanığını elde ederiz. İş, yinelemelerin içinde gizlidir. Bunların sayısı $n$ ile büyür, çünkü tarağın $n$ numaralı dişi, tümevarım adımını $n$ kez kullanır.
:::

Program, fonksiyonun yarıya bölme olduğunu bilmez. Elinde yalnızca ad ve parçaların kuralları vardır. Aynı biçimde, bir $\forall x \, \exists y \, \theta$ cümlesinin $\mathsf{PA}$ içindeki her ispatı bir fonksiyon için bir programdır. Ordinal onun çalışma süresini sınırlar.

## Teorem

Bir yazmaç programının bir girdideki *çalışma süresi* ile, çalışmasının ilk durma konfigürasyonuna kadarki adım sayısını kastediyoruz.

::: theorem thm:ptot-classification ($\mathsf{PA}$'nın ispatlanabilir biçimde tam fonksiyonları) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
Bir $f \colon \mathbb{N} \to \mathbb{N}$ fonksiyonu için aşağıdakiler denktir.

1. $f$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır.
2. $f$'yi hesaplayan öyle bir program ve $\varepsilon_0$'dan küçük öyle bir $\alpha$ kodu vardır ki her $n$ için $n$ girdisindeki çalışma süresi en çok $F_\alpha(n + 1)$'dir.

Üstelik $\mathsf{PA} \vdash \mathrm{Tot}(\bar{e})$ ise $e$ programının kendisi için böyle bir $\alpha$ vardır.
:::

Bir ispattan bir sınıra giden yolun beş adımı vardır:

1. $\mathrm{Tot}(\bar{e})$'nin $\mathsf{PA}$ içinde bir ispatı;
2. onun için kesmesiz bir ad;
3. bu adın $n$ girdisi için terslenmesi;
4. yeni adın, denetimli ordinalleriyle birlikte yanlışlar yolu;
5. bu yolun uzunluğu için sınır ve ondan çalışma süresi için bir sınır.

::: proof
*Bir ispattan bir sınıra.* $\mathsf{PA} \vdash \mathrm{Tot}(\bar{e})$ olsun. $\mathrm{Run}(\bar{e}, x, s)$'nin $\mathcal{L}_A$'ya çevirisi, $\mathsf{PA}$ içinde denklik farkıyla, bir $\Sigma_1$ formülüdür ve aynı sayılar için doğrudur. Bu formül, $\rho$ sınırlı bir formül olmak üzere $\exists \vec{w} \, \rho(x, s, \vec{w})$ olsun. Bu değişkenlerin hepsine bir sınır koyarız:
$$ \theta(x, y) \; = \; \exists s < S(y) \; \exists \vec{w} < S(y) \; \rho(x, s, \vec{w}) . $$
O zaman $\mathsf{PA}$, $\forall x \, \exists y \, \theta(x, y)$ cümlesini ispatlar: $y$ olarak $s, \vec{w}$ sayılarının en büyüğünü alın. $\theta(n, k)$ doğruysa da $e$'nin $n$ girdisi üzerindeki çalışmasını kodlayan bir $s \le k$ vardır.

*Ad.* $C$, $\forall x \, \exists y \, \theta(x, y)$ cümlesi olsun. @prop:gent-calculus gereğince $\mathsf{PA}$'nın $B_1, \dots, B_r$ aksiyomları ve $\neg B_1, \dots, \neg B_r, C$'nin sonlu bir türetimi vardır. @thm:gent-consistency teoreminin ispatındaki gibi, aksiyomları $\mathsf{T}(B_j)$ ve $\mathsf{Ind}(B_j)$ adlarıyla keser ve kesme rankı 0 olana kadar öne $\mathsf{E}$ işaretleri koyarız. Bu, $\operatorname{End}(g_0) = C$ ve $c(g_0) = 0$ olan bir $g_0$ adı verir. Her $n$ için şöyle tanımlayalım:
$$ h(n) = \mathsf{I}_C^n(g_0) . $$
@def:gent-names gereğince $h(n)$'nin son sekuenti $\exists y \, \theta(n, y)$'dir ve $c(h(n)) = 0$'dır. Demek ki $h(n)$, $n$ için iyidir. Ordinali $\gamma = o(g_0)$'dır. Bu, $\varepsilon_0$'dan küçük bir koddur ve $n$'ye bağlı değildir. $h(n)$ adının $m(n)$ kodu, $n$'nin ilkel özyinelemeli bir fonksiyonudur.

*Sınırlar.* $l(n)$, $h(n)$'nin yanlışlar yolundaki adım sayısı, $k(n)$ onun tanığı, $g$ de @lem:ptot-false-path lemmasının fonksiyonu olsun. Yoldaki ordinaller, $\gamma$'dan başlayan, $g$ ve $m(n)$ için denetimli bir azalan dizidir. @thm:ptot-controlled gereğince, yalnızca $\gamma$ ve $g$'ye bağlı öyle bir $\beta < \varepsilon_0$ vardır ki
$$ l(n) \le F_\beta(m(n) + 1) . $$ {#eq:ptot-path-length}
Yoldaki son adın kodu en çok $G(l(n), m(n))$'dir; burada $G(i, m) = g^{(i)}(m)$, $i$ ve $m$'nin ilkel özyinelemeli bir fonksiyonudur. $k(n)$ tanığı son kuralın bir parçasıdır ve bu adın koduna ilkel özyinelemeli olarak bağlıdır. Son olarak, çalışmayı kodlayan bir $s \le k(n)$ vardır ve çalışmanın uzunluğu $s$'nin ilkel özyinelemeli bir fonksiyonudur. Demek ki çalışma süresi, $t(k) = \max \{ \operatorname{lh}(s) : s \le k \}$ ilkel özyinelemeli fonksiyonu için en çok $t(k(n))$'dir. Çalışma süresi için, ilkel özyinelemeli fonksiyonlardan ve $F_\beta$'nın bir kullanımından oluşan bir bileşke olan bir sınır bulduk. (Buradaki her ilkel özyinelemeli fonksiyonun yerine, bütün argümanlarda artan daha büyük birini koyun.) @lem:ptot-bounds gereğince bunun, $\alpha < \varepsilon_0$ olmak üzere bir $F_\alpha(n + 1)$ sınırı vardır.

*Bir sınırdan bir ispata.* $e$, $f$'yi en çok $F_\alpha(n + 1)$ çalışma süresiyle hesaplasın. @prop:ptot-other-program gereğince $\mathsf{PA}$, $\mathrm{Tot}(\bar{e})$'yi ispatlamıyor olabilir. Bu yüzden $f$ için başka bir program alırız. Bu programın bir saati vardır. $n$ girdisinde önce, @eq:ptot-hardy-step kuralıyla, $(\omega^\alpha, n + 1)$'den kod 0 olana kadar yürür. $b$ sondaki sayı olsun. Sonra $e$'yi $n$ üzerinde $b$ adım çalıştırır. $e$ o zamana kadar durmuşsa $e$'nin çıktısını, durmamışsa 0 yazdırır.

@thm:ptot-hardy gereğince $b = F_\alpha(n + 1)$. Demek ki süre her zaman yeterince uzundur ve yeni program $f$'yi hesaplar. Bu, @lem:ptot-search lemmasının şunlar için arama programıdır:
$$ R(n, i) \colon \; \operatorname{cd}(\hat{\omega}^{\bar{\alpha}}, n + 1, i) = 0 , \qquad u(n, i) = \text{çıktı; program } e \text{, girdi } n \text{, adım sayısı } \operatorname{nb}(\hat{\omega}^{\bar{\alpha}}, n + 1, i) \text{; çıktı yoksa } 0 . $$
$b$ adım sonraki konfigürasyon $n$ ve $b$'ye ilkel özyinelemeli olarak bağlıdır, demek ki $u$ bir fonksiyon sembolüdür. @thm:ptot-fast-total gereğince $\mathsf{PA}$, $\forall n \, \exists i \, R(n, i)$ cümlesini ispatlar. Demek ki @lem:ptot-search gereğince yeni program $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır.
:::

İkinci kısma bir kez daha bakın. $\mathsf{PA}$'nın saatin yeterince uzun çalıştığını bilmesi gerekmez. Yalnızca saatin durduğunu ispatlar. Çıktının $f(n)$ olduğu, program hakkında bir olgudur ve @def:ptot-provably-total bunun bir ispatını istemez.

Teorem büyüklükten değil, zamandan söz eder. Değerleri küçük olan bir fonksiyon uzun bir süre gerektirebilir ve o zaman, hiçbir şey büyümediği hâlde $\mathsf{PA}$ onda başarısız olur. Öte yandan teorem makinenin türüne pek bağlı değildir. Başka bir makinenin, bir yazmaç programının işini, girdinin ve eski sürenin ilkel özyinelemeli bir fonksiyonu olan bir sürede yapabildiğini ve bunun ters yönde de geçerli olduğunu varsayalım. O zaman @lem:ptot-bounds gereğince aynı sınıf ortaya çıkar.

$\alpha$ yerine $k$ doğal sayılarıyla teorem, bildiğimiz bir sınıfı betimler. Bir fonksiyon ancak ve ancak en az bir $k$ için, onu $F_k(n + 1)$ süresi içinde hesaplayan bir program varsa ilkel özyinelemelidir. Soldan sağa: @lem:ptot-search lemmasının ispatındaki $P_f$ programının çalışma süresi ilkel özyinelemelidir ve @prop:ptot-primitive-recursive onu, @lem:ptot-bounds lemmasının 3. maddesindeki gibi sınırlar. Sağdan sola: $F_k$ ilkel özyinelemeli olduğundan saatli program da ilkel özyinelemelidir. Bu, @sec:ptot-fast kısmında eksik kalan “ise” yönüdür. @fig:ptot-classes sınıfları gösterir.

::: figure fig:ptot-classes {fig=f13-ptot-classes width=0.95}
İç içe tam fonksiyon sınıfları. İçten dışa doğru: ilkel özyinelemeli fonksiyonlar, zaman sınırı $\omega^\omega$'nın altında olan fonksiyonlar, $\mathsf{PA}$'nın ispatlanabilir biçimde tam fonksiyonları ve bütün hesaplanabilir tam fonksiyonlar. İlk üç sınıfın her birinin kenarında, hiyerarşinin o sınıfın dışında kalan bir fonksiyonu durur: $F_\omega$, $F_{\omega^\omega}$ ve $F_{\varepsilon_0}$.
:::

## Dışarıda kalan ilk fonksiyon

@fig:ptot-classes içinde henüz tanımlamadığımız bir fonksiyon vardır. $\varepsilon_0$ ordinali, $e_0 = \omega$, $e_{k + 1} = \omega^{e_k}$ kulelerinin limitidir. Bunları onun temel dizisi olarak alırız, yani $\varepsilon_0[n] = e_n$, ve şöyle tanımlarız:
$$ F_{\varepsilon_0}(n) = F_{e_n}(n) . $$ {#eq:ptot-epsilon}

::: corollary cor:ptot-epsilon ($\mathsf{PA}$, $\varepsilon_0$'da durur) {lean="none: Mathlib has no Peano arithmetic with its proofs"}

1. $f$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tamsa $\varepsilon_0$'dan küçük öyle bir $\alpha$ kodu vardır ki bütün $n$ için $f(n) \le F_\alpha(n + 1)$ olur.
2. $F_{\varepsilon_0}$ tam ve hesaplanabilirdir ve $\varepsilon_0$'dan küçük her $\alpha$ kodu için $F_\alpha$'ya ve $n \mapsto F_\alpha(n + 1)$'e baskındır.
3. $F_{\varepsilon_0}$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tam değildir: $\mathsf{PA}$, onu hesaplayan hiçbir program için, programın her girdide durduğunu ispatlamaz.
4. @eq:ptot-ends eşitliğindeki $D$ ile ve bütün kodları dolaşan $a$ ile $\forall a \, D(a)$ cümlesi doğrudur ve $\mathsf{PA}$ onu ispatlamaz.
:::

::: proof

1. Bir yazmaç programının bir adımı, bir yazmaca en çok 1 ekler. Demek ki çıktısı en çok, girdi ile çalışma süresinin toplamıdır. Teorem gereğince en az bir $\alpha$ için $f(n) \le n + F_\alpha(n + 1)$ olur ve @lem:ptot-bounds iddiayı verir.
2. Her $n$ için $F_{e_n}(n)$ sayısı vardır, çünkü $e_n$ bir koddur. $e_n$ kodu $n$'den hesaplanabilir, sonra Hardy yürüyüşü değeri hesaplar. $\alpha < \varepsilon_0$ olsun ve $\alpha < e_r$ olan bir $r$ alın. $n \ge \max(1, r, N(\alpha))$ ise $\alpha < e_r \le e_n$ ve @thm:ptot-domination gereğince $F_\alpha(n) < F_{e_n}(n) = F_{\varepsilon_0}(n)$ olur. $n \ge 1$ için ayrıca
$$ F_\alpha(n + 1) \le F_\alpha(F_\alpha(n)) \le F_{\alpha + 1}(n) , $$ {#eq:ptot-shift}
ve $F_{\varepsilon_0}$, $F_{\alpha + 1}$'e baskındır.

3. $F_{\varepsilon_0}$ ispatlanabilir biçimde tam olsaydı, 1. madde gereğince en az bir $\alpha$ ve bütün $n$ için en çok $F_\alpha(n + 1)$ olurdu. Oysa 2. madde gereğince büyük $n$ için bundan büyüktür.
4. Her Hardy yürüyüşü bittiği için $D(a)$ her $a$ kodu için doğrudur. $n \mapsto \hat{\omega}^{e_n}$ fonksiyonu kodlar üzerinde ilkel özyinelemelidir. $\mathsf{PA}$'nın $\forall a \, D(a)$ cümlesini ispatladığını varsayalım. O zaman $\forall n \, \exists i \, \operatorname{cd}(\hat{\omega}^{e_n}, n, i) = 0$ cümlesini ispatlar. Demek ki @lem:ptot-search gereğince $(\omega^{e_n}, n)$'den yürüyen program ispatlanabilir biçimde tamdır. Bu program $F_{\varepsilon_0}$'ı hesaplar ve bu, 3. madde ile çelişir.
:::

Neyi varsaydık? Yukarıdaki sonucun “$\mathsf{PA}$ tutarlıdır” gibi bir hipotezi yoktur. Olağan matematikte, yani kümeler teorisinde çalıştık. Orada kodlar iyi sıralıdır (@thm:onot-order-type), bu yüzden yanlışlar yolları ve yürüyüşler biter. $\mathsf{PA} \vdash \mathrm{Tot}(\bar{e})$'nin $\mathrm{Tot}(e)$'nin doğruluğunu gerektirdiğinin ispatı yalnızca bunu kullandı. $\mathsf{PA}$'nın bütün aksiyomlarının $\mathbb{N}$ içinde doğru olduğu, dolayısıyla teoremlerinin de öyle olduğu da söylenebilir. Her iki argüman da $\mathsf{PA}$'nın ispatlamadığı bir şey kullanır.

Sonucu Bölüm 4 ile karşılaştırın. Orada ispatlanamayan cümle, ispatlardan söz eden $\mathrm{Con}_{\mathsf{PA}}$'ydı. Burada, bir programcıya üç satırda açıklanabilecek bir özyineleme hakkında bir cümle vardır. Belirli bir programın her zaman durduğunu söyler. Program durur ve $\mathsf{PA}$ bunu ispatlayamaz. Bölüm 6'da aynı fonksiyon, sayılar, ağaçlar ve boyamalar hakkındaki cümlelerin arkasına gizlenir.

::: check chk:ptot-classification

1. $\operatorname{End}(h)$'nin formülleri $\exists y \, \theta(2, y)$ ve $\forall z \, (\neg \, z < 3 \vee z < 1)$ olsun ve $h$'nin son kuralı ω-kuralı olsun. Yanlışlar yolu hangi öncülü alır?
2. Yolun ilk ordinali neden $n$ girdisine bağlı değildir? $n$, @eq:ptot-path-length sınırına nerede girer?
3. $e$ programı $f$'yi $F_{\omega^2}(n + 1)$ süresi içinde hesaplar. $\mathsf{PA}$, $\mathrm{Tot}(\bar{e})$'yi ispatlar mı?
4. $f$ fonksiyonu yalnızca 0 ve 1 değerlerini alır ve $f$ için her program, büyük $n$ için $F_{\varepsilon_0}(n)$ adımdan fazlasını gerektirir. $f$, $\mathsf{PA}$ içinde ispatlanabilir biçimde tam mıdır?
:::
