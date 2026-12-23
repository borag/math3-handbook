---
title: "Uzaklıkları hesaplama"
source: content/G8-riemannian-geometry/01-riemannian-metrics/09-rmet-computing.md
source_hash: "6fed3155"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Model uzaylar için uzaklığın bir formülü vardır. Düzlemin bir açık kümesi üzerindeki genel bir metrik için uzaklığı hesaplamalıyız. Bir program metriği, bir noktada $g_{11}$, $g_{12}$, $g_{22}$'yi döndüren bir fonksiyon olarak alır.

$p$'den $q$'ya giden bir doğru parçasının uzunluğu $\int_0^1 |q - p|_{p + t(q - p)} \, dt$'dir; burada $|v|_x$, $v$'nin $x$'teki metrikte uzunluğudur. Orta nokta kuralı bunu hesaplar ve bir çokgen çizgi, doğru parçalarının bir toplamıdır. Yarı düzlemde $(-1, 1)$'den $(1, 1)$'e giden doğru parçasının uzunluğu $2$, $(0, \sqrt2)$'den geçen çokgen çizginin uzunluğu ise $1.8113$'tür. Uzaklık $1.76275$'tir (@ex:rmet-half-plane-distance).

## Bir ızgarada en kısa yollar

Sonlu çoklukta nokta seçer ve bazı çiftleri kenarlarla birleştiririz; bir kenarın ağırlığı, doğru parçasının uzunluğudur. Dijkstra algoritması iki nokta arasında, çizgedeki bütün yollar arasından, ağırlığı en küçük olan bir yol bulur.

::: algorithm alg:rmet-length-grid (Bir ızgara çizgesiyle uzaklık)
1. girdi: bir dikdörtgen üzerinde bir $g$ metriği, dikdörtgen üzerinde ızgara aralığı $h$ olan bir ızgara, bir $m$ sayısı, iki $p, q$ ızgara noktası
2. farkları, aralarında asal $|a|, |b| \le m$ tam sayılarıyla $h(a, b)$ olan iki ızgara noktasını birleştirin
3. her kenara, orta nokta kuralıyla, doğru parçasının uzunluğunu verin
4. $D(p) = 0$ ve öbür ızgara noktaları için $D(x) = \infty$ koyun
5. daha önce alınmamış noktalar arasından $D(x)$'i en küçük olan $x$ noktasını alın
6. $x = q$ ise $D(q)$'yu döndürün
7. $x$'in her $y$ komşusu için $D(y)$'nin yerine $D(y)$ ile $D(x) + \text{ağırlık}(x, y)$'nin küçüğünü koyun ve 5. adıma gidin
:::

$(2, 4)$ gibi ortak çarpanı olan bir adım gerekmez, çünkü iki $(1, 2)$ adımından oluşur. $m = 5$ için $80$ adım vardır. `examples/G8/metrics` içindeki `Distance` metodu noktaları, $D$'ye göre sıralı bir kuyrukta tutar.

@fig:rmet-grid içindeki resim $m = 1$ ile $m = 5$'i kaba bir ızgara üzerinde karşılaştırır. Bir kenarında $N$ adım olan $[-1.25, 1.25] \times [0.5, 3]$ karesi üzerinde şunları elde ederiz:

| $N$ | $m = 5$ için çıktı | fazlalık | yüzde olarak fazlalık |
| --- | --- | --- | --- |
| $50$ | $1.763802$ | $0.001055$ | $0.060$ |
| $100$ | $1.763767$ | $0.001019$ | $0.058$ |
| $200$ | $1.763746$ | $0.000999$ | $0.057$ |

Orta nokta kuralının ağırlıkları burada biraz fazla küçüktür. Fazlalık $0$'a yakınsamaz. $N = 200$ ve $m = 1, 2, 3, 5$ için yüzde $2.61$, $0.69$, $0.23$ ve $0.06$'dır. Demek ki belirleyici olan ızgara aralığı değil, yönlerin sayısıdır.

::: figure fig:rmet-grid {fig=g8-rmet-grid width=1.0}
Yarı düzlemde, $\frac18$ ızgara aralığı için, $(-1, 1)$'den $(1, 1)$'e giden en kısa ızgara yolları ve jeodeziğin yayı. (a) $m = 1$'in $8$ adımıyla uzunluk $1.8090$'dır. (b) $m = 5$'in $80$ adımıyla uzunluk $1.7672$'dir. Uzaklık $1.7627$'dir.
:::

::: pitfall
Daha ince bir ızgara, limitte uzaklığı vermez. Düz düzlemde $m = 5$ ile, $(0, 0)$'dan $(10, 1)$'e giden en iyi yolun uzunluğu her ızgarada $5 + \sqrt{26} = 10.0990$'dır, uzaklık ise $\sqrt{101} = 10.0499$'dur. Yakınsaması için $mh \to 0$ ile birlikte $m \to \infty$ ve $h \to 0$ alın.
:::

Komşu iki adım arasındaki açı $\alpha$ olsun. Bunların arasındaki bir vektör, ikisinin negatif olmayan katlarının bir toplamıdır; bu katların toplam uzunluğu, vektörünkinin en çok $\frac{1}{\cos(\alpha/2)}$ katıdır. En büyük aralık $m = 1$ için $45$ derece, $m = 5$ için $11.31$ derecedir; çarpanlar $1.0824$ ve $1.0049$'dur. $mh$ ile birlikte $0$'a yakınsayan bir hata dışında, bu sınır düz metriğe konform olan her metrik için geçerlidir.

::: check chk:rmet-computing
1. $m = 2$ için kaç $(a, b)$ adımı vardır?
2. @alg:rmet-length-grid algoritmasının kesin ağırlıklarla çıktısı neden hiçbir zaman uzaklıktan küçük değildir?
:::
