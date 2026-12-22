---
title: "Sıfırlar ve kutuplar"
source: content/G6-riemann-surfaces/05-divisors-line-bundles/01-divl-examples.md
source_hash: "d4ab4a3a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısmın örnekleri Bölüm 1-3'ün fonksiyonları ve diferansiyelleridir. Her biri için mertebenin $0$ olmadığı noktaları, mertebeler katsayı olmak üzere, listeleriz. $\mathbb{P}^1$'in ya da bir simidin bir noktası bir $a$ sayısıyla verildiğinde onu böyle bir listede $[a]$ olarak yazarız; böylece $[1] - [0]$ bir sayı değil, iki noktanın biçimsel bir farkıdır. $\infty$ noktasına köşeli ayraç gerekmez.

## Rasyonel fonksiyonlar

$\mathbb{P}^1$ üzerinde $z$ fonksiyonunun $0$'da basit bir sıfırı ve $\infty$'da basit bir kutbu vardır. Şöyle yazarız:
$$ \operatorname{div} z = [0] - \infty . $$
$c \neq 0$ olmak üzere en sade biçimdeki bir $f = c \, (z - a_1) \cdots (z - a_m)/((z - b_1) \cdots (z - b_n))$ rasyonel fonksiyonunun sıfırları $a_j$, kutupları $b_k$ ve $\infty$'daki mertebesi $n - m$'dir (@prop:rsurf-sphere-functions). Demek ki
$$ \operatorname{div} f = [a_1] + \dots + [a_m] - [b_1] - \dots - [b_n] + (n - m) \, \infty . $$ {#eq:divl-rational-divisor}
Katsayıların toplamı $0$'dır. Liste, $f$'yi $c$ çarpanı farkıyla belirler. Tersine, noktaların, toplamı $0$ olan tam sayı katsayılı her listesi rasyonel bir fonksiyondan gelir: listenin sonlu $a$ noktaları için $z - a$'nın kuvvetlerini çarpın; o zaman $\infty$'daki katsayı da doğru olur.

## Eliptik fonksiyonlar

Bir $\mathbb{C}/\Lambda$ simidi üzerinde $\wp$ fonksiyonunun $[0]$'da çift katlı bir kutbu vardır ve başka kutbu yoktur. $c \in \mathbb{C}$ için $\wp - c$ fonksiyonunun @thm:ell-zeros-poles gereğince iki sıfırı vardır ve $\wp$ çift fonksiyon olduğundan bunlar bir $a$ için $[a]$ ve $[-a]$'dır. Demek ki
$$ \operatorname{div}(\wp - \wp(a)) = [a] + [-a] - 2 [0] , \qquad a \notin \Lambda . $$ {#eq:divl-wp}
$2a \in \Lambda$ ise iki sıfır aynı noktadır, yani çift katlı bir sıfırdır (@fig:divl-wp-divisor). Böyle üç nokta vardır: yarım periyotlar. Bunlar $\wp'$'nün sıfırlarıdır, dolayısıyla $\operatorname{div} \wp' = [\frac{\omega_1}{2}] + [\frac{\omega_2}{2}] + [\frac{\omega_1 + \omega_2}{2}] - 3 [0]$'dır.

::: figure fig:divl-wp-divisor {fig=g6-divl-wp-divisor width=0.9}
$\Lambda$'nın, merkezinde $0$ bulunan bir paralelkenarında $\wp - e$'nin böleni. $0$'daki kutup, $-2$ ile işaretlenmiş bir karedir, sıfırlar noktalardır. (a) $e$'nin çoğu değeri için iki basit $a$ ve $-a$ sıfırı vardır. (b) $e = \wp(\frac{\omega_1}{2})$ için $\frac{\omega_1}{2}$ yarım periyodu çift katlı bir sıfırdır. Karşılıklı kenarlardaki $\frac{\omega_1}{2}$ ve $-\frac{\omega_1}{2}$ noktaları simidin aynı noktasıdır.
:::

Burada katsayıların toplamı yine $0$'dır, ama bu, bir fonksiyon için yeterli değildir. Yalnız bir basit sıfırı ve yalnız bir basit kutbu olan hiçbir eliptik fonksiyon yoktur (@cor:ell-no-order-one). @eq:divl-wp eşitliğinde $a$ ve $-a$ sıfırlarının $\mathbb{C}/\Lambda$ içindeki toplamı da $0$'dır. Abel bağıntısı (@thm:ell-abel) gereğince bu, sabit olmayan her eliptik fonksiyon için geçerlidir: sıfırların toplamı eksi kutupların toplamı $\mathbb{C}/\Lambda$ içinde $0$'dır.

## Cinsi 2 olan bir yüzey

$X$, $x = \infty$'un üzerinde tek bir $\infty$ noktası olan kompakt $y^2 = x^5 - 1$ yüzeyi olsun. $\zeta = e^{2 \pi i/5}$ olmak üzere $P_\pm = (0, \pm i)$ ve $k = 0, \dots, 4$ için $Q_k = (\zeta^k, 0)$ olsun. $P_\pm$'da $x$ fonksiyonu bir haritadır. $Q_k$'da $y$ fonksiyonu bir haritadır ve $x - \zeta^k$'nın orada çift katlı bir sıfırı vardır. $\infty$'da @eq:rsurf-second-chart içindeki $v$ fonksiyonu bir haritadır ve $v^2 = u - u^6$ olduğundan $u = 1/x$'in çift katlı bir sıfırı vardır. Demek ki $x = 1/u$'nun mertebesi $-2$ ve $y = v/u^3$'ün mertebesi $1 - 6 = -5$'tir. Bu, @fig:divl-opening içindeki bölenleri verir:
$$ \operatorname{div} x = P_+ + P_- - 2 \infty , \qquad \operatorname{div} y = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 5 \infty . $$ {#eq:divl-xy}
İkisinde de katsayıların toplamı $0$'dır; @thm:brc-degree bunu gerektirir: sabit olmayan bir fonksiyon $0$ ve $\infty$ değerlerini aynı sayıda kez alır.

Diferansiyellerin de bölenleri vardır. $dx$ diferansiyeli $Q_k$ yakınında, basit bir sıfırı olan $2y \, dy/(5 x^4)$'tür. @eq:sdf-order-df gereğince $\infty$'daki mertebesi $-3$'tür ve başka sıfırı ya da kutbu yoktur. Demek ki
$$ \operatorname{div}(dx) = Q_0 + Q_1 + Q_2 + Q_3 + Q_4 - 3 \infty , \qquad \operatorname{div} \Big( \frac{dx}{y} \Big) = 2 \infty . $$ {#eq:divl-dx}
İkisinin de derecesi @thm:sdf-degree teoreminin $2 = 2g - 2$ derecesidir ve farkları $\operatorname{div} y$'dir.

## İki soru

$\mathbb{P}^1$ üzerinde, noktaların, katsayılarının toplamı $0$ olan bir listesi her zaman bir fonksiyondan gelir. Bir simit üzerinde bir koşul daha ortaya çıkar. $X$ üzerinde $P_+ - \infty$ listesi hiçbir fonksiyondan gelmez, çünkü yalnız bir basit kutbu olan bir fonksiyon $X$'i $\mathbb{P}^1$'e biholomorf yapardı (@cor:brc-simple-pole). Demek ki birinci soru, hangi listelerin fonksiyonların bölenleri olduğudur. İkinci soru, en çok verilen kutupları olan fonksiyonların uzayının ne kadar büyük olduğudur. Örneğin $\mathbb{P}^1$ üzerinde $\infty$'da en çok $2$ mertebeli bir kutbu olan fonksiyonlar, derecesi en çok $2$ olan polinomlardır; bunlar boyutu $3$ olan bir uzaydır. Kısım 5.3'ün gösterdiği gibi $X$ üzerinde bunlar $a + b x$'lerdir; bunlar boyutu $2$ olan bir uzaydır. Bu bölüm iki soru için de dili kurar ve onları küre ve simit için cevaplar. Bütün kompakt yüzeyler için ikinci soruyu Bölüm 6, ikinci bir terim farkıyla, birinci soruyu Bölüm 7 cevaplar.

::: check chk:divl-examples
1. $\mathbb{P}^1$ üzerinde $z^2/(z - 1)$'in bölenini yazın ve böleni $2 [i] - [0] - \infty$ olan bir fonksiyon bulun.
2. $y^2 = x^5 - 1$ üzerinde $1/x$'in ve $x^2/y$'nin bölenini bulun.
3. $y^2 = x^5 - 1$ üzerinde $x \, dx/y$'nin bölenini bulun.
:::
