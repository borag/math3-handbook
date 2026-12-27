---
title: Karekök
source: content/S12-geometry-and-transformations/07-squares-and-roots/02-sqr-roots.md
source_hash: "0c638df4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Alanı 49 olan bir karenin kenarı 7'dir, çünkü $7^2 = 49$. $-7$ sayısının da karesi 49'dur ama bir kenar negatif olamaz. Bu yüzden karesi 49 olan iki sayıdan negatif olmayanı seçeriz.

::: definition def:sqr-root (Karekök)
$a \ge 0$ olsun. $a$ sayısının **karekök**ü, 0 ya da pozitif olan ve karesi $a$ olan sayıdır. Bunu $\sqrt{a}$ ile yazarız. Yani $\sqrt{a} \ge 0$ ve $\left(\sqrt{a}\right)^2 = a$.
:::

$\sqrt{\phantom{a}}$ işaretine kök işareti denir ve $\sqrt{a}$ ifadesini “$a$'nın karekökü” ya da “kök $a$” diye okursunuz. Böylece $\sqrt{49} = 7$, $\sqrt{1} = 1$ ve $\sqrt{0} = 0$ olur. Her cevap için iki şeyi kontrol edin. Cevap negatif değildir ve karesi işaretin altındaki sayıdır.

::: example ex:sqr-roots (Kesirlerin ve ondalık gösterimlerin karekökleri)
$\sqrt{\frac{9}{16}} = \frac{3}{4}$, çünkü $\frac{3}{4} \ge 0$ ve $\left(\frac{3}{4}\right)^2 = \frac{9}{16}$. Aynı biçimde $\sqrt{0.25} = 0.5$, $\sqrt{1.44} = 1.2$, $\sqrt{400} = 20$ ve $\sqrt{0.0009} = 0.03$.
:::

Karesi 49 olan negatif sayıyı istiyorsanız $-\sqrt{49} = -7$ yazın. $\sqrt{\phantom{a}}$ işareti kendi başına hiçbir zaman negatif bir sayı vermez.

::: pitfall pit:sqr-plus-minus (9'un kökü “artı eksi 3” değildir)
$x^2 = 9$ denkleminin iki çözümü vardır: $3$ ve $-3$. Ama $\sqrt{9}$ tek bir sayıdır: $3$. $\sqrt{9} = -3$ yazarsanız sol taraf 0 ya da pozitif, sağ taraf negatiftir, bu yüzden cümle yanlıştır.
:::

Peki $\sqrt{-4}$ nedir? @prop:sqr-square-nonneg gereğince hiçbir sayının karesi negatif değildir. Bu yüzden bu kitabın sayıları arasında $a < 0$ için $\sqrt{a}$ ifadesi tanımsızdır.

## Tam olarak bir kök

Tanım “bir sayı” demez, “o sayı” der. Bu bir iddiadır: her $a \ge 0$ için karesi $a$ olan, 0 ya da pozitif bir sayı vardır ve yalnızca bir tanedir. Bunu ispatlamamız gerekir.

::: theorem thm:sqr-one-root (Tek karekök)
Her $a \ge 0$ sayısı için $x^2 = a$ olan tam olarak bir $x \ge 0$ sayısı vardır.
:::

::: proof
Önce, böyle en fazla bir sayı vardır. $x \ge 0$ ve $y \ge 0$ iki farklı sayı olsun ve küçük olana $x$ deyin. O zaman $0 \le x < y$ olur ve @prop:sqr-order gereğince $x^2 < y^2$ olur. Yani $x^2$ ile $y^2$ eşit değildir ve ikisi birden $a$ olamaz.

Sonra, böyle en az bir sayı vardır. Alanı $a$ olan bir kare çizin. Kenarı bir uzunluktur. Yani kenar, $x \ge 0$ olan bir $x$ sayısıdır ve $x^2 = a$ olur.
:::

İspatın ikinci kısmı geometriden bir bilgi alır: her alan için bir kare vardır ve kenarının bir uzunluğu vardır. @fig:sqr-exists aynı bilgiyi $y = x^2$ grafiğiyle gösteriyor. $x$, 0'dan 8'e giderken eğri boşluksuz olarak 0'dan 64'e yükselir. Bu yüzden eğri, 40 yüksekliğindeki doğruyu bir noktada keser. İspatın ilk kısmı bu doğruyu yalnızca bir kez kestiğini söyler. Sonraki bir kitap “boşluksuz” bilgisini sayı doğrusunun özelliklerinden ispatlar.

::: figure fig:sqr-exists {fig=s12-sqr-exists width=0.6}
$x \ge 0$ için $y = x^2$ eğrisi boşluksuz olarak yükselir. $y = 40$ doğrusunu tek bir noktada keser. Bu nokta, 6 ile 7 arasında bir sayı olan $\sqrt{40}$'ın üzerindedir.
:::

İspat, $\sqrt{a}$ sayısının bir doğal sayı ya da bir kesir olduğunu söylemez. Çoğu zaman ikisi de değildir. Bölüm 8, $\sqrt{2}$ sayısının bir kesir olmadığını ispatlar (@thm:irr-root-two).

## Kare almak ve kök almak

Kare alma ile karekök alma birbirinin ters işlemidir, ama yalnızca 0 ve pozitif sayılar için. @fig:sqr-machine arka arkaya iki makineyi gösteriyor. (a)'da 7, kare alma makinesine girer ve 49 çıkar. Kök makinesi 49'u yeniden 7'ye götürür. (b)'de $-7$ girer ve 49 çıkar ama kök makinesi $-7$ değil, 7 verir.

::: figure fig:sqr-machine {fig=s12-sqr-machine width=0.95}
İlk makine karesini alır, ikinci makine karekökünü alır. (a) 7 ile başlayın, 7 geri gelir. (b) $-7$ ile başlayın, $-7$ değil 7 çıkar.
:::

Böylece her $a \ge 0$ için $\left(\sqrt{a}\right)^2 = a$ ve her $x \ge 0$ için $\sqrt{x^2} = x$ olur. Negatif bir $x$ için $x^2$ sayısının kökü, $x$'in ters işaretlisidir. Mutlak değer iki durumu tek bir formülde toplar.

::: proposition prop:sqr-root-abs (Bir karenin kökü)
Her $x$ sayısı için $\sqrt{x^2} = |x|$.
:::

::: proof
$|x|$ sayısı 0 ya da pozitiftir. Karesi $x^2$'dir. $x \ge 0$ için bu doğrudur, çünkü $|x| = x$. $x < 0$ için de doğrudur, çünkü $|x| = -x$ ve $(-x)^2 = x^2$. Yani $|x|$, karesi $x^2$ olan, 0 ya da pozitif bir sayıdır. @thm:sqr-one-root gereğince böyle yalnızca bir sayı vardır ve o sayı $\sqrt{x^2}$'dir. Böylece $\sqrt{x^2} = |x|$.
:::

İspat, @thm:sqr-one-root sonucunun nasıl kullanılacağını gösterir. $\sqrt{a} = b$ olduğunu ispatlamak için $b \ge 0$ ve $b^2 = a$ olduğunu gösterin. O zaman $b$ kök olmak zorundadır. @fig:sqr-abs, $y = \sqrt{x^2}$ grafiğini gösteriyor. Bu, $y = |x|$ grafiğinin V'sidir ve $y = x$ doğrusuyla yalnızca 0'da ve 0'ın sağında çakışır.

::: figure fig:sqr-abs {fig=s12-sqr-abs width=0.55}
$y = \sqrt{x^2}$ grafiği, $y = |x|$ grafiğidir. $x = -3$ için değer 3'tür. Kesikli $y = x$ doğrusu 0'ın solunda bunun altından geçer.
:::

::: pitfall pit:sqr-root-square ($x^2$'nin kökü her zaman $x$ değildir)
$\sqrt{x^2} = x$ formülü negatif $x$ için yanlıştır. $x = -5$ için sol taraf $\sqrt{25} = 5$, sağ taraf $-5$'tir. $\sqrt{x^2} = |x|$ yazın ya da $\sqrt{x^2} = x$ ifadesini yalnızca $x \ge 0$ olduğunu bildikten sonra yazın.
:::

::: check chk:sqr-roots
1. $\sqrt{81}$, $\sqrt{\frac{4}{25}}$, $\sqrt{0.36}$ ve $\sqrt{900}$ değerlerini bulun.
2. $\sqrt{(-8)^2}$ ve $\left(\sqrt{8}\right)^2$ değerlerini bulun.
3. Bir öğrenci $(-4)^2 = 16$ olduğu için $\sqrt{16} = -4$ diyor. Neresi yanlış?
4. $\sqrt{-9}$ ifadesi tanımlı mı, tanımsız mı? Açıklayın.
:::
