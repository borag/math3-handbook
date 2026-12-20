---
title: Koşullu varyans formülü
source: content/P1-probability/08-conditional-expectation/04-ce-variance.md
source_hash: "c2e45a11"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

On iki bitki üç çeşit toprakta yetişiyor, her toprakta dört bitki var. Bir ay sonra santimetre cinsinden boyları A toprağında 2, 3, 3, 4, B toprağında 4, 5, 7, 8 ve C toprağında 6, 8, 10, 12 oluyor. On iki boyun ortalaması 6'dır ve 6'dan sapmaların karelerinin ortalaması $\frac{104}{12} = \frac{26}{3}$'tür. Bu yayılım nereden geliyor?

Bir kısmı topraklardan gelir: grup ortalamaları 3, 6 ve 9 birbirinden farklıdır. Geri kalanı, her toprağın içindeki bitkilerden gelir, çünkü aynı toprakta bile bitkiler birbirinden farklıdır. Grup ortalamalarının 6 etrafındaki yayılımı $\frac13 (9 + 0 + 9) = 6$'dır. Grupların içindeki yayılımlar $\frac12$, $\frac52$ ve $5$'tir ve ortalamaları $\frac83$'tür. Ayrıca $6 + \frac83 = \frac{26}{3}$, yani toplam yayılımdır. @fig:ce-total-variance iki parçayı gösteriyor.

::: figure fig:ce-total-variance {fig=p1-total-variance width=1}
Grupların içindeki ve aralarındaki yayılım. (a) Üç toprakta on iki bitkinin boyları, her toprağın ortalaması (kısa çizgiler) ve bütün bitkilerin ortalaması (kesikli çizgi). (b) Bütün boyların varyansı $\frac{26}{3}$, toprakların içindeki varyansların ortalaması $\frac83$ ile toprakların ortalamalarının varyansı $6$'nın toplamıdır.
:::

Bu toplam bir rastlantı değildir. On iki bitkiden birini rastgele seçin, toprağına $X$, boyuna $Y$ deyin. O zaman $x$ toprağının grup ortalaması $\mathbb{E}[Y \mid X = x]$'tir ve $x$ toprağının içindeki yayılım, koşullu dağılımın bir varyansıdır. İki parça, koşullu varyansların bir ortalaması ile koşullu ortalamaların bir varyansıdır. Bu kısım, toplamın iki türden her $(X, Y)$ çifti için geçerli olduğunu ispatlar.

## Tanım

::: definition def:conditional-variance (Koşullu varyans)
$\mathbb{E}[Y^2] < \infty$ olsun, $X$ kesikli olsun ya da $(X, Y)$ çiftinin bir ortak yoğunluğu olsun ve $g(x) = \mathbb{E}[Y \mid X = x]$ olsun. $Y$'nin $X = x$ verildiğinde **koşullu varyans**ı (conditional variance), $Y$'nin koşullu dağılım altındaki varyansıdır:
$$ \operatorname{Var}(Y \mid X = x) = \mathbb{E}\big[(Y - g(x))^2 \mid X = x\big] = \mathbb{E}[Y^2 \mid X = x] - g(x)^2 . $$
$Y$'nin $X$ verildiğindeki koşullu varyansı, $\operatorname{Var}(Y \mid X) = v(X)$ rastgele değişkenidir. Burada $v(x) = \operatorname{Var}(Y \mid X = x)$'tir.
:::

$\operatorname{Var}(Y \mid X = x)$ ifadesinin ikinci biçimi, $\mathbb{P}(\cdot \mid X = x)$ olasılığı için @prop:variance-formula önermesidir. @prop:ce-take-out ile birlikte rastgele değişken şöyle yazılır: $\operatorname{Var}(Y \mid X) = \mathbb{E}\big[(Y - \mathbb{E}[Y \mid X])^2 \mid X\big] = \mathbb{E}[Y^2 \mid X] - \mathbb{E}[Y \mid X]^2$.

::: example ex:ce-variance-examples (Koşullu varyanslar)
1. Dört atış (Kısım 1): $X = x$ verildiğinde $Y$ değişkeni, $x$ ile iki hilesiz atışın tura sayısının toplamıdır. Bu yüzden $\operatorname{Var}(Y \mid X) = 2 \cdot \frac14 = \frac12$, yani bir sabittir.
2. İki otobüs (Kısım 2): $X = x$ verildiğinde $Y$ değişkeni, $x$ ile hızı 1 olan bir üstel sürenin toplamıdır. Bu yüzden $\operatorname{Var}(Y \mid X) = 1$.
3. Zar ve madenî paralar: $N = n$ verildiğinde $H$ sayısı, $n$ denemeli ve olasılığı $\frac12$ olan binom dağılımlıdır. Bu yüzden $\operatorname{Var}(H \mid N) = \frac{N}{4}$ (Bölüm 5).
4. $Y = h(X)$, $X$'in bir fonksiyonuysa $\operatorname{Var}(Y \mid X) = 0$ olur: $X$'i bildiğinizde $Y$ hakkında rastgele hiçbir şey kalmaz.
:::

## Formül

::: theorem thm:total-variance (Koşullu varyans formülü)
$\mathbb{E}[Y^2] < \infty$ olsun, $X$ kesikli olsun ya da $(X, Y)$ çiftinin bir ortak yoğunluğu olsun. O zaman şu eşitlik geçerlidir:
$$ \operatorname{Var}(Y) = \mathbb{E}\big[\operatorname{Var}(Y \mid X)\big] + \operatorname{Var}\big(\mathbb{E}[Y \mid X]\big) . $$
:::

::: proof
$g(x) = \mathbb{E}[Y \mid X = x]$ ve $v(x) = \operatorname{Var}(Y \mid X = x)$ olsun. Önce formüldeki bütün ortalamaların var olduğunu görelim. $Y^2$ değişkeninin bir beklenen değeri vardır, bu yüzden @thm:tower-rule gereğince $\mathbb{E}[Y^2 \mid X]$ değişkeninin de vardır ve ortalaması $\mathbb{E}[Y^2]$'dir. Bir varyans negatif değildir, bu yüzden $0 \le v(x) = \mathbb{E}[Y^2 \mid X = x] - g(x)^2$ olur ve hem $v(x)$ hem $g(x)^2$, 0 ile $\mathbb{E}[Y^2 \mid X = x]$ arasındadır. Dolayısıyla $v(X)$ ve $g(X)^2$ değişkenlerinin beklenen değerleri vardır.

Şimdi $\mathbb{E}[Y^2 \mid X] = v(X) + g(X)^2$ eşitliğinin ortalamasını alalım. Kule kuralı şunu verir:
$$ \mathbb{E}[Y^2] = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] . $$
Kule kuralı ayrıca $\mathbb{E}[g(X)] = \mathbb{E}[Y]$ eşitliğini de verir. İki taraftan $\mathbb{E}[Y]^2 = \mathbb{E}[g(X)]^2$ çıkarın ve @prop:variance-formula önermesini iki kez kullanın:
$$ \operatorname{Var}(Y) = \mathbb{E}[v(X)] + \mathbb{E}[g(X)^2] - \mathbb{E}[g(X)]^2 = \mathbb{E}[v(X)] + \operatorname{Var}(g(X)) . $$
:::

::: lean thm:total-variance
:::

İki terimin istatistikte adları vardır. $\mathbb{E}[\operatorname{Var}(Y \mid X)]$ grupların içindeki varyanstır, $\operatorname{Var}(\mathbb{E}[Y \mid X])$ ise gruplar arasındaki varyanstır. Varyans analizi yöntemi bu iki parçayı karşılaştırır.

İki terim de negatif değildir, bu yüzden teorem iki eşitsizlik verir. Birincisi, $\operatorname{Var}(\mathbb{E}[Y \mid X]) \le \operatorname{Var}(Y)$: koşullu ortalamalar $Y$'den daha az yayılır. Eşitlik, ancak ve ancak $\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$ olduğunda, yani $Y$ olasılık 1 ile $X$'in bir fonksiyonu olduğunda geçerlidir (@exr:ce-variance-zero). İkincisi, $\mathbb{E}[\operatorname{Var}(Y \mid X)] \le \operatorname{Var}(Y)$: ortalamada $X$'i bilmek $Y$'yi daha az belirsiz yapar.

## Çözümlü bir örnek: zar ve madenî paralar

$N$ hilesiz bir zar olsun, $H$ de hilesiz bir madenî paranın $N$ atışındaki tura sayısı olsun. $\operatorname{Var}(H)$'yi bulalım. @ex:ce-variance-examples örneğinin 3. maddesi gereğince $\operatorname{Var}(H \mid N) = \frac{N}{4}$ ve $\mathbb{E}[H \mid N] = \frac{N}{2}$'dir. Hilesiz bir zarda $\mathbb{E}[N] = \frac72$ ve $\operatorname{Var}(N) = \frac{35}{12}$'dir (Bölüm 4). Böylece şu bulunur:
$$ \operatorname{Var}(H) = \mathbb{E}\Big[\frac{N}{4}\Big] + \operatorname{Var}\Big(\frac{N}{2}\Big) = \frac{7}{8} + \frac14 \cdot \frac{35}{12} = \frac{42}{48} + \frac{35}{48} = \frac{77}{48} \approx 1.60 . $$
İçerideki parça $\frac78$ madenî paraların gürültüsüdür, aradaki parça $\frac{35}{48}$ ise zardan gelir.

::: pitfall pit:ce-variance-each-value (Ortalamada daha az yayılım, her değer için değil)
Teorem, $\operatorname{Var}(Y \mid X = x)$ değerinin $x$ üzerinden ortalamada $\operatorname{Var}(Y)$'yi aşmadığını söyler, her $x$ için değil. $X = 1$ olasılık 0.9 ile olsun ve o zaman $Y = 0$ olsun. $X = 0$ olasılık 0.1 ile olsun ve o zaman $Y = \pm 10$ olsun, her biri $\frac12$ olasılıkla. O zaman $\operatorname{Var}(Y) = 10$ olur ama $\operatorname{Var}(Y \mid X = 0) = 100$'dür. Nadir bir olayın haberi sizi daha az emin yapabilir. Ayrıca formülde $\operatorname{Var}(\mathbb{E}[Y \mid X])$, yani koşullu ortalamanın varyansı vardır; formül iki kez $\mathbb{E}[\operatorname{Var}(Y \mid X)]$ içermez.
:::

::: check chk:ce-variance
1. On iki bitki için her toprakta $\operatorname{Var}(Y \mid X = x)$ değerini hesaplayın ve girişteki üç sayıyı kontrol edin.
2. $X$, $(0, 1)$ üzerinde düzgün olsun ve $X = x$ verildiğinde $Y$, $(0, x)$ üzerinde düzgün olsun. @thm:total-variance ile $\operatorname{Var}(Y)$'yi bulun.
3. $X$ ve $Y$ bağımsızsa $\operatorname{Var}(\mathbb{E}[Y \mid X]) = \operatorname{Var}(Y)$ olabilir mi? Ne zaman?
:::
