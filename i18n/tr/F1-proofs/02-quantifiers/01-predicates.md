---
title: Yüklemler ve tanım kümeleri
source: content/F1-proofs/02-quantifiers/01-predicates.md
source_hash: "b342d6bf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

“$x > 3$” cümlesine bakın. Bu bir önerme değildir, çünkü $x$'i bilmedikçe ne doğrudur ne yanlıştır. $x = 5$ koyarsanız “$5 > 3$” elde edersiniz ve bu doğrudur. $x = 2$ koyarsanız “$2 > 3$” elde edersiniz ve bu yanlıştır. Demek ki cümle bir makinedir: ona bir sayı verirsiniz, size bir önerme verir. Bölüm 1 böyle bir cümleye açık cümle demişti. Şimdi ona bir ad ve kesin bir anlam veriyoruz.

::: definition def:predicate (Yüklem)
$D$, nesnelerden oluşan bir topluluk olsun. $D$ üzerinde bir **yüklem** (predicate), $x$ harfi içeren ve $D$'nin her $a$ nesnesi için $P(a)$ bir önerme olacak biçimde yazılan bir $P(x)$ cümlesidir. $D$ topluluğu yüklemin tanım kümesidir. $P$'nin **doğruluk kümesi** (truth set), $D$'nin $P(a)$'nın doğru olduğu $a$ nesnelerinden oluşan topluluktur.
:::

::: lean def:predicate
:::

$x$ yerine $a$ koyduğumuzda elde ettiğimiz önermeyi $P(a)$ diye yazarız. Bir yüklemdeki harf bir yer tutucudur. “$x > 3$” yüklemi ile “$t > 3$” yüklemi, yer için başka bir ad kullanılan aynı yüklemdir.

::: example ex:quant-small-domain (Küçük bir tanım kümesinde yüklem)
Tanım kümesi $D$, 1'den 24'e kadar olan doğal sayılar olsun ve $P(x)$ “$x$ asaldır” olsun. O zaman $P(2)$, $P(3)$ ve $P(23)$ doğru, $P(1)$, $P(9)$ ve $P(24)$ yanlıştır. $P$'nin doğruluk kümesi
$$ 2, 3, 5, 7, 11, 13, 17, 19, 23 , $$
yani 24'e kadar olan dokuz asal sayıdır. @fig:quant-truth-set içindeki resim bunları boyalı gösterir.
:::

::: figure fig:quant-truth-set {fig=f1-truth-set width=0.8}
1'den 24'e kadar olan doğal sayılardan oluşan tanım kümesi, her sayı için bir nokta. Boyalı noktalar “$x$ asaldır” yükleminin doğruluk kümesini oluşturur: yüklemin doğru bir önerme verdiği dokuz sayı.
:::

Bölüm 4 bu türden bir topluluğa küme der ve $D$ üzerinde $P$'nin doğruluk kümesini $\{x \in D \mid P(x)\}$ diye yazar. Bu bölümde yalnızca topluluk fikrine ve “$D$'de” sözlerine ihtiyacımız var.

## Tanım kümesi önemlidir

Tanım kümesi yüklemin bir parçasıdır. Aynı cümle, farklı tanım kümelerinde farklı doğruluk kümelerine sahip olabilir.

::: example ex:quant-domain-matters (Bir cümle, üç tanım kümesi)
$P(x)$, “$2x = 1$” olsun.

1. $\mathbb{N}$ tanım kümesinde doğruluk kümesi boştur: her $x$ doğal sayısı için $2x$ çifttir, 1 ise tektir.
2. $\mathbb{Z}$ tanım kümesinde doğruluk kümesi aynı nedenle boştur.
3. $\mathbb{Q}$ tanım kümesinde doğruluk kümesi tek bir sayı içerir: $\tfrac12$.

Şimdi $Q(x)$, “$x^2 = 4$” olsun. $\mathbb{N}$ üzerinde doğruluk kümesi yalnızca 2 sayısını içerir. $\mathbb{Z}$ üzerinde ise $2$ ve $-2$ olmak üzere iki sayıdır.
:::

Bu yüzden harf içeren bir cümleyle karşılaştığınızda önce harfin nerede yaşadığını sorun. Okul cebirinde tanım kümesi çoğu zaman söylenmezdi: sayı doğrusunun sayılarıydı. Bu kitapta onu söyleriz.

Denklemler ve eşitsizlikler yüklemdir. Bir denklemi çözmek, bir yüklemin doğruluk kümesini bulmaktır. $x^2 - 5x + 6 = 0$ denklemini $\mathbb{R}$ üzerinde çözdüğünüzde doğruluk kümesinin 2 ve 3 sayıları olduğunu bulursunuz. $x^2 + 1 = 0$ denklemini $\mathbb{R}$ üzerinde çözdüğünüzde doğruluk kümesinin boş olduğunu bulursunuz.

## İki harfli yüklemler

Bir cümlede birden fazla harf olabilir. “$x < y$” cümlesi, hem $x$'e hem $y$'ye değer verdiğinizde bir önerme olur. Buna iki harfli bir $P(x, y)$ yüklemi deriz. Tanım kümesi, $a$ ve $b$'nin harflerin tanım kümelerinde olduğu $(a, b)$ ikililerinin topluluğudur. Örneğin doğal sayı ikilileri üzerinde “$x < y$”, $(2, 7)$ ikilisi için “$2 < 7$” doğru önermesini, $(7, 2)$ ikilisi için “$7 < 2$” yanlış önermesini verir. İkilideki sıra önemlidir.

Yalnızca bir harfe değer verdiğinizde diğer harfin bir yüklemini elde edersiniz. $x = 2$ için “$x < y$” cümlesinden $y$ harfinin “$2 < y$” yüklemini elde edersiniz. Bunun $\mathbb{N}$ üzerindeki doğruluk kümesi $3, 4, 5, \dots$ sayılarıdır. Bu adım, @sec:nested-quantifiers kısmındaki iç içe niceleyicilerin kaynağıdır.

Yüklemler bağlaçlarla birleşir. $P(x)$ ve $Q(x)$, $D$ üzerinde yüklemlerse, $P(x) \wedge Q(x)$, $P(x) \vee Q(x)$, $\neg P(x)$ ve $P(x) \Rightarrow Q(x)$ de $D$ üzerinde yüklemdir. $P(x) \wedge Q(x)$ yükleminin doğruluk kümesi, iki doğruluk kümesinde birden bulunan nesnelerden oluşur. $\neg P(x)$ yükleminin doğruluk kümesi, $D$'nin $P$'nin doğruluk kümesinde olmayan nesnelerinden oluşur. Bunlar @fig:stmt-venn-connectives içindeki resimlerdir; yalnızca şimdi daireler $P$ ve $Q$'nun doğruluk kümeleridir.

::: check chk:quant-predicates
1. $P(x)$, “$x^2 < 10$” olsun. Doğruluk kümesini $\mathbb{N}$ üzerinde ve $\mathbb{Z}$ üzerinde verin.
2. 1'den 10'a kadar olan doğal sayılar üzerinde $P(x)$, “$x$ çifttir” ve $Q(x)$, “$x > 4$” olsun. $P(x) \wedge Q(x)$ ve $P(x) \Rightarrow Q(x)$ yüklemlerinin doğruluk kümelerini verin.
3. “$x + y = y + x$”, gerçek sayı ikilileri üzerinde bir yüklem midir? Doğruluk kümesi nedir?
:::
