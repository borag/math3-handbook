---
title: "Alt harmonik fonksiyonlar"
source: content/N9-partial-differential-equations/03-laplace-equation/08-plp-subharmonic.md
source_hash: "c44e7a5f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Ortalamanın altında

Maksimum ilkesi, ortalama değer özelliğinin yalnızca bir yarısını, $u(x) \le M_u(x, r)$ eşitsizliğini kullanır. Bu eşitsizliği sağlayan fonksiyonlar harmonik olanlardan daha esnektir. İki fonksiyonun büyük olanını alabilir ya da bir fonksiyonu bir yuvarın içinde değiştirebiliriz.

::: definition def:plp-subharmonic (Alt harmonik fonksiyon)
$v \colon U \to \mathbb{R}$ sürekli bir fonksiyon olsun. Her $x \in U$ için şu iki koşulu sağlayan bir $r_x > 0$ yarıçapı varsa $v$'ye **alt harmonik fonksiyon** (subharmonic function) denir: $\bar B(x, r_x) \subseteq U$'dur ve
$$ v(x) \le M_v(x, r) \qquad \text{şu değerler için: } 0 < r \le r_x . $$ {#eq:plp-subharmonic}
$-v$ alt harmonikse $v$ fonksiyonu üst harmoniktir.
:::

::: lean def:plp-subharmonic
:::

Bir harmonik fonksiyon hem alt harmonik hem üst harmoniktir. Bir boyutta bu eşitsizlik, kirişlerinin altında kalan dışbükey fonksiyonları betimler. $\mathbb{R}^n$'de, şimdi göstereceğimiz gibi, bir alt harmonik fonksiyon harmonik fonksiyonların altında kalır.

::: proposition prop:plp-subharmonic-rules (Alt harmonik fonksiyonlar için kurallar) {lean="none: needs the spherical mean of a subharmonic function in R^n and the maximum principle, which Mathlib does not have"}
$v$ ve $w$, $U$ üzerinde alt harmonik olsun.

1. $\max(v, w)$ ve, $a, b \ge 0$ olmak üzere, $av + bw$ fonksiyonları $U$ üzerinde alt harmoniktir.
2. $C^2$ sınıfından bir $v$ fonksiyonu, ancak ve ancak $U$ üzerinde $\Delta v \ge 0$ ise $U$ üzerinde alt harmoniktir.
3. $U$ bağlantılıysa ve $v$'nin $U$'nun bir noktasında maksimumu varsa $v$ sabittir.
4. (Karşılaştırma) $U$ sınırlı ve boştan farklı olsun. $v$ ve $h$, $\bar U$ üzerinde sürekli, $h$, $U$ üzerinde harmonik olsun ve $\partial U$ üzerinde $v \le h$ olsun. O zaman $U$ üzerinde $v \le h$'dir.
:::

::: proof
*Madde 1.* $r$, $x$'teki iki yarıçapın küçük olanından büyük olmasın. O zaman $v(x) \le M_v(x, r) \le M_{\max(v, w)}(x, r)$'dir ve aynısı $w$ için de geçerlidir. Demek ki $v(x)$ ve $w(x)$'in büyük olanı en çok bu ortalamadır. $av + bw$ için iki eşitsizliği toplayın.

*Madde 2.* $\Delta v \ge 0$ ise @lem:plp-mean-derivative gereğince $M_v(x, r)$, $r$'ye göre azalmaz. $r \to 0$ için limiti $v(x)$'tir, dolayısıyla $v(x) \le M_v(x, r)$'dir. Bir $x$'te $\Delta v(x) < 0$ ise $x$ çevresindeki bir yuvar üzerinde $\Delta v < 0$'dır. Demek ki ortalama küçük $r$ için kesin azalır ve $M_v(x, r) < v(x)$'tir. O zaman $v$ alt harmonik değildir.

*Madde 3.* $M$ maksimum olsun ve $W = \{ v = M \}$ olsun; bu küme $U$ içinde kapalıdır. $x \in W$ ve $0 < r \le r_x$ için $M - v \ge 0$'ın $\partial B(x, r)$ üzerindeki ortalaması en çok $M - v(x) = 0$'dır. $M - v$ sürekli olduğundan bu kürelerin her birinde, dolayısıyla $\bar B(x, r_x)$ üzerinde, $v = M$'dir. Buradan $W$ açıktır ve $W = U$'dur.

*Madde 4.* $v - h$ fonksiyonu madde 1 gereğince alt harmoniktir, çünkü $-h$ harmoniktir. @thm:plp-strong-maximum teoreminin 2. maddesinin ispatı yalnızca madde 3'ün ifadesini kullanır. Demek ki $v - h$'nin $\bar U$ üzerindeki maksimumuna $\partial U$ üzerinde ulaşılır; orada bu fonksiyon en çok $0$'dır.
:::

Adı veren madde 4'tür: bir alt harmonik fonksiyon, sınır değerleri aynı olan harmonik fonksiyonun altında kalır.

::: example ex:plp-subharmonic (Alt harmonik fonksiyonlar)
- $|x|^2$ alt harmoniktir, çünkü Laplasyeni $2n$'dir.
- $u$ harmonikse $|u| = \max(u, -u)$ alt harmoniktir. $u^2$ de öyledir, çünkü $\Delta (u^2) = 2|\nabla u|^2 + 2u \Delta u = 2|\nabla u|^2$'dir.
- $\mathbb{R}^3 \setminus \{0\}$ üzerindeki $\max(-1, -1/|x|)$ fonksiyonu alt harmoniktir. $|x| \le 1$ için $-1$'dir, dolayısıyla $0$'daki $-1$ değeriyle $\mathbb{R}^3$ üzerinde alt harmoniktir. @eq:plp-newton gereğince bu, $1$ yarıçaplı bir kabuğun potansiyelinin eksi işaretlisidir.
- İki harmonik fonksiyonun küçük olanı alt harmonik olmayabilir. $-|x_1| = \min(x_1, -x_1)$ için $0$ çevresindeki bir küre üzerindeki ortalama negatiftir, $0$'daki değer ise $0$'dır.
:::

## Bir yuvar üzerindeki yükseltme

$v$ alt harmonik olsun ve bir yuvarın içinde $v$'nin yerine, küre üzerindeki değerleri aynı olan harmonik fonksiyonu koyun. Yeni fonksiyon $v$'den büyük ya da ona eşittir, hâlâ alt harmoniktir ve yuvarda harmoniktir.

::: proposition prop:plp-lift (Harmonik yükseltme) {lean="none: needs the Poisson integral for a ball in R^n, which Mathlib does not have"}
$v$, $U$ üzerinde alt harmonik olsun ve $B$, $\bar B \subset U$ olan bir açık yuvar olsun. $\bar B$ üzerinde sürekli, $B$ üzerinde harmonik ve $\partial B$ üzerinde $h = v$ olan bir $h$ fonksiyonunun var olduğunu varsayalım. Şunu alın:
$$ V = h \ \text{ şurada: } B , \qquad V = v \ \text{ şurada: } U \setminus B . $$ {#eq:plp-lift}

1. $V$ fonksiyonu $U$ üzerinde sürekli ve alt harmoniktir, $B$ üzerinde harmoniktir ve $v \le V$'dir.
2. $w$, $U$ üzerinde $v \le w$ olan bir alt harmonik fonksiyonsa ve $w$'nin $B$ üzerindeki yükseltmesi $W$ ise $V \le W$'dir.
3. $B$'nin $x$ merkezi ve $r$ yarıçapı için $v(x) \le M_v(x, r)$'dir.
:::

::: proof
*Madde 1.* İki tanım $\partial B$ üzerinde uyuşur, dolayısıyla $V$ süreklidir. $B$ üzerinde @prop:plp-subharmonic-rules önermesinin 4. maddesi gereğince $B$ üzerinde $v \le h$'dir. Demek ki $U$ üzerinde $v \le V$'dir. $x \in B$ ise $V$, $x$'in yakınında harmoniktir ve @eq:plp-subharmonic, $V$ için küçük bir yarıçapla geçerlidir. $x \in U \setminus B$ ise $r \le r_x$ için şu geçerlidir:
$$ V(x) = v(x) \le M_v(x, r) \le M_V(x, r) . $$

*Madde 2.* $U \setminus B$ üzerinde $V = v \le w = W$'dir. $\partial B$ üzerinde bu, $V \le W$ verir. İkisi de $B$ üzerinde harmoniktir ve @prop:plp-subharmonic-rules önermesinin 4. maddesi $B$ üzerinde $V \le W$ verir.

*Madde 3.* $v(x) \le h(x)$'tir. @thm:plp-mean-value teoreminin son iddiası gereğince $h(x) = M_h(x, r) = M_v(x, r)$'dir.
:::

$V$ fonksiyonuna $v$'nin $B$ üzerindeki **harmonik yükseltme**si (harmonic lift) denir. Varsayım, sürekli veriler için bir yuvarda Dirichlet probleminin bir çözümünü ister. Düzlemde böyle bir çözümün var olduğunu N5 ispatlar (@thm:harm-dirichlet-disc). $\mathbb{R}^n$'de bunu Bölüm 4, yuvar için Poisson formülüyle ispatlar. O ispat bu bölümün ortalama değer özelliğini ve maksimum ilkesini kullanır. Bu kısımdan hiçbir şey kullanmaz, dolayısıyla döngüsel bir akıl yürütme yoktur.

Bu bilindiğinde madde 3, $U$ içindeki her kapalı yuvar için geçerlidir. Demek ki @def:plp-subharmonic tanımındaki küçük yarıçapların yerine, $\bar B(x, r) \subset U$ olan bütün yarıçaplar konabilir. Tanım küçük olanları kullanır, çünkü onlarla madde 1'in ispatı kısadır.

::: example ex:plp-lift (Düzlemde bir yükseltme)
$\mathbb{R}^2$ üzerinde $v(x) = |x_1|$ olsun ve $B$ birim disk olsun. Sınır değerleri $|\cos \theta|$'dır ve Fourier serisi $\frac{2}{\pi} + \frac{4}{\pi} \sum_{k \ge 1} \frac{(-1)^{k+1}}{4k^2 - 1} \cos 2k\theta$'dır. Demek ki $B$'deki yükseltme şudur:
$$ h(r \cos\theta, r \sin\theta) = \frac{2}{\pi} + \frac{4}{\pi} \sum_{k=1}^\infty \frac{(-1)^{k+1}}{4k^2 - 1} \, r^{2k} \cos 2k\theta . $$ {#eq:plp-lift-example}
Seri $\bar B$ üzerinde düzgün yakınsar ve her terimi harmoniktir. Merkezde değer $0$'dan, $|\cos \theta|$'nın ortalaması olan $\frac{2}{\pi} = 0.637$'ye yükselir. @fig:plp-lift, $v$ ve $V$'yi bir doğru üzerinde gösteriyor.
:::

::: figure fig:plp-lift {fig=n9-plp-lift width=0.8}
$v = |x_1|$ alt harmonik fonksiyonu (kesikli) ve birim disk üzerindeki $V$ harmonik yükseltmesi (düz çizgi), $x_2 = 0$ doğrusu üzerinde. Diskin dışında ikisi aynıdır. Yükseltme $0$'daki kırığı yok eder ve $x_1 = \pm 1$'de yeni, daha küçük kırıklar oluşturur.
:::

## Yükseltme ne işe yarar

$g$, sınırlı bir $U$ kümesinin sınırı üzerinde sürekli olsun. $\bar U$ üzerinde sürekli, $U$ üzerinde alt harmonik ve $\partial U$ üzerinde $v \le g$ olan bütün $v$ fonksiyonlarını düşünün. Karşılaştırma gereğince bunların her biri, varsa, Dirichlet probleminin çözümünün altında kalır. Perron'un düşüncesi, her noktada bütün bu $v$'lerin supremumunu almaktı [@perron1923]. İki fonksiyonun maksimumu ve yükseltme aile içinde kalır; Harnack ilkesi de supremumun harmonik olduğunu gösterir. Bölüm 4 bunu gerçekleştirir.

::: check chk:plp-subharmonic
1. Hangi gerçek $a$'lar için $x_1^2 + a x_2^2$, $\mathbb{R}^2$ üzerinde alt harmoniktir?
2. $v$, bağlantılı bir küme üzerinde alt harmonik olsun ve küçük bir yuvar üzerinde $v = 0$ olsun. $v$ her yerde $0$ olmak zorunda mıdır?
3. $|x|^2$'nin birim yuvar üzerindeki harmonik yükseltmesini bulun.
:::
