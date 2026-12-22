---
title: Karşıt tersle ispat
source: content/F1-proofs/03-proofs/03-proof-by-contrapositive.md
source_hash: "c927e1a6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Şunu doğrudan ispatlamayı deneyin: $n^2$ çift ise $n$ çifttir. Hipotez, bir $k$ tam sayısı için $n^2 = 2k$ verir. Hüküm için $n = 2j$ gerekir. $n^2 = 2k$ eşitliğinden $n = \pm\sqrt{2k}$ elde ederiz ve burada tıkanırız. Bir karekök bize 2 çarpanı hakkında hiçbir şey söylemez.

Önermeyi çevirin. Bölüm 1, @prop:contrapositive önermesinde “$P$ ise $Q$” önermesinin ve “$Q$ değilse $P$ değil” önermesinin mantıksal olarak denk olduğunu gösterdi. Demek ki birinin ispatı ötekinin de ispatıdır. Burada karşıt ters şudur: “$n$ çift değilse $n^2$ çift değildir”. @prop:even-or-odd önermesine göre bu şu demektir: $n$ tek ise $n^2$ tektir. Bu da $m = n$ alınırsa @prop:pf-odd-product ile aynı şeydir.

“$P$ ise $Q$” önermesinin **karşıt tersle ispat**ı (proof by contrapositive), “$Q$ değilse $P$ değil” önermesinin doğrudan ispatıdır. “$Q$ değil” ifadesi, $P$'den daha fazla kullanılabilir bilgi veriyorsa işe yarar. Burada “$n$ tektir” ifadesi karesi kolay alınan $n = 2k + 1$ formülünü verir. “$n^2$ çifttir” ifadesi ise geri çözülmesi zor bir formül verir.

::: proposition prop:square-even-iff (Çift kareler)
$n$ bir tam sayı olsun. O zaman $n^2$ ancak ve ancak $n$ çiftse çifttir.
:::

::: proof
Bir “ancak ve ancak” önermesi iki koşullu önermedir (@prop:stmt-iff-two-implications), bu yüzden her birini ispatlarız.

$n$ çift ise bir $k$ tam sayısı için $n = 2k$ olur ve $n^2 = 4k^2 = 2(2k^2)$ çifttir. Bu yön doğrudan bir ispattır.

Öbür yön için karşıt tersi ispatlarız: $n$ çift değilse $n^2$ çift değildir. $n$ çift olmasın. @prop:even-or-odd önermesine göre $n$ tektir. $m = n$ alındığında @prop:pf-odd-product önermesine göre $n^2$ tektir, dolayısıyla @prop:even-or-odd önermesine göre çift değildir.
:::

::: lean prop:square-even-iff
:::

@fig:pf-contrapositive içindeki resim, ikinci yönün iki okunuşunu 0'dan 9'a kadar olan tam sayılar üzerinde gösterir. İki resim de aynı tam sayıları çerçeveler, ama onlara iki ayrı taraftan bakar.

::: figure fig:pf-contrapositive {fig=f1-contrapositive-arrows width=0.95}
0'dan 9'a kadar olan tam sayılar ve kareleri. (a) Karesi çift olan tam sayılar çerçevelenmiştir ve her biri çifttir. (b) Tek tam sayılar çerçevelenmiştir ve her birinin karesi tektir. Bu iki önerme birbirinin karşıt tersidir.
:::

::: example ex:pf-contra-sum (İki gerçek sayının toplamı)
İddia: $x$ ve $y$ gerçek sayılar olsun. $x + y \ge 2$ ise $x \ge 1$ veya $y \ge 1$ olur.

Doğrudan ispat zahmetlidir, çünkü ikisinden hangisinin geçerli olduğunu bilmeyiz. Karşıt ters şudur: ($x \ge 1$ veya $y \ge 1$) değilse $x + y < 2$ olur. De Morgan yasasına (@prop:de-morgan-logic) göre hipotez “$x < 1$ ve $y < 1$” olur. Şimdi iki eşitsizliği toplayın: $x + y < 1 + 1 = 2$. Bu, karşıt tersi ve dolayısıyla iddiayı ispatlar.
:::

Örnek, karşıt tersin işe yarayabileceğini gösteren ikinci bir işareti gösterir. Hüküm bir “veya” ise onun değillemesi bir “ve” olur ve bir “ve” size üzerinde çalışacağınız iki bilgi verir.

::: pitfall pit:pf-converse (Karşıt başka bir önermedir)
“$P$ ise $Q$” önermesinin karşıtı “$Q$ ise $P$” önermesidir. Bölüm 1'in gösterdiği gibi bu, ilk önermeye denk değildir. “$n$ çift ise $n^2$ çifttir” önermesini ispatladıysanız “$n^2$ çift ise $n$ çifttir” önermesini ispatlamış olmazsınız. Karşıt tersle ispatta iki parça da değişir: hipotez “$Q$ değil”, hüküm “$P$ değil” olur.
:::

::: check chk:pf-contrapositive
1. “$n^2$ tek sayı ise $n$ tek sayıdır” önermesinin karşıt tersini yazın. İspatlayın.
2. $m$ ve $n$ tam sayılar olsun. “$mn$ tek sayı ise $m$ tek sayıdır ve $n$ tek sayıdır” önermesinin karşıt tersini yazın ve ispatlayın.
3. Bir öğrenci “$n$ çift ise $n + 1$ tektir” önermesini ispatlıyor ve bunun “$n + 1$ tek ise $n$ çifttir” önermesini ispatladığını söylüyor. Bu akıl yürütmede ne yanlış? İkinci önerme doğru mu?
:::
