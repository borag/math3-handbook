---
title: Sınırları kısa niceleyiciler
source: content/F13-proof-theory/09-bounded-arithmetic/05-barm-formulas.md
source_hash: "2b1272d9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

99 999 bileşik bir sayı mıdır? Biri size 123 ve 813 sayılarını verirse onları çarpar ve cevabı öğrenirsiniz. 123'ü yardım almadan bulmak daha zordur. NP'nin resmi budur: Bir evetin kısa bir tanığı vardır ve onu kontrol etmek kolaydır. Bu kısımda böyle koşulları formül olarak yazar ve bir koşulun ne kadar zor olabileceğini görmek için niceleyicileri sayarız.

## Dil

Bundan sonra dilimizde, $\mathcal{C}$'deki her tanım için bir sembol vardır (@def:barm-bounded-recursion). Yani her temel fonksiyon için bir sembol vardır ve $g$, $h$ ve $k$'nin sembolleri elimizdeyse onlardan elde edilen fonksiyon için de bir sembol vardır. İki bağıntı sembolü $=$ ve $\le$'dir, $x < y$ de $\neg \, y \le x$ demektir. Cobham teoremi gereğince $+$ için, $\cdot$ için ve $x$'in $y$'ye bölümünden kalan $\mathrm{rem}(x, y)$ için, $\mathrm{rem}(x, 0) = x$ olmak üzere, semboller vardır. Her terimin değeri $\mathsf{FP}$'de bir fonksiyondur, çünkü $\mathsf{FP}$ bileşke altında kapalıdır.

Bu dil geniştir. Hesaplaması kolay olan şey bu dilde niceleyici gerektirmez. $\mathsf{FP}$'deki *her* fonksiyonun $y = f(x)$ grafiği atomik bir formüldür. Açık bir formül, yani niceleyicisiz bir formül, @cor:barm-tools sonucunun 2. maddesi gereğince P'de bir küme tanımlar. P'deki her küme de bir $f(x) = \bar{1}$ açık formülüyle tanımlanır.

## Sınırlı niceleyicileri saymak

Geriye niceleyiciler kalır. Sınırsız bir niceleyici herhangi bir uzunlukta bir tanık isteyebilir ve o zaman hiçbir program bütün adaylara bakamaz. Bu yüzden yalnızca terim olan sınırlara izin veririz.

::: definition def:barm-sigma-b ($\Sigma^b_i$ ve $\Pi^b_i$ sınıfları) {lean="none: Mathlib has no classes of bounded formulas for this language"}
$\Sigma^b_0 = \Pi^b_0$'daki formüller açık formüllerdir. $i \ge 0$ için:

1. bir formül $\Sigma^b_i$'deyse ya da $\Pi^b_i$'deyse veya $B$, $\Pi^b_i$'de olmak üzere $\exists y \le t \; B$ ise $\Sigma^b_{i + 1}$'dedir;
2. bir formül $\Sigma^b_i$'deyse ya da $\Pi^b_i$'deyse veya $B$, $\Sigma^b_i$'de olmak üzere $\forall y \le t \; B$ ise $\Pi^b_{i + 1}$'dedir.

Burada $t$, içinde $y$'nin geçmediği bir terimdir. Her zamanki gibi $\exists y \le t \, B$, $\exists y \, (y \le t \wedge B)$ demektir, $\forall y \le t \, B$ de $\forall y \, (y \le t \rightarrow B)$ demektir.
:::

Demek ki $\Sigma^b_1$'de en çok bir niceleyici, $\Sigma^b_2$'de en çok iki niceleyici vardır ve türleri dönüşümlüdür. Bir değillemeyi içeri itersek $\neg A$ ancak ve ancak $A$, $\Sigma^b_i$'deyse $\Pi^b_i$'dedir.

::: example ex:barm-composite (Bileşik sayılar ve kökler)
$x$ sayısının 1 ve $x$ dışında bir böleni varsa $x$ bileşiktir. Bu, şu $\Sigma^b_1$ formülüdür:
$$ \exists y \le x \; \bigl( \bar{1} < y \; \wedge \; y < x \; \wedge \; \mathrm{rem}(x, y) = 0 \bigr) . $$ {#eq:barm-composite}
$x = 99\,999$ için 123 sayısı bir tanıktır, çünkü $99\,999 = 123 \cdot 813$'tür. $x$'in karekökü başka bir $\Sigma^b_1$ formülü verir:
$$ A(x) \; := \; \exists y \le x \;\, R(x, y) , \qquad R(x, y) \; := \; y \cdot y \le x \; \wedge \; x < S(y) \cdot S(y) . $$ {#eq:barm-root}
Burada her $x$'in bir tanığı, hem de tam olarak bir tanığı vardır. 99 999 için bu 316'dır, çünkü $316^2 = 99\,856$ ve $317^2 = 100\,489$'dur.
:::

::: remark rem:barm-buss-language (Buss'ın dili)
S. Buss az sayıda sembolle çalışır: $0$, $S$, $+$, $\cdot$, $\lfloor x / 2 \rfloor$, $|x|$, $\#$ ve $\le$. Orada $y = \mathrm{rem}(x, z)$ gibi bir grafik, niceleyicili bir formül gerektirir. Bu nedenle onda, sınırı $|t|$ biçiminde olan ikinci bir niceleyici türü vardır. Bu niceleyici en çok $|t| + 1$ sayıyı dolaşır ve sayılmaz. Bu türe ihtiyacımız yoktur: @cor:barm-tools sonucunun 3. maddesi gereğince, $B$ açık olmak üzere $\exists u \le |t| \, B$'nin doğruluğunu, sembolü olan bir fonksiyon hesaplar.

Formül kümeleri olarak bizim sınıflarımız daha geniştir, çünkü terimlerimiz daha çok şey söyleyebilir. Ama $i \ge 1$ için, tanımlanabilen sayı kümeleri iki dilde aynıdır [@buss1998fragments, Kısım 1.3.6]. $i = 0$ için onun dili hakkında hiçbir şey iddia etmiyoruz.
:::

## NP'deki kümeler

Sayılardan oluşan bir $A$ kümesinin elemanlarının ikili kelimelerinin kümesi NP'deyse $A$, NP'dedir (@def:pnp-np). Demek ki polinom zamanda çalışan öyle bir $V$ makinesi ve öyle bir $p$ polinomu vardır ki $x \in A$ ancak ve ancak $V$'nin $x$'i onunla kabul ettiği, en çok $p(|x|)$ sembollü bir $v$ kelimesi varsa doğrudur.

::: theorem thm:barm-np ($\Sigma^b_1$, NP'dir) {lean="none: Mathlib has no classes defined by time"}
Bir serbest değişkenli bir $\Sigma^b_1$ formülüyle tanımlanan kümeler, $\mathrm{NP}$'deki sayı kümeleridir.
:::

::: proof
*Formülden makineye.* Açık bir formül P'de bir küme tanımlar ve böyle bir küme NP'dedir. Şimdi formül, $B$ açık olmak üzere $\exists y \le t(x) \, B(x, y)$ olsun. $V$ makinesi $x$'i ve bir $v$ kelimesini alır. $v$'nin bir $y$ sayısının ikili kelimesi olduğunu, $y \le t(x)$ olduğunu ve $B(x, y)$'nin doğru olduğunu kontrol eder. Bu polinom zaman alır. Bir $y \le t(x)$ sayısının kelimesinin en çok $|t(x)|$ sembolü vardır ve bu en çok $|x|$'in bir polinomu kadardır, çünkü $t$'nin değeri $\mathsf{FP}$'de bir fonksiyondur.

*Makineden formüle.* $V$ ve $p$, $A$'ya ait olsun. Bir $v$ kelimesi 0 ile başlayabilir, bu yüzden her zaman bir sayının ikili kelimesi değildir. Öne bir 1 koyarız. O zaman $1v$, bir $y \ge 1$ sayısının ikili kelimesidir ve her $y \ge 1$ sayısı tam olarak bir $v$'den gelir. $y \ge 1$ ise ve $V$, $x$'i $y$'nin $v$ kelimesiyle kabul ediyorsa $f(x, y)$ 1, değilse 0 olsun. Bu fonksiyon $\mathsf{FP}$'dedir, dolayısıyla bir sembolü vardır. $v$'nin en çok $p(|x|)$ sembolü varsa $y$'nin en çok $p(|x|) + 1$ basamağı vardır. @prop:barm-growth gereğince böyle bütün sayılardan büyük olan bir $t(x)$ terimi vardır. Öte yandan $y \le t(x)$ ise $v$, $p(|x|)$'ten uzun olabilir. Bu yüzden $|y| \le p(|x|) + 1$ olmasını da isteriz ve bu açık bir formüldür. O zaman
$$ x \in A \quad \text{ancak ve ancak şu doğruysa:} \quad \exists y \le t(x) \; \bigl( f(x, y) = \bar{1} \wedge |y| \le p(|x|) + \bar{1} \bigr) . $$
:::

Demek ki @eq:barm-composite bileşik sayıları NP'ye koyar. Gerçekte, M. Agrawal, N. Kayal ve N. Saxena'nın testi gereğince [@agrawal2004] P'dedirler, ama formül bunu göstermez. Formül yalnızca bir üst sınır verir.

Sonraki sınıflar da aynı biçimde davranır. Polinom hiyerarşisinin $\Sigma_i^p$ ve $\Pi_i^p$ düzeylerinde, P'deki bir kümenin önünde, polinom uzunlukta kelimeler üzerinde dönüşümlü $i$ niceleyici vardır (@def:phie-hierarchy). İspattaki kodlamayla, $\Sigma^b_i$'de olan bir serbest değişkenli bir formül $\Sigma_i^p$'de bir küme tanımlar ve her $i \ge 1$ için bu kümelerin hepsi bu yolla tanımlanır. Sınırlı niceleyiciler ile hiyerarşi arasındaki bu bağ L. Stockmeyer ve C. Wrathall'a dayanır [@stockmeyer1976; @wrathall1976]. @fig:barm-formulas iki merdiveni yan yana koyar.

::: figure fig:barm-formulas {fig=f13-barm-formulas width=0.95}
Solda formül sınıfları, sağda tanımladıkları kümeler. Yukarı doğru bir çizgi, alttaki sınıfın üsttekinin içinde olduğu anlamına gelir. Sağdaki kapsamalardan herhangi birinin kesin kapsama olup olmadığı bilinmiyor.
:::

Böylece P ve NP hakkındaki bir soru formüller hakkında bir soruya dönüşür: Her $\Sigma^b_1$ formülü açık bir formüle denk midir? Sonraki kısımda ispatlar hakkında benzer bir soru soracağız.

::: check chk:barm-formulas

1. $\exists y \le x \, \forall z \le y \; \mathrm{rem}(x, z + \bar{2}) \ne 0$ hangi sınıftadır, değillemesi hangi sınıftadır?
2. @thm:barm-np teoreminin ispatı $v$'nin önüne neden bir 1 koyar?
3. “$x$ iki karenin toplamıdır” önermesini bir niceleyicili bir $\Sigma^b_1$ formülü olarak yazın. Kalanın ve karekökün sembolleri vardır.
:::
