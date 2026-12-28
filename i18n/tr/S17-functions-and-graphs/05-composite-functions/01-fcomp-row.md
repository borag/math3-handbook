---
title: "Arka arkaya iki makine"
source: content/S17-functions-and-graphs/05-composite-functions/01-fcomp-row.md
source_hash: "7b8ec6a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:fcomp-opening içindeki makinenin iki parçası var. İlk parça $f$ 3 ekler, ikinci parça $g$ ise karesini alır. $f$'nin çıktısı $g$'nin girdisidir. Bu kısımda bu makine dizisine bir ad ve bir tanım kümesi veriyoruz.

## Bileşke

::: definition def:fcomp-composition (Bileşke)
$f$ ve $g$ birer fonksiyon olsun. $g \circ f$ bileşkesi, kuralı şu olan fonksiyondur:
$$ (g \circ f)(x) = g\big(f(x)\big). $$
Tanım kümesi, $f$'nin tanım kümesinde olan ve $f(x)$ değeri $g$'nin tanım kümesinde bulunan bütün $x$ sayılarının kümesidir.
:::

$g \circ f$ ifadesini “$g$ bileşke $f$” diye okuruz. Anlamı “önce $f$, sonra $g$”dir. $g \circ f$ fonksiyonu bir **bileşke fonksiyon**dur ve onu $f$ ile $g$'den elde etmeye yarayan işleme **bileşke** işlemi denir. $f$ fonksiyonu iç fonksiyon, $g$ ise dış fonksiyondur. İç fonksiyon, sağda yazılmasına rağmen ilk işlemi yapar. Bu sıra $g(f(x))$ formülünden gelir: $x$ girdisi önce $f$'ye girer, $f(x)$ ise $g$'ye girer.

Tanımdaki tanım kümesi, iki makinenin de çalıştığı girdilerden oluşur; başka girdi içermez. $x$ sayısı $f$'ye girebilmeli, $f(x)$ çıktısı da $g$'ye girebilmelidir. $f$ ve $g$'nin tanım kümesi $\mathbb{R}$ ise $g \circ f$ bileşkesinin tanım kümesi de $\mathbb{R}$'dir.

::: example ex:fcomp-formulas (Formüllerden bileşke)
$f(x) = x + 3$ ve $g(x) = x^2$ olsun. O zaman
$$ (g \circ f)(x) = g(x + 3) = (x + 3)^2, \qquad (f \circ g)(x) = f(x^2) = x^2 + 3. $$
$x = 2$ için birincisi $25$, ikincisi $7$ verir. $g(x + 3)$ değerini hesaplamak için $g$'nin kuralındaki değişkenin yerine $x + 3$ ifadesinin tamamını koyarız. $x + 3$ çevresindeki parantezler gereklidir.
:::

$g(x) = x^2$ gibi bir kural, $x$ harfini bir yer tutucu olarak kullanır. Kural “girdinin karesini alın” der ve girdinin adı önemli değildir. Yani $g(u) = u^2$ ve $g(t) = t^2$ aynı fonksiyonu tanımlar. Bileşke aldığımızda $g$'nin yer tutucusu $f$'nin çıktısını alır.

## Tablolardan ve oklardan bileşke

Sonlu bir küme üzerindeki fonksiyon bir tabloyla ya da oklarla verilebilir. Bu tür fonksiyonların bileşkesini her seferinde bir girdi için alırız.

::: example ex:fcomp-arrows (Oklarla bileşke)
$f$ ve $g$, $\{1, 2, 3, 4\}$ kümesi üzerinde şu değerlere sahip fonksiyonlar olsun.

| $x$ | 1 | 2 | 3 | 4 |
|---|---|---|---|---|
| $f(x)$ | 2 | 3 | 3 | 1 |
| $g(x)$ | 4 | 1 | 2 | 4 |

$g \circ f$ için, @fig:fcomp-arrows içindeki gibi önce $f$'nin okunu, sonra $g$'nin okunu izleriz. Böylece $(g \circ f)(1) = g(2) = 1$, $(g \circ f)(2) = g(3) = 2$, $(g \circ f)(3) = g(3) = 2$ ve $(g \circ f)(4) = g(1) = 4$ olur. Ters sırada ise $(f \circ g)(1) = f(4) = 1$, $(f \circ g)(2) = f(1) = 2$, $(f \circ g)(3) = f(2) = 3$ ve $(f \circ g)(4) = f(4) = 1$ olur.
:::

::: figure fig:fcomp-arrows {fig=s17-fcomp-arrows width=0.8}
$\{1, 2, 3, 4\}$ kümesinde $f$'nin (solda) ve $g$'nin (sağda) okları. $(g \circ f)(x)$ değerini bulmak için önce $f$'nin bir okunu, sonra $g$'nin bir okunu izleyin.
:::

## Grafiklerden bileşke

$f$ ve $g$ grafiklerle verildiğinde $f(x)$ değerini $f$'nin grafiğinden okuruz. Sonra bu sayıyı $g$'nin grafiğinin $x$ ekseninde buluruz ve $g$'nin değerini orada okuruz.

::: example ex:fcomp-read (Grafiklerden bir bileşke okuyun)
@fig:fcomp-read içindeki $f$ ve $g$ grafikleri doğru parçalarından oluşur. $f$'nin grafiği $(0, 1)$, $(2, 3)$ ve $(4, 2)$ noktalarından geçer. $g$'nin grafiği $(0, 4)$, $(2, 0)$ ve $(4, 2)$ noktalarından geçer.

$(g \circ f)(0)$ için $f(0) = 1$ okuruz. $g$'nin $(0, 4)$ noktasından $(2, 0)$ noktasına giden doğru parçasında eğim $-2$'dir, bu yüzden $g(1) = 2$ olur. Yani $(g \circ f)(0) = 2$. Aynı biçimde $(g \circ f)(4) = g(2) = 0$ ve $(f \circ g)(2) = f(0) = 1$ bulunur.
:::

::: figure fig:fcomp-read {fig=s17-fcomp-read width=1}
(a) $f$'nin grafiği. (b) $g$'nin grafiği. $(g \circ f)(0)$ değeri şöyle okunur: (a) resmindeki renkli nokta $f(0) = 1$ değerini gösterir. (b) resmindeki kesikli çizgi, $x$ ekseninde 1'den $g$'nin grafiğine, oradan da $y$ ekseninde 2'ye gider: $g(1) = 2$.
:::

## Bölüm 2'nin hareketleri birer bileşkedir

Bölüm 2'nin hareketleri bir fonksiyonu basit makinelerle değiştirir. $s_c(x) = x + c$, $c$ ekleyen makine olsun. $m_a(x) = ax$ ise $a$ ile çarpan makine olsun.

::: proposition prop:fcomp-moves (Bileşke olarak hareketler)
$f$ bir fonksiyon, $a$, $c$, $h$ ve $k$ sayılar olsun. Sağ tarafların tanımlı olduğu her $x$ için:

1. $f(x) + k = (s_k \circ f)(x)$ ve $a f(x) = (m_a \circ f)(x)$;
2. $f(x - h) = (f \circ s_{-h})(x)$ ve $f(ax) = (f \circ m_a)(x)$.
:::

::: proof
@def:fcomp-composition gereğince $(s_k \circ f)(x) = s_k\big(f(x)\big) = f(x) + k$ ve $(m_a \circ f)(x) = m_a\big(f(x)\big) = a f(x)$ olur. Aynı biçimde $(f \circ s_{-h})(x) = f\big(s_{-h}(x)\big) = f(x - h)$ ve $(f \circ m_a)(x) = f(ax)$ olur.
:::

Demek ki çıktıların hareketi $f$'den sonra bir makine koyar, yani makine $f$'nin solunda durur. Girdilerin hareketi ise $f$'den önce bir makine koyar, yani makine $f$'nin sağında durur. Bu, Bölüm 2'nin bir kuralını açıklar. Çıktıların hareketi $f$'den sonra etki ettiği için $y$ üzerinde beklenen yönde etki eder. Girdilerin hareketi $x$ üzerinde ters yönde etki eder: $s_{-h}$ makinesi ilk gelir ve eski $f(p)$ değerini veren nokta artık $x = p + h$ noktasındadır.

::: pitfall pit:fcomp-product (Bileşke çarpma değildir)
$g \circ f$ bileşkesi, $g$ ile $f$'nin çarpımı değildir. $f(x) = x + 3$ ve $g(x) = x^2$ için bileşke $(g \circ f)(x) = (x + 3)^2$'dir, çarpım ise $g(x) f(x) = x^2(x + 3)$'tür. $x = 1$ için birincisi 16, ikincisi 4 verir.
:::

::: check chk:fcomp-row
1. $f(x) = 2x - 5$ ve $g(x) = x^2 + x$ olsun. $(g \circ f)(3)$, $(f \circ g)(3)$ değerlerini ve $g \circ f$ için bir formül bulun.
2. @ex:fcomp-arrows içindeki tabloyu kullanarak $x = 1, 2, 3, 4$ için $(f \circ f)(x)$ ve $(g \circ g)(x)$ değerlerini bulun.
3. @fig:fcomp-read kullanarak $(g \circ f)(2)$ ve $(f \circ g)(4)$ değerlerini bulun.
4. $f(3x) - 1$ ifadesini, $f$'nin $s_c$ ve $m_a$ makineleriyle bileşkesi olarak yazın.
:::
