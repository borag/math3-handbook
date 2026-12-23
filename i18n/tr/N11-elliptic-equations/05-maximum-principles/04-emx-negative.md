---
title: "c negatif olduğunda"
source: content/N11-elliptic-equations/05-maximum-principles/04-emx-negative.md
source_hash: "3022b5a1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Pozitif bir üst çözüm yeter

@ex:emx-sine örneğindeki $\sin x$ fonksiyonu, ilkenin $c < 0$ için nasıl bozulduğunu ve onun nasıl kurtarılacağını da gösterir. Daha kısa bir $(\delta, \pi - \delta)$ aralığı üzerinde bu çözüm uçlara kadar pozitiftir ve ona bölebiliriz.

::: proposition prop:emx-supersolution (Pozitif bir üst çözüm)
$U$ sınırlı olsun ve $L$ diverjans dışı biçimde, sınırlı katsayılı ve düzgün eliptik olsun; $c$'nin işareti ne olursa olsun. $U$ üzerinde $C^2$ sınıfından, $\bar U$ üzerinde sürekli, $\bar U$ üzerinde $w > 0$ ve $U$'da $Lw \ge 0$ olan bir $w$ fonksiyonunun var olduğunu varsayın. $u$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun. $U$'da $Lu \le 0$ ve $\partial U$ üzerinde $u \le 0$ ise $U$'da $u \le 0$'dır.
:::

::: proof
$v = u / w$ olsun, dolayısıyla $u = vw$'dir. Çarpım kuralı ve $A$'nın simetrisi gereğince
$$ \frac{L(vw)}{w} = -\sum_{i,j} a_{ij} \, \partial_{ij} v + \Big( b - \frac2w A \nabla w \Big) \cdot \nabla v + \frac{Lw}{w} \, v . $$ {#eq:emx-quotient}
Sağ taraf, $v$'ye uygulanan bir $\tilde L$ operatörüdür. Son katsayısı $Lw / w$ negatif değildir ve $\tilde L v \le 0$'dır. Sürüklenmesi $U$'nun her kompakt alt kümesi üzerinde sınırlıdır, ama $\partial U$'nun yakınında belki değildir.

$v$'nin $\bar U$ üzerinde bir $M > 0$ maksimumu olduğunu varsayın. $\partial U$ üzerinde $v \le 0$ olduğundan $V = \{ x \in U : v(x) > \frac M2 \}$ açık kümesinin kapanışı $U$'dadır. Orada sürüklenme sınırlıdır. @thm:emx-weak teoreminin 2. maddesi gereğince $M = \max_{\bar V} v \le \max_{\partial V} v_+ = \frac M2$'dir. Bu bir çelişkidir.
:::

Bir resimle: üst çözümün bir $Mw$ katını, $u$'nun grafiğine değene dek indirin (@fig:emx-contact). $u/w$ oranının maksimumu değme noktasındadır. $Mw - u$ farkı orada $0$'dır, dolayısıyla $c$'nin işareti hiçbir rol oynamaz.

::: figure fig:emx-contact {fig=n11-emx-contact width=0.95}
(a) Pozitif bir $w$ fonksiyonunun kesikli çizilmiş $Mw$ katının altında, kesiksiz çizgiyle bir $u$ fonksiyonu. Tek bir noktada birbirlerine değerler. (b) Aynı noktada $M$ maksimumunu alan $u / w$ oranı. Burada $(0, 1)$ üzerinde $w = \cos(2.6 (x - \frac12))$ ve $u = 4 x (1 - x) (\frac12 + x)$'tir, dolayısıyla $x = 0.763$'te $M = 1.179$'dur.
:::

::: example ex:emx-threshold (Bir aralık üzerindeki kesin sınır)
$U = (0, 1)$ üzerinde $Lu = -u'' - \mu u$ olsun. Önermenin sonucu hangi $\mu$ için doğrudur?

$0 < \mu < \pi^2$ olsun. $w = \cos \big( \sqrt\mu \, (x - \frac12) \big)$ fonksiyonu $Lw = 0$'ı sağlar. $[0, 1]$ üzerinde pozitiftir, çünkü $\sqrt\mu \, |x - \frac12| \le \frac12 \sqrt\mu < \frac\pi2$'dir. Demek ki ilke geçerlidir ve $\mu \le 0$ için @thm:emx-weak gereğince geçerlidir. $\mu \ge \pi^2$ için $u = \sin \pi x$ fonksiyonu uçlarda $0$ ve içeride pozitiftir ve $Lu = (\pi^2 - \mu) \sin \pi x \le 0$'dır. Demek ki ilke bozulur. Sınır $\mu = \pi^2 = 9.8696$'dır, yani $-u''$'nün birinci özdeğeridir. Bölüm 8 her $L$ operatörü için böyle bir sayı bulur.
:::

## Dar bölgeler

::: proposition prop:emx-narrow (Dar bir bölgede maksimum ilkesi)
$U$ sınırlı olsun ve aralarındaki uzaklık $d$ olan iki paralel düzlem arasında kalsın. $L$ diverjans dışı biçimde, sınırlı katsayılı ve düzgün eliptik olsun ve bir $\gamma \ge 0$ sayısıyla $c \ge -\gamma$ olsun. Eğer
$$ \gamma \, \big( e^{kd} - 1 \big) < a_0 , \qquad k = 1 + \frac{\lVert b \rVert_\infty}{a_0} , $$ {#eq:emx-narrow}
ise @prop:emx-supersolution önermesinin sonucu geçerlidir: $U$'da $Lu \le 0$ ve $\partial U$ üzerinde $u \le 0$, $U$'da $u \le 0$ verir.
:::

::: proof
$U$'da $0 < x_1 < d$ olsun. @eq:emx-barrier içindeki $z$ fonksiyonu $L_0 z \ge 1$'i ve $C = (e^{kd} - 1) / a_0$ ile $0 \le z \le C$'yi sağlar. Varsayım gereğince $\gamma C < 1$'dir. $s = \gamma / (1 - \gamma C) \ge 0$ ile $w = 1 + sz$ olsun. O zaman $\bar U$ üzerinde $w \ge 1$ ve $Lw \ge s - \gamma w \ge s - \gamma (1 + sC) = 0$'dır. Şimdi @prop:emx-supersolution önermesini kullanın.
:::

$b = 0$ için bir kosinüs daha iyi bir koşul, $d < \pi \sqrt{a_0 / \gamma}$, verir ve $-\Delta - \gamma$ için bu koşul keskindir (@exr:emx-narrow, @fig:emx-narrow).

::: figure fig:emx-narrow {fig=n11-emx-narrow width=0.95}
(a) $x_1 = 0$ ve $x_1 = d$ düzlemleri arasında bir $U$ kümesi. (b) $\gamma = 4$ için, dolayısıyla $\pi / \sqrt\gamma = 1.571$ ile, $w = \cos \big( \sqrt\gamma \, (x_1 - \frac d2) \big)$ fonksiyonu. $d = 1.2$ için, kesiksiz çizgi, şeritte pozitiftir. $d = 2$ için, kesikli çizgi, iki kenarın da yakınında negatiftir.
:::

## Küçük bölgeler

Bir kabuğun ya da ince borulardan bir ağın hacmi küçüktür, ama hiçbir yönde dar değildir. $-\Delta + c$ operatörü için küçük bir hacim yeterlidir. Karşılaştırma fonksiyonunun yerini enerji alır.

::: lemma lem:emx-volume (Hacimli Poincaré eşitsizliği)
$U$ sınırlı ve $v \in H_0^1(U)$ olsun. O zaman
$$ \lVert v \rVert \le C_n \, |\{ v \ne 0 \}|^{1/n} \, \lVert \nabla v \rVert , \qquad C_1 = 1 , \quad C_n = \frac{n - 1}{n \sqrt n} \ \ (n \ge 2) . $$ {#eq:emx-volume}
:::

::: proof
$v$'yi $0$ ile genişletin. $E = \{ v \ne 0 \}$ olsun. @lem:esb-truncation gereğince $E$'nin dışında hemen her yerde $\nabla v = 0$'dır.

$n \ge 2$ ve $p = \frac{2n}{n + 2}$ olsun. O zaman $1 \le p < 2$, $p < n$ ve $p^* = 2$'dir. $|E|$ sonlu olduğundan $v$ fonksiyonu $W^{1,p}(\mathbb{R}^n)$'dedir. @thm:esm-sobolev ve $E$ üzerinde Hölder eşitsizliği şunu verir:
$$ \lVert v \rVert \le K_{n,p} \, \lVert \nabla v \rVert_{L^p(E)} \le K_{n,p} \, |E|^{\frac1p - \frac12} \, \lVert \nabla v \rVert = K_{n,p} \, |E|^{1/n} \, \lVert \nabla v \rVert . $$ {#eq:emx-volume-step}
Burada $n - p = \frac{n^2}{n + 2}$'dir, dolayısıyla $K_{n,p} = \frac{1}{2 \sqrt n} \cdot \frac{p (n - 1)}{n - p} = \frac{n - 1}{n \sqrt n}$'dir.

$n = 1$ için hemen her $x$ için $|v(x)| \le \int_E |v'| \, dy \le |E|^{1/2} \lVert v' \rVert$'dir. Demek ki $\int v^2 \, dx \le |E| \cdot |E| \, \lVert v' \rVert^2$'dir.
:::

::: proposition prop:emx-small-volume (Küçük bir bölgede maksimum ilkesi)
$U$ sınırlı olsun ve $c$ ölçülebilir ve sınırlı olsun, $\gamma \ge 0$ ile $c \ge -\gamma$ olsun. $u_- \in H_0^1(U)$ olmak üzere $u \in H^1(U)$ olsun ve $v \ge 0$ olan her $v \in H_0^1(U)$ için $\int_U ( \nabla u \cdot \nabla v + c u v ) \, dx \ge 0$ olsun. @lem:emx-volume lemmasındaki $C_n$ ile $\gamma \, C_n^2 \, |U|^{2/n} < 1$ ise $U$'da hemen her yerde $u \ge 0$'dır.
:::

::: proof
$v = u_-$ test fonksiyonunu kullanın. @lem:esb-truncation gereğince hemen her yerde $\nabla u \cdot \nabla u_- = -|\nabla u_-|^2$ ve $u u_- = -u_-^2$'dir. Demek ki
$$ \lVert \nabla u_- \rVert^2 \le -\int_U c \, u_-^2 \, dx \le \gamma \, \lVert u_- \rVert^2 \le \gamma \, C_n^2 \, |U|^{2/n} \, \lVert \nabla u_- \rVert^2 . $$
Sağdaki çarpan $1$'den küçüktür. Demek ki $\nabla u_- = 0$'dır ve @lem:emx-volume gereğince $u_- = 0$'dır.
:::

$u$, $U$ üzerinde $C^2$ sınıfından ve $\bar U$ üzerinde sürekli olsun, birinci mertebeden türevleri sınırlı ve $\Delta u$ sınırlı olsun. $U$'da $-\Delta u + cu \ge 0$ ve $\partial U$ üzerinde $u \ge 0$ olsun. O zaman varsayımlar sağlanır: @prop:esb-zero-boundary gereğince $u_- \in H_0^1(U)$'dur ve zayıf eşitsizlik @prop:ewk-classical önermesinden çıkar. @sec:emx-moving-planes kısmında bize gereken durum budur.

::: check chk:emx-negative
1. @prop:emx-supersolution önermesinde $\bar U$ üzerinde $w > 0$ olmasını isteriz. @ex:emx-threshold örneğinde $\mu = \pi^2$ ile, $U$'da $w > 0$ olmasının yetmediğini gösterin.
2. @prop:emx-small-volume, $-\Delta u - u \ge 0$ için işe yarayacaksa bir disk ne kadar büyük olabilir? Gerçek sınırla karşılaştırın: $r$ yarıçaplı disk için birinci özdeğer $5.783 / r^2$'dir.
3. $\gamma = 100$, $a_0 = 1$ ve $b = 0$ olsun. @eq:emx-narrow hangi $d$'ye, kosinüs hangi $d$'ye izin verir?
:::
