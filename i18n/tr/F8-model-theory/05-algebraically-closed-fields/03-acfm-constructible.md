---
title: "Polinom kümelerinin gölgeleri"
source: content/F8-model-theory/05-algebraically-closed-fields/03-acfm-constructible.md
source_hash: "0498fd47"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Eleme, cebirsel kapalı bir cismin tanımlanabilir kümelerinin neler olduğunu söyler. Bu kısım bu kümelere ad verir, gölgelerinin aynı biçimde olduğunu ispatlar ve ispatı bir programa dönüştürür. Bu kısımda $K$ cebirsel kapalı bir cisimdir ve “tanımlanabilir”, parametreleri $K$ içinde olmak üzere tanımlanabilir demektir.

## İnşa edilebilir kümeler

Bir $X \subseteq K^n$ kümesi, $f_1, \dots, f_r, g \in K[x_1, \dots, x_n]$ olmak üzere
$$ \{ x \in K^n : f_1(x) = \dots = f_r(x) = 0, \ g(x) \neq 0 \} $$
biçimindeki kümelerin sonlu bir birleşimiyse *inşa edilebilir*dir. Bu, $K^n$ varyetesi için G7'deki @def:vdim-constructible tanımıdır. Orada kapalı kümeler, polinomlardan oluşan $S$ kümelerinin $Z(S)$ sıfır kümeleridir ve @cor:noeth-polynomials gereğince her $Z(S)$, sonlu sayıda polinomun sıfır kümesidir. O zaman bir açık küme, $\{h \neq 0\}$ kümelerinin sonlu bir birleşimidir. Demek ki $U$ açık ve $Z$ kapalı olmak üzere bir $U \cap Z$ kümesi, yukarıdaki biçimdeki kümelerin sonlu bir birleşimidir ve bu biçimdeki her küme $Z(f_1, \dots, f_r) \cap \{g \neq 0\}$'dır.

::: theorem thm:acfm-projection (Tanımlanabilir kümeler inşa edilebilirdir)
$K$ cebirsel kapalı bir cisim olsun.

1. Bir $X \subseteq K^n$ kümesi, ancak ve ancak inşa edilebilir ise parametreli niceleyicisiz bir formülle tanımlanır.
2. Tanımlanabilir her $X \subseteq K^n$ kümesi inşa edilebilirdir.
3. $X \subseteq K^n$ inşa edilebilir olsun ve $F \colon K^n \to K^m$ polinomlarla verilsin. O zaman $F(X)$ inşa edilebilirdir. Özel olarak, inşa edilebilir bir kümenin koordinatlardan bazılarına izdüşümü inşa edilebilirdir.
:::

::: proof
1. Parametreleri $a$ olan bir $t_1 = t_2$ atomik formülü, katsayıları $a$'nın ürettiği alt halkada olan $f = t_1 - t_2$ polinomunun sıfır kümesini tanımlar. Niceleyicisiz bir formülü disjonktif normal biçime getirin. Her tikel evetleme bileşeni, $f_i = 0$ ve $g_j \neq 0$ formüllerinin bir tümel evetlemesidir. $K$ bir tamlık bölgesi olduğundan $g_1 \neq 0 \wedge \dots \wedge g_s \neq 0$, ancak ve ancak $g_1 \cdots g_s \neq 0$ ise geçerlidir; $s = 0$ için $g = 1$ alırız. Demek ki küme inşa edilebilirdir. Tersine, inşa edilebilir bir küme, parametreleri $f_i$'lerin ve $g$'nin katsayıları olan böyle bir formülle tanımlanır.
2. $\varphi(x, a)$, $X$'i tanımlasın. @thm:acfm-elimination gereğince $\operatorname{ACF} \models \forall x \, \forall z \, (\varphi(x, z) \leftrightarrow \theta(x, z))$ olan niceleyicisiz bir $\theta(x, z)$ vardır. Demek ki $\theta(x, a)$, $X$'i tanımlar ve 1. madde uygulanır.
3. $F(X) = \{ y : \exists x \, (x \in X \wedge y = F(x)) \}$ kümesi tanımlanabilirdir. 2. madde uygulanır.
:::

3\. madde, $K^n$ için Chevalley teoremidir. G7 bunu boyut teorisiyle bütün kuazi projektif varyeteler için ispatlar (@prop:vdim-image). Burada teorem elemeden çıkar ve ispat boyuta bakmaz.

::: corollary cor:acfm-line (Doğrunun tanımlanabilir alt kümeleri)
$K$ cebirsel kapalı olsun. $K$'nin her tanımlanabilir alt kümesi sonlu ya da sonlu tümleyenlidir. Demek ki $\mathbb{R}$, $\mathbb{C}$'nin tanımlanabilir bir alt kümesi değildir.
:::

::: proof
@thm:acfm-projection gereğince küme, tek değişkenli $\{f_1 = \dots = f_r = 0, \ g \neq 0\}$ kümelerinin sonlu bir birleşimidir. En az bir $f_i$ sıfırdan farklı bir polinomsa bu küme @prop:idom-roots gereğince sonludur. Aksi hâlde $\{g \neq 0\}$'dır; bu da $g \neq 0$ ise sonlu tümleyenli, $g = 0$ ise boştur. Sonlu ya da sonlu tümleyenli kümelerin sonlu bir birleşimi sonlu ya da sonlu tümleyenlidir. $\mathbb{R}$ ve $\mathbb{C} \setminus \mathbb{R}$ kümelerinin ikisi de sonsuzdur.
:::

Bölüm 10, doğrunun bu özelliğinden başlar ve onun üzerine bir boyut teorisi kurar.

::: example ex:acfm-shadows (Dört kümenin gölgeleri)
1. $\{xy = 1\}$ hiperbolünün birinci eksendeki gölgesi $\{x \neq 0\}$'dır. Bu açıktır ve kapalı değildir, çünkü $K$ içinde $K$'den farklı bir kapalı küme sonludur. Aynı biçimde, $y$'yi unuttuğumuzda $\{(x, y, z) : xy = z, \ z \neq 0\}$ kümesinin gölgesi $\{(x, z) : x \neq 0, \ z \neq 0\}$ olur.
2. $\mathbb{C}^2$ içindeki $\{x^2 + y^2 = 1\}$ çemberinin gölgesi $\mathbb{C}$'dir, çünkü $y^2 = 1 - x^2$'nin her $x$ için bir kökü vardır. $\mathbb{R}$ üzerinde gölge $[-1, 1]$'dir ve bu, noktaların ve $\{g \neq 0\}$ kümelerinin sonlu bir birleşimi değildir.
3. $(x, y) \mapsto (x, xy)$ dönüşümünün görüntüsü $Y = \{u \neq 0\} \cup \{(0, 0)\}$'dır (G7, @ex:vdim-crush). Bu kapalı değildir: $\{u \neq 0\}$ üzerinde $0$ olan bir polinom, her $\{v = c\}$ doğrusunun sonsuz sayıda noktasında $0$'dır, dolayısıyla doğrunun tamamında $0$'dır. Demek ki $Y$'yi içeren her kapalı küme, $Y$'de olmayan $(0, 1)$'i içerir. Tümleyeni de kapalı değildir: her $c \neq 0$ için $(0, c)$'de $0$ olan bir polinom, $v$'ye göre @prop:idom-roots gereğince $(0, 0)$'da da $0$'dır.
:::

@fig:acfm-hyperbola 1. ve 3. maddeleri $\mathbb{R}$ üzerinde çizer; orada iki küme $\mathbb{C}$ üzerindekiyle aynı görünür.

::: figure fig:acfm-hyperbola {fig=f8-acfm-hyperbola width=0.95}
Solda: $xy = 1$ hiperbolü ve birinci eksendeki, $0$ noktası çıkarılmış gölgesi. Sağda: $(x, y) \mapsto (x, xy)$ dönüşümünün görüntüsü; bu, $u = 0$ doğrusu çıkarılmış ve orijin geri konmuş düzlemdir. Resimler gerçek sayılar üzerindedir ve karmaşık noktaları göstermez.
:::

## Elemenin adımı

Şimdi bir varlıksal niceleyiciyi bir programla eleyelim. $y = (y_1, \dots, y_m)$ parametre değişkenleri olsun ve polinomları $\mathbb{Z}[y][x]$ içinde, yani katsayıları $y$'nin polinomları olan $x$ polinomları olarak yazalım. Derece, $x$'e göre derecedir. Özen isteyen tek işlem bölmedir, çünkü baş katsayı tersinir olmayabilir.

::: lemma lem:acfm-pseudo-division (Sözde bölme)
$R$ değişmeli bir halka olsun, $p \in R[x]$'in derecesi $d$ ve baş katsayısı $c$ olsun, $g \in R[x]$'in derecesi de $e$ olsun. $k = \max(e - d + 1, 0)$ diyelim. O zaman $c^k g = s p + r$ olan ve $r = 0$ ya da $\deg r < d$ koşulunu sağlayan $s, r \in R[x]$ vardır.
:::

::: proof
$g = 0$ için $s = r = 0$ alın. Aksi hâlde $e$ üzerinde tümevarım yaparız. $e < d$ ise $k = 0$'dır ve $s = 0$, $r = g$ işe yarar. $e \geq d$ olsun ve $b$, $g$'nin baş katsayısı olsun. O zaman $g' = c g - b x^{e - d} p$ ya $0$'dır ya da derecesi bir $e' < e$'dir. $k' = \max(e' - d + 1, 0)$ olsun; o zaman $k' \leq e - d$'dir. Tümevarımla $c^{k'} g' = s' p + r'$ olur. Bunu $c^{e - d - k'}$ ile çarpın. O zaman $c^{e - d + 1} g = (c^{e - d - k'} s' + c^{e - d} b x^{e - d}) p + c^{e - d - k'} r'$ olur. $g' = 0$ ise $s' = r' = 0$ alın.
:::

İspatın adımlarıyla hesaplanan bu $r$ için $\operatorname{prem}(g, p)$ yazarız. $x$'e göre literallerin bir tümel evetlemesi, $p = 0$ denklemlerinden oluşan sonlu bir $P$ kümesine ve tek bir $q \neq 0$ koşuluna dönüşür; burada $q$, “eşit değildir” koşullarındaki polinomların çarpımıdır.

::: algorithm alg:acfm-projection (Bir niceleyicinin elenmesi)
Girdi: sonlu bir $P \subseteq \mathbb{Z}[y][x]$ kümesi ve $q \in \mathbb{Z}[y][x]$. Çıktı: değişkenleri $y$ olan niceleyicisiz bir $E(P, q)$ formülü.

1. $0$ olan polinomları $P$'den çıkarın.
2. $P$ boşsa, $q$'nun $a$ katsayıları üzerinden $a \neq 0$ formüllerinin tikel evetlemesini döndürün. $q = 0$ ise bu $\bot$'dir.
3. Aksi hâlde derecesi en küçük olan bir $p \in P$ alın; derecesi $d$, baş katsayısı $c \in \mathbb{Z}[y]$ olsun. $P_0$, $P$'de $p$ yerine $p - c x^d$ konarak elde edilen küme olsun.
4. $P = \{p\}$ ise $F$, $\operatorname{prem}(q^d, p)$'nin $a$ katsayıları üzerinden $a \neq 0$ formüllerinin tikel evetlemesi olsun.
5. $P$'nin başka elemanları varsa $P_1$, $P$'de her $p' \neq p$ yerine $\operatorname{prem}(p', p)$ konarak elde edilen küme olsun ve $F = E(P_1, q)$ olsun.
6. $(c = 0 \wedge E(P_0, q)) \vee (c \neq 0 \wedge F)$ formülünü döndürün.
:::

::: proposition prop:acfm-projection-correct (Program doğrudur)
Program durur. Her $K$ cebirsel kapalı cismi ve her $b \in K^m$ için çıktı, ancak ve ancak her $p \in P$ için $p(x, b) = 0$ ve $q(x, b) \neq 0$ olan bir $x \in K$ varsa $b$'de sağlanır.
:::

::: proof
$\mu(P)$, $p \in P$ üzerinden $1 + \deg p$ sayılarının toplamı olsun. 3. ve 5. adımlardaki çağrılarda $\mu$ daha küçüktür. 3. adımda $p$'nin derecesi düşer ya da $p$, $0$ olur. 5. adımda her $p' \neq p$'nin derecesi en az $d$'dir, $\operatorname{prem}(p', p)$'nin derecesi ise $d$'den küçüktür. Demek ki program durur.

$\mu$ üzerinde tümevarım yaparız. $y$ yerine $b$ koyunca $K[x]$ içinde elde ettiğimiz polinom için $p_b$ yazalım. 2. adım doğrudur: $K$ sonsuz olduğundan, ancak ve ancak $q_b$ sıfır polinomu değilse $q_b(x) \neq 0$ olan bir $x$ vardır (@prop:idom-roots). $c(b) = 0$ ise $p_b = (p - c x^d)_b$'dir ve 6. adımın ilk tikel evetleme bileşeni tümevarımla doğrudur. $c(b) \neq 0$ olsun; o zaman $p_b$'nin derecesi $d$'dir.

4\. adım. $d = 0$ ise $p_b = c(b)$'nin kökü yoktur ve $c \cdot 1 = 1 \cdot p + 0$ olduğundan $\operatorname{prem}(1, p) = 0$'dır. Demek ki $F$, olması gerektiği gibi $\bot$'dir. $d \geq 1$ olsun. $K$ cebirsel kapalı olduğundan, $\alpha_i$'ler birbirinden farklı ve $m_i \leq d$ olmak üzere $p_b = c(b) \prod_i (x - \alpha_i)^{m_i}$ olur. Ancak ve ancak $p_b$, $q_b^d$'yi bölüyorsa $p_b$'nin her kökü $q_b$'nin köküdür. Gerçekten de her $\alpha_i$, $q_b \neq 0$'ın bir köküyse @thm:pring-roots gereğince $q_b = h \prod_i (x - \alpha_i)$'dir ve $q_b^d$, $p_b$'nin bir katıdır. $q_b = 0$ ise iki taraf da geçerlidir. Tersine, o zaman $p_b$'nin bir kökü $q_b^d$'nin, dolayısıyla $q_b$'nin köküdür. $c^k q^d = s p + r$ eşitliğini $b$'de hesaplayın ve $c(b)^k$'ye bölün. @thm:pring-division teoremindeki teklik gereğince $r_b / c(b)^k$, $q_b^d$'nin $p_b$'ye bölümünden kalandır. Demek ki ancak ve ancak $r_b \neq 0$ ise $p_b$'nin $q_b(x) \neq 0$ olan bir $x$ kökü vardır; bu da $F$'nin $b$'deki hâlidir.

5\. adım. $b$'deki $c^k p' = s p + r'$ eşitliğinden: $p_b(x) = 0$ ise, $c(b) \neq 0$ olduğundan, ancak ve ancak $r'_b(x) = 0$ ise $p'_b(x) = 0$ olur. Demek ki $P$ ile $P_1$'in ortak sıfırları aynıdır ve $F$ tümevarımla doğrudur.
:::

Çıktı, her karakteristikteki bütün cebirsel kapalı cisimler için aynı formüldür. Birden çok niceleyicili bir formülü prenex biçime getirin, $\forall$ yerine $\neg \exists \neg$ yazın ve niceleyicileri içeriden başlayarak kaldırın. Her $\exists x$, bir disjonktif normal biçimin tikel evetlemelerinin içine geçer. Bu, @thm:acfm-elimination teoreminin ikinci bir ispatıdır. Bir cümlede $y$ yoktur ve çıktı, $\chi_n$ cümlelerinin bir Boole bileşimidir. Demek ki her $p$ için $\operatorname{ACF}_p$ karar verilebilirdir: çıktıyı hesaplayın ve $\mathbb{F}_p$ ya da $\mathbb{Q}$ içinde değerini bulun.

Çağrı ağacının derinliği en çok $\mu(P)$'dir ve her çağrı en çok iki çağrı yapar. Demek ki en çok $2^{\mu(P)}$ yaprak vardır. Sözde kalanların $y$'ye göre derecesi yüksek, tam sayı katsayıları büyük olabilir ve biz bunların büyüklüğü hakkında bir şey öne sürmüyoruz.

::: example ex:acfm-projection-run (İki çalıştırma)
1. $\exists x \, (y x - 1 = 0)$: burada $P = \{yx - 1\}$, $q = 1$, $d = 1$ ve $c = y$'dir. 4. adım $\operatorname{prem}(1, yx - 1) = 1$ verir, dolayısıyla $F$, $1 \neq 0$'dır. $E(\{-1\}, 1)$ çağrısında $d = 0$'dır ve bu çağrı, yanlış olan $(-1 = 0 \wedge 1 \neq 0) \vee (-1 \neq 0 \wedge \bot)$ formülünü verir. Çıktı $y \neq 0$'a denktir.
2. $\exists x \, (a x^2 + b x + c = 0)$: @fig:acfm-cases içindeki resmin gösterdiği gibi çalıştırma önce $a$'ya, sonra $b$'ye, sonra $c$'ye göre durumlara ayrılır. Çıktı $a \neq 0 \vee b \neq 0 \vee c = 0$'a denktir.
:::

::: figure fig:acfm-cases {fig=f8-acfm-cases width=0.95}
$\exists x \, (a x^2 + b x + c = 0)$ için çağrı ağacı. Her düğüm bir baş katsayıyı test eder ve her yaprak, 2. adımdan ya da 4. adımdan gelen bir formüldür. Resim yapraklardaki $1 \neq 0$ ve $\bot$ formüllerini göstermez; yalnızca doğru ya da yanlış yazar.
:::

`acf` paketi bu adımları kesin tam sayılarla yapar. Paketin `Exists` fonksiyonu altı adımı izler.

::: check chk:acfm-constructible
1. Programı $\exists x \, (x^2 - y = 0 \wedge x \neq 0)$ üzerinde çalıştırın. Hangi çıktıyı elde ediyorsunuz?
2. 4\. adım neden $q$'yu değil $q^d$'yi kullanır? $p$'nin $q$'yu bölmediği, ama $p$'nin her kökünün $q$'nun kökü olduğu bir örnek verin.
3. $\{(x, y) \in \mathbb{C}^2 : \exists z \, (x z^2 + y z + 1 = 0)\}$ kümesi açık mıdır, kapalı mıdır, yoksa hiçbiri midir?
:::
