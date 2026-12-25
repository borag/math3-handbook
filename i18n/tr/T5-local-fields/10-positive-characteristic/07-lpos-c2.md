---
title: "Yeterince değişken"
source: content/T5-local-fields/10-positive-characteristic/07-lpos-c2.md
source_hash: "f55fd0b5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki bilinmeyenli homojen bir doğrusal denklemin her cisim üzerinde aşikâr olmayan bir çözümü vardır. Derecesi daha yüksek olan denklemler için de bilinmeyenlerin sayısı yardım eder, ama kaç tanesinin yeterli olduğu cisme bağlıdır. $\mathbb{R}$ üzerinde $x_1^2 + \dots + x_n^2 = 0$ için hiçbir sayı yeterli değildir. Bu kısımda sonlu cisimlere az değişkenin yettiğini, $\mathbb{F}_q((t))$'ye ise yalnızca biraz fazlasının gerektiğini gösteriyoruz.

Derecesi $d \geq 1$ olan bir *form*, bu dereceden homojen bir polinomdur. Her formun $(0, \dots, 0)$ sıfırı vardır ve başka her sıfıra aşikâr olmayan diyoruz.

::: definition def:lpos-cr ($C_r$ özelliği)
$r \geq 0$ bir tam sayı olsun. Her $d \geq 1$ için, $k$ üzerinde derecesi $d$ olan ve $d^r$'den çok değişkeni olan her formun $k$'de aşikâr olmayan bir sıfırı varsa $k$ cismine bir **$C_r$ cismi** ($C_r$ field) denir.
:::

::: lean def:lpos-cr
:::

$r = 0$ için bu, iki değişkenli her formun aşikâr olmayan bir sıfırı olduğunu söyler ve bu, tam olarak cebirsel kapalı cisimler için geçerlidir. $C_r$ özelliği olan bir cismin $C_{r + 1}$ özelliği de vardır.

## Sonlu cisimler

::: theorem thm:lpos-chevalley-warning (Chevalley-Warning teoremi)
$f_1, \dots, f_m \in \mathbb{F}_q[x_1, \dots, x_n]$, dereceleri en çok $d_1, \dots, d_m$ olan polinomlar ve $d_1 + \dots + d_m < n$ olsun. O zaman $\mathbb{F}_q^n$'deki ortak sıfırların sayısı $p$'ye bölünür.
:::

::: proof
Önce $0^0 = 1$ ile, $0 \leq a < q - 1$ için $s_a = \sum_{x \in \mathbb{F}_q} x^a$'yı hesaplıyoruz. $a = 0$ için bu $q = 0$'dır. $a > 0$ için $g$, $\mathbb{F}_q^\times$ devirli grubunun bir üreteci olsun. O zaman $g^a \neq 1$'dir. $g$ ile çarpma $\mathbb{F}_q$'yu permüte eder, dolayısıyla $s_a = g^as_a$ ve $s_a = 0$'dır.

Şimdi şu polinomu göz önüne alıyoruz:
$$ N(x) = \prod_{i = 1}^m \bigl( 1 - f_i(x)^{q - 1} \bigr) . $$ {#eq:lpos-indicator}
$y \in \mathbb{F}_q$ için $y^{q - 1}$ kuvveti $y \neq 0$ ise $1$, $y = 0$ ise $0$'dır. Demek ki $N(x)$ her ortak sıfırda $1$, başka her noktada $0$'dır. $N(x)$'in bütün $x \in \mathbb{F}_q^n$ üzerinden toplamı, $p$ modülünde ortak sıfırların sayısıdır.

$N(x)$'in derecesi en çok $(q - 1)(d_1 + \dots + d_m) < (q - 1)n$'dir. Demek ki $N(x)$'in her $x_1^{a_1} \cdots x_n^{a_n}$ tek terimlisinde bir $a_j$ üssü $q - 1$'den küçüktür. Tek terimlinin $\mathbb{F}_q^n$ üzerinden toplamı $s_{a_1} \cdots s_{a_n}$ çarpımıdır ve $s_{a_j}$ çarpanı $0$'dır. Demek ki bütün toplam $0$'dır.
:::

::: lean thm:lpos-chevalley-warning
:::

Bu, **Chevalley-Warning teoremi**dir (Chevalley-Warning theorem). Onu çoğunlukla formlar için kullanıyoruz.

::: corollary cor:lpos-common-zero (Sonlu bir cisim üzerindeki formlar) {lean="none: this library has the statement only for one form, not for a system of forms"}
$f_1, \dots, f_m$, $\mathbb{F}_q$ üzerinde formlarsa ve derecelerinin toplamı değişken sayısından küçükse aşikâr olmayan ortak bir sıfırları vardır. Özel olarak $\mathbb{F}_q$ bir $C_1$ cismidir.
:::

::: proof
$0$ noktası bir ortak sıfırdır ve ortak sıfırların sayısı $p \geq 2$'ye bölünür.
:::

Demek ki $\mathbb{F}_q$ üzerinde üç değişkenli her kuadratik formun aşikâr olmayan bir sıfırı vardır. Değişken sayısı daha küçük olamaz: $\mathbb{F}_{q^d}$'nin $\mathbb{F}_q$ üzerindeki normu, $d$ değişkenli, derecesi $d$ olan ve yalnızca aşikâr sıfırı olan bir formdur (@exr:lpos-warning).

## Sonlu bir cisim üzerindeki Laurent serileri

::: theorem thm:lpos-lang (Laurent serileri için Lang teoremi) {lean="none: Mathlib has the Chevalley-Warning theorem, but not Lang's theorem for Laurent series fields"}
$K = \mathbb{F}_q((t))$ bir $C_2$ cismidir: $K$ üzerinde $n > d^2$ değişkenli, derecesi $d$ olan her formun $K$'de aşikâr olmayan bir sıfırı vardır.
:::

::: proof
$f(x_1, \dots, x_n)$ form olsun. Katsayıları $\mathcal{O} = \mathbb{F}_q[[t]]$'de olsun diye onu $t$'nin bir kuvvetiyle çarpıyoruz. $f$'nin her $m \geq 1$ için $t^m$ modülünde bir ilkel sıfırı olduğunu gösteriyoruz. O zaman @prop:lhen-compactness önermesinin 2. maddesi gereğince $f$'nin $K$'de aşikâr olmayan bir sıfırı vardır.

$N \geq 0$, daha sonra seçeceğimiz bir tam sayı olsun. $t$'ye göre derecesi en çok $N$ olan polinomlar arasında bir sıfır arıyoruz:
$$ x_i = x_{i0} + x_{i1}t + \dots + x_{iN}t^N \qquad (1 \leq i \leq n) , $$ {#eq:lpos-unknown-digits}
burada $n(N + 1)$ bilinmeyen $x_{ij} \in \mathbb{F}_q$ basamağı vardır. Bunu $f$'ye koyuyor ve $t$'nin kuvvetlerine göre sıralıyoruz. Bu şunu verir:
$$ f(x) = F_0 + F_1t + F_2t^2 + \cdots , $$
burada her $F_\ell$, $0$ ya da basamakların, katsayıları $\mathbb{F}_q$'da ve derecesi $d$ olan bir formudur. $M = dN + m$ olsun. Şu geçerliyse @cor:lpos-common-zero gereğince $M$ tane $F_0, \dots, F_{M - 1}$ formunun aşikâr olmayan ortak bir sıfırı vardır:
$$ d(dN + m) < n(N + 1) . $$ {#eq:lpos-count-unknowns}
$n > d^2$ olduğundan bu, yeterince büyük bütün $N$'ler için geçerlidir. Böyle bir $N$'yi ve böyle bir sıfırı sabit tutuyoruz. Bu, $f(x) \equiv 0 \pmod{t^M}$ olan bir $x \neq 0$ vektörü verir.

$t^s$, bütün $x_i$'leri bölen en büyük $t$ kuvveti olsun. O zaman $s \leq N$'dir, çünkü bir $x_i$, derecesi en çok $N$ olan sıfırdan farklı bir polinomdur. $y = t^{-s}x$ vektörü ilkeldir ve $f(y) = t^{-ds}f(x)$, $t^{M - ds}$'ye bölünür. Burada $M - ds \geq M - dN = m$'dir. Demek ki $y$, $t^m$ modülünde bir ilkel sıfırdır.
:::

İspat, bilinmeyenlerin ve denklemlerin bir sayımıdır. @fig:lpos-lang içinde bu sayım bir resimdir.

::: example ex:lpos-lang-count (Beş değişken ve dört değişken)
$d = 2$ ve $m = 5$ olsun. $n = 5$ için @eq:lpos-count-unknowns eşitsizliği $4N + 10 < 5N + 5$'tir. $N \geq 6$ için geçerlidir. Demek ki $35$ basamak $17$ kuadratik denklemi sağlar ve $2 \cdot 17 = 34 < 35$'tir. $n = 4$ için eşitsizlik $4N + 10 < 4N + 4$'tür ve her $N$ için yanlıştır.
:::

::: figure fig:lpos-lang {fig=t5-lpos-lang width=0.85}
Bir kuadratik form ve $m = 5$ için bilinmeyenler ve denklemler. Kesintisiz doğru, denklemlerin derecelerinin $2(2N + 5)$ toplamıdır. Daha dik doğru üzerindeki noktalar, beş değişken için $5(N + 1)$ bilinmeyendir. Bunlar kesintisiz doğruyu $N = 6$'da geçer. Dört değişken için olan içi boş noktaların eğimi kesintisiz doğrununkidir ve onun altında kalırlar.
:::

$n = d^2$ için bu, yöntemin başarısızlığından fazlasıdır. $d^2$ sınırı keskindir.

::: example ex:lpos-sharp (Dört değişken yeterli değildir)
$q$ tek sayı olsun ve $u \in \mathbb{F}_q^\times$ bir kare olmasın. Şu formun
$$ f(x, y, z, w) = (x^2 - uy^2) + t(z^2 - uw^2) $$
$\mathbb{F}_q((t))$'de yalnızca aşikâr sıfırı vardır. Çünkü $x^2 - uy^2$, $x + y\sqrt u$'nun, dallanmamış kuadratik genişlemeden normudur ve böylece değerlemesi çift sayı ya da $\infty$'dur (@prop:lunr-norm-units). İkinci parçanın değerlemesi tek sayı ya da $\infty$'dur. Böyle iki sayının toplamı yalnızca ikisi de $0$ ise $0$'dır.

Aynı kuruluş, derecesi $d$ olan dallanmamış genişlemenin norm formu ve çarpan olarak $1, \pi, \dots, \pi^{d - 1}$ ile, her yerel cisim ve her $d$ derecesi için işe yarar. $\mathbb{Q}_p$ ve $d = 3$ için bu, @exr:lpos-nine alıştırmasıdır.
:::

::: corollary cor:lpos-five (Beş değişkenli kuadratik formlar) {lean="none: the proof needs Lang's theorem, which Mathlib does not have"}
$\mathbb{F}_q((t))$ üzerinde en az beş değişkenli her kuadratik formun aşikâr olmayan bir sıfırı vardır. Bu, çift sayı olan $q$'yu da kapsar.
:::

Bölüm 11 aynı ifadeyi $\mathbb{Q}_p$ için başka bir yöntemle ispatlar.

## Sayım neden $\mathbb{Q}_p$ için işe yaramaz?

$\mathbb{Z}_p$'nin elemanlarının da basamakları vardır. İspatı neden kopyalayamayız? Bozulan adım, $t$'nin kuvvetlerine göre sıralamadır. $\mathbb{F}_q[[t]]$'de iki seri basamak basamak toplanır, dolayısıyla $F_\ell$ katsayısı, basamakların derecesi $d$ olan bir formudur. $\mathbb{Z}_p$'de eldeler vardır. @thm:lwit-integral gereğince bir toplamın $\ell$ numaralı basamağı, toplananların basamaklarının bir polinomudur, ama derecesi $p^\ell$ olabilir. Demek ki derecelerin toplamı $p$'nin bir kuvveti gibi büyür, oysa bilinmeyenlerin sayısı $N$'ye göre yalnızca doğrusal büyür. O zaman eşitsizlik yeterince büyük bütün $m$'ler için bozulur.

Bu, ispatın işlemediğini gösterir. Teoremin $\mathbb{Q}_p$ için yanlış olduğunu göstermez. Bu soruyu bir sonraki kısım cevaplar.

::: check chk:lpos-c2
1. Chevalley ve Warning'in teoremini $\mathbb{F}_3$ üzerinde $x^2 + y^2 + z^2 = 0$ için, sıfırları sayarak kontrol edin.
2. $10$ değişkenli kübik bir form ve $m = 5$ için @thm:lpos-lang teoreminin ispatında hangi $N$ yeterlidir?
3. $k$ bir $C_1$ cismi ve $\ell/k$, derecesi $d$ olan sonlu bir genişleme olsun. Her $a \in k$'nin $\ell$'den bir norm olduğunu gösterin. İpucu: $N_{\ell/k}(x) - ay^d$ formunun $d + 1$ değişkeni vardır.
:::
