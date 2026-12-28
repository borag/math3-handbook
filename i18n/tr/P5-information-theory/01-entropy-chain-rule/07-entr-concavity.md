---
title: Entropi içbükeydir
source: content/P5-information-theory/01-entropy-chain-rule/07-entr-concavity.md
source_hash: "f5de92b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kutuda iki madenî para duruyor. Birincisi 0.1 olasılıkla, ikincisi 0.9 olasılıkla tura gelir. Bakmadan birini alın ve atın. Sonuç hilesiz bir atıştır: turanın olasılığı $\frac12 \cdot 0.1 + \frac12 \cdot 0.9 = \frac12$ olur. Paraların her birinin entropisi 0.469'dur, ama karışımın entropisi 1'dir. Karıştırmak bir dağılımı daha az kesin yapar. Bu kısım bunun her zaman böyle olduğunu ispatlar ve artışı sınırlar.

$\mathcal{X}$ üzerindeki iki $p$ ve $q$ dağılımı ile bir $\lambda \in [0, 1]$ sayısı için $\lambda p + (1 - \lambda) q$ karışımı, olasılıkları $\lambda p(x) + (1 - \lambda) q(x)$ olan dağılımdır. Bu dağılıma sahip bir harfi iki adımda elde edersiniz: bir $J$ parası $p$ ile $q$ arasında seçim yapar, sonra harf seçilen dağılımdan çekilir.

::: theorem thm:entr-concave (Entropi içbükeydir) {lean="none: planned, from Real.concaveOn_negMulLog"}
$p$ ve $q$ sonlu bir alfabe üzerinde dağılımlar olsun ve $0 \le \lambda \le 1$ olsun. O zaman
$$ H(\lambda p + (1 - \lambda) q) \ge \lambda H(p) + (1 - \lambda) H(q) , $$
ve eşitlik ancak ve ancak $\lambda = 0$, $\lambda = 1$ veya $p = q$ ise geçerlidir.
:::

::: proof
$\lambda = 0$ ve $\lambda = 1$ için iki taraf aynıdır. $0 < \lambda < 1$ olsun. $J$, $\lambda$ olasılıkla 1 ve $1 - \lambda$ olasılıkla 2 olsun. $J = 1$ verildiğinde $X$'in dağılımı $p$, $J = 2$ verildiğinde $q$ olsun. O zaman $X$'in dağılımı $\lambda p + (1 - \lambda) q$ olur ve $H(X \mid J) = \lambda H(p) + (1 - \lambda) H(q)$ olur. Demek ki iddia $H(X) \ge H(X \mid J)$ eşitsizliğidir ve bu da @thm:entr-conditioning teoremidir. Eşitlik ancak ve ancak $X$ ve $J$ bağımsız ise geçerlidir. Bu, iki koşullu dağılımın, yani $p$ ve $q$'nun eşit olması demektir.
:::

Aynı ispat daha çok sayıda dağılım için de işe yarar. $J$, $1, \ldots, k$ değerlerini $\lambda_1, \ldots, \lambda_k > 0$ olasılıklarıyla alıyorsa $H(\lambda_1 p_1 + \cdots + \lambda_k p_k) \ge \lambda_1 H(p_1) + \cdots + \lambda_k H(p_k)$ olur ve eşitlik ancak ve ancak bütün $p_j$ dağılımları eşit ise geçerlidir.

Karışım ne kadar kazanabilir? En çok, seçimi yapan paranın entropisi kadar.

::: proposition prop:entr-mixing (Bir karışım için üst sınır) {lean="none: planned"}
$p$ ve $q$ sonlu bir alfabe üzerinde dağılımlar olsun ve $0 \le \lambda \le 1$ olsun. O zaman
$$ H(\lambda p + (1 - \lambda) q) \le \lambda H(p) + (1 - \lambda) H(q) + h(\lambda) , $$
ve eşitlik ancak ve ancak $\lambda = 0$, $\lambda = 1$ veya $p$ ile $q$'nun destekleri ayrık ise geçerlidir.
:::

::: proof
$\lambda = 0$ ve $\lambda = 1$ için iki taraf aynıdır, çünkü $h(0) = h(1) = 0$. $0 < \lambda < 1$, $\mu = 1 - \lambda$ ve $r = \lambda p + \mu q$ olsun. O zaman $r(x) \ge \lambda p(x)$ ve $r(x) \ge \mu q(x)$ olur. $H(r)$'yi biri $p$'nin desteği, öbürü $q$'nun desteği üzerinden olmak üzere iki toplama ayırın:
$$ H(r) = \sum_x \lambda p(x) \log \frac1{r(x)} + \sum_x \mu q(x) \log \frac1{r(x)} \le \sum_x \lambda p(x) \log \frac1{\lambda p(x)} + \sum_x \mu q(x) \log \frac1{\mu q(x)} . $$
$\log \frac1{\lambda p(x)} = \log \frac1\lambda + \log \frac1{p(x)}$ olduğundan sağdaki birinci toplam $\lambda \log \frac1\lambda + \lambda H(p)$'dir. Aynı şekilde ikincisi $\mu \log \frac1\mu + \mu H(q)$'dur. Hepsinin toplamı $\lambda H(p) + \mu H(q) + h(\lambda)$ eder. Eşitlik ancak ve ancak $p$'nin desteği üzerinde $r(x) = \lambda p(x)$ ve $q$'nun desteği üzerinde $r(x) = \mu q(x)$ ise geçerlidir. Bu, hiçbir harf için hem $p(x) > 0$ hem $q(x) > 0$ olmadığını söyler.
:::

@fig:entr-concave, üç harf üzerindeki iki dağılım için her iki sınırı gösteriyor. Karışımın entropisi kirişin üzerinde başlar ve biter. Arada, kirişin en çok $h(\lambda)$ kadar yukarısında bulunur.

::: figure fig:entr-concave {fig=p5-entr-concave width=0.9}
$\lambda p + (1 - \lambda) q$ karışımının $p = (0.8, 0.2, 0)$ ve $q = (0, 0.1, 0.9)$ için entropisi, iki sınırının arasında. $\lambda = \frac12$ için üç değer 0.595, 1.458 ve 1.595'tir. Üst sınıra ulaşılmaz, çünkü her iki dağılım da ikinci harfe bir olasılık verir.
:::

## İki olasılığı birbirine yaklaştırmak

Olasılığı yüksek bir harften biraz olasılık alın ve onu olasılığı daha düşük bir harfe verin. O zaman entropi artar. İspat için $\varphi(0) = 0$ olmak üzere $\varphi(t) = t \log(1/t)$ fonksiyonuna, her seferinde bir harf için bakarız.

::: proposition prop:entr-transfer (Kütle aktarımı) {lean="none: planned, from Real.concaveOn_negMulLog"}
1. $s, t \in [0, 1]$ ve $0 \le \lambda \le 1$ için $\varphi(\lambda s + (1 - \lambda) t) \ge \lambda \varphi(s) + (1 - \lambda) \varphi(t)$ olur. $0 < \lambda < 1$ için eşitlik yalnızca $s = t$ ise geçerlidir.
2. $p$ sonlu bir alfabe üzerinde bir dağılım, $a$ ve $b$ de $p(a) < p(b)$ olan harfler olsun. $0 < \delta < p(b) - p(a)$ olsun. $\delta$ kütlesini $b$'den $a$'ya taşıyın. O zaman entropi büyür.
:::

::: proof
*Madde 1.* $m = \lambda s + (1 - \lambda) t$ olsun. $m = 0$ ise $\lambda s = 0$ ve $(1 - \lambda) t = 0$ olur ve iki taraf da 0'dır. $0 < \lambda < 1$ için bu durumda $s = t = 0$ olur. $m > 0$ olsun. O zaman
$$ \varphi(s) \le s \log \frac1m + (\log e)(m - s) , $$
ve eşitlik yalnızca $s = m$ için geçerlidir. $s > 0$ için bu, $\ln u \le u - 1$ eşitsizliğinin $u = m/s$ noktasındaki hâlinin $s \log e$ ile çarpımıdır. $s = 0$ için $0 \le (\log e) \, m$ olduğunu söyler ve bu eşitsizlik kesindir. Aynısı $t$ için de geçerlidir. $\lambda$ ve $1 - \lambda$ ile çarpıp toplayın. Son terimler birbirini götürür ve sağ taraf $m \log \frac1m = \varphi(m)$ olur. $0 < \lambda < 1$ ise ve eşitlik geçerliyse $s = m = t$ olur.

*Madde 2.* $s = p(a)$, $t = p(b)$ olsun ve $0 < \lambda < 1$ olmak üzere $\delta = (1 - \lambda)(t - s)$ yazın. Yeni olasılıklar $s + \delta = \lambda s + (1 - \lambda) t$ ve $t - \delta = (1 - \lambda) s + \lambda t$ olur. İki kez kullanılan madde 1 gereğince
$$ \varphi(s + \delta) + \varphi(t - \delta) > \varphi(s) + \varphi(t) . $$
Öbür harflerin olasılıkları aynı kalır, bu yüzden entropi artar.
:::

$(0.7, 0.2, 0.1)$ dağılımının entropisi 1.157'dir. Birinci harften sonuncuya 0.1 taşıyın: $(0.6, 0.2, 0.2)$ dağılımının entropisi 1.371'dir.

Aktarım, rastgele bir yeniden adlandırmanın basit bir durumudur. $M$, elemanları $M(x, y) \ge 0$ olan ve satırlarının ve sütunlarının hepsinin toplamı 1 olan bir kare matris olsun. Böyle bir matrise çift stokastik denir. $p$'den bir $x$ çekin, sonra onun yerine $M(x, y)$ olasılıkla $y$ koyun. Yeni dağılım $(pM)(y) = \sum_x p(x) M(x, y)$ olur. Bir aktarımda $M$, $1 - \lambda$ olasılıkla $a$ ile $b$'yi değiş tokuş eder, aksi hâlde hiçbir şey yapmaz. @exr:entr-doubly-stochastic alıştırmasında her çift stokastik $M$ için $H(pM) \ge H(p)$ olduğunu ispatlarsınız. Sütunlar üzerindeki koşul önemlidir. Her harfin yerine aynı sabit $y_0$ harfi konursa satırların toplamı 1 olur, ama yeni dağılımın entropisi 0'dır.

::: check chk:entr-concavity
1. İki farklı harf üzerindeki kesin dağılımları $\lambda = \frac14$ ile karıştırın. İki sınır nedir ve karışımın entropisi nerededir?
2. İçbükeyliği kullanarak $h(p) \le 1$ olduğunu yeniden gösterin. $(p, 1 - p)$ ve $(1 - p, p)$ dağılımlarını karıştırın.
3. @prop:entr-transfer önermesinin 2. maddesinde $\delta = p(b) - p(a)$ için ne olur?
:::
