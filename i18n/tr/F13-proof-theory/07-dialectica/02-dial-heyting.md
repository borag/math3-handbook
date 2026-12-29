---
title: Heyting aritmetiği
source: content/F13-proof-theory/07-dialectica/02-dial-heyting.md
source_hash: "c5377bbc"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Delil veren ve vermeyen ispatları karşılaştırmak için, yalnızca bir noktada ayrılan iki teoriye ihtiyacımız vardır. Sayılarla ilgili aksiyomlar ikisinde de aynıdır. Mantık farklıdır: teorilerden biri çelişkiyle akıl yürütebilir, öbürü yürütemez.

## Teori

@def:hilp-pra tanımındaki $\mathsf{PRA}$ dilini kullanırız. Bu dilde eşitlik sembolü, $0$, $S$ ve ilkel özyinelemeli bir fonksiyonun her tanımı için bir fonksiyon sembolü vardır. Demek ki $+$, $\cdot$ ve $\mathbin{\dot -}$ farkı oradadır, 2'ye bölmeden kalan için de bir sembol vardır. Bağlaçlar $\wedge$, $\vee$, $\rightarrow$ ve $\bot$, niceleyiciler $\forall$ ve $\exists$'tir; $\neg A$, $A \rightarrow \bot$ yerine geçer. Daha önce olduğu gibi $x \le y$, $x \mathbin{\dot -} y = 0$ eşitliğidir.

::: definition def:dial-heyting-arithmetic (Heyting aritmetiği) {lean="none: Mathlib has no intuitionistic arithmetic"}
$\mathsf{PRA}$'nın dilindeki aşağıdaki doğal çıkarım sistemi olan $\mathsf{HA}$'ya **Heyting aritmetiği** (Heyting arithmetic) denir.

1. *Mantık.* Bağlaçlar için dokuz sezgici kural (@def:pnd-intuitionistic), niceleyiciler için kurallar (@def:fnd-forall-rules, @def:fnd-exists-rules) ve eşitlik için kurallar (@def:fnd-equality-rules).
2. *Aksiyomlar.* $S(x) = 0 \rightarrow \bot$, $S(x) = S(y) \rightarrow x = y$ ve bütün fonksiyon sembollerinin tanımlayıcı eşitlikleri; değişkenlerin yerinde herhangi terimler bulunabilir.
3. *Tümevarım.* $A(0)$'ın bir türetiminden ve $A(S(x))$'in, $A(x)$ açık varsayımını kullanabilen bir türetiminden, herhangi bir $t$ terimi için $A(t)$'yi çıkarın. $A(x)$ varsayımı kapatılır. $x$ değişkeni öbür açık varsayımlarda serbest geçmemelidir.

Açık varsayımları sonlu $\Gamma$ kümesinde olan bir $A$ türetimi varsa $\Gamma \vdash_{\mathsf{HA}} A$, $\Gamma$ boşsa $\mathsf{HA} \vdash A$ yazarız.
:::

Bu bölümde $\mathsf{PA}$, aynı sistemin RAA kuralı eklenmiş biçimidir; bu kural, $\bot$'nin, $\neg A$'yı kullanabilen bir türetiminden $A$'yı çıkarır. @def:pa-peano-arithmetic teorisinden daha çok fonksiyon sembolü vardır. Bu, eski dildeki cümleler hakkında hiçbir şeyi değiştirmez. Eski teori, her yeni sembolün doğru eşitlikleri sağlayan bir fonksiyonun yerini tuttuğunu ispatlar (@def:hilp-contains-pra tanımından sonraki tartışmaya bakın). Demek ki her yeni sembol bir kısaltma olarak okunabilir. Yeni dilde sınırlı bir formül bir eşitliğe denktir ve her $\Pi_2$ cümlesi, niceleyicisiz bir $P$ ile $\forall x \, \exists y \, P(x, y)$ biçimindedir.

Tümevarım kuralı olağan $A(0) \wedge \forall x \, (A(x) \rightarrow A(S(x))) \rightarrow \forall x \, A(x)$ aksiyomunu, bu aksiyom da kuralı verir. Kuralı yeğleriz, çünkü aşağıdaki ispatlar bir türetimi kural kural izler.

$\mathsf{HA}$ ne kaybeder? Genel bir $A \vee \neg A$ yasası yoktur. Ama bütün formüller için birden geçerli olmayan bir yasa, basit formüller için geçerli olabilir.

::: lemma lem:dial-decidable (Niceleyicisiz formüller) {lean="none: Mathlib has no intuitionistic arithmetic"}
$P$ niceleyicisiz bir formül olsun. O zaman $\mathsf{HA} \vdash P \vee \neg P$. Demek ki $\mathsf{HA}$, $\neg \neg P \rightarrow P$'yi ispatlar ve niceleyicisiz formüller için bütün klasik yasalar $\mathsf{HA}$'da geçerlidir.
:::

::: proof
Bir eşitlik için bu, @exr:dial-equality-decidable alıştırmasıdır. İki tümevarım yeter ve çözümleri yalnızca @def:dial-heyting-arithmetic tanımını kullanır. $\bot$ formülü çürütülür, çünkü $\bot \rightarrow \bot$ türetilebilir. $P$'nin ve $Q$'nun her ikisi de karara bağlanmışsa $P \wedge Q$, $P \vee Q$ ve $P \rightarrow Q$ da öyledir: dört durum vardır ve her durumda doğruluk tablosu sezgici bir türetimdir. Örneğin $\neg P$'den, $\bot$ kuralıyla $P \rightarrow Q$ elde ederiz.

$P \vee \neg P$ ve $\neg \neg P$ sağlanıyorsa ikinci durum $\bot$ verir, demek ki $P$ sağlanır.
:::

Lemma, delil hakkında bir ifadedir. Bir program bir eşitliğin iki yanını hesaplayıp karşılaştırabilir. Bir niceleyici varsa bu artık olanaklı değildir ve @sec:dial-realizability kısmında yasanın orada geçerli olmadığını göreceğiz.

## Sezgici giysiler içinde klasik ispatlar

F7'nin Kısım 3.7'sinde klasik önerme mantığının sezgici mantığa bir çevirisi vardır (@def:cuho-negative). Onu aritmetiğe genişletiriz. $A^N$ formülü $A$'dan şu maddelerle elde edilir:
$$ \begin{aligned} (t = u)^N &= (t = u) , & (A \wedge B)^N &= A^N \wedge B^N , & (A \vee B)^N &= \neg (\neg A^N \wedge \neg B^N) , \\ \bot^N &= \bot , & (A \rightarrow B)^N &= A^N \rightarrow B^N , & (\exists x \, A)^N &= \neg \forall x \, \neg A^N , \\ & & (\forall x \, A)^N &= \forall x \, A^N . & & \end{aligned} $$ {#eq:dial-negative}
F7 her atomun önüne iki değilleme koyar. Burada bunları atabiliriz, çünkü $\mathsf{HA}$'da bir $P$ eşitliği $\neg \neg P$'ye denktir. $\exists$ için yeni madde, $\vee$ için olan maddeyi izler. Bir tanık olduğunu iddia etmez. Yalnızca bütün sayıların birden başarısız olmadığını iddia eder.

::: example ex:dial-even-negative (Çift ya da tek)
Bölüm boyunca bize eşlik edecek cümle, her sayının çift ya da tek olduğunu söyler:
$$ E = \forall x \, \bigl( \exists y \, (x = 2y) \vee \exists y \, (x = 2y + 1) \bigr) . $$ {#eq:dial-even}
İçeriden dışarıya doğru maddeler şunu verir:
$$ E^N = \forall x \, \neg \bigl( \neg \neg \forall y \, \neg (x = 2y) \wedge \neg \neg \forall y \, \neg (x = 2y + 1) \bigr) . $$
Aşağıdaki lemmada $\neg \neg \forall y \, \neg P$'nin $\forall y \, \neg P$'ye denk olduğunu görürüz. Demek ki $E^N$ şunu söyler: hiçbir $x$ için, her iki tarafta da bütün $y$'ler birden başarısız olmaz. $E$ için delil, bir $y$ sayısıyla birlikte bir taraftır. Çeviri ikisini de atmıştır.
:::

::: lemma lem:dial-stable (Çevrilen formüller kararlıdır) {lean="none: Mathlib has no intuitionistic arithmetic"}
Her $A$ formülü için $\mathsf{HA} \vdash \neg \neg A^N \rightarrow A^N$.
:::

::: proof
$A$ üzerinde tümevarım. Eşitlikler için bu, @lem:dial-decidable lemmasıdır. $\bot$, $\wedge$, $\rightarrow$ ve $\vee$ için @lem:cuho-stable ispatı hiç değişmeden işler. $(\exists x \, A)^N$ formülü bir değillemedir ve $\neg \neg \neg C \rightarrow \neg C$ sezgici mantıkta geçerlidir. $(\forall x \, A)^N = \forall x \, A^N$ için $\neg \neg \forall x \, A^N$'yi varsayalım. $\neg A^N$ ise $\neg \forall x \, A^N$ ve bu bir çelişkidir. Demek ki $\neg \neg A^N$ ve tümevarım hipotezi gereğince $A^N$. $x$ değişkeni varsayımda serbest değildir, bu yüzden $\forall x \, A^N$ sonucunu çıkarabiliriz.
:::

::: theorem thm:dial-negative (Negatif çeviri) {lean="none: Mathlib has no intuitionistic arithmetic"}

1. $\Gamma^N$, $\Gamma$'daki $B$'ler için bütün $B^N$'lerin kümesi olmak üzere, ancak ve ancak $\Gamma^N \vdash_{\mathsf{HA}} A^N$ ise $\Gamma \vdash_{\mathsf{PA}} A$.
2. $A$'da $\vee$ ve $\exists$ geçmiyorsa, ancak ve ancak $\mathsf{HA} \vdash A$ ise $\mathsf{PA} \vdash A$.
3. $\mathsf{PA}$ ve $\mathsf{HA}$ teorilerinden biri $\bot$'yi ispatlıyorsa öbürü de ispatlar.
:::

::: proof
*Madde 1, soldan sağa.* $\mathsf{PA}$ içindeki türetim üzerinde tümevarım kullanır ve son kurala bakarız. Bir açık varsayım kendisine gider. $\wedge$ ve $\rightarrow$ kuralları, $\bot$ kuralı ve $\forall$'nin iki kuralı aynı kurallara gider, çünkü çeviri bu sembolleri korur ve $A(t)^N$, $A^N(t)$'dir. Aynısı eşitliğin iki kuralı için de geçerlidir. Aksiyomlarda ne $\vee$ ne $\exists$ vardır, dolayısıyla aksiyomlar kendi çevirileridir. Tümevarım kuralı, $A^N$ formülü için tümevarım kuralına gider. $\vee$ kuralları ve RAA kuralı @prop:cuho-double-negation ispatında ele alınır. @lem:cuho-stable yerine @lem:dial-stable konunca o ispat burada da işler. Geriye iki kural kalır.

- *$\exists$'in girişi.* Elimizde $A^N(t)$ vardır ve $\neg \forall x \, \neg A^N(x)$ gerekir. $\forall x \, \neg A^N(x)$'i varsayalım. O zaman $\neg A^N(t)$ ve bu bir çelişkidir.
- *$\exists$'in elemesi.* Elimizde $\neg \forall x \, \neg A^N(x)$ ve $C^N$'nin, $A^N(x)$'ten ve $x$'in serbest olmadığı başka varsayımlardan bir türetimi vardır. $\neg C^N$'yi varsayalım. O zaman $A^N(x)$ bir çelişkiye götürür, demek ki $\neg A^N(x)$. $x$ değişkeni hiçbir açık varsayımda serbest değildir, dolayısıyla $\forall x \, \neg A^N(x)$. Bu, birinci öncülle çelişir. $\neg \neg C^N$'yi gösterdik ve @lem:dial-stable gereğince bundan $C^N$ çıkar.

*Madde 1, sağdan sola.* $\mathsf{HA}$ içindeki her türetim $\mathsf{PA}$ içinde de bir türetimdir. $\mathsf{PA}$'da ise her $A$ formülü $A^N$'ye denktir, çünkü maddeler yalnızca $\vee$'nin $\neg (\neg \cdot \wedge \neg \cdot)$ ile ve $\exists$'in $\neg \forall \neg$ ile klasik denkliğini kullanır.

*Madde 2.* $A$'da $\vee$ ve $\exists$ geçmiyorsa $A^N = A$'dır. *Madde 3*, $A = \bot$ için madde 2'dir.
:::

Teorem, onu 1933'te birbirinden bağımsız olarak bulan Gödel'e ve Gentzen'e aittir. İki sonucu vardır. Birincisi, $\mathsf{HA}$, $\mathsf{PA}$'dan daha güvenli bir teori değildir. Biri tutarlıysa öbürü de tutarlıdır ve bunu görmek için ordinallere ihtiyacımız yoktur. İspat, bir türetimi satır satır değiştiren bir tariftir, bu yüzden iki tutarlılık önermesinin denk olduğunu $\mathsf{PRA}$ bile ispatlar. İkincisi, $\mathsf{PA}$'nın, $P$ niceleyicisiz olmak üzere $\forall \vec{x} \, P$ biçimindeki bütün teoremleri $\mathsf{HA}$'nın da teoremleridir: içerideki her $P \vee Q$'nun yerine $\neg (\neg P \wedge \neg Q)$ koyun; @lem:dial-decidable buna izin verir. Özel olarak $\mathsf{HA}$, $\mathsf{PRA}$'nın bütün niceleyicisiz teoremlerini, örneğin $+$, $\cdot$ ve $\le$'nin bütün yasalarını ispatlar.

@fig:dial-translations önümüzdeki yolu gösterir.

::: figure fig:dial-translations {fig=f13-dial-translations width=0.95}
Bu bölümün teorileri ve aralarındaki yollar. Negatif çeviri $\mathsf{PA}$'dan $\mathsf{HA}$'ya götürür. Friedman çevirisi $\mathsf{HA}$'dan kendisine götürür. Delilin üç okuması oradan programlara ve T sisteminin terimlerine götürür.
:::

Teoremin vermediği şey bir tanıktır. $\mathsf{PA}$'da $\exists y \, P(y)$'nin bir ispatından, $\mathsf{HA}$'da $\neg \forall y \, \neg P(y)$'nin bir ispatını elde ederiz ve bu, delili olmayan bir ifadedir. @sec:dial-friedman tanığı geri getirir.

::: check chk:dial-heyting

1. $\exists x \, \forall y \, (f(x) \le f(y))$'yi @eq:dial-negative ile çevirin. Sonucun neyi iddia ettiğini sözle söyleyin.
2. $\mathsf{PA}$'nın $\mathsf{HA}$'da eksik olan tek kuralı hangisidir? @thm:dial-negative ispatı onu nerede ele alır?
3. $\mathsf{HA}$ her $A$ formülü için $\neg \neg (A \vee \neg A)$'yı ispatlar. Bu, $A \vee \neg A$'yı ispatlamadığı $A$ formüllerinin bulunmasıyla neden çelişmez?
:::
