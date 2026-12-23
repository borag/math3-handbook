---
title: "Çözümler"
source: content/A9-lie-algebras/08-weyl-group/solutions.md
source_hash: "b738a4f2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:wgrp-opening
1. $s_1s_2 = (1\ 2)(2\ 3)$; $1$'i $2$'ye, $2$'yi $3$'e (önce $3$'e, sonra $3$ yerinde kalır) ve $3$'ü $1$'e (önce $2$'ye, sonra $1$'e) gönderir. Demek ki $(1\ 2\ 3)$'tür. $s_2s_1$ çarpımı bunun tersi olan $(1\ 3\ 2)$'dir.
2. $B_2$ ve $G_2$'nin grupları. Bunlar $90^\circ$ ve $60^\circ$ açılı dönmeleri içerir ve bunların kuvvetleri arasında $180^\circ$ açılı dönme vardır. $A_2$'nin dönmeleri $120^\circ$'nin katlarıdır, dolayısıyla $-1$ aralarında değildir.
3. $60^\circ$, $180^\circ$ ve $300^\circ$ açılı dönmeler ile karşılıklı köşelerden geçen üç doğruya göre yansımalar.
:::

::: answer chk:wgrp-definition
1. $w\alpha = \varepsilon_2 - \varepsilon_3$'tür. $s_\alpha$ yansıması $(1\ 2)$'dir ve $w(1\ 2)w^{-1}$, $w(1) = 2$ ile $w(2) = 3$'ün yerlerini değiştirir. Demek ki $(2\ 3) = s_{w\alpha}$'dır.
2. @eq:wgrp-product gereğince mertebe $6 \cdot 8 = 48$'dir.
3. Üç işaret değişikliği olduğundan $W(D_3)$'te değildir. Dört işaret değişikliği olduğundan $W(D_4)$'tedir.
:::

::: answer chk:wgrp-simple
1. $s_1$ yansıması koordinatların yerlerini değiştirir. Demek ki $\alpha_1 \mapsto -\alpha_1$, $\varepsilon_2 \mapsto \varepsilon_1$, $\varepsilon_1 \mapsto \varepsilon_2$'dir ve $\varepsilon_1 + \varepsilon_2$ yerinde kalır. Son üç pozitif kök, lemmanın söylediği gibi, permüte edilir.
2. $\alpha_1 + \alpha_2 = s_1(\alpha_2)$'dir, dolayısıyla yansıma $s_1s_2s_1$'dir. $\alpha_1 + \alpha_2 = s_2(\alpha_1)$'den $s_2s_1s_2$'yi de elde ederiz.
3. Dört. $\langle v, \alpha_1\rangle = 0$ ve $\langle v, \varepsilon_2\rangle = 1$ olduğundan nokta $v = \tfrac12(\varepsilon_1 + \varepsilon_2)$'dir. Yörünge $(\pm\tfrac12, \pm\tfrac12)$ noktalarından oluşur.
:::

::: answer chk:wgrp-length
1. $W(B_2)$'de $(s_1s_2)^2 = -1$'dir ve çarpım $-s_1$'dir. Bu, $s_1s_2s_1s_2s_1 = s_2s_1s_2$ yansımasıdır ve üç pozitif kökü negatif yapar. Demek ki uzunluk $3$'tür. $W(A_2)$'de $s_1s_2s_1 = s_2s_1s_2$'yi kullanır ve uzunluğu $1$ olan $s_2s_1s_2s_2s_1 = s_2$'yi elde ederiz.
2. Yanlış sıradaki değer çiftleri $42$, $43$, $41$, $21$ ve $31$'dir. Demek ki uzunluk $5$'tir.
3. $\ell(ws_1) = 4$ ve $\ell(w^{-1}) = 5$'tir. Evet: $ws_1$'in en kısa bir kelimesini alın ve sonuna $1$ harfini ekleyin. Beş harfi vardır ve çarpımı $w$'dir.
:::

::: answer chk:wgrp-chambers
1. $wC$'nin komşuları $ws_1C$ ve $ws_2C$'dir. $w = s_1s_2$ için bunlar $s_1s_2s_1C$ ve $s_1C$'dir. $s_1(s_1s_2C)$ odası $s_2C$'dir.
2. Kapalı oda $v_1 \geq v_2 \geq v_3 \geq 0$'dır. Demek ki bütün koordinatları pozitif yapar ve sıralarız: $(4, 2, 1)$.
3. Nokta kapalı odadadır. $\varepsilon_2 - \varepsilon_3$'e ve $\varepsilon_3$'e ortogonaldir. Demek ki sabitleyeni $s_2$ ve $s_3$ üretir ve sabitleyen, son iki koordinatın $8$ işaretli permütasyonundan oluşur. Yörüngenin $48/8 = 6$ noktası vardır.
:::

::: answer chk:wgrp-longest
1. $w_0 = 4321$'in $6$ inversiyonu vardır. En kısa bir kelimesi $s_1s_2s_1s_3s_2s_1$'dir. Kontrol etmek için $4321$ listesini komşuların altı yer değiştirmesiyle sıralayın.
2. $N$; $B_3$ için $9$, $D_4$ için $12$ ve $A_n$ için $n(n + 1)/2$'dir.
3. @prop:wgrp-longest ve $\ell(w^{-1}) = k$ gereğince $w^{-1}w_0$ elemanının uzunluğu $N - k$'dir. Bunun en kısa bir kelimesini verilen kelimenin sonuna ekleyin. Sonucun çarpımı $w_0$'dır ve $N$ harfi vardır.
:::

::: answer chk:wgrp-presentation
1. $B_3$ için: $m_{12} = 3$, $m_{23} = 4$, $m_{13} = 2$. $D_4$ için: $m_{12} = m_{23} = m_{24} = 3$ ve $m_{13} = m_{14} = m_{34} = 2$. Bütün $m_{ii}$'ler $1$'dir.
2. $B_2$ için, $(x_1x_2)^4$, $1$'e gittiğinden, $s_1$ ve $s_2$'nin görüntüleri herhangi iki işaret olabilir. Demek ki dört homomorfizma vardır. $A_2$ için $(x_1x_2)^3$ bağıntısı işaretleri eşit olmaya zorlar, dolayısıyla iki tane vardır.
3. $x_1(x_3x_2x_3)x_2 = x_1(x_2x_3x_2)x_2 = x_1x_2x_3$'tür. $s_1s_2s_3$ permütasyonu, $3$ inversiyonu olan $2341$ listesi olduğundan bu kelime en kısa bir kelimedir.
:::

::: answer chk:wgrp-orders
1. $k = 3$ için noktanın sayıları $p = (0, 0, 1)$'dir. Koordinatlarla, $W$'nin sabit bıraktığı bir vektör farkıyla, $(0, 0, 0, -1)$'i alabiliriz. Yörüngesinin $4$ noktası vardır. $k = 2$ için alt grup ilk üç koordinatı permüte eder ve $(0, 0, -1)$ noktasının $3$ görüntüsü vardır. $k = 1$ için $2$ tane vardır. Çarpım $24$'tür.
2. $2N = \ell h_W = 7 \cdot 18 = 126$.
3. $c$, $c\varepsilon_1 = \varepsilon_2$ ve $c\varepsilon_2 = -\varepsilon_1$ olan $90^\circ$ açılı dönmedir. Kuvvetleri $c$, $c^2 = -1$, $c^3 = c^{-1} = s_2s_1$ ve $c^4 = e$'dir. Demek ki $w_0 = c^2$'dir.
:::

## Alıştırmalar

::: solution exr:wgrp-a2-elements

| $w$ | Liste | $w\alpha_1$ | $w\alpha_2$ | $\ell(w)$ |
| --- | --- | --- | --- | --- |
| $e$ | $123$ | $\alpha_1$ | $\alpha_2$ | $0$ |
| $s_1$ | $213$ | $-\alpha_1$ | $\alpha_1 + \alpha_2$ | $1$ |
| $s_2$ | $132$ | $\alpha_1 + \alpha_2$ | $-\alpha_2$ | $1$ |
| $s_1s_2$ | $231$ | $\alpha_2$ | $-\alpha_1 - \alpha_2$ | $2$ |
| $s_2s_1$ | $312$ | $-\alpha_1 - \alpha_2$ | $\alpha_1$ | $2$ |
| $s_1s_2s_1$ | $321$ | $-\alpha_2$ | $-\alpha_1$ | $3$ |

$w\alpha_1 = \varepsilon_{w(1)} - \varepsilon_{w(2)}$ ve $w\alpha_2 = \varepsilon_{w(2)} - \varepsilon_{w(3)}$'ü kullanırız. Uzunluklar, altıgende $e$'den uzaklıklardır.
:::

::: solution exr:wgrp-b2-lengths
Burada $s_1(v_1, v_2) = (v_2, v_1)$ ve $s_2(v_1, v_2) = (v_1, -v_2)$'dir.

| Kelime | $(v_1, v_2)$'nin görüntüsü | Negatif olan pozitif kökler | Uzunluk |
| --- | --- | --- | --- |
| $e$ | $(v_1, v_2)$ | yok | $0$ |
| $s_1$ | $(v_2, v_1)$ | $\varepsilon_1 - \varepsilon_2$ | $1$ |
| $s_2$ | $(v_1, -v_2)$ | $\varepsilon_2$ | $1$ |
| $s_1s_2$ | $(-v_2, v_1)$ | $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ | $2$ |
| $s_2s_1$ | $(v_2, -v_1)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$ | $2$ |
| $s_1s_2s_1$ | $(-v_1, v_2)$ | $\varepsilon_1 - \varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_2s_1s_2$ | $(-v_2, -v_1)$ | $\varepsilon_2$, $\varepsilon_1$, $\varepsilon_1 + \varepsilon_2$ | $3$ |
| $s_1s_2s_1s_2$ | $(-v_1, -v_2)$ | dördü de | $4$ |

Her satırda harf sayısı kök sayısına eşittir. Demek ki @prop:wgrp-length-inversions gereğince bütün kelimeler en kısa kelimelerdir.
:::

::: solution exr:wgrp-minus-one
1. $s_1s_2$, $(v_1, v_2)$'yi $s_1(v_1, -v_2) = (-v_2, v_1)$'e gönderir. Bunu iki kez uygular ve $(-v_1, -v_2)$'yi elde ederiz.
2. $W(A_2)$'nin bir elemanı $\varepsilon_1 - \varepsilon_2$'yi $\varepsilon_{w(1)} - \varepsilon_{w(2)}$'ye gönderir. $w = -1$ için $w(1) = 2$ ve $w(2) = 1$ gerekir. Aynı biçimde $\varepsilon_2 - \varepsilon_3$, $w(2) = 3$ verir. Bu bir çelişkidir.
3. $\beta \in \Phi^+$ için $-w\beta$ kökü ancak ve ancak $w\beta$ pozitif ise negatiftir. Demek ki $n(-w) = N - n(w)$'dir ve @prop:wgrp-length-inversions gereğince $n$ uzunluktur.
:::

::: solution exr:wgrp-reading
$a$ numaralı adımda galeri, $s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$'nın aynasından geçer. $(1, 2)$ için bunlar önce $\alpha_1$'in, sonra $s_1(\alpha_2) = \alpha_1 + \alpha_2$'nin aynasıdır. Galeri $s_1s_2C$'de, yani etiketi $(1\ 2\ 3)$ olan odada biter. $(2, 1)$ için bunlar önce $\alpha_2$'nin, sonra $s_2(\alpha_1) = \alpha_1 + \alpha_2$'nin aynasıdır. Galeri $s_2s_1C$'de, yani etiketi $(1\ 3\ 2)$ olan odada biter. Birinci galeri saat yönünün tersine, ikincisi saat yönünde döner.
:::

::: solution exr:wgrp-finite
1. Her $s_\beta$ yansıması $\Phi$'yi $\Phi$'ye götürür, dolayısıyla her $j$ için $w\alpha_j$ bir köktür. (B2) gereğince $\Delta$'nın tam sayı katsayılı bir bileşimidir. Katsayıları, $w$'nin matrisinin $j$. sütunudur. Demek ki $\ell$ sütunun her biri için en çok $\lvert\Phi\rvert$ seçenek ve en çok $\lvert\Phi\rvert^\ell$ matris vardır. Bir doğrusal dönüşümü matrisi belirler.
2. $t = ws_\alpha w^{-1}$ olsun. $(v, w\alpha) = 0$ ise $w$ iç çarpımı koruduğundan $(w^{-1}v, \alpha) = 0$'dır. Demek ki $s_\alpha w^{-1}v = w^{-1}v$ ve $tv = v$'dir. Ayrıca $t(w\alpha) = ws_\alpha(\alpha) = -w\alpha$'dır. $s_{w\alpha}$ yansımasının, $w\alpha$'ya ortogonal hiperdüzlem üzerinde ve $w\alpha$'da değerleri aynıdır. Bunlar $E$'yi gerer, dolayısıyla $t = s_{w\alpha}$'dır.
:::

::: solution exr:wgrp-simple-permutes
Bir $t > 0$ gerçek sayısı için $\gamma$, $(\gamma, \alpha_i) = t$ ve $j \neq i$ için $(\gamma, \alpha_j) = 1$ olan vektör olsun. $\Delta$, $E$ vektör uzayının bir tabanı olduğundan bu vektör vardır ve $C$'dedir. $\beta = \sum_j k_j\alpha_j$, $\beta \neq \alpha_i$ olan bir pozitif kök olsun. (R2) gereğince $j \neq i$ olan bir $k_j$ en az $1$'dir, dolayısıyla $(\gamma, \beta) \geq 1$'dir. $\langle\gamma, \alpha_i\rangle\lvert(\alpha_i, \beta)\rvert$ sayısı, $t$ çarpı $\beta$'ya bağlı bir sabittir. Sonlu sayıda $\beta$ vardır, dolayısıyla küçük $t$ için bu sayı hepsi için $1$'den küçüktür.

O zaman her $\beta \neq \alpha_i$ pozitif kökü için $(s_i\gamma, \beta) = (\gamma, \beta) - \langle\gamma, \alpha_i\rangle(\alpha_i, \beta) > 0$ ve $(s_i\gamma, \alpha_i) = -t < 0$'dır. $(\gamma, s_i\beta) = (s_i\gamma, \beta) > 0$ ve $\gamma \in C$ olduğundan $s_i\beta$ kökü pozitiftir. $s_i(-\alpha_i) = \alpha_i$ ve $\beta \neq -\alpha_i$ olduğundan $\alpha_i$ değildir. Demek ki $s_i$, $\Phi^+ \setminus \{\alpha_i\}$'yi kendi içine götürür. Birebirdir ve küme sonludur, dolayısıyla kümenin bir permütasyonudur.
:::

::: solution exr:wgrp-length-inversions
$u_a = s_{i_{a+1}}\cdots s_{i_k}$ olsun. O zaman $\gamma_a = u_a^{-1}(\alpha_{i_a})$'dır.

1. @prop:wgrp-finite önermesinin 3. maddesine göre $s_{\gamma_a} = u_a^{-1}s_{i_a}u_a$'dır. $w = s_{i_1}\cdots s_{i_a}u_a$ olduğundan $ws_{\gamma_a} = s_{i_1}\cdots s_{i_a}s_{i_a}u_a = s_{i_1}\cdots s_{i_{a-1}}u_a$ elde ederiz.

2. $a < b$ olmak üzere $\gamma_a = \pm\gamma_b$ olduğunu varsayın. O zaman $s_{\gamma_a} = s_{\gamma_b}$'dir. 1. maddeye göre kelimenin $i_a$ olmayan hâli ile $i_b$ olmayan hâlinin çarpımı aynıdır. Her iki uçtaki ortak harfleri sadeleştirir ve şunu elde ederiz:
$$ s_{i_{a+1}}\cdots s_{i_b} = s_{i_a}s_{i_{a+1}}\cdots s_{i_{b-1}} . $$
Soldan $s_{i_a}$ ile çarpın: $s_{i_a}s_{i_{a+1}}\cdots s_{i_b} = s_{i_{a+1}}\cdots s_{i_{b-1}}$. Demek ki $w$, $k - 2$ harfli bir kelimenin çarpımıdır; bu bir çelişkidir.

3. $\beta_k = \beta$ ve $\beta_{a-1} = s_{i_a}\beta_a$ koyun; demek ki $\beta_a = u_a\beta$'dır. $\beta_a$'ya ya da $-\beta_a$'ya uygulanan @lem:wgrp-simple-permutes gereğince $\beta_a$ ile $\beta_{a-1}$'in işaretleri ancak ve ancak $\beta_a = \pm\alpha_{i_a}$ ise farklıdır. Bu, $\beta = \pm\gamma_a$ demektir. 2. maddeye göre bu en çok bir $a$ için olur. Demek ki $w\beta = \beta_0$ ancak ve ancak $\beta$, $\pm\gamma_a$ köklerinden biri ise negatiftir. Her $a$ için $\gamma_a$ ile $-\gamma_a$'dan tam olarak biri pozitiftir ve 2. maddeye göre bu $k$ pozitif kök birbirinden farklıdır. Demek ki $n(w) = k = \ell(w)$'dir.
:::

::: solution exr:wgrp-longest
*Varlık.* $W$ sonludur, dolayısıyla uzunluğu en büyük olan bir $w$ vardır. O zaman her $i$ için $\ell(ws_i) < \ell(w)$'dir. @prop:wgrp-length-inversions önermesinin 2. maddesine göre her $w\alpha_i$ negatiftir. Bir pozitif kök, $\alpha_i$'lerin $\geq 0$ katsayılı bir bileşimidir. Demek ki görüntüsü, negatif köklerin böyle katsayılı bir bileşimidir ve negatiftir. Demek ki $w(\Phi^+) \subseteq \Phi^-$'dir. Her iki kümenin $N$ elemanı vardır, dolayısıyla eşittirler.

*Biriciklik.* $w(\Phi^+) = w'(\Phi^+) = \Phi^-$ ise $w^{-1}w'$, $\Phi^+$'yı $\Phi^+$'ya gönderir. Demek ki uzunluğu $0$'dır ve $w = w'$'dür.

*Uzunluk.* $\ell(w) = n(w)$ en çok $N$'dir ve ancak $w$ her pozitif kökü bir negatif köke gönderdiğinde $N$'dir. Demek ki $\ell(w_0) = N$'dir ve öteki bütün elemanlar daha kısadır.

*Kare.* $w_0^{-1}$ elemanı $\Phi^-$'yi $\Phi^+$'ya gönderir, dolayısıyla $\Phi^+ = -\Phi^-$'yi $-\Phi^+ = \Phi^-$'ye gönderir. Biriciklik gereği $w_0^{-1} = w_0$'dır.

*Formül.* $\beta \in \Phi^+$ için $\beta' = -w_0\beta$ koyun. $\beta \mapsto \beta'$ dönüşümü $\Phi^+$'nın bir permütasyonudur ve $ww_0\beta = -w\beta'$'dür. Demek ki $ww_0$, $\beta$'yı ancak ve ancak $w$, $\beta'$'yü pozitif bırakıyorsa negatif yapar ve $\ell(ww_0) = N - \ell(w)$'dir. Bunu $w^{-1}$'e uygular ve $x = w_0w$ için $\ell(x) = \ell(x^{-1})$'i kullanırız. Bu, $\ell(w_0w) = \ell(w^{-1}w_0) = N - \ell(w)$ verir.
:::

::: solution exr:wgrp-dn
1. $w\varepsilon_i = c_i\varepsilon_{\sigma(i)}$ için $\chi(w) = c_1c_2\cdots c_n$ olsun. $w'\varepsilon_i = c'_i\varepsilon_{\sigma'(i)}$ ise $w'w\varepsilon_i = c_ic'_{\sigma(i)}\varepsilon_{\sigma'\sigma(i)}$'dir. $i$ bütün indisleri dolaştığında $\sigma(i)$ de dolaşır. Demek ki $\chi(w'w) = \chi(w')\chi(w)$'dir ve $\chi$, $W(B_n)$'den $\{1, -1\}$'e bir homomorfizmadır. Tek bir işaret değişikliğinin değeri $-1$ olduğundan örtendir. Çekirdeği $H$'dir, dolayısıyla $H$, $2^nn!$ elemanın yarısını içeren bir alt gruptur.

2. $\varepsilon_i - \varepsilon_j$'ye göre yansımanın hiç işaret değişikliği yoktur, $\varepsilon_i + \varepsilon_j$'ye göre yansımanın iki tane vardır. Bunlar $W(D_n)$'nin bütün üreteçleridir, dolayısıyla $W(D_n) \subseteq H$'dir.

3. $t_{ij}$, $\varepsilon_i - \varepsilon_j$'ye ve $\varepsilon_i + \varepsilon_j$'ye göre yansımaların çarpımı olsun. İkincisi $\varepsilon_i$'yi $-\varepsilon_j$'ye, $\varepsilon_j$'yi $-\varepsilon_i$'ye gönderir, birincisi $\varepsilon_i$ ile $\varepsilon_j$'nin yerlerini değiştirir. Demek ki $t_{ij}$, $i$ ve $j$'deki işaretleri değiştirir ve öteki $\varepsilon_m$'leri sabit bırakır. $w \in H$ olsun ve $\sigma$ onun permütasyonu olsun. $\varepsilon_i - \varepsilon_j$ köklerine göre yansımalar koordinatların bütün permütasyonlarını üretir, dolayısıyla bir doğrusal dönüşüm olarak $\sigma \in W(D_n)$'dir. $\sigma^{-1}w$ dönüşümü, $c_i = -1$ olanların sayısı çift olmak üzere, her $\varepsilon_i$'yi $c_i\varepsilon_i$'ye gönderir. Bu yerleri ikişer ikişer gruplarız ve $\sigma^{-1}w$, $t_{ij}$ dönüşümlerinin bir çarpımıdır. Demek ki $w \in W(D_n)$'dir.
:::

::: solution exr:wgrp-b3-orbits
Beş noktanın hepsi $v_1 \geq v_2 \geq v_3 \geq 0$ kapalı odasındadır. @prop:wgrp-stabilizer gereğince sabitleyeni, $v$'yi sabit bırakan basit yansımalar üretir.

| $v$ | $v$'yi sabit bırakan basit yansımalar | Sabitleyenin mertebesi | Yörüngenin büyüklüğü |
| --- | --- | --- | --- |
| $(1, 0, 0)$ | $s_2$, $s_3$ | $8$ | $6$ |
| $(1, 1, 0)$ | $s_1$, $s_3$ | $4$ | $12$ |
| $(1, 1, 1)$ | $s_1$, $s_2$ | $6$ | $8$ |
| $(2, 1, 0)$ | $s_3$ | $2$ | $24$ |
| $(3, 2, 1)$ | yok | $1$ | $48$ |

Birinci satırda $s_2$ ve $s_3$, $B_2$ tipinde bir Weyl grubu üretir. İkinci satırda iki yansıma birbiriyle değişmelidir. Üçüncü satırda koordinatların permütasyonlarını üretirler. Büyüklükler, $48$'in mertebelere bölümüdür. Köşeleri $(\pm1, \pm1, \pm1)$ olan küpü alın. Birinci yörünge $6$ yüzün merkezlerinden oluşur. İkincisi $12$ ayrıtın orta noktalarından, üçüncüsü $8$ köşeden oluşur.
:::

::: solution exr:wgrp-compute
1. `Order(Pairings(rootsys.SimpleE(7)))`, $2903040$ döndürür. Zincirin yörüngelerinin büyüklükleri $56, 27, 16, 10, 3, 2, 2$'dir.
2. `a = Pairings(rootsys.SimpleE(8))` ve `p = [0 0 0 0 0 0 0 1]` ile `Orbit(a, p, 8)`, $240$ nokta döndürür. $240$ $\beta$ kökünün her biri için $\langle\beta, \alpha_j\rangle$ sayılarını hesaplayın. Köklerden birinin sayıları $(0, \dots, 0, 1)$'dir. Demek ki yörünge köklerden oluşur ve $\Phi$ kadar elemanı vardır. Demek ki yörünge $\Phi$'dir.
3. $v$'nin sabitleyenini $s_1, \dots, s_7$ üretir (@prop:wgrp-stabilizer), dolayısıyla sabitleyen $W(E_7)$'dir. Yörünge-sabitleyen teoremi $\lvert W(E_8)\rvert = 240 \cdot 2903040 = 696729600$ verir.
:::

::: solution exr:wgrp-lean
Kütüphanede bu olgu bir lemma olarak vardır; eşleme ve indis onun argümanlarıdır.

```lean
import Mathlib

example (ι R M N : Type*) [CommRing R] [AddCommGroup M] [Module R M]
    [AddCommGroup N] [Module R N] (P : RootPairing ι R M N) (i : ι) :
    RootPairing.Equiv.reflection P i ∈ P.weylGroup := by
  exact P.reflection_mem_weylGroup i
```

Weyl grubu, yansımaların ürettiği alt grup olarak tanımlanır ve bir üreteç bu grubun içindedir.
:::

::: solution exr:wgrp-generated
1. $\gamma \in C$ olsun. $W' \subseteq W$ grubu sonludur, dolayısıyla $(w\gamma', \gamma)$ olabildiğince büyük olacak biçimde bir $w \in W'$ seçebiliriz. Her $i$ için $s_iw \in W'$ de geçerlidir. Demek ki $(w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma)$ ve $\langle w\gamma', \alpha_i\rangle \geq 0$'dır. $w\gamma'$ düzenli olduğundan bu sayı $0$ değildir. Demek ki $w\gamma' \in C$'dir.

2. $\delta \neq \pm\beta$ için (R2) gereğince $P_\delta$ ve $P_\beta$ hiperdüzlemleri farklıdır, dolayısıyla $P_\delta \cap P_\beta$, $P_\beta$'nın bir has alt uzayıdır. Bir gerçek vektör uzayı, sonlu sayıda has alt uzayın birleşimi değildir. Demek ki öyle bir $q \in P_\beta$ vardır ki her $\delta \neq \pm\beta$ için $(q, \delta) \neq 0$ olur. $t > 0$ ile $\gamma' = q + t\beta$ koyun. O zaman $(\gamma', \beta) = t(\beta, \beta)$, $t$ ile birlikte $0$'a gider ve $(\gamma', \delta)$, $(q, \delta) \neq 0$'a gider. Demek ki küçük bir $t$'nin bu özelliği vardır. Özellikle $\gamma'$ düzenlidir.

3. $w\gamma' \in C$ ve $(w\gamma', w\beta) = (\gamma', \beta) > 0$ olduğundan $w\beta$ kökü pozitiftir. Basit olmadığını varsayın. Taban, iki pozitif kökün toplamı olmayan pozitif köklerden oluşur (@thm:rsys-base-exists). Demek ki $\delta_1, \delta_2 \in \Phi^+$ olmak üzere $w\beta = \delta_1 + \delta_2$'dir. Hiçbiri $\pm w\beta$ değildir: yoksa öteki $0$ ya da $2w\beta$ olurdu. Demek ki ne $w^{-1}\delta_1$ ne de $w^{-1}\delta_2$, $\pm\beta$'dır. $(\gamma', w^{-1}\delta_1) = (w\gamma', \delta_1)$ ve $(\gamma', w^{-1}\delta_2)$ sayıları pozitiftir ve 2. maddeye göre her biri $(\gamma', \beta)$'dan büyüktür. Ama toplamları $(\gamma', \beta)$'dır; bu bir çelişkidir. Demek ki bir $i$ için $w\beta = \alpha_i$'dir.

O zaman $w^{-1} \in W'$ ile $\beta = w^{-1}\alpha_i$'dir; bu, teoremin 1. maddesidir. @prop:wgrp-finite önermesinin 3. maddesine göre $s_\beta = w^{-1}s_iw \in W'$'dür. Demek ki $W'$, $W$'nin bütün üreteçlerini içerir.
:::

::: solution exr:wgrp-regular
1. $P_\beta \neq P_\delta$ iki ayna olsun. $\gamma$'dan $\gamma'$'ye giden doğru parçasının bir $q \in P_\beta \cap P_\delta$ noktası varsa $q \neq \gamma$'dır ve $\gamma'$, $\gamma$ ile $q$'dan geçen doğrunun üzerindedir. Demek ki $\gamma'$, $\gamma$ ile $P_\beta \cap P_\delta$'nın, boyutu en çok $\ell - 1$ olan germesindedir. Böyle sonlu sayıda alt uzay vardır. $C'$ odası boş olmayan bir açık kümedir, dolayısıyla bunların birleşiminin içinde değildir. Bunların dışında bir $\gamma' \in C'$ seçin.

2. Doğru parçası aynalarla, bu sırayla, sonlu sayıda $q_1, \dots, q_r$ noktasında kesişir ve bunların her biri yalnızca bir $P_{\beta_a}$ aynasının üzerindedir. Komşu iki nokta arasında doğru parçası tek bir odada kalır. $D_0 = C, D_1, \dots, D_r = C'$ bu odalar olsun. $D_a = s_{\beta_a}D_{a-1}$ olduğunu gösteririz. $D_{a-1}$'in ve $D_a$'nın noktaları, doğru parçası üzerinde $q_a$'ya istediğimiz kadar yakında, $P_{\beta_a}$'nın farklı taraflarında bulunur. Bir $\delta \neq \pm\beta_a$ kökü için $(q_a, \delta) \neq 0$'dır, dolayısıyla $q_a$ yakınındaki bütün noktalar $P_\delta$'nın aynı tarafındadır. $s_{\beta_a}$ yansıması $q_a$'yı sabit bırakır ve uzaklıkları korur. Demek ki $q_a$ yakınındaki bir $x \in D_{a-1}$ noktasını, $q_a$ yakınında, $P_{\beta_a}$'nın öteki tarafında ve öteki her aynanın aynı tarafında olan bir noktaya gönderir. Bu, $D_a$'nın bir noktasıdır. Bir yansıma odaları odaların üzerine götürür, dolayısıyla $s_{\beta_a}D_{a-1} = D_a$'dır. Demek ki $C' = s_{\beta_r}\cdots s_{\beta_1}C$'dir.

3. $wC = C$ olsun. O zaman @eq:wgrp-equivariant gereğince $w\Delta = \Delta$'dır, dolayısıyla her $j$ için $w\alpha_j$ pozitiftir. $w \neq e$ olduğunu varsayın ve $(i_1, \dots, i_k)$, $k \geq 1$ ve $j = i_k$ olmak üzere, $w$'nin en kısa bir kelimesi olsun. $w' = ws_j$ elemanı $(i_1, \dots, i_{k-1})$'in çarpımıdır ve $w'\alpha_j = -w\alpha_j$ negatiftir. @lem:wgrp-deletion lemmasının 1. maddesine göre $w = w's_j$, bu kelimenin tek bir harfi atılmış hâlinin çarpımıdır. Demek ki $w$'nin $k - 2$ harfli bir kelimesi vardır; bu bir çelişkidir. Başka bir $C' = uC$ odası için $wC' = C'$ eşitliği $u^{-1}wuC = C$ verir, dolayısıyla $w = e$'dir.
:::

::: solution exr:wgrp-presentation
1. $us_i$ ve $us_j$ elemanları $wW_{ij}$'dedir, dolayısıyla $u$'dan kısa değildir. Demek ki $u\alpha_i$ ve $u\alpha_j$ pozitiftir (@prop:wgrp-length-inversions). $\alpha_i$ ile $\alpha_j$'nin germesindeki bir pozitif kök, bunların $\geq 0$ katsayılı bir bileşimidir. Demek ki $u$ altındaki görüntüsü, katsayıları $\geq 0$ olan bir köktür ve pozitiftir. $a$, $i$ ile ve $b$, $j$ ile bittiğinden $\ell(ws_i) < \ell(w)$ ve $\ell(ws_j) < \ell(w)$'dir. Demek ki $w\alpha_i = u(v\alpha_i)$ ve $w\alpha_j = u(v\alpha_j)$ negatiftir. $v\alpha_i$ kökü $\alpha_i$ ile $\alpha_j$'nin germesindedir. Pozitif olsaydı $u$ altındaki görüntüsü pozitif olurdu. Demek ki $v\alpha_i$ negatiftir, $v\alpha_j$ de öyledir. Demek ki $v$, germedeki her pozitif kökü bir negatif köke gönderir.

2. Germedeki kökler, $m_{ij}$ tablosu ve @thm:rsys-rank-two gereğince, rankı $2$, tabanı $\alpha_i, \alpha_j$ olan ve $m$ pozitif kökü olan bir $\Psi$ kök sistemi oluşturur. $w\beta \in \Phi^-$ olan $\beta \in \Phi^+$ köklerini sayarız. $\beta \in \Psi$ ise $w\beta = u(v\beta)$, 1. maddeye göre negatiftir ve bu, $m$ kök verir. $v$ elemanı, @lem:wgrp-simple-permutes gereğince $s_i$ ve $s_j$ öyle yaptığından, $\Psi$ dışındaki pozitif kökleri permüte eder. Demek ki $\Psi$ dışında olup $u(v\beta)$'sı negatif olan $\beta$'ların sayısı, $\Psi$ dışında olup $u\beta'$'sü negatif olan $\beta'$'lerin sayısıdır. 1. maddeye göre bu $n(u)$'dur. Demek ki $\ell(w) = \ell(u) + m$'dir.

1\. maddeye göre $v$, $\Psi$'nin $W_{ij}$ Weyl grubunun en uzun elemanıdır ve en kısa kelimelerinin, $i$ ve $j$'lerden oluşan $m$ harfi vardır. Yan yana iki eşit harf birbirini götürürdü, dolayısıyla böyle bir kelimenin harfleri dönüşümlüdür. Harfleri dönüşümlü, $m$ harfli iki kelimenin çarpımı @eq:wgrp-braid gereğince aynıdır, dolayısıyla ikisi de $v$'nin kelimesidir. Bunlardan $i$ ile bitene $d_i$, $j$ ile bitene $d_j$ deyin. $g$, $u$'nun en kısa bir kelimesi olsun. O zaman $(g, d_i)$ ve $(g, d_j)$, $w$'nin $\ell(u) + m$ harfli kelimeleridir, dolayısıyla en kısa kelimelerdir. $G$'deki @eq:wgrp-braid gereğince $X(d_i) = X(d_j)$'dir. Demek ki $X(g, d_i) = X(g, d_j)$'dir.

3. $\ell(w)$ üzerinden tümevarım kullanırız. $\ell(w) = 0$ için tek bir kelime vardır. $\ell(w) > 0$ olsun. $w$'nin iki en kısa kelimesinin son harfi aynı $i$ ise onu atın. $ws_i$'nin en kısa kelimelerini elde ederiz ve tümevarımla bunların $X$'leri aynıdır. Demek ki iki kelimenin $X$'leri aynıdır. Son harfler $i \neq j$ ise 2. madde ile
$$ X(a) = X(g, d_i) = X(g, d_j) = X(b) . $$
:::

::: solution exr:wgrp-a3-counts
$W(A_n) = S_{n+1}$'in bir elemanı $1, \dots, n + 1$ sayılarının bir listesidir ve uzunluğu, yanlış sıradaki çiftlerin sayısıdır. $n + 1$ sayısını listeden çıkarın. Geriye $1, \dots, n$'nin bir listesi kalır ve $n + 1$'in bulunmadığı çiftler değişmez. $n + 1$'in sağında $j$ sayı varsa $n + 1$, yanlış sıradaki tam olarak $j$ çifttedir. Öteki yönde, $n + 1$, $n$ sayılık her listeye, $j = 0, 1, \dots, n$ için, sağında $j$ sayı olacak biçimde tam olarak bir yolla sokulabilir. Demek ki
$$ \sum_{w \in W(A_n)} t^{\ell(w)} = (1 + t + \dots + t^n)\sum_{w \in W(A_{n-1})} t^{\ell(w)} , $$
burada $n = 1$ için son toplam $1$'dir. Tümevarım çarpımı verir. $n = 3$ için şunu elde ederiz:
$$ (1 + t)(1 + t + t^2)(1 + t + t^2 + t^3) = (1 + 2t + 2t^2 + t^3)(1 + t + t^2 + t^3) = 1 + 3t + 5t^2 + 6t^3 + 5t^4 + 3t^5 + t^6 . $$
Katsayılar, @fig:wgrp-length-a3 içindeki sayılardır.
:::

::: solution exr:wgrp-reflection-groups
1. $u_1, \dots, u_\ell$ vektörleri $E$ vektör uzayının bir tabanıdır ve $s$ birim dönüşüm değildir. Demek ki $su_j \neq u_j$ olan bir $j$ vardır. $u_j - su_j$ vektörü $L$'dedir, $0$ değildir ve $s$'nin aynasına ortogonaldir. Sınırlı bir küme $L$'nin yalnızca sonlu sayıda noktasını içerir. Demek ki $L$'nin, aynaya ortogonal doğru üzerinde sıfırdan farklı en kısa bir vektörü vardır.

2. $\Phi$, bütün $\pm\alpha_s$'lerin kümesi olsun.

- $L$'nin, $\alpha_s$'nin doğrusu üzerindeki her vektörü $\alpha_s$'nin bir tam sayı katıdır. Aksi hâlde $\alpha_s$'nin en yakın tam sayı katını çıkarır ve $L$'nin bu doğru üzerinde sıfırdan farklı daha kısa bir vektörünü elde ederiz.
- $G$ sonlu olduğundan $\Phi$ sonludur ve $0$'ı içermez. Her doğru üzerinde karşıt iki vektör içerir ya da hiç içermez. Bu, (R2)'yi ve $\Phi$'nin germesi için (R1)'i verir.
- $g \in G$ olsun. $gL \subseteq L$ ve $g^{-1}L \subseteq L$ olduğundan $gL = L$'dir. $gsg^{-1}$ dönüşümü, $g\alpha_s$'ye ortogonal hiperdüzleme göre yansımadır. $G$'dedir ve $g$, $L$'nin $\alpha_s$'nin doğrusu üzerindeki vektörlerini $g\alpha_s$'nin doğrusu üzerindekilere taşır. Demek ki $g\alpha_s$ en kısa bir vektördür ve $g\alpha_s \in \Phi$'dir. Bir $s' \in G$ yansıması için $g = s'$ ile bu, (R3)'tür.
- $\alpha, \beta \in \Phi$ için $\beta - s_\alpha\beta = \langle\beta, \alpha\rangle\alpha$ vektörü $L$'dedir. Birinci noktaya göre $\langle\beta, \alpha\rangle$ bir tam sayıdır. Bu, (R4)'tür.

Demek ki $\Phi$, $E'$ germesinde bir kök sistemidir. $\Phi$'nin yansımaları $G$'deki yansımalardır ve $G$'yi üretirler. $E'$'ye ortogonal vektörleri sabit bırakırlar. Demek ki $G$, bu vektörler üzerinde birim dönüşümle genişletilmiş olarak, $\Phi$'nin Weyl grubudur.

Tersine, $W$, $E$'de tabanı $\Delta$ olan bir kök sisteminin Weyl grubu olsun. $Q$ kök kafesi, $\Delta$'nın tam sayı katsayılı bileşimlerinin kümesidir (@def:rsys-root-lattice) ve her $s_\alpha$ onu kendisine götürür. Demek ki $Q$, $W$ için böyle bir $L$ kümesidir.

3. $\mathbb{R}^3$'ün $72^\circ$ açılı bir dönmesinin izi $1 + 2\cos72^\circ = \tfrac12(1 + \sqrt5)$'tir ve bu bir tam sayı değildir. Grup, $\mathbb{R}^3$'teki bir kök sisteminin Weyl grubu olsaydı 2. maddeye göre bir $L$ kümesini kendisine götürürdü. Her elemanın $u_1, u_2, u_3$ tabanındaki matrisinin elemanları ve dolayısıyla izi tam sayı olurdu. İz tabana bağlı değildir; bu bir çelişkidir.

Coxeter, yansımaların ürettiği bütün sonlu grupları buldu [@coxeter1934]. İndirgenemez olanlar, indirgenemez kök sistemlerinin Weyl grupları, düzgün çokgenlerin simetri grupları ve iki tane dahadır: yirmiyüzlünün grubu ve $\mathbb{R}^4$'te $120$ onikiyüzlüsü olan bir düzgün cismin grubu. $m \geq 3$ olan düzgün $m$-genlerin gruplarından yalnızca $m = 3, 4, 6$ olanlar Weyl grubudur (@exr:rsys-coxeter).
:::

::: solution exr:wgrp-e8-eigenvalues
$g_{ij} = (\alpha_i, \alpha_j)$ olsun. Bütün kökler için $(\alpha, \alpha) = 2$'dir, dolayısıyla $\langle v, \alpha_i\rangle = (v, \alpha_i)$'dir. $g_{ij}$'lerin matrisi $U + U^{\mathsf{T}}$'dir.

1. $v = \sum x_j\alpha_j$ ve $cv = \sum y_j\alpha_j$ olsun. $s_i$ yansıması yalnızca $\alpha_i$'nin katsayısını değiştirir. $c$'de önce $s_8$, en son $s_1$ yansıması etki eder. $s_i$ etki ettiğinde $j > i$ olan katsayılar son değerleri olan $y_j$'yi çoktan almıştır, $j \leq i$ olanlar ise hâlâ $x_j$'dir. Demek ki
$$ y_i = x_i - \sum_{j \leq i} g_{ij}x_j - \sum_{j > i} g_{ij}y_j . $$
$g_{ii} = 2$ olduğundan bu, $y_i + \sum_{j > i} g_{ij}y_j = -x_i - \sum_{j < i} g_{ij}x_j$'dir. Matrislerle $Uy = -U^{\mathsf{T}}x$'tir. Demek ki $c$'nin matrisi $-U^{-1}U^{\mathsf{T}}$'dir. $\det U = 1$ ile $\det(xI + U^{-1}U^{\mathsf{T}}) = \det(xU + U^{\mathsf{T}})$ elde ederiz.

2. $xU + U^{\mathsf{T}}$ matrisinin köşegeninde $x + 1$ vardır. Yedi $i < j$ çiftinin her biri için $(i, j)$ yerinde $-x$ ve $(j, i)$ yerinde $-1$ vardır. Köşeleri $1, \dots, 8$ olan ve her çift için bir ayrıtı olan bir çizge çizin: bu, $1, 3, 4, 5, 6, 7, 8$ yolu ve $4$'e bağlı $2$ köşesidir. Aynı kural, bu çizgenin her parçası için bir matris tanımlar. $i$, tek bir $j$ komşusu olan bir köşe olsun. Determinantı, sıfırdan farklı iki elemanı olan $i$. satır boyunca, sonra $i$. sütun boyunca açarız:
$$ p_{\text{çizge}} = (x + 1)\,p_{\text{çizge, şu olmadan: } i} - x\,p_{\text{çizge, şunlar olmadan: } i, j} . $$
$P_0 = 1$ ve $P_1 = x + 1$ olmak üzere $P_n$, $n$ köşeli bir yolun determinantı olsun. O zaman $P_n = (x + 1)P_{n-1} - xP_{n-2}$'dir ve tümevarımla $P_n = 1 + x + \dots + x^n$'dir. Çizgemiz için $i = 2$ ve $j = 4$ alın. İkisi olmadan $1, 3$ ve $5, 6, 7, 8$ yolları kalır. Demek ki
$$ p = (x + 1)P_7 - xP_2P_4 . $$
Burada $(x + 1)P_7 = 1 + 2x + 2x^2 + \dots + 2x^7 + x^8$ ve $P_2P_4 = 1 + 2x + 3x^2 + 3x^3 + 3x^4 + 2x^5 + x^6$'dır. Fark $p = x^8 + x^7 - x^5 - x^4 - x^3 + x + 1$'dir.

3. $(x^5 + 1)(x^3 + 1) = x^8 + x^5 + x^3 + 1$'dir. $p$'yi bu terimlerin her biriyle çarpar ve toplarız. $x^{16} + x^{15} + x + 1 = (x^{15} + 1)(x + 1)$ dışında bütün terimler birbirini götürür.

$x^{15} + 1$'in kökleri $z^{15} = -1$ olan $15$ $z$ sayısıdır. Birim kökü olarak mertebeleri, $d$, $15$'in bir böleni olmak üzere $2d$'dir, yani $2$, $6$, $10$ ya da $30$'dur. $x^5 + 1$'in kökleri mertebesi $2$ ya da $10$ olanlar, $x^3 + 1$'in kökleri mertebesi $2$ ya da $6$ olanlardır. Bütün bu polinomların kökleri basittir. Sağ tarafta $-1$ iki katlı bir köktür ve sol tarafta bunu bilinen iki çarpan karşılar. Demek ki $p$'nin kökleri, mertebesi tam olarak $30$ olan sayılardır. Bunlar $k = 1, 7, 11, 13, 17, 19, 23, 29$ ile $e^{2\pi ik/30}$'dur; birbirinden farklı sekiz sayıdır.

Demek ki $c$'nin birbirinden farklı sekiz özdeğeri vardır ve $c$, $\mathbb{C}$ üzerinde köşegenleştirilebilirdir. $k$. kuvveti ancak ve ancak bütün özdeğerlerin $k$. kuvveti $1$ ise birim dönüşümdür. Demek ki $c$'nin mertebesi $30$'dur ve $h_W = 30$'dur.
:::
