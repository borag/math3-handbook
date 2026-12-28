---
title: Her ve vardır
source: content/F1-proofs/02-quantifiers/02-for-all-there-exists.md
source_hash: "a2449add"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yüklem, harfinin yerine bir değer koyduğunuzda önermeye dönüşür. Ondan, bir değer seçmeden önerme elde etmenin iki yolu daha vardır. @fig:quant-truth-set içindeki resimde yer alan 1'den 24'e kadar olan doğal sayılar üzerinde “$x$ asaldır” yüklemini alın. “Bu sayıların her biri asaldır” cümlesi bir önermedir ve yanlıştır: 1 asal değildir. “Bu sayılardan en az biri asaldır” cümlesi de bir önermedir ve doğrudur: 2 asaldır. Bu iki cümle, bütün tanım kümesi hakkında aynı anda konuşur.

::: definition def:universal-quantifier (Evrensel niceleyici)
$P(x)$, bir $D$ tanım kümesi üzerinde bir yüklem olsun. “her $x$ için $P(x)$” diye okunan $\forall x \, P(x)$ önermesi, $D$'nin her $a$ nesnesi için $P(a)$ doğruysa doğrudur, aksi hâlde yanlıştır. $\forall$ simgesine **evrensel niceleyici** (universal quantifier) denir.
:::

::: lean def:universal-quantifier
:::

::: definition def:existential-quantifier (Varlıksal niceleyici)
$P(x)$, bir $D$ tanım kümesi üzerinde bir yüklem olsun. “$P(x)$ olan bir $x$ vardır” diye okunan $\exists x \, P(x)$ önermesi, $D$'nin en az bir $a$ nesnesi için $P(a)$ doğruysa doğrudur, aksi hâlde yanlıştır. $\exists$ simgesine **varlıksal niceleyici** (existential quantifier) denir.
:::

::: lean def:existential-quantifier
:::

$\forall$ simgesi, İngilizce “all” (hepsi) sözcüğündeki A harfinin ters çevrilmiş hâlidir. $\exists$ simgesi, “exists” (vardır) sözcüğündeki E harfinin aynadaki görüntüsüdür. Doğruluk kümesi diliyle: $\forall x \, P(x)$, doğruluk kümesinin bütün tanım kümesi olduğunu söyler. $\exists x \, P(x)$ ise doğruluk kümesinin boş olmadığını söyler.

Tanım kümesi bağlamdan anlaşılmıyorsa onu harfin ardından yazarız: $\forall x \in \mathbb{R}, \; x^2 \ge 0$ ve $\exists n \in \mathbb{N}, \; n^2 = 49$. $x \in \mathbb{R}$ ifadesini “$x$, $\mathbb{R}$'de” diye okuyun. Türkçede her niceleyici için birçok söz vardır. Aşağıdaki tablo bunlardan bazılarını gösteriyor.

| Simge | Sözcüklerle |
| --- | --- |
| $\forall x \, P(x)$ | her $x$ için $P(x)$; bütün $x$ için; herhangi bir $x$ için; her $x$, $P$ özelliğine sahiptir |
| $\exists x \, P(x)$ | $P(x)$ olan bir $x$ vardır; öyle bir $x$ vardır ki $P(x)$; bazı $x$ için; en az bir $x$, $P$ özelliğine sahiptir |

::: example ex:quant-number-statements (Sayılar hakkında niceleyicili önermeler)
1. $\forall x \in \mathbb{R}, \; x^2 \ge 0$. Doğru: bir gerçek sayının karesi hiçbir zaman negatif değildir.
2. $\exists x \in \mathbb{R}, \; 2x = 1$. Doğru: $x = \tfrac12$ alın.
3. $\exists x \in \mathbb{Z}, \; 2x = 1$. Yanlış: her $x$ tam sayısı için $2x$ çifttir.
4. $\forall n \in \mathbb{N}, \; n^2 \ge n$. Doğru: $n = 0$ için iki taraf da 0'dır. $n \ge 1$ için $n^2 = n \cdot n \ge n \cdot 1 = n$ olur.
5. $\forall x \in \mathbb{R}, \; x^2 \ge x$. Yanlış: $x = \tfrac12$ için $x^2 = \tfrac14$ olur ve $\tfrac14 < \tfrac12$'dir.
:::

Madde 4 ve 5, iki ayrı tanım kümesi üzerinde aynı cümleyi taşır ve doğruluk değerleri farklıdır. Tanım kümesi önermenin bir parçasıdır.

## Uzun bir “ve” ve uzun bir “veya”

Küçük bir tanım kümesinde niceleyiciler, Bölüm 1'deki bağlaçlardır. Tanım kümesi 1, 2, 3 sayıları olsun. O zaman
$$ \forall x \, P(x) \equiv P(1) \wedge P(2) \wedge P(3), \qquad \exists x \, P(x) \equiv P(1) \vee P(2) \vee P(3) . $$
Her $x$ için demek: 1 için ve 2 için ve 3 için demektir. Bir $x$ vardır demek: 1 sağlar veya 2 sağlar veya 3 sağlar demektir. $\mathbb{N}$ gibi sonsuz bir tanım kümesinde “ve”yi tek tek yazamayız, çünkü bu hiç bitmez. Niceleyiciler, bunu yine de söylememizi sağlayan araçlardır.

## Bağlı harfler

$\forall x \in \mathbb{R}, \; x^2 \ge 0$ önermesinde $x$ harfi tek bir sayının yerine geçmez. “$x$ nedir?” diye soramazsınız. Bu, $\sum_{i=1}^{3} i = 6$ ifadesindeki $i$ harfinin hangi sayı olduğunu sormaya benzer. Niceleyicinin harfi bağladığını söyleriz ve $x$'e **bağlı değişken** (bound variable) deriz. Adını değiştirebilirsiniz: $\forall t \in \mathbb{R}, \; t^2 \ge 0$ aynı önermedir.

Hiçbir niceleyicinin bağlamadığı bir harf cümleyi açık bırakır. “$\exists y \in \mathbb{Z}, \; x = 2y$” cümlesinde $y$ bağlıdır, $x$ bağlı değildir. Bu yüzden cümle $x$'in bir yüklemidir ve “$x$ çifttir” der. $\mathbb{Z}$ üzerindeki doğruluk kümesi çift tam sayılardır.

## Koşullu niceleyiciler

Bir önerme çoğu zaman tanım kümesinin yalnızca bir kısmı hakkında konuşur. “2'den büyük her asal sayı tek sayıdır” tam sayılar hakkında konuşur ama yalnızca 2'den büyük asallar hakkındadır. Simgelerle koşulu bir koşullu önermenin içine koyarız:
$$ \forall n \in \mathbb{Z}, \; \bigl( n \text{ asaldır} \wedge n > 2 \bigr) \Rightarrow n \text{ tektir} . $$
Koşulu sağlamayan $n$ sayıları için hipotez yanlıştır, bu yüzden koşullu önerme doğrudur ve bu $n$ sayıları zarar vermez. “Vardır” ise “gerektirir” yerine “ve” ile çalışır. “En az bir asal sayı çifttir” önermesi şöyle yazılır:
$$ \exists n \in \mathbb{Z}, \; n \text{ asaldır} \wedge n \text{ çifttir} . $$
Böyle önermeleri çoğu zaman kısaltırız. $\forall x, \; x > 0 \Rightarrow P(x)$ yerine $\forall x > 0, \; P(x)$ yazarız. $\exists x, \; x > 0 \wedge P(x)$ yerine de $\exists x > 0, \; P(x)$ yazarız.

::: pitfall pit:quant-wrong-connective (Koşulla birlikte yanlış bağlaç)
“En az bir asal sayı çifttir” önermesi $\exists n, \; n \text{ asaldır} \Rightarrow n \text{ çifttir}$ değildir. O önerme saçma bir nedenle doğrudur: $n = 9$ alın. O zaman “9 asaldır” yanlıştır, bu yüzden koşullu önerme doğrudur. Aynı biçimde “her asal sayı tek sayıdır” önermesi, her tam sayının hem asal hem tek sayı olduğunu söyleyen $\forall n, \; n \text{ asaldır} \wedge n \text{ tektir}$ değildir. $\forall$ ile “gerektirir”, $\exists$ ile “ve” kullanın.
:::

## Niceleyicili bir önerme nasıl ispatlanır

Tanımlar, her tür önermenin ispatının ne yapması gerektiğini söyler.

1. $\exists x \, P(x)$ önermesini ispatlamak için tanım kümesinden bir $a$ nesnesi bulun ve $P(a)$'nın doğru olduğunu gösterin. $a$'ya tanık deriz. $\exists n \in \mathbb{N}, \; n^2 = 49$ için tanık 7'dir.
2. Sonsuz bir tanım kümesinde $\forall x \, P(x)$ önermesini ispatlamak için nesneleri tek tek kontrol edemezsiniz. Tanım kümesinden keyfî bir $a$ nesnesi alırsınız, yani tanım kümesinde olmasından başka hiçbir şey varsaymadığınız bir nesne. Sonra $P(a)$'yı, böyle her $a$ için işleyen gerekçelerle ispatlarsınız. @ex:quant-number-statements örneğindeki madde 4 bu türden bir ispattır.
3. $\forall x \, P(x)$ önermesinin yanlış olduğunu göstermek için $P(a)$'nın yanlış olduğu bir $a$ nesnesi vermeniz yeter. Böyle bir $a$, okul cebirindeki gibi bir karşı örnektir. @ex:quant-number-statements örneğindeki madde 5, $\tfrac12$ karşı örneğini kullandı.
4. $\exists x \, P(x)$ önermesinin yanlış olduğunu göstermek için her $a$ için $P(a)$'nın yanlış olduğunu göstermelisiniz. Bu “her” içeren bir önermedir ve nedenini @sec:negating-quantifiers açıklar.

Kaç tane olursa olsun, örnekler sonsuz bir tanım kümesinde “her” içeren bir önermeyi hiçbir zaman ispatlamaz. $n^2 + n + 41$ polinomu $n = 0, 1, 2, \dots, 39$ için bir asal sayı verir, ama $n = 40$ için vermez ve Bölüm 3 bu hikâyeyi anlatır.

::: check chk:quant-for-all-exists
1. Her önermenin doğruluk değerini verin. (a) $\forall n \in \mathbb{N}, \; n + 1 > n$. (b) $\exists x \in \mathbb{Z}, \; x^2 = 2$. (c) $\forall x \in \mathbb{R}, \; x^3 \ge x$. (d) $\exists x \in \mathbb{Q}, \; 3x = 2$.
2. 1, 2, 3, 4 tanım kümesinde $\exists x, \; x^2 = x + 2$ önermesini dört önermenin “veya”sı olarak yazın ve doğru olup olmadığına karar verin.
3. “Tek sayı olan her tam sayının karesi tek sayıdır” önermesini, koşulu doğru bağlaçla kullanarak simgelerle yazın.
4. $\forall y \in \mathbb{R}, \; x + y > y$ cümlesinde hangi harfler bağlıdır, hangileri değildir? Cümle hangi $x$ değerleri için doğrudur?
:::
