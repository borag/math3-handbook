---
title: Toplamlar ve entropi gücü
source: content/P5-information-theory/10-gaussian-channel/08-gchn-epi.md
source_hash: "f2f2a690"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki bağımsız değişkeni toplayın. Toplam en az her biri kadar belirsiz olmalıdır, çünkü öteki toplanan gürültü gibi çalışır. Normal dağılımlar için daha fazlası doğrudur: varyanslar toplanır. Bu kısım birinci önermeyi ispatlar ve ikincisini de içeren daha güçlü bir önermeye bakar.

## Bir toplamın entropisi daha büyüktür

::: proposition prop:gchn-sum (Bir toplamın entropisi) {lean="none: not in Mathlib"}
$X$ ve $Y$, uysal yoğunlukları olan bağımsız değişkenler olsun. O zaman $X + Y$'nin uysal bir yoğunluğu vardır ve
$$ h(X + Y) \ge \max \big( h(X), h(Y) \big) . $$ {#eq:gchn-sum}
:::

::: proof
*Yoğunluk.* $f_X \le K$ ve $f_Y \le K$ ile $S = X + Y$ olsun. @thm:convolution-density gereğince $S$'nin yoğunluğu $f_S(s) = \int f_X(s - y) f_Y(y) \, dy \le K$'dir. Süreklidir, çünkü
$$ |f_S(s + d) - f_S(s)| \le K \int |f_X(u + d) - f_X(u)| \, du \to 0 \qquad \text{şu limitte: } d \to 0 . $$
Limiti görmek için $L$'yi, $|X| > L$ olasılığı küçük olacak kadar büyük alın. O zaman $[-L - 1, L + 1]$'in dışındaki kısım bütün $|d| \le 1$ için küçüktür. İçeride $f_X$ sınırlıdır ve sonlu sayıda sıçraması vardır, bu yüzden bu kısım 0'a yakınsar. Ayrıca $\mathbb{E} S^2 \le 2 \, \mathbb{E} X^2 + 2 \, \mathbb{E} Y^2$ sonludur.

*Pozitif bir yoğunluk.* $f_S$ yoğunluğu bazı yerlerde 0 olabilir. Bu yüzden $0 < \varepsilon < 1$ olsun, $\varphi$, $\mathcal{N}(0, 1)$'in yoğunluğu olsun ve $g$ şöyle tanımlansın:
$$ g = (1 - \varepsilon) f_S + \varepsilon \varphi . $$
Bu yoğunluk pozitiftir, süreklidir, sınırlıdır ve en az $\varepsilon \varphi$'dir. Demek ki bazı $a$ ve $b$ sayıları için $|\log g(s)| \le a + b s^2$ olur.

*$Y$'nin bir değeri.* $y$'yi sabitleyin. @prop:gchn-scaling gereğince $X + y$ değişkeninin uysal yoğunluğu $f_X(s - y)$, entropisi $h(X)$'tir. İkinci yoğunluk olarak $g$ alınınca @lem:gchn-tame ve @lem:gchn-divergence gereğince
$$ - \int f_X(s - y) \log g(s) \, ds \ge h(X) . $$ {#eq:gchn-one-value}

*$Y$ üzerinden ortalama.* $f_Y(y)$ ile çarpın ve integral alın. $(X, Y)$ çiftinin ortak yoğunluğu $f_X(x) f_Y(y)$'dir ve $\log g(X + Y)$'nin ortalaması sonludur. Demek ki @thm:jd-lotus gereğince sol taraf $-\mathbb{E} \log g(S)$ olur. Buradan
$$ h(X) \le - \int f_S(s) \log g(s) \, ds \le - \int f_S(s) \log \big( (1 - \varepsilon) f_S(s) \big) \, ds = h(S) - \log(1 - \varepsilon) . $$
$\varepsilon \to 0$ için bu $h(X) \le h(S)$'dir. $X$ ile $Y$ yer değiştirince de aynısı geçerlidir.
:::

$h(X + Y) - h(X)$ farkı, toplamın $Y$ hakkında verdiği bilgidir. Normal gürültü için onunla @eq:gchn-information olarak karşılaştık.

## Entropi gücü

Varyansı $\sigma^2$ olan normal bir değişken için $2^{2h} = 2 \pi e \sigma^2$'dir. Demek ki $2^{2h(X)}$ bir gücü ölçer ve $\frac1{2 \pi e} 2^{2h(X)}$'e $X$'in *entropi gücü* denir. Bu, entropisi $X$'inkiyle aynı olan normal dağılımın varyansıdır. @thm:gchn-gaussian-maximum gereğince en çok $\operatorname{Var} X$'tir.

Bağımsız değişkenler için varyanslar toplanır. Entropi güçleri en az bu kadar iyidir. Uysal yoğunlukları olan bağımsız $X$ ve $Y$ için **entropi gücü eşitsizliği** (entropy power inequality) şunu söyler:
$$ 2^{2h(X + Y)} \ge 2^{2h(X)} + 2^{2h(Y)} , $$ {#eq:gchn-epi}
ve eşitlik ancak ve ancak iki dağılım da normal ise geçerlidir. Shannon onu 1948'de ifade etti. Biz ispatlamıyoruz. İlk tam ispat Stam'ındır [@stam1959] ve Rioul birkaç ispatı karşılaştırır [@rioul2011]. Sağdaki iki terim de pozitif olduğundan @eq:gchn-epi, @prop:gchn-sum sonucundan daha güçlüdür.

::: example ex:gchn-two-uniforms (İki düzgün değişken)
$X$ ve $Y$ bağımsız olsun ve $[0, 1]$ üzerinde düzgün dağılsın, demek ki $h(X) = h(Y) = 0$'dır. @prop:gchn-sum, $h(X + Y) \ge 0$ verir. Entropi gücü eşitsizliği $2^{2h(X+Y)} \ge 2$, yani $h(X + Y) \ge 0.5$ verir. Toplamın $[0, 2]$ üzerinde üçgen biçimli bir yoğunluğu vardır ve $h(X + Y) = \frac12 \log e = 0.721$'dir (@exr:gchn-triangle). Demek ki $2^{2h(X + Y)} = e = 2.718$'dir.
:::

::: example ex:gchn-uniform-input (Düz bir girdinin bedeli)
Bir Gauss kanalının $X$ girdisi, 0 çevresindeki bir aralık üzerinde $\mathbb{E} X^2 = P$ olacak biçimde düzgün dağılsın. Aralığın uzunluğu $\sqrt{12P}$'dir, demek ki $2^{2h(X)} = 12P$'dir. @eq:gchn-epi gereğince
$$ I(X; Y) = h(X + Z) - h(Z) \ge \frac12 \log \frac{12 P + 2 \pi e N}{2 \pi e N} = \frac12 \log \Big( 1 + 0.703 \, \frac PN \Big) . $$
Bunu $C$ ile karşılaştırın. Kayıp, her $\frac PN$ oranı için kullanım başına $\frac12 \log \frac{2 \pi e}{12} = 0.255$ bitten azdır. Aralarındaki uzaklıklar eşit olan çok sayıda ince düzey bu girdiye yaklaşır.
:::

Eşitsizliğin geometride bir akrabası vardır. $\mathbb{R}^n$'deki iki $A$ ve $B$ cismi için $A + B$ bütün $a + b$ toplamlarının kümesi olsun. Brunn-Minkowski eşitsizliği, $A + B$'nin hacminin $n$'inci kökünün, $A$ ile $B$'nin hacimlerinin $n$'inci köklerinin toplamından küçük olmadığını söyler. İki yuvar eşitlik verir. Demek ki hacimleri verilen cisimler arasında toplamı en küçük olanlar yuvarlardır. Bu olgu, hacmine göre yüzeyi en küçük olanın yuvar olduğu izoperimetrik eşitsizliğin arkasındadır. Aynı biçimde, entropileri verilen bütün dağılımlar arasında $h(X + Y)$'si en küçük olanlar normal dağılımlardır. Normal dağılım yuvarın rolünü oynar. Rioul'un makalesi iki eşitsizliği de aynı yöntemle ispatlayan çalışmaların adını verir [@rioul2011].

::: check chk:gchn-epi
1. $X$ ve $Y$ bağımsız olsun ve dağılımları $\mathcal{N}(0, 1)$ olsun. @eq:gchn-sum eşitsizliğinin iki tarafını ve @eq:gchn-epi eşitsizliğinin iki tarafını hesaplayın.
2. $X$ ve $Y$ bağımsız ve uysal olmak üzere $h(X) = 1$ ve $h(Y) = 0$ olsun. @prop:gchn-sum ve @eq:gchn-epi, $h(X + Y)$ için hangi alt sınırları verir?
3. @prop:gchn-sum ispatı neden $f_S$'nin kendisini değil de $g$'yi kullanır?
4. $X$, $[0, 1]$ üzerinde düzgün olmak üzere $Y = -X$ olsun. $h(X + Y)$'ye ne olur ve hangi varsayım bozulur?
:::
