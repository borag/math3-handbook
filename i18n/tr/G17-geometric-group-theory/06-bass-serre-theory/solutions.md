---
title: Çözümler
source: content/G17-geometric-group-theory/06-bass-serre-theory/solutions.md
source_hash: "c00ebf66"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:bsth-opening
1. Altbölüntüden önce hiçbir köşe sabit kalmaz ve üreteç ayrıtı ters çevirir. Altbölüntüden sonra üreteç ortadaki yeni köşeyi sabit bırakır ve iki yarıyı birbiriyle değiştirir. Bölüm çizgesi bir ayrıttır.
2. $H$'nin indeksi $2$'dir. Bu yüzden $H \backslash T$ çizgesinin $2$ köşesi ve $4$ ayrıtı vardır ve rank $4 - 2 + 1 = 3$ olur.
3. Hayır. Mertebesi $3$ olan bir $g$ elemanı hiçbir ayrıtı ters çevirmez, çünkü aksi hâlde $g = (g^2)^2$ bu ayrıtın uçlarını sabit bırakırdı. Bu yüzden serbest bir etki ters çevirmesiz olurdu ve @thm:bsth-free gereğince grup serbest olurdu.
:::

::: answer chk:bsth-amalgam
1. Grup $B$'dir. $B$ köşesi, $A$'nın her $bA$ yan kümesi için bir $bA$ köşesine bağlıdır ve bu köşelerin derecesi $1$'dir. Bu yüzden ağaç, $[B : A]$ ayrıtlı bir yıldızdır.
2. $s \langle u \rangle s^{-1} = \{ 1, sus, su^2s \}$ eşleniğinin elemanları.
3. $bab^{-1}a^{-1} = b \cdot a \cdot b^2z^{-1} \cdot az^{-1} = bab^2a \, z^{-2}$. Normal biçim $(b, a, b^2, a; z^{-2})$ olur.
:::

::: answer chk:bsth-hnn
1. Birinci kelime indirgenmiştir, çünkü $a^2 \notin D = \langle a^3 \rangle$. Bu yüzden $1$ değildir. İkinci kelimede $ta^2t^{-1}$ bir kıstırmadır ve yerine $a^3$ konur. Bu yüzden kelime $1$'dir.
2. Her köşede bir ayrıt başlar ve bir ayrıt biter. Bu yüzden ağaç bir doğrudur, $t$ onu bir adım öteler ve $a$ onun bütün noktalarını sabit bırakır.
3. $C$ ve $D$'nin $B$ içindeki indeksi $2$'dir. Bu yüzden her köşede iki ayrıt başlar ve iki ayrıt biter, bütün dereceler de $4$'tür.
:::

::: answer chk:bsth-graphs
1. Grup $\mathbb{Z}/2 * \mathbb{Z}/2 = D_\infty$ grubudur ve bütün dereceler $2$'dir. Bu yüzden ağaç bir doğrudur.
2. Bütün $t_e$ harfleri $1$'dir ve başka bağıntı yoktur. Bu yüzden grup $G_{v_1} * G_{v_2} * G_{v_3}$ olur.
3. Bu sayı, $v$'de başlayan $e$ ayrıtları için bütün $[G_v : \alpha_e(G_e)]$ sayılarının ve $v$'de biten ayrıtlar için bütün $[G_v : \omega_e(G_e)]$ sayılarının toplamıdır. $v$'deki bir ilmek iki terim verir.
:::

::: answer chk:bsth-structure
1. Bölüm çizgesinin bir köşesi ve ayrıt grupları aşikâr olan iki ilmeği vardır. Bu yüzden $G = G_v * F_2$.
2. $H$, bir çarpanın her eşleniğiyle yalnızca $1$'de kesişir, bu yüzden $H$ serbesttir. $T$, @thm:bsth-kurosh ispatındaki ağaç olsun. $H$'nin indeksi $2$'dir. Bu yüzden $H \backslash T$ çizgesinin $6$ ayrıtı, merkezin üzerinde $2$ köşesi ve her çarpan için bir köşesi daha vardır, çünkü çarpan $H$'nin iki yan kümesi üzerinde geçişli etki eder. @eq:bsth-rank gereğince rank $6 - 5 + 1 = 2$ olur.
3. Hayır. @thm:bsth-kurosh gereğince böyle bir alt grup, serbest bir grup ile sonlu grupların serbest çarpımıdır. $\mathbb{Z}^2$ burulmasızdır, bu yüzden serbest olurdu. Ama bütün elemanları değişmeli olan bir serbest grubun rankı en çok $1$'dir.
:::

::: answer chk:bsth-modular
1. Üçüncü vektör, işaret farkıyla, $(1, 0) + (2, 1) = (3, 1)$ ya da $(2, 1) - (1, 0) = (1, 1)$ vektörüdür.
2. Serbest bir grup burulmasızdır, bu yüzden @cor:bsth-sl2-free gereğince indeksi $12$'ye bölünür ya da sonsuzdur.
3. $R^2 = (-SU)^2 = SUSU$ olur.
:::

::: answer chk:bsth-stallings
1. $\{ \pm I \} \cong \mathbb{Z}/2$ üzerinde. Grup, $F_2$'yi sonlu indeksle içerir, bu yüzden sonsuz sayıda ucu vardır.
2. $\mathbb{Z}^2$'nin tek bir ucu vardır (@prop:gend-product), bu yüzden @thm:bsth-stallings gereğince sonlu bir grup üzerinde parçalanmaz. $\langle a \rangle \cong \mathbb{Z}$ grubunun $C = D = \langle a \rangle$ ile bir HNN genişlemesidir. Bu yüzden $\mathbb{Z}$ üzerinde parçalanır.
3. $G$'nin üzerinde parçalandığı sonlu grup, yalnızca $G$ burulmasız olduğu için aşikârdır. $SL(2, \mathbb{Z})$, $\{ \pm I \}$ üzerinde parçalanır. Aşikâr olmayan iki grubun serbest çarpımı değildir, çünkü @exr:bsth-centre gereğince böyle bir çarpımın merkezi aşikârdır, ama $-I$ merkezdedir. Bu yüzden @thm:bsth-kurosh uygulanamaz.
:::

::: answer chk:bsth-fa
1. $\mathbb{Q}$ sonlu üreteçli değildir. $\mathbb{Z}^2$'nin $\mathbb{Z}$ üzerine örten bir dönüşümü vardır. $SL(2, \mathbb{Z})$ birleştirilmiş bir serbest çarpımdır (@thm:bsth-sl2), bu yüzden koşul 3 sağlanmaz.
2. @ex:bsth-three içindeki altbölünmüş doğruda $a(x) = -x$ ve $b(x) = 1 - x$ olsun. Bunlar $0$ ve $\frac12$ köşelerini sabit bırakır, bu yüzden $k = 1$. $ab$ çarpımı $x \mapsto x - 1$ dönüşümüdür, yani $\ell = 2$ ayrıtlık bir ötelemedir.
3. Üç köşeli çemberde üç ayrıtı uçlarıyla birlikte alın. İki ayrıtın bir ortak köşesi vardır ve hiçbir köşe üçünün birden üzerinde değildir.
:::

::: answer chk:bsth-computing
1. $t$ harfi geldiğinde o ana kadarki kelime $t^{-1}a^3$'tür. $3$, $3$'ü böldüğü için $t^{-1}a^3t$ yerine $a^2$ koyarız. Sonraki $a^2$ ile $a^4$ ve ardından $a^4t^{-1}$ elde ederiz. Çıktı budur.
2. Aynı kelime, çünkü her elemanın yalnız bir normal biçimi vardır (@thm:bsth-amalgam-normal).
:::

## Alıştırmalar

::: solution exr:bsth-circle
Üç köşe yörüngesi vardır, bunlar $0$, $1$ ve $2$'nin yörüngeleridir; üç de ayrıt yörüngesi vardır. Bölüm çizgesi, üç köşeli ve üç ayrıtlı bir çemberdir. Etki serbesttir ve @eq:bsth-rank rankı $3 - 3 + 1 = 1$ olarak verir; $\mathbb{Z}$ için de böyle olmalıdır.
:::

::: solution exr:bsth-five-letters
$u^5 = u^2$, $s^3 = s$, $u^{-2} = u$ ve $u^3 = 1$ eşitlikleri vardır. Bu yüzden kelime $su^2su \cdot s1s \cdot us = su^2s \cdot u \cdot us = su^2su^2s$ olur ve beş harflidir. Tersi $su^{-2}su^{-2}s = susus$ olur.
:::

::: solution exr:bsth-valences
Dereceler $[\mathbb{Z}/4 : \mathbb{Z}/2] = 2$ ve $[\mathbb{Z}/6 : \mathbb{Z}/2] = 3$ indeksleridir. $A *_C B$'nin ağacı, ancak ve ancak bütün dereceler $2$ ise, yani ancak ve ancak $[A : C] = [B : C] = 2$ ise bir doğrudur.
:::

::: solution exr:bsth-fa-quotient
$q \colon G \to Q$ örten olsun ve $Q$ bir ağaç üzerinde ters çevirmesiz etki etsin. O zaman $G$, $g \cdot x = q(g)x$ ile etki eder ve bu etki de ters çevirmesizdir. Bu yüzden $G$ bir köşeyi sabit bırakır ve $Q = q(G)$ aynı köşeyi sabit bırakır.
:::

::: solution exr:bsth-free-in-amalgam
$x = bab'^{-1}$ ve $y = axa^{-1}$ olsun. Bunların serbest bir grubun tabanı olduğunu iddia ediyoruz.

$k \geq 1$ için $x^k$ kuvveti şu çarpımdır:
$$ b \, a \, (b'^{-1}b) \, a \, (b'^{-1}b) \cdots a \, b'^{-1} . $$
$bC \neq b'C$ olduğu için $b'^{-1}b$ elemanı $C$'de değildir. Bu yüzden bu, indirgenmiş bir çarpımdır ve $B \setminus C$'den bir çarpanla başlar ve biter. Tersi olan $x^{-k}$ de bu türden indirgenmiş bir çarpımdır. Şimdi $x$ ve $y$ ile yazılmış, boş olmayan indirgenmiş bir kelime alın. Bu kelime, $k, l \neq 0$ olmak üzere, dönüşümlü olarak gelen $x^k$ ve $y^l = ax^la^{-1}$ kuvvetlerinin çarpımıdır. Bir $x^k$'den sonra $a$ çarpanı ya da kelimenin sonu gelir ve $x$'in iki kuvveti arasında $ax^la^{-1}$ vardır. Böylece $A \setminus C$'den $a^{\pm 1}$ çarpanlarını içeren, pozitif uzunlukta indirgenmiş bir çarpım elde ederiz. @cor:bsth-amalgam-reduced gereğince bu çarpım $1$ değildir.
:::

::: solution exr:bsth-centre
$z$ merkezde olsun ve $C$'de olmasın. $z = g_1 \cdots g_n$ ifadesini indirgenmiş bir çarpım olarak yazın. Simetriden dolayı $g_1 \in A \setminus C$ varsayabiliriz.

- $g_n \in A \setminus C$ olsun. $b \in B \setminus C$ alın. O zaman $bz$, $n + 1$ uzunluğunda ve $B$'de başlayan indirgenmiş bir çarpımdır, $zb$ ise $A$'da başlayan böyle bir çarpımdır. @cor:bsth-amalgam-reduced gereğince bunlar farklıdır.
- $g_n \in B \setminus C$ olsun. O zaman $n \geq 2$. $a \in A \setminus C$ alın. $za$ çarpımı indirgenmiştir ve uzunluğu $n + 1$'dir. $az$ içinde $a$ ve $g_1$ çarpanları birleşir, bu yüzden $az$, uzunluğu $n$ ya da $n - 1$ olan indirgenmiş bir çarpımdır. Bu yüzden $az \neq za$.

Her iki durumda da $z$ merkezde değildir; bu bir çelişkidir.
:::

::: solution exr:bsth-trefoil
Grup, $\langle a \rangle$ ile $\langle b \rangle$'nin, $z = a^2 = b^3$ olmak üzere $C = \langle z \rangle$ üzerinde birleştirilmiş serbest çarpımıdır (@ex:bsth-normal-forms). $C$ her iki çarpandan da farklıdır, bu yüzden @exr:bsth-centre gereğince merkez $C$'nin içindedir. Tersine, $z$ hem $a$'nın hem $b$'nin bir kuvvetidir, bu yüzden her iki üreteç ile değişmelidir. Demek ki merkez $\langle z \rangle$'dir. Merkez sonsuzdur, çünkü $\langle a \rangle \cong \mathbb{Z}$, birleştirilmiş serbest çarpımın bir alt grubudur.
:::

::: solution exr:bsth-hnn-torsion
$g$'nin $G = A *_\varphi$ içinde mertebesi sonlu olsun. $g$'nin bütün eşlenikleri için bütün kelimeler arasından, kararlı harf sayısı $n$ en küçük olan birini alın. $n \geq 1$ olduğunu varsayalım. $A$'nın bir elemanıyla bir kez daha eşlenik aldıktan sonra kelime şudur:
$$ w = t^{\varepsilon_1}g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_n . $$
Bu kelimede kıstırma yoktur, çünkü bir kıstırma kaldırılabilirdi. Bir $k \geq 1$ için $G$'de $w^k = 1$ olur. @thm:bsth-britton gereğince $ww \cdots w$ kelimesinde bir kıstırma vardır. Bu kıstırma $w$'nin iki kopyasının buluştuğu bir yerde olmalıdır, bu yüzden $t^{\varepsilon_n}g_nt^{\varepsilon_1}$ biçimindedir. Bir kıstırmadaki iki işaret farklıdır, bu yüzden $n \geq 2$. Şu eşleniği alalım:
$$ t^{-\varepsilon_1}wt^{\varepsilon_1} = g_1t^{\varepsilon_2}g_2 \cdots t^{\varepsilon_n}g_nt^{\varepsilon_1} $$
Bu eşlenikte de kararlı harf sayısı aynı $n$'dir ve sonunda bir kıstırma vardır. Kıstırmayı kaldırdıktan sonra $n - 2$ kararlı harf kalır. Bu, $w$'nin seçimiyle çelişir. Demek ki $n = 0$ ve $g$, $A$'nın bir elemanına eşleniktir.
:::

::: solution exr:bsth-bs-finite
$|m| \neq 1$, $|n| \neq 1$ ve $|m| \neq |n|$ olduğunu varsayalım. O zaman $m$, $n$'yi bölmez ya da $n$, $m$'yi bölmez. $ta^mt^{-1} = a^n$ bağıntısı $t^{-1}a^nt = a^m$ ile aynıdır, bu yüzden $t$ yerine $t^{-1}$ koyarsak $m$ ile $n$'nin yerlerini değiştirebiliriz. Bu yüzden $m$'nin $n$'yi bölmediğini varsayabiliriz. $d$, $m$ ile $n$'nin en büyük ortak böleni olsun. O zaman $m$, $d$'yi bölmez. Şu kelimeye bakalım:
$$ w = [ta^dt^{-1}, a] = ta^dt^{-1} \, a \, ta^{-d}t^{-1} \, a^{-1} . $$

*$BS(m, n)$ içinde $w \neq 1$.* $a^{\pm d} \notin \langle a^m \rangle$ olur, $|n| \neq 1$ olduğu için de $a \notin \langle a^n \rangle$ olur. Bu yüzden kelimede kıstırma yoktur ve @thm:bsth-britton uygulanır.

*Her sonlu bölümde $w = 1$.* Görüntüler için de $a$ ve $t$ yazarız. $a^m$ ve $a^n$ elemanları eşleniktir, bu yüzden mertebeleri aynıdır. Sonlu bir devirli grubun, olanaklı her mertebeden yalnız bir alt grubu vardır. Bu yüzden $\langle a^m \rangle = \langle a^n \rangle$. Bu grup $a^d$'yi içerir, çünkü $d$, $m$ ile $n$'nin bir bileşimidir. Bu yüzden bir $j$ için $a^d = a^{mj}$ olur ve $ta^dt^{-1} = a^{nj}$, $a$ ile değişmelidir.

Demek ki hiçbir sonlu bölüm $w$'nin $1$ olmadığını göstermez ve grup rezidüel sonlu değildir.
:::

::: solution exr:bsth-fa-amalgam
$H$, $A *_C B$'nin ağacı üzerinde (@thm:bsth-amalgam-tree) ters çevirmesiz etki eder. Bu yüzden bir $gA$ ya da $gB$ köşesini sabit bırakır ve $gAg^{-1}$ ya da $gBg^{-1}$ sabitleyeninin içindedir.

$f \colon SL(3, \mathbb{Z}) \to SL(2, \mathbb{Z})$ bir homomorfizma olsun. @thm:bsth-sl3 ve @exr:bsth-fa-quotient gereğince görüntü FA özelliğini taşır. Birinci kısım ve @thm:bsth-sl2 gereğince görüntü, $\langle S \rangle$ ya da $\langle U \rangle$'nun bir eşleniğinin içindedir. Bu yüzden görüntü değişmelidir. Ama $e_{ij}$ matrislerinin her biri bir komütatördür, bu yüzden $f(e_{ij}) = 1$. Bu matrisler $SL(3, \mathbb{Z})$'yi üretir, bu yüzden $f$ aşikârdır.
:::

::: solution exr:bsth-area
$r = tat^{-1}a^{-2}$ olmak üzere $G = BS(1, 2) = \langle a, t \mid r \rangle$ olsun ve $w_n = [t^nat^{-n}, a]$ olsun. $\mathbb{Z}[G]$ grup halkasının elemanları, $k_g$ tam sayılarıyla yazılan sonlu $\sum k_g g$ toplamlarıdır ve grup onları her iki yandan çarpar.

*Hesap defteri.* $a$ ve $t$ ile yazılmış bir $w$ kelimesi, Cayley çizgesinde $1$'de başlayan bir yoldur. $\alpha(w) \in \mathbb{Z}[G]$, $g$'den $ga$'ya giden ayrıttan her ileri geçiş için $+g$'nin ve her geri geçiş için $-g$'nin toplamı olsun. Kelimede harfler sadeleşirse $\alpha(w)$ değişmez. $\alpha(vw) = \alpha(v) + v\alpha(w)$ olur. Bu yüzden $\alpha(uru^{-1}) = u\alpha(r)$, çünkü $uru^{-1}$, $u$'nun yolundan ileri ve geri geçer. $r$'nin yolu $t$'deki ayrıttan ileri, sonra $a$'daki ve $1$'deki ayrıtlardan geri geçer. Bu yüzden şu elde edilir:
$$ \alpha(r) = t - a - 1 . $$

*Hesap defteri diskleri bilir.* Serbest grupta $w = \prod_{i=1}^N u_ir^{\varepsilon_i}u_i^{-1}$ olsun. O zaman $c = \sum_i \varepsilon_iu_i \in \mathbb{Z}[G]$ için $\alpha(w) = c \, (t - a - 1)$ olur. $c = \sum k_g g$ için $\|c\| = \sum |k_g|$ olsun. Bu yüzden $\|c\| \leq N$. $c$'nin yalnızca $\alpha(w)$'ye bağlı olduğunu iddia ediyoruz. $c(t - a - 1) = c'(t - a - 1)$ ve $c \neq c'$ ise, $h$, $c - c'$ içindeki elemanların yüksekliklerinin en büyüğü olsun. Bir grup elemanının *yüksekliği*, $t$'nin üslerinin toplamıdır. $(c - c')(t - a - 1)$ içinde yalnızca $t$'li terimlerin yüksekliği $h + 1$'dir ve bunlar birbirini götürmez. Bu yüzden çarpım $0$ değildir; bu bir çelişkidir. Demek ki $\alpha(w) = c(t - a - 1)$ eşitliğini sağlayan biricik $c$ elemanı için $\operatorname{Area}(w) \geq \|c\|$ olur.

*$v_n = t^nat^{-n}a^{-2^n}$ kelimesi.* Yolu $\alpha(v_n) = t^n - \sum_{i=0}^{2^n-1} a^i$ verir. $0 \leq j < n$ için şunları tanımlayalım:
$$ q_j = \sum_{i=0}^{2^{n-1-j}-1} a^{i2^{j+1}} , \qquad c_n = \sum_{j=0}^{n-1} q_jt^j . $$
$G$'de $t^ja = a^{2^j}t^j$ olur. Bu yüzden $q_jt^j(a + 1) = q_j(1 + a^{2^j})t^j$. Bu, $j \geq 1$ için $q_{j-1}t^j$'ye, $j = 0$ için $\sum_{i=0}^{2^n-1} a^i$'ye eşittir. $c_n(t - a - 1) = \sum_j q_jt^{j+1} - \sum_j q_jt^j(a + 1)$ toplamında terimlerin çoğu sadeleşir ve $q_{n-1}t^n = t^n$ ile $-\sum_i a^i$ kalır. Bu yüzden $c_n(t - a - 1) = \alpha(v_n)$. Terim sayısı $\|c_n\| = \sum_{j=0}^{n-1} 2^{n-1-j} = 2^n - 1$ olur.

*Alt sınır.* Serbest grupta $w_n = v_n \cdot av_n^{-1}a^{-1}$ olur, çünkü $a^{-2^n}$ ve $a^{2^n}$, $a$ harfinin iki yanında sadeleşir. Bu yüzden $\alpha(w_n) = (1 - a)\alpha(v_n)$ ve $w_n$ için eleman $(1 - a)c_n$'dir. $c_n$'nin terimleri, $k$ çift olmak üzere $a^kt^j$ biçimindedir, $ac_n$'nin terimlerinde ise $k$ tektir. $a^kt^j$ elemanlarının hepsi birbirinden farklıdır. Bu yüzden hiçbir şey sadeleşmez ve $\operatorname{Area}(w_n) \geq 2(2^n - 1)$.

*Üst sınır.* $\operatorname{Area}(v_n) \leq 2^n - 1$ olduğunu $n$ üzerinden tümevarımla gösterelim. $n = 1$ için $v_1 = r$ olur. Serbest grupta şu eşitlik vardır:
$$ v_n = \bigl( tv_{n-1}t^{-1} \bigr) \bigl( ta^{2^{n-1}}t^{-1}a^{-2^n} \bigr) . $$
İkinci çarpan, $k = 2^{n-1}$ için $f_k = (tat^{-1})^k a^{-2k}$ olur. $f_1 = r$ ve $f_k = \bigl( tat^{-1} \, f_{k-1} \, ta^{-1}t^{-1} \bigr) r$ olduğundan $f_k$, $r$'nin $k$ eşleniğinin çarpımıdır. Bu yüzden $v_n$'nin alanı en çok $2^{n-1} - 1 + 2^{n-1} = 2^n - 1$ olur ve $\operatorname{Area}(w_n) \leq 2(2^n - 1) = 2^{n+1} - 2$.
:::

::: solution exr:bsth-two-generators
$C$ sayılabilir bir grup olsun ve $c_1, c_2, \dots$ onun elemanlarının bir listesi olsun; $C$ sonluysa listede tekrarlar vardır. $F$, tabanı $x, y$ olan serbest grup olsun ve $A = C * F$ olsun. Şunları tanımlayalım:
$$ u_n = x^nyx^{-n} \quad (n \geq 0) , \qquad v_0 = x , \qquad v_n = c_n \, y^nxy^{-n} \quad (n \geq 1) . $$

*$u_n$'ler serbest bir alt grubun tabanıdır.* $u_n$'lerle yazılmış, boş olmayan indirgenmiş bir kelime alın. Bu kelime $x^{n_1}y^{\pm 1}x^{-n_1}x^{n_2}y^{\pm 1}x^{-n_2} \cdots$ biçimindedir. İki $y^{\pm 1}$ harfinin arasında $x$'in bir kuvveti durur. Bu kuvvetin üssü $0$ ise $n_i = n_{i+1}$ olur ve iki işaret eşittir, çünkü kelime indirgenmiştir. Bu yüzden hiçbir $y^{\pm 1}$ harfi sadeleşmez ve kelime $1$ değildir.

*$v_n$'ler serbest bir alt grubun tabanıdır.* $C$ üzerinde aşikâr, $F$ üzerinde özdeşlik olan $A \to F$ homomorfizması $v_n$'yi $y^nxy^{-n}$'ye gönderir. $x$ ile $y$'nin yerleri değiştirilmiş olarak birinci adım gereğince bu elemanlar serbest bir grubun tabanıdır. $v_n$'ler arasındaki bir bağıntı, görüntüleri arasında aynı bağıntıyı verirdi. Demek ki böyle bir bağıntı yoktur.

Bu yüzden $u_n \mapsto v_n$, iki alt grup arasında bir $\varphi$ izomorfizması tanımlar. $G = A *_\varphi$ olsun; burada bütün $n$'ler için $tu_nt^{-1} = v_n$ olur. @thm:bsth-britton gereğince $A$, $G$'nin bir alt grubudur, $C$ de öyledir.

*$y$ ve $t$, $G$'yi üretir.* $K = \langle y, t \rangle$ olsun. $n = 0$ için $x = tyt^{-1} \in K$ elde ederiz. Bu yüzden bütün $u_n$'ler $K$'dedir, bütün $v_n = tu_nt^{-1}$ elemanları da öyledir. Bu yüzden her $n \geq 1$ için $c_n = v_n \cdot (y^nxy^{-n})^{-1} \in K$. Demek ki $K$; $C$'yi, $x$'i, $y$'yi ve $t$'yi içerir ve $K = G$ olur.
:::

::: solution exr:bsth-random-matrices
`examples/G17/trees` içindeki `Factor` fonksiyonu @alg:bsth-sl2 ile verilen algoritmadır ve `TestLengths` testi bu alıştırmayı yapar. Her matris için, birinci sütun olarak $1$ ile $10^6$ arasından ortak böleni olmayan iki rastgele sayı seçer. Genişletilmiş Öklid algoritması, determinantı $1$ yapan bir ikinci sütun verir. Sonra test, matrisi bir kelime olarak yazar ve kelimeyi yeniden çarpar. $200$ çarpımın hepsi doğrudur.

En kısa kelime $64$ harfli, sıralanmış listenin ortasındaki kelime $114$ harfli, en uzun kelime $2131$ harflidir. $R$ ve $L$ matrislerinin her biri iki harflidir. Bu yüzden uzunluk, birinci sütun için Öklid algoritmasındaki bölümlerin toplamının yaklaşık iki katıdır. Uzun bir kelime için tek bir büyük bölüm yeter; $2q$ harfli olan $R^q$ kelimesinde olduğu gibi.
:::

::: solution exr:bsth-lean-orders
Matrisler `SpecialLinearGroup (Fin 2) ℤ` tipinin elemanlarıdır ve aralarındaki eşitliklere hesap yaparak karar verilebilir.

```lean
import Mathlib
open Matrix

def S : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 0], by decide⟩
def U : SpecialLinearGroup (Fin 2) ℤ := ⟨!![0, -1; 1, 1], by decide⟩

theorem S_sq : S ^ 2 = -1 := by decide
theorem U_cube : U ^ 3 = -1 := by decide

theorem orderOf_S : orderOf S = 4 := by
  refine orderOf_eq_prime_pow (p := 2) (n := 1) ?_ ?_ <;> decide

theorem orderOf_U : orderOf U = 6 := by
  rw [orderOf_eq_iff (by norm_num)]
  refine ⟨by decide, fun m hm hm0 => ?_⟩
  interval_cases m <;> decide
```

$S$ için lemma $S^2 \neq 1$ ve $S^4 = 1$ olmasını ister, çünkü $4$, $2$ asalının bir kuvvetidir. $U$ için $U^6 = 1$ olduğunu ve $0 < m < 6$ için $U^m \neq 1$ olduğunu kontrol ederiz.
:::
