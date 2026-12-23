---
title: Rastgele vektörler, Cramér-Wold ve Bochner
source: content/P3-probability-theory/06-characteristic-functions/08-chf-vectors.md
source_hash: "779da626"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$X$ ve $Y$, her biri $\frac12$ olasılıkla $\pm 1$ değerini alan bağımsız hilesiz işaretler olsun ve $(X, XY)$ ikilisine bakalım. Dört değerinin $(\pm 1, \pm 1)$ her birinin olasılığı $\frac14$'tür. $e^{i(sX + tXY)}$ ifadesinin bu dört değer üzerindeki ortalaması şudur:
$$ \frac14 \big( e^{i(s + t)} + e^{i(s - t)} + e^{i(-s - t)} + e^{i(-s + t)} \big) = \cos s \cos t , $$
bu da iki hilesiz işaretin karakteristik fonksiyonlarının çarpımıdır. Bu kısım, böyle iki değişkenli bir fonksiyonun ortak dağılımı belirlediğini ve bir çarpımın bağımsızlık anlamına geldiğini gösterir. Böylece $XY$, $X$'ten hesaplandığı hâlde $X$ ile $XY$ bağımsızdır.

## Bir vektörün karakteristik fonksiyonu

::: definition def:chf-vector (Rastgele vektörün karakteristik fonksiyonu)
$X = (X_1, \ldots, X_d)$ bir rastgele vektör olsun. Karakteristik fonksiyonu şu $\varphi_X : \mathbb{R}^d \to \mathbb{C}$ fonksiyonudur:
$$ \varphi_X(t) = \mathbb{E}\big[e^{i \langle t, X \rangle}\big] , \qquad \langle t, X \rangle = t_1 X_1 + \cdots + t_d X_d . $$
:::

$d = 1$ durumunda olduğu gibi, $\varphi_X(0) = 1$, $\lvert \varphi_X \rvert \le 1$ ve $\varphi_X$ düzgün süreklidir. İki olgu onu $d = 1$ durumuna bağlar. Birincisi, gerçek $s$ için $\varphi_X(st) = \varphi_{\langle t, X \rangle}(s)$ olur: $\varphi_X$'in $t$'den geçen doğru üzerindeki değerleri, $\langle t, X \rangle$ izdüşümünün karakteristik fonksiyonunu oluşturur. İkincisi, $\varphi_X(0, \ldots, 0, t_j, 0, \ldots, 0) = \varphi_{X_j}(t_j)$ olur.

::: proposition prop:chf-vector-uniqueness (Vektörler için teklik)
1. $\mathbb{R}^d$ içindeki iki rastgele vektörün karakteristik fonksiyonları aynıysa dağılımları aynıdır.
2. $X_1, \ldots, X_d$ koordinatları ancak ve ancak her $t \in \mathbb{R}^d$ için $\varphi_X(t) = \varphi_{X_1}(t_1) \cdots \varphi_{X_d}(t_d)$ ise bağımsızdır.
:::

::: proof
1. $X$ ve $Y$ aynı $\varphi$ karakteristik fonksiyonuna sahip olsun. $j = 1, \ldots, d$ için $a_j < b_j$ olsun, @thm:chf-inversion teoreminin ispatındaki gibi $k_j(s) = \int_{a_j}^{b_j} e^{-isu} \, du$ olsun ve $I_T$ şöyle tanımlansın:
$$ I_T = \frac{1}{(2\pi)^d} \int_{[-T, T]^d} k_1(t_1) \cdots k_d(t_d) \, \varphi(t) \, dt . $$
İntegrand, $X$'in dağılımına göre $x$ üzerinden bir integral olarak yazıldığında $\prod_j (b_j - a_j)$ ile sınırlıdır. O ispattaki gibi, Fubini teoremi (@thm:fub-fubini) $I_T = \mathbb{E}\big[ \prod_j \frac{1}{2\pi} J_{j,T}(X_j) \big]$ eşitliğini verir. Burada $J_{j,T}$, o ispattaki $J_T$ fonksiyonunun $(a_j, b_j)$ aralığı için olanıdır. Her çarpan $8/\pi$ ile sınırlıdır ve $h_j(x) = \frac12 \big( \operatorname{sgn}(x - a_j) - \operatorname{sgn}(x - b_j) \big)$ fonksiyonuna yakınsar. Sınırlı yakınsaklık teoremi gereğince $I_T \to \mathbb{E}\big[ \prod_j h_j(X_j) \big]$ olur ve aynısı $Y$ için de geçerlidir.

@thm:chf-uniqueness teoremindeki gibi, bir $j$ için $\mathbb{P}(X_j = c) > 0$ ya da $\mathbb{P}(Y_j = c) > 0$ olan $c$ noktalarının kümesi sayılabilirdir. Tümleyeni sayılabilir yoğun bir $D$ kümesi içerir: her $r < r'$ rasyonel sayı çifti için $(r, r')$ içinden tümleyenin bir noktasını seçin. Bütün $a_j$ ve $b_j$ değerleri $D$ içindeyse, $B = (a_1, b_1] \times \cdots \times (a_d, b_d]$ olmak üzere hemen hemen kesin olarak $\prod_j h_j(X_j) = \mathbf{1}\{X \in B\}$ olur. Böylece bu tür bütün kutular için $\mathbb{P}(X \in B) = \mathbb{P}(Y \in B)$ olur. Bu kutular bir π-sistemi oluşturur, çünkü herhangi ikisinin kesişimi boştur ya da bir başka kutudur. Bu kutular sayılabilir çokluktadır ve $D$ yoğun olduğundan $\mathbb{R}^d$'nin her açık kümesi bunların birleşimidir; dolayısıyla Borel kümelerini üretirler. @thm:pspace-law-unique gereğince $X$ ve $Y$ aynı dağılıma sahiptir.

2. Koordinatlar bağımsız olsun. $e^{it_j X_j}$ değişkenleri, bağımsız koordinatların sınırlı karmaşık fonksiyonlarıdır. @prop:chf-sum önermesinin ispatındaki akıl yürütme, $d$ üzerinden tümevarımla, çarpımlarının beklenen değerinin beklenen değerlerinin çarpımı olduğunu gösterir. Tersine, $\mu_1, \ldots, \mu_d$ koordinatların dağılımları olsun ve $Y$, $\mu_1 \otimes \cdots \otimes \mu_d$ çarpım dağılımına sahip olsun. Fubini teoremiyle $\varphi_Y(t) = \prod_j \varphi_{X_j}(t_j) = \varphi_X(t)$ olur. 1. madde gereğince $X$ çarpım dağılımına sahiptir ve @prop:indep-product-law gereğince koordinatları bağımsızdır.
:::

## Cramér-Wold yöntemi

@pit:wconv-marginals içindeki ikili, her koordinatın dağılımda yakınsamasının vektörün yakınsamasını vermediğini gösterir: $X_n = Z$ ve $Y_n = (-1)^n Z$ için $X_n + Y_n$ toplamı $2Z$ ile $0$ arasında sıçrar. Toplam, $t = (1, 1)$ için $\langle t, (X_n, Y_n) \rangle$ izdüşümüdür. Bütün izdüşümler yakınsıyorsa vektör yakınsar.

::: theorem thm:chf-cramer-wold (Cramér-Wold yöntemi)
$X, X_1, X_2, \ldots$, $\mathbb{R}^d$ içinde rastgele vektörler olsun. Aşağıdakiler denktir:

1. $X_n \Rightarrow X$;
2. her $t \in \mathbb{R}^d$ için $\langle t, X_n \rangle \Rightarrow \langle t, X \rangle$;
3. her $t \in \mathbb{R}^d$ için $\varphi_{X_n}(t) \to \varphi_X(t)$.
:::

2'den 1'e geçişe **Cramér-Wold yöntemi** (Cramér-Wold device) denir. Vektörlerin dağılımda yakınsamasını gerçek rastgele değişkenlerinkine indirger.

::: proof
1'den 2'ye: $x \mapsto \langle t, x \rangle$ dönüşümü süreklidir, dolayısıyla bu, sürekli dönüşüm teoremidir (@thm:wconv-mapping).

2'den 3'e: @thm:chf-levy-continuity teoreminin 1. maddesi gereğince $\varphi_{X_n}(t) = \varphi_{\langle t, X_n \rangle}(1) \to \varphi_{\langle t, X \rangle}(1) = \varphi_X(t)$ olur.

3'ten 1'e. Adım 1: sıkılık. Her $j$ için $\varphi_{X_{n,j}}(s) = \varphi_{X_n}(s e_j) \to \varphi_{X_j}(s)$ olur; burada $e_j$, $j$'inci birim vektördür. @thm:chf-levy-continuity gereğince $X_{n,j} \Rightarrow X_j$ olur. $\mathbb{R}$ üzerinde zayıf yakınsak bir dizinin dağılımları göreli kompakt bir aile oluşturur, dolayısıyla @thm:wconv-prokhorov teoreminin 2. maddesi gereğince sıkıdırlar. $\varepsilon > 0$ verilsin; bütün $n$ ve $j$ için $\mathbb{P}(\lvert X_{n,j} \rvert > a) \le \varepsilon / d$ olacak şekilde $a$ seçin. O zaman $\mathbb{P}(X_n \notin [-a, a]^d) \le \varepsilon$ olur ve küp kompakttır.

Adım 2: limit. 1'in sağlanmadığını varsayalım. O zaman bir $f \in C_b(\mathbb{R}^d)$, bir $\delta > 0$ ve her $k$ için $\lvert \mathbb{E} f(X_{n_k}) - \mathbb{E} f(X) \rvert \ge \delta$ olan bir alt dizi vardır. Adım 1 ve @thm:wconv-prokhorov teoreminin 1. maddesi gereğince, bu alt dizinin bir alt dizisi bir $W$ rastgele vektörüne dağılımda yakınsar. 1'den 3'e yönü bu yeni alt diziye uygularsak, onun boyunca $\varphi_W = \lim \varphi_{X_{n_k}} = \varphi_X$ olur. @prop:chf-vector-uniqueness gereğince $W$, $X$'in dağılımına sahiptir; dolayısıyla bu yeni alt dizi boyunca $\mathbb{E} f(X_{n_k}) \to \mathbb{E} f(X)$ olur. Bu, $\delta$'nın seçimiyle çelişir.
:::

Örneğin $(U_n, V_n)$, $U_n$ ve $V_n$ koordinatları bağımsız olan ikililer olsun; $U_n \Rightarrow U$ ve $V_n \Rightarrow V$ olsun ve $U$ ile $V$ bağımsız olsun. @prop:chf-vector-uniqueness önermesinin 2. maddesi ve @thm:chf-levy-continuity teoreminin 1. maddesi gereğince $\varphi_{(U_n, V_n)}(s, t) = \varphi_{U_n}(s) \varphi_{V_n}(t) \to \varphi_U(s) \varphi_V(t) = \varphi_{(U, V)}(s, t)$ olur, yani $(U_n, V_n) \Rightarrow (U, V)$ bulunur. Koordinatlar bağımsız olduğunda her koordinatın yakınsaması yeterlidir.

## Hangi fonksiyonlar karakteristik fonksiyondur?

Bir karakteristik fonksiyon sürekli olup $\varphi(0) = 1$ ve $\lvert \varphi \rvert \le 1$ koşullarını sağlar. Bu koşullar yeterli değildir: @exr:chf-not-cf gereğince $e^{-t^4}$ üçünü de sağlar ama bir karakteristik fonksiyon değildir. Bochner kesin koşulu buldu.

::: proposition prop:chf-bochner (Bochner teoremi)
$g : \mathbb{R} \to \mathbb{C}$ fonksiyonu ancak ve ancak $g$ sürekli, $g(0) = 1$ ve $g$ pozitif tanımlı ise bir dağılımın karakteristik fonksiyonudur. Pozitif tanımlı olmak şu demektir: bütün $n$, bütün gerçek $t_1, \ldots, t_n$ ve bütün karmaşık $z_1, \ldots, z_n$ için
$$ \sum_{j=1}^{n} \sum_{k=1}^{n} g(t_j - t_k) \, z_j \overline{z_k} \ge 0 . $$
:::

Bu sonuca **Bochner teoremi** (Bochner's theorem) denir. Burada yalnızca ilk yönü ispatlıyoruz. Öbür yön daha fazla Fourier analizi gerektirir; Feller'in kitabının ikinci cildinde bir ispat vardır [@feller1971].

::: proof
$g = \varphi_X$ olsun. @lem:chf-complex-exp gereğince $e^{i(t_j - t_k)X} z_j \overline{z_k} = \big(z_j e^{it_j X}\big) \overline{\big(z_k e^{it_k X}\big)}$ olur. $j$ ve $k$ üzerinden toplayıp beklenen değer alınca şu bulunur:
$$ \sum_{j, k} \varphi_X(t_j - t_k) \, z_j \overline{z_k} = \mathbb{E}\Big[ \Big\lvert \sum_{j} z_j e^{it_j X} \Big\rvert^2 \Big] \ge 0 . $$
Süreklilik ve $g(0) = 1$, @prop:chf-basic önermesinin 3. ve 1. maddeleridir.
:::

Pozitif tanımlılığı elle kontrol etmek zordur. Pólya, pek çok çift fonksiyonu kapsayan basit bir koşul verdi. Bu koşulun ana adımı sıradaki önermedir.

::: proposition prop:chf-polya (Üçgen karışımları)
1. $(1 - \lvert t \rvert)_+ = \max(1 - \lvert t \rvert, 0)$ üçgen fonksiyonu, yoğunluğu $\frac{1 - \cos x}{\pi x^2}$ olan dağılımın karakteristik fonksiyonudur.
2. Her $s > 0$ için $(1 - \lvert t \rvert / s)_+$ bir karakteristik fonksiyondur.
3. $\nu$, $(0, \infty)$ üzerinde bir olasılık ise $g(t) = \int (1 - \lvert t \rvert / s)_+ \, d\nu(s)$ bir karakteristik fonksiyondur.
:::

::: proof
1. $U_1$ ve $U_2$ bağımsız ve $[-\frac12, \frac12]$ üzerinde düzgün olsun. Toplamlarının yoğunluğu $(1 - \lvert x \rvert)_+$ üçgen yoğunluğudur ve @prop:chf-table, @prop:chf-basic ve @prop:chf-sum gereğince karakteristik fonksiyonu şudur:
$$ \Big( \frac{\sin(t/2)}{t/2} \Big)^2 = \frac{2(1 - \cos t)}{t^2} . $$
Bu, en çok $\min(1, 4/t^2)$ kadardır, dolayısıyla integrallenebilirdir. @prop:chf-density gereğince $(1 - \lvert x \rvert)_+ = \frac{1}{2\pi} \int e^{-itx} \frac{2(1 - \cos t)}{t^2} \, dt$ olur. $t$ yerine $-t$ yazın; bu, çift olan kesri değiştirmez. Sonra $x$ ve $t$ adlarının yerini değiştirin:
$$ (1 - \lvert t \rvert)_+ = \int_{\mathbb{R}} e^{itx} \, \frac{1 - \cos x}{\pi x^2} \, dx . $$
$t = 0$ için bu, $0$'dan küçük olmayan $\frac{1 - \cos x}{\pi x^2}$ fonksiyonunun integralinin $1$ olduğunu gösterir. Yani bu bir yoğunluktur ve yukarıdaki formül onun karakteristik fonksiyonunu verir.
2. $X$, 1. maddedeki dağılıma sahipse, @prop:chf-basic gereğince $X/s$ değişkeninin karakteristik fonksiyonu $(1 - \lvert t \rvert / s)_+$ olur.
3. $S$, $X$'ten bağımsız ve $\nu$ dağılımına sahip olsun. $(X, S)$ ikilisinin dağılımı çarpım dağılımıdır (@prop:indep-product-law), dolayısıyla Fubini teoremi $\mathbb{E}\big[e^{itX/S}\big] = \int \varphi_X(t/s) \, d\nu(s) = g(t)$ eşitliğini verir.
:::

::: example ex:chf-cauchy-mixture (Bir karışım olarak Cauchy dağılımı)
$\nu$ olarak, $(0, \infty)$ üzerinde yoğunluğu $s e^{-s}$ olan gama dağılımını alın. $t \ne 0$ için şu eşitlik geçerlidir:
$$ \int_{\lvert t \rvert}^{\infty} \Big(1 - \frac{\lvert t \rvert}{s}\Big) s e^{-s} \, ds = \int_{\lvert t \rvert}^{\infty} (s - \lvert t \rvert) e^{-s} \, ds = e^{-\lvert t \rvert} . $$
Yani $e^{-\lvert t \rvert}$ bir üçgen karışımıdır ve standart Cauchy dağılımı, $X$ @prop:chf-polya içindeki gibi, $S$ gama dağılımlı ve ikisi bağımsız olmak üzere $X/S$ değişkeninin dağılımıdır. Şekil programı karışımı $t = 0.5$, $1$ ve $2$ noktalarında orta nokta kuralıyla kontrol eder.
:::

@fig:chf-polya bu üçgenlerden dördünü ve karışımı çizer.

::: figure fig:chf-polya {fig=p3-chf-polya width=0.8}
$s = 0.5$, $1$, $2$ ve $4$ için $(1 - \lvert t \rvert / s)_+$ üçgen fonksiyonları ve $s e^{-s}$ ağırlığıyla karışımları olan $e^{-\lvert t \rvert}$ (kalın). Her üçgen bir karakteristik fonksiyondur, dolayısıyla karışım da öyledir.
:::

$g(0) = 1$ olan, $[0, \infty)$ üzerinde dışbükey ve artmayan, limiti $0$ olan her çift sürekli $g$ fonksiyonu böyle bir karışımdır. Bu, Pólya ölçütüdür ve @exr:chf-polya-general alıştırmasının konusudur. Örneğin $0 < a \le 1$ için $e^{-\lvert t \rvert^a}$ fonksiyonunun bir karakteristik fonksiyon olduğunu gösterir.

::: check chk:chf-vectors
1. $X$ standart normal olsun ve $Y = X$ olsun. $\varphi_{(X, Y)}(s, t)$, $\varphi_X(s) \varphi_Y(t)$ çarpımı mıdır?
2. @thm:chf-cramer-wold teoremini kullanarak, standart normal bir $Z$ için $(Z, (-1)^n Z)$ dizisinin dağılımda yakınsamadığını gösterin.
3. $\frac12 (1 - \lvert t \rvert)_+ + \frac12 (1 - \lvert t \rvert / 3)_+$ fonksiyonunun bir karakteristik fonksiyon olduğunu gösterin ve $t = 2$ noktasındaki değerini bulun. $\cos t$ neden pozitif tanımlıdır?
:::
