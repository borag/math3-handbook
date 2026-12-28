---
title: Modül seçmek
source: content/T1-elementary-number-theory/12-olympiad-methods/05-oly-moduli.md
source_hash: "664da82a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Birçok olimpiyat denkleminin çözümü yoktur, çünkü iki taraf bir $m$ sayısının modülünde hiçbir zaman denk olmaz. Asıl iş $m$'yi bulmaktır. İyi bir modül, denklemdeki kuvvetlerin yalnızca birkaç değer almasını sağlar.

## Küçük tablolar

3, 4, 8 ve 16 modülünde kareler şunlardır:
$$
\{0, 1\}, \quad \{0, 1\}, \quad \{0, 1, 4\}, \quad \{0, 1, 4, 9\} ,
$$
16 modülünde dördüncü kuvvetler yalnızca 0 ve 1'dir. Bu yüzden iki karenin toplamı hiçbir zaman $3 \pmod 4$ olmaz, üç karenin toplamı hiçbir zaman $7 \pmod 8$ olmaz, en çok on dört dördüncü kuvvetin toplamı da hiçbir zaman $15 \pmod{16}$ olmaz. Küpler için en iyi küçük modüller 7 ve 9'dur.

::: proposition prop:oly-cubes-mod-9 (7 ve 9 modülünde küpler)
Her $x$ tam sayısı için $x^3$ küpü, 7 modülünde de 9 modülünde de $0$, $1$ ya da $-1$'e denktir.
:::

::: proof
$m = 7$ ya da $m = 9$ olsun. Her iki modülün de ilkel kökleri vardır ve ikisinde de $\varphi(m) = 6$'dır. $\gcd(x, m) = 1$ ise Euler teoremi gereğince $(x^3)^2 = x^6 \equiv 1 \pmod m$ olur. Bir devirli grupta karesi 1 olan elemanlar yalnızca $1$ ve $-1$'dir, bu yüzden $x^3 \equiv \pm 1$ olur. $7 \mid x$ ise $x^3 \equiv 0 \pmod 7$ olur. $3 \mid x$ ise $27 \mid x^3$ olur, dolayısıyla $x^3 \equiv 0 \pmod 9$ olur.
:::

::: lean prop:oly-cubes-mod-9
:::

@fig:oly-cubes-mod-9 içindeki resim iki $x \mapsto x^3$ dönüşümünü gösteriyor.

::: figure fig:oly-cubes-mod-9 {fig=t1-oly-cubes-mod-9 width=0.85}
7 modülünde (solda) ve 9 modülünde (sağda) $x \mapsto x^3$ dönüşümü. Her ok, üst satırdaki bir $x$ kalanından alt satırdaki $x^3$'e gider. Bütün oklar $0$, $1$ ya da $-1$'e ulaşır.
:::

İspattaki neden geneldir. $m$ modülünde tersinir elemanlar $\varphi(m)$ mertebesinde devirli bir grup oluşturuyorsa, tersinir elemanların $k$. kuvvetleri indeksi $\gcd(k, \varphi(m))$ olan bir alt grup oluşturur. Bu yüzden $k$'nin $\varphi(m)$ ile büyük bir ortak çarpanı olmasını isteriz. Grup devirli değilse belirleyici olan, @def:ord-carmichael tanımındaki $\lambda_C(m)$ üssüdür: bir tersinir elemanın $k$. kuvvetinin mertebesi $\lambda_C(m)/\gcd(k, \lambda_C(m))$ sayısını böler. Kareler için $\lambda_C(8) = 2$ olduğundan tek sayı olan her kare 8 modülünde $1$ olur. Dördüncü kuvvetler için $\lambda_C(16) = 4$ olduğundan tek sayı olan her dördüncü kuvvet 16 modülünde $1$ olur. Beşinci kuvvetler için 11 asalında $\varphi(11) = 10$'dur ve 11 modülünde beşinci kuvvetler yalnızca $0$ ve $\pm 1$'dir. Kısacası $k$. kuvvetler için $p \equiv 1 \pmod k$ olan bir asal ya da $\lambda_C(m)$'si $k$'nin küçük bir katı olan bir asal kuvveti deneyin.

::: example ex:oly-three-cubes (Üç küpün toplamı)
@prop:oly-cubes-mod-9 gereğince $x^3 + y^3 + z^3$ toplamı, 9 modülünde $\{0, 1, -1\}$ kümesinden üç sayının toplamıdır, yani $\{0, \pm 1, \pm 2, \pm 3\}$ içinde yer alır. Dolayısıyla $n \equiv \pm 4 \pmod 9$ olan hiçbir tam sayı üç küpün toplamı değildir. Hiçbir denklik başka bir $n$'yi dışlamaz ve öbür her $n$'nin üç küpün toplamı olduğu sanılmaktadır. 100'ün altındaki son iki durum bilgisayarla bulundu: Booker 2019'da şunu buldu:
$$
33 = 8866128975287528^3 + (-8778405442862239)^3 + (-2736111468807040)^3
$$
[@booker2019]. Booker ve Sutherland 2021'de 42'yi buldu [@booker2021].
:::

## Hiçbir modül işe yaramadığında

Bir denklik yalnızca bir denklemin çözümü olmadığını gösterebilir. Denklemin çözümü varsa hiçbir modül onu dışlamaz ve denklik, bir büyüklük argümanıyla ya da bir çarpanlara ayırmayla birleştirilmelidir. Şunu sağlayan bütün $x$, $y$ pozitif tam sayılarını bulun:
$$
3^x - 2^y = 1 .
$$
$(1, 1)$ ve $(2, 3)$ çözümleri, bir denkliğin ispatı bitiremeyeceğini gösterir. $y = 1$ ise $x = 1$ olur. $y \geq 2$ ise $3^x \equiv 1 \pmod 4$ olur, bu yüzden $x$ çifttir, $x = 2t$. O zaman
$$
(3^t - 1)(3^t + 1) = 2^y ,
$$
olur, yani iki çarpan da 2'nin kuvvetidir ve farkları 2'dir. Bunlar 2 ve 4 olmalıdır, dolayısıyla $t = 1$ ve $(x, y) = (2, 3)$ bulunur.

Burada 4 modülündeki denklik çarpanlara ayırmayı buldu, çarpanların büyüklüğü de ispatı bitirdi. Catalan 1844'te ardışık iki kuvvetin yalnızca 8 ve 9 olduğunu öne sürdü [@catalan1844]. Mihăilescu bunu 2002'de siklotomik cisimlerden bir argümanla ispatladı [@mihailescu2004].

::: check chk:oly-moduli
1. $x^3 + y^3 = 7z + 3$ denkleminin tam sayılarda çözümü olmadığını gösterin.
2. $x^2 + y^2 + z^2 = 8w + 7$ denkleminin tam sayılarda çözümü olmadığını gösterin.
3. $2^x - 3^y = 1$ denklemini sağlayan bütün $x \geq 1$ ve $y \geq 0$ tam sayılarını bulun.
:::
