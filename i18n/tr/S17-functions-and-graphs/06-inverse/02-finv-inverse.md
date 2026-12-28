---
title: "Ters fonksiyon"
source: content/S17-functions-and-graphs/06-inverse/02-finv-inverse.md
source_hash: "de23e4fb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$f$ birebir olsun. $f$'nin her $y$ çıktısı tek bir $x$ girdisinden gelir. Geriye doğru çalışan makine $y$'yi bu $x$'e götürür. Bu kısımda onu tanımlayacak, onu anlatan iki kuralı ispatlayacak ve formülünü bulmayı öğreneceğiz.

## Tanım

::: definition def:finv-inverse (Ters fonksiyon)
$f$, tanım kümesi $A$ ve görüntü kümesi $B$ olan birebir bir fonksiyon olsun. $f$'nin tersi, tanım kümesi $B$ olan $f^{-1}$ fonksiyonudur: her $y \in B$ için $f^{-1}(y)$, $A$ içinde $f(x) = y$ eşitliğini sağlayan $x$ sayısıdır.
:::

Tanımdaki $x$ sayısı vardır, çünkü $y$, $f$'nin görüntü kümesindedir. Bu sayı tektir, çünkü $f$ birebirdir. Böylece $f^{-1}$ bir fonksiyondur. $f^{-1}$'i “$f$'nin tersi” diye okuruz. $f$'nin **ters fonksiyon**u, girdilerle çıktıların rollerini değiştirir:
$$ f^{-1}(y) = x \quad \text{ancak ve ancak} \quad f(x) = y, $$
burada $x \in A$ ve $y \in B$ alınır. Yani $f^{-1}$'in tanım kümesi $f$'nin görüntü kümesidir, $f^{-1}$'in görüntü kümesi de $f$'nin tanım kümesidir. Birebir olmayan bir fonksiyonun tersi yoktur: $x_1 \ne x_2$ olmak üzere $y = f(x_1) = f(x_2)$ çıktısı için $f^{-1}(y)$'nin iki değeri gerekirdi. Ders kitapları tersin var olması için $f$'nin birebir ve örten olmasını ister. Örten, görüntü kümesinin değer kümesine eşit olması demektir. Biz bu bölümde değer kümesi olarak her zaman $B$ görüntü kümesini alırız. Bu yüzden her birebir fonksiyon örten de olur ve tersi vardır.

Sonlu bir küme üzerindeki fonksiyon için okları ters çeviririz. @fig:finv-arrows, $\{1, 2, 3, 4\}$ üzerinde $f(1) = 3$, $f(2) = 1$, $f(3) = 4$ ve $f(4) = 2$ olan birebir bir $f$ fonksiyonunu gösteriyor. Ters çevrilmiş oklar $f^{-1}(3) = 1$, $f^{-1}(1) = 2$, $f^{-1}(4) = 3$ ve $f^{-1}(2) = 4$ değerlerini verir.

::: figure fig:finv-arrows {fig=s17-finv-arrows width=0.8}
(a) Birebir bir $f$ fonksiyonunun okları. (b) Aynı okların ters çevrilmesi $f^{-1}$'i verir. (c) $g$ fonksiyonu 1 ve 3'ü aynı değer olan 2'ye götürür. Oklar ters çevrilince 2'den iki ok çıkardı: $g$'nin tersi yoktur.
:::

## Sadeleştirme kuralları

$f^{-1}$ makinesi $f$'nin yaptığını geri çevirir, $f$ de $f^{-1}$'in yaptığını geri çevirir. Bölüm 5'in diliyle, iki bileşke de her girdiyi değiştirmeden geri verir: $f^{-1} \circ f$ bunu $A$ üzerinde, $f \circ f^{-1}$ ise $B$ üzerinde yapar.

::: proposition prop:finv-cancel (Sadeleştirme kuralları)
$f$, tanım kümesi $A$ ve görüntü kümesi $B$ olan birebir bir fonksiyon olsun. O zaman

1. her $x \in A$ için $f^{-1}\big(f(x)\big) = x$;
2. her $y \in B$ için $f\big(f^{-1}(y)\big) = y$.
:::

::: proof
1. $x \in A$ olsun ve $y = f(x)$ alalım. O zaman $y \in B$ ve $x$, $f(x) = y$ eşitliğini sağlayan $A$ içindeki sayıdır. @def:finv-inverse gereği $f^{-1}(y) = x$.
2. $y \in B$ olsun ve $x = f^{-1}(y)$ alalım. @def:finv-inverse gereği $x \in A$ ve $f(x) = y$.
:::

Sadeleştirme kuralları, $f^{-1}$ için bir tahminin ne zaman doğru olduğunu da söyler.

::: proposition prop:finv-check (Ters fonksiyon için bir koşul)
$f$'nin tanım kümesi $A$, görüntü kümesi $B$ olsun ve $g$, tanım kümesi $B$ olan bir fonksiyon olsun. Her $x \in A$ için $g(f(x)) = x$ ve her $y \in B$ için $f(g(y)) = y$ olsun. O zaman $f$ birebirdir ve $g = f^{-1}$.
:::

::: proof
$f(x_1) = f(x_2)$ olsun. Her iki yana $g$ uygulayalım: $x_1 = g(f(x_1)) = g(f(x_2)) = x_2$. Demek ki $f$ birebirdir ve tanım kümesi $B$ olan $f^{-1}$ vardır. $y \in B$ olsun ve $x = g(y)$ alalım. $y$, $f$'nin görüntü kümesinde olduğundan bir $a \in A$ için $y = f(a)$ olur. O zaman $x = g(f(a)) = a$, yani $x \in A$. Ayrıca $f(x) = f(g(y)) = y$. @def:finv-inverse gereği $f^{-1}(y) = x = g(y)$.
:::

## Formül bulmak

$f^{-1}$ için bir formül bulmak üzere $y = f(x)$ denklemini $x$ için çözeriz. Görüntü kümesindeki her $y$ için tek bir $x$ bulabilmek amacıyla, her adımdan geri dönülebilmelidir. Sonuç $x = f^{-1}(y)$ olur. Pek çok kitap sonra değişkenin adını değiştirip $f^{-1}(x)$ yazar, böylece girdiye yine $x$ denir. Bölüm 5'te açıklandığı gibi, girdinin adı önemli değildir.

::: example ex:finv-linear (Doğrusal bir fonksiyon)
$f(x) = 2x + 3$ olsun. $y = 2x + 3$ denklemini çözelim: $x = \frac{y - 3}{2}$. Yani $f^{-1}(y) = \frac{y - 3}{2}$ ya da $f^{-1}(x) = \frac{x - 3}{2}$. @prop:finv-check ile kontrol edin: $f^{-1}(f(x)) = \frac{(2x + 3) - 3}{2} = x$ ve $f(f^{-1}(x)) = 2 \cdot \frac{x - 3}{2} + 3 = x$.
:::

Bölüm girişindeki su deposu da aynı biçimde çalışır. $V = 200 + 15t$ denkleminden $t = \frac{V - 200}{15}$ elde ederiz. Bu bağlamda $f$'nin tanım kümesi pompanın çalıştığı süredir, $f^{-1}$'in tanım kümesi ise deponun ulaştığı hacimlerin kümesidir.

::: example ex:finv-fraction (Bir kesir)
$x \ne 2$ olmak üzere $f(x) = \frac{x + 1}{x - 2}$ olsun. $f^{-1}$'i tanım kümesiyle birlikte bulun.

$y = \frac{x + 1}{x - 2}$ denklemini $x$ için çözün. $x - 2$ ile çarpın: $y(x - 2) = x + 1$, yani $yx - 2y = x + 1$ ve $x(y - 1) = 2y + 1$. $y \ne 1$ için $x = \frac{2y + 1}{y - 1}$ bulunur. $y = 1$ için denklem $0 = 3$ olur ve çözümü yoktur. Bu $x$ hiçbir zaman 2 değildir, çünkü $2y + 1 = 2(y - 1)$ eşitliği $1 = -2$ verir. Demek ki $f$'nin görüntü kümesi $y \ne 1$ olan tüm sayılardır, bu kümedeki her $y$ tek bir $x$'ten gelir ve
$$ f^{-1}(x) = \frac{2x + 1}{x - 1}, \qquad x \ne 1. $$
Kontrol: $f^{-1}(f(0)) = f^{-1}\left(-\frac12\right) = \frac{-1 + 1}{-\frac32} = 0$.
:::

Bu örnek yararlı bir yan sonuç gösterir. $y = f(x)$ denklemini $x$ için çözmek, aynı zamanda $f$'nin görüntü kümesini bulmaktır: görüntü kümesi, çözümü olan $y$ değerlerinin kümesidir.

::: example ex:finv-cube-root (Bir küp)
$f(x) = x^3 + 1$ olsun. $y = x^3 + 1$ denklemini çözelim: $x^3 = y - 1$. @prop:finv-cube gereği küp fonksiyonu her değeri en çok bir kez alır. Küpü $y - 1$ olan tek sayı da $\sqrt[3]{y - 1}$ küpköküdür. Yani $f^{-1}(x) = \sqrt[3]{x - 1}$ ve tanım kümesi $\mathbb{R}$'dir.
:::

::: pitfall pit:finv-reciprocal (Ters fonksiyon, çarpmaya göre ters değildir)
$f^{-1}$ içindeki $-1$, değerin üssü değildir. $f(x) = 2x$ için ters fonksiyon $f^{-1}(x) = \frac x2$'dir ama çarpmaya göre ters $\frac{1}{f(x)} = \frac{1}{2x}$'tir. $x = 4$ için birincisi 2, ikincisi $\frac18$ olur. Bu gösterim, Bölüm 5'teki yinelemelerle uyumludur: $f^2 = f \circ f$ ve $f^{-1}$, $f$'nin bir kez yaptığını geri çeviren fonksiyondur. Çarpmaya göre tersi parantezle, $\frac{1}{f(x)}$ ya da $\big(f(x)\big)^{-1}$ olarak yazarız.
:::

::: check chk:finv-inverse
1. $f(x) = \frac{x - 4}{3}$ fonksiyonunun tersini bulun ve iki sadeleştirme kuralıyla kontrol edin.
2. $x \ne -2$ olmak üzere $f(x) = \frac{3x}{x + 2}$ fonksiyonunun tersini ve $f$'nin görüntü kümesini bulun.
3. $f$ birebir olsun ve $f(2) = 7$, $f(5) = -1$ olsun. $f^{-1}(7)$, $f^{-1}(-1)$ ve $f\big(f^{-1}(7)\big)$ değerlerini bulun.
:::
