---
title: "Grup ve odalar"
source: content/A9-lie-algebras/08-weyl-group/05-wgrp-chambers.md
source_hash: "04b24e51"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W$'nin neden oda sayısı kadar elemanı olduğunu artık açıklayabiliriz.

## Serbest ve geçişli

Kısım 7.6'ya göre her $s_\alpha$ yansıması odaları odaların üzerine, tabanları tabanlara götürür. Demek ki her $w \in W$ aynısını yapar. $v \in E$ için $(v, w\alpha) = (w^{-1}v, \alpha)$'dır, dolayısıyla
$$ C(w\Delta) = wC(\Delta) . $$ {#eq:wgrp-equivariant}
Demek ki @prop:rsys-chambers-bases önermesindeki birebir eşleme $W$ ile bağdaşır.

::: theorem thm:wgrp-regular (Odalar ve tabanlar üzerindeki etki) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$W$, $\Phi$'nin Weyl odalarının kümesi üzerinde ve ayrıca tabanların kümesi üzerinde serbest ve geçişli etki eder. Başka bir deyişle, iki $C'$ ve $C''$ odası için $wC' = C''$ olan tam olarak bir $w \in W$ vardır ve aynısı tabanlar için de geçerlidir. Demek ki $\lvert W\rvert$ odaların sayısıdır.
:::

::: proof
@eq:wgrp-equivariant gereğince odaları ele almak yeter.

*Geçişli.* $C = C(\Delta)$ ve $\gamma \in C$ olsun, $\gamma'$ de bir $C'$ odasının bir noktası olsun. $W$ sonlu olduğundan, $(w\gamma', \gamma)$ olabildiğince büyük olacak biçimde bir $w \in W$ seçebiliriz. Her $i$ için bu şunu verir:
$$ (w\gamma', \gamma) \geq (s_iw\gamma', \gamma) = (w\gamma', \gamma) - \langle w\gamma', \alpha_i\rangle(\alpha_i, \gamma) . $$ {#eq:wgrp-largest}
Burada $(\alpha_i, \gamma) > 0$'dır, dolayısıyla $\langle w\gamma', \alpha_i\rangle \geq 0$'dır. $w\gamma'$ vektörü düzenlidir, yani hiçbir aynanın üzerinde değildir. Demek ki her $i$ için $\langle w\gamma', \alpha_i\rangle > 0$'dır. Demek ki $w\gamma' \in C$ ve $wC' = C$'dir. Ayrıca $w''C'' = C$ ise $w''^{-1}w$, $C'$'yü $C''$'ye gönderir.

*Serbest.* Önce $wC = C$ olsun. @eq:wgrp-equivariant ve @prop:rsys-chambers-bases gereğince $w\Delta = \Delta$'dır. Demek ki her $i$ için $w\alpha_i$ pozitiftir ve @prop:wgrp-length-inversions gereğince her $i$ için $\ell(ws_i) > \ell(w)$'dir. Ama $w \neq e$ ise $w$'nin en kısa bir kelimesinin bir $s_i$ son harfi vardır ve o zaman $\ell(ws_i) < \ell(w)$'dir. Demek ki $w = e$'dir. Şimdi herhangi bir $C'$ odası için $wC' = C'$ olsun. $C' = uC$ olan bir $u \in W$ vardır, dolayısıyla $u^{-1}wu$, $C$'yi $C$'ye gönderir. Demek ki $u^{-1}wu = e$ ve $w = e$'dir.

$wC' = w'C'$ ise $w^{-1}w'$, $C'$'yü sabit bırakır, dolayısıyla $w = w'$'dür. Demek ki $w \mapsto wC$, $W$'den odaların kümesine birebir örten bir dönüşümdür.
:::

Demek ki $A_3$'ün $24$, $B_n$'nin $2^nn!$ odası vardır. Teorem ayrıca $\Phi$'nin bütün tabanlarının birbirine benzediğini gösterir. İki taban için $W$'de birinden ötekine giden bir dönüşüm vardır ve bu dönüşüm uzunlukları ve açıları korur.

## Odaların etiketleri

$C$'yi sabitledikten sonra her odanın bir adı olur: odanın $wC$ olduğu $w$ elemanı. @fig:wgrp-opening ve @fig:wgrp-b2-chambers adları $A_2$ ve $B_2$ için gösterir, @fig:wgrp-g2-chambers ise $G_2$ için kelimeler kullanır.

::: figure fig:wgrp-b2-chambers {fig=a9-wgrp-b2-chambers width=0.6}
$\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2$ ile $B_2$'nin sekiz odası. $wC$ odasının etiketi $w$'dir ve $C$ gölgelidir. $C$'nin karşısındaki odanın kelimesi en uzundur.
:::

::: figure fig:wgrp-g2-chambers {fig=a9-wgrp-g2-chambers width=0.62}
$G_2$'nin on iki odası. $121$ gibi bir etiket $s_1s_2s_1$'in yerini tutar. $C$'den başlayıp orijinin çevresini dolaşan iki yol karşı odada buluşur; orada $121212$ ile $212121$ aynı elemandır.
:::

İki odayı tam olarak bir ayna ayırıyorsa bunlara komşu deyin. Kısım 8.3'e göre $C$ ile $s_iC$'yi ayıran biricik ayna $\alpha_i$'nin aynasıdır. $w$'yi uygularız. O zaman $wC$ ile $ws_iC$'yi ayıran biricik ayna $w\alpha_i$'nin aynasıdır. Demek ki $wC$ ile $ws_iC$ komşudur ve birinden ötekine geçiş, etiketi sağdan $s_i$ ile çarpar. Bu, $s_i$ yansımasının düzlem üzerindeki, $wC$'yi $s_iwC$'ye gönderen ve soldan çarpan etkisinden farklıdır.

Dolayısıyla bir $(i_1, \dots, i_k)$ kelimesi, $C$'den $wC$'ye giden ve galeri denilen bir oda yolunu betimler:
$$ C, \quad s_{i_1}C, \quad s_{i_1}s_{i_2}C, \quad \dots, \quad s_{i_1}s_{i_2}\cdots s_{i_k}C = wC . $$ {#eq:wgrp-gallery}
Kelimeyi yol boyunca soldan sağa okuruz. $a$ numaralı adımda yol, $s_{i_1}\cdots s_{i_{a-1}}(\alpha_{i_a})$ kökünün aynasından geçer.

$C$'yi $wC$'den kaç ayna ayırır? $\gamma \in C$ ve $\beta \in \Phi^+$ olsun. O zaman $(w\gamma, \beta) = (\gamma, w^{-1}\beta)$ ancak ve ancak $\beta \in \operatorname{Inv}(w^{-1})$ ise negatiftir. Demek ki sayı $n(w^{-1}) = \ell(w^{-1}) = \ell(w)$'dir.

Özellikle $C$ ile $uC$ ancak ve ancak $\ell(u) = 1$ ise, yani $u$ bir basit yansıma ise komşudur. $w$'yi uygularız. $wC$'nin komşuları tam olarak, her basit kök için yalnız bir tane olmak üzere, $\ell$ tane $ws_1C, \dots, ws_\ell C$ odasıdır.

Şimdi $w$'nin bir kelimesini alın. $C$'den $wC$'ye giden her yol bu aynaların her birinden geçmek zorundadır. Kelime en kısa bir kelime ise yalnızca $\ell(w)$ adım vardır. Demek ki galeri bu aynaların her birinden bir kez geçer ve başka hiçbir aynadan geçmez (@fig:wgrp-gallery).

::: figure fig:wgrp-gallery {fig=a9-wgrp-gallery width=1}
$A_2$'de $C$'den $s_1s_2C$'ye iki galeri. (a) En kısa kelime olan $s_1s_2$, her birinden bir kez olmak üzere, iki aynadan geçer. (b) $s_2s_1s_2s_1$ kelimesinin çarpımı aynıdır ve dört geçişi vardır. $\alpha_2$'nin kalın çizilen aynasından ilk ve son adımda geçer. Bunlar, @ex:wgrp-shorten örneğinin attığı iki harftir.
:::

## Her yörüngeden tek bir nokta

Şimdi $W$'nin $E$'nin tamamı üzerinde etki etmesine izin veririz. Kapalı temel oda şu kümedir:
$$ \overline{C} = \{v \in E : (v, \alpha_i) \geq 0 \text{ şunların her biri için: } 1 \leq i \leq \ell\} . $$ {#eq:wgrp-closed-chamber}

::: proposition prop:wgrp-fundamental-domain (Kapalı oda ve yörüngeler) {lean="none: needs Weyl chambers, which Mathlib does not have"}
$W$'nin $E$'deki her yörüngesi $\overline{C}$ ile tam olarak bir noktada kesişir.
:::

::: proof
*En az bir nokta.* $v \in E$ ve $\gamma \in C$ olsun. $(wv, \gamma)$ olabildiğince büyük olacak biçimde bir $w \in W$ seçin. @eq:wgrp-largest eşitsizliğindeki gibi her $i$ için $\langle wv, \alpha_i\rangle \geq 0$'dır. Demek ki $wv \in \overline{C}$'dir.

*En çok bir nokta.* Biraz daha fazlasını ispatlarız. $v, v' \in \overline{C}$ ve $wv = v'$ olsun. $v = v'$ olduğunu ve $w$'nin, $v$'yi sabit bırakan basit yansımaların bir çarpımı olduğunu ileri süreriz. $\ell(w)$ üzerinden tümevarım kullanırız. $\ell(w) = 0$ ise $w = e$ boş çarpımdır ve $v = v'$'dür. $\ell(w) > 0$ olsun ve $s_i$, $w$'nin en kısa bir kelimesinin son harfi olsun. O zaman $\ell(ws_i) < \ell(w)$'dir, dolayısıyla $w\alpha_i$ negatiftir. $v \in \overline{C}$ ve $v' \in \overline{C}$ olduğundan
$$ 0 \leq (v, \alpha_i) = (wv, w\alpha_i) = (v', w\alpha_i) \leq 0 . $$ {#eq:wgrp-squeeze}
Demek ki $(v, \alpha_i) = 0$ ve $s_iv = v$'dir. Demek ki $(ws_i)v = v'$'dür ve $ws_i$, $w$'den daha kısadır. Tümevarımla $v = v'$'dür ve $ws_i$, $v$'yi sabit bırakan basit yansımaların bir çarpımıdır. Demek ki $w = (ws_i)s_i$ de böyle bir çarpımdır.
:::

::: proposition prop:wgrp-stabilizer (Sabitleyenler) {lean="none: needs Weyl chambers and the generation by simple reflections; Mathlib has neither"}
$v \in \overline{C}$ olsun. $v$'nin $W$'deki [[stabilizer|sabitleyeni]]ni, $(v, \alpha_i) = 0$ olan $s_i$ basit yansımaları üretir.
:::

::: proof
Bu $s_i$'ler $v$'yi sabit bırakır. Tersine, $wv = v$ ise son ispattaki iddia, $v' = v$ ile, $w$'nin, $v$'yi sabit bırakan basit yansımaların bir çarpımı olduğunu söyler. Bir $s_i$ basit yansıması ancak ve ancak $(v, \alpha_i) = 0$ ise $v$'yi sabit bırakır.
:::

::: example ex:wgrp-sorting (Sıralama)
$A_n$ için kapalı oda $v_1 \geq v_2 \geq \dots \geq v_{n+1}$ olan vektörlerden oluşur ve $W$ koordinatları permüte eder. Demek ki $v$'nin yörüngesinin $\overline{C}$'deki noktası, sıralanmış vektördür. Bu nokta biriciktir, ama $v$'nin eşit koordinatları olduğunda $v$'yi sıralayan bir permütasyon biricik değildir. $v = (3, 3, 1, -7)$'nin sabitleyeni $\{e, (1\ 2)\}$'dir; onu, komşuların $v$'yi sabit bırakan biricik yer değiştirmesi üretir. Yörüngenin $24/2 = 12$ noktası vardır.
:::

$\overline{C}$'deki noktayı uygulamada nasıl buluruz? $(v, \alpha_i) < 0$ olan bir basit kök arayın ve $v$'nin yerine $s_iv$'yi koyun. Böyle bir kök kalmayıncaya kadar bunu yineleyin. $\gamma \in C$ için her adım $(v, \gamma)$'yı büyütür ve yörünge sonludur, dolayısıyla bu durur.

::: example ex:wgrp-descent ($B_3$'ün kapalı odasına)
Burada $s_1$ ve $s_2$ komşu koordinatların yerlerini, $s_3$ ise sonuncunun işaretini değiştirir. $v = (1, -3, 2)$'den başlar ve $s_2, s_1, s_3, s_2, s_1$'i bu sırayla kullanırız:
$$ (1, -3, 2) \to (1, 2, -3) \to (2, 1, -3) \to (2, 1, 3) \to (2, 3, 1) \to (3, 2, 1) . $$
İlk yansıma önce etki eder, dolayısıyla kelimenin son harfidir: $w = s_1s_2s_3s_1s_2$ ile $wv = (3, 2, 1)$'dir.

$\ell(w)$'yi bu kelime olmadan buluruz. $wv$ noktası $C$'dedir. Demek ki bir $\beta$ pozitif kökü için $w\beta$ kökü ancak ve ancak $(wv, w\beta) = (v, \beta)$ negatif ise negatiftir. Demek ki $\operatorname{Inv}(w)$, $(1, -3, 2)$ ile iç çarpımı negatif olan pozitif köklerden oluşur. Bunlar $\varepsilon_1 - \varepsilon_3$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_2$, $\varepsilon_1 + \varepsilon_2$ ve $\varepsilon_2 + \varepsilon_3$'tür. Demek ki $\ell(w) = 5$'tir ve kelimemiz en kısa bir kelimedir.
:::

$v \in C$ ise hiçbir basit yansıma $v$'yi sabit bırakmaz. Demek ki sabitleyen $\{e\}$'dir ve yörünge-sabitleyen teoremine göre (@thm:act-orbit-stabilizer) yörüngenin $\lvert W\rvert$ noktası vardır. Her $j$ için $\langle v, \alpha_j\rangle = 1$ olan vektör bu türdendir. Bir aynanın üzerindeki bir nokta için yörünge, @ex:wgrp-orbit-a2 örneğindeki gibi, daha küçüktür.

@fig:wgrp-permutohedron, @fig:wgrp-length-a3 içindeki resmin, aynı $24$ köşe ve $36$ ayrıtla, uzaydaki bir resmidir. Bölüm 11'de $\overline{C}$'nin, $\langle v, \alpha_i\rangle$ değerleri tam sayı olan noktaları modülleri etiketleyecektir.

::: figure fig:wgrp-permutohedron {fig=a9-wgrp-permutohedron width=0.6}
$\alpha_1 = \varepsilon_2 - \varepsilon_3$, $\alpha_2 = \varepsilon_1 - \varepsilon_2$, $\alpha_3 = \varepsilon_2 + \varepsilon_3$ olmak üzere, $D_3$'ün koordinatlarında $\gamma = (2, 1, 0)$'ın $W(A_3)$ altındaki yörüngesi. $24$ nokta, $8$ altıgeni ve $6$ karesi olan bir kesik sekizyüzlünün köşeleridir. Ayrıtları $w\gamma$ ile $ws_i\gamma$'yı birleştirir. $\gamma$'daki üç ayrıt renkli, arkadaki ayrıtlar kesikli çizilmiştir.
:::

::: check chk:wgrp-chambers
1. @fig:wgrp-b2-chambers içindeki resimde $s_1s_2C$ odasının iki komşusunu bulun. $s_1(s_1s_2C)$ hangi odadır?
2. $(-1, 4, -2)$'nin yörüngesinin $B_3$'ün kapalı odasındaki noktasını bulun.
3. $(2, 0, 0)$'ın $W(B_3)$'teki sabitleyenini, mertebesini ve yörüngenin büyüklüğünü bulun.
:::
