---
title: "Bir cisimdeki birim kökler"
source: content/T2-algebraic-number-theory/01-number-fields/07-nfld-roots-of-unity.md
source_hash: "69cca6b1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Rasyonel sayılar iki birim kök içerir: $1$ ve $-1$. $\mathbb{Q}(i)$ cismi dört tane içerir. Kronecker teoremi, bir $K$ sayı cismindeki birim kökleri, evi $1$ olan tam sayılar olarak betimler. Sonluluk teoremi o zaman bunların çok olmadığını söyler.

::: proposition prop:nfld-roots-of-unity (Bir sayı cismindeki birim kökler)
$K$ derecesi $n$ olan bir sayı cismi, $\mu_K$ de $K$'deki bütün birim köklerin kümesi olsun.

1. $\mu_K$, çarpma altında sonlu bir devirli gruptur. $w_K$ mertebesi çift sayıdır.
2. $K$ bir ilkel $m$-inci birim kök içeriyorsa $m$, $w_K$'yi böler ve $\varphi(m)$, $n$'yi böler. Özel olarak $\varphi(w_K)$, $n$'yi böler.
3. $K$'nin gerçek bir gömmesi varsa $\mu_K = \{1, -1\}$ ve $w_K = 2$ olur.
:::

::: proof
1. Birim köklerin çarpımları ve tersleri birim köklerdir, dolayısıyla $\mu_K$ bir gruptur. Bir birim kök bir cebirsel tam sayıdır ve eşleniklerinin mutlak değeri $1$'dir. $B = 1$ ile @thm:nfld-bounded gereğince $\mu_K$ kümesi sonludur. Bir cismin çarpımsal grubunun sonlu bir alt grubu devirlidir (A3, @prop:fab-field-cyclic). Mertebesi $2$ olan $-1$'i içerir, dolayısıyla $w_K$ çift sayıdır.
2. Bir ilkel $m$-inci birim kök, $\mu_K$'nin mertebesi $m$ olan bir elemanıdır, dolayısıyla $m \mid w_K$ olur. $K$'nin, $\mathbb{Q}$ üzerindeki derecesi $\varphi(m)$ olan bir alt cismini üretir (A5, @thm:cycl-irreducible). Kule yasası gereğince bir alt cismin derecesi $n$'yi böler. $\mu_K$'nin bir üreteci bir ilkel $w_K$-inci birim köktür; bu, son iddiayı verir.
3. Gerçek bir gömme birebirdir ve $\mu_K$'yi gerçek birim köklere gönderir. Bunlar $1$ ve $-1$'dir.
:::

::: lean prop:nfld-roots-of-unity
:::

3\. madde gereğince derecesi tek sayı olan bir cisim yalnızca $\pm 1$'i içerir, tümüyle gerçek her cisim de öyledir. 2. madde $w_K$'yi sınırlar, çünkü $\varphi(m)$, $m$ ile birlikte sonsuza ıraksar (@exr:nfld-roots-of-unity). Onun karşıtı geçersizdir: $\varphi(4) = 2$, $\mathbb{Q}(\sqrt 2)$'nin derecesini böler, ama bu cisimde mertebesi $4$ olan bir birim kök yoktur. @exr:nfld-roots-of-unity sonluluğu başka bir yolla, $w_K \leq 2n^2$ sınırıyla ispatlar.

::: example ex:nfld-quadratic-units (Kuadratik cisimler)
$K$ bir kuadratik cisim ve $m = w_K$ olsun. O zaman $\varphi(m)$, $2$'yi böler ve $m$ çift sayıdır. $\varphi(m) \leq 2$ olan çift $m$ sayıları $2$, $4$ ve $6$'dır. $m = 4$ ise $i \in K$ ve $K = \mathbb{Q}(i)$ olur. $m = 6$ ise $\zeta_6 = (1 + \sqrt{-3})/2$, $K$'nin içindedir ve $K = \mathbb{Q}(\sqrt{-3})$ olur. Demek ki şu geçerlidir:
$$ w_K = \begin{cases} 4 & \text{eğer } K = \mathbb{Q}(i), \\ 6 & \text{eğer } K = \mathbb{Q}(\sqrt{-3}), \\ 2 & \text{öteki her kuadratik cisim için.} \end{cases} $$ {#eq:nfld-w-quadratic}
:::

@fig:nfld-roots-of-unity üç durumu gösterir.

::: figure fig:nfld-roots-of-unity {fig=t2-nfld-roots-of-unity width=0.95}
$\mathbb{Q}(i)$, $\mathbb{Q}(\sqrt{-3})$ ve $\mathbb{Q}(\sqrt{-2})$'nin $0$ yakınındaki tam sayıları, birim çemberle birlikte. Çemberin üzerindeki sırasıyla dört, altı ve iki tam sayı, bu cisimlerin birim kökleridir.
:::

Bir sanal kuadratik cisimde $\alpha$'nın iki eşleniğinin mutlak değeri aynıdır. Demek ki birim kökler, birim çember üzerindeki tam sayılardır ve kafese bir bakış onları bulur.

::: example ex:nfld-cyclotomic-w (Siklotomik cisimler)
$m \geq 1$ ve $K = \mathbb{Q}(\zeta_m)$ olsun. O zaman $m$ çift sayı ise $w_K = m$, tek sayı ise $w_K = 2m$ olur. Bunu görmek için $M$ bu sayı olsun. $M$ çift sayıdır ve $K$ bir ilkel $M$-inci birim kök içerir: çift sayı olan $m$ için $\zeta_m$, tek sayı olan $m$ için $-\zeta_m$. Demek ki $M \mid w_K$ olur. $w_K = Mt$ yazın. Önermenin 2. maddesi gereğince $\varphi(Mt)$, $[K : \mathbb{Q}] = \varphi(m) = \varphi(M)$'yi böler. $t \geq 2$ ve çift sayı olan $M$ için $\varphi(Mt) > \varphi(M)$ olur: $p \mid M$ olan bir $p \mid t$ asalı bir $p$ çarpanı verir, tek sayı olan bir $p \nmid M$ asalı ise bir $p - 1 \geq 2$ çarpanı verir. Demek ki $t = 1$ olur.
:::

Demek ki $\mathbb{Q}(\zeta_5)$ on birim kök içerir; bunlar $-\zeta_5$'in kuvvetleridir. Bu, birbirinden farklı çift $m$ ve $m'$ sayıları için $\mathbb{Q}(\zeta_m)$ ve $\mathbb{Q}(\zeta_{m'})$'nün farklı cisimler olduğunu da gösterir.

Birim kökler, $\mathcal{O}_K$'nin eksiksiz betimleyebildiğimiz ilk tersinir elemanlarıdır. $\mathbb{Z}[\sqrt 2]$'de daha fazlası vardır: $1 + \sqrt 2$'nin tersi $\sqrt 2 - 1$'dir ve kuvvetlerinin hepsi birbirinden farklıdır. Bölüm 7 bütün tersinir elemanları betimler ve orada $\mu_K$ cevabın sonlu parçasıdır.

Açılışın istediğini de elde ettik. $\mathbb{Q}(\sqrt{-26})$'nın tam sayıları $a + b\sqrt{-26}$ sayılarıdır ve halkaları, tersinir elemanları $\pm 1$ olan bir kafestir. $y^2 + 26 = x^3$ için bozulan şey tam sayıların seçimi değil, tek türlü çarpanlamadır. Onarım idealleri ve onlardan önce $\mathcal{O}_K$'yi hesaplamanın bir yolunu gerektirir. Bu, Bölüm 2'nin konusudur.

::: check chk:nfld-roots-of-unity
1. Derecesi $4$ olan bir cisimde bir birim kökün hangi mertebeleri olabilir?
2. Derecesi $4$ olan ve $\sqrt{-2}$'yi içeren $\mathbb{Q}(\sqrt[4]{-2})$ cisminde kaç birim kök vardır? Bu cismin $i$'yi de $\sqrt{-3}$'ü de $\zeta_5$'i de içermediğini kullanın.
3. $K = \mathbb{Q}(\zeta_9)$ için $w_K$'yi bulun.
:::
