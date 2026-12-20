---
title: Neden formlar
source: content/N2-multivariable-calculus/16-differential-forms/01-df-why.md
source_hash: "13439e2c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu cildin dört teoremi aynı biçimdedir. Boyut 1'den boyut 3'e kadar bunlar şunlardır:
$$ \begin{aligned} \int_{\boldsymbol{\gamma}} \nabla f \cdot d\mathbf{r} &= f(\boldsymbol{\gamma}(b)) - f(\boldsymbol{\gamma}(a)) , \\ \iint_D \Big( \frac{\partial Q}{\partial x} - \frac{\partial P}{\partial y} \Big) \, dA &= \oint_{\partial D} P \, dx + Q \, dy , \\ \iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S} &= \oint_{\partial S} \mathbf{F} \cdot d\mathbf{r} , \\ \iiint_E \operatorname{div} \mathbf{F} \, dV &= \iint_{\partial E} \mathbf{F} \cdot d\mathbf{S} . \end{aligned} $$ {#eq:df-four-theorems}
Bunlar gradyan teoremi (@thm:gradient-theorem), Green teoremi (@thm:green-general), Stokes teoremi (@thm:stokes-surface) ve Gauss teoremidir (@thm:gauss-general). Analizin temel teoremi $\int_a^b G' = G(b) - G(a)$, gerçek doğru üzerinde gradyan teoremidir.

## Tek bir örüntü

Her satırda sol taraf, bir türevin $k$ boyutlu bir $M$ kümesi üzerindeki integralini alır: bu küme bir eğri, bir düzlem bölgesi, bir yüzey ya da bir cisimdir. Sağ taraf, türevden önceki nesnenin $k - 1$ boyutlu bir küme olan $\partial M$ sınırı üzerindeki integralini alır. Bir eğrinin sınırı iki uç noktasından oluşan çifttir ve iki nokta üzerindeki bir integral, iki değerin farkıdır. Bitiş noktası $+$ işaretiyle, başlangıç noktası $-$ işaretiyle sayılır.

| $k$ | $M$ kümesi | $\partial M$ sınırı | nesne | türevi |
| --- | --- | --- | --- | --- |
| 1 | bir eğri | iki nokta | bir $f$ fonksiyonu | $\nabla f$ |
| 2 | bir düzlem bölgesi | kapalı eğriler | bir $(P, Q)$ alanı | $Q_x - P_y$ |
| 2 | uzayda bir yüzey | kapalı eğriler | bir $\mathbf{F}$ alanı | $\operatorname{curl} \mathbf{F}$ |
| 3 | bir cisim | kapalı yüzeyler | bir $\mathbf{F}$ alanı | $\operatorname{div} \mathbf{F}$ |

Tablo bir sorunu gizler. Aynı $\mathbf{F}$ alanının türevi üçüncü satırda $\operatorname{curl} \mathbf{F}$, dördüncü satırda $\operatorname{div} \mathbf{F}$ olur. Fark integralden gelir: üçüncü satırda $\mathbf{F}$'nin integralini eğriler boyunca, dördüncü satırda yüzeyler üzerinden alırız. Demek ki türevi alınacak doğru nesne alan değildir. İntegral işaretinin altındaki ifadedir: bir durumda $\mathbf{F} \cdot d\mathbf{r}$, ötekinde $\mathbf{F} \cdot d\mathbf{S}$.

Bu ifadeler, bu bölümün diferansiyel formlarıdır. Bölüm 12 eğrisel integralleri $\int P \, dx + Q \, dy + R \, dz$ biçiminde yazmıştı ve $P \, dx + Q \, dy + R \, dz$ ifadesi 1 dereceli bir formdur. $\mathbf{F} = (P, Q, R)$ alanının akısı, $P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy$ biçiminde yazılan 2 dereceli bir formun integrali olacaktır. Üç katlı bir integral ise $f \, dx \wedge dy \wedge dz$ biçimindeki 3 dereceli bir formun integralidir. Tek bir $d$ operatörü, yani dış türev, gradyanın, rotasyonelin ve diverjansın yerini alır. O zaman dört teorem tek bir teorem olur:
$$ \int_M d\omega = \int_{\partial M} \omega . $$ {#eq:df-stokes-general}
Bu bölümde, $M$ bir $[0, 1]^k$ küpünün pürüzsüz bir dönüşüm altındaki görüntüsü olduğunda @eq:df-stokes-general bağıntısını ispatlıyoruz (@thm:stokes-cube).

## İşaretler ve boyutlar

Formların iki üstünlüğü daha vardır. Birincisi işarettir. Bir çift katlı integralde, Fubini teoremine göre $dx \, dy$ ve $dy \, dx$ aynı sayıyı verir ve değişken değiştirme formülü @eq:cov-formula içinde $|\det J_{\boldsymbol{\Phi}}|$ mutlak değeri bulunur. Oysa Green teoremindeki eğrisel integral eğrinin yönüne, akı ise yüzeyin hangi yüzüne bağlıdır. Formlar yönü izler: formların çarpımı $dy \wedge dx = -dx \wedge dy$ eşitliğini sağlar ve formlar için değişken değiştirmede mutlak değersiz $\det J_{\boldsymbol{\Phi}}$ bulunur (@sec:df-pullback).

İkinci üstünlük boyuttur. Bir alanın rotasyoneli yalnızca $\mathbb{R}^3$ içinde bir vektör alanıdır. $\mathbb{R}^4$ içinde rotasyonelin benzerinin altı bileşeni vardır, her koordinat ekseni çifti için bir tane; altı ise dört değildir. $\mathbb{R}^n$ üzerinde $k$ dereceli formların $\binom{n}{k}$ bileşeni vardır ve $d$ her boyutta işler. $\mathbb{R}^3$ içinde bu sayılar 1, 3, 3 ve 1'dir. Bu yüzden yukarıdaki tabloda fonksiyonlar ve vektör alanları ikişer kez görünür.

::: check chk:df-why
1. $[a, b]$ üzerinde $G$ için analizin temel teoremini @eq:df-stokes-general biçiminde yazın. $M$, işaretleriyle birlikte $\partial M$, $\omega$ ve $d\omega$ nelerdir?
2. $\mathbb{R}^5$ üzerinde 2 dereceli bir formun kaç bileşeni vardır? Hangi $n$ için $\mathbb{R}^n$ üzerinde 2 dereceli bir formun bileşen sayısı $n$'ye eşittir?
:::
