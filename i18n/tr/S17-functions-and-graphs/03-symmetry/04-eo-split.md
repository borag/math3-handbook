---
title: "Bir fonksiyonun çift kısmı ve tek kısmı"
source: content/S17-functions-and-graphs/03-symmetry/04-eo-split.md
source_hash: "1541372d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$x^3 + x^2 - 2x + 1$ polinomu ne çifttir ne de tektir. Ama doğal bir biçimde iki parçaya ayrılır: üssü çift olan terimler, $x^2 + 1$, ve üssü tek olan terimler, $x^3 - 2x$. Birinci parça çift, ikinci parça tektir. Bu kısımda, tanım kümesi simetrik olan her fonksiyonun, ayıracak terimleri olmasa bile, bu biçimde ayrıldığını göstereceğiz.

## Parçaları bulmak

$f = E + O$ olsun; $E$ çift, $O$ tek olsun. O zaman tanım kümesindeki her $x$ için
$$ f(x) = E(x) + O(x), \qquad f(-x) = E(x) - O(x). $$
İki eşitliği toplayıp 2'ye bölün, sonra birbirinden çıkarıp 2'ye bölün. Bu şunu verir:
$$ E(x) = \frac{f(x) + f(-x)}{2}, \qquad O(x) = \frac{f(x) - f(-x)}{2}. $$
Demek ki parçalar varsa bu formüllerle verilir. Şimdi bu formüllerin her zaman işe yaradığını kontrol edelim.

::: theorem thm:eo-split (Çift kısım ve tek kısım)
$f$, tanım kümesi $D$ simetrik olan bir fonksiyon olsun. $D$ içindeki $x$ için
$$ E(x) = \frac{f(x) + f(-x)}{2}, \qquad O(x) = \frac{f(x) - f(-x)}{2} $$
alın. O zaman $E$ çifttir, $O$ tektir ve $f = E + O$ olur. Bu üç özelliği sağlayan fonksiyon çifti yalnızca budur.
:::

::: proof
$D$ simetrik olduğu için $E$ ve $O$ fonksiyonları $D$ üzerinde tanımlıdır. $D$ içindeki $x$ için
$$ E(-x) = \frac{f(-x) + f(x)}{2} = E(x), \qquad O(-x) = \frac{f(-x) - f(x)}{2} = -O(x). $$
Yani $E$ çift, $O$ tektir. Ayrıca $E(x) + O(x) = \frac{2f(x)}{2} = f(x)$.

$E_1$ çift, $O_1$ tek ve $f = E_1 + O_1$ olsun. Teoremden önceki hesap, her $x$ için $E_1(x) = \frac{f(x) + f(-x)}{2} = E(x)$ ve $O_1(x) = O(x)$ olduğunu gösterir. Yani $E_1 = E$ ve $O_1 = O$.
:::

$E$ fonksiyonuna $f$'nin çift kısmı, $O$ fonksiyonuna $f$'nin tek kısmı denir: **çift kısım** ve **tek kısım**, $f$'nin iki parçasıdır. Çift kısım, $f$ ile onun $y$ eksenine göre simetriğinin ortalamasıdır. Tek kısım, farkın yarısıdır.

::: example ex:eo-split-poly
$f(x) = x^3 + x^2 - 2x + 1$ olsun. O zaman $f(-x) = -x^3 + x^2 + 2x + 1$ ve
$$ E(x) = \frac{2x^2 + 2}{2} = x^2 + 1, \qquad O(x) = \frac{2x^3 - 4x}{2} = x^3 - 2x. $$
Formüller terimleri üssün çift ya da tek olmasına göre ayırır. @fig:eo-split içinde $f$ ve iki parçası görülüyor. Her $x$ için $f$'nin yüksekliği, diğer iki yüksekliğin toplamıdır. Örneğin $x = 2$ için $E(2) = 5$, $O(2) = 4$ ve $f(2) = 9$ buluruz.
:::

::: figure fig:eo-split {fig=s17-eo-split width=0.8}
$y = x^3 + x^2 - 2x + 1$ fonksiyonu (düz çizgi), çift kısmı $y = x^2 + 1$ (kesikli çizgi) ve tek kısmı $y = x^3 - 2x$ (noktalı çizgi). Her $x$ için düz çizgili eğrinin yüksekliği, diğer iki yüksekliğin toplamıdır.
:::

## Terimi olmayan fonksiyonlar

Bir kesirde terimleri ayıramayız, ama formüller yine işe yarar.

::: example ex:eo-split-fraction
Simetrik $(-1, 1)$ tanım kümesinde $f(x) = \frac{1}{1 - x}$ olsun. O zaman
$$ E(x) = \frac12\left(\frac{1}{1 - x} + \frac{1}{1 + x}\right) = \frac12 \cdot \frac{(1 + x) + (1 - x)}{1 - x^2} = \frac{1}{1 - x^2}, $$
$$ O(x) = \frac12\left(\frac{1}{1 - x} - \frac{1}{1 + x}\right) = \frac12 \cdot \frac{(1 + x) - (1 - x)}{1 - x^2} = \frac{x}{1 - x^2}. $$
Kontrol: $\frac{1}{1 - x^2} + \frac{x}{1 - x^2} = \frac{1 + x}{(1 - x)(1 + x)} = \frac{1}{1 - x}$. @prop:eo-rules kurallarına göre çift kısım çift, tek kısım tektir.
:::

::: example ex:eo-split-shift
$f(x) = (x + 1)^2$ olsun. O zaman $f(x) = x^2 + 2x + 1$. Çift kısım $x^2 + 1$, tek kısım $2x$'tir. Yani ötelenmiş parabol, $x^2 + 1$ parabolü ile orijinden geçen bir doğrunun toplamıdır.
:::

::: example ex:eo-split-even
$f$ çiftse $f(-x) = f(x)$ olur, bu yüzden çift kısmı $f$, tek kısmı 0'dır. $f$ tekse çift kısmı 0, tek kısmı $f$'dir. Yani $f$, ancak ve ancak tek kısmı sıfır fonksiyonuysa çifttir.
:::

Bu ayrım, tanım kümesi $\mathbb{R}$ olan S18'deki üstel fonksiyonlar için de geçerlidir. Örneğin $2^x$ fonksiyonunun çift kısmı $\frac{2^x + 2^{-x}}{2}$, tek kısmı $\frac{2^x - 2^{-x}}{2}$'dir.

::: pitfall pit:eo-split-domain (Ayrım için tanım kümesi simetrik olmalıdır)
$\sqrt x$ fonksiyonunun ne çift kısmı vardır ne de tek kısmı, çünkü $x > 0$ için $\sqrt{-x}$ tanımlı değildir. Formülleri kullanmadan önce tanım kümesinin simetrik olduğunu kontrol edin.
:::

::: check chk:eo-split
1. $f(x) = 2x^4 - x^3 + 5x - 3$ fonksiyonunun çift kısmını ve tek kısmını bulun.
2. $f(x) = (x - 2)^2$ fonksiyonunun çift kısmını ve tek kısmını bulun.
3. $f$ fonksiyonu için $f(3) = 10$ ve $f(-3) = 4$ olsun. $E(3)$, $O(3)$, $E(-3)$ ve $O(-3)$ değerlerini bulun.
4. $(-2, 2)$ tanım kümesinde $f(x) = \frac{1}{x + 2}$ fonksiyonunun tek kısmının $\frac{-x}{4 - x^2}$ olduğunu gösterin.
:::
