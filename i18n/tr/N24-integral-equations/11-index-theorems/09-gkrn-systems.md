---
title: Sistemler ve sıçramalar
source: content/N24-integral-equations/11-index-theorems/09-gkrn-systems.md
source_hash: "d7734b54"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım indeks teoremini iki yönde genişletir. Sembolün değerleri matris olabilir ve sembolün sıçramaları olabilir. Matrisler için sembolün yerini determinant alır, ama Coburn lemması kaybolur. Sıçramalar için eğri doğru parçalarıyla kapatılmalıdır.

## Matris değerli semboller

::: definition def:gkrn-matrix-symbol (Matris değerli sembol) {lean="none: the library has no Hardy space of the circle"}
$H^2_N$, $f_j \in H^2$ ve $\lVert f \rVert^2 = \sum_j \lVert f_j \rVert_2^2$ ile $f = (f_1, \dots, f_N)$ sütunlarının uzayı olsun. $\mathbb{T}$ üzerinde, değerleri karmaşık $N \times N$ matrisler olan sürekli bir $a$ fonksiyonuna **matris değerli sembol** (matrix symbol) denir. Şu operatör
$$ T(a) : H^2_N \to H^2_N , \qquad T(a) f = P(af) , $$ {#eq:gkrn-matrix-toeplitz}
$P$'yi $af$ sütununun her elemanına uygular.
:::

Demek ki $T(a)$, elemanları $T(a_{ij})$ olan $N \times N$ bir operatör matrisidir. $T(a) f = g$ denklemi $N$ denklemli bir sistemdir. $\sup_z \lVert a(z) \rVert$ küçükse $\lVert T(a) \rVert$ da küçüktür, çünkü $\lVert T(a) f \rVert \le \lVert af \rVert \le \sup_z \lVert a(z) \rVert \, \lVert f \rVert$'dir. Sabit ve tersinir bir $c$ matrisi için $T(c)$ operatörü $c$ ile çarpar. Bu operatör tersinirdir ve her $b$ matris değerli sembolü için $T(cb) = T(c) T(b)$'dir.

::: theorem thm:gkrn-matrix (Matris değerli semboller için indeks) {lean="none: rests on thm:gkrn-gohberg-krein"}
$a$, boyutu $N$ olan matris değerli bir sembol olsun ve $K$, $H^2_N$ üzerinde kompakt bir operatör olsun. O zaman $T(a) + K$, ancak ve ancak her $z \in \mathbb{T}$ için $\det a(z) \ne 0$ ise bir Fredholm operatörüdür. Bu durumda
$$ \operatorname{ind}(T(a) + K) = -\operatorname{wind} \det a . $$ {#eq:gkrn-matrix-index}
:::

Birinci ifadenin ispatı, küçük değişikliklerle, $N = 1$ için olan ispattır. İndeks formülü yeni bir fikir gerektirir, çünkü bir matris, $z$'nin bir kuvveti ile bir üstelin çarpımı değildir. Planın dört satırı vardır.

- Tersinir matris değerli sembollerden oluşan bir yol ne indeksi ne de determinantın dolanım sayısını değiştirir.
- $a$'nın birinci sütunu, $\mathbb{C}^N$'de 0'dan geçmeyen kapalı bir eğridir. $N \ge 2$ için onu sabit bir yöne döndürecek kadar yer vardır (@fig:gkrn-column). Öteki sütunlar onunla birlikte döner.
- O zaman sembol, bir sayı ve boyutu $N - 1$ olan bir $a''$ bloğu ile blok biçimindedir ve birinci satırın geri kalanı bir yolla kaldırılır.
- $N$ üzerinde tümevarım, teoremin bilindiği 1 boyutunda biter.

::: figure fig:gkrn-column {fig=n24-gkrn-column width=0.62}
Boyutu 2 olan bir sembolün birinci sütununun yönleri. Sütunlar, $\varrho^2 + \varepsilon^2 = 1$ olan ve $\varepsilon$'u gerçek sayı olan $(\varrho z, \varepsilon)$'lardır. Demek ki yönler, $z = x + iy$ ile $(x, y, \varepsilon)$ uzayındaki bir küre üzerindedir. İlk eğri ekvatora yakındır. Eğriler küre üzerinde kutba doğru gider ve sonuncusu bir noktadır. Düzlemde $z$ eğrisi 0'dan geçmeden bir noktaya büzülemez.
:::

::: proof (@thm:gkrn-matrix teoreminin ispatı)
@thm:fred-index-stable gereğince $K = 0$ varsayabiliriz.

*Adım 1. Determinantın sıfırı yoksa Fredholm operatörü.* $c(z) = a(z)^{-1}$ olsun. Cramer kuralı gereğince süreklidir. $T(c) T(a) - I$ operatörünün elemanları
$$ \sum_{k=1}^N \big( T(c_{ik}) T(a_{kj}) - T(c_{ik} a_{kj}) \big) , $$
olur, çünkü $\sum_k c_{ik} a_{kj}$ 1 ya da 0 sabitidir. Her terim @prop:gkrn-semicommutator gereğince kompakttır. Kompakt operatörlerden oluşan bir matris kompakttır. Aynısı $T(a) T(c) - I$ için de geçerlidir. Demek ki @thm:gkrn-atkinson gereğince $T(a)$ bir Fredholm operatörüdür.

*Adım 2. Fredholm operatörüyse determinantın sıfırı yoktur.* Kompakt bir $L$ operatörüyle $B T(a) = I + L$ olsun. $v \in \mathbb{C}^N$ olsun ve $q$, değerleri $\mathbb{C}$'de olan trigonometrik bir polinom olsun. $q_n = z^n q \, v$, fonksiyonlardan oluşan bir sütun olsun. @lem:gkrn-translates lemmasındaki gibi $q_n$ 0'a zayıf yakınsar ve $\lVert T(a) q_n \rVert \to \lVert q \, av \rVert$'dir, çünkü ispat her elemana uygulanır. Demek ki $\lVert q \rVert_2 \, |v| \le \lVert B \rVert \, \lVert q \, av \rVert$'dir. $\lVert q \, av \rVert$ sayısı, sürekli $|a(z)v|$ çarpanıyla, $q \cdot |av|$ fonksiyonunun $L^2$ normudur. @lem:tplz-multiplication lemmasının 2. maddesi gereğince bütün $z$'ler ve bütün $v$'ler için $|a(z) v| \ge \lVert B \rVert^{-1} |v|$'dir. Demek ki $a(z)$ birebirdir ve $\det a(z) \ne 0$'dır.

*Adım 3. Yollar.* $a_s(z)$, $(s, z) \in [0, 1] \times \mathbb{T}$'nin, değerleri tersinir matrisler olan sürekli bir fonksiyonu olsun. O zaman $s \mapsto T(a_s)$ norma göre süreklidir, çünkü $a_s$ düzgün süreklidir. Adım 1 ve @cor:gkrn-calkin sonucunun 3. maddesi gereğince $T(a_s)$'nin indeksi $s$'ye bağlı değildir. $\operatorname{wind} \det a_s$ sayısı da $s$'ye bağlı değildir (@prop:rhpr-index, 3. madde). Demek ki @eq:gkrn-matrix-index bir yolun bir sembolü için geçerliyse yolun bütün sembolleri için geçerlidir. $c$ sabit ve tersinir bir matrisse eşitlik, ancak ve ancak $ca$ için geçerliyse $a$ için geçerlidir: $T(c)$ tersinir olduğundan operatörlerin indeksi aynıdır ve $\det(ca)$, bir sabit ile $\det a$'nın çarpımıdır.

*Adım 4. Tümevarımın başlangıcı.* $N = 1$ için formül @thm:gkrn-gohberg-krein teoremidir. $N \ge 2$ olsun ve formül $N - 1$ boyutu için geçerli olsun. $a$, boyutu $N$ olan ve $\mathbb{T}$ üzerinde $\det a \ne 0$ olan matris değerli bir sembol olsun. $\lVert a(z)^{-1} \rVert$ sayıları sınırlıdır; bir sınır $M$ olsun. @thm:fejr-fejer gereğince, her $z$ için $\lVert p(z) - a(z) \rVert < \frac1M$ olan, trigonometrik polinomlardan oluşan bir $p$ matrisi vardır. $a + s(p - a) = a \, \big( I + s a^{-1}(p - a) \big)$ matrisleri, Neumann serisi (@prop:cmap-neumann) gereğince $0 \le s \le 1$ için tersinirdir. Demek ki $a$'nın yerine $p$ koyabiliriz ve $a$'nın elemanlarının $\theta$'nın pürüzsüz fonksiyonları olduğunu varsayarız.

*Adım 5. Kaçırılan bir yön.* $u(z)$, $a(z)$'nin birinci sütunu olsun. Hiçbir zaman 0 değildir ve $\hat u = \frac{u}{|u|}$, $\mathbb{C}^N = \mathbb{R}^{2N}$'nin birim küresi üzerinde pürüzsüz kapalı bir eğridir. $\hat u$'nun, kürenin en az bir noktasından geçmediğini gösteriyoruz. Kürenin her noktasından geçseydi $(r, \theta) \mapsto r \, \hat u(e^{i\theta})$ dönüşümü $[0, 1] \times [0, 2\pi]$ dikdörtgenini $\mathbb{R}^{2N}$'nin kapalı birim yuvarı üzerine gönderirdi. Bu dönüşüm bir $\Lambda$ sabitiyle bir Lipschitz koşulu sağlar. Dikdörtgeni, çapı en çok $\frac{7}{m}$ olan $m^2$ eşit parçaya bölün. Her parçanın görüntüsü, yarıçapı $\frac{7\Lambda}{m}$ olan bir yuvarın içindedir. Bu yuvarların hacimlerinin toplamı $m^2 \cdot C \big( \frac{7\Lambda}{m} \big)^{2N}$'dir ve $2N \ge 4$ olduğundan $m \to \infty$ iken 0'a yakınsar. Ama birim yuvarın hacmi pozitiftir. Demek ki her $z$ için $\hat u(z) \ne -w$ olan bir $w$ birim vektörü vardır.

*Adım 6. Sütunu döndürmek.* $0 \le s \le 1$ için şöyle olsun:
$$ \hat u_s(z) = \frac{(1 - s) \, \hat u(z) + s w}{\big| (1 - s) \, \hat u(z) + s w \big|} . $$ {#eq:gkrn-turn}
Payda 0 değildir. Aksi hâlde $(1 - s) \hat u(z) = -sw$ olur, normlar $1 - s = s$ verir ve $\hat u(z) = -w$ olur. Demek ki $\hat u_s(z)$, $(s, z)$'ye göre süreklidir, normu 1'dir ve $\hat u_0 = \hat u$, $\hat u_1 = w$'dir. Düzgün süreklilik gereğince, bütün $z$'ler ve bütün $s \in [s_j, s_{j+1}]$ için $|\hat u_s(z) - \hat u_{s_j}(z)| < 1$ olan bir $0 = s_0 < s_1 < \dots < s_l = 1$ bölüntüsü vardır. $g_0(z) = I$ ile başlar ve $s \in [s_j, s_{j+1}]$ için matrisleri, aralıkları birbiri ardına alarak, şöyle tanımlarız:
$$ g_s(z) = \Big( I + \big( \hat u_s(z) - \hat u_{s_j}(z) \big) \, \hat u_{s_j}(z)^* \Big) \, g_{s_j}(z) . $$ {#eq:gkrn-turning-matrix}
Burada $x y^*$, $v \mapsto x \, (y^* v)$ dönüşümünün, normu $|x| \, |y|$ olan matrisidir. Demek ki büyük parantezlerin içindeki matris Neumann serisi gereğince tersinirdir. $\hat u_{s_j}$'yi $\hat u_s$'ye gönderir, çünkü $\hat u_{s_j}^* \hat u_{s_j} = 1$'dir. Demek ki $g_s(z)$, $(s, z)$'ye göre süreklidir, tersinirdir ve $g_s(z) \, \hat u(z) = \hat u_s(z)$'dir. $g_s a$ sembolleri, Adım 3'teki gibi bir yoldur. Yolun sonunda $g_1 a$'nın birinci sütunu $|u(z)| \, w$'dir.

*Adım 7. Bir boyut eksik.* $cw = e_1 = (1, 0, \dots, 0)$ olan sabit ve tersinir bir $c$ matrisi seçin. O zaman
$$ c \, g_1 \, a = \begin{pmatrix} |u| & r \\ 0 & a'' \end{pmatrix} $$ {#eq:gkrn-block}
olur; burada $r$ bir satırdır, $a''$ ise boyutu $N - 1$ olan matris değerli bir semboldür. Determinant $|u| \det a''$'dür, dolayısıyla $\mathbb{T}$ üzerinde $\det a'' \ne 0$'dır. $0 \le s \le 1$ için $|u|$ yerine $|u|^{1-s}$ ve $r$ yerine $(1 - s) r$ koyun. $|u|^{1-s} \det a''$ determinantı hiçbir zaman 0 değildir. Bu yol, köşegeninde 1 ve $a''$ blokları bulunan sembolde biter. Bu sembol için operatör, birinci bileşende birim operatör, ötekilerde $T(a'')$'dür. Demek ki tümevarım varsayımı gereğince indeksi $\operatorname{ind} T(a'') = -\operatorname{wind} \det a''$'dür. Bütün sembolün determinantı $\det a''$'dür. Demek ki formül yolun sonunda geçerlidir ve Adım 3 gereğince $a$ için de geçerlidir.
:::

İspat, $2N \ge 4$ olduğu için işler. $\mathbb{C} = \mathbb{R}^2$'de, 0'ın çevresini dolanan kapalı bir eğri 0'dan geçmeden bir noktaya götürülemez ve dolanım sayısı bunu ölçer. $N \ge 2$ ile $\mathbb{C}^N$'de yeterince yer vardır. O zaman turlar hakkındaki bilginin tamamı determinanttadır.

::: example ex:gkrn-matrix-null (İndeks 0, ama sıfır uzayında bir vektör var)
$\varepsilon \in \mathbb{C}$ olsun ve
$$ a(z) = \begin{pmatrix} z^{-1} & 0 \\ \varepsilon & z \end{pmatrix} . $$ {#eq:gkrn-matrix-example}
O zaman $\det a = 1$'dir ve her $\varepsilon$ için operatörün indeksi 0'dır. $T(a) f = 0$ denklemi $T(z^{-1}) f_1 = 0$ ve $\varepsilon f_1 + z f_2 = 0$ der. Birinci kısım sabit bir $f_1$ verir. İkinci kısım 0 noktasında $\varepsilon f_1 = 0$ verir.

*$\varepsilon = 0$ için* $(1, 0)$ sütunu bir sıfır uzayı vektörüdür. Görüntü, $g_2(0) = 0$ olan bütün $(g_1, g_2)$'lerden oluşur, dolayısıyla bir koşul vardır.

*$\varepsilon \ne 0$ için* $f_1 = 0$ ve $f_2 = 0$ elde ederiz. O zaman $T(a)$ birebirdir ve indeksi 0'dır, dolayısıyla tersinirdir.

`examples/N24/index` paketinin `BlockNullity` fonksiyonu aynı boyutları bulur: $\varepsilon = 0$ için sıfır uzayının boyutu $T(a)$'da 1 ve eşlenik operatöründe 1, $\varepsilon = 0.1$ ve $\varepsilon = 1$ için ise 0 ve 0.
:::

Demek ki Coburn lemması matrisler için yanlıştır ve indeks, $T(a)$'nın tersinir olup olmadığını belirlemez. @eq:gkrn-matrix-example içindeki matrisin tersi, $\varepsilon$ yerine $-\varepsilon$ ile, @ex:rhpr-partial-indices örneğinin $G$ katsayısıdır. $T(a)$'nın $f$ sıfır uzayı vektörleri, $\Phi^+ = G \Phi^-$'nin $\Phi(\infty) = 0$ olan çözümlerinin iç kısımlarıdır, çünkü $af$'nin yalnızca negatif kuvvetleri vardır. Operatörün indeksi iki kısmi indeksin toplamıdır ve kararlıdır. Boyutları kısmi indeksler verir ve onlar $\varepsilon = 0$'da sıçrar. Tekil denklem sistemlerinin ve yarı doğru üzerindeki Wiener-Hopf denklemi sistemlerinin matris değerli sembolleri, @thm:gkrn-noether ve @thm:gkrn-half-line teoremlerinin adımları gereğince aynı özellikleri taşır.

::: pitfall pit:gkrn-determinant (Elemanları değil, determinantı test edin)
Koşul $\det a$ hakkındadır. Şu iki sabit sembolü ele alın:
$$ \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} , \qquad \begin{pmatrix} 1 & 1 \\ 1 & 1 \end{pmatrix} . $$
Birincisinin iki elemanı 0'dır ve $T(a)$ tersinirdir. İkincisinin hiçbir elemanı 0 değildir, ama determinantı 0'dır ve $T(a)$'nın sıfır uzayı sonsuz boyutludur.
:::

## Sıçramalı semboller

$a$, sonlu sayıda nokta dışında sürekli olsun ve bu noktalarda iki taraftan da limitleri olsun. O zaman $a(\mathbb{T})$ eğrisi kopuktur. Onu doğru parçalarıyla kapatırız. Her $\tau$ sıçramasında, sıçramadan önceki $a(\tau - 0)$ limitinden sonraki $a(\tau + 0)$ limitine giden doğru parçasını ekleyin. Bu, kapalı bir $a^{\#}$ eğrisi verir. Sonraki teorem 1960'ta Harold Widom'a, 1968'de Israel Gohberg ve Nahum Krupnik'e dayanır [@widom1960; @gohbergkrupnik2010]. Onu ispatsız ifade ediyoruz. [@karlovychshargorodsky2026] derlemesi, $1 < p < \infty$ olan bütün $H^p$ uzayları için bir ispatı ana çizgileriyle verir.

::: theorem thm:gkrn-jumps (Widom, Gohberg ve Krupnik) {lean="none: the library has no Toeplitz operators on the Hardy space, and this handbook states the theorem without a proof"}
$a$, $\mathbb{T}$ üzerinde sonlu sayıda nokta dışında sürekli olsun ve bu noktaların her birinde iki taraftan da sonlu limitleri olsun. O zaman $T(a)$, ancak ve ancak $a^{\#}$ kapalı eğrisi 0'ı içermiyorsa $H^2$ üzerinde bir Fredholm operatörüdür. Bu durumda $\operatorname{ind} T(a)$, $a^{\#}$'nin 0'ın çevresindeki dolanım sayısının eksi işaretlisidir.
:::

Sonraki örnekte bulunan bir sıçramalı aile için her şeyi bu cildin araçlarıyla ispatlayabiliriz.

::: example ex:gkrn-jump (Bir sıçrama)
$0 \le \beta < \frac32$ için $0 < \theta < 2\pi$ iken $a_\beta(e^{i\theta}) = e^{i\beta\theta}$ olsun. $z = 1$'de sembol $e^{2\pi i \beta}$'dan 1'e sıçrar.

*Küçük $\beta$.* $0 \le \beta < \frac12$ için değerler, birim çemberin yarım çemberden kısa olan bir yayı üzerindedir. Demek ki 0, yayın dışbükey örtüsünde değildir ve @thm:tplz-hartman-wintner gereğince $T(a_\beta)$ tersinirdir. İndeksi 0'dır.

*Büyük $\beta$.* $\frac12 < \beta < \frac32$ için $a_\beta = a_{\beta - 1} \cdot z$ yazarız. $a_{\beta-1}$'in değerleri yine yarım çemberden kısa olan bir yay üzerindedir ve aynı gerekçeyle $T(a_{\beta - 1})$ tersinirdir. @prop:tplz-product gereğince $T(a_\beta) = T(a_{\beta-1}) \, T(z)$'dir, çünkü $z \in H^\infty$'dur. Demek ki operatörün indeksi $-1$'dir.

*$\beta = \frac12$ durumu.* $e^{i\theta/2}$ sembolü üst yarım çemberi 1'den $-1$'e kadar dolaşır ve sonra 1'e geri sıçrar. $\lVert T(a_\beta) - T(a_{1/2}) \rVert \le \sup_\theta |e^{i\beta\theta} - e^{i\theta/2}| \le 2\pi |\beta - \frac12|$'dir. Demek ki $T(a_{1/2})$'nin yakınında, istediğimiz kadar yakın, indeksi 0 olan ve indeksi $-1$ olan Fredholm operatörleri vardır. @prop:fred-open gereğince, sembolün sıfırı olmadığı ve $|a_{1/2}| = 1$ olduğu hâlde, $T(a_{1/2})$ bir Fredholm operatörü değildir.

Teorem de aynısını söyler. $e^{2\pi i\beta}$'dan 1'e giden doğru parçası yayı kapatır (@fig:gkrn-jump). $\beta < \frac12$ için kapalı eğri 0'ın çevresini dolanmaz. $\beta = \frac12$ için $-1$'den 1'e giden doğru parçası 0'ı içerir ve $\beta > \frac12$ için eğri 0'ın çevresini bir kez dolanır. `examples/N24/index` paketinin `Jump` fonksiyonu $\beta = 0.35$ ve $0.45$ için 0, $\beta = 0.55$, $0.65$ ve $1.4$ için 1 dolanım sayılarını bulur.
:::

::: figure fig:gkrn-jump {fig=n24-gkrn-jump width=0.95}
$\beta = 0.35$, $0.5$ ve $0.65$ için $a_\beta(e^{i\theta}) = e^{i\beta\theta}$ eğrileri, onları kapatan doğru parçasıyla. Solda 0 kapalı eğrinin dışındadır ve operatörün indeksi 0'dır. Ortada 0 doğru parçasının üzerindedir ve $T(a)$ bir Fredholm operatörü değildir. Sağda eğri 0'ın çevresini dolanır ve operatörün indeksi $-1$'dir.
:::

Doğru parçası $H^2$ uzayı hakkında bir olgudur. $p \ne 2$ olan $\ell^p$ dizi uzaylarında doğru parçalarının yerini çember yayları alır ve bunların biçimi $p$'ye bağlıdır [@rochsilbermann2012]. Demek ki sıçramalı semboller için operatörün indeksi $p$'ye bağlı olabilir. Fourier serisi mutlak yakınsak olan bir sembol için bu olmaz. Operatörü her $\ell^p$ üzerinde sınırlıdır ve eğrisinde kapatılacak bir boşluk yoktur.

::: check chk:gkrn-systems
1. Köşegen elemanları $z^2$ ve $z^{-1}$, birinci satır ve ikinci sütundaki elemanı 1 olan matris değerli $a$ sembolü için $T(a)$'nın indeksini bulun.
2. Üst yarım çember üzerinde $a = 1$, alt yarım çember üzerinde $a = i$ olsun. $T(a)$ bir Fredholm operatörü müdür? İndeksi nedir?
3. İspatın 5. adımı $N = 1$ için nerede geçersiz olur?
:::
