---
title: "Analitik bir kümenin ideali"
source: content/N15-several-complex-variables/09-coherent-sheaves/05-ochr-cartan.md
source_hash: "e6fb5c32"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$A$, bir $X$ karmaşık manifoldunda analitik bir küme olsun (@def:aset-analytic). $A$ üzerinde sıfır olan fonksiyonlar bir ideal demeti oluşturur; buna **analitik kümenin ideal demeti** (ideal sheaf of an analytic set) denir:

$$ \mathcal{I}_A(U) = \{f \in \mathcal{O}(U) : f = 0 \text{, şu küme üzerinde: } A \cap U\} . $$ {#eq:ochr-ideal-sheaf}

Bunun $x$'teki sapı, @sec:aset-definition kısmındaki $\mathcal{I}(A_x)$ idealidir ve $x \notin A$ için $\mathcal{O}_x$'tir. Bir $a$ noktasının yakınında $A$ kümesinin $f_1 = \dots = f_m = 0$ denklemleri vardır. Nullstellensatz gereğince $f_i$'ler, $a$ yakınındaki her $x$'te, radikali $\mathcal{I}(A_x)$ olan bir ideal üretir. Bunun yerine $\mathcal{I}(A_a)$'nın üreteçlerini seçebiliriz. Ama bunlar yakındaki $x$ noktalarında da $\mathcal{I}(A_x)$'i üretir mi?

::: theorem thm:ochr-cartan (Cartan koherentlik teoremi) {lean="none: rests on thm:aset-parametrization and cor:ochr-calculus"}
Bir $X$ karmaşık manifoldundaki analitik bir $A$ kümesinin $\mathcal{I}_A$ ideal demeti koherenttir. Demek ki $f_1, \dots, f_m$, $a$ yakınında, filizleri $\mathcal{I}(A_a)$'yı üreten fonksiyonlarsa, $a$ yakınındaki bütün $x$'ler için $\mathcal{I}(A_x)$'i üretirler.
:::

Bu, **Cartan koherentlik teoremi**dir (Cartan's coherence theorem). İspatta $A$'nın yerel parametrelemesini kullanırız (@thm:aset-parametrization). Plan şöyledir.

1. Teoremi $0$'daki indirgenemez bir filize indirgeriz; $A$, parametreleme teoremindeki gibi bir $P' \subseteq \mathbb{C}^d$ polidiskinin üzerindedir.
2. O teoremin denklemleri $P$ polidiski üzerinde koherent bir $\mathcal{F} \subseteq \mathcal{I}_A$ demeti üretir. Genel olarak bu demet $\delta$'nın sıfırlarının üzerinde fazla küçüktür.
3. $P$'nin bütün noktalarında, açıkça verilen bir $N$ sayısıyla, $\mathcal{I}_A = (\mathcal{F} : \delta^N)$ olduğunu gösteririz. Bu demet @cor:ochr-calculus gereğince koherenttir.

3\. adım için, bir $x$ noktasının yakınında $A$ üzerinde sıfır olan bir $f$ fonksiyonu alırız. $W_j$ polinomlarına böler ve bir $g$ polinomu elde ederiz. Bu polinom, yalnızca $x$ yakınında değil, $A$'nın küçük bir açık $V' \subseteq P'$ kümesi üzerindeki bütün parçasında sıfırdır. O zaman $\delta^Ng$, derecesinin izin verdiğinden daha çok sıfırı olan tek değişkenli bir polinoma dönüşür.

::: proof
*İndirgeme.* İfade yereldir, dolayısıyla $a = 0 \in \mathbb{C}^n$ olsun ve $A$, $0$ yakınında analitik bir küme olsun. $0 \notin A$ ise $0$ yakınında $\mathcal{I}_A = \mathcal{O}$'dur. Aksi hâlde $A^1, \dots, A^s$, $0$ yakınında, $A_0$'ın indirgenemez bileşenlerini temsil eden analitik kümeler olsun. O zaman $0$ yakınında $A = A^1 \cup \dots \cup A^s$'dir, dolayısıyla $0$ yakınında $\mathcal{I}_A = \mathcal{I}_{A^1} \cap \dots \cap \mathcal{I}_{A^s}$'dir. @cor:ochr-calculus sonucunun 3. maddesi gereğince teoremi her $A^i$ için ispatlamak yeterlidir. Demek ki $A_0$ indirgenemez, $\mathfrak{p} = \mathcal{I}(A_0)$ ve $d = \dim \mathcal{O}_n/\mathfrak{p}$ olsun. $d = n$ için $\mathfrak{p} = 0$'dır, dolayısıyla $A$, $0$'ın bir komşuluğudur ve $0$ yakınında $\mathcal{I}_A = 0$'dır.

$d < n$ olsun. Doğrusal bir koordinat değişiminden sonra @thm:aset-parametrization teoreminin $W_j$ ve $Q_j$ polinomları, $\delta$ diskriminantı ve bir $P = P' \times P''$ polidiski vardır. $k_j$, $W_j$'nin derecesi ve $k = k_{d + 1}$ olsun. $\mathcal{F} \subseteq \mathcal{O}_P$, şu fonksiyonların ürettiği ideal demeti olsun:

$$ W_j(z', z_j) \quad (j > d) \qquad \text{ve} \qquad \delta(z') \, z_j - Q_j(z', z_{d + 1}) \quad (j > d + 1) . $$ {#eq:ochr-small-ideal}

Bu demet koherenttir ve bütün fonksiyonları $A \cap P$ üzerinde sıfırdır. $N = \sum_{j > d + 1} (k_j - 1)$ koyarız ve şunu iddia ederiz:

$$ \mathcal{I}_A = (\mathcal{F} : \delta^N) \quad \text{şunun üzerinde: } P . $$ {#eq:ochr-colon}

@cor:ochr-calculus sonucunun 6. maddesi gereğince bu, teoremi ispatlar. Teoremin son ifadesi @lem:ochr-near lemmasının 1. maddesidir.

*$\supseteq$ kapsaması.* $x \in P$ olsun ve $f \in \mathcal{O}_x$ için $\delta^Nf \in \mathcal{F}_x$ olsun. O zaman $x$ yakınında $A$ üzerinde $\delta^Nf = 0$'dır, dolayısıyla $A$'nın $x$ yakınındaki, $\delta \ne 0$ olan bütün noktalarında $f = 0$'dır. @thm:aset-parametrization teoreminin 3. maddesi gereğince bu noktalar $A \cap P$'de yoğundur. Demek ki süreklilik gereğince $x$ yakınında $A$ üzerinde $f = 0$'dır.

*$\subseteq$ kapsaması.* $x = (x', x_{d + 1}, \dots, x_n) \in P$ ve $f \in \mathcal{I}(A_x)$ olsun. $R = \mathcal{O}_{d, x'}$ olsun. Bir $j$ için $W_j(x', x_j) \ne 0$ ise $W_j$, $x$'te tersinirdir ve $\mathcal{F}_x = \mathcal{O}_x$'tir. Demek ki bütün $j > d$'ler için $W_j(x', x_j) = 0$ olsun.

*Adım 1. Polinomları ayırın.* @thm:ochr-oka teoreminin ispatının 3. adımındaki gibi $W_j = W'_jW''_j$ yazarız. Burada $W'_j$, $R$ üzerinde $z_j - x_j$'ye göre derecesi $k'_j \ge 1$ olan bir Weierstrass polinomu, $W''_j$ ise $R$ üzerinde $z_j$'ye göre, $W''_j(x', x_j) \ne 0$ olan, derecesi $k_j - k'_j$ olan monik bir polinomdur. $E = \prod_{j > d} W''_j$ olsun. Bu, $\mathcal{O}_x$'in bir tersinir elemanıdır.

*Adım 2. Bölün.* $f$'yi, $z_n$ değişkenine göre, $W'_n$'ye böleriz. Kalan, $z_n$'ye göre bir polinomdur. Katsayılarını, $z_{n - 1}$ değişkenine göre, $W'_{n - 1}$'e böleriz ve böyle devam ederiz (@thm:wprp-division). Bu şunu verir:

$$ f = \sum_{j > d} q_jW'_j + r , \qquad r \in R[z_{d + 1}, \dots, z_n] , $$ {#eq:ochr-divided}

burada $r$'nin $z_j$'ye göre derecesi $k'_j$'den küçüktür. $EW'_j$, $W_j$'nin bir katı olduğundan $Ef - Er \in \mathcal{F}_x$'tir. $g = Er$ polinomunun $z_j$'ye göre derecesi en çok $(k_j - k'_j) + (k'_j - 1) = k_j - 1$'dir.

*Adım 3. $g$, $A$'nın $x'$'in bir komşuluğu üzerindeki bütün noktalarında sıfırdır.* $V = V' \times V''$, merkezi $x$ olan, üzerinde $f$ ve $q_j$'lerin holomorf olduğu ve @eq:ochr-divided eşitliğinin geçerli olduğu, $A \cap V$ üzerinde de $f = 0$ olan bir polidisk olsun. $r$, $W'_j$ ve $W''_j$ polinomlarının katsayıları $V'$ üzerinde holomorf olsun. @lem:wprp-good gereğince $V'$'yi, $z' \in V'$ için $W'_j(z', \cdot)$'nin bütün sıfırları $V''$'nin $z_j$'ye ait diskinde olacak kadar küçük yapabiliriz. Şimdi $y = (y', y_{d + 1}, \dots, y_n) \in A \cap P$ ve $y' \in V'$ olsun. O zaman bütün $j > d$'ler için $W_j(y', y_j) = 0$'dır. İki durum vardır.

- Bir $j$ için $W''_j(y', y_j) = 0$'dır. O zaman $E(y) = 0$ ve $g(y) = 0$'dır.
- Bütün $j > d$'ler için $W'_j(y', y_j) = 0$'dır. O zaman $V'$'nin seçimi gereğince $y \in V$'dir ve @eq:ochr-divided, $0 = f(y) = r(y)$ verir. Demek ki $g(y) = 0$'dır.

*Adım 4. Sıfırları sayın.* $j > d + 1$ için $\mathcal{F}$ modülünde $\delta z_j \equiv Q_j$'dir. $g$'nin her tek terimlisinde $z_{d + 2}, \dots, z_n$'nin üslerinin toplamı en çok $N$'dir. Demek ki $\delta^Ng$, $\mathcal{F}$ modülünde, katsayıları $\mathcal{O}(V')$'de olan, $z_{d + 1}$'e göre bir polinomdur. Monik $W_{d + 1}$ polinomuna bölme şunu verir:

$$ \delta^Ng \equiv H(z', z_{d + 1}) \mod \mathcal{F}(V' \times P'') , \qquad \deg H < k . $$ {#eq:ochr-one-variable}

Demek ki $H$, $A \cap P$'nin $V'$ üzerindeki bütün noktalarında sıfırdır. $z' \in V'$ ve $\delta(z') \ne 0$ olsun. O zaman $W_{d + 1}(z', \cdot)$'nin birbirinden farklı $k$ sıfırı vardır. @eq:aset-sheets gereğince bunların her biri, $A$'nın $z'$ üzerindeki bir noktasının $z_{d + 1}$ koordinatıdır. Demek ki $H(z', \cdot)$'nin $k$ sıfırı vardır ve derecesi $k$'den küçüktür, buna göre $H(z', \cdot) = 0$'dır. Bu $z'$'ler $V'$'de yoğundur, dolayısıyla $H = 0$'dır.

Bundan $\delta^NEf \in \mathcal{F}_x$ çıkar. $E$ tersinir olduğundan $\delta^Nf \in \mathcal{F}_x$'tir.
:::

::: example ex:ochr-cartan (Bir uzay eğrisi)
$A \subseteq \mathbb{C}^3$, $t \mapsto (t^2, t^3, t^5)$'in görüntüsü olsun. Burada $d = 1$ ve $z' = z_1$'dir. Parametreleme teoreminin denklemleri şunlardır:

$$ W_2 = z_2^2 - z_1^3 , \quad W_3 = z_3^2 - z_1^5 , \quad \delta = 4z_1^3 , \quad \delta z_3 - Q_3 = 4z_1^3z_3 - 4z_1^4z_2 . $$ {#eq:ochr-curve-equations}

Sonuncusu için $4t^6 \cdot t^5 = 4t^8 \cdot t^3$ olduğuna dikkat edin. İspat $N = k_3 - 1 = 1$ verir. Eğri üzerinde $z_3 = z_1z_2$ de geçerlidir. $\mathcal{I}_A = (z_2^2 - z_1^3, \; z_3 - z_1z_2)$ olduğunu iddia ediyoruz.

Gerçekten de $z_3 - z_1z_2$ modülünde her filiz, $z_1, z_2$'ye göre bir filizdir. $z_2^2 = z_1^3$ sivri noktalı eğrisi üzerinde sıfır olmak zorundadır, dolayısıyla @thm:aset-hypersurface gereğince $z_2^2 - z_1^3$'ün bir katıdır. Bu akıl yürütme her noktada geçerlidir.

$\mathcal{F}_0$ ideali daha küçüktür. Onu üreten, @eq:ochr-curve-equations içindeki üç fonksiyonun mertebesi $0$ ya da $1$ olan terimi yoktur; $z_3 - z_1z_2$'nin ise $z_3$ terimi vardır. Demek ki $z_3 - z_1z_2 \notin \mathcal{F}_0$'dır, ama $\delta \cdot (z_3 - z_1z_2) \in \mathcal{F}_0$'dır. $z_1 \ne 0$ olan bir noktada $\delta$ fonksiyonu tersinirdir ve $\mathcal{F} = \mathcal{I}_A$'dır.

*Farkı gören bir sayı.* $z_1 = c$ düzlemiyle keser ve $\mathcal{O}_{3, x}/(\mathcal{F}_x, z_1 - c)$'nin boyutlarını düzlemin $x$ noktaları üzerinden toplarız. $c = 0$ için yalnızca $x = 0$ sayılır ve boyutu 4 olan $\mathbb{C}\{z_2, z_3\}/(z_2^2, z_3^2)$'yi elde ederiz. $c \ne 0$ için $z_2 = \pm c^{3/2}$ olan iki nokta vardır ve toplam 2'dir. $\mathcal{I}_A$ için toplam bütün $c$'ler için 2'dir: $c = 0$'da $\mathbb{C}\{z_2, z_3\}/(z_2^2, z_3)$ vardır. @fig:ochr-cartan iki toplamı gösteriyor.
:::

::: figure fig:ochr-cartan {fig=n15-ochr-cartan width=1.0 panels=2}
Solda: @ex:ochr-cartan içindeki eğri, $z_1, z_2$ koordinatlarında görüldüğü gibi, ve $\delta = 0$ doğrusu. Sağda: $z_1 = c$ dilimleri üzerinde boyutların toplamları, $\mathcal{I}_A$ için ve $\mathcal{F}$ için.
:::

*Şemsiye.* $A = \{x^2 = y^2z\} \subseteq \mathbb{C}^3$ Whitney şemsiyesi olsun (@ex:aset-umbrella). $f = x^2 - y^2z$ fonksiyonu $0$'da indirgenemezdir, dolayısıyla $\mathcal{I}(A_0) = (f)$'dir. Cartan koherentlik teoremi gereğince $f$, $\mathcal{I}_A$'yı $0$ yakınında üretir. $c \ne 0$ olan $(0, 0, c)$ noktalarında $f$'nin filizi artık indirgenemez değildir: $z$'nin $c$ yakınında holomorf bir köküyle $f = (x - y\sqrt{z})(x + y\sqrt{z})$'dir. İki çarpan farklı asal elemanlardır ve @thm:aset-hypersurface gereğince $(f)$ orada da idealin tamamıdır. @exr:ochr-real-umbrella alıştırmasının gösterdiği gibi, gerçek sayılar üzerinde bu geçerli değildir.

$\mathcal{J} \subseteq \mathcal{O}_X$ bir ideal demeti olsun. $\sqrt{\mathcal{J}}$ *radikali*, her $x$ noktasındaki filizi $\sqrt{\mathcal{J}_x}$'te olan fonksiyonların demetidir. $\mathcal{J}$'nin *sıfır kümesi*, $\mathcal{J}_x \ne \mathcal{O}_x$ olan $x$ noktalarının $V(\mathcal{J})$ kümesidir. Koherent bir $\mathcal{J}$ için bu, $\mathcal{O}_X/\mathcal{J}$'nin desteğidir ve her noktanın yakınında $\mathcal{J}$'nin üreteçlerinin ortak sıfırlarının kümesidir.

::: corollary cor:ochr-radical (Radikaller) {lean="none: rests on thm:ochr-cartan and thm:aset-nullstellensatz"}
$\mathcal{J}$, $X$ üzerinde koherent bir ideal demeti ve $A = V(\mathcal{J})$ olsun. O zaman $\sqrt{\mathcal{J}} = \mathcal{I}_A$'dır ve bu demet koherenttir. Her noktanın, üzerinde bir $m$ için $(\mathcal{I}_A)^m \subseteq \mathcal{J}$ olan bir komşuluğu vardır.
:::

::: proof
$x \in X$ olsun. $\mathcal{J}$'nin $x$ yakınındaki üreteçlerinin sıfır kümesi $A$ olduğundan $A_x = \mathcal{V}(\mathcal{J}_x)$'tir. @thm:aset-nullstellensatz gereğince $\mathcal{I}(A_x) = \sqrt{\mathcal{J}_x}$'tir. Demek ki iki demet aynıdır ve $\mathcal{I}_A$, @thm:ochr-cartan gereğince koherenttir. $f_1, \dots, f_s$, $\mathcal{I}(A_x)$'i üretsin ve bütün $i$'ler için $f_i^e \in \mathcal{J}_x$ olsun. $m = se$ için $f_i$'lerden oluşan $m$ çarpanlı her çarpım $\mathcal{J}_x$'tedir, dolayısıyla $\mathcal{I}(A_x)^m \subseteq \mathcal{J}_x$'tir. $(\mathcal{I}_A)^m$ demeti sonlu tiplidir ve @lem:ochr-near lemmasının 3. maddesi $x$ yakınındaki kapsamayı verir.
:::

::: check chk:ochr-cartan
1. $\mathbb{C}^2$'deki $t \mapsto (t^2, t^3)$ sivri noktalı eğrisi için ispattaki $\mathcal{F}$'yi ve $N$'yi bulun. @eq:ochr-colon ne söyler?
2. @ex:ochr-cartan içinde $z_3 - z_1z_2$'yi, $z_1 \ne 0$ olan bir noktanın yakınında, $\mathcal{F}$'nin üreteçlerinin bir bileşimi olarak yazın.
:::
