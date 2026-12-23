---
title: "İnce üçgenler"
source: content/G8-riemannian-geometry/08-cartan-hadamard-theorem/04-chad-thin.md
source_hash: "927234f5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kosinüs eşitsizliği tek bir kenarı düzlemle karşılaştırır. Bir sonraki teorem bir üçgenin bütün kirişlerini karşılaştırır. $H$ Hadamard manifoldunun üç $x, y, z$ noktası için bir *karşılaştırma üçgeni*, düzlemde aynı üç kenarı olan bir $\bar{x}, \bar{y}, \bar{z}$ üçgenidir. Düzlemin bir izometrisi farkıyla biriciktir. $xy$ kenarı üzerindeki bir $a$ noktasının *karşılaştırma noktası*, $\bar{x}\bar{y}$ doğru parçası üzerinde $|\bar{x} - \bar{a}| = d(x, a)$ olan $\bar{a}$'dır.

::: theorem thm:chad-cat0 (Üçgenler incedir)
1. $p \in H$ olsun ve $c \colon [0, 1] \to H$, uzunluğu $L$ olan bir jeodezik olsun. O zaman $t \in [0, 1]$ için
$$ d(p, c(t))^2 \le (1 - t) \, d(p, c(0))^2 + t \, d(p, c(1))^2 - t(1 - t) L^2 . $$ {#eq:chad-cat0}
2. $a, b$, $x, y, z$ üçgeninin kenarları üzerinde, karşılaştırma noktaları $\bar{a}, \bar{b}$ olan noktalar olsun. O zaman $d(a, b) \le |\bar{a} - \bar{b}|$'dir.
:::

::: proof
1 için, $h(t) = d(p, c(t))^2 - L^2 t^2$ olsun. @prop:chad-convex, 1 gereğince $h'' \ge 2L^2 - 2L^2 = 0$'dır. Dolayısıyla $h(t) \le (1 - t)h(0) + t h(1)$'dir ve iddia budur. Düzlemde $h'' = 0$'dır ve eşitlik vardır.

2 için, $a$ ve $b$ aynı kenar üzerindeyse iki uzaklık eşittir. Değilse $a$, $xy$ üzerinde ve $b$, $xz$ üzerinde, $x$'ten $z$'ye yolun $t$ oranında olsun. Önce 1'de $p = z$ ve $xy$ kenarını alın. Düzlemde sağ tarafta aynı sayılarla eşitlik vardır, dolayısıyla $d(z, a) \le |\bar{z} - \bar{a}|$'dır. Şimdi $p = a$ ve $xz$ kenarını alın:
$$ d(a, b)^2 \le (1 - t) \, d(a, x)^2 + t \, d(a, z)^2 - t(1 - t) \, d(x, z)^2 . $$
Burada $d(a, x) = |\bar{a} - \bar{x}|$ ve $d(a, z) \le |\bar{a} - \bar{z}|$'dir. Dolayısıyla sağ taraf en çok $|\bar{a} - \bar{b}|^2$'dir.
:::

@fig:chad-triangle içindeki iki kiriş, etkinin büyüklüğünü gösterir.

::: figure fig:chad-triangle {fig=g8-chad-triangle width=1.0}
(a) $\mathbb{H}^2$'de kenarları $d(x, y) = 3$, $d(x, z) = 2.8$ ve $d(y, z) = 3.2$ olan bir üçgen. $a$ noktası $xy$'nin ortasıdır ve $b$, $x$'ten $z$'ye yolun $\frac{3}{5}$'indedir. Kiriş için $d(a, b) = 1.175$'tir. (b) Karşılaştırma üçgeni; burada kirişin uzunluğu $1.759$'dur. Açı toplamları $74.6°$ ve $180°$'dir.
:::

2\. madde tensörlerden ya da türevlerden değil, yalnızca uzaklıklardan söz eder. Dolayısıyla manifold olmayan uzaylarda da anlamlıdır ve @sec:chad-g17-link kısmı buna geri döner. Küre üzerinde eşitsizlik geçersizdir. Üç dik açısı olan bir üçgende bütün kenarlar $\frac{\pi}{2}$'dir. Bir köşeden karşı kenarın ortasına uzaklık $\frac{\pi}{2}$, karşılaştırma değeri ise $\frac{\sqrt{3}}{2} \cdot \frac{\pi}{2}$'dir.

## Dışbükey bir kümenin en yakın noktası

::: proposition prop:chad-projection (İzdüşüm)
$C \subseteq H$ boş olmayan, kapalı ve dışbükey bir küme olsun. Her $x \in H$ için $C$'de tam olarak bir $\pi_C(x)$ en yakın noktası vardır. Bütün $y \in C$ için
$$ d(x, y)^2 \ge d(x, \pi_C(x))^2 + d(\pi_C(x), y)^2 , $$ {#eq:chad-projection}
ve $\pi_C \colon H \to C$ dönüşümü süreklidir.
:::

::: proof
$H$'nin kapalı yuvarları kompakttır (@thm:hori-hopf-rinow), dolayısıyla $x$'in $C$'de bir $q$ en yakın noktası vardır. $y \in C$ olsun ve $c$, $q$'dan $y$'ye giden jeodezik olsun. $C$'nin içindedir, dolayısıyla @eq:chad-cat0 gereğince
$$ d(x, q)^2 \le d(x, c(t))^2 \le (1 - t) \, d(x, q)^2 + t \, d(x, y)^2 - t(1 - t) \, d(q, y)^2 . $$
$(1 - t) d(x, q)^2$'yi çıkarın, $t$'ye bölün ve $t \to 0$ alın. Bu, $q$ için @eq:chad-projection eşitsizliğidir. $y$ de bir en yakın noktaysa bu, $d(q, y) = 0$ verir.

Süreklilik için $x_i \to x$ ve $q_i = \pi_C(x_i)$ olsun. O zaman $d(x_i, q_i) \le d(x_i, q)$'dur, dolayısıyla $q_i$ dizisi sınırlıdır. Yakınsak bir alt dizinin $q'$ limiti $C$'dedir ve $d(x, q') \le d(x, q)$'dur, dolayısıyla $q' = q$'dur. Demek ki $q_i \to q$'dur.
:::

Küre üzerinde biriciklik geçersizdir: ekvatorun her noktası kuzey kutbuna bir en yakın noktadır. @exr:chad-projection, $H$'de daha fazlasını gösterir: $\pi_C$ dönüşümü uzaklıkları artırmaz.

::: check chk:chad-thin
1. @thm:chad-cat0 teoreminin 2\. maddesinin ispatı 1\. maddeyi iki kez nerede kullanır?
2. $\mathbb{R}^n$'nin hangi üçgenleri için @thm:chad-cat0 teoreminin 2\. maddesinde eşitlik vardır?
3. $C$, $\mathbb{H}^2$'nin bir jeodeziğinin görüntüsü olsun. $\pi_C(x)$'te $C$ ile $x \notin C$'ye giden jeodezik arasındaki açı nedir?
:::
