---
title: "Simit üzerinde ilmekler"
source: content/G5-algebraic-topology/02-fundamental-group/01-fgrp-examples.md
source_hash: "06febf2c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@fig:fgrp-opening içindeki simitte küçük $c$ ilmeği taban noktasına büzülür, $a$ meridyeni ve $b$ boylamı ise büzülmüyor gibi görünür. Bölüm 1 bunu ispatlayamaz. Her ilmek, büzülebilir bir aralıktan çıkan bir dönüşümdür. Bu yüzden $[0, 1]$'in dönüşümleri olarak üçü de sabit bir dönüşüme homotoptur. İstediğimiz deformasyon, ilmeğin uçlarını taban noktasında tutar. Bu kısım yolları ve ilmekleri hatırlatır ve uçların neden sabit kalması gerektiğini gösterir.

## Yollar ve ilmekler

Bölüm 1'deki gibi, dönüşüm sürekli fonksiyon demektir ve $I = [0, 1]$'dir. Bir $X$ uzayında bir *yol*, bir $f \colon I \to X$ dönüşümüdür. $f(0)$'dan $f(1)$'e gider. N3 yolları metrik uzaylarda tanımlar (@def:mcon-path) ve G1 aynı tanımı uzaylar için kullanır: herhangi iki noktası bir yolla birleştirilebiliyorsa $X$ yol bağlantılıdır (@def:tcon-path-connected).

::: definition def:fgrp-loop (Bir noktadaki ilmek)
$x_0 \in X$ olsun. $f(0) = f(1) = x_0$ olan bir $f \colon I \to X$ yoluna, $x_0$ noktası için **bir noktadaki ilmek** (loop at a point) denir. $x_0$ noktası ilmeğin taban noktasıdır. $c_{x_0}$ sabit ilmeği her $s \in I$ için $x_0$ değerini alır.
:::

::: lean def:fgrp-loop
:::

$x_0$ noktasındaki bir ilmek, çemberden çıkan bir dönüşümle aynı şeydir. $\omega_1 \colon I \to S^1$, $\omega_1(s) = (\cos 2\pi s, \sin 2\pi s)$ bölüm dönüşümü $0$'ı $1$'e yapıştırır ve bir $I/\{0 \sim 1\} \cong S^1$ homeomorfizmasını indükler (@prop:spq-circle). Bir $f$ ilmeği için $f(0) = f(1)$ olur. Bu yüzden @thm:spq-quotient-universal gereğince $\hat{f} \circ \omega_1 = f$ olan tek bir $\hat{f} \colon S^1 \to X$ dönüşümü vardır ve $\hat{f}(1, 0) = x_0$ olur. Tersine, $g(1, 0) = x_0$ olan her $g \colon S^1 \to X$ dönüşümü $g \circ \omega_1$ ilmeğini verir.

::: example ex:fgrp-circle-loops (Çemberdeki ilmekler)
Her $n$ tam sayısı için şu ilmeği tanımlayın:
$$ \omega_n(s) = (\cos 2\pi n s, \sin 2\pi n s) \qquad (s \in I) . $$ {#eq:fgrp-omega}
Bu, $S^1$'de $(1, 0)$ noktasındaki bir ilmektir. $n > 0$ için çemberin çevresinde saat yönünün tersine $n$ kez, $n < 0$ için saat yönünde $|n|$ kez dolanır; $\omega_0$ ise sabit ilmektir. $\mathbb{R}^2$'yi $\mathbb{C}$ olarak okursak $\omega_n(s) = e^{2\pi i n s} = \omega_1(s)^n$ olur. Kısım 2.5, taban noktası sabit tutulduğunda bu ilmeklerden hiçbir ikisinin birbirine deforme olmadığını ispatlar.
:::

::: example ex:fgrp-torus-loops (Simitteki ilmekler)
G1 gereğince $T^2$ simidi, yani $a b a^{-1} b^{-1}$ kelimesiyle verilen kare, $S^1 \times S^1$'e homeomorftur (@prop:spq-circle ve ondan sonraki paragraf). Taban noktası olarak $x_0 = ((1, 0), (1, 0))$ alın. Şu ilmekler
$$ a(s) = (\omega_1(s), (1, 0)) , \qquad b(s) = ((1, 0), \omega_1(s)) $$
@thm:spq-product-universal gereğince süreklidir. Karede $a$ alt kenar boyunca, $b$ sol kenar boyunca gider ve karenin her köşesi $x_0$'dır. $m$ ve $n$ tam sayıları için $s \mapsto (\omega_m(s), \omega_n(s))$ ilmeği birinci çarpanda $m$ kez, ikinci çarpanda $n$ kez dolanır. Karede bu ilmek, her koordinatta $1$ modülünde okunan, $(0, 0)$'dan $(m, n)$'ye giden doğru parçasıdır.
:::

Bölüm 1'deki $K$ Klein şişesi, $a b a b^{-1}$ kelimesiyle verilen karedir (@sec:htpy-examples). Karesi, simidin karesinden yalnızca bir $a$ kenarının yönüyle ayrılır. Dört köşenin hepsi yine tek bir nokta olur ve iki harf bu noktada $a$ ve $b$ ilmeklerini verir. Bölüm 3, $K$'nin grubunu hesaplar. Orada kelime $a b a b^{-1} = 1$ bağıntısını, yani $b^{-1} a b = a^{-1}$ bağıntısını verir. Bölüm 3, $a$ ile $b$'nin değişmeli olmadığını gösterir, dolayısıyla $K$ ile $T^2$'nin grupları farklıdır.

$S^2$ küresinde ise kuzey kutbundaki bir ilmek, bir lastik bandın bir toptan kayıp çıkması gibi, kürenin üzerinden kutba büzülmelidir. Kısım 2.6 bunu, ilmek bir noktadan geçmiyorsa ispatlar. Genel durum dikkat ister, çünkü bir ilmek $S^2$'nin her noktasından geçebilir.

## Uçlar neden sabit kalır

$f$, $x_0$'dan $x_1$'e bir yol olsun. Şu formül
$$ H(s, t) = f((1 - t) s) $$
$f$'den $x_0$'daki sabit yola giden bir homotopidir. $H$ süreklidir, çünkü $f$'nin sürekli bir $I \times I \to I$ dönüşümüyle bileşkesidir. $t$ anındaki yol, $f$'nin $[0, 1 - t]$ üzerindeki kısmının $1 - t$ hızıyla gidilmesidir. Yani $I \to X$ dönüşümleri olarak, $X$'te $x_0$'dan başlayan bütün yollar homotoptur ve Bölüm 1'deki $\simeq$ bağıntısı simitteki ilmekler hakkında hiçbir şey görmez. $H$ homotopisi uç noktayı $f$ boyunca geriye, $x_0$'a taşır. Bunu yasaklar ve her $t$ için iki ucu da sabit tutarsak, @fig:fgrp-opening ile sorulan soru gerçek bir soru olur.

Uçları sabit tutmanın ikinci bir yararı vardır. $x_0$'daki iki ilmek art arda gidilebilir ve sonuç yine $x_0$'da bir ilmektir. Kısım 2.2 bunu bir çarpıma dönüştürür ve Kısım 2.3, ilmek sınıflarının bu çarpımla bir grup oluşturduğunu gösterir.

Taban noktasının hareket etmesine izin verip bir ilmeği, Bölüm 1'deki homotopiyle, bir $S^1 \to X$ dönüşümü olarak deforme etmek de mümkündür. Bu bağıntı daha kabadır. Kısım 2.4, bunun bir ilmeğin sınıfını yalnızca grupta bir eşlemeyle değiştirdiğini gösterir (@thm:fgrp-homotopy-invariance). Simitte grup değişmelidir. Bu yüzden orada iki bağıntı uyuşur ve meridyen, taban noktası hareket edebilse bile büzülmez.

::: check chk:fgrp-examples
1. @eq:fgrp-omega içindeki $\omega_3$ ilmeğini $\mathbb{C}$'de $\omega_1$'in bir kuvveti olarak yazın. $\omega_{-2}$, $(-1, 0)$ noktasından kaç kez geçer?
2. $f$, $x_0$'da bir ilmek olsun. $H(s, t) = f((1 - t) s)$ homotopisi $x_0$'daki ilmeklerin bir homotopisi midir, yani her $t$ için $H(1, t) = x_0$ olur mu?
3. Simidin karesinde $(0, 0)$'dan $(1, 1)$'e giden köşegen, @ex:fgrp-torus-loops örneğindeki hangi ilmektir?
:::
