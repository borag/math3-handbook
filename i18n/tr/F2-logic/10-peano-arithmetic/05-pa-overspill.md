---
title: Taşma
source: content/F2-logic/10-peano-arithmetic/05-pa-overspill.md
source_hash: "8974549d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Standart olmayan bir modelde standart kısım $0$'ı içerir ve $S$ altında kapalıdır, ama modelin tamamı değildir. Tümevarım şeması gereğince hiçbir formül onu tanımlayamaz. Bu kısım, bu gözlemi standart olmayan elemanlar bulmak için bir araca dönüştürür.

::: theorem thm:pa-overspill (Taşma)
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun, $\varphi(x, y_1, \dots, y_m)$ bir formül olsun ve $b_1, \dots, b_m \in M$ olsun. Her $n \in \mathbb{N}$ için $\mathfrak{M} \models \varphi[\bar{n}^{\mathfrak{M}}, \bar{b}]$ ise, her $a \leq c$ için $\mathfrak{M} \models \varphi[a, \bar{b}]$ olacak şekilde standart olmayan bir $c$ vardır.
:::

::: proof
$\psi(x)$, $\bar{b}$ parametreleriyle $\forall z \, (z \leq x \to \varphi(z, \bar{b}))$ olsun. Her standart eleman $\psi$'yi sağlar, çünkü altındaki elemanlar standarttır (@prop:pa-standard-initial). $M$'nin her elemanı $\psi$'yi sağlıyorsa, standart olmayan herhangi bir $c$ işe yarar. Değilse en küçük sayı ilkesi (@prop:pa-least-number) gereğince $\neg \psi(e)$ olan en küçük bir $e$ elemanı vardır. O zaman $e$ standart değildir ve $e \neq 0$'dır, dolayısıyla Q3 gereğince bir $c$ için $e = S(c)$ olur. $c$ elemanı da standart değildir, çünkü $S$ standart elemanları standart elemanlara götürür. Ayrıca $c < e$ olduğundan ve $e$ en küçük olduğundan $\psi(c)$ sağlanır. Böylece $\varphi$, her $a \leq c$ için sağlanır.
:::

Standart olmayan modellerin bu özelliğine **taşma** (overspill) denir. Bu ad, standart kısmın tamamında doğru olan formülün standart olmayan kısma taştığını söyler. @fig:pa-overspill resmi gösteriyor.

::: figure fig:pa-overspill {fig=f2-pa-overspill width=0.95}
Taşma. $\varphi$ formülü, dolu noktalarla çizilen her standart $0, 1, 2, \dots$ sayısında sağlanır. $\mathsf{PA}$'nın bir modelinde tam olarak standart kısmın sonunda duramaz, bu yüzden standart olmayan bir $c$ elemanına ulaşan bir aralıkta sağlanır.
:::

::: proposition prop:pa-standard-not-definable (Standart kısım tanımlanamaz)
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun. $\mathfrak{M}$'nin standart kısmı, parametrelerle bile olsa, $\mathfrak{M}$ içinde tanımlanamaz. Standart olmayan elemanların kümesi de tanımlanamaz.
:::

::: proof
$\varphi(x, \bar{b})$ tam da standart elemanlarda doğru olsaydı, @thm:pa-overspill gereğince standart olmayan bir elemanda da doğru olurdu. $\varphi(x, \bar{b})$ standart olmayan elemanların kümesini tanımlasaydı, $\neg \varphi(x, \bar{b})$ standart kısmı tanımlardı.
:::

Standart olmayan elemanların kümesi boş değildir ve @lem:pa-blocks gereğince en küçük elemanı yoktur. Bu durum, yalnızca tanımlanabilir kümeler hakkında konuşan en küçük sayı ilkesiyle çelişmez. Aynı biçimde standart kısım, standart olmayan her elemanla sınırlıdır ama en küçük üst sınırı yoktur (@exr:pa-no-sup). @fig:pa-standard-cut standart kısım ile geri kalanı ayıran kesimi gösteriyor.

::: figure fig:pa-standard-cut {fig=f2-pa-standard-cut width=0.95}
Başlangıç dilimi olarak standart kısım. $0, 1, 2, \dots$ sayıları solda sonsuza dek sürer. Sağda, standart olmayan her $c$ elemanının yine standart olmayan bir $c - 1$ öncülü vardır. Bu yüzden kesimden sonra ilk eleman yoktur ve hiçbir formül kesimi belirleyemez.
:::

## Taşmayla eleman bulmak

Taşma, sonlu olguların bir ailesini standart olmayan tek bir elemana dönüştürür. Sonlu olgular çoğunlukla doğru $\Sigma_1$ cümleleridir ve @prop:pa-delta-zero-absolute gereğince $\mathsf{PA}$'nın her modelinde sağlanır.

::: proposition prop:pa-divisible-element (Bütün standart sayılara bölünen bir eleman)
$\mathfrak{M}$, $\mathsf{PA}$'nın standart olmayan bir modeli olsun. Her $n \geq 1$ için $\bar{n}^{\mathfrak{M}}$ sayısının böldüğü, standart olmayan bir $d \in M$ vardır.
:::

::: proof
$\varphi(x)$ şu formül olsun:
$$ \exists y \, \bigl( y \neq 0 \wedge \forall z < S(x) \; (z \neq 0 \to \exists w < S(y) \; (z \cdot w = y)) \bigr) , $$
Bu formül, $1, 2, \dots, x$ sayılarına bölünen bir $y \neq 0$ olduğunu söyler. Her $n \in \mathbb{N}$ için $\varphi(\bar{n})$ cümlesi $\mathfrak{N}$ içinde doğrudur, $y = n!$ alınır. Cümle $\Sigma_1$'dir, dolayısıyla $\mathfrak{M} \models \varphi(\bar{n})$. @thm:pa-overspill gereğince standart olmayan bir $c$ için $\mathfrak{M} \models \varphi[c]$ olur. $d$, $y$ için bir tanık olsun. $n \geq 1$ olan her standart $\bar{n}$, $c$'nin altındadır, bu yüzden $d$'yi böler. Ayrıca $d$ standart değildir: $d = \bar{m}^{\mathfrak{M}}$ olsaydı, $\mathfrak{M}$ içinde $\overline{m + 1}$ sayısı $\bar{m}$'yi bölerdi. @prop:pa-delta-zero-absolute gereğince $\mathbb{N}$ içinde $m + 1$ sayısı $m \neq 0$ sayısını bölerdi ve bu yanlıştır.
:::

O zaman $d + \bar{1}$ elemanının $\bar{1}$ dışında standart böleni yoktur: $n \geq 2$ olan bir $\bar{n}$ hem $d$'yi hem $d + \bar{1}$'i bölseydi, $\bar{1}$'i de bölerdi. Demek ki standart olmayan bir modelde, küçük asal çarpanı olmayan standart olmayan sayılar vardır. @exr:pa-nonstandard-prime aynı yolla standart olmayan bir asal bulur.

::: check chk:pa-overspill
1. $\mathfrak{M}$ standart olmayan bir model olsun ve $d \in M$ standart olmayan bir eleman olsun. $c \cdot c < d$ olacak şekilde standart olmayan bir $c$ olduğunu taşmayı kullanarak gösterin.
2. @prop:pa-divisible-element ispatında neden $d \neq 0$ gerekir?
3. Standart olmayan bir modelde çift elemanların kümesi tanımlanabilir mi? Standart çift elemanların kümesi tanımlanabilir mi?
:::
