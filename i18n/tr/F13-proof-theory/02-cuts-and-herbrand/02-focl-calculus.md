---
title: Tek yanlı sekuentler
source: content/F13-proof-theory/02-cuts-and-herbrand/02-focl-calculus.md
source_hash: "8977c0e8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gentzen'in sekuentlerinin iki yanı vardır ve hesabında her sembol için solda bir, sağda bir kural bulunur. Klasik mantıkta bu, gerekenin iki katı iştir. $A_1, \dots, A_n \Rightarrow B_1, \dots, B_m$ sekuenti, $\neg A_1, \dots, \neg A_n, B_1, \dots, B_m$ formüllerinin tikel evetlemesiyle aynı şeyi söyler. Demek ki bütün formülleri tek yana koyabiliriz. O zaman değilleme bir sembol değil bir işlemse, her sembol için tek kural yeter.

## İşlem olarak değilleme

F2'deki gibi, bir formül birinci mertebeden bir dil üzerinde kurulur ve eşitlik bir mantık sembolüdür. Bir niceleyicinin bağladığı değişkenlerin kendi adları yoktur: Bu bölümde yalnızca bağlı değişkenlerinin adları farklı olan iki formül aynı formüldür. Bu yüzden $A[t/x]$ her zaman anlamlıdır. $t$'nin bir değişkeni bağlı duruma düşecekse önce $A$'daki bağlı adı değiştiririz.

::: definition def:focl-negation-normal-form (Değilleme normal biçimi) {lean="none: Mathlib has no negation normal form for first-order formulas"}
Bir *literal*, $\top$, $\bot$, bir $P(\vec t\,)$ ya da $t = u$ atomu veya $\neg P(\vec t\,)$ ile $t \neq u$'dan biridir. **Değilleme normal biçimi**ndeki (negation normal form) formüller literallerden $\wedge$, $\vee$, $\forall$ ve $\exists$ ile kurulur. Böyle bir formülün $\neg A$ *değillemesi* şöyle tanımlanır:
$$ \begin{aligned} & \neg \top = \bot, \quad \neg \bot = \top, \quad \neg\neg P(\vec t\,) = P(\vec t\,), \quad \neg (t \neq u) = (t = u), \\ & \neg (A \wedge B) = \neg A \vee \neg B, \quad \neg (A \vee B) = \neg A \wedge \neg B, \quad \neg \forall x \, A = \exists x \, \neg A, \quad \neg \exists x \, A = \forall x \, \neg A. \end{aligned} $$
$\operatorname{rk}(A)$ *rankı* bir literal için $0$, $A \wedge B$ ve $A \vee B$ için $\max(\operatorname{rk}(A), \operatorname{rk}(B)) + 1$, $\forall x \, A$ ve $\exists x \, A$ için $\operatorname{rk}(A) + 1$'dir.
:::

[[negation-normal-form|Değilleme normal biçimindeki bir formülde]] değilleme sembolleri yalnızca atomların önünde bulunur. Örneğin $\neg \forall x \, (P(x) \wedge \neg Q(x))$, rankı 2 olan $\exists x \, (\neg P(x) \vee Q(x))$ formülüdür. $A$ üzerinde tümevarımla iki olgu çıkar: $\neg\neg A$, $A$ ile aynı formüldür ve $\neg A$'nın rankı $A$'nın rankıdır. Kesmelerle ilgili her akıl yürütmede ikisi de kullanılacaktır. $\neg A \vee B$ yerine $A \to B$ yazarız.

F2'nin, $\neg \varphi$'nin $\varphi \to \bot$ yerine yazıldığı bir $\varphi$ formülünün değilleme normal biçimine bir $\varphi^*$ çevirisi vardır. Atomlar ve $\bot$ olduğu gibi kalır, $(\varphi \to \bot)^*$ formülü $\neg \varphi^*$'dır, $\psi \neq \bot$ için $(\varphi \to \psi)^*$ formülü $\neg \varphi^* \vee \psi^*$'dır ve çeviri $\wedge$, $\vee$, $\forall$ ve $\exists$'in içinden geçer. Öbür yönde $\neg P(\vec t\,)$'yi $P(\vec t\,) \to \bot$, $\top$'yi $\bot \to \bot$ olarak okuruz. Bu okumayla $\varphi$ ve $\varphi^*$ doğal çıkarımla birbirinden çıkar, $\neg A$ ve $A \to \bot$ da öyle. İspatlar formül üzerinde tümevarımlardır. De Morgan yasalarını, çift değilleme yasasını ve niceleyiciler için @prop:fnd-quantifier-negation önermesini kullanırlar.

## Altı kural

::: definition def:focl-calculus (Tek yanlı sekuent hesabı) {lean="none: planned in math3-lean for a calculus as an inductive type"}
Bir *sekuent*, değilleme normal biçimindeki formüllerin sonlu bir $\Gamma$ kümesidir. $\Gamma \cup \{A\}$ yerine $\Gamma, A$ yazarız. $A$ formülü zaten $\Gamma$'da olabilir. **Tek yanlı sekuent hesabı**nın (one-sided sequent calculus) kuralları şunlardır.

1. *Aksiyom.* $\Gamma$'nın literalleri birlikte geçerliyse, yani her yapıda ve her atamada bunlardan biri doğruysa, $\Gamma$ bir aksiyomdur.
2. *Ve.* $\Gamma, A$ ve $\Gamma, B$'den $\Gamma, A \wedge B$ çıkarın.
3. *Veya.* $\Gamma, A$'dan $\Gamma, A \vee B$ çıkarın ve $\Gamma, B$'den $\Gamma, A \vee B$ çıkarın.
4. *Her.* $y$ değişkeni $\Gamma, \forall x \, A$'da serbest değilse $\Gamma, A[y/x]$'ten $\Gamma, \forall x \, A$ çıkarın.
5. *Vardır.* Her $t$ terimi için $\Gamma, A[t/x]$'ten $\Gamma, \exists x \, A$ çıkarın.
6. *Kesme.* $\Gamma, C$ ve $\Gamma, \neg C$'den $\Gamma$ çıkarın.

Bir *türetim*, her adımı bir kuralın örneği olan sonlu bir sekuentler ağacıdır. 2-5 arasındaki kurallarda sonucun yeni formülü *esas formül*, onun yerini aldığı formüller *yardımcı formüller*dir. 4. kuraldaki $y$ değişkeni *özdeğişken*, 6. kuraldaki $C$ *kesme formülü*dür.
:::

@fig:focl-rules kuralları küçük ağaçlar olarak gösterir.

::: figure fig:focl-rules {fig=f13-focl-rules width=1.0}
Hesabın altı kuralı. Öncüller çizginin üstünde, sonuç altındadır. Aksiyomun öncülü yoktur. $\vee$ kuralının, her parça için bir tane olmak üzere iki biçimi vardır.
:::

Bir sekuent, formüllerinin tikel evetlemesinin yerini tutar, yani virgül “ya da” demektir. [[one-sided-sequent-calculus|Tek yanlı sekuent hesabında]] ne bir formül ekleyen ne de iki kopyayı birleştiren bir kural vardır. Birincisi bir lemma olacaktır. İkincisi tanımın bir parçasıdır, çünkü sekuentler kümedir. $\Gamma$, $\exists x \, A$'yı içerdiğinde $\exists$ kuralı şu adımı verir:
$$ \dfrac{\Gamma, \exists x \, A, A[t/x]}{\Gamma, \exists x \, A} $$
Bu adım esas formülü, daha sonra başka bir terimle kullanılmak üzere saklar. Esas formülün *korunduğunu* söyleriz. Esas formülü olan bütün kurallar onu koruyabilir.

::: example ex:focl-two-terms (Aynı formülün iki kez kullanılması)
$D$, $\exists x \, (P(x) \to P(f(x)))$ cümlesi, yani $\exists x \, (\neg P(x) \vee P(f(x)))$ olsun. Aşağıda $D$'nin sonuçtan yukarı doğru yazılmış bir türetimi vardır. Her satır, kendinden önceki satırın öncülüdür.

| Satır | Sekuent | Onu çıkaran kural |
| --- | --- | --- |
| 1 | $D$ | vardır, $c$ terimiyle |
| 2 | $D, \ \neg P(c) \vee P(f(c))$ | veya, ikinci parça |
| 3 | $D, \ P(f(c))$ | vardır, $f(c)$ terimiyle |
| 4 | $D, \ P(f(c)), \ \neg P(f(c)) \vee P(f(f(c)))$ | veya, birinci parça |
| 5 | $D, \ P(f(c)), \ \neg P(f(c))$ | aksiyom |

İkinci satır $D$'yi korur, üçüncü satır onu yeniden kullanır. Beşinci satırdaki literaller $P(f(c))$ ve $\neg P(f(c))$'dir. Bunlar birlikte geçerlidir ve $D$'nin aksiyomda hiçbir rolü yoktur.
:::

## Aksiyomlar kontrol edilebilir

Aksiyomun tanımı bütün yapılardan söz eder. Literaller için bu, sonlu sayıda terim hakkında bir sorudur.

::: lemma lem:focl-axioms (Geçerli literal kümeleri) {lean="none: the axioms of the calculus in this form are not in Mathlib"}
$\Lambda$ sonlu bir literal kümesi, $S$ de $\Lambda$'daki bütün terimlerin ve onların alt terimlerinin kümesi olsun. $\sim$, $S$ üzerinde şu iki koşulu sağlayan en küçük denklik bağıntısı olsun: $t \neq u$, $\Lambda$'daysa $t \sim u$; iki terim de $S$'deyse ve her $i$ için $t_i \sim u_i$ ise $f(\vec t\,) \sim f(\vec u)$. O zaman $\Lambda$ ancak ve ancak şunlardan biri sağlanıyorsa geçerlidir:

1. $\top$, $\Lambda$'dadır;
2. $\Lambda$, $t \sim u$ olan bir $t = u$ eşitliği içerir;
3. $\Lambda$, her $i$ için $t_i \sim u_i$ olan $P(\vec t\,)$ ve $\neg P(\vec u)$ literallerini içerir.
:::

::: proof
Bir yapıda ve bir atamada $\Lambda$'nın bütün elemanlarının yanlış olduğunu varsayalım. O zaman $t \neq u$, $\Lambda$'da olduğunda $t$ ile $u$'nun değeri aynıdır. $S$ üzerindeki “değeri aynı” bağıntısı bir denklik bağıntısıdır ve fonksiyon sembollerinin içinden geçer. Demek ki $\sim$ bağıntısını içerir. Dolayısıyla üç koşuldan hiçbiri sağlanmaz: 2'deki gibi bir eşitlik doğru olurdu, 3'teki gibi iki literalden de biri doğru olurdu.

Şimdi üç koşuldan hiçbirinin sağlanmadığını varsayalım. $\Lambda$'nın bütün elemanlarının yanlış olduğu bir yapı kurarız. Evreni, $\sim$ bağıntısının $[t]$ sınıflarından ve bir $*$ noktasından daha oluşur. Bir $f$ fonksiyon sembolü, $f(t_1, \dots, t_n)$ terimi $S$'de olacak biçimde yapılabiliyorsa $([t_1], \dots, [t_n])$'i $[f(t_1, \dots, t_n)]$'e götürür. $\sim$ bağıntısının tanımı gereğince $t_i$'lerin seçimi önemli değildir. $f$'nin bütün öbür değerleri $*$'dır. $S$'deki bir sabitin ya da değişkenin değeri kendi sınıfıdır, öbürlerinin değeri $*$'dır. O zaman $S$'deki her $t$ teriminin değeri $[t]$'dir. $P$, $\neg P(\vec u)$'nun $\Lambda$'da olduğu $([u_1], \dots, [u_n])$ demetleri için doğru olsun, başka hiçbir demet için doğru olmasın. Şimdi $\Lambda$'nın elemanlarını kontrol edin. $[t] = [u]$ olduğundan $t \neq u$ literali yanlıştır. 2 sağlanmadığından $t = u$ literali yanlıştır. $P$'nin seçimi gereğince $\neg P(\vec u)$ literali, 3 sağlanmadığından da $P(\vec t\,)$ yanlıştır. $\top$ ise $\Lambda$'da değildir ve $\bot$ yanlıştır.
:::

Demek ki bir program bir aksiyomu kontrol edebilir: $\sim$ bağıntısını kongrüans kapanışı yöntemiyle (@alg:henk-congruence-closure) hesaplar. Dört sonucu not edelim.

- (a) Bir literal kümesi geçerliyse, onu içeren her küme ve serbest değişkenlerin yerine terimler koyarak elde ettiğimiz her küme de geçerlidir.
- (b) Bir $L$ literali için $\Lambda, L$ ve $\Lambda, \neg L$ geçerliyse $\Lambda$ geçerlidir.
- (c) $\Lambda$'da ne $=$ ne $\neq$ geçiyorsa, $\Lambda$ yalnızca $\top$ ya da bir $P(\vec t\,), \neg P(\vec t\,)$ çifti içerdiğinde geçerlidir.
- (d) $\Lambda$'da bir $t = t$ eşitliği ya da $t \neq u$, $\neg L[t/x]$, $L[u/x]$ literalleri varsa $\Lambda$ geçerlidir.

(b) için bir yapı ve bir atama alın. $L$ ve $\neg L$'den biri yanlıştır, dolayısıyla $\Lambda$'nın bir elemanı doğrudur. (b) sonucu, aksiyomların içinde önceden yapılmış, bir literal üzerinde bir kesmedir. Tanımımızın geniş olmasının nedeni budur. Yalnızca $\Gamma, P, \neg P$ ve $\Gamma, t = t$ aksiyomları olsaydı eşitliğin öbür yasaları için de aksiyomlar gerekirdi ve bunlarla yapılan kesmeler kaldırılamazdı. Burada bütün kesmeler gidecektir.

## Yükseklik ve kesme rankı

::: definition def:focl-height (Yükseklik ve kesme rankı) {lean="none: planned in math3-lean for a calculus as an inductive type"}
Bir türetimin *yüksekliği*, türetim bir aksiyomsa $0$, değilse öncüllerin türetimlerinin en büyük yüksekliğinden $1$ fazladır. $\Gamma$'nın, yüksekliği en çok $a$ olan ve her kesme formülünün rankı $\rho$'dan küçük olan bir türetimi varsa
$$ \vdash^{a}_{\rho} \Gamma $$
yazarız. Verilen bir türetim için böyle en küçük $\rho$ sayısı onun **kesme rankı**dır (cut rank).
:::

Demek ki $\vdash^{a}_{0} \Gamma$, yüksekliği en çok $a$ olan kesmesiz bir türetimin bulunduğunu söyler. $a \le b$ ve $\rho \le \sigma$ ise $\vdash^{a}_{\rho} \Gamma$, $\vdash^{b}_{\sigma} \Gamma$ verir. @ex:focl-two-terms içindeki türetimin yüksekliği 4, [[cut-rank|kesme rankı]] 0'dır. $a$ ve $\rho$ sayıları sınırdır ve bu, lemmaların kısa ifade edilmesini sağlar. F7'de bir aksiyomun yüksekliği 1'dir. Burada 0'dır ve nedeni aşağıdaki sınırlardır.

::: lemma lem:focl-inversion (Zayıflatma, yerine koyma, terslenme) {lean="none: the calculus is not in Mathlib"}
$a$ ve $\rho$ doğal sayılar olsun.

1. (Zayıflatma) $\vdash^{a}_{\rho} \Gamma$ ve $\Gamma \subseteq \Delta$ ise $\vdash^{a}_{\rho} \Delta$.
2. (Yerine koyma) $\vdash^{a}_{\rho} \Gamma$ ise ve $\sigma$ serbest değişkenlerin yerine terimler koyuyorsa $\vdash^{a}_{\rho} \Gamma\sigma$.
3. $\vdash^{a}_{\rho} \Gamma, A \wedge B$ ise $\vdash^{a}_{\rho} \Gamma, A$ ve $\vdash^{a}_{\rho} \Gamma, B$.
4. $\vdash^{a}_{\rho} \Gamma, \forall x \, A$ ise her $t$ terimi için $\vdash^{a}_{\rho} \Gamma, A[t/x]$.
5. $\vdash^{a}_{\rho} \Gamma, A \vee B$ ise $\vdash^{a}_{\rho} \Gamma, A, B$.
:::

3-5 arasındaki maddeler *terslenmedir*: Bir kuraldan sonuçtan öncüle doğru geçerler. $\vee$ için bunun iki parçaya da ihtiyacı vardır. $\exists$ için böyle bir önerme yoktur, çünkü sekuent bize terimi söylemez. @fig:focl-inversion madde 3'ü gösterir.

::: figure fig:focl-inversion {fig=f13-focl-inversion width=1.0}
$\wedge$ için terslenme. Solda, $A$ ve $B$ literal olmak üzere, $A \wedge B, \neg A \vee \neg B$'nin yüksekliği 2 olan bir türetimi vardır. Ortada ve sağda, onun verdiği, her parça için bir tane olmak üzere iki türetim vardır. $\wedge$ adımı gitmiştir ve hiçbir türetim ilkinden yüksek değildir.
:::

::: proof
*Madde 1 ve 2.* İkisini birden ispatlarız: $\vdash^{a}_{\rho} \Gamma$ ve $\Gamma\sigma \subseteq \Delta$ ise $\vdash^{a}_{\rho} \Delta$. $a$ üzerinde tümevarım kullanır ve son kurala bakarız. $\Gamma$ bir aksiyomsa (a) sonucu gereğince $\Delta$ da bir aksiyomdur.

Son kural, $\Gamma$'daki $\forall x \, A$ esas formülü ve $\Gamma' \subseteq \Gamma$ olmak üzere $\Gamma', A[y/x]$ öncülü ile $\forall$ kuralı olsun. $\Delta$'da serbest olmayan bir $z$ değişkeni seçin. $\tau$, $y$'yi $z$'ye götüren ve öbür bütün değişkenlerde $\sigma$'ya eşit olan yerine koyma olsun. $y$, $\Gamma$'da serbest olmadığından $\Gamma\tau = \Gamma\sigma \subseteq \Delta$'dır ve $A[y/x]\tau$, $(A\sigma)[z/x]$'tir. Dolayısıyla $\tau$, öncülü $\Delta, (A\sigma)[z/x]$'in içine götürür. Tümevarım hipotezi gereğince bu sekuentin yüksekliği en çok $a - 1$ olan bir türetimi vardır. $\forall x \, A\sigma$ formülü $\Delta$'dadır ve $z$, $\Delta$'da serbest değildir, dolayısıyla $\forall$ kuralı $\Delta$'yı verir.

Öbür kurallarda $\sigma$, $M$ yardımcı formüllü her $\Gamma', M$ öncülünü $\Delta, M\sigma$'nın içine götürür. Tümevarım hipotezi bu sekuentleri türetir ve aynı kural $\Delta$'yı çıkarır. Yerine koyma hiçbir rankı değiştirmez, dolayısıyla kesme formülleri ranklarını korur.

*Madde 3.* $a$ üzerinde tümevarım kullanırız. $A \wedge B$'nin $\Gamma$'da olmadığını varsayabiliriz. Oradaysa $\Gamma, A$ verilen sekuenti içerir ve madde 1 yeter. Verilen sekuent bir aksiyomsa literalleri $\Gamma$'dadır, dolayısıyla $\Gamma, A$ bir aksiyomdur.

$A \wedge B$, son kuralın esas formülüyse $A$'lı öncül $\Gamma, A \wedge B, A$'nın içindedir, çünkü kural esas formülü korumuş olabilir. Madde 1 gereğince $\vdash^{a-1}_{\rho} \Gamma, A, A \wedge B$ ve $\Gamma, A$ bağlamı için tümevarım hipotezi $\vdash^{a-1}_{\rho} \Gamma, A$ verir.

Son durumda $\Gamma, A \wedge B$'yi başka bir kural çıkarır. Her öncül, $M$ yardımcı formülü olmak üzere $\Gamma, A \wedge B, M$'nin içindedir. Madde 1 ve $\Gamma, M$ bağlamı için tümevarım hipotezi gereğince $\vdash^{a-1}_{\rho} \Gamma, A, M$. O zaman aynı kural $\Gamma, A$'yı çıkarır. Kural $\forall$ kuralıysa önce özdeğişkenini madde 2 ile $\Gamma, A$'da serbest olmayan bir değişkene değiştiririz. $B$ için ispat aynıdır.

*Madde 4 ve 5.* Tümevarım aynıdır ve yalnızca esas formül durumu değişir. $\forall x \, A$ için öncül $\Gamma, \forall x \, A, A[y/x]$'in içindedir. $y$ değişkeni $\Gamma, \forall x \, A$'da serbest değildir. $y$'nin yerine $t$ koyar ve $\vdash^{a-1}_{\rho} \Gamma, \forall x \, A, A[t/x]$ elde ederiz. Tümevarım hipotezi $\forall x \, A$'yı kaldırır. $A \vee B$ için öncülde $A$ ve $B$'den biri vardır. Öbürünü madde 1 ile ekler ve $\Gamma, A, B$ bağlamı için tümevarım hipotezini kullanırız.
:::

::: lemma lem:focl-identity (Her formül ya da değillemesi) {lean="none: the calculus is not in Mathlib"}
Her $A$ formülü ve her $\Gamma$ sekuenti için $\vdash^{2 \operatorname{rk}(A)}_{0} \Gamma, A, \neg A$.
:::

::: proof
@lem:focl-inversion lemmasının 1. maddesi gereğince $\Gamma$'yı dışarıda bırakabiliriz. $r = \operatorname{rk}(A)$ üzerinde tümevarım kullanırız. Bir literal için sekuent bir aksiyomdur. $\neg\neg A = A$ olduğundan $r > 0$ için $A$'nın $A_0 \wedge A_1$ ya da $\forall x \, B$ olduğunu varsayabiliriz.

$A$, $A_0 \wedge A_1$ ise tümevarım hipotezi, $i = 0, 1$ için $A_i, \neg A_i$'yi en çok $2(r-1)$ yükseklikle verir. $\vee$ kuralı $A_i, \neg A_0 \vee \neg A_1$'i, $\wedge$ kuralı da $A_0 \wedge A_1, \neg A_0 \vee \neg A_1$'i çıkarır. Yükseklik en çok $2(r-1) + 2 = 2r$'dir.

$A$, $\forall x \, B$ ise $A$'da serbest olmayan bir $y$ değişkeni alın. Tümevarım hipotezi $B[y/x], \neg B[y/x]$'i verir. $y$ terimiyle $\exists$ kuralı $B[y/x], \exists x \, \neg B$'yi çıkarır. $y$ sonuçta serbest olmadığından $\forall$ kuralı $\forall x \, B, \exists x \, \neg B$'yi çıkarır.
:::

Önce $\exists$ adımı gelmelidir: $y$ değişkeni ikinci formülden ancak o zaman gitmiş olur.

## Hesap ve doğal çıkarım

::: proposition prop:focl-equivalent (Doğal çıkarımla aynı güçte) {lean="none: neither calculus is in Mathlib"}
$\Gamma$, F2'nin formüllerinden oluşan sonlu bir küme ve $\varphi$ bir formül olsun. O zaman doğal çıkarımda $\Gamma \vdash \varphi$ ancak ve ancak $\varphi^*$ ile $\Gamma$'daki $\psi$'ler için $\neg \psi^*$ formüllerinden oluşan sekuent tek yanlı hesapta türetilebiliyorsa sağlanır.
:::

::: proof
$\Gamma$'daki $\psi$'ler için $\neg\psi^*$ formüllerinin kümesine $\neg\Gamma$ deriz ve yıldızları yazmayız.

*Doğal çıkarımdan.* $\Gamma$, türetimin açık varsayımlarının kümesi olmak üzere türetim üzerinde tümevarım kullanırız. En sonda zayıflatma öbür formülleri ekler.

- Bir $\varphi$ varsayımı $\neg\varphi, \varphi$'yi verir ve bunu @lem:focl-identity türetir.
- $\wedge$, $\vee$, $\forall$ ve $\exists$'in giriş kuralları hesabın kurallarıdır. ${\forall}\mathrm{I}$ için değişken hiçbir açık varsayımda serbest değildir, dolayısıyla $\neg\Gamma, \forall x \, \varphi$'de serbest değildir.
- ${\to}\mathrm{I}$ kuralı $\neg\Gamma, \neg\varphi, \psi$'den başlar. Bir $\vee$ adımı $\neg\varphi$'nin yerine $\neg\varphi \vee \psi$'yi, ikinci bir adım da $\psi$'nin yerine aynı formülü koyar. RAA kuralı $\neg\Gamma, \varphi, \bot$'den başlar. $\neg\Gamma, \varphi, \top$ aksiyomuyla $\bot$ üzerinde bir kesme $\bot$'yi kaldırır. Zayıflatmadan sonra ${\bot}\mathrm{E}$, $\neg\Gamma, \bot$'den $\neg\Gamma, \varphi$'ye aynı yolla gider. $\psi$, $\bot$ olduğunda ${\to}\mathrm{I}$ de öyledir, çünkü o zaman $(\varphi \to \psi)^*$, $\neg\varphi$'dir.
- ${\wedge}\mathrm{E}$ ve ${\forall}\mathrm{E}$ kuralları @lem:focl-inversion lemmasının 3. ve 4. maddeleridir.
- ${\to}\mathrm{E}$ için terslenme $\neg\Gamma, \neg\varphi \vee \psi$'yi $\neg\Gamma, \neg\varphi, \psi$'ye çevirir. $\neg\Gamma, \varphi$ ile $\varphi$ üzerinde bir kesme $\neg\Gamma, \psi$'yi verir. $\psi = \bot$ için kesme hemen gelir ve zayıflatma $\bot$'yi ekler.
- ${\vee}\mathrm{E}$ için elimizde $\neg\Gamma, \varphi_0 \vee \varphi_1$ ve $i = 0, 1$ için $\neg\Gamma, \neg\varphi_i, \psi$ vardır. $\wedge$ kuralı $\neg\Gamma, \neg\varphi_0 \wedge \neg\varphi_1, \psi$'yi, $\varphi_0 \vee \varphi_1$ üzerinde bir kesme de $\neg\Gamma, \psi$'yi verir. ${\exists}\mathrm{E}$ için $\forall$ kuralı $\neg\Gamma, \forall x \, \neg\varphi, \psi$'yi verir ve ardından $\exists x \, \varphi$ üzerinde bir kesme gelir. Değişken üzerindeki koşullar aynıdır.
- ${=}\mathrm{I}$ kuralının $t = t$ sonucu bir aksiyomdur. ${=}\mathrm{E}$ için, $A$ üzerinde tümevarımla $t \neq u, \neg A[t/x], A[u/x]$'in türetilebilir olduğunu gösteririz. Bir literal için (d) sonucu gereğince bir aksiyomdur. Öbür durumlar, bağlamda $t \neq u$ ile, @lem:focl-identity ispatındaki gibidir. Sonra iki kesme $\neg\Gamma, t = u$ ve $\neg\Gamma, A[t/x]$'ten $\neg\Gamma, A[u/x]$'e götürür.

*Doğal çıkarıma.* Türetilebilir her $\Delta$ sekuenti için, $\Delta$'daki $A$'lar için $\neg A$ varsayımlarının doğal çıkarımda $\bot$'ye götürdüğünü gösteririz. $\Delta = \neg\Gamma, \varphi$ için bu, $\Gamma$ ve $\neg\varphi$'den $\bot$'nin bir türetimini verir ve RAA, $\varphi$'yi çıkarır.

İspat, $\Delta$'nın türetimi üzerinde bir tümevarımdır. @def:focl-negation-normal-form tanımından sonraki açıklama gereğince $\neg A$ ve $A \to \bot$'yi birbirinin yerine kullanabiliriz. Dolayısıyla bir $\Delta', M$ öncülü için tümevarım hipotezi, RAA ile, $M$'nin $\Delta'$ için olan varsayımlardan türetilebildiğini söyler. $\wedge$, $\vee$, $\forall$ ve $\exists$ kuralları için esas formülü yardımcı formüllerden giriş kuralıyla, sonra $\bot$'yi $A$ esas formülü için $\neg A$ varsayımından çıkarırız. Bir kesmeden sonra elimizde hem $C$ hem $\neg C$ vardır. Bir aksiyom için @lem:focl-axioms lemmasını kullanırız. $\Delta$'daki $t \neq u$'lar için $t = u$ varsayımlarından, eşitlik kuralları bütün $t \sim u$'lar için $t = u$'yu türetir. Lemmanın üç durumunun her birinde bir çelişki çıkar.
:::

::: corollary cor:focl-complete (Tamlık) {lean="none: the calculus is not in Mathlib"}
Bir sekuent ancak ve ancak geçerliyse, yani her yapıda ve her atamada formüllerinden biri doğruysa türetilebilir.
:::

::: proof
$\Gamma$, $A_1, \dots, A_n$ sekuenti ve $\varphi$, onun formüllerinin F2'deki gibi okunan tikel evetlemesi olsun. $\Gamma$ türetilebilirse $\vee$ adımlarıyla $\varphi^*$ da türetilebilir. @prop:focl-equivalent gereğince $\vdash \varphi$ ve sağlamlık gereğince (@thm:fnd-soundness) $\varphi$ geçerlidir. $\Gamma$ geçerliyse tamlık gereğince (@prop:henk-any-language) $\vdash \varphi$ ve $\varphi^*$ türetilebilir. @lem:focl-inversion lemmasının 5. maddesi $\varphi^*$'ı $\Gamma$'ya ayırır. Boş sekuent için $\varphi = \bot$ alın: Geçerli değildir, dolayısıyla zayıflatmayla $\bot$'yi veren boş sekuent türetilebilir değildir.
:::

Sonraki kısım kesmeleri kaldırır ve o zaman sonuç kesmesiz hesap için de geçerli olur. @exr:focl-complete bunu doğrudan ispatlar.

::: check chk:focl-calculus
1. $\neg \exists x \, \forall y \, (R(x, y) \vee \neg P(y))$'yi değilleme normal biçiminde yazın. Rankı nedir?
2. $P(c), \ c \neq d, \ \neg P(d)$ bir aksiyom mudur? $P(c), \ \neg P(d)$ bir aksiyom mudur?
3. $y$ özdeğişkeni neden $\Gamma$'da serbest olmamalıdır? Geçerli olmayan ve bu koşul bulunmasaydı $\forall$ kuralının türeteceği bir sekuent verin.
4. @lem:focl-inversion lemmasının 5. maddesinin sonucunda neden hem $A$ hem $B$ vardır?
:::
