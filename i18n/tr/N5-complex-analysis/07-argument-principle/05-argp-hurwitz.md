---
title: Hurwitz teoremi
source: content/N5-complex-analysis/07-argument-principle/05-argp-hurwitz.md
source_hash: "b57723b1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:cif-weierstrass gereğince, holomorf fonksiyonların yerel düzgün limiti holomorftur. Hurwitz teoremi ek olarak şunu söyler: limitin sıfırları, fonksiyonların sıfırlarının limitleridir. Limit $0$ değilse, sıfırı olmayan fonksiyonların limitinin de sıfırı yoktur. Limit sabit değilse, birebir fonksiyonların limiti de birebirdir.

## Teorem

::: theorem thm:argp-hurwitz (Hurwitz teoremi) {lean="none: this library has only the case without zeros, not the count of the zeros"}
$U$ bir bölge olsun ve $f_n$ fonksiyonları $U$ üzerinde holomorf olsun. $U$ üzerinde $f_n \to f$ yerel düzgün yakınsasın (@def:cif-locally-uniform). $f$ özdeş olarak $0$ olmasın.

1. $\bar D(a, r) \subseteq U$ ise ve $f$'nin $C(a, r)$ üzerinde sıfırı yoksa, öyle bir $N$ vardır ki $n \ge N$ için $f_n$ ve $f$ fonksiyonlarının $D(a, r)$ içindeki sıfırlarının sayısı, mertebeleriyle sayıldığında aynıdır.
2. Hiçbir $f_n$'nin $U$ içinde sıfırı yoksa, $f$'nin de $U$ içinde sıfırı yoktur.
:::

::: proof
Madde 1. @thm:cif-weierstrass gereğince limit $f$ holomorftur. Çember kompakttır ve $|f|$ çember üzerinde sürekli ve pozitiftir, bu yüzden $\delta = \min_{C(a, r)} |f| > 0$. Yakınsama çember üzerinde düzgündür, bu yüzden öyle bir $N$ vardır ki $z \in C(a, r)$ ve $n \ge N$ için $|f_n(z) - f(z)| < \delta \le |f(z)|$ olur. @thm:argp-rouche gereğince $f_n$ ve $f$ fonksiyonlarının $D(a, r)$ içinde aynı sayıda sıfırı vardır.

Madde 2. $f(a) = 0$ olsun. $f$, $U$ bölgesinde özdeş olarak $0$ olmadığından sıfırları yalıtılmıştır (@prop:cif-zeros-isolated). Bu yüzden öyle bir $r > 0$ vardır ki $\bar D(a, r) \subseteq U$ olur ve $f$'nin $\bar D(a, r)$ üzerinde $a$ dışında sıfırı yoktur. 1. madde gereğince büyük $n$ için $f_n$'nin $D(a, r)$ içinde bir sıfırı vardır. Bu bir çelişkidir.
:::

@thm:argp-hurwitz teoremine **Hurwitz teoremi** (Hurwitz's theorem) deriz. Küçük $r$ ile 1. madde şunu söyler: $f_n$'nin sıfırları $f$'nin sıfırlarına yakınsar ve $f$'nin her sıfırı, kendi mertebesi kadar $f_n$ sıfırını çeker.

::: example ex:argp-hurwitz-examples (Varsayımlar gereklidir)
$f_n(z) = z^2 + 1/n$ fonksiyonlarının $\pm i/\sqrt n$ biçiminde iki basit sıfırı vardır ve bu fonksiyonlar, $0$'da mertebesi $2$ olan bir sıfırı bulunan $z^2$'ye yakınsar. 1. maddenin söylediği gibi, $f_n$'nin iki sıfırı da $0$'a yakınsar. $f_n(z) = e^{z}/n$ fonksiyonlarının sıfırı yoktur ve $0$'a yakınsar. Bu yüzden 2. maddedeki $f = 0$ istisnası gereklidir. Gerçek sayı doğrusunda teorem geçerli değildir: $x^2 + 1/n$'nin gerçek sıfırı yoktur, limiti $x^2$'nin ise bir sıfırı vardır.
:::

## Yalınkat fonksiyonların limitleri

::: corollary cor:argp-univalent-limits (Yalınkat fonksiyonların limitleri) {lean="none: needs the theorem of Hurwitz on a region without one point and the connectedness of that region, which Mathlib does not have"}
$U$ bir bölge olsun ve $f_n$ fonksiyonları $U$ üzerinde yalınkat olsun. $U$ üzerinde $f_n \to f$ yerel düzgün yakınsasın. O zaman $f$ yalınkattır ya da sabittir.
:::

::: proof
$f$ sabit olmasın ve $z_1 \ne z_2$ için $f(z_1) = f(z_2)$ olsun. $g_n = f_n - f_n(z_1)$ fonksiyonları, özdeş olarak $0$ olmayan ve $z_2$'de sıfır olan $g = f - f(z_1)$ fonksiyonuna yerel düzgün yakınsar. $r < |z_2 - z_1|$ olacak biçimde, $\bar D(z_2, r) \subseteq U$ olan ve $g$'nin $C(z_2, r)$ üzerinde sıfırı bulunmayan bir $r$ seçin. @thm:argp-hurwitz gereğince büyük $n$ için $g_n$'nin $D(z_2, r)$ içinde bir $w_n$ sıfırı vardır. O zaman $f_n(w_n) = f_n(z_1)$ ve $w_n \ne z_1$ olur. Bu, $f_n$'nin birebir olmasıyla çelişir.
:::

Sabit durum gerçekten ortaya çıkar: $f_n(z) = z/n$, $\mathbb{C}$ üzerinde yalınkattır ve $0$'a yakınsar. Bölüm 10, bir bölgeden birim diske giden yalınkat dönüşümlerin limitinin yine yalınkat olduğunu göstermek için @cor:argp-univalent-limits sonucunu kullanır. Bu adım, Riemann dönüşüm teoreminin işlemesini sağlar.

## Üstel serinin kısmi toplamları

$s_n(z) = \sum_{k = 0}^{n} z^k/k!$ olsun. Cebirin temel teoremi gereğince $s_n$'nin $n$ sıfırı vardır. Kısmi toplamlar her diskte $e^{z}$'ye düzgün yakınsar ve $e^{z}$'nin sıfırı yoktur. $R > 0$ sabitleyin ve @thm:argp-hurwitz teoreminin 1. maddesini $D(0, R)$ için uygulayın: büyük $n$ için $s_n$'nin $D(0, R)$ içinde sıfırı yoktur. Demek ki $s_n$'nin sıfırları sonsuza ıraksar.

Sıfırlar $n$ hızıyla sonsuza ıraksar. $s_n$'nin sıfırlarını $n z$ biçiminde yazın. Szegő 1924'te, $z$ noktalarının şu eğri üzerinde toplandığını ve bu eğrinin her noktasının böyle bir limit olduğunu ispatladı:
$$ |z e^{1 - z}| = 1 , \qquad |z| \le 1 , $$ {#eq:argp-szego}
@fig:argp-szego, üç $n$ değeri için ölçeklenmiş sıfırları gösteriyor.

::: figure fig:argp-szego {fig=n5-argp-szego width=0.55}
$n = 10$, $20$ ve $40$ için $s_n(nz)$'nin sıfırları ve $|z e^{1 - z}| = 1$, $|z| \le 1$ eğrisi. Ölçeklenmiş sıfırlar eğrinin dışında yer alır ve $n$ büyüdükçe eğriye yaklaşır: uzaklık $n = 10$ için $0.18$'den, $n = 40$ için $0.1$'den küçüktür.
:::

Eğriyi sezgisel bir akıl yürütme açıklar. $|z| < 1$ için $s_n(nz)$, $e^{nz}$ eksi $(nz)^n/n!$ terimi büyüklüğünde bir kuyruktur. Stirling formülü gereğince kuyruğun $|e^{nz}|$'ye oranı yaklaşık $|z e^{1 - z}|^n$ olur. Bu yüzden ikisi ancak $|z e^{1 - z}|$ değerinin $1$'e yakın olduğu yerde birbirini götürebilir. @exr:argp-szego bunu kesinleştirir.

::: check chk:argp-hurwitz
1. $n > 2R/\pi$ için $f_n(z) = \cos(z/n)$ fonksiyonunun $D(0, R)$ içinde sıfırı olmadığını gösterin ve bunu @thm:argp-hurwitz ile açıklayın.
2. $\mathbb{D}$ üzerinde $f_n(z) = z^3 - 3z/n$ olsun. $f_n$'nin ve limitin sıfırlarını bulun ve @thm:argp-hurwitz teoreminin 1. maddesini $D(0, 1/2)$ üzerinde kontrol edin.
3. $\mathbb{D}$ üzerinde $f_n(z) = z + z^2/n$, $n \ge 2$ yalınkat fonksiyonlarının limiti yalınkat mıdır?
:::
