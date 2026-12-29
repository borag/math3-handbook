---
title: Birinci limit teoremi
source: content/N24-integral-equations/10-toeplitz-szego/05-tplz-first-szego.md
source_hash: "a3cbac1a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısımda $a$ sembolü, $L^1(\mathbb{T})$'de $a \ge 0$ olan ve ölçüsü pozitif olan bir küme üzerinde $a > 0$ olan bir fonksiyondur. Sınırlı olması gerekmez, çünkü yalnızca $T_n(a)$ matrislerini kullanırız. Ardışık iki determinantın oranı, polinomlar üzerinden bir integralin en küçük değeridir. Sonra Hardy uzayı bu oranın limitini verir.

$\log a \le a$ olduğundan $\int \log a \, dm$ integrali vardır ve bir gerçek sayı ya da $-\infty$'dur. Şöyle koyarız:
$$ G(a) = \exp \Big( \int \log a \, dm \Big) , \qquad G(a) = 0 \ \text{, eğer } \int \log a \, dm = - \infty . $$

## En küçük değer olarak oran

$p(z) = \sum_{k=0}^{n-1} p_k z^k$ polinomu için
$$ \int |p|^2 a \, dm = \sum_{j, k = 0}^{n-1} \overline{p_j} \, p_k \int z^{k-j} a \, dm = \sum_{j, k = 0}^{n-1} \overline{p_j} \, a_{j-k} \, p_k . $$ {#eq:tplz-quadratic-form}
Demek ki $T_n(a)$, $\int \overline{f} g \, a \, dm$ iç çarpımı için $1, z, \dots, z^{n-1}$'in Gram matrisidir. İntegral 0 ise sonsuz olan $\{a > 0\}$ kümesi üzerinde $p = 0$'dır, dolayısıyla $p = 0$'dır. Buradan $T_n(a)$ pozitif tanımlıdır ve her $n$ için $D_n(a) > 0$'dır.

::: lemma lem:tplz-least (İki determinantın oranı) {lean="none: the library has no Toeplitz matrices of a symbol, and the book does the elimination by hand"}
Her $n \ge 0$ için
$$ \frac{D_{n+1}(a)}{D_n(a)} = \min_p \int |p|^2 a \, dm = \min_q \int |q|^2 a \, dm , $$ {#eq:tplz-least}
burada $p$, baş katsayısı 1 olan $n$. dereceden polinomları, $q$ ise derecesi en çok $n$ olan ve $q(0) = 1$'i sağlayan polinomları tarar.
:::

::: proof
$n = 0$ için üç sayı da $a_0$'dır. $n \ge 1$ olsun ve $p = z^n + \sum_{k < n} c_k z^k$ yazın. $v$, $0 \le j < n$ için elemanları $v_j = a_{j-n}$ olan sütun olsun. $a$ gerçek değerli olduğundan $a_{n-k} = \overline{v_k}$'dir. Demek ki
$$ T_{n+1}(a) = \begin{pmatrix} T_n(a) & v \\ v^* & a_0 \end{pmatrix} , \qquad \int |p|^2 a \, dm = c^* T_n(a) c + c^* v + v^* c + a_0 . $$
$T = T_n(a)$ ve $w = c + T^{-1} v$ yazın. O zaman son ifade $w^* T w + a_0 - v^* T^{-1} v$'dir. $T$ matrisi pozitif tanımlıdır, dolayısıyla en küçük değer, $w = 0$'da alınan $s = a_0 - v^* T^{-1} v$'dir. $T_{n+1}(a)$'nın son satırından, ilk $n$ satırın $v^* T^{-1}$ katını çıkarırsak son satır $(0, \dots, 0, s)$ olur. Bu, determinantı değiştirmez. Demek ki $D_{n+1}(a) = s \, D_n(a)$'dır.

İkinci biçim için çember üzerinde $q(z) = z^n \overline{p(z)}$ olsun. Bu, katsayıları $q_k = \overline{p_{n-k}}$ olan polinomdur. Demek ki $q(0) = \overline{p_n} = 1$'dir ve çember üzerinde $|q| = |p|$'dir. $q(0) = 1$ olan her $q$, tam olarak bir $p$'den gelir.
:::

$n$ ile birlikte $q$ polinomlarının kümesi büyür. Demek ki oranlar azalır,
$$ a_0 = \frac{D_1(a)}{D_0(a)} \ge \frac{D_2(a)}{D_1(a)} \ge \frac{D_3(a)}{D_2(a)} \ge \cdots > 0 , $$
ve bir limitleri vardır. Bu limit, $\int |q|^2 a \, dm$'nin, $q(0) = 1$ olan bütün $q$ polinomları üzerinden infimumudur. @fig:tplz-minimum en iyi polinomlardan ikisini gösterir.

::: figure fig:tplz-minimum {fig=n24-tplz-minimum width=0.85}
$a(e^{i\theta}) = \frac52 - 2\cos\theta$ sembolü ve derecesi 1 ve 4 olan en iyi polinomlar için $|p|^2$ fonksiyonları. En iyi polinom, $a$'nın küçük olduğu yerde büyüktür. Kesikli eğri $\frac{2}{a}$'dır.
:::

## Teorem

::: theorem thm:tplz-first-szego (Szegő'nün birinci limit teoremi) {lean="none: the library has no Toeplitz determinants and no Hardy space"}
$a \ge 0$, $L^1(\mathbb{T})$'de olsun ve ölçüsü pozitif olan bir küme üzerinde $a > 0$ olsun. O zaman
$$ \lim_{n \to \infty} \frac{D_{n+1}(a)}{D_n(a)} = \lim_{n \to \infty} D_n(a)^{1/n} = G(a) = \exp \Big( \int \log a \, dm \Big) . $$ {#eq:tplz-first-szego}
:::

::: proof
İkinci limit birincisinden çıkar, çünkü $D_n(a)$ ilk $n$ oranın çarpımıdır. $[-\infty, \infty)$'da limiti olan bir dizinin ortalamalarının limiti aynıdır; bunu oranların logaritmaları için kullanırız.

$L$, oranların limiti olsun. @lem:tplz-least gereğince $L$, $q(0) = 1$ olan $q$ polinomları üzerinden bir infimumdur. $L \ge G(a)$ alt sınırı, böyle her $q$ için Jensen eşitsizliği gereğince geçerlidir. Üst sınır için iyi polinomlar gerekir. $|q|^2 = \frac{G(a)}{a}$ almak isterdik. $a$'da küçük bir değişiklik dışında bir dış fonksiyonun bu özelliği vardır ve onun Fejér ortalamaları polinomdur.

*Alt sınır.* $G(a) > 0$, yani $\log a \in L^1(\mathbb{T})$ olduğunu varsayabiliriz. $q$, $q(0) = 1$ olan bir polinom olsun. @thm:tplz-log-integrable gereğince $\log |q|$ integrallenebilirdir ve $\int \log |q| \, dm \ge \log |q(0)| = 0$'dır. Demek ki $h = \log (|q|^2 a)$ fonksiyonu integrallenebilirdir. Üstel fonksiyon için Jensen eşitsizliği (@prop:lsp-jensen) gereğince
$$ \int |q|^2 a \, dm = \int e^h \, dm \ge e^{\int h \, dm} = \exp \Big( 2 \int \log |q| \, dm + \int \log a \, dm \Big) \ge G(a) . $$

*Üst sınır.* $\varepsilon > 0$ ve $a_\varepsilon = a + \varepsilon$ olsun. $u = - \frac12 \log a_\varepsilon$ fonksiyonu integrallenebilirdir ve $u \le \frac12 \log \frac1\varepsilon$'dur. @prop:tplz-outer gereğince şunları sağlayan bir $F \in H^\infty$ fonksiyonu vardır:
$$ |F|^2 = \frac{1}{a_\varepsilon} , \qquad F(0) > 0 , \qquad F(0)^2 = \exp \Big( - \int \log a_\varepsilon \, dm \Big) = \frac{1}{G(a_\varepsilon)} . $$
$\sigma_N F$ Fejér ortalaması, derecesi en çok $N$ olan ve 0'daki değeri $F(0)$ olan bir polinomdur. Demek ki $q_N = \frac{\sigma_N F}{F(0)}$, $q_N(0) = 1$ olan bir polinomdur ve
$$ L \le \int |q_N|^2 a \, dm = G(a_\varepsilon) \int |\sigma_N F|^2 a \, dm . $$ {#eq:tplz-upper}
$\sigma_N F = F_N * F$ ve $F_N \ge 0$ çekirdeğinin ortalaması 1 olduğundan $|\sigma_N F| \le \varepsilon^{-1/2}$'dir. Demek ki integralin içindeki fonksiyonlar en çok $\frac a\varepsilon$'dur ve bu integrallenebilirdir. @thm:fejr-fejer gereğince $L^2(\mathbb{T})$'de $\sigma_N F \to F$'dir ve bir alt dizi hemen hemen her yerde yakınsar. Bu alt dizi boyunca baskın yakınsaklık (@thm:mct-dominated) şunu verir:
$$ L \le G(a_\varepsilon) \int |F|^2 a \, dm = G(a_\varepsilon) \int \frac{a}{a + \varepsilon} \, dm \le G(a_\varepsilon) . $$

*$\varepsilon \to 0$ limiti.* $0 < \varepsilon \le 1$ için $\log(a + 1) - \log(a + \varepsilon)$ fonksiyonları negatif değildir ve $\varepsilon$ 0'a azalırken $\log(a+1) - \log a$'ya artar. Monoton yakınsaklık (@thm:mct-monotone) gereğince integralleri yakınsar. $\log(a + 1) \le a$ integrallenebilir olduğundan $\int \log(a + \varepsilon) \, dm \to \int \log a \, dm$'dir; burada limit $-\infty$ olabilir. Demek ki $G(a_\varepsilon) \to G(a)$ ve $L \le G(a)$'dır.
:::

Bu teoreme **Szegő'nün birinci limit teoremi** (first limit theorem of Szegő) denir. İspatta “Jensen” sözcüğü iki sonucu gösterir. Jensen eşitsizliği, bir üstel fonksiyonun ortalamasını bir ortalamanın üsteliyle karşılaştırır. Holomorf fonksiyonların sıfırları için Jensen formülü ise @thm:tplz-log-integrable teoreminin arkasındadır.

::: example ex:tplz-first-opening (Üç köşegenli iki sembol)
$a = \frac52 - z - \frac1z = 2 \, |1 - \frac z2|^2$ için @ex:tplz-one-minus-z örneğini kullanırız. $\log |1 - \frac z2|$'nin ortalaması 0'dır, dolayısıyla $G(a) = 2$'dir. Bu, baştaki 2 limitini açıklar. Üst sınır, büyük $n$ için en iyi polinomları gösterir. Burada $F = \frac{1}{\sqrt2 \, (1 - z/2)}$'dir, dolayısıyla $q$, $\frac{1}{1 - z/2} = 1 + \frac z2 + \frac{z^2}{4} + \cdots$'ye yakındır. $n = 1$ için en iyi polinom $q = 1 + \frac25 z$, en küçük değer $\frac{21}{10}$'dur.

$a = |1 - z|^2 = 2 - z - \frac1z$ için $\frac1a$ fonksiyonu integrallenebilir değildir. $\log |1 - z|$'nin ortalaması yine 0'dır, dolayısıyla $G(a) = 1$'dir. En küçük değeri her $n$ için bulabiliriz. $p$'nin derecesi $n$, baş katsayısı 1 olsun ve $r = (1 - z)p = \sum_{k=0}^{n+1} r_k z^k$ olsun. O zaman $r_{n+1} = -1$ ve $r(1) = 0$'dır, dolayısıyla $r_0 + \dots + r_n = 1$'dir. Cauchy-Schwarz eşitsizliği gereğince
$$ \int |p|^2 a \, dm = \sum_{k=0}^{n+1} |r_k|^2 \ge 1 + \frac{1}{n+1} . $$
Eşitlik $r_0 = \dots = r_n = \frac{1}{n+1}$ için, yani $p = \frac{1 + 2z + 3z^2 + \dots + (n+1) z^n}{n+1}$ için geçerlidir. Demek ki $\frac{D_{n+1}}{D_n} = \frac{n+2}{n+1}$'dir ve bu oranların çarpımı $D_n = n + 1$'dir. Oranlar, teoremin söylediği gibi, 1'e yakınsar, ama $D_n / G^n = n + 1$'in sonlu bir limiti yoktur.
:::

İkinci sembol bir uyarıdır. Teorem $D_n$'nin üstel büyümesini bulur, daha ince bir şey bulmaz.

## Öngörü

Teoremin rastgele diziler için bir anlamı vardır. $X_0, X_1, X_2, \dots$, ortalaması 0 olan karmaşık rastgele değişkenler olsun ve $\overline{X_j} X_k$'nin beklenen değeri $a_{j-k}$ olsun. Demek ki iki terimin korelasyonu yalnızca indislerinin farkına bağlıdır. @eq:tplz-quadratic-form gereğince $p = z^n + \sum_{k<n} c_k z^k$ için $\int |p|^2 a \, dm$ sayısı, $|X_n + c_{n-1} X_{n-1} + \dots + c_0 X_0|^2$'nin beklenen değeridir. Demek ki $D_{n+1}/D_n$, $X_n$'yi önceki $n$ değerin bir doğrusal bileşimiyle öngörürsek, en küçük ortalama karesel hatadır. $G(a)$ limiti, bütün geçmişten yapılan bir öngörünün en küçük hatasıdır. $G(a) = 0$ ise geçmiş, sıradaki değeri belirler. Bu, bir yay üzerinde $a = 0$ ise olur; logaritması integrallenebilir olmayan $e^{-1/|\theta|}$ gibi pozitif bir fonksiyon için de olur.

İki açıklama bu kısmı başka konulara bağlar. En iyi $p$ polinomları, $\int \overline{f} g \, a \, dm$ iç çarpımı için $1, z, \dots, z^{n-1}$'e ortogonaldir. Bunlar, [@simon2005b]'nin konusu olan, birim çember üzerindeki ortogonal polinomlardır. $a \ge 0$ bir trigonometrik polinomsa $|f|^2 = a$ olan $f$ dış fonksiyonunun kendisi bir polinomdur. Bu, C6'nın ispatladığı Fejér ve Riesz teoremidir.

::: check chk:tplz-first-szego
1. $a(e^{i\theta}) = 5 + 4\cos\theta = |2 + z|^2$ için $D_1$'i, $D_2$'yi, oranlarını ve $G(a)$'yı hesaplayın.
2. Çemberin bir yarısında $a = 2$, öteki yarısında $a = \frac12$ olsun. $D_{n+1}/D_n$'nin limiti nedir? İki yarının konumuna bağlı mıdır?
3. Neden $D_{n+1}(a)/D_n(a) \le a_0$'dır ve neden $G(a) \le a_0$'dır?
:::
