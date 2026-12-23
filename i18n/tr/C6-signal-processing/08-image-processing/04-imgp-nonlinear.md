---
title: "Doğrusal olmayan filtreler"
source: content/C6-signal-processing/08-image-processing/04-imgp-nonlinear.md
source_hash: "b21a893f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maskeli bir filtre doğrusaldır. Bu kısım, doğrusal olmayan iki yararlı işlemi inceler.

## Gri değerleri yaymak

Karanlık bir fotoğrafın değerlerinin çoğu $0$ yakınındaki küçük bir aralıktadır. $T(f[i,j])$ değerleri $0$'dan $1$'e kadar olan aralığı eşit biçimde dolduracak artan bir $T$ fonksiyonu arıyoruz. **Histogram eşitleme** (histogram equalization), $T(v)$ olarak, değeri en çok $v$ olan piksellerin payını alır.

::: proposition prop:imgp-equalization (Eşit paylar) {lean="none: Mathlib has no theorem that F(X) is uniform for a continuous distribution function F, and the discrete part needs counting of pixels by values that has no short statement there"}
1. Bir $X$ rastgele değişkeninin sürekli bir $F$ dağılım fonksiyonu varsa $F(X)$, $[0, 1]$ üzerinde düzgün dağılmıştır.
2. Bir görüntünün $n$ pikseli olsun ve $T(v)$, değeri en çok $v$ olan piksellerin sayısının $\frac1n$ katı olsun. $0 \le t \le 1$ için, $T(f[i,j]) \le t$ olan piksellerin payı en çok $t$'dir. $t$, $T(f[i,j])$ değerlerinden biriyse pay $t$'ye eşittir.
:::

1\. madde, $T$'nin rolünde [[distribution-function|dağılım fonksiyonu]] ile, @exr:rv-probability-integral alıştırmasıdır. 2\. madde sayılarla aynı akıl yürütmedir (@exr:imgp-equalization). Bir ızgarada sonuç yalnızca yaklaşık olarak düzgündür, çünkü değerleri eşit olan pikseller eşit kalır. Şu $16$ değer için
$$ 1, 1, 2, 2, 2, 2, 2, 3, 3, 3, 3, 3, 3, 3, 3, 8 $$
$T$ fonksiyonu $\frac{2}{16}, \frac{7}{16}, \frac{15}{16}, 1$ dört değerini alır. $3$ ile $8$ arasındaki boşluk $\frac1{16}$'ya iner, çünkü yalnız bir pikselin değeri $3$'ten büyüktür.

## Ortadaki değer

Yanlış bir piksel, onu içeren her ortalamayı bozar. [[median|Ortanca]] daha iyisini yapar. Penceresi $2r + 1$ piksel olan **ortanca filtresi** (median filter), her değerin yerine sıralanmış penceredeki ortadaki değeri koyar.

::: proposition prop:imgp-median (Bir ortanca neyi korur?) {lean="none: Mathlib has no median of a finite list of reals as a function, so the median filter and its rules have no statement there"}
Penceresi $2r + 1$ piksel olan ortanca filtresini ele alalım.

1. $\varphi \colon \mathbb{R} \to \mathbb{R}$ azalmayan ise $\varphi(f)$'ye uygulanan ortanca filtresi, $f$'ye uygulanan ortanca filtresinin sonucuna $\varphi$ uygulanınca elde edileni verir.
2. Bir boyutta, en yakın $2r + 1$ yerden oluşan pencereyle, monoton bir dizi değişmez.
3. Bir penceredeki değerlerin en çok $r$ tanesi değiştirilirse pencerenin ortancası, içindeki öbür değerlerin en küçüğü ile en büyüğü arasında kalır.
:::

İspat @exr:imgp-median alıştırmasıdır. 2\. madde, en yakın değerin yinelendiği uçları da kapsar. Filtrenin bir kenarı neden koruduğunu açıklar: bir basamak monoton bir dizidir. $2r + 1$ yerin ortalaması ise basamağın iki yanı arasına $2r$ yeni değer koyar.

::: example ex:imgp-median (Bir kenarın yanında yanlış bir değer)
$(2, 2, 9, 2, 7, 7, 7)$ satırını, yani yanlış bir $9$ değeriyle $2$'den $7$'ye bir basamağı alın. İçteki beş yer için üçlü pencereler $(2, 2, 9)$, $(2, 9, 2)$, $(9, 2, 7)$, $(2, 7, 7)$ ve $(7, 7, 7)$'dir. Ortancalar $2, 2, 7, 7, 7$, ortalamalar $4.33, 4.33, 6, 5.33, 7$'dir.

Ortancalarda $9$ yoktur ve basamak keskindir. Ama basamak bir yer fazla soldadır, çünkü $(9, 2, 7)$ penceresinde iki büyük değer vardır. Ortalamalarda yanlış değer üç yere yayılmıştır.
:::

@fig:imgp-median bu satırı, sonra da yaklaşık her on değerden birinin yanlış olduğu, $32 \times 32$ piksellik bir resmi gösterir.

::: figure fig:imgp-median {fig=c6-imgp-median width=0.95}
Solda: çubuklar olarak @ex:imgp-median örneğindeki satır, ortancaları (düz çizgi) ve ortalamaları (kesikli çizgi). Sonra bazı değerlerinin yerine rastgele $0$ ya da $1$ konmuş bir kenar, $3 \times 3$ pikselin ortancası ve $3 \times 3$ pikselin ortalaması.
:::

Bu resimde $1024$ pikselin $104$'ü $0.05$'ten çok yanlıştır. Ortancadan sonra yalnız bir piksel, ortalamadan sonra $408$ piksel böyledir.

Ortancanın iki zayıf yanı vardır. Köşeleri yuvarlar: parlak bir çeyrek düzlemin köşe pikselinde, penceredeki $9$ pikselin yalnızca $4$'ü parlaktır, dolayısıyla piksel karanlık olur. Normal gürültüye karşı da ortalamadan daha zayıftır. Varyansı $\sigma^2$ olan dokuz bağımsız normal değer için ortalamanın varyansı $\frac{\sigma^2}{9} = 0.111 \, \sigma^2$, ortancanınki $0.166 \, \sigma^2$'dir.

::: check chk:imgp-nonlinear
1. Bir görüntü iki kez eşitlenir. İkinci kez neyi değiştirir?
2. $3 \times 3$ piksellik bir pencerede dört yanlış değer vardır. Ortanca yanlış bir değer olabilir mi? Doğru değerlerin aralığının dışında kalabilir mi?
3. Hiçbir değer yanlış olmadığı hâlde üçlü ortancanın bir değeri değiştirdiği bir satır verin.
:::
