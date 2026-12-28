---
title: Niceleyicili önermelerin değillenmesi
source: content/F1-proofs/02-quantifiers/03-negating-quantifiers.md
source_hash: "abe50b58"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir öğretmen şöyle diyor: “Her öğrenci sınavı geçti.” Bunun doğru olmadığını biliyorsunuz. Ne biliyorsunuz? Her öğrencinin kaldığını değil. Yalnızca en az bir öğrencinin geçmediğini biliyorsunuz. “Her öğrenci geçti” önermesinin değillemesi, “en az bir öğrenci geçmedi” önermesidir. Aynı biçimde, “en az bir öğrenci tam puan aldı” önermesinin değillemesi “en az bir öğrenci tam puan almadı” değildir. Değilleme “hiçbir öğrenci tam puan almadı” önermesidir, yani “her öğrenci tam puandan az aldı”.

Demek ki bir niceleyicinin önündeki “değil”, “her” ifadesini “vardır” ifadesine, “vardır” ifadesini “her” ifadesine çevirir ve yükleme geçer. Kuralı simgelerle yazalım.

::: proposition prop:negate-forall (“Her” ifadesinin değillemesi)
$P(x)$, bir $D$ tanım kümesi üzerinde bir yüklem olsun. O zaman $\neg \, \forall x \, P(x)$ ve $\exists x \, \neg P(x)$ aynı doğruluk değerine sahiptir.
:::

::: proof
$\forall x \, P(x)$ önermesi, ancak ve ancak $D$'nin en az bir $a$ nesnesi için $P(a)$ yanlış olduğunda yanlıştır. Bu durum, ancak ve ancak en az bir $a$ için $\neg P(a)$ doğru olduğunda gerçekleşir. Bu da $\exists x \, \neg P(x)$ önermesinin anlamıdır.
:::

::: lean prop:negate-forall
:::

::: proposition prop:negate-exists (“Vardır” ifadesinin değillemesi)
$P(x)$, bir $D$ tanım kümesi üzerinde bir yüklem olsun. O zaman $\neg \, \exists x \, P(x)$ ve $\forall x \, \neg P(x)$ aynı doğruluk değerine sahiptir.
:::

::: proof
$\exists x \, P(x)$ önermesi, ancak ve ancak $P(a)$ doğru olacak şekilde $D$'de hiçbir $a$ nesnesi bulunmadığında yanlıştır. Bu durum, ancak ve ancak her $a$ için $P(a)$ yanlış olduğunda, yani her $a$ için $\neg P(a)$ doğru olduğunda gerçekleşir. Bu da $\forall x \, \neg P(x)$ önermesinin anlamıdır.
:::

::: lean prop:negate-exists
:::

1, 2, 3 tanım kümesinde bu iki önerme, @prop:de-morgan-logic içindeki De Morgan yasalarıdır:
$$ \neg \bigl( P(1) \wedge P(2) \wedge P(3) \bigr) \equiv \neg P(1) \vee \neg P(2) \vee \neg P(3) , $$
ve “ve” ile “veya” yer değiştirince de aynısı geçerlidir. Yani yer değiştirme kuralı, uzun bir “ve” ile uzun bir “veya” için De Morgan yasasıdır. @fig:quant-negation-swap içindeki resim bunu $\neg$ işaretinin soldan sağa, her niceleyicinin üzerinden geçerek hareketi olarak çizer. Her adımda niceleyici değişir.

::: figure fig:quant-negation-swap {fig=f1-negation-swap width=0.9}
Yer değiştirme kuralı. $\neg$ işareti sağa doğru, her seferinde bir niceleyicinin üzerinden geçer ve geçtiği her niceleyici değişir: $\forall$ simgesi $\exists$ olur, $\exists$ simgesi $\forall$ olur. Sonunda işaret yüklemin önünde durur.
:::

## Sözcüklerle değillemeler

Bir değilleme, ancak onu okuyabildiğinizde işe yarar. “Değil”i gidebildiği kadar içeri itin, sonra sonucu sade sözcüklerle söyleyin.

::: example ex:quant-negate-words (Sayılar hakkındaki önermelerin değillemeleri)
1. “Her asal sayı tek sayıdır.” Simgelerle: $\forall n, \; n \text{ asal} \Rightarrow n \text{ tek}$. Değilleme $\exists n, \; \neg(n \text{ asal} \Rightarrow n \text{ tek})$ olur. @ex:stmt-negate-implication örneğine göre bir koşullu önermenin değillemesi “hipotez doğru, ama hüküm yanlış” önermesidir. Yani değilleme $\exists n, \; n \text{ asal} \wedge n \text{ çift}$ olur: “en az bir asal sayı çifttir”. Bu değilleme doğrudur ve 2 onun tanığıdır. Dolayısıyla ilk önerme yanlıştır.
2. “En büyük bir doğal sayı vardır.” Simgelerle: $\exists m \in \mathbb{N}, \; \forall n \in \mathbb{N}, \; n \le m$. Değilleme $\forall m \in \mathbb{N}, \; \exists n \in \mathbb{N}, \; n > m$ olur: “her doğal sayı için ondan büyük bir doğal sayı vardır”. Değilleme doğrudur: her $m$ için $m + 1$ sayısı daha büyüktür.
3. “$x > 0$ olan her gerçek sayının $\mathbb{Q}$ içinde bir karekökü vardır.” Değilleme şudur: “$\mathbb{Q}$ içinde karekökü olmayan, $x > 0$ olan bir gerçek sayı vardır”. Bölüm 3, $x = 2$ sayısının böyle bir sayı olduğunu ispatlar.
:::

Madde 2'de $\neg$ işareti iki niceleyicinin üzerinden geçti ve ikisi de değişti. Genel kural budur: her niceleyici için bir değişim. Sondaki yüklem de değillenir ve onunla birlikte her eşitsizlik de değillenir: $n \le m$ önermesinin değillemesi $n > m$ olur.

## Koşul kalır

$\forall x > 0, \; P(x)$ gibi bir koşul olduğunda, yer değiştirme kuralı niceleyici ve yüklem üzerinde işler ama koşul üzerinde işlemez. $\forall x > 0, \; P(x)$ önermesi $\forall x, \; x > 0 \Rightarrow P(x)$ demektir. Değillemesi $\exists x, \; x > 0 \wedge \neg P(x)$ olur, bu da $\exists x > 0, \; \neg P(x)$ demektir. Aynı biçimde $\exists x > 0, \; P(x)$ önermesinin değillemesi $\forall x > 0, \; \neg P(x)$ olur.

::: pitfall pit:quant-negate-condition (Koşulu değillemeyin)
“Her $\varepsilon > 0$ için $P(\varepsilon)$” önermesinin değillemesi “bir $\varepsilon > 0$ için $P(\varepsilon)$ değil” önermesidir. “Bir $\varepsilon \le 0$ için $P(\varepsilon)$ değil” değildir. $\varepsilon > 0$ koşulu harfin nerede yaşadığını söyler ve değilleme harfi yeni bir yere taşımaz.
:::

::: pitfall pit:quant-not-all (Hepsi değil, hiçbiri demek değildir)
“Cevapların hepsi doğru değil”, “cevapların hepsi doğru” önermesinin değillemesidir. En az bir cevabın yanlış olduğu anlamına gelir. Cevapların hepsinin yanlış olduğu anlamına gelmez. Günlük dil bunu bulandırır: “her parlayan altın değildir” sözü “parlayanların hiçbiri altın değildir” demek değildir, “parlayanların en az biri altın değildir” demektir. Matematikte “değil”i ait olduğu yere, niceleyicinin önüne ya da arkasına yazın.
:::

::: check chk:quant-negation
1. Her önermeyi değilleyin ve “değil”i gidebildiği kadar içeri itin. (a) $\forall x \in \mathbb{R}, \; x^2 > 0$. (b) $\exists n \in \mathbb{N}, \; n^2 = 2n$. (c) $\forall x > 0, \; \exists y > 0, \; y < x$.
2. Soru 1'deki önermelerin her biri için önerme mi, değillemesi mi doğrudur? Bir tanık ya da bir karşı örnek verin.
3. “Sınıftaki her öğrenci Tolstoy'dan en az bir kitap okudu” önermesini sade sözcüklerle değilleyin.
:::
