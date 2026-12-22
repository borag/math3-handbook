---
title: Bir ispat nasıl yazılır
source: content/F1-proofs/12-lean-proofs/02-writing-proofs.md
source_hash: "85fe2913"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir ispat bir okuyucu için yazılır. Bu kitapta okuyucu, önceki bölümleri bilen, çalışmaya istekli ve sizin aklınızın içini göremeyen bir sınıf arkadaşıdır. İspat, bu okuyucunun her adımı size sormadan kontrol etmesini sağlamalıdır. Bu kısım bunu mümkün kılan kuralları verir: bir ispatın sırası, mantığını taşıyan sözcükler, gösterimin kullanımı ve ayrıntı düzeyi.

## Önce taslak, sonra yazım

Az sayıda ispat son sırasıyla bulunur. Örnekler denersiniz, şekiller çizersiniz, hedeften geriye doğru çalışırsınız ve denklemleri rastgele bir sırayla yazarsınız. Bu taslaktır ve müsvedde kâğıdına aittir. İddianın neden doğru olduğunu görünce ispatı okuyucu için baştan, ileriye doğru yazarsınız. @fig:draft-and-final, örten iki fonksiyonun bileşkesinin örten olduğunun ispatının (@prop:comp-surjective) taslağını ve son metnini gösteriyor.

::: figure fig:draft-and-final {fig=f1-draft-and-final width=1.0}
$f \colon A \to B$ ve $g \colon B \to C$ örten olduğunda $g \circ f$'nin örten olduğunun ispatının taslağı ve son metni. Soldaki taslak $z$'den geriye doğru çalışır, okları vardır ama cümlesi yoktur. Sağdaki son metin “... olsun” kalıbıyla başlar, her nesnenin ilk göründüğü yerde adını verir, her adım için bir gerekçe gösterir ve iddiayla biter.
:::

Taslak geriye doğru çalışır: $z$'ye ulaşmak için $g(y) = z$ olan bir $y$ gerekir ve $y$'ye ulaşmak için $f(x) = y$ olan bir $x$ gerekir. Son ispat ileriye doğru ilerler:

*İspat.* $z \in C$ olsun. $g$ örten olduğundan $g(y) = z$ olan bir $y \in B$ vardır. $f$ örten olduğundan $f(x) = y$ olan bir $x \in A$ vardır. O zaman $(g \circ f)(x) = g(f(x)) = g(y) = z$ olur. Yani $C$'nin her elemanı $g \circ f$'nin bir değeridir ve $g \circ f$ örtendir.

Son metnin her cümlesi tek bir iş yapar ve ilk sözcükleri bunun hangi iş olduğunu söyler.

## Bir ispatın sırası

Bir ispat, Bölüm 3'ün açıkladığı gibi, önermesinin biçimini izler.

1. Nesneleri tanıtın. “Her $x \in A$ için ...” biçimindeki bir önerme için “$x \in A$ olsun.” ile başlayın. Bir koşullu önerme için “... olduğunu varsayalım.” ile başlayın. Okuyucu böylece neyin sabit, neyin varsayım olduğunu bilir.
2. İspat doğrudan değilse planı duyurun: “$n$ üzerinden tümevarım kullanırız”, “Çelişki elde etmek için ... olduğunu varsayalım”, “Karşıt tersi ispatlarız”.
3. Adımları, her biri gerekçesiyle birlikte verin.
4. İspatlanacak önermeyle, iddianın sözcükleriyle bitirin. Bir varlık iddiasında son, nesneyi gösterir ve özelliklerini kontrol eder.

“Ancak ve ancak” içeren bir ispat veya durumlara ayırarak ispat gibi birkaç parçalı bir ispat, her parçanın nerede başladığını söyler: “Önce ... olduğunu varsayalım”, “Tersine, ...”, “Durum 1: $n$ çifttir.”

## Bir ispatın sözcükleri

Küçük bir sözcük kümesi bir ispatın mantığını taşır. Her birini kendi işi için kullanın.

| Sözcükler | İş | Örnek |
| --- | --- | --- |
| olsun, alalım, sabitleyelim | keyfî bir nesne tanıtmak | $x \in A$ olsun. |
| varsayalım | bir hipotez tanıtmak | $n$'nin tek sayı olduğunu varsayalım. |
| o zaman, yani, dolayısıyla, bu yüzden | önceki söylenenlerin bir sonucunu belirtmek | Dolayısıyla $p \mid 1$. |
| çünkü, ... gereğince | bir adımın gerekçesini vermek | @thm:strong-induction gereğince ... |
| vardır, seçelim | bir varlık önermesini kullanmak | $n = 2k + 1$ olan bir $k$ seçelim. |
| göstermek yeterlidir | hedefi daha güçlü bir hedefle değiştirmek | $f$'nin birebir olduğunu göstermek yeterlidir. |
| bu, ... ile çelişir | çelişkiyle ispatı bitirmek | Bu, $b$'nin seçimiyle çelişir. |

Bir adımın kolay olduğunu okuyucuya söyleyen sözcüklerden kaçının. Bir adım kolaysa okuyucu onu böyle bir sözcük olmadan görür. Zorsa sözcük yardımcı olmaz ve adımı zor bulan okuyucu kendini kaybolmuş hisseder. Her cümleye “elimizde var” ile başlamaktan da kaçının: bu, olgunun varsayıldığını, ispatlandığını veya ispatlanmak üzere olduğunu gizler.

Cümlelerle yazın. “$x \in A \Rightarrow f(x) \in B \Rightarrow \ldots$” gibi bir sembol zinciri okunması zor bir şeydir, çünkü ok “gerektirir”, “yani” veya “sonra” anlamına gelebilir. Formüller cümlenin parçalarıdır ve bir cümle, bir formülle bittiğinde bile nokta ile biter.

## Gösterim

- Her nesneye ilk göründüğü yerde ad verin ve nesnenin ne türden olduğunu söyleyin: yalnızca “$k$ olsun” demeyin, “$k$ bir tam sayı olsun” deyin.
- Bir harfi iki nesne için kullanmayın. İki tek sayı varsa iki harf gerekir: $m = 2k + 1$ ve $n = 2l + 1$.
- Önermenin gösterimini koruyun. Önerme $f \colon A \to B$ diyorsa ispatta $\varphi$'ye geçmeyin.
- Yeni bir sembolü yalnızca birden çok kez kullanacaksanız tanıtın.

## Doğru ayrıntı düzeyi

Her adım, sınıf arkadaşınız tarafından birkaç saniyede kontrol edilebilir olmalıdır. Yalnızca bir tanım ve bir satırlık cebir kullanan bir adım daha fazla söze ihtiyaç duymaz. Daha önceki bir sonucu kullanan adım onun adını verir. Kendi başına bir akıl yürütme gerektiren adım bir lemma olur veya ispatın içinde kendi kısa ispatı olan bir iddiaya dönüşür.

Çok az ayrıntı işi gizler; @ex:lp-euclid içindeki “$m$'nin bir asal böleni vardır” bunu yaptı. Çok fazla ayrıntı fikri gizler. Asallar hakkındaki bir ispatın ortasında $2 + 3 = 5$ eşitliğini Peano aksiyomlarından kontrol eden bir ispat doğrudur ama okuyucu planı kaybeder. İçinde bulunduğunuz bölümün düzeyinde yazın. Bu bölümde Bölüm 11'in aritmetik kuralları bilinir ve onları tek söz etmeden kullanabilirsiniz.

::: check chk:lp-write
1. Cümleler olarak yeniden yazın: “$n$ tek $\Rightarrow$ $n = 2k + 1$ $\Rightarrow$ $n^2 = 4k^2 + 4k + 1$ $\Rightarrow$ tek.”
2. Yukarıdaki tablodaki hangi sözcükler çelişkiyle ispatı duyurur?
3. @fig:draft-and-final içindeki son ispatta hangi cümle $f$'nin örten olduğunu kullanır?
:::
