---
title: Çözümler
source: content/N24-integral-equations/10-toeplitz-szego/solutions.md
source_hash: "a9121211"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:tplz-opening
1. Burada $a_1 = 1$, $a_{-2} = 3$ ve öteki bütün katsayılar 0'dır. Demek ki
$$ T_3(a) = \begin{pmatrix} 0 & 0 & 3 \\ 1 & 0 & 0 \\ 0 & 1 & 0 \end{pmatrix} . $$
2. Logaritma $b = \log c$'dir, dolayısıyla $G = c$ ve $k \ne 0$ için $b_k = 0$'dır. Limit $e^0 = 1$'dir. $T_n(a) = cI$ olduğundan $D_n = c^n = G^n$'dir ve sonuç her $n$ için doğrudur.
3. $D_1 = 2$, $D_2 = 3$, $D_3 = 4$. $\frac32$ ve $\frac43$ oranları $D_n = n + 1$ dizisine aittir. Oranlar 1'e yakınsar, ama $D_n$'nin sonlu bir limiti yoktur. $2 - 2\cos\theta$ sembolü $\theta = 0$'da 0'dır ve logaritması orada sınırlı değildir.
:::

::: answer chk:tplz-hardy
1. $z^2$ ve $\frac{1}{1 - z/2} = \sum_{k \ge 0} 2^{-k} z^k$. Öteki iki fonksiyonun $k = -1$'deki katsayısı 1'dir.
2. Fonksiyon, ölçüsü pozitif olan bir küme üzerinde 0'dır. @thm:tplz-log-integrable gereğince $H^2$'de bu özelliği taşıyan bir fonksiyon 0'dır. İkinci fonksiyon vardır: @prop:tplz-outer önermesinde bir yarıda $u = 0$, öteki yarıda $u = -\log 2$ alın.
3. Evet. @ex:tplz-one-minus-z gereğince $\log |3(1 + \frac z3)|$'ün ortalaması $\log 3 = \log |f(0)|$'dır. $z + \frac13$ bir dış fonksiyon değildir. Diskte bir sıfırı vardır, logaritmasının ortalaması $\log \frac13 + \log 3 = 0$'dır ve $\log \frac13 < 0$'dır.
:::

::: answer chk:tplz-toeplitz
1. $T(z^{-1}) f = 2 + 3z$'dir. İkinci durumda $af = z^{-2} + 2z^{-1} + 3 + z + 2z^2 + 3z^3$'tür, dolayısıyla $T(a) f = 3 + z + 2z^2 + 3z^3$'tür.
2. $T(a)^* = T(\overline{a})$'dır ve $b = a \in H^\infty$ ile @prop:tplz-product, $T(\overline{a}) T(a) = T(\overline{a} a)$ verir.
3. Sembol $2\cos\theta$'dır. @cor:tplz-real-symbol gereğince spektrum $[-2, 2]$'dir. Spektrum 0'ı içerir, dolayısıyla $T(a)$'nın sınırlı bir tersi yoktur.
:::

::: answer chk:tplz-hankel
1. Eleman $j + k = 2$ için 1, başka yerlerde 0'dır. Demek ki farklı satırlarda ve sütunlarda üç tane 1 vardır. Rank 3, Hilbert-Schmidt normu $\sqrt3$'tür.
2. $\sum_{k \ge 1} k \, 4^{-k} = \frac{1/4}{(3/4)^2} = \frac49$'dur, dolayısıyla norm $\frac23$'tür. Rankı 1 olan bir matrisin 0 olmayan yalnızca bir tekil değeri vardır. Demek ki iki norm eşittir ve $\lVert H(a) \rVert = \frac23$'tür.
3. Evet. $a$ fonksiyonu süreklidir ve @cor:tplz-product-error sonucunun 1. maddesinde bu yeterlidir.
:::

::: answer chk:tplz-first-szego
1. $a_0 = 5$ ve $a_{\pm 1} = 2$'dir. Demek ki $D_1 = 5$, $D_2 = 25 - 4 = 21$ ve $\frac{D_2}{D_1} = 4.2$'dir. $\log |2 + z|^2 = \log 4 + 2 \log |1 + \frac z2|$'nin ortalaması $\log 4$'tür, dolayısıyla $G(a) = 4$'tür.
2. $\log a$'nın ortalaması $\frac12 \log 2 - \frac12 \log 2 = 0$'dır, dolayısıyla limit 1'dir. Konum önemli değildir, çünkü yalnızca $\log a$'nın integrali işe karışır.
3. @lem:tplz-least içinde $q = 1$ polinomu kullanılabilir ve $a_0$'ı verir. Üstel fonksiyon için Jensen eşitsizliği gereğince $G(a) = e^{\int \log a \, dm} \le \int a \, dm = a_0$'dır.
:::

::: answer chk:tplz-eigenvalues
1. Yaklaşık 250. $c = \frac12$ ile @cor:tplz-count gereğince özdeğerlerin en çok $\frac12$ olanlarının payı $m\{a = 0\} = \frac34$'e yakınsar.
2. $\int 4\cos^2\theta \, dm = 2$'ye. $T_n(a)^2$'nin izi, bütün elemanların karelerinin toplamıdır. $2(n-1)$ tane 1 elemanı vardır, dolayısıyla ortalama $2 - \frac2n$'dir.
3. Gerçek değerli bir $a$ için $T_n(a)$ matrisi öz-eşleniktir. Demek ki özdeğerleri gerçektir ve $n$'ye bağlı olmayan bir $[\alpha, \beta]$ aralığındadır. Bir aralık üzerinde Weierstrass teoremi uygulanabilir ve polinomlar her sürekli $F$'ye yaklaşır.
:::

::: answer chk:tplz-exponentials
1. $X$ ile $Y$'nin yerleri değişince teorem $e^{\operatorname{tr}(XY - YX)}$ verir. Bu, birinci determinantın çarpmaya göre tersidir. Kontrol etmek için $A = e^{-X} e^{Y} e^{X} e^{-Y}$ ve $C = e^{-Y} e^{X}$ olsun. O zaman $A^{-1} = e^{Y} e^{-X} C$'dir ve yeni operatör $C \, e^{Y} e^{-X} = C A^{-1} C^{-1}$'dir. $U$ ve $V$ Hilbert-Schmidt operatörleriyle $A^{-1} = I + UV$ yazın. @thm:fdet-trace-class-determinant teoreminin iki kez kullanılan 3. maddesi gereğince $\det(I + CU \cdot VC^{-1}) = \det(I + VU) = \det(I + UV)$'dir. 2. madde gereğince $\det A \cdot \det A^{-1} = 1$'dir.
2. $YX - XY = xy(S^* S - S S^*)$'ın izi $xy$'dir, dolayısıyla determinant $e^{xy}$'dir.
3. $XY$ ve $YX$'in ikisi de iz sınıfı operatörlerdir ve @prop:fdet-trace gereğince izleri eşittir. Demek ki $\operatorname{tr}(YX - XY) = 0$'dır ve determinant $e^0 = 1$'dir.
:::

::: answer chk:tplz-strong-szego
1. $D_n(a) \to e^{xy}$'dir, çünkü $b_1 = x$, $b_{-1} = y$ ve $G = 1$'dir. Limit ancak ve ancak $xy$, $2\pi i$'nin bir tam sayı katıysa, örneğin $y = 0$ için, 1'dir.
2. $T(a_+)$'nın matrisi alt üçgenseldir. Köşelerin iki çarpımı şunlardır:
$$ \begin{pmatrix} 1 & -\frac12 \\ 0 & 1 \end{pmatrix} \begin{pmatrix} 1 & 0 \\ -\frac12 & 1 \end{pmatrix} = \begin{pmatrix} \frac54 & -\frac12 \\ -\frac12 & 1 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 0 \\ -\frac12 & 1 \end{pmatrix} \begin{pmatrix} 1 & -\frac12 \\ 0 & 1 \end{pmatrix} = \begin{pmatrix} 1 & -\frac12 \\ -\frac12 & \frac54 \end{pmatrix} . $$
$\frac12 T_2(a)$ matrisinin köşegeninin iki yerinde de $\frac54$ vardır. Demek ki çarpımlardan hiçbiri ona eşit değildir.
3. Hayır. Burada $k \ne 0$ için $b_k = - \frac{1}{|k|}$'dir ve $\sum_k |k| \, |b_k|^2 = \infty$'dur.
:::

::: answer chk:tplz-singular
1. Birinci durumda $\alpha = 2$'dir ve kuvvet $n^4$'tür. İkinci durumda $\alpha = - \frac14$'tür ve kuvvet $n^{1/16}$'dır.
2. $|1 - z^2|^2 = |1 - z|^2 \, |1 + z|^2$'dir. Tekil noktalar $1$ ve $-1$'dir; ikisinde de $\alpha_j = 1$ ve $\beta_j = 0$'dır. Demek ki $\delta = 2$'dir ve teorem $n^2$ kuvvetini verir. Bu, $\frac{n^2}{4}$'e yakın olan $\big( \frac n2 + 1 \big)^2$ ile uyuşur.
3. $z = e^{i\theta} = - e^{i(\theta - \pi)} = - \omega_{0, 1}(z)$'dir. Demek ki $\alpha = 0$ ve $\beta = 1$'dir ve $\alpha - \beta = -1$ negatif bir tam sayıdır.
:::

## Alıştırmalar

::: solution exr:tplz-matrices
1. $T(z^2)$'nin elemanı $j - k = 2$ için 1, $T(z^{-1})$'in elemanı $k = j + 1$ için 1'dir. İlk dört satır ve sütun şunlardır:
$$ T(z^2): \begin{pmatrix} 0 & 0 & 0 & 0 \\ 0 & 0 & 0 & 0 \\ 1 & 0 & 0 & 0 \\ 0 & 1 & 0 & 0 \end{pmatrix} , \qquad T(z^{-1}): \begin{pmatrix} 0 & 1 & 0 & 0 \\ 0 & 0 & 1 & 0 \\ 0 & 0 & 0 & 1 \\ 0 & 0 & 0 & 0 \end{pmatrix} . $$
Birinci operatör $0, 0, f_0, f_1, \dots$ verir. İkincisi $f_1, f_2, f_3, \dots$ verir ve $f_0$'ı atar.
2. $T(z^{-1}) T(z^2)$ katsayıları iki adım sağa, sonra bir adım sola kaydırır. Hiçbir katsayı kaybolmaz, dolayısıyla çarpım $T(z)$'dir. Öteki sırada $f_0$ kaybolur ve $T(z^2) T(z^{-1}) f = z(f - f_0)$'dır. Bu matrisin 1 satırı ve 0 sütunundaki elemanı 0'dır, ama 2 satırı ve 1 sütunundaki elemanı 1'dir. Demek ki bir Toeplitz operatörü değildir.
:::

::: solution exr:tplz-triangular
1. Matris, köşegeninde 3 olan bir alt üçgensel matristir, dolayısıyla $D_n = 3^n$'dir. Teorem için $3 + z = 3(1 + \frac z3)$ yazın. O zaman $b = \log 3 + \log(1 + \frac z3)$ için $b_0 = \log 3$ ve $k \ge 1$ için $b_{-k} = 0$'dır. Demek ki $G = 3$'tür ve $D_n / G^n$'nin limiti $e^0 = 1$'dir.
2. Matris, köşegeninde 1 olan bir alt üçgensel matristir, dolayısıyla $D_n = 1$'dir. Güçlü limit teoremi, sürekli bir $b$ ile $a = e^b$ gerektirir. Burada $1 + 3z = 3z \, (1 + \frac{1}{3z})$'dir. İkinci çarpanın sürekli bir logaritması vardır, ama $z$'nin yoktur (@pit:tplz-no-log). Demek ki teorem uygulanamaz. Birinci limit teoremi $a \ge 0$ gerektirir ve bu da doğru değildir.
:::

::: solution exr:tplz-self-adjoint
1. Ancak ve ancak $a$ hemen hemen her yerde gerçek değerliyse. @eq:tplz-adjoint gereğince $T(a)^* = T(\overline{a})$'dır ve @thm:tplz-brown-halmos gereğince operatör sembolünü belirler. Demek ki $T(a) = T(a)^*$, $a = \overline{a}$ demektir.
2. $f \in H^2$ için $\langle f, T(a) f \rangle = \langle f, af \rangle = \int a |f|^2 \, dm$'dir. Demek ki $a \ge 0$ ise koşul sağlanır. Tersine, bütün $f$'ler için $\langle f, T(a) f \rangle \ge 0$ olsun. O zaman bu sayı, karmaşık bir Hilbert uzayındaki bütün $f$'ler için gerçektir, dolayısıyla $T(a)$ öz-eşleniktir ve spektrumu gerçektir. $\lambda < 0$ için $\langle f, (T(a) - \lambda) f \rangle \ge |\lambda| \, \lVert f \rVert^2$'dir, dolayısıyla öz-eşlenik $T(a) - \lambda$ operatörü tersinirdir. Buradan spektrum $[0, \infty)$'un içindedir. @thm:tplz-hartman-wintner gereğince $a$'nın esas görüntüsü spektrumun içindedir. Demek ki hemen hemen her yerde $a \ge 0$'dır.
:::

::: solution exr:tplz-hankel-polynomial
1. $H(a)$'nın matrisi yalnızca $a_1, a_2, \dots$ katsayılarını içerir. $z^{-1}$'in bir polinomu için bunların hepsi 0'dır.
2. Ancak ve ancak her $k \ge 1$ için $a_k = 0$ ise, yani $\overline{a} \in H^\infty$ ise.
3. Rank $d$'dir. $a_{j+k+1}$ elemanı $j + k \ge d$ için 0'dır, dolayısıyla yalnızca $d$ boyutlu köşe sıfırdan farklıdır. Bu köşede $j + k = d - 1$ olan elemanlar $a_d$, $j + k \ge d$ olanlar 0'dır. Satırlarını ters sırada alırsak köşegeninde $a_d \ne 0$ olan üçgensel bir matris elde ederiz. Demek ki köşe tersinirdir.
:::

::: solution exr:tplz-zero
1. $T(a)$'nın elemanları, $j, k \ge 0$ ile $a_{j-k}$ sayılarıdır. Her tam sayı bir $j - k$ farkıdır, dolayısıyla $a$'nın bütün katsayıları 0'dır. Parseval eşitliği gereğince $a = 0$'dır.
2. Burada $S = T(z)$ ve $z \in H^\infty$'dur. Demek ki @prop:tplz-product, $T(a) S = T(az)$ ve şunu verir:
$$ S \, T(a) = T(z) \, T(a) = T(za) - H(z) H(\tilde a) . $$
İkisi ancak ve ancak $H(z) H(\tilde a) = 0$ ise eşittir. $H(z)$'nin matrisinin 0 satırı ve 0 sütununda 1 vardır ve öteki bütün elemanlar 0'dır. Demek ki çarpımın 0 satırında $H(\tilde a)$'nın birinci satırı, öteki bütün satırlarında 0 vardır. Bu satır $a_{-1}, a_{-2}, a_{-3}, \dots$'dir. Ancak ve ancak $a \in H^\infty$ ise sıfırdır.
:::

::: solution exr:tplz-geometric
1. Çember üzerinde $\overline{z} = z^{-1}$'dir, dolayısıyla
$$ a = \frac{1}{(1 - cz)(1 - \overline{c} z^{-1})} = \sum_{i, l \ge 0} c^i \, \overline{c}^{\,l} z^{i - l} , \qquad a_k = \sum_{l \ge 0} c^{k + l} \, \overline{c}^{\,l} = \frac{c^k}{1 - |c|^2} \quad (k \ge 0) , $$
ve $a_{-k} = \overline{a_k}$'dir.
2. Satırları sonuncudan 1 satırına doğru değiştiririz. $j \ge 1$ için yeni eleman $a_{j-k} - c \, a_{j-1-k}$'dir. $k \le j - 1$ için bu 0'dır. $k \ge j$ için şudur:
$$ \frac{\overline{c}^{\,k-j} - c \, \overline{c}^{\,k-j+1}}{1 - |c|^2} = \overline{c}^{\,k-j} . $$
Demek ki yeni matris, köşegeni $\frac{1}{1 - |c|^2}, 1, \dots, 1$ olan bir üst üçgensel matristir ve her $n \ge 1$ için $D_n(a) = \frac{1}{1 - |c|^2}$'dir.
3. *Birinci teorem.* $\log a = - 2 \log |1 - cz|$'nin ortalaması 0'dır, dolayısıyla $G(a) = 1$'dir ve $\frac{D_{n+1}}{D_n}$ oranları azalarak 1'e yakınsar. $n \ge 1$ için @lem:tplz-least içinde $q = 1 - cz$ polinomu kullanılabilir ve $\int |q|^2 a \, dm = 1$'dir. Demek ki $n \ge 1$ olan her oran 1'dir ve $D_n = D_1 = a_0$'dır. *Güçlü teorem.* $b = - \log(1 - cz) - \log(1 - \overline{c} z^{-1})$'den $b_k = \frac{c^k}{k}$ ve $b_{-k} = \frac{\overline{c}^{\,k}}{k}$ elde ederiz. Limit $\exp \sum_{k \ge 1} \frac{|c|^{2k}}{k} = e^{- \log(1 - |c|^2)} = \frac{1}{1 - |c|^2}$'dir.
:::

::: solution exr:tplz-mean-polynomial
1. $w \ne 0$ için $|z - w| = |w| \, |1 - \frac zw|$'dir ve @ex:tplz-one-minus-z şunu verir:
$$ \int \log |z - w| \, dm = \log |w| + \log \max \Big( 1, \frac{1}{|w|} \Big) = \log \max(1, |w|) . $$
$w = 0$ için iki taraf da 0'dır. Bu sayıları $p$'nin bütün çarpanları için toplar ve $2 \int \log |p| \, dm$'nin üstelini alırız.
2. $2z^2 - 5z + 2 = 2(z - 2)(z - \frac12)$'dir. Demek ki limit $G(a) = 4 \cdot 2^2 \cdot 1 = 16$'dır.
3. Ancak ve ancak $p$'nin açık diskte sıfırı yoksa. 0'daki bir sıfır dışarıda kalır, çünkü bir dış fonksiyon için $p(0) \ne 0$'dır. $p(0) \ne 0$ ise $\log |p(0)| = \log |c_d| + \sum_j \log |w_j|$'dir ve $\log |p|$'nin ortalaması $\log |c_d| + \sum_j \log \max(1, |w_j|)$'dir. İkisi ancak ve ancak bütün $j$'ler için $|w_j| \ge 1$ ise eşittir. Çember üzerinde bir sıfıra izin vardır.
4. $|c_d|$ sayısı pozitif bir tam sayıdır, dolayısıyla $|c_d| \ge 1$'dir ve madde 1'deki öteki çarpanlar en az 1'dir.
:::

::: solution exr:tplz-weight-one
1. $p = z^n + \sum_{k < n} c_k z^k$ için $\int |p|^2 \, dm = 1 + \sum_{k < n} |c_k|^2$'dir. En küçük değer 1'dir ve bu değere yalnızca $p = z^n$ ulaşır. Bu, $D_{n+1} = D_n = 1$ ile uyuşur.
2. $q = \sum_{k=0}^{n} q_k z^k$ olsun ve, $|w|^0 = 1$ olmak üzere, $N_n = \sum_{k=0}^{n} |w|^{2k}$ olsun. Cauchy-Schwarz eşitsizliği gereğince
$$ 1 = \Big| \sum_{k=0}^{n} q_k w^k \Big|^2 \le \int |q|^2 \, dm \cdot N_n . $$
Eşitlik $q_k = \frac{\overline{w}^{\,k}}{N_n}$ için geçerlidir. Demek ki en küçük değer $\frac{1}{N_n}$'dir. $|w| < 1$ için $1 - |w|^2$'ye, $|w| \ge 1$ için 0'a yakınsar.
:::

::: solution exr:tplz-shifted-norm
$g = af$ fonksiyonu $L^2(\mathbb{T})$'dedir. $z^n g$ fonksiyonunun $k$'deki katsayısı $g_{k-n}$'dir ve $P$, $k \ge 0$ olan katsayıları tutar. Demek ki
$$ \lVert T(a) z^n f \rVert_2^2 = \sum_{k \ge 0} |g_{k-n}|^2 = \sum_{l \ge -n} |g_l|^2 \longrightarrow \sum_{l \in \mathbb{Z}} |g_l|^2 = \lVert af \rVert_2^2 . $$
$f = 1$ için limit $\lVert a \rVert_2$'dir. $\lVert T(a) z^n \rVert_2$ sayısı, matrisin $n$ sütununun normudur. Büyük $n$ için bu sütun $a$'nın katsayılarının neredeyse hepsini içerir.
:::

::: solution exr:tplz-two-factors
1. Katsayılar $a_0 = 1 + \frac16 = \frac76$, $a_1 = - \frac12$ ve $a_{-1} = - \frac13$'tür. Birinci satıra göre açılım şunu verir:
$$ D_n = \tfrac76 D_{n-1} - \tfrac16 D_{n-2} , \qquad D_0 = 1 , \quad D_1 = \tfrac76 . $$
$x^2 - \frac76 x + \frac16 = 0$ denkleminin çözümleri 1 ve $\frac16$'dır. Demek ki $D_n = \frac{6 - 6^{-n}}{5}$'tir ve limit $\frac65$'tir. İlk değerler $\frac76$, $\frac{43}{36}$ ve $\frac{259}{216}$, yani 1.16667, 1.19444 ve 1.19907'dir.
2. $b = \log(1 - \frac z2) + \log(1 - \frac{1}{3z})$ logaritması için $b_0 = 0$ ve $k \ge 1$ için $b_k = - \frac{2^{-k}}{k}$ ve $b_{-k} = - \frac{3^{-k}}{k}$'dir. Demek ki limit $\exp \sum_{k \ge 1} \frac{6^{-k}}{k} = e^{- \log(1 - 1/6)} = \frac65$'tir.
3. Şimdi $a_0 = 1 + cd$, $a_1 = -c$ ve $a_{-1} = -d$'dir. Demek ki $D_0 = 1$ ve $D_1 = 1 + cd$ ile $D_n = (1 + cd) D_{n-1} - cd \, D_{n-2}$'dir. $\frac{1 - (cd)^{n+1}}{1 - cd}$ dizisinin ilk iki değeri aynıdır. İndirgeme bağıntısını sağlar, çünkü 1 ve $cd$, $x^2 - (1 + cd)x + cd = 0$'ın çözümleridir. $c = 2$ ve $d = \frac13$ için determinantlar $n = 1, 2, 3, 4$'te 1.6667, 2.1111, 2.4074 ve 2.6049'dur ve limit 3'tür. Burada $1 - 2z = - 2z(1 - \frac{1}{2z})$, 0'ı bir kez dolanır, dolayısıyla $a$'nın sürekli bir logaritması yoktur ve teoremin varsayımı sağlanmaz. $\exp \int \log |a| \, dm = 2$ sayısı $D_n$'nin büyümesini betimlemez.
:::

::: solution exr:tplz-second-difference
1. $T_n(a - \lambda)$ matrisinin köşegeninde $2\cos\varphi$, komşu iki köşegeninde $-1$ vardır. Demek ki $D_0 = 1$ ve $D_1 = 2\cos\varphi = \frac{\sin 2\varphi}{\sin\varphi}$ ile $D_n = 2\cos\varphi \, D_{n-1} - D_{n-2}$'dir. Formülün ilk değerleri bunlardır. İndirgeme bağıntısını sağlar, çünkü $\sin(n+1)\varphi + \sin(n-1)\varphi = 2 \cos\varphi \sin n\varphi$'dir. Determinant ancak ve ancak $j = 1, \dots, n$ ile $\varphi = \frac{j\pi}{n+1}$ için 0'dır. Bu, 0 ile 4 arasında $n$ farklı $\lambda$ sayısı verir. $n$ boyutlu bir matrisin en çok $n$ özdeğeri vardır, dolayısıyla @eq:tplz-second-difference ile uyumlu olarak bunlar özdeğerlerin hepsidir.
2. @prop:tplz-singular-example gereğince $4 \sin^2 \frac{j\pi}{2(n+1)}$ özdeğerlerinin çarpımı $D_n(a) = n + 1$'dir.
3. $c$'nin katsayıları $c_l = 4^l a_l$'dir. $R$, elemanları $1, 4, \dots, 4^{n-1}$ olan köşegen matris olsun. $R \, T_n(a) R^{-1}$'in elemanı $4^{j-k} a_{j-k} = c_{j-k}$'dir. Demek ki $T_n(c) = R \, T_n(a) R^{-1}$'in özdeğerleri $T_n(a)$'nınkilerle aynıdır. $n = 5$ için bunlar 0.26795, 1, 2, 3 ve 3.73205'tir. Şu eğriye yakın değillerdir:
$$ c(e^{i\theta}) = 2 - \tfrac{17}{4} \cos\theta - \tfrac{15}{4} \, i \sin\theta . $$
Bu, merkezi 2, yarı eksenleri $\frac{17}{4}$ ve $\frac{15}{4}$, odakları 0 ve 4 olan bir elipstir, çünkü $\big( \frac{17}{4} \big)^2 - \big( \frac{15}{4} \big)^2 = 4$'tür. Eğrinin bir $w$ noktasının iki odağa uzaklıklarının toplamı $\frac{17}{2}$'dir. Bir $\lambda$ özdeğeri odakların arasındadır. İki odak için üçgen eşitsizliği $2|w - \lambda| \ge \frac{17}{2} - 4$ verir. Demek ki her özdeğerin eğriye uzaklığı en az $\frac94$'tür.
:::

::: solution exr:tplz-no-compact
Madde 2'yi ispatlıyoruz. Madde 1, $K = -T(a)$ ile çıkar, çünkü o zaman $\lVert a \rVert_\infty \le 0$'dır.

$q$ bir trigonometrik polinom olsun ve $m$, $f = z^m q \in H^2$ olacak kadar büyük olsun. $g \in H^2$ için $\langle g, z^n f \rangle$ sayıları 0'a yakınsar. Bir $g$ polinomu için bu doğrudur, çünkü büyük $n$ için iç çarpım 0'dır. Polinomlar yoğun ve $\lVert z^n f \rVert_2 = \lVert f \rVert_2$ olduğundan her $g$ için de çıkar. Demek ki $z^n f$ zayıf olarak 0'a yakınsar ve @prop:fred-weak-to-norm gereğince $\lVert K z^n f \rVert_2 \to 0$'dır. @exr:tplz-shifted-norm ile
$$ \lVert af \rVert_2 = \lim_{n \to \infty} \lVert (T(a) + K) z^n f \rVert_2 \le \lVert T(a) + K \rVert \, \lVert f \rVert_2 . $$
$|z^m| = 1$ olduğundan bu, bütün $q$'lar için $\lVert aq \rVert_2 \le \lVert T(a) + K \rVert \, \lVert q \rVert_2$ olduğunu söyler. @lem:tplz-multiplication gereğince hemen hemen her yerde $|a| \le \lVert T(a) + K \rVert$'dir.
:::

::: solution exr:tplz-analytic-inverse
1. $\frac1a \in H^\infty$ olsun. O zaman @prop:tplz-product, $T(a) T(\frac1a) = T(1) = I$ ve $T(\frac1a) T(a) = I$ verir. Tersine, $T(a)$ tersinir olsun. O zaman 0 spektrumda değildir ve @thm:tplz-hartman-wintner gereğince esas görüntüde de değildir. Demek ki $\frac1a$ sınırlıdır. $f \in H^2$, $T(a) f = 1$'in çözümü olsun. $a \in H^\infty$ olduğundan bu, $af = 1$ demektir. Demek ki $\frac1a = f \in H^2 \cap L^\infty(\mathbb{T}) = H^\infty$'dur.

2. $\lambda$, $a(\mathbb{D})$'nin kapanışının dışında olsun. O zaman bir $\delta > 0$ ile her $w \in \mathbb{D}$ için $|a(w) - \lambda| \ge \delta$'dır. $\frac{1}{a - \lambda}$ fonksiyonu $\mathbb{D}$'de holomorftur ve sınırı $\frac1\delta$'dır. @prop:tplz-boundary gereğince bir $g \in H^2$ fonksiyonuna aittir. $g_r$ fonksiyonları $L^2(\mathbb{T})$'de $g$'ye yakınsar ve bunların bir dizisi hemen hemen her yerde yakınsar. Demek ki $|g| \le \frac1\delta$ ve $g \in H^\infty$'dur. $g(a - \lambda)$ çarpımı $H^2$'dedir ve diskteki fonksiyonu 1'dir. Demek ki çember üzerinde $g(a - \lambda) = 1$ ve $\frac{1}{a - \lambda} \in H^\infty$'dur. Madde 1 gereğince $T(a) - \lambda = T(a - \lambda)$ tersinirdir.

Şimdi $w \in \mathbb{D}$ ile $\lambda = a(w)$ olsun ve $T(a - \lambda)$'nın tersinir olduğunu varsayın. Madde 1 gereğince $g(a - \lambda) = 1$ olan bir $g \in H^\infty$ vardır. Aynı denklem diskte de geçerlidir, ama $w$'de sol taraf 0'dır. Demek ki $a(\mathbb{D})$ spektrumun içindedir. Spektrum kapalıdır, dolayısıyla kapanışı da içerir.

3. Bir polinom için $a(\mathbb{D})$'nin kapanışı $a(\overline{\mathbb{D}})$'dir. $|z| \le 1$ ile $z + \frac14 z^4 = -1$ olduğunu varsayın. O zaman $|z + 1| = \frac14 |z|^4 \le \frac14$'tür. $|h| \le \frac14$ ile $z = -1 + h$ koyun. $z^4 + 4z + 4 = 0$ denklemi şu olur:
$$ 1 + 6h^2 - 4h^3 + h^4 = 0 . $$
Ama $|6h^2 - 4h^3 + h^4| \le \frac{6}{16} + \frac{4}{64} + \frac{1}{256} < 0.45$'tir. Bu bir çelişkidir, dolayısıyla $-1$ spektrumda değildir.

Öte yandan $a(-1) = - \frac34$'tür. $z = e^{4\pi i/5}$ olsun. O zaman $z^4 = e^{6\pi i/5}$'tir ve ikisinin de gerçek kısmı $\cos \frac{4\pi}{5} = -0.80902$'dir. Demek ki $\operatorname{Re} a(z) = \frac54 \cos \frac{4\pi}{5} = -1.01127$'dir. Bu, $a(z)$ ile $a(\overline{z})$'nin orta noktasıdır, dolayısıyla dışbükey örtüdedir. $-1$ sayısı $-1.01127$ ile $- \frac34$ arasındadır, dolayısıyla o da dışbükey örtüdedir.
:::

::: solution exr:tplz-hilbert-norm
1. $\frac{1}{\sqrt x (j + x)}$ fonksiyonu $x > 0$ için azalır, dolayısıyla toplam en az, onun 1'den $n + 1$'e integralidir. $x = jt^2$ ile integral şudur:
$$ \int_1^{n+1} \frac{dx}{\sqrt x \, (j + x)} = \frac{2}{\sqrt j} \Big( \arctan \sqrt{\tfrac{n+1}{j}} - \arctan \sqrt{\tfrac1j} \, \Big) = \frac{2}{\sqrt j} \Big( \frac\pi2 - \arctan \sqrt{\tfrac{j}{n+1}} - \arctan \sqrt{\tfrac1j} \, \Big) . $$
$t \ge 0$ için $\arctan t \le t$ olduğundan bu, en az iddianın sağ tarafıdır.

2. Satırları ve sütunları 1'den başlayarak sayarız. O zaman $H$'nin elemanları $\frac{1}{j + k - 1} \ge \frac{1}{j + k}$'dir. Madde 1 gereğince
$$ \langle f_n, H f_n \rangle \ge \sum_{j=1}^{n} \frac{1}{\sqrt j} \sum_{k=1}^{n} \frac{1}{\sqrt k \, (j + k)} \ge \pi h_n - \frac{2}{\sqrt{n+1}} \sum_{j=1}^{n} \frac{1}{\sqrt j} - 2 \sum_{j=1}^{n} \frac{1}{j^{3/2}} . $$
İntegrallerle karşılaştırma $\sum_{j \le n} j^{-1/2} \le 2\sqrt n$ ve $\sum_{j \le n} j^{-3/2} \le 3$ verir. Demek ki sağ taraf en az $\pi h_n - 4 - 6$'dır. $\lVert f_n \rVert_2^2 = h_n$ olduğundan her $n$ için $\lVert H \rVert \ge \pi - \frac{10}{h_n}$ elde ederiz ve $h_n \to \infty$'dur. Öteki sınır, $\lVert H \rVert \le \pi$, @ex:tplz-hilbert içindedir. Yakınsama yavaştır. $\frac{\langle f_n, H f_n \rangle}{h_n}$ oranları $n = 10$, $100$ ve $1000$ için 1.7038, 2.1292 ve 2.3897'dir.

3. $H(b)$ operatörü yalnızca $k \ge 1$ olan $b_k$ katsayılarını içerir. Demek ki $H(b) = H$ ve $\pi = \lVert H(b) \rVert \le \lVert b \rVert_\infty$'dur.
:::

::: solution exr:tplz-winding-one
1. Katsayılar $a_k = c_{k-1}$'dir. Demek ki $T_n(a)$'nın $j$ satırı ve $k$ sütunundaki elemanı $c_{j - (k+1)}$'dir. Bu, $T_{n+1}(c)$'nin $j$ satırı ve $k + 1$ sütunundaki elemanıdır ve burada $0 \le j \le n - 1$ ve $1 \le k + 1 \le n$'dir. Demek ki $T_{n+1}(c)$'nin 0 sütunu ile $n$ satırı eksiktir. Kofaktörlerle ters matris formülü gereğince $T_{n+1}(c)^{-1}$'in 0 satırı ve $n$ sütunundaki elemanı, $n$ satırı ile 0 sütunu silinmiş determinantın $(-1)^n$ katının $D_{n+1}(c)$'ye bölümüdür. Demek ki bu eleman $\frac{(-1)^n D_n(a)}{D_{n+1}(c)}$'dir.

2. $c = \frac52 - z - \frac1z$ için $T_n(a)$'nın elemanları $c_{j-k-1}$'dir. Köşegende $c_{-1} = -1$, onun üstünde $c_{-2} = c_{-3} = \dots = 0$ vardır. Matris alt üçgenseldir ve $D_n(a) = (-1)^n$'dir.

3. $N = n + 1$ olsun. $T_N(c)^{-1}$'in elemanını, yakınsayan bir vektör ile zayıf olarak 0'a yakınsayan $z^n$ vektörünün iç çarpımı olarak yazarız.

$a$'nın yerinde $c$ olmak üzere, @thm:tplz-strong-szego teoreminin ispatındaki gibi $L = T(c_+^{-1})$ ve $U = T(c_-^{-1})$ olsun. $L_N$, $U_N$ ve $A_N$, $L$, $U$ ve $A$'nın $N$ boyutlu köşeleri olsun. O ispatın 2. adımı $A_N = \frac1G L_N T_N(c) U_N$ olduğunu söyler. $A - I$ operatörü iki Hilbert-Schmidt operatörünün $VW$ çarpımıdır. $B_N = I + \Pi_N V W \Pi_N$ olsun. Bu operatör, derecesi $N$'den küçük polinomlar üzerinde $A_N$, ortogonal tümleyen üzerinde $I$'dır. Hilbert-Schmidt normunda $\Pi_N V \to V$ ve $W \Pi_N \to W$ olduğundan operatör normunda $B_N \to A$'dır. $A$ operatörü üstellerin bir çarpımıdır, dolayısıyla tersinirdir. Buradan büyük $N$ için $B_N$ tersinirdir ve normda $B_N^{-1} \to A^{-1}$'dir. Bu $N$'ler için
$$ T_N(c)^{-1} = \frac1G \, U_N A_N^{-1} L_N . $$
$L_N$ matrisi, köşegeninde 1 olan bir alt üçgensel matristir, dolayısıyla, $n = N - 1$ son indis olmak üzere, $L_N z^n = z^n$'dir. $u = U^* 1$ olsun. O zaman
$$ \big( T_N(c)^{-1} \big)_{0, n} = \frac1G \langle 1, U_N A_N^{-1} z^n \rangle = \frac1G \langle \Pi_N u, B_N^{-1} z^n \rangle = \frac1G \langle v_N, z^n \rangle , \qquad v_N = (B_N^{-1})^* \, \Pi_N u . $$
$v_N$ vektörleri $H^2$'de $v = (A^{-1})^* u$'ya yakınsar. Demek ki $|\langle v_N, z^n \rangle| \le \lVert v_N - v \rVert_2 + |\langle v, z^n \rangle| \to 0$'dır. Madde 1 şunu verir:
$$ \frac{D_n(a)}{G^n} = (-1)^n \, \frac{D_{n+1}(c)}{G^{n+1}} \, \langle v_N, z^n \rangle . $$
Sağdaki oran @thm:tplz-strong-szego gereğince yakınsar, dolayısıyla çarpım 0'a yakınsar.

Bir örnek, $G = 1$ ile $c = e^{z + 1/z}$'dir. Program, $a = zc$'nin determinantlarını $n = 1, \dots, 7$ için 1.59064, 0.95961, 0.35051, 0.09241, 0.01914, 0.00327 ve 0.000476 olarak verir.
:::

::: solution exr:tplz-arc
1. @prop:fejr-fejer-formula önermesinin 2. maddesi gereğince $F_N = 1 + 2 \sum_{k=1}^{N} \big( 1 - \frac{k}{N+1} \big) \cos k\theta = 1 + \operatorname{Re} h$'dir. Aynı önermenin 3. maddesi gereğince $\delta \le |\theta| \le \pi$ için $F_N(\theta) \le \frac{1}{(N+1) \sin^2(\delta/2)}$'dir. Büyük $N$ için bu en çok $\frac12$'dir ve o zaman yayın dışında $\operatorname{Re} h \le - \frac12$'dir.

2. $e^h$ fonksiyonu $\mathbb{C}$'de holomorftur ve 0'daki değeri $e^{h(0)} = 1$'dir. Yayın dışında $|e^h| = e^{\operatorname{Re} h} \le e^{-1/2}$'dir. $\rho$, $e^{-1/2} < \rho < 1$ olan bir sayı olsun. $e^h$'nin kuvvet serisinin kısmi toplamları çember üzerinde düzgün yakınsar ve her birinin 0'daki değeri 1'dir. Demek ki derecesi yeterince büyük bir $d \ge 1$ olan bir $q$ kısmi toplamını alabiliriz.

3. $m$, $md \le n$ olan en büyük tam sayı olsun. O zaman $q^m$, derecesi en çok $n$ olan ve $q^m(0) = 1$'i sağlayan bir polinomdur; yay üzerinde ise $a = 0$'dır. @lem:tplz-least gereğince
$$ \frac{D_{n+1}(a)}{D_n(a)} \le \int |q|^{2m} a \, dm \le \rho^{2m} a_0 . $$
$m \ge \frac nd - 1$ olduğundan bu, $\kappa = \rho^{2/d}$ ve $C = \rho^{-2} a_0$ ile en çok $C \kappa^n$'dir. İlk $n$ oranın çarpımı $D_n(a) \le C^n \kappa^{n(n-1)/2}$'dir. $\kappa < 1$ olduğundan $D_n$, $r > 0$ olan her $r^n$'den daha hızlı 0'a yakınsar. $\delta = \frac\pi2$ ve yayın dışında $a = 1$ için program, $n = 0, \dots, 6$'da 0.5, 0.2974, 0.1593, 0.0822, 0.0418, 0.0211 ve 0.0106 oranlarını verir. Her biri bir öncekinin yaklaşık yarısıdır.
:::

::: solution exr:tplz-largest-eigenvalue
$g = M - a \ge 0$ ve $\mu_n = M - \lambda_n$ olsun. Bu, $T_n(g) = M I - T_n(a)$'nın en küçük özdeğeridir. $\theta_0 = 0$ alabiliriz. Gerçekten, $a(\theta + \theta_0)$ fonksiyonunun katsayıları $a_k e^{ik\theta_0}$'dır ve matrisi, elemanları $e^{-ik\theta_0}$ olan üniter $R$ köşegen matrisiyle $R^{-1} T_n(a) R$'dir. Demek ki özdeğerler aynıdır. $\kappa = \frac12 |a''(0)|$ olsun.

1. $r = \frac gs$ oranı $\theta \ne 0$ için sürekli ve pozitiftir. Taylor formülü gereğince $g(\theta) = \kappa \theta^2 + o(\theta^2)$ ve $s(\theta) = \theta^2 + o(\theta^2)$'dir. Demek ki $r$, $r(0) = \kappa > 0$ ile bütün çember üzerinde sürekli olur. En küçük ve en büyük değeri $c_1$ ve $c_2$ sabitleridir.

2. Bir $x \in \mathbb{C}^n$ birim vektörü ve $p = \sum_k x_k z^k$ için, @eq:tplz-quadratic-form gereğince $\int g |p|^2 \, dm$ sayısı $\langle x, T_n(g) x \rangle$'tir. Demek ki madde 1 şunu verir:
$$ c_1 \langle x, T_n(s) x \rangle \le \langle x, T_n(g) x \rangle \le c_2 \langle x, T_n(s) x \rangle . $$
Bütün birim vektörler üzerinden minimum, en küçük özdeğerdir. $T_n(s)$ için bu, @eq:tplz-second-difference gereğince $4 \sin^2 \frac{\pi}{2(n+1)}$'dir.

3. $\varepsilon > 0$ olsun. 0'ın yakınında $r \le \kappa + \varepsilon$'dur. Çemberin geri kalanında $s$'nin pozitif bir alt sınırı vardır. Demek ki her yerde $r \le \kappa + \varepsilon + C_\varepsilon s$, yani $g \le (\kappa + \varepsilon) s + C_\varepsilon s^2$ olan bir $C_\varepsilon$ sabiti vardır. $0 \le k \le n + 1$ için $x_k = \sqrt{\frac{2}{n+1}} \sin \frac{k\pi}{n+1}$ olsun. $(x_1, \dots, x_n)$ vektörü, $T_n(s)$'nin en küçük $\nu = 4 \sin^2 \frac{\pi}{2(n+1)}$ özdeğeri için birim özvektörüdür. $p$ onun polinomu olsun. O zaman $\int s |p|^2 \, dm = \nu$'dür. $sp$ fonksiyonunun katsayıları $1 \le k \le n$ için $\nu x_k$'dir ve uçlarda iki tane daha vardır; bunlar $-x_1$ ve $-x_n$'dir. $x_n = x_1 \le \sqrt{\frac{2}{n+1}} \cdot \frac{\pi}{n+1}$ olduğundan
$$ \int s^2 |p|^2 \, dm = \nu^2 + 2x_1^2 \le \nu^2 + \frac{4\pi^2}{(n+1)^3} . $$
Demek ki $n^2 \mu_n \le n^2 \int g |p|^2 \, dm \le (\kappa + \varepsilon) n^2 \nu + C_\varepsilon n^2 \big( \nu^2 + \frac{4\pi^2}{(n+1)^3} \big)$'tür. Sağ taraf $(\kappa + \varepsilon) \pi^2$'ye yakınsar. Bu, her $\varepsilon > 0$ için geçerlidir.

4. $\liminf_n n^2 \mu_n \ge \kappa \pi^2$ olduğunu gösteriyoruz. Fikir, birim özvektörlere $\frac1n$ ölçeğinde bakmaktır. Bir alt dizi $[0, 1]$ üzerinde bir fonksiyona yakınsar ve problem bu fonksiyon için bir eşitsizliğe dönüşür.

*Bir limit fonksiyonu.* $y_0, \dots, y_{n-1}$, $T_n(g)$'nin $\mu_n$ için bir birim özvektörünün elemanları olsun, öteki bütün $k \in \mathbb{Z}$ için $y_k = 0$ olsun ve $p = \sum_k y_k z^k$ olsun. Madde 1 ve 2 gereğince, bir $C$ sabitiyle,
$$ \sum_{k \in \mathbb{Z}} |y_{k+1} - y_k|^2 = \int s |p|^2 \, dm \le \frac{\mu_n}{c_1} \le \frac{C}{n^2} $$
olur. $v_n$, $\mathbb{R}$ üzerinde $v_n(\frac kn) = \sqrt n \, y_k$ olan ve bu noktaların arasında doğrusal olan sürekli fonksiyon olsun. Böyle bir aralıkta türevi $n^{3/2} (y_{k+1} - y_k)$'dir, dolayısıyla $\int |v_n'|^2 \, dx \le C$'dir. Cauchy-Schwarz eşitsizliği gereğince $|v_n(x) - v_n(x')| \le \sqrt{C |x - x'|}$'dir. Ayrıca $[-\frac1n, 1]$'in dışında $v_n = 0$'dır. @thm:asc-arzela-ascoli gereğince bir alt dizi, $[0, 1]$'in dışında 0 olan sürekli bir $u$ fonksiyonuna düzgün yakınsar. Onu, $n^2 \mu_n$ de alt limitine yakınsayacak biçimde seçeriz. $\frac kn \le x < \frac{k+1}{n}$ için $u_n(x) = \sqrt n \, y_k$ basamak fonksiyonunun $v_n$'den farkı en çok $\sqrt{C/n}$'dir. Demek ki $u_n \to u$ da düzgündür ve $\int |u|^2 \, dx = \lim \int |u_n|^2 \, dx = 1$'dir.

*Fourier dönüşümü.* $\hat u_n(\xi) = \int u_n(x) e^{-2\pi i x\xi} \, dx$ için integralleri basamaklar üzerinden toplarız:
$$ \hat u_n(\xi) = \frac{1}{\sqrt n} \, p \big( e^{-2\pi i \xi/n} \big) \int_0^1 e^{-2\pi i t\xi/n} \, dt , \qquad |\hat u_n(\xi)|^2 \le \frac1n \big| p \big( e^{-2\pi i\xi/n} \big) \big|^2 . $$
$\mu_n$'nin integralinde $\theta = - \frac{2\pi\xi}{n}$ koyar ve şunu elde ederiz:
$$ n^2 \mu_n = n^2 \int g |p|^2 \, dm \ge \int_{-n/2}^{n/2} n^2 g \Big( - \frac{2\pi\xi}{n} \Big) \, |\hat u_n(\xi)|^2 \, d\xi . $$
Her sabit $\xi$ için alt dizi boyunca $n^2 g(- \frac{2\pi\xi}{n}) \to 4\pi^2 \kappa \, \xi^2$ ve $\hat u_n(\xi) \to \hat u(\xi)$'dir. Fatou lemması (@thm:mct-fatou) gereğince
$$ \liminf_{n \to \infty} n^2 \mu_n \ge \kappa \int_{-\infty}^{\infty} 4\pi^2 \xi^2 \, |\hat u(\xi)|^2 \, d\xi . $$

*$u$ için eşitsizlik.* Geriye sağdaki integralin en az $\pi^2$ olduğunu göstermek kalır. $N \ge 1$ ve $h = \frac1N$ olsun. $|2\pi\xi| \ge \frac1h |e^{2\pi i h\xi} - 1|$ olduğundan ve $u(x + h) - u(x)$'in Fourier dönüşümü $(e^{2\pi i h\xi} - 1) \hat u(\xi)$ olduğundan Plancherel teoremi (@thm:plch-plancherel) şunu verir:
$$ \int_{-\infty}^{\infty} 4\pi^2 \xi^2 \, |\hat u|^2 \, d\xi \ge \frac{1}{h^2} \int_{-\infty}^{\infty} |u(x + h) - u(x)|^2 \, dx = \frac{1}{h^2} \int_0^h \sum_{k \in \mathbb{Z}} \big| u(t + kh + h) - u(t + kh) \big|^2 \, dt . $$
Sabit bir $t \in (0, h)$ için yalnızca $0 \le k < N$ olan $N$ tane $u(t + kh)$ sayısı 0'dan farklı olabilir. $T_N(s)$'nin en küçük özdeğeri gereğince toplam en az $4 \sin^2 \frac{\pi}{2(N+1)} \sum_k |u(t + kh)|^2$'dir. $t$ üzerinden integral alırız. Son toplamın integrali $\int |u|^2 \, dx = 1$'dir, dolayısıyla sol taraf her $N$ için en az $4N^2 \sin^2 \frac{\pi}{2(N+1)}$'dir. $N \to \infty$ için bu $\pi^2$'ye yakınsar.

Madde 3 ile birlikte limit vardır ve $\kappa \pi^2 = \frac{\pi^2}{2} |a''(\theta_0)|$'dır. $a = 2\cos\theta$ için limit $\pi^2 = 9.8696$'dır ve program $n = 60$, $200$ ve $800$ için $n^2 \mu_n = 9.5466$, $9.7714$ ve $9.8450$ verir. $a = 2\cos\theta + \cos 2\theta$ için $a''(0) = -6$'dır. Limit $3\pi^2 = 29.609$'dur ve sayılar 28.234, 29.190 ve 29.504'tür.
:::

::: solution exr:tplz-jump-power
1. Her $k$ tam sayısı için $\beta - k \ne 0$'dır ve
$$ a_k = \frac{e^{-i\pi\beta}}{2\pi} \int_0^{2\pi} e^{i(\beta - k)\theta} \, d\theta = \frac{e^{-i\pi\beta} \, (e^{2\pi i\beta} - 1)}{2\pi i (\beta - k)} = \frac{\sin \pi\beta}{\pi(\beta - k)} . $$

2. $n + 1$ boyutlu matriste, her $j < n$ için $j$ satırından son satırın $\frac{x_n + y_n}{x_j + y_n}$ katını çıkarırız. $k$ sütunundaki yeni eleman şudur:
$$ \frac{1}{x_j + y_k} - \frac{x_n + y_n}{(x_j + y_n)(x_n + y_k)} = \frac{(x_n - x_j)(y_n - y_k)}{(x_j + y_k)(x_j + y_n)(x_n + y_k)} . $$
$k = n$ için bu 0'dır. Demek ki determinant, ilk $n$ satır ve sütunun determinantının $\frac{1}{x_n + y_n}$ katıdır. Orada $j$ satırının $\frac{x_n - x_j}{x_j + y_n}$ ortak çarpanı, $k$ sütununun $\frac{y_n - y_k}{x_n + y_k}$ ortak çarpanı vardır. Geriye $n$ boyutlu $\big( \frac{1}{x_j + y_k} \big)$ matrisi kalır.

3. Madde 1 gereğince $a_{j-k} = \frac{\sin \pi\beta}{\pi} \cdot \frac{1}{(\beta - j) + k}$'dir. Madde 2'yi $x_j = \beta - j$ ve $y_k = k$ ile kullanır ve $m = n - j$ koyarız. O zaman $x_n - x_j = -m$, $y_n - y_j = m$, $x_n + y_j = \beta - m$, $x_j + y_n = \beta + m$ ve $x_n + y_n = \beta$'dır. Demek ki
$$ \frac{D_{n+1}(a)}{D_n(a)} = \frac{\sin \pi\beta}{\pi\beta} \prod_{m=1}^{n} \frac{-m^2}{\beta^2 - m^2} = \frac{\sin \pi\beta}{\pi\beta} \prod_{m=1}^{n} \Big( 1 - \frac{\beta^2}{m^2} \Big)^{-1} = \prod_{m=n+1}^{\infty} \Big( 1 - \frac{\beta^2}{m^2} \Big) . $$
Son adım, sinüs için çarpımdır (@thm:ent-sine-product). Hiçbir çarpan 0 değildir, çünkü $\beta$ bir tam sayı değildir. Büyük $n$ için oranın logaritması şudur:
$$ - \beta^2 \sum_{m > n} \frac{1}{m^2} + O \Big( \sum_{m > n} \frac{1}{m^4} \Big) = - \frac{\beta^2}{n} + O \Big( \frac{1}{n^2} \Big) . $$
Bu sayıları sabit bir indisten $n - 1$'e kadar toplarız. Birinci terimlerin toplamı, $- \beta^2 \log n$ artı yakınsayan bir dizidir ve hataların toplamı yakınsar. Demek ki $D_n(a) \, n^{\beta^2}$, bir $\ne 0$ sabiti çarpı yakınsayan bir dizinin üstelidir ve limiti 0 değildir.

4. Paketin `Jump` ve `Det` fonksiyonları her satırın ilk dört sayısını verir. Son sütun $n = 256$ için $n^{\beta^2} D_n$'dir.

| $\beta$ | $D_4$ | $D_{16}$ | $D_{64}$ | $D_{256}$ | $256^{\beta^2} D_{256}$ |
| --- | --- | --- | --- | --- | --- |
| $\frac14$ | 0.82865 | 0.76009 | 0.69702 | 0.63917 | 0.90392 |
| $\frac12$ | 0.45565 | 0.32248 | 0.22804 | 0.16125 | 0.64500 |
| $\frac34$ | 0.13990 | 0.064222 | 0.029448 | 0.013502 | 0.30552 |
| $\frac i2$ | 2.03294 | 2.87073 | 4.05944 | 5.74088 | 1.43522 |

$n = 64$ ile $n = 128$ arasındaki eğimler $-0.062499$, $-0.249996$, $-0.562495$ ve $0.249993$'tür. Beklenen $-\beta^2$ üsleri $-0.0625$, $-0.25$, $-0.5625$ ve $0.25$'tir. $\beta = \frac i2$ için fonksiyon $a = e^{-(\theta - \pi)/2}$'dir. Pozitiftir ve $\theta = 0$'da $e^{-\pi/2}$'den $e^{\pi/2}$'ye bir sıçraması vardır. Demek ki sıçraması olan pozitif bir sembol için, $G = 1$ iken, determinantlar büyür.
:::

::: solution exr:tplz-lean-tridiagonal
@prop:tplz-singular-example içindeki gibi, birinci satıra ve sonra birinci sütuna göre açılım $\det A_{n+2} = 2 \det A_{n+1} - \det A_n$ verir. Tümevarım aynı anda ardışık iki değer üzerinde yürür.

```lean
import Mathlib.LinearAlgebra.Matrix.Determinant.Basic
import Mathlib.Tactic.Ring

open Matrix

/-- The matrix with 2 on the diagonal and -1 on the two neighboring diagonals. -/
def tri (n : ℕ) : Matrix (Fin n) (Fin n) ℤ := fun j k =>
  if j.val = k.val then 2 else if j.val = k.val + 1 ∨ k.val = j.val + 1 then -1 else 0

theorem tri_rec (n : ℕ) :
    (tri (n + 2)).det = 2 * (tri (n + 1)).det - (tri n).det := by
  rw [det_succ_row_zero, Fin.sum_univ_succ, Fin.sum_univ_succ, Finset.sum_eq_zero]
  · have h0 : (tri (n + 2)).submatrix Fin.succ (Fin.succAbove 0) = tri (n + 1) := by
      ext j k; simp [tri]
    have h1 : ((tri (n + 2)).submatrix Fin.succ (Fin.succAbove (Fin.succ 0))).det
        = -(tri n).det := by
      rw [det_succ_column_zero, Fin.sum_univ_succ, Finset.sum_eq_zero]
      · have h2 : ((tri (n + 2)).submatrix Fin.succ (Fin.succAbove (Fin.succ 0))).submatrix
            (Fin.succAbove 0) Fin.succ = tri n := by
          ext j k; simp [tri, Fin.succAbove]
        rw [h2]; simp [tri]
      · intro j _
        simp [tri]
    rw [h0, h1]
    simp [tri]
    ring
  · intro k _
    simp [tri]

theorem tri_det (n : ℕ) : (tri n).det = n + 1 ∧ (tri (n + 1)).det = n + 2 := by
  induction n with
  | zero => simp [tri]
  | succ n ih =>
    refine ⟨by rw [ih.2]; push_cast; ring, ?_⟩
    rw [tri_rec, ih.1, ih.2]; push_cast; ring

theorem det_tri (n : ℕ) : (tri n).det = n + 1 := (tri_det n).1
```
:::
