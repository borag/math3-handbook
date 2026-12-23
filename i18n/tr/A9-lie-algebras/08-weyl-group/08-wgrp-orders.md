---
title: "Mertebeler ve Coxeter sayısı"
source: content/A9-lie-algebras/08-weyl-group/08-wgrp-orders.md
source_hash: "2bb00a24"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Klasik tipler için $W$'nin mertebesini biliyoruz. Şimdi onu her kök sistemi için, büyükleri için de, hesaplarız.

## Bir alt gruplar zincirinden mertebe

$0 \leq k \leq \ell$ için $W_k$, $W$'nin $s_1, \dots, s_k$'nin ürettiği alt grubu olsun. Demek ki $W_0 = \{e\}$ ve $W_\ell = W$'dir. $\alpha_1, \dots, \alpha_k$'nin $E_k$ germesindeki kökler, $E_k$'de tabanı bu olan bir kök sistemi oluşturur: $\Delta$ için (B2), katsayılarının aynı işaretli tam sayılar olduğunu söyler. @thm:wgrp-generated gereğince bunun Weyl grubunu $s_1, \dots, s_k$ üretir. Demek ki $W_k$, $E_k$'ye ortogonal vektörler üzerinde birim dönüşümle genişletilmiş olarak, bu Weyl grubudur.

$k \geq 1$ olsun ve $v \in E_k$, $\langle v, \alpha_k\rangle = 1$ ve $j < k$ için $\langle v, \alpha_j\rangle = 0$ olan vektör olsun. Bu, $W_k$'nin kapalı temel odasındadır. @prop:wgrp-stabilizer gereğince $W_k$'deki sabitleyenini $s_1, \dots, s_{k-1}$ üretir, dolayısıyla sabitleyen $W_{k-1}$'dir. Yörünge-sabitleyen teoremine göre (@thm:act-orbit-stabilizer)
$$ \lvert W_k\rvert = \lvert W_kv\rvert \cdot \lvert W_{k-1}\rvert . $$ {#eq:wgrp-chain}

::: algorithm alg:wgrp-order (Weyl grubunun mertebesi)
Girdi: $a_{ij} = \langle\alpha_i, \alpha_j\rangle$ tam sayıları. Çıktı: $\lvert W\rvert$.

1. $k = \ell, \ell - 1, \dots, 1$ için $p_k = 1$ ve $j \neq k$ için $p_j = 0$ olan noktayı alın. $s_1, \dots, s_k$ altındaki yörüngesini @alg:wgrp-orbit ile bulun.
2. $\ell$ yörüngenin büyüklüklerinin çarpımını döndürün.
:::

Algoritmanın noktası için $j > k$ olduğunda da $p_j = 0$'dır, dolayısıyla bu nokta $v$'den, $E_k$'ye ortogonal bir vektör kadar farklı olabilir. $W_k$ grubu bu farkı sabit bırakır, dolayısıyla yörüngelerin büyüklüğü aynıdır.

```go file=examples/A9/weyl/weyl.go region=chain
for k := len(a); k > 0; k-- {
    p := make([]int, len(a))
    p[k-1] = 1
    orbit, _ := Orbit(a, p, k)
    sizes = append(sizes, len(orbit))
}
```

::: example ex:wgrp-chain-d4 ($D_4$ için zincir)
Basit kökler $\varepsilon_1 - \varepsilon_2$, $\varepsilon_2 - \varepsilon_3$, $\varepsilon_3 - \varepsilon_4$ ve $\varepsilon_3 + \varepsilon_4$'tür. $k = 4$ için nokta $v = \tfrac12(1, 1, 1, 1)$'dir. İlk üç basit köke ortogonaldir ve $\langle v, \alpha_4\rangle = 1$'dir. $W(D_4)$'ün elemanları koordinatları permüte eder ve çift sayıda işareti değiştirir. Demek ki yörünge, eksi işaretlerinin sayısı çift olan $\tfrac12(\pm1, \pm1, \pm1, \pm1)$ vektörlerinden oluşur. Bunlar $1 + 6 + 1 = 8$ tanedir.

İlk üç basit yansıma komşu koordinatların yerlerini değiştirir, dolayısıyla $W_3$, $W_2$ ve $W_1$; $S_4$, $S_3$ ve $S_2$'dir. $k = 3$ için $(0, 0, 0, -1)$ noktasını alabiliriz ve yörüngesinin $4$ noktası vardır. $k = 2$ ve $k = 1$ için yörüngelerin aynı biçimde $3$ ve $2$ noktası vardır. Demek ki $\lvert W(D_4)\rvert = 8 \cdot 4 \cdot 3 \cdot 2 = 192$'dir. Bu, @prop:wgrp-classical önermesinden gelen $2^3 \cdot 4!$ ile uyuşur.
:::

## İstisnai tipler

Bölüm 9, $F_4$, $E_6$, $E_7$ ve $E_8$'i kurar. Bu kısım için yalnızca basit kökleri, veri olarak gerekir:

- $\mathbb{R}^4$'te $F_4$: $\varepsilon_2 - \varepsilon_3$, $\varepsilon_3 - \varepsilon_4$, $\varepsilon_4$, $\tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \varepsilon_4)$;
- $\mathbb{R}^8$'de $E_8$: $\alpha_1 = \tfrac12(\varepsilon_1 - \varepsilon_2 - \varepsilon_3 - \dots - \varepsilon_7 + \varepsilon_8)$, $\alpha_2 = \varepsilon_1 + \varepsilon_2$ ve $3 \leq i \leq 8$ için $\alpha_i = \varepsilon_{i-1} - \varepsilon_{i-2}$;
- $E_7$ ve $E_6$: $E_8$'in ilk yedi ve ilk altı basit kökü.

Bu vektörlerin $\langle\alpha_i, \alpha_j\rangle$ sayıları tam sayıdır. Programımız, yeni bir şey çıkmayıncaya kadar basit yansımaları uygular. $48$, $72$, $126$ ve $240$ vektör bulur ve her vektörün katsayıları aynı işaretlidir.

Bu, tabanları bunlar olan kök sistemlerimiz olduğunu bilmek için yeter. $\Phi$ kümesindeki her $w\alpha_i$ vektörü, $\Delta$'nın tam sayı katsayılı bir bileşimidir. @eq:wgrp-conjugate hesabı yalnızca $w$'nin iç çarpımı koruduğunu kullanır. Demek ki $w\alpha_i$'ye göre yansıma, $\Phi$'yi koruyan $ws_iw^{-1}$'dir. Bu, (R1) ve (R3)'ü verir. $\langle w\alpha_i, w'\alpha_j\rangle = \langle w'^{-1}w\alpha_i, \alpha_j\rangle$ sayısı bir tam sayıdır ve bu, (R4)'tür. $\Phi$'nin her elemanı $w\alpha_i$ olduğundan ve $w^{-1}$'i uygulayabildiğimizden (R2) için bir basit kökü ele almak yeter. $\alpha_i$ ve $c\alpha_i = w\alpha_j$'nin ikisi de $\Phi$'de ise $c$ bir tam sayıdır; $w^{-1}\alpha_i = \tfrac1c\alpha_j$ olduğundan $1/c$ de öyledir. Demek ki $c = \pm1$'dir ve (R2) çıkar.

Şimdi @alg:wgrp-order mertebeleri verir. $E_8$ için sekiz yörüngenin büyüklükleri $240, 56, 27, 16, 10, 3, 2, 2$'dir ve çarpımları $696729600$'dür. $F_4$ için büyüklükler $24, 8, 3, 2$, çarpımları $1152$'dir. Tablo, mertebeleri, pozitif köklerin $N$ sayısıyla ve birazdan tanımlayacağımız bir $h_W$ sayısıyla birlikte toplar.

| Tip | $N$ | $\lvert W\rvert$ | $h_W$ |
| --- | --- | --- | --- |
| $A_1$, $A_2$, $A_3$, $A_4$ | $1$, $3$, $6$, $10$ | $2$, $6$, $24$, $120$ | $2$, $3$, $4$, $5$ |
| $B_2$, $B_3$, $B_4$ | $4$, $9$, $16$ | $8$, $48$, $384$ | $4$, $6$, $8$ |
| $D_4$, $D_5$ | $12$, $20$ | $192$, $1920$ | $6$, $8$ |
| $G_2$ | $6$ | $12$ | $6$ |
| $F_4$ | $24$ | $1152$ | $12$ |
| $E_6$ | $36$ | $51840$ | $12$ |
| $E_7$ | $63$ | $2903040$ | $18$ |
| $E_8$ | $120$ | $696729600$ | $30$ |

## Bütün basit yansımaların çarpımı

::: definition def:wgrp-coxeter-number (Coxeter sayısı)
$\Phi$, tabanı $\alpha_1, \dots, \alpha_\ell$ olan indirgenemez bir kök sistemi olsun. $W$'nin $c = s_1s_2\cdots s_\ell$ elemanının $h_W$ mertebesine, $\Phi$ **kök sisteminin Coxeter sayısı** (Coxeter number of a root system) denir.
:::

::: lean def:wgrp-coxeter-number
:::

$A_2$'de $c = s_1s_2$ elemanı $120^\circ$ açılı bir dönmedir, dolayısıyla $h_W = 3$'tür (@fig:wgrp-coxeter-element-a2).

::: figure fig:wgrp-coxeter-element-a2 {fig=a9-wgrp-coxeter-element-a2 width=0.55}
$W(A_2)$'nin $c = s_1s_2$ elemanı. $\alpha_2$'nin aynası $v$'yi gri çizilen $s_2v$'ye, $\alpha_1$'in aynası $s_2v$'yi $cv$'ye gönderir. Bu, $120^\circ$'lik bir dönmedir. $cv$ ve $c^2v$'den geçen üç dönmeden sonra yeniden $v$'deyiz.
:::

$h_W$ seçimlerimize bağlı mıdır? Tanım bir taban ve elemanlarının bir sırasını kullanır.

- *Taban.* @thm:wgrp-regular gereğince öteki her taban, $u \in W$ olmak üzere $u\Delta$'dır. Yansımaları $us_iu^{-1}$'dir ve tabanı aynı biçimde numaralarsak çarpımları $ucu^{-1}$'dir. Bunun mertebesi $c$'ninkiyle aynıdır.
- *Basit yansımaların sırası.* İlk çarpanı sona taşımak, $c$'nin bir eşleniği olan $s_2\cdots s_\ell s_1 = s_1cs_1$'i verir. Ters sıra $c^{-1}$'i verir. Demek ki bu değişikliklerin önemi yoktur. Öteki bütün sıralar için bir sonraki teoremi kullanırız.

::: theorem thm:wgrp-coxeter-conjugate (Bütün basit yansımaların çarpımları, ispatsız) {lean="none: Mathlib has no Coxeter elements, and the book gives no proof"}
$\Delta$, bir $\Phi$ kök sisteminin bir tabanı olsun. $\Delta$'nın bütün basit yansımalarının, her biri bir kez kullanılarak ve herhangi iki sırada alınan herhangi iki çarpımı $W$'de eşleniktir. Bir ispat [@humphreys1990, Önerme 3.16] içindedir; ayrıca bkz. [@armstrong2009, Lemma 2.6.2].
:::

Demek ki $h_W$ yalnızca $\Phi$'ye bağlıdır. Testimiz, rankı en çok $8$ olan her indirgenemez tipte çarpanların yirmi rastgele sırası için mertebeyi hesaplar ve başka bir değer bulmaz.

::: proposition prop:wgrp-coxeter-table (Coxeter sayıları) {lean="none: a computation of the Coxeter numbers of all types; Mathlib does not construct the root systems of each type"}
Aşağıdaki tiplerin indirgenemez kök sistemlerinin Coxeter sayıları şunlardır.

| Tip | $A_n$ | $B_n$, $C_n$ | $D_n$, $n \geq 3$ | $G_2$ | $F_4$ | $E_6$ | $E_7$ | $E_8$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $h_W$ | $n + 1$ | $2n$ | $2n - 2$ | $6$ | $12$ | $12$ | $18$ | $30$ |

Bu tiplerin her birinde $2N = \ell h_W$'dir.
:::

::: proof
@prop:rsys-classical önermesinin tabanlarını kullanırız.

*$A_n$.* Burada $c$, transpozisyonların $(1\ 2)(2\ 3)\cdots(n\ \ n{+}1)$ çarpımıdır ve önce son çarpan etki eder. $i \leq n$ için $i$'yi $i + 1$'e, $n + 1$'i $1$'e gönderir. Demek ki $n + 1$ harfli bir döngüdür ve mertebesi $n + 1$'dir.

*$B_n$ ve $C_n$.* Son çarpan son koordinatın işaretini değiştirir. Demek ki $i < n$ için $c\varepsilon_i = \varepsilon_{i+1}$ ve $c\varepsilon_n = -\varepsilon_1$'dir. $c$'nin kuvvetleri $\varepsilon_1$'i $\varepsilon_2, \dots, \varepsilon_n, -\varepsilon_1, \dots, -\varepsilon_n$'ye, sonra yeniden $\varepsilon_1$'e gönderir. Demek ki mertebe $2n$'dir.

*$D_n$.* $s_{n-1}s_n$ çarpımı son iki koordinatın işaretlerini değiştirir. Demek ki $i < n - 1$ için $c\varepsilon_i = \varepsilon_{i+1}$, $c\varepsilon_{n-1} = -\varepsilon_1$ ve $c\varepsilon_n = -\varepsilon_n$'dir. Önceki gibi, $c$'nin ilk $n - 1$ koordinat üzerindeki mertebesi $2(n - 1)$'dir. Bu çift sayıdır, dolayısıyla $c^{2n-2}\varepsilon_n = \varepsilon_n$'dir ve mertebe $2n - 2$'dir.

*Öteki tipler.* $G_2$'de $s_1s_2$'nin mertebesi $m_{12} = 6$'dır. $F_4$, $E_6$, $E_7$ ve $E_8$ için programımız, hepsi yerine dönünceye kadar $c$'yi basit köklere uygular.

*Eşitlik.* Klasik tiplerde köklerin $2N$ sayısı $n(n + 1)$, $2n^2$ ve $2n(n - 1)$'dir. Ötekiler için $12 = 2 \cdot 6$, $48 = 4 \cdot 12$, $72 = 6 \cdot 12$, $126 = 7 \cdot 18$ ve $240 = 8 \cdot 30$'dur.
:::

Bölüm 9 bu tip listesinin tam olduğunu ispatlar. Demek ki eşitlik her indirgenemez kök sistemi için geçerlidir. Liste olmadan, $c$'nin özdeğerleriyle yapılan bir ispat da vardır.

::: theorem thm:wgrp-coxeter-roots (Kökler ve Coxeter sayısı, ispatsız) {lean="none: Mathlib has no Coxeter numbers, and the book gives no proof"}
$\Phi$, rankı $\ell$ olan ve $N$ pozitif kökü olan indirgenemez bir kök sistemi olsun. O zaman $2N = \ell h_W$'dir. Steinberg, bütün tipleri bir arada ele alan bir ispat verdi [@steinberg1959]. Coxeter'in $c$'nin özdeğerleri hakkındaki teoreminden kısa bir türetme [@armstrong2009, Kısım 2.7] içindedir; orada Coxeter'in teoremi ispatsız ifade edilir.
:::

İndirgenemez sözcüğü gereklidir. $A_1 \times A_2$'de $s_1s_2s_3$ elemanının mertebesi $6$'dır, ama $2N = 8$ ve $\ell = 3$'tür.

Chevalley'in, $W$ altında değişmeyen polinomlar hakkındaki teoremine göre $W$'nin mertebesi aynı zamanda $E$ üzerindeki $\ell$ polinomun derecelerinin çarpımıdır. $A_2$ için dereceler $2$ ve $3$'tür. Bunu kullanmayız. Çarpım formülü [@humphreys1990, Kısım 3.9] içindedir.

::: check chk:wgrp-orders
1. $A_3$ için @alg:wgrp-order algoritmasındaki yörüngelerin büyüklüklerini elle hesaplayın ve $24$ mertebesini kontrol edin.
2. Rankı $7$ olan bir kök sistemi indirgenemezdir ve Coxeter sayısı $18$'dir. Kaç kökü vardır?
3. $B_2$'de $c = s_1s_2$'yi ve bütün kuvvetlerini hesaplayın. Bunlardan hangisi $w_0$'dır?
:::
