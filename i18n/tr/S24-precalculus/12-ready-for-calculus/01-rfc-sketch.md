---
title: "Bir grafiği parçalarından çizmek"
source: content/S24-precalculus/12-ready-for-calculus/01-rfc-sketch.md
source_hash: "c36f85d4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir grafik çizim programı eğrinin yalnızca bir penceresini gösterir ve eğrinin neden bu biçimde olduğunu bize söyleyemez. Elle yapılan bir çizim, ispatlayabileceğimiz birkaç bilgiyi toplar ve onları bir tabloyla birleştirir. Bu kısımda $y = x^2 e^{-x}$ eğrisini ve $\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsini çizeceğiz.

## Çizim için bir plan

Bölüm 1'deki on iki temel fonksiyondan kurulmuş bir fonksiyon için $y = f(x)$ grafiğini çizerken beş soru sorun.

1. *Tanım kümesi.* $f$ nerede tanımlıdır? @sec:nfo-domain-hunt kısmındaki üç koşulu kullanın: payda sıfır olmaz, çift dereceli kökün içi negatif olmaz, logaritması alınan sayı pozitif olur.
2. *Sıfırlar ve işaret.* $f(x) = 0$ nerede olur, $f$ nerede pozitif ya da negatiftir? Çarpanların bir [[sign-chart|işaret tablosu]] bunu cevaplar.
3. *Simetri.* $f$ çift mi, tek mi? O zaman işin yarısı yeter.
4. *Uçlar.* Sola ve sağa çok uzakta, ayrıca tanım kümesinde olmayan noktaların yakınında ne olur? Bölüm 8'deki büyüme merdiveni hangi çarpanın baskın çıkacağını belirler.
5. *Tablo.* Değerleri hesaplayın, ilk dört cevabın şüphe bıraktığı yerlerde daha çok değer hesaplayın ve noktaları düzgün bir eğriyle birleştirin.

İlk dört soru grafiğin iskeletini verir, tablo da onu doldurur.

## Uçlar ve büyüme merdiveni

Bölüm 8'deki merdiven, her $k \ge 1$ doğal sayısı ve her $b > 1$ için $\frac{n^k}{b^n} \to 0$ olduğunu söyler. Çizim için bunu her büyük gerçek $x$ için isteriz. Her $\varepsilon > 0$ toleransı için, her $x > X$ olduğunda $|f(x) - L| < \varepsilon$ olmasını sağlayan bir $X$ sayısı varsa $f(x)$ *$x$ büyürken $L$'ye yakınsar* deriz. Bu, @sec:sql-tends kısmındaki tanımdır; yalnızca $n$ indisinin yerinde gerçek bir $x$ vardır. N1 bunu ayrıntılı biçimde inceler.

::: proposition prop:rfc-ends (Kuvvetler e üzeri x karşısında kaybeder)
Her $k \ge 1$ doğal sayısı için $x^k e^{-x}$, $x$ büyürken 0'a yakınsar.
:::

::: proof
$x \ge 1$ olsun ve $n$, $n \le x < n + 1$ olan doğal sayı olsun. O zaman $x^k < (n + 1)^k$ ve $e^{-x} \le e^{-n}$ olur, dolayısıyla şu eşitsizlik geçerlidir:
$$ 0 < x^k e^{-x} < (n + 1)^k e^{-n} = e \cdot \frac{(n + 1)^k}{e^{n+1}}. $$
$b = e$ ile @prop:sql-ladder gereğince $\frac{m^k}{e^m}$ dizisi 0'a yakınsar. Böylece verilen bir $\varepsilon$ için her $m \ge N$ olduğunda $e \cdot \frac{m^k}{e^m} < \varepsilon$ olacak bir $N$ vardır. Her $x > N$ için $n + 1 > N$ olur ve o zaman $x^k e^{-x} < \varepsilon$ olur.
:::

Solda, $x \le -1$ için $x^2 e^{-x} \ge e^{|x|}$ olur ve bu, @thm:gsq-size gereğince her düzeyi aşar.

## e üzeri x'in teğetinden iki eşitsizlik

Analiz, bir tümseğin en yüksek noktasını eğimlerle bulur. Biz onu burada tek bir eşitsizlikle bulacağız. S18'de @fig:enum-above, $e^x$ grafiğinin $(0, 1)$ noktasındaki teğet doğrusu $y = 1 + x$'in üstünde kaldığını gösterdi ve @prop:enum-above bunu $\pm\frac1k$ noktalarında ispatladı. Şimdi bunu her $x$ için ispatlıyoruz.

::: lemma lem:rfc-exp-line (Grafik teğetinin üstünde)
Her $x$ gerçek sayısı için $e^x \ge 1 + x$ olur ve eşitlik yalnızca $x = 0$ için sağlanır.
:::

::: proof
$x \le -1$ için sağ taraf en çok 0'dır ve sol taraf pozitiftir. $x > -1$ olsun. Her $n \ge 1$ doğal sayısı için $r = \frac{x}{n}$ sayısı $-1$'den büyüktür, bu yüzden Bernoulli eşitsizliği @prop:dbl-bernoulli şunu verir:
$$ \left(1 + \frac{x}{n}\right)^n \ge 1 + n \cdot \frac{x}{n} = 1 + x. $$
$n$ büyürken sol taraf $e^x$'e yakınsar; bu, $x$ oranıyla @def:enum-continuous tanımındaki sürekli bileşik faizdir. S18 bunu $x > 0$ için ispatladı, N1 her $x$ için ispatlar. Hepsi en az $1 + x$ olan sayıların limiti de en az $1 + x$'tir, yani $e^x \ge 1 + x$ olur. $x \ne 0$ ve $x > -2$ için bunu her iki tarafın pozitif olduğu $\frac{x}{2}$ sayısına uygulayıp karesini alın: $e^x \ge \left(1 + \frac{x}{2}\right)^2 = 1 + x + \frac{x^2}{4} > 1 + x$. $x \le -2$ için eşitsizlik ilk satır gereğince kesindir.
:::

::: lemma lem:rfc-log-bounds (Logaritma için sınırlar)
Her $x > -1$ için şu eşitsizlikler geçerlidir:
$$ \frac{x}{1 + x} \le \ln(1 + x) \le x, $$
eşitlik yalnızca $x = 0$ için sağlanır.
:::

::: proof
$y = \ln(1 + x)$ olsun, yani $e^y = 1 + x$. @lem:rfc-exp-line, $1 + x \ge 1 + y$ verir; bu, sağdaki eşitsizliktir. $x$ yerine $-y$ konursa $\frac{1}{1 + x} = e^{-y} \ge 1 - y$ elde edilir, dolayısıyla $y \ge 1 - \frac{1}{1 + x} = \frac{x}{1 + x}$ olur. Adımlardan herhangi birinde eşitlik için $y = 0$, yani $x = 0$ gerekir.
:::

## x kare çarpı e üzeri eksi x'in grafiği

::: example ex:rfc-milestone (Kitabın ana çizimi)
$f(x) = x^2 e^{-x}$ grafiğini çizin.

*Tanım kümesi.* Bütün gerçek sayılar.

*Sıfırlar ve işaret.* $e^{-x} > 0$ olduğundan $f(0) = 0$ ve her $x \ne 0$ için $f(x) > 0$ olur. Grafik orijinde $x$ eksenine dokunur ve başka yerlerde onun üstünde kalır.

*Simetri.* $f(-1) = e$ ve $f(1) = \frac1e$ olduğundan $f$ ne çifttir ne de tektir.

*Uçlar.* @prop:rfc-ends gereğince $x$ ekseni sağda yatay bir asimptottur. Solda $f(x)$ her düzeyi aşar.

*Tablo.* Sağda grafik 0'dan başlar, yükselir ve 0'a doğru geri iner, yani bir en yüksek noktası vardır. Tablo onu $x = 2$ civarında bulur.

| $x$ | $-1$ | $-0.5$ | 0 | 0.5 | 1 | 1.5 | 2 | 2.5 | 3 | 4 | 6 | 8 |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| $f(x)$ | 2.718 | 0.412 | 0 | 0.152 | 0.368 | 0.502 | 0.541 | 0.513 | 0.448 | 0.293 | 0.089 | 0.021 |

@fig:rfc-pieces iskeleti ve bitmiş çizimi gösterir.
:::

::: figure fig:rfc-pieces {fig=s24-rfc-pieces width=1}
(a) $y = x^2 e^{-x}$ çiziminin iskeleti: orijinde bir sıfır, eksenin altında hiç nokta yok, solda dik bir yükseliş ve sağda eksene doğru yavaş bir iniş. (b) Değer tablosu, düzgün bir eğriyle birleştirilmiş; en yüksek nokta sağda $(2, 0.541)$ noktasıdır.
:::

Tablo $x = 2$'de bir tümseğin tepesi olduğunu düşündürür ama bir tablo $x = 1.97$'de daha yüksek bir nokta olma ihtimalini dışlayamaz. İki lemma bunu çözer.

::: proposition prop:rfc-hump (Aşağı, yukarı, aşağı)
$f(x) = x^2 e^{-x}$ fonksiyonu $x \le 0$ için azalır, $0 \le x \le 2$ için artar ve $x \ge 2$ için azalır. Dolayısıyla $x \ge 0$ için en büyük değeri $f(2) = \frac{4}{e^2} = 0.541\ldots$ olur.
:::

::: proof
$s < t \le 0$ için hem $t^2 < s^2$ hem de $e^{-t} < e^{-s}$ olur, yani $f(t) < f(s)$ olur.

Şimdi $0 < s < t$ olsun ve $f(t)$ ile $f(s)$'yi şu eşitlikle karşılaştıralım:
$$ \ln\frac{f(t)}{f(s)} = 2\ln\frac{t}{s} - (t - s). $$
$u = \frac{t - s}{s} > 0$ alın; o zaman $\frac{t}{s} = 1 + u$ ve $\frac{u}{1 + u} = \frac{t - s}{t}$ olur. $u \ne 0$ olduğundan @lem:rfc-log-bounds kesin eşitsizliklerle şunu verir:
$$ \frac{t - s}{t} < \ln\frac{t}{s} < \frac{t - s}{s}. $$
$t \le 2$ ise soldaki eşitsizlik $2\ln\frac{t}{s} > \frac{2}{t}(t - s) \ge t - s$ verir, yani $f(t) > f(s)$ olur. $s \ge 2$ ise sağdaki eşitsizlik $2\ln\frac{t}{s} < \frac{2}{s}(t - s) \le t - s$ verir, yani $f(t) < f(s)$ olur. $s = 0$ durumu, $f(0) = 0 < f(t)$ olduğu için doğrudur.
:::

Böylece grafik sol üstten iner, en alçak noktası $(0, 0)$'da eksene dokunur, $(2, 0.541)$ noktasına tırmanır ve eksene doğru yeniden alçalır. Bölüm 9 bu tür noktaları eğimlerle bulur: düzgün bir tümseğin tepesinde eğim 0'dır.

## Elips

Bölüm 4'teki elips bir fonksiyonun grafiği değildir ama aynı sorular işe yarar.

::: example ex:rfc-ellipse (Elips parçalarından)
$\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsini çizin.

*Eğrinin bulunabileceği yer.* $\frac{y^2}{4} \ge 0$ olduğundan her noktada $\frac{x^2}{9} \le 1$ olur, yani $|x| \le 3$. Aynı biçimde $|y| \le 2$.

*Sıfırlar.* $y = 0$ için $x = \pm 3$, $x = 0$ için $y = \pm 2$ bulunur: dört tepe noktası.

*Simetri.* Denklem, $x$ yerine $-x$ ya da $y$ yerine $-y$ konunca değişmez. Bu yüzden $x \ge 0$, $y \ge 0$ olan çeyrek yeter.

*Tablo.* Bu çeyrekte $y = \frac23\sqrt{9 - x^2}$ olur:

| $x$ | 0 | 1 | 2 | 2.5 | 3 |
|---|---|---|---|---|---|
| $y$ | 2 | 1.886 | 1.491 | 1.106 | 0 |

Değerler önce yavaş, eğrinin dikleştiği $x = 3$ yakınında hızlı düşer. Odaklar $(\pm c, 0)$ noktalarındadır ve $c^2 = 9 - 4 = 5$ olduğundan $c = \sqrt5 = 2.236$ olur. @fig:rfc-ellipse sonucu gösterir.
:::

::: figure fig:rfc-ellipse {fig=s24-rfc-ellipse width=0.65}
$\frac{x^2}{9} + \frac{y^2}{4} = 1$ elipsi kutusu içinde. Koyu noktalar tablodan gelir, açık noktalar eksenlere göre yansımalarıdır, çarpılar da $(\pm\sqrt5, 0)$ odaklarını gösterir.
:::

::: pitfall pit:rfc-window (Tek bir pencere ya da tek bir tablo biçimi gizleyebilir)
$-10 \le x, y \le 10$ penceresinde $x^2 e^{-x}$ grafiği, $y$ eksenine yakın yerde bir duvar, sağda ise düz bir çizgidir: tümsek görülemeyecek kadar alçaktır. Tam sayılardaki bir tablo da yanıltabilir: $\sin(\pi x)$ her tam sayıda 0'dır ama $x = \frac12$'de 1'dir. Önce iskeleti bulun, pencereyi ve tabloyu ondan seçin.
:::

::: check chk:rfc-sketch
1. $f(x) = x e^{-x}$ için tanım kümesini, sıfırları ve işareti bulun, iki uçta ne olduğunu söyleyin.
2. $g(x) = x^2 e^{-x^2}$ çift mi, tek mi, yoksa ikisi de değil mi? Bu, bir çizimde neyi kazandırır?
3. $x = 30$'da hangisi daha büyüktür: $x^5$ mi, $e^x$ mi? $x$ büyürken hangisi baskın çıkar?
4. $\frac{x^2}{16} + y^2 = 1$ elipsini çizin: kutusunu, tepe noktalarını ve odaklarını verin.
:::
