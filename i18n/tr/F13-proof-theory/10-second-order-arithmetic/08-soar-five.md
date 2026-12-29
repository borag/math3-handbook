---
title: Beş sistem
source: content/F13-proof-theory/10-second-order-arithmetic/08-soar-five.md
source_hash: "9ec1bbca"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bazı teoremler, hiçbir aritmetik formülün tanımlamadığı kümeler gerektirir. İki aksiyom daha bunların birçoğunu kapsar. Bu kısımda onların teoremleri ve $\varepsilon_0$ dışındaki ordinaller yalnızca *ifade edilir*. Her seferinde, onları burada ispatlamadığımızı ve bir ispatın nerede olduğunu söylüyoruz.

## Daha güçlü iki aksiyom

$\mathsf{ACA}_0$'da $X$'ten $X'$, $X''$, $X'''$ Turing sıçramalarını ve devamını, her birini tek başına elde ederiz. Hepsini içeren tek bir küme bu yolla gelmez, çünkü Turing sıçramalarının formüllerinde gittikçe daha çok niceleyici vardır. Bunun için bir adımı bir sıralama boyunca tekrarlarız.

Sayılardan oluşan bir $A$ kümesinin bir $\prec$ *iyi sıralaması*, boş olmayan her $Z \subseteq A$ kümesinin bir ilk elemanı olacak biçimde, bir ikililer kümesi olarak verilen bir doğrusal sıralamadır. $(n, a)$ ikililerinden oluşan bir $Y$ kümesi için $Y^{\prec a}$, $b \prec a$ olan bütün $(m, b) \in Y$ ikililerinin kümesi olsun. Bu küme $a$ adımından önce var olanları tutar.

::: definition def:soar-atr (ATR₀ teorisi) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{ATR}_0$, *aritmetiksel sonlu ötesi özyineleme* ile birlikte $\mathsf{ACA}_0$'dır: parametreleri olabilen her $\theta(n, Z)$ aritmetik formülü için şu aksiyom vardır: “Bir $A$ kümesinin her $\prec$ iyi sıralaması için, ikililerden oluşan ve şunu sağlayan bir $Y$ kümesi vardır:
$$ (n, a) \in Y \leftrightarrow \theta(n, Y^{\prec a}) \quad \text{bütün } n \text{ ve bütün } a \in A \text{ için.”} $$ {#eq:soar-atr}
:::

::: example ex:soar-all-jumps (Bütün sonlu Turing sıçramaları bir arada)
$\theta(n, Z)$, $n \in Z'$ desin ve $\mathbb{N}$'nin alışılmış sıralamasını alın. 0. adım $\emptyset'$ kümesini verir, $a + 1$ adımı da $a$ adımının sonucunu içeren bir kümenin Turing sıçramasını verir. Demek ki tek bir $Y$ kümesi bütün $\emptyset', \emptyset'', \emptyset''', \dots$ kümelerini hesaplar. Hiçbir aritmetik formül $Y$'yi tanımlamaz, çünkü her aritmetik küme bu Turing sıçramalarından birinden hesaplanabilir (@thm:ahier-post), sonraki Turing sıçraması ise hesaplanamaz. Demek ki aritmetik kümeler ailesi $\mathsf{ATR}_0$'ın bir modeli değildir. $\mathsf{ACA}_0$'ın bir modelidir (@exr:soar-arithmetical-sets).
:::

Bölüm 6, $\mathsf{ATR}_0$'ın $\varepsilon_0$'a kadar tümevarımı ve bütün $k$'ler için birden Ramsey teoremini ispatladığını iddia etti. Nedeni, ayrıntılara girmeden, şudur: $\mathsf{ACA}_0$'da tek tek her $\omega_n$ kulesi ve tek tek her $k$ için bir ispat vardır, ama $n$ ya da $k$ büyürse ispat daha çok Turing sıçraması gerektirir. Bütün Turing sıçramaları tek bir kümede olunca bu çok sayıda ispat tek bir tümevarım olur.

İkinci aksiyom kümeler üzerinde bir niceleyiciye izin verir.

::: definition def:soar-pi-one-one (Π¹₁-CA₀ teorisi) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
Bir formül, $\theta$ aritmetik bir formül olmak üzere $\forall Z \, \theta$ biçimindeyse $\Pi^1_1$'dir. $\Pi^1_1\text{-}\mathsf{CA}_0$, parametreleri olabilen bütün $\Pi^1_1$ formülleri için kavramayla birlikte $\mathsf{RCA}_0$'dır.
:::

Örneğin “$e$ programı, bir sayı kümesinin bir iyi sıralamasına karar verir” $\Pi^1_1$'dir, çünkü *bütün* $Z$ kümelerinden söz eder. Demek ki bu teoride bütün böyle $e$'lerin kümesi vardır. $\mathsf{ATR}_0$'ın bütün aksiyomlarını ispatlar, $\mathsf{ATR}_0$ ise $\Pi^1_1\text{-}\mathsf{CA}_0$'ın bütün aksiyomlarını ispatlamaz (Simpson [@simpson2009], Kısım I.11; bunu burada ispatlamıyoruz).

## Her sistem için bir teorem

::: theorem thm:soar-five (Dört denklik) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{RCA}_0$ üzerinde aşağıdakiler geçerlidir.

1. $\mathsf{WKL}_0$, Heine-Borel teoremine denktir.
2. $\mathsf{ACA}_0$, “gerçek sayılardan oluşan sınırlı ve artan her dizinin bir limiti vardır” önermesine denktir.
3. $\mathsf{ATR}_0$, “sayı kümelerinin herhangi iki iyi sıralamasından biri, öbürüne ya da onun bir başlangıç dilimine izomorfiktir” önermesine denktir.
4. $\Pi^1_1\text{-}\mathsf{CA}_0$, “sayılabilir her değişmeli grup, bölünebilir bir grup ile $\{0\}$ dışında bölünebilir alt grubu olmayan bir grubun direkt toplamıdır” önermesine denktir.
:::

İlk iki madde @thm:soar-heine-borel ve @thm:soar-aca teoremleridir. 3. ve 4. maddeleri burada ispatlamıyoruz. Bunlar Simpson'ın kitabının I.11.5 ve I.9.4 numaralı teoremleridir, ispatları Bölüm V ve VI'dadır. Değişmeli bir grupta $n \ge 1$ olan her $n x = a$ denkleminin bir $x$ çözümü varsa grup *bölünebilirdir*. $\mathbb{Q}$ grubu bölünebilirdir.

Artık @sec:soar-opening kısmının tablosunu tamamlayabiliriz; @fig:soar-five sistemleri basamaklar olarak gösterir. Ordinal, Bölüm 4'teki gibi, gücü ölçer.

::: figure fig:soar-five {fig=f13-soar-five width=0.95}
Basamaklar olarak beş sistem. İlkinden sonraki her basamakta, yeni aksiyoma denk olan bir teoremin adı vardır. Basamağın dibinde teorinin ordinali durur. İlk iki teorinin ordinali aynıdır.
:::

| Teori | Kendinden önceki teorinin modeli olup onun modeli olmayan bir aile | Ordinal |
| --- | --- | --- |
| $\mathsf{RCA}_0$ | | $\omega^\omega$ |
| $\mathsf{WKL}_0$ | hesaplanabilir kümeler | $\omega^\omega$ |
| $\mathsf{ACA}_0$ | düşük kümelerden oluşan bir aile (@cor:soar-wkl-not-aca) | $\varepsilon_0$ |
| $\mathsf{ATR}_0$ | aritmetik kümeler | $\Gamma_0$ |
| $\Pi^1_1\text{-}\mathsf{CA}_0$ | bkz. Simpson, Kısım I.11 | $\psi_0(\Omega_\omega)$ |

Yalnızca $\varepsilon_0$ ordinalini ispatladık (@cor:soar-aca-ordinal). Öbürleri M. Rathjen ve W. Sieg'in bir derleme makalesinin 5.10 ve 5.13 numaralı teoremlerindedir [@rathjensieg2024]. Onları burada ispatlamıyoruz. @def:gent-proof-theoretic-ordinal tanımı teorinin $\mathsf{PA}(X)$'i içermesini ister. İlk iki teori onu içermez, ama hangi iyi sıralamaları ispatladıkları aynı biçimde ölçülebilir. Bölüm 11, $\Gamma_0$ ile ilgilidir. Son ordinal, Bölüm 12'nin tek bir tümevarımsal tanım için bulduğundan büyüktür.

## Analizin ne kadarı sonludur?

Ağaçlar üzerine aksiyom, kümeler hakkında yeni teoremler verir. Sonraki teorem, yeni $\Pi^1_1$ cümlesi vermediğini söyler. Küme değişkeni içermeyen bir cümle bunların özel bir durumudur.

::: theorem thm:soar-harrington (Harrington, yalnızca ifade edilir) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
$\mathsf{WKL}_0$'ın ispatladığı her $\Pi^1_1$ cümlesi $\mathsf{RCA}_0$'da ispatlanabilir.
:::

Bunu burada ispatlamıyoruz. Bir ispat Simpson'ın kitabının Kısım IX.2'sindedir. $\mathsf{RCA}_0$'ın sayılabilir bir modeline yollar ekler ve tümevarımın doğruluğunu korur.

::: corollary cor:soar-friedman (Friedman) {lean="none: Mathlib has no theories of numbers and sets in two sorts"}
Aritmetiğin dilinin, $\mathsf{WKL}_0$'ın ispatladığı her $\Pi_2$ cümlesi $\mathsf{PRA}$'da ispatlanabilir.
:::

::: proof
$\mathsf{WKL}_0$ böyle bir $A$ cümlesini ispatlasın. Üç adım vardır ve ilki, ispatlamadığımız teoreme dayanır.

1. $A$'da küme değişkeni yoktur, dolayısıyla @thm:soar-harrington gereğince $\mathsf{RCA}_0$, $A$'yı ispatlar.
2. @thm:soar-rca-conservative gereğince $\mathsf{I}\Sigma_1$, $A$'yı ispatlar.
3. @thm:frag-parsons gereğince $\mathsf{PRA}$, $A$'yı ispatlar.
:::

$\mathsf{PRA}$ yalnızca sayılardan ve ilkel özyinelemeli fonksiyonlardan söz eder. Demek ki böyle bir ispattan sonsuz kümeleri çıkarabiliriz ve bu, Hilbert'in umduğunun bir parçasıdır. Ama sonucun iki sınırı vardır. Yalnızca $\theta$'sı sınırlı olan $\forall x \, \exists y \, \theta$ cümleleri ve yalnızca $\mathsf{WKL}_0$'ın teoremleri hakkındadır. Sınırlı ve artan diziler hakkındaki teorem bunlar arasında değildir.

## Listenin dışında bir teorem

Doğal sayılardan oluşan her ikiliyi kırmızıya ya da maviye boyayın. İkililer için sonsuz Ramsey teoremi şunu söyler: Bütün ikilileri aynı renkte olan sonsuz bir sayı kümesi vardır. $\mathsf{ACA}_0$ onu ispatlar, $\mathsf{WKL}_0$ ispatlamaz (C. Jockusch). $\mathsf{RCA}_0$ üzerinde ondan ne $\mathsf{ACA}_0$ (D. Seetapun ve T. Slaman [@seetapunslaman1995]) ne de zayıf König lemması (J. Liu) çıkar. Demek ki beşinden hiçbirine denk değildir. Bunu burada ispatlamıyoruz. Kaynaklar B. Eastaugh'un derleme makalesindedir [@eastaugh2024].

$\mathsf{RCA}_0$ ile birlikte hangi $\Pi^1_1$ cümlelerini ispatlar? $\forall Z \, \theta$'daki $\theta$, $\Pi^0_4$ ise cevap bilinmektedir: $\Sigma^0_2$ formülleri için koleksiyonla birlikte $\mathsf{RCA}_0$'ın ispatladıklarının aynısını [@lehouerou2026]. Bütün $\Pi^1_1$ cümleleri için, 28 Aralık 2026'da bulabildiğimiz kadarıyla, soru hakemli yayınlarda açıktır. Y.-S. Hwang'ın ResearchGate'teki 3 Ekim 2026 tarihli bir metni (numara 415180723) onlar için aynı cevabı iddia eder. Metnin hakem denetiminden geçmiş bir biçimini bulmadık ve bu kitapta hiçbir şey ona dayanmaz.

Planlanan F20 cildi bu teorilerle devam eder.

::: check chk:soar-five

1. @ex:soar-all-jumps içinde $Y$ neden $\emptyset'''$ kümesinden hesaplanabilir değildir?
2. Zayıf König lemması, ifade edildiği biçimiyle, bir $\Pi^1_1$ cümlesi midir?
3. Bir arkadaşınız, $\mathsf{RCA}_0$ üzerinde Heine-Borel teoremiyle, bir programın her girdide durduğunu ispatlıyor. Program ne tür bir fonksiyon hesaplar?
:::
