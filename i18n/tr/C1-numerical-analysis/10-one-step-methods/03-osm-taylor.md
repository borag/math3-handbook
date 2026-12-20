---
title: Taylor yöntemleri
source: content/C1-numerical-analysis/10-one-step-methods/03-osm-taylor.md
source_hash: "2b75a1bb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Euler yöntemi, çözümün 1. dereceden [[taylor-polynomial|Taylor polinomudur]]: $y(t + h) \approx y(t) + h y'(t)$, burada $y'(t) = f(t, y(t))$. $y$'nin yüksek mertebeden türevlerini $f$'den hesaplayabilirsek, daha yüksek dereceden bir Taylor polinomu daha yüksek mertebeden bir yöntem verir.

## Bir çözüm boyunca türevler

$y$, $y' = f(t, y)$ denkleminin çözümü olsun ve $f$'nin sürekli kısmi türevleri olsun. Zincir kuralına göre
$$ y'' = \frac{\partial f}{\partial t} + \frac{\partial f}{\partial y} \, f , $$
burada $\partial f / \partial y$ Jacobi matrisidir ve bütün fonksiyonlar $(t, y(t))$ noktasında alınır. Genel olarak, $[t_0, T] \times \mathbb{R}^{n}$ üzerinde $f^{[k]}$ fonksiyonlarını şöyle tanımlayalım:
$$ f^{[0]} = f , \qquad f^{[k + 1]} = \frac{\partial f^{[k]}}{\partial t} + \frac{\partial f^{[k]}}{\partial y} \, f . $$ {#eq:osm-total-derivative}
O zaman tümevarım ve zincir kuralıyla $y^{(k + 1)}(t) = f^{[k]}(t, y(t))$ olur: $y^{(k + 1)} = f^{[k]}(t, y)$ ise $y^{(k + 2)} = \partial_t f^{[k]} + (\partial_y f^{[k]}) \, y'$ ve $y' = f$ olur.

::: definition def:osm-taylor (Taylor yöntemi)
$p$. mertebeden **Taylor yöntemi** (Taylor method), artım fonksiyonu ve adımı şöyle olan tek adımlı yöntemdir:
$$ \Phi(t, y; h) = \sum_{k = 1}^{p} \frac{h^{k - 1}}{k!} f^{[k - 1]}(t, y) , \qquad y_{n + 1} = y_n + h f(t_n, y_n) + \frac{h^{2}}{2} f^{[1]}(t_n, y_n) + \dots + \frac{h^{p}}{p!} f^{[p - 1]}(t_n, y_n) . $$ {#eq:osm-taylor}
:::

$p = 1$ için bu, Euler yöntemidir.

::: proposition prop:osm-taylor-order (Taylor yöntemlerinin mertebesi)
$f$'nin $[t_0, T] \times \mathbb{R}^{n}$ üzerinde $p$'ye kadar (dâhil) bütün mertebelerden sürekli kısmi türevleri varsa $p$. mertebeden Taylor yönteminin mertebesi $p$'dir.
:::

::: proof
$y$ çözümünün $p + 1$ tane sürekli türevi vardır ve $y^{(k)} = f^{[k - 1]}(t, y)$ olur. Lagrange kalanlı Taylor teoremine (@thm:taylor-lagrange) göre her $i$ bileşeni için
$$ y_i(t_n + h) = \sum_{k = 0}^{p} \frac{h^{k}}{k!} y_i^{(k)}(t_n) + \frac{h^{p + 1}}{(p + 1)!} y_i^{(p + 1)}(\xi_i) . $$
$k = p$'ye kadar olan toplam $y_i(t_n) + h \Phi_i(t_n, y(t_n); h)$ ifadesidir. Böylece maksimum normda $\lvert \tau_{n + 1} \rvert \le h^{p + 1} \max \lvert y^{(p + 1)} \rvert / (p + 1)!$ olur ve kompakt $[t_0, T]$ aralığı üzerindeki maksimum sonludur.
:::

Örnek: $y' = y^{2}$ için $f^{[1]} = 2 y \cdot y^{2} = 2 y^{3}$ olur ve tümevarımla $f^{[k]} = (k + 1)! \, y^{k + 2}$ bulunur. $p$. mertebeden Taylor yöntemi şudur:
$$ y_{n + 1} = y_n + h y_n^{2} + h^{2} y_n^{3} + \dots + h^{p} y_n^{p + 1} . $$
$y_0 = 1$ ve $h = 0.1$ ile başlarsak 2. mertebeden yöntem $y_1 = 1.11$, 4. mertebeden yöntem $y_1 = 1.1111$ verir. $1/(1 - t)$ çözümünde $y(0.1) = 1.1111\ldots$ olduğundan yerel hatalar $1.1 \cdot 10^{-3}$ ve $1.1 \cdot 10^{-5}$'tir; bunlar $h^{3}$ ve $h^{5}$'e yakındır.

## Taylor yöntemleri neden nadiren kullanılır

Skaler denklemde bile sonraki türev şimdiden uzundur:
$$ f^{[2]} = f_{tt} + 2 f_{ty} f + f_{yy} f^{2} + f_y (f_t + f_y f) . $$
Terim sayısı $k$ ile hızla artar ve bir sistemde her terim, $f$'nin Jacobi matrislerinden ve daha yüksek türev tensörlerinden oluşan bir vektördür. Bu yüzden yüksek mertebeli bir Taylor yöntemi programı bu türevler için kod gerektirir. Böyle bir program, yalnızca $f(t, y)$ değerini döndüren bir kara kutuyla çalışamaz; oysa çoğu programın sunduğu budur.

Formüllerden kaçınmanın bir yolu vardır. [Otomatik türev alma]{.idx}, $y(t_n + s) = \sum_{k} a_k s^{k}$ Taylor katsayılarını toplamlar, çarpımlar ve standart fonksiyonlar için kurallar kullanarak doğrudan $f$'nin programından hesaplar [@griewank2008]. $y' = y^{2}$ için çarpım kuralı şunu verir:
$$ (k + 1) \, a_{k + 1} = \sum_{j = 0}^{k} a_j a_{k - j} , \qquad a_0 = y_n , $$
böylece $p$. dereceye kadar katsayılar $O(p^{2})$ işlem tutar ve $f^{[k]}$ için hiçbir formül gerekmez. Bu yolla hesaplanan 20 ya da 30. mertebeden Taylor yöntemleri, yüksek doğruluğun gerektiği yerlerde kullanılır: örneğin gök mekaniğinde uzun yörüngeler için ve çözümler için sınırları ispatlayan aralık yöntemlerinde. Çoğu problemde ise sonraki kısımdaki Runge-Kutta yöntemleri yüksek mertebeye yalnızca $f$ değerleriyle ulaşır.

::: check chk:osm-taylor
1. $y' = -y + t$ için 2. mertebeden Taylor yöntemini yazın.
2. $y' = y$ için $p$ mertebeli Taylor yönteminin $y_{n + 1} = (1 + h + \dots + h^{p}/p!) \, y_n$ verdiğini gösterin.
3. $y' = y^{2}$ için indirgeme bağıntısından $a_3$'ü hesaplayın ve $f^{[2]} / 3!$ ile karşılaştırın.
:::
