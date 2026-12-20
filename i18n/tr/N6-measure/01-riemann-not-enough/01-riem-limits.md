---
title: Riemann integralinin kaybettiği limitler
source: content/N6-measure/01-riemann-not-enough/01-riem-limits.md
source_hash: "5aa84518"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Riemann integrali bir limiti iyi işler: $[a, b]$ üzerinde $f_n \to f$ düzgün yakınsıyorsa ve her $f_n$ integrallenebilirse, $f$ de integrallenebilirdir ve $\int f_n \to \int f$ olur (@thm:uniform-limit-integral). Çoğu limit düzgün değildir. Bu kısım, Riemann integralinin bir limiti izleyemediği üç örnek verir.

## Rasyonel sayılarda sivri uçlar

$[0, 1]$ aralığındaki [[rational-number|rasyonel sayıları]] en sade biçimdeki paydalarına göre sıralayın. Aynı paydalı sayıları soldan sağa yazın:
$$ r_1 = 0, \quad r_2 = 1, \quad r_3 = \tfrac12, \quad r_4 = \tfrac13, \quad r_5 = \tfrac23, \quad r_6 = \tfrac14, \quad r_7 = \tfrac34, \quad r_8 = \tfrac15, \quad \dots $$
$[0, 1]$ aralığındaki her rasyonel sayı listede tek bir kez görünür, çünkü belli bir paydaya sahip yalnızca sonlu sayıda kesir vardır. $f_n$, $[0, 1]$ üzerinde $r_1, \dots, r_n$ noktalarında $1$, başka her yerde $0$ olan fonksiyon olsun. @fig:riem-rational-spikes, $f_3$, $f_7$ ve $f_{23}$ fonksiyonlarını ve limiti çiziyor.

::: figure fig:riem-rational-spikes {fig=n6-riem-rational-spikes width=1.0}
$[0, 1]$ aralığında paydası en çok $2$, $4$ ve $8$ olan rasyonel sayılarda $1$, başka her yerde $0$ olan $f_3$, $f_7$ ve $f_{23}$ fonksiyonları. Her birinin Riemann integrali $0$'dır. Noktasal limitleri $D$, her rasyonel sayıda $1$, her irrasyonel sayıda $0$'dır ve noktalı iki doğru olarak çizilmiştir.
:::

$f_n$ fonksiyonu, $n$ nokta dışında $0$'dır. Bir fonksiyonu tek bir noktada değiştirmek ne integrallenebilirliğini ne de integralini değiştirir (@exr:ri-change-one-point). Bu yüzden $n$ değişiklikten sonra $f_n$ integrallenebilirdir ve $\int_0^1 f_n = \int_0^1 0 = 0$ olur. Dizi artandır: $f_n \le f_{n+1}$, çünkü $f_{n+1}$ bir sivri uç daha taşır. $x = r_m$ gibi bir rasyonel noktada her $n \ge m$ için $f_n(x) = 1$'dir. Bir irrasyonel noktada ise her $n$ için $f_n(x) = 0$'dır. Böylece $f_n$ her noktada Dirichlet fonksiyonuna yakınsar:
$$ D(x) = \begin{cases} 1 & \text{eğer } x \text{ rasyonelse}, \\ 0 & \text{eğer } x \text{ irrasyonelse}, \end{cases} \qquad x \in [0, 1] . $$
$[0, 1]$ aralığının her bölüntüsünün her parçası hem rasyonel hem irrasyonel sayı içerir. Bu yüzden $D$'nin her üst toplamı $1$, her alt toplamı $0$'dır ve $D$ Riemann integrallenebilir değildir (@prop:ri-dirichlet).

::: theorem thm:riem-limit-not-integrable (Riemann integrali olmayan monoton bir limit)
$[0, 1]$ üzerinde, $0 \le f_1 \le f_2 \le \dots \le 1$ olacak biçimde Riemann integrallenebilir fonksiyonlar vardır. Her birinin integrali $\int_0^1 f_n = 0$'dır ve $f_n(x)$ her $x$ noktasında, Riemann integrallenebilir olmayan bir fonksiyona yakınsar.
:::

::: proof
Yukarıdaki $f_n$ fonksiyonlarını alın. Limitleri $D$'dir.
:::

Makul her integralin $\int_0^1 D = 0$ vermesi beklenir. Riemann integrali bunu veremez, çünkü yakınsaklık düzgün değildir: $D - f_n$ fonksiyonu $r_{n+1}$ noktasında $1$'dir.

## Limiti olmayan Cauchy dizileri

N3'te $[0, 1]$ üzerindeki integrallenebilir fonksiyonlar arasındaki uzaklık $d_1(f, g) = \int_0^1 |f - g|$ ile verilir (@eq:leb-d1). N3'te şişman Cantor kümesinin $S_k$ adımları, $d_1$ için Riemann integrallenebilir limiti olmayan bir $\varphi_k = \mathbf 1_{S_k}$ Cauchy dizisi verdi (@prop:leb-l1-not-complete). $S_k$ adımı, $S_{k-1}$ adımının $2^{k-1}$ parçasının her birinin ortasından uzunluğu $4^{-k}$ olan bir açık aralık çıkarılarak elde edilir ve $|S_k| = \frac12 + 2^{-k-1}$ olur (@eq:leb-fat-length). @fig:riem-volterra ilk adımları gösteriyor.

Sorun $\varphi_k$ fonksiyonlarının sıçramalarından gelmez: aynısı sürekli fonksiyonlar için de olur.

::: theorem thm:riem-not-complete (Riemann integrallenebilir limiti olmayan sürekli fonksiyonlar)
$d_1$ için bir Cauchy dizisi oluşturan öyle $g_k \colon [0, 1] \to [0, 1]$ sürekli fonksiyonları vardır ki $[0, 1]$ üzerinde $d_1(g_k, g) \to 0$ olacak biçimde Riemann integrallenebilir hiçbir $g$ fonksiyonu yoktur.
:::

::: proof
$g_k$ fonksiyonu $S_k$ üzerinde $1$, $S_k$'ya uzaklığı en az $\delta_k = 8^{-k}$ olan noktalarda $0$ olsun. Arada kalan yamaçlarda doğrusal olsun. $S_k$'nın boşluklarının uzunluğu en az $4^{-k} \ge 2\delta_k$'dır. Bu yüzden $g_k$ süreklidir ve $\varphi_k$'dan en çok $1$ kadar, uzunluğu $\delta_k$ olan en çok $2^{k+1}$ yamaçta farklıdır. Dolayısıyla
$$ d_1(g_k, \varphi_k) \le 2^{k+1} \, 8^{-k} = 2 \cdot 4^{-k} \le 2^{-k} \qquad (k \ge 1) , $$
ve $g_0 = \varphi_0 = 1$'dir. $l > k$ için, üçgen eşitsizliği ve @prop:leb-l1-not-complete ispatındaki $d_1(\varphi_k, \varphi_l) < 2^{-k-1}$ sınırı şunu verir:
$$ d_1(g_k, g_l) \le d_1(g_k, \varphi_k) + d_1(\varphi_k, \varphi_l) + d_1(\varphi_l, g_l) \le 2^{-k} + 2^{-k-1} + 2^{-l} < 2^{1-k} . $$
Yani $(g_k)$ bir Cauchy dizisidir. Riemann integrallenebilir bir $g$ için $d_1(g_k, g) \to 0$ olsaydı, şu olurdu:
$$ d_1(\varphi_k, g) \le d_1(\varphi_k, g_k) + d_1(g_k, g) \le 2^{-k} + d_1(g_k, g) \to 0 , $$
Ama @prop:leb-l1-not-complete bunu olanaksız kılar.
:::

Demek ki $C[0, 1]$ uzayının $d_1$ için [[complete-metric-space|tamlaması]], Riemann integrallenebilir fonksiyonlar kümesinden daha büyüktür. Dizinin ulaşmak istediği limit, $S = \bigcap_k S_k$ şişman Cantor kümesinin gösterge fonksiyonudur ve integrali $\lim \int \varphi_k = \frac12$'dir. Ona bu integrali vermek için, hiçbir aralık içermeyen $S$ kümesinin uzunluğunun $\frac12$ olduğunu söylemeliyiz.

## İntegrali olmayan bir türev

$F$, $[a, b]$ üzerinde türevlenebilirse ve $F'$ Riemann integrallenebilirse, $\int_a^b F' = F(b) - F(a)$ olur. $F'$ türevinin integrallenebilir olması, türev sınırlı olsa bile gerçek bir varsayımdır.

::: remark rem:riem-volterra (Volterra fonksiyonu)
Volterra, $[0, 1]$ üzerinde türevlenebilir ve türevi sınırlı olduğu hâlde Riemann integrallenebilir olmayan bir $V$ fonksiyonu kurdu [@volterra1881] (@rem:leb-volterra, @exr:leb-volterra). Fonksiyon, şişman Cantor kümesi $S$ üzerinde $0$'dır. $S$'yi elde etmek için çıkarılan her $(a, b)$ aralığında, $a$ yakınında $(x - a)^2 \sin \frac{1}{x - a}$ gibi, $b$ yakınında ise bunun ayna görüntüsü gibi davranır. Her $a$ ucunun yakınında $2(x - a) \sin \frac{1}{x - a} - \cos \frac{1}{x - a}$ türevi, $-1$ ve $1$'e yakın değerler arasında salınır (@fig:riem-volterra). $S$'nin her noktası bu tür uçların bir limitidir. Bu yüzden $S$ üzerinde $0$ olan $V'$, uzunluğu $\frac12$ olan $S$ kümesinde süreksizdir ve @thm:leb-criterion gereğince $V'$ Riemann integrallenebilir değildir.
:::

::: figure fig:riem-volterra {fig=n6-riem-volterra width=0.95}
Solda: şişman Cantor kümesinin uzunlukları $\frac12 + 2^{-k-1}$ olan $S_0, \dots, S_5$ adımları. Sağda: çıkarılan bir aralığın sol ucu $a$'nın yakınında Volterra fonksiyonu $V(x) = (x - a)^2 \sin \frac{1}{x - a}$ olup mürekkep renginde $8V$ olarak çizilmiştir. Türevi $V'$ (vurgu rengi), $a$'ya ne kadar yakından bakılırsa bakılsın $-1$ ve $1$'e yakın değerler arasında salınır.
:::

Dolayısıyla $\int_0^1 V' = V(1) - V(0)$ eşitliği Riemann integrali ile yazılamaz. Bölüm 10, Lebesgue integrali ile türevi sınırlı bir fonksiyonun her zaman türevinin integrali olduğunu ispatlar.

Üç örneğin de tek bir kökü vardır: bir limit ya da bir türev, süreksizlik noktaları [[measure-zero|sıfır ölçülü]] olmayan bir küme dolduran bir fonksiyon üretir. Riemann integrali tanım kümesini yalnızca aralıklar aracılığıyla görür ve böyle bir kümeyi işleyemez.

::: check chk:riem-limits
1. $[0, 1]$ aralığındaki rasyonel sayıların listesinde $r_9, \dots, r_{13}$ sayılarını bulun.
2. $[0, 1]$ üzerinde $h_n(x) = x^n$ olsun. $h_n$ noktasal olarak Riemann integrallenebilir bir fonksiyona yakınsar mı? Yakınsaklık düzgün müdür?
3. @thm:riem-not-complete ispatında $d_1(g_1, \varphi_1)$ değerini kesin olarak hesaplayın.
:::
