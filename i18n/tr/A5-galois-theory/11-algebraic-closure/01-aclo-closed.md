---
title: Cebirsel kapalı cisimler
source: content/A5-galois-theory/11-algebraic-closure/01-aclo-closed.md
source_hash: "00473e92"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerinde $x^2 - 2$ polinomunun kökü yoktur, $\mathbb{R}$ üzerinde de $x^2 + 1$ polinomunun kökü yoktur. $\mathbb{C}$ üzerinde ise cebirin temel teoremi gereğince her polinomun bir kökü vardır. Bu kısım bu özelliği adlandırır, dört biçimini verir ve cebirsel sayıların da bu özelliği taşıdığını ispatlar.

## Dört denk koşul

::: definition def:aclo-closed (Cebirsel kapalı cisim)
$F[x]$ içindeki derecesi en az 1 olan her polinomun $F$ içinde bir kökü varsa $F$ cismine **cebirsel kapalı cisim** (algebraically closed field) denir.
:::

::: theorem thm:aclo-closed-equiv (Cebirsel kapalılığın dört biçimi)
Bir $F$ cismi için aşağıdakiler denktir.

1. $F[x]$ içindeki derecesi en az 1 olan her polinomun $F$ içinde bir kökü vardır.
2. $F[x]$ içindeki derecesi en az 1 olan her polinom, $F[x]$ içinde bir sabit ile doğrusal çarpanların çarpımıdır.
3. $F[x]$ içindeki indirgenemez polinomlar, tam da derecesi 1 olan polinomlardır.
4. $E/F$ cebirsel bir genişleme ise $E = F$ olur.
:::

::: proof
(1)'den (2) çıkar. $f$ polinomunun $n$ derecesi üzerinden tümevarım yaparız. $n = 1$ için $f$ doğrusaldır. $n \geq 2$ için (1) gereğince $f$ polinomunun bir $a \in F$ kökü vardır, bu yüzden $f = (x - a)g$ ve $\deg g = n - 1$ olur. Tümevarım gereğince $g$ doğrusal çarpanların çarpımıdır, dolayısıyla $f$ de öyledir.

(2)'den (3) çıkar. Derecesi 1 olan bir polinom indirgenemezdir. Derecesi en az 2 olan bir polinom, bir sabit ile en az iki doğrusal çarpanın çarpımıdır, bu yüzden indirgenemez değildir.

(3)'ten (4) çıkar. $\alpha \in E$ olsun ve $m$, $\alpha$'nın $F$ üzerindeki minimal polinomu olsun. O zaman $m$ indirgenemezdir, bu yüzden (3) gereğince $m$'nin derecesi 1'dir. Yani $m = x - \alpha$ ve $\alpha \in F$ olur.

(4)'ten (1) çıkar. $f$ polinomunun derecesi en az 1 olsun ve $p$, $f$ polinomunun indirgenemez bir çarpanı olsun. O zaman @thm:rquo-adjoin-root gereğince $E = F[x]/(p)$ bir cisimdir ve $F$'nin derecesi $\deg p$ olan sonlu bir genişlemesidir. Sonlu bir genişleme cebirseldir (@thm:fext-finite-algebraic), bu yüzden (4) gereğince $E = F$ olur ve $\deg p = 1$ bulunur. $p$ polinomunun kökü, $f$ polinomunun $F$ içindeki bir köküdür.
:::

(2) koşulu, her polinomun $F$ üzerinde parçalandığını söyler (@def:splf-splits), yani $F$ her polinom için kendi parçalanma cismidir. (4) koşulu, $F$ içinde cebirsel elemanlara yer kalmadığını söyler. Dereceler cinsinden söylersek, $F$'nin her sonlu genişlemesinin derecesi 1'dir.

::: example ex:aclo-closed-examples (Hangi cisimler cebirsel kapalıdır)
1. $\mathbb{C}$ cebirsel kapalıdır. Bu, Bölüm 6'da @thm:ftgt-fta olarak ispatlanan cebirin temel teoremidir (@thm:fta-fundamental).
2. $\mathbb{R}$ cebirsel kapalı değildir, çünkü $x^2 + 1$ polinomunun gerçek kökü yoktur. (4) koşuluna göre bu, $\mathbb{C}$'nin $\mathbb{R}$'nin has bir cebirsel genişlemesi olduğunu söylemekle aynıdır.
3. $\mathbb{Q}$ cebirsel kapalı değildir, çünkü $x^2 - 2$ polinomunun rasyonel kökü yoktur.
4. $\mathbb{F}_p$ cebirsel kapalı değildir. Her $a \in \mathbb{F}_p$ için $a^p = a$ olduğundan $x^p - x + 1$ polinomu $\mathbb{F}_p$'nin her elemanında 1 değerini alır. $p = 3$ için bu polinom $x^3 - x + 1$'dir ve $0, 1, 2$ noktalarında $1, 1, 1$ değerlerini alır.
:::

Örneğin 4. maddesi her sonlu cisme genelleşir (@exr:ffld-closure). Sonlu bir $K$ cismi için $1 + \prod_{a \in K}(x - a)$ polinomu her elemanda 1 değerini alır. Demek ki cebirsel kapalı bir cisim sonsuzdur.

## Cebirsel sayılar

Cebirsel sayıların $\overline{\mathbb{Q}}$ cismi, $\mathbb{Q}$ üzerinde cebirsel olan karmaşık sayıların kümesidir (@ex:fext-algebraic-numbers). @thm:fext-algebraic-subfield gereğince $\mathbb{C}$'nin bir alt cismidir. $\mathbb{C}$'den çok daha küçüktür, buna rağmen üzerindeki her polinomun kendi içinde bir kökü vardır. İspat, cebirsel kapalı her cisimde işler.

::: proposition prop:aclo-qbar-closed (Cebirsel kapalı bir cisimdeki cebirsel elemanlar)
$L/K$ bir genişleme olsun ve $L$ cebirsel kapalı olsun. $K'$, $L$'nin $K$ üzerinde cebirsel olan elemanlarının kümesi olsun. O zaman $K'$ bir cisimdir ve cebirsel kapalıdır. Özellikle $\overline{\mathbb{Q}}$ cebirsel kapalıdır.
:::

::: proof
@thm:fext-algebraic-subfield gereğince $K'$, $L/K$ genişlemesinin bir ara cismidir. $f \in K'[x]$ polinomunun derecesi en az 1 olsun. $L$ cebirsel kapalı olduğundan $f$ polinomunun $L$ içinde bir $\alpha$ kökü vardır. $f(\alpha) = 0$ olduğundan $\alpha$ elemanı $K'$ üzerinde cebirseldir ve $K'$ içindeki her eleman $K$ üzerinde cebirseldir. Bu yüzden @thm:fext-algebraic-tower gereğince $\alpha$ elemanı $K$ üzerinde cebirseldir ve $\alpha \in K'$ olur. Son cümle için $K = \mathbb{Q}$ ve $L = \mathbb{C}$ alın.
:::

İspat, $f$ polinomunun kökünü $\mathbb{C}$ içinde bulur ve sonra bu kökün $\overline{\mathbb{Q}}$ içinde olduğunu gösterir. Kök için tam sayı katsayılı bir polinomun nasıl bulunacağını söylemez. $f = x^2 - \sqrt 2$ polinomunu ve onun $\alpha = \sqrt[4]{2}$ kökünü alın. O zaman $\alpha^4 = 2$ olur, yani $x^4 - 2$ böyle bir polinomdur. Genel olarak, Bölüm 1'deki gibi $f$ polinomu, $\mathbb{Q}$ üzerindeki eşlenikleriyle çarpılır.

::: pitfall pit:aclo-real-algebraic (Gerçek cebirsel sayılar yetmez)
Gerçek cebirsel sayıların $\overline{\mathbb{Q}} \cap \mathbb{R}$ kümesi bir cisimdir, ama cebirsel kapalı değildir: $x^2 + 1$ polinomunun bu cisim içinde kökü yoktur. @prop:aclo-qbar-closed için cebirsel kapalı bir $L$ cismi gerekir ve $\mathbb{R}$ cebirsel kapalı değildir.
:::

Cebirsel sayılar $\mathbb{C}$'nin tamamı değildir. @sec:aclo-countable kısmında $e$ ve $\pi$ sayılarının $\overline{\mathbb{Q}}$ dışında kaldığı ve bir anlamda hemen her karmaşık sayının da dışında kaldığı gösterilir.

::: check chk:aclo-closed
1. $\mathbb{F}_2$ üzerinde, $\mathbb{F}_2$ içinde kökü olmayan ikinci dereceden bir polinom ve $\mathbb{F}_5$ üzerinde, $\mathbb{F}_5$ içinde kökü olmayan dördüncü dereceden bir polinom bulun.
2. @thm:aclo-closed-equiv içindeki (3) koşulunu kullanarak $\mathbb{C}[x]$ içindeki indirgenemez polinomların yalnızca doğrusal polinomlar olduğunu gösterin ve $\mathbb{R}[x]$ içinde ikinci dereceden indirgenemez bir polinom verin.
3. $\alpha = \sqrt{1 + \sqrt[3]{2}}$ sayısı $x^2 - (1 + \sqrt[3]{2})$ polinomunun bir köküdür. $\alpha$ sayısını kök kabul eden, rasyonel katsayılı ve sıfırdan farklı bir polinom bulun.
:::
