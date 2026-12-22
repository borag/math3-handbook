---
title: Negatif ve genel Pell denklemleri
source: content/T1-elementary-number-theory/08-pell/06-pell-general.md
source_hash: "6db7b53f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Negatif denklem

$x^2 - d y^2 = -1$ denklemine **negatif Pell denklemi** (negative Pell equation) denir. $d = 2$ için denklemin $(1, 1)$ çözümü vardır. $d = 3$ için çözümü yoktur: bir kare 3 modülünde $0$ ya da $1$'dir, bu yüzden $x^2 \equiv -1 \pmod 3$ olamaz. Her durumu sürekli kesir belirler.

::: theorem thm:pell-negative (Negatif Pell denklemi)
$x^2 - d y^2 = -1$ denkleminin ancak ve ancak $\sqrt d$ sayısının periyodunun $k$ uzunluğu tek sayı ise bir tam sayı çözümü vardır. Bu durumda en küçük pozitif çözümü olan $\eta = p_{k-1} + q_{k-1}\sqrt d$ için $\eta^2 = \varepsilon$ olur.
:::

::: proof
Bir çözümde $y \neq 0$ olur, bu yüzden işaretleri değiştirmek pozitif bir çözüm verir. @thm:pell-from-cf gereğince $\pm 1$ için pozitif çözümler $(p_{jk-1}, q_{jk-1})$ ikilileridir ve işaret $(-1)^{jk}$'dir. $k$ çiftse her işaret $+1$'dir ve $-1$ için çözüm yoktur. $k$ tek sayıysa $j = 1$ değeri $-1$ için en küçük pozitif çözüm $\eta$'yı, $j = 2$ değeri $\varepsilon$'u verir. Şimdi $\eta^2 > 1$ sayısının normu $(-1)^2 = 1$'dir, bu yüzden @thm:pell-all-solutions gereğince $n \geq 1$ için $\eta^2 = \varepsilon^n$ olur. $1 < \eta < \varepsilon$ olduğundan $\eta^2 < \varepsilon^2$ buluruz, dolayısıyla $n = 1$ olur.
:::

$d = 61$ için $\eta = 29\,718 + 3805\sqrt{61}$ ve $\eta^2 = 1\,766\,319\,049 + 226\,153\,980\sqrt{61}$ bulunur. @fig:pell-period-parity içindeki resim, periyodunun uzunluğu tek sayı olan $d \leq 100$ sayılarını gösterir. Basit bir koşul birçoğunu eler.

::: figure fig:pell-period-parity {fig=t1-pell-period-parity width=0.95}
$x^2 - d y^2 = -1$ denkleminin çözümü olan $d \leq 100$ sayıları turuncu, kareler gri gösterilmiştir. Her hücredeki küçük sayı $\sqrt d$ sayısının periyodunun uzunluğudur; bu sayı ancak ve ancak hücre turuncu ise tek sayıdır. $p \equiv 1 \pmod 4$ olan her asal turuncudur.
:::

$x^2 - d y^2 = -1$ ise, $d$'yi bölen her $p$ asalı modülünde $x^2 \equiv -1$ olur. Tamamlayıcı yasaya (@thm:qres-supplements) göre, tek sayı olan bir $p$ asalı modülünde $-1$ yalnızca $p \equiv 1 \pmod 4$ ise bir karedir. Ayrıca $x^2 \equiv -1 \pmod 4$ olamaz. Bu yüzden $4 \mid d$ olan ya da $p \equiv 3 \pmod 4$ biçiminde bir asal çarpanı bulunan $d$ için çözüm yoktur. Karşıtı geçerli değildir: $d = 34 = 2 \cdot 17$ bu testi geçer ama $\sqrt{34} = [5; \overline{1, 4, 1, 10}]$ sayısının periyodunun uzunluğu çifttir. $d = p \equiv 1 \pmod 4$ asalı için her zaman bir çözüm vardır (@exr:pell-prime-negative).

## Genel denklem

Şimdi $N \neq 0$ herhangi bir tam sayı olsun ve $x^2 - d y^2 = N$ denklemini ele alalım. $\beta = x + y\sqrt d$ çözümünü Pell denkleminin bir $\varepsilon^n$ çözümüyle çarpmak bir çözüm daha verir, çünkü $N(\beta \varepsilon^n) = N(\beta)$ olur. Normu $N$ olan iki çözümün oranı $\pm\varepsilon^n$ ise bu iki çözüme denk diyoruz. Her sınıf, sınırlı büyüklükte bir pencerede bir çözüm içerir.

::: proposition prop:pell-general-classes (Çözüm sınıfları)
$N \neq 0$ olsun. $\mathbb{Z}[\sqrt d]$ içinde $N(\alpha) = N$ olan her $\alpha > 0$ çözümü, tek bir $n \in \mathbb{Z}$ ve tek bir $\beta$ çözümü için $\beta \varepsilon^n$ biçimindedir; burada $\beta$ şu koşulu sağlar:
$$
\sqrt{|N|} \leq \beta < \varepsilon \sqrt{|N|} .
$$
Böyle bir $\beta = u + v\sqrt d$ için $|u| \leq (\varepsilon + 1)\sqrt{|N|}/2$ ve $|v| \leq (\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$ olur. Dolayısıyla sınıfların sayısı sonludur ve pencere her sınıftan bir çözüm verir.
:::

::: proof
@thm:pell-all-solutions ispatındaki gibi, $\varepsilon^n \sqrt{|N|} \leq \alpha < \varepsilon^{n+1} \sqrt{|N|}$ olacak biçimde tek bir $n$ vardır. $\beta = \alpha \varepsilon^{-n}$ alalım; normu $N$'dir ve pencerededir. O zaman $|\beta'| = |N|/\beta$ sayısı $(\sqrt{|N|}/\varepsilon, \sqrt{|N|}]$ aralığındadır. Bu yüzden $|u| = |\beta + \beta'|/2$ ve $|v| = |\beta - \beta'|/(2\sqrt d)$ sayıları sırasıyla en çok $(\varepsilon + 1)\sqrt{|N|}/2$ ve $(\varepsilon + 1)\sqrt{|N|}/(2\sqrt d)$ olur. Pencerede bulunan ve $\varepsilon^j$ çarpanıyla birbirinden farklı olan iki çözüm için $j = 0$ olur, çünkü pencere $\varepsilon$ çarpanından daha kısadır.
:::

Bütün çözümleri bulmak için sınırların izin verdiği sonlu sayıdaki $(u, v)$ ikilisini listeleyin, normu $N$ olanları tutun ve her birini $\pm\varepsilon^n$ ile çarpın. Liste boşsa denklemin çözümü yoktur.

::: example ex:pell-general-7 ($x^2 - 2y^2 = 7$ denklemi)
Burada $\varepsilon = 3 + 2\sqrt 2 \approx 5.83$ ve $\sqrt 7 \approx 2.65$ olduğundan $|v| \leq 6.83 \cdot 2.65/(2\sqrt 2) < 6.4$ olur. $v = 0, \dots, 6$ değerlerini denersek $7 + 2v^2$ sayıları yalnızca $v = 1$ ve $v = 3$ için karedir. $[2.65, 15.42)$ penceresi $3 + \sqrt 2 \approx 4.41$ ve $5 + 3\sqrt 2 \approx 9.24$ sayılarını içerir, $3 - \sqrt 2$ ve $5 - 3\sqrt 2$ sayılarını içermez. Yani iki sınıf vardır ve her çözüm $\pm(3 + \sqrt 2)\varepsilon^n$ ya da $\pm(5 + 3\sqrt 2)\varepsilon^n$ biçimindedir. @fig:pell-general içindeki resim bunları gösterir.
:::

::: figure fig:pell-general {fig=t1-pell-general width=0.7}
$x^2 - 2y^2 = 7$ denkleminin sağ kolu ve kafes noktaları. $3 + \sqrt 2$ sınıfı mavi, $5 + 3\sqrt 2$ sınıfı turuncudur. Pencere temsilcileri $(3, 1)$ ve $(5, 3)$ daha büyük çizilmiştir. Kol boyunca yukarı çıkarken renkler dönüşümlü olarak değişir.
:::

Bir sınıfın eşleniği de bir sınıftır: $3 - \sqrt 2 = (5 + 3\sqrt 2)\varepsilon^{-1}$, yani burada iki sınıf birbirinin eşleniğidir. $N = \pm 1$ için @thm:pell-all-solutions gereğince tek bir sınıf vardır. Bölüm 9 ikinci dereceden başka denklemlerle karşılaşır ve T2 sınıfları kuadratik cisimlerdeki idealler üzerinden açıklar.

::: check chk:pell-general
1. $x^2 - 7y^2 = -1$ denkleminin çözümü olmadığını iki yolla gösterin: 7 modülünde ve $\sqrt 7$ sayısının periyodu ile.
2. $\sqrt{17}$ sayısının periyodunun uzunluğu tek sayı mıdır? $x^2 - 17y^2 = -1$ denkleminin en küçük pozitif çözümünü bulun.
3. $x^2 - 3y^2 = -2$ denklemi için $|v|$ üzerindeki pencere sınırını bulun.
:::
