---
title: "Terslerin kuralları"
source: content/S17-functions-and-graphs/06-inverse/05-finv-rules.md
source_hash: "0d0afe56"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Terslerin, sayıların çarpmaya göre terslerindeki gibi birkaç kuralı vardır. Bu kısımda bu kuralları @prop:finv-check önermesiyle ispatlayacağız ve kendi tersi olan fonksiyonlarla tanışacağız.

## Tersin tersi

::: theorem thm:finv-double (Tersin tersi)
$f$, tanım kümesi $A$ ve görüntü kümesi $B$ olan birebir bir fonksiyon olsun. O zaman $f^{-1}$, görüntü kümesi $A$ olan birebir bir fonksiyondur ve $(f^{-1})^{-1} = f$ olur.
:::

::: proof
@prop:finv-check önermesini, tanım kümesi $B$ ve görüntü kümesi $A$ olan $f^{-1}$ fonksiyonuna ve tanım kümesi $A$ olan $g = f$ adayına uygulayın. @prop:finv-cancel gereği, $B$ içindeki her $y$ için $f(f^{-1}(y)) = y$ ve $A$ içindeki her $x$ için $f^{-1}(f(x)) = x$ olur. Bunlar @prop:finv-check önermesinin iki koşuludur. Demek ki $f^{-1}$ birebirdir ve tersi $f$'dir.
:::

Makine diliyle söylersek: geriye doğru çalışan makineyi bir de geriye doğru çalıştırırsak ilk makineyi elde ederiz. Grafik diliyle söylersek: aynı doğruya göre iki yansıma, ilk grafiği geri verir.

## Bileşkenin tersi

Önce çorapları, sonra ayakkabıları giyin. Bunu geri almak için önce ayakkabıları, sonra çorapları çıkarın. Son adım ilk önce geri alınır. Arka arkaya dizilen makineler için de aynısı geçerlidir.

::: theorem thm:finv-composite (Bileşkenin tersi)
$f$, tanım kümesi $A$ ve görüntü kümesi $B$ olan birebir bir fonksiyon, $g$ de tanım kümesi $B$ ve görüntü kümesi $C$ olan birebir bir fonksiyon olsun. O zaman $g \circ f$, tanım kümesi $A$ ve görüntü kümesi $C$ olan birebir bir fonksiyondur ve
$$ (g \circ f)^{-1} = f^{-1} \circ g^{-1}. $$
:::

::: proof
Her $f(x)$ değeri $g$'nin tanım kümesi olan $B$ içinde olduğundan, $g \circ f$ fonksiyonunun tanım kümesi $A$'dır. $C$ içindeki her $z$, $B$ içindeki bir $y$ için $g(y)$'dir ve bu $y$, $A$ içindeki bir $x$ için $f(x)$'tir. Demek ki $g \circ f$ fonksiyonunun görüntü kümesi $C$'dir. $h = f^{-1} \circ g^{-1}$ fonksiyonunun tanım kümesi $C$'dir. @thm:fcomp-assoc ve @prop:finv-cancel gereği, $A$ içindeki her $x$ için
$$ h\big((g \circ f)(x)\big) = f^{-1}\Big(g^{-1}\big(g(f(x))\big)\Big) = f^{-1}\big(f(x)\big) = x, $$
ve $C$ içindeki her $z$ için
$$ (g \circ f)\big(h(z)\big) = g\Big(f\big(f^{-1}(g^{-1}(z))\big)\Big) = g\big(g^{-1}(z)\big) = z. $$
@prop:finv-check gereği $g \circ f$ birebirdir ve tersi $h$'dir.
:::

@fig:finv-socks içinde iki makine dizisi görülüyor. İleri dizi önce $f$'yi, sonra $g$'yi çalıştırır. Geri dizi önce $g^{-1}$'i, sonra $f^{-1}$'i çalıştırır.

::: figure fig:finv-socks {fig=s17-finv-socks width=1}
Üstte, önce $f$ sonra $g$ olan dizi $x$'i $z = g(f(x))$'e götürür. Altta, önce $g^{-1}$ sonra $f^{-1}$ olan geri dizi $z$'yi $x$'e geri götürür. İleri dizide en son çalışan makine, geri dizide ilk çalışır.
:::

::: example ex:finv-linear-rows (Bir dizi olarak doğrusal fonksiyon)
$f(x) = 3x - 5$ fonksiyonu “3 ile çarpın, sonra 5 çıkarın” işlemlerinden oluşur. @thm:finv-composite gereği tersi “5 ekleyin, sonra 3'e bölün” işlemlerinden oluşur. Yani $f^{-1}(x) = \frac{x + 5}{3}$. Genel olarak, $a \ne 0$ için $ax + b$, Bölüm 5'teki gösterimle önce $m_a$ sonra $s_b$ dizisidir ve tersi önce $s_{-b}$ sonra $m_{1/a}$ dizisidir:
$$ (s_b \circ m_a)^{-1} = m_{1/a} \circ s_{-b}, \qquad \text{yani} \qquad (ax + b) \text{ ile verilen fonksiyonun tersi } \frac{x - b}{a}. $$
:::

::: example ex:finv-moved (Ötelenmiş bir fonksiyonun tersi)
$f$ birebir olsun ve $g(x) = f(x - h) + k$ olsun. $g^{-1}$ fonksiyonunu bulun.

@prop:fcomp-moves gereği $g = s_k \circ f \circ s_{-h}$. $s_c$'nin tersi $s_{-c}$'dir. @thm:finv-composite iki kez uygulanırsa $g^{-1} = s_h \circ f^{-1} \circ s_{-k}$ olur, yani
$$ g^{-1}(x) = f^{-1}(x - k) + h. $$
$g$'nin grafiği, $f$'nin grafiğinin $h$ sağa ve $k$ yukarı ötelenmiş hâlidir. $g^{-1}$'in grafiği, $f^{-1}$'in grafiğinin $k$ sağa ve $h$ yukarı ötelenmiş hâlidir. $y = x$ doğrusuna göre yansıma, ötelemelerin iki yönünü değiştirir.
:::

## Kendi tersi olan fonksiyonlar

Bazı makineler kendi yaptıklarını geri çevirir. “İşareti değiştir” makinesi 5'i $-5$'e, $-5$'i de 5'e götürür.

::: proposition prop:finv-self (Kendi tersi olan fonksiyonlar)
$f$, tanım kümesi $A$ olan bir fonksiyon olsun ve $A$ içindeki her $x$ için $f(x)$ de $A$ içinde olsun, ayrıca $A$ içindeki her $x$ için $f(f(x)) = x$ olsun. O zaman $f$ birebirdir, görüntü kümesi $A$'dır ve $f^{-1} = f$ olur. Grafiği, $y = x$ doğrusuna göre kendi yansımasıdır.
:::

::: proof
$A$ içindeki her $x$, $f(f(x))$'e eşittir, yani $f$'nin bir değeridir. Bütün değerler $A$ içinde olduğundan $f$'nin görüntü kümesi $A$'dır. Şimdi @prop:finv-check önermesini $B = A$ ve $g = f$ ile uygulayın: iki koşul da $f(f(x)) = x$ der. Demek ki $f$ birebirdir ve $f^{-1} = f$'dir. Son cümle @thm:finv-mirror sonucundan çıkar.
:::

$x \mapsto -x$, $x \mapsto c - x$ ve $x \ne 0$ için $x \mapsto \frac1x$ fonksiyonları kendi tersleridir. Bölüm 5'te gördüğünüz, $x \ne 1$ için tanımlı $f(x) = \frac{x + 1}{x - 1}$ fonksiyonu da öyledir. @fig:finv-self bu tür iki grafiği gösteriyor. Her biri $y = x$ doğrusuna göre simetriktir.

::: figure fig:finv-self {fig=s17-finv-self width=1}
(a) $y = \frac1x$ grafiği ve (b) $y = \frac{x + 1}{x - 1}$ grafiği. İki grafik de $y = x$ doğrusuna (noktalı çizgi) göre kendisinin simetriğidir, bu yüzden bu iki fonksiyonun her biri kendi tersidir.
:::

::: example ex:finv-self-check (Kendi tersi olan bir fonksiyon)
$x \ne 2$ için $f(x) = \frac{2x + 5}{x - 2}$ fonksiyonunun kendi tersi olduğunu gösterin.

Önce $f(x) \ne 2$ olduğunu görelim: $\frac{2x + 5}{x - 2} = 2$ denklemi $2x + 5 = 2x - 4$ verir ve bu yanlıştır. Demek ki $f(x)$ tanım kümesi içindedir. Sonra
$$ f(f(x)) = \frac{2 \cdot \frac{2x + 5}{x - 2} + 5}{\frac{2x + 5}{x - 2} - 2} = \frac{2(2x + 5) + 5(x - 2)}{(2x + 5) - 2(x - 2)} = \frac{9x}{9} = x. $$
Ortadaki adımda payı ve paydayı $x - 2$ ile çarptık. @prop:finv-self gereği $f^{-1} = f$.
:::

::: pitfall pit:finv-composite-order (Terslerin sırası)
$g \circ f$ fonksiyonunun tersi $f^{-1} \circ g^{-1}$'dir, $g^{-1} \circ f^{-1}$ değil. $f(x) = x + 1$ ve $g(x) = 2x$ için $(g \circ f)(x) = 2x + 2$ olur ve tersi $\frac x2 - 1$'dir. Doğru dizi $f^{-1} \circ g^{-1}$ da $\frac x2 - 1$ verir. Yanlış dizi $g^{-1} \circ f^{-1}$ ise $\frac{x - 1}{2}$ verir ve bu her $x$ için farklıdır.
:::

::: check chk:finv-rules
1. $f(x) = \frac{x}{4} + 7$ fonksiyonunu iki makineden oluşan bir dizi olarak yazın ve tersi ters çevrilmiş diziden bulun.
2. $f(x) = x^3$ ve $g(x) = 2x - 1$ olsun. $(g \circ f)^{-1}$ ve $(f \circ g)^{-1}$ fonksiyonlarını bulun.
3. $f(x) = 6 - x$ fonksiyonunun kendi tersi olduğunu gösterin. Grafiği $y = x$ doğrusuyla nerede kesişir?
:::
