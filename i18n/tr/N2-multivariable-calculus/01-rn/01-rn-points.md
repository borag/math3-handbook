---
title: Noktalar ve vektörler
source: content/N2-multivariable-calculus/01-rn/01-rn-points.md
source_hash: "cd45f9e0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'de olduğu gibi $\mathbb{R}^n$, $n$ gerçek sayıdan oluşan $\mathbf{x} = (x_1, x_2, \dots, x_n)$ listelerinin kümesidir ve $x_i$, $\mathbf{x}$'in $i$. koordinatıdır. $n = 1$ için bu N1'deki doğru, $n = 2$ için düzlem, $n = 3$ için uzaydır. $\mathbb{R}^n$'nin elemanlarını kalın harfle, tek bir sayıyı ise A1'deki gibi düz harfle yazarız.

$\mathbb{R}^n$'nin bir elemanının iki okunuşu vardır. Nokta olarak bir yerdir: dronun yeri ya da $n$ ölçümle verilen bir makine durumu. Vektör olarak bir yer değiştirmedir: orijinden o yere ya da bir yerden başka bir yere giden ok. Cebir ikisi için de aynıdır. İki listeyi bileşen bileşen toplarız ve bir listeyi bir sayıyla bileşen bileşen çarparız (@def:sum-and-multiple):
$$ \mathbf{x} + \mathbf{y} = (x_1 + y_1, \dots, x_n + y_n) , \qquad c\mathbf{x} = (c x_1, \dots, c x_n) . $$
$\mathbf{y} - \mathbf{x}$ farkı, $\mathbf{x}$ noktasından $\mathbf{y}$ noktasına götüren vektördür, çünkü $\mathbf{x} + (\mathbf{y} - \mathbf{x}) = \mathbf{y}$. $\mathbf{x}$ ile $\mathbf{y}$'nin orta noktası $\tfrac12(\mathbf{x} + \mathbf{y})$'dir ve $0 \le t \le 1$ için $\mathbf{x} + t(\mathbf{y} - \mathbf{x})$ noktaları $\mathbf{x}$'ten $\mathbf{y}$'ye giden doğru parçasını oluşturur.

$\mathbf{e}_1 = (1, 0, \dots, 0)$, $\mathbf{e}_2 = (0, 1, 0, \dots, 0)$ ve bu şekilde $\mathbf{e}_n = (0, \dots, 0, 1)$ vektörüne kadar giden vektörler $\mathbb{R}^n$'nin standart tabanını oluşturur. Her $\mathbf{x}$, koordinatlar ağırlık olmak üzere şu birleşimdir:
$$ \mathbf{x} = x_1\mathbf{e}_1 + x_2\mathbf{e}_2 + \dots + x_n\mathbf{e}_n , $$ {#eq:rn-standard-basis}
@fig:rn-vectors-r3 içindeki resim bunu $\mathbb{R}^3$'ün bir noktası için gösteriyor: eksenler boyunca atılan üç adım noktaya götürür. $\mathbb{R}^2$ ve $\mathbb{R}^3$'te çoğu zaman $(x_1, x_2)$ ve $(x_1, x_2, x_3)$ yerine $(x, y)$ ve $(x, y, z)$ yazarız.

::: figure fig:rn-vectors-r3 {fig=n2-vectors-r3 width=0.75}
$\mathbb{R}^3$'ün $\mathbf{p} = (2, 3, 2)$ noktasına orijinden bir kutunun ayrıtları boyunca atılan $2\mathbf{e}_1$, $3\mathbf{e}_2$ ve $2\mathbf{e}_3$ adımlarıyla ulaşılır. $\mathbf{p}$'den $\mathbf{q} = (1, 1, 3)$ noktasına giden ok, $\mathbf{q} - \mathbf{p} = (-1, -2, 1)$ vektörüdür.
:::

## Çok değişkenli fonksiyonlar

Bu cildin konusu, girdisi $\mathbb{R}^n$'nin bir $D$ alt kümesinin noktası olan fonksiyonlardır. Çıktı bir sayıysa $f \colon D \to \mathbb{R}$ yazarız ve $f$'ye bir [skaler fonksiyon]{.idx} deriz. Çıktı $\mathbb{R}^m$'nin bir noktasıysa $\mathbf{f} \colon D \to \mathbb{R}^m$ yazarız ve $\mathbf{f}(\mathbf{x})$'in koordinatları $m$ tane skaler fonksiyon verir. Bunlar $\mathbf{f}$'nin [bileşen]{.idx}leridir:
$$ \mathbf{f}(\mathbf{x}) = \big(f_1(\mathbf{x}), \dots, f_m(\mathbf{x})\big) . $$

::: example ex:rn-functions (Çok değişkenli fonksiyonlar)
1. $f(x, y) = x^2 + y^2$, $\mathbb{R}^2$ üzerinde bir skaler fonksiyondur. $(x, y)$'nin orijine uzaklığının karesini verir.
2. $f(x, y, z) = xyz$, pozitif $x$, $y$ ve $z$ için ayrıtları $x$, $y$ ve $z$ olan bir kutunun hacmidir.
3. $\mathbf{f}(x, y) = (x + y, x - y, xy)$, $\mathbb{R}^2$'yi $\mathbb{R}^3$'e götürür. Bileşenleri $x + y$, $x - y$ ve $xy$'dir.
4. $\pi_i(\mathbf{x}) = x_i$ koordinat fonksiyonları $\mathbb{R}^n$'yi $\mathbb{R}$'ye götürür. Her biri doğrusaldır ve $\pi_i(\mathbf{x}) = \mathbf{e}_i \cdot \mathbf{x}$.
5. $m \times n$ boyutlu bir $A$ matrisiyle $\mathbf{x} \mapsto A\mathbf{x}$ dönüşümü $\mathbb{R}^n$'yi $\mathbb{R}^m$'ye götürür. Bileşenleri, $A$'nın satırlarının $\mathbf{x}$ ile iç çarpımlarıdır.
:::

İki değişkenli bir skaler fonksiyonun $\mathbb{R}^3$'te $\{(x, y, f(x, y))\}$ grafiği vardır. Bu grafik, tanım kümesinin üzerinde duran bir yüzeydir. Üç ya da daha çok değişkende grafik $\mathbb{R}^4$'te ya da daha yüksek boyutta bulunur ve onu artık çizemeyiz. O zaman, bir haritanın dağlar yerine eş yükselti eğrilerini çizmesi gibi, grafik yerine $\{\mathbf{x} : f(\mathbf{x}) = c\}$ [düzey kümesi]{.idx}ni çizeriz. Bölüm 2 ikisini de çizer.

Bir noktanın fonksiyonu, her biri yalnızca bir değişkene bağlı fonksiyonların bir listesiyle aynı şey değildir. $f(x, y) = xy$ fonksiyonu bir $g(x) + h(y)$ toplamı değildir ve $(x, y)$'deki değeri iki koordinata birlikte bağlıdır. Bu cildin büyük kısmı, değişkenler birlikte hareket ettiğinde nelerin değiştiğiyle ilgilidir: Bölüm 2'de bir noktadan geçen her doğru boyunca limit var olabilir, ama noktadaki limit var olmayabilir.

::: check chk:rn-points
1. $\mathbb{R}^4$'te $(1, 0, 2, -1)$ noktasından $(3, 1, 0, 1)$ noktasına giden vektörü ve bu iki noktanın orta noktasını bulun.
2. $(4, -1, 2)$ vektörünü $\mathbf{e}_1$, $\mathbf{e}_2$ ve $\mathbf{e}_3$'ün bir birleşimi olarak yazın.
3. $\mathbf{f}(x, y) = (x^2 - y^2, 2xy)$ fonksiyonunun bileşenlerini verin ve $\mathbf{f}(1, 2)$'yi hesaplayın.
:::
