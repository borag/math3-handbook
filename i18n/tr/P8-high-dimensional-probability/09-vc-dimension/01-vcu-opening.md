---
title: Bir küme ve bütün kümeler
source: content/P8-high-dimensional-probability/09-vc-dimension/01-vcu-opening.md
source_hash: "540d765a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X_1, \ldots, X_N$, bir $S$ ölçülebilir uzayının hepsi aynı $P$ dağılımına sahip bağımsız rastgele noktaları olsun. Örneklemin **ampirik ölçü**sü (empirical measure) $P_N$, her noktaya $\frac1N$ kütlesini verir. Böylece ölçülebilir bir $A$ kümesi ve integrallenebilir bir $f$ fonksiyonu için
$$ P_N(A) = \frac1N \sum_{i=1}^N \mathbf{1}_A(X_i) , \qquad P_N f = \frac1N \sum_{i=1}^N f(X_i) , $$ {#eq:vcu-empirical}
ve gerçek değerler için $P(A)$ ve $Pf = \int f \, dP$ yazarız. Bir $A$ kümesi için Hoeffding eşitsizliği (@thm:hoeffding) şunu söyler:
$$ \mathbb{P}\big( \lvert P_N(A) - P(A) \rvert \ge t \big) \le 2 e^{-2Nt^2} \qquad (t > 0) . $$ {#eq:vcu-one-set}
$N = 1000$ ve $t = 0.05$ ile sınır $0.013$ olur. Şimdi bir program önce örnekleme baksın ve $A$ kümesini ondan sonra seçsin. O zaman küme örnekleme bağlıdır ve @eq:vcu-one-set hiçbir şey söylemez. Soru, hatanın programın seçebileceği bütün kümeler üzerindeki supremumu hakkındadır.

::: example ex:vcu-half-lines (Doğru üzerinde iki sınıf)
$P$, $\mathbb{R}$ üzerinde yoğunluğu olan bir dağılım olsun.

*Yarı doğrular.* $(-\infty, t]$ kümeleri için en büyük hata $D_N = \sup_t \lvert F_N(t) - F(t) \rvert$ olur; burada $F_N$ ve $F$, $P_N$ ve $P$'nin dağılım fonksiyonlarıdır. Glivenko ve Cantelli teoremi, hemen hemen kesin olarak $D_N \to 0$ olduğunu söyler (@prop:slaw-glivenko-cantelli). @fig:vcu-opening içinde bu hata $1/\sqrt N$ gibi azalır.

*Sonlu kümeler.* $A = \{X_1, \ldots, X_N\}$ kümesi için $P_N(A) = 1$ ve $P(A) = 0$ olur. Bu yüzden bütün sonlu kümeler üzerindeki en büyük hata, her örneklem ve her $N$ için $1$'dir.
:::

$f$ bir fonksiyon sınıfını dolaşırken, merkezlenmiş ve ölçeklenmiş $\sqrt N (P_N f - Pf)$ hatalarının ailesine **ampirik süreç** (empirical process) denir. Bir küme sınıfı aynı zamanda bir fonksiyon sınıfıdır: $\mathbf{1}_A$ göstergelerini alın.

## Supremumlar için kural

Sayılamaz çoklukta rastgele değişkenin supremumu ölçülebilir olmak zorunda değildir. Bu bölümde $\mathcal{A}$, $S$'nin ölçülebilir alt kümelerinin boş olmayan bir sınıfı, $\mathcal{F}$ de ölçülebilir $S \to \mathbb{R}$ fonksiyonlarının boş olmayan bir sınıfıdır. Bir teorem böyle bir sınıf üzerinde supremum aldığında şu kuralı varsayar.

1. Öyle bir sayılabilir alt sınıf vardır ki sınıfın her elemanı, alt sınıftan bir dizinin $S$'nin her noktasındaki limitidir. Kümeler için bu, göstergeler hakkında söylenmiştir.
2. Bir $\mathcal{F}$ sınıfı için öyle bir $F$ fonksiyonu vardır ki bütün $f \in \mathcal{F}$ için $\lvert f \rvert \le F$ ve $PF < \infty$ olur.

Baskın yakınsaklık gereğince $f_k \to f$ olması $P f_k \to P f$ verir, ayrıca her örneklem için $P_N f_k \to P_N f$ verir. Böylece bu bölümde sınıf üzerinde alınan her supremum, her örneklem için ve birlikte alınan iki örneklem için, sayılabilir alt sınıf üzerindeki supremumdur. Bu, beklenen değeri sonlu olan bir rastgele değişkendir.

$(-\infty, t]$ yarı doğruları kurala uyar: $t$'ye azalan rasyonel $t_k$ sayıları alın. Aynı fikir dikdörtgenler için de, düzlemin kompakt dışbükey kümeleri için de işe yarar; bu kümeler, köşeleri rasyonel olan çokgenlerin azalan limitleridir. Kapalı bir $\{x : \langle a, x \rangle \le b\}$ yarı uzayı için rasyonel $a_k \to a$ ve $b_k \to b$ ile $\lvert a_k - a \rvert / (b_k - b) \to 0$ olacak şekilde rasyonel $b_k > b$ alın. O zaman her $x$, bütün büyük $k$'ler için doğru taraftadır. $\mathbb{R}$'nin bütün sonlu alt kümelerinin sınıfı kurala uymaz, ama yoğunluğu olan bir dağılım için supremumu $1$ sabitidir.

::: check chk:vcu-opening
1. $\mathcal{A}$'nın $M$ elemanı olsun. Birleşim sınırını ve @eq:vcu-one-set eşitsizliğini kullanarak $\mathbb{P}(\sup_{A \in \mathcal{A}} \lvert P_N(A) - P(A) \rvert \ge t)$ için bir sınır bulun. $N = 1000$ ve $t = 0.05$ için sınır hangi $M$ değerlerinde $1$'in altındadır?
2. Her bir $A$ kümesi için güçlü büyük sayılar yasası neden supremum için sonucu vermez?
3. $P$, $S = \{0, 1\}$ üzerinde hilesiz bir madenî paranın dağılımı olsun ve $\mathcal{A}$, $S$'nin bütün alt kümelerini içersin. İçinde $k$ tane bir bulunan bir örneklem için $\sup_{A} \lvert P_N(A) - P(A) \rvert$ değerini bulun.
:::
