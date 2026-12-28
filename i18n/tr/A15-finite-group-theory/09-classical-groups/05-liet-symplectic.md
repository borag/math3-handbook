---
title: Simplektik gruplar
source: content/A15-finite-group-theory/09-classical-groups/05-liet-symplectic.md
source_hash: "4b96f52c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Plan Bölüm 8'dekiyle aynıdır: üreteçler, mükemmel bir grup, Iwasawa lemması. Bu kısımda $V = \mathbb{F}_q^{2m}$, dejenere olmayan bir $B$ alterne formuyla alınır ve $\mathrm{Sp}_{2m}(q)$ onun izometri grubudur.

## Transveksiyonlar

Bir $t_{a,f}(v) = v + f(v)a$ transveksiyonu (@def:pslq-transvection) $B$'yi ne zaman korur? Kısa bir hesapla $B(t_{a,f}v, t_{a,f}w) - B(v, w) = f(w)B(v, a) + f(v)B(a, w)$ bulunur. $B(a, w) = 1$ olan bir $w$ seçin ve $c = f(w)$ alın. Fark her zaman 0 ise bütün $v$'ler için $f(v) = cB(a, v)$'dir. Tersine, bu $f$ ile fark $c(B(a, w)B(v, a) + B(a, v)B(a, w)) = 0$'dır.

::: definition def:liet-sp-transvection (Simplektik transveksiyon) {lean="none: Mathlib has no transvections of a symplectic form as a notion"}
$a \in V$ sıfırdan farklı bir vektör ve $c \in \mathbb{F}_q^\times$ olsun. $\tau_{a,c}(v) = v + cB(a, v)a$ izometrisine, merkezi $\langle a \rangle$ ve ekseni $\{a\}^\perp$ olan **simplektik transveksiyon** (symplectic transvection) denir. Ayrıca $\tau_{a,0} = 1$ alırız.
:::

Merkez ekseni belirler ve $\mathrm{SL}_n(q)$'dan farkı budur. Bölüm 8'deki transveksiyon kuralları şu biçimi alır:
$$
\tau_{a,c}\tau_{a,d} = \tau_{a,c+d}, \qquad g\tau_{a,c}g^{-1} = \tau_{ga,c} \ \text{ şunlar için: } g \in \mathrm{Sp}_{2m}(q), \qquad \tau_{ba,c} = \tau_{a,b^2c} .
$$ {#eq:liet-sp-rules}
Demek ki bir $x = \langle a \rangle$ noktası için $A_x = \{\tau_{a,c} : c \in \mathbb{F}_q\}$ kümesi, mertebesi $q$ olan değişmeli bir gruptur. Yalnızca $x$'e bağlıdır ve $gA_xg^{-1} = A_{gx}$'tir. Dolayısıyla $A_x$, $x$'in sabitleyeninin normal bir alt grubudur.

@fig:liet-transvection $q = 2$ olan bir örnek gösterir. Buradaki dönüşüm, $\{a\}^\perp$'nin dışındaki sekiz nokta için $v$ ile $v + a$'nın yerlerini değiştirir.

::: figure fig:liet-transvection {fig=a15-liet-transvection width=0.72}
$\mathbb{F}_2^4$'ün 15 noktası üzerinde $a = 1000$ ile $v \mapsto v + B(a, v)a$ transveksiyonu. Büyük nokta $a$ merkezidir. $a$'dan geçen üç doğru çizilmiştir ve bunların yedi noktası sabit kalır. Oklar, yerleri değişen dört nokta çiftini birleştirir.
:::

::: theorem thm:liet-sp-generate (Transveksiyonlar üretir) {lean="none: not in Mathlib"}
$\mathrm{Sp}_{2m}(q)$ grubunu transveksiyonları üretir. Demek ki her elemanının determinantı 1'dir.
:::

::: proof
*İspatın planı.* $T$, transveksiyonların ürettiği grup olsun. $T$'nin hiperbolik ikililer üzerinde geçişli olduğunu gösteririz. O zaman $\mathrm{Sp}_{2m}(q)$'nun bir elemanı, bir hiperbolik ikili üzerinde birim dönüşüm olana kadar $T$'nin elemanlarıyla düzeltilebilir ve $m$ üzerinden tümevarım kullanırız.

*Adım 1: $T$, sıfırdan farklı vektörler üzerinde geçişlidir.* $v \ne w$ sıfırdan farklı olsun. $B(v, w) \ne 0$ ise $a = w - v$ ve $c = B(w, v)^{-1}$ olsun. O zaman $\tau_{a,c}(v) = v + cB(w - v, v)(w - v) = w$ olur. $B(v, w) = 0$ ise $B(v, z) \ne 0$ ve $B(w, z) \ne 0$ olan bir $z$ seçin. Bu mümkündür, çünkü $V$, $\{v\}^\perp$ ve $\{w\}^\perp$ hiperdüzlemlerinin birleşimi değildir. $v$'yi $z$'ye, sonra $z$'yi $w$'ye götürürüz.

*Adım 2: $T$, hiperbolik ikililer üzerinde geçişlidir.* Adım 1 gereğince $f \ne f'$ olan $(e, f)$ ve $(e, f')$ ikililerini karşılaştırmak yeter. $B(f, f') \ne 0$ ise $a = f' - f$ alın. O zaman $B(a, e) = 0$'dır, bu yüzden Adım 1'in, $f$'yi $f'$'ye götüren transveksiyonu $e$'yi sabit bırakır. $B(f, f') = 0$ ise $f'' = e + f$ olsun. O zaman $B(e, f'') = 1$, $B(f, f'') = -1$ ve $B(f'', f') = 1$'dir. Demek ki $f$'den $f''$'ye ve $f''$'den $f'$'ye gideriz ve $e$ sabit kalır.

*Adım 3: tümevarım.* $(e, f)$ bir hiperbolik ikili, $V' = \{e, f\}^\perp$ ve $g \in \mathrm{Sp}_{2m}(q)$ olsun. Adım 2 gereğince, $h = tg$ dönüşümü $e$ ve $f$'yi sabit bırakacak biçimde bir $t \in T$ vardır. $m = 1$ ise $h = 1$'dir. $m > 1$ ise $h$, $V'$'yü kendisine gönderir ve tümevarımla $V'$'ye kısıtlanışı $V'$'nün $\tau_{a,c}$ transveksiyonlarının bir çarpımıdır. Aynı çarpım $V$ üzerinde $e$ ve $f$'yi sabit bırakır. Demek ki bu çarpım $h$'dir ve $g = t^{-1}h \in T$ olur.

Her transveksiyonun determinantı 1'dir.
:::

Formun $J$ matrisi için $M^TJM = J$'den yalnızca $\det M = \pm 1$ elde ederiz, bkz. @exr:liet-sp-polynomial.

## Basit gruplar

Sıradaki lemma Kısım 9.6'da da işe yarar.

::: lemma lem:liet-primitive (Polar uzay üzerinde ilkellik) {lean="none: not in Mathlib"}
$V$, dejenere olmayan bir formu olan ve Witt indeksi en az 2 olan bir uzay olsun. İzometrilerden oluşan bir $G$ grubu, doğrudaş farklı izotrop noktaların sıralı ikilileri üzerinde ve doğrudaş olmayan izotrop noktaların sıralı ikilileri üzerinde geçişli olsun. O zaman $G$, izotrop noktaların kümesi üzerinde ilkel olarak etki eder.
:::

::: proof
@cor:liet-witt gereğince her izotrop nokta için onunla doğrudaş olan başka bir izotrop nokta vardır. Demek ki $G$ noktalar üzerinde geçişlidir. $Y$, en az iki noktalı bir blok olsun.

Önce $Y$'nin doğrudaş farklı $x$ ve $y$ noktalarını içerdiğini varsayalım. $z \ne x$, $x$ ile doğrudaş olsun. $gx = x$ ve $gy = z$ olan bir $g \in G$ vardır. O zaman $Y$ bir blok olduğundan $gY = Y$'dir ve $z \in Y$ olur. $G$ geçişli olduğundan bu, $Y$'nin her noktası için geçerlidir: onunla doğrudaş olan bütün noktalar $Y$'dedir. Şimdi $z$ herhangi bir izotrop nokta olsun. Witt indeksi en az 2 olduğundan $x$'ten geçen bir doğru vardır ve bu doğru $z$ ile doğrudaş olan bir $y$ noktası içerir. Demek ki $y \in Y$, sonra da $z \in Y$ olur.

Şimdi $Y$'nin doğrudaş olmayan iki nokta içerdiğini varsayalım. Aynı biçimde $Y$, $x$ ile birlikte $x$ ile doğrudaş olmayan her noktayı içerir. $z \ne x$, $x$ ile doğrudaş olsun. @lem:liet-hyperbolic gereğince birbirine ortogonal, $x = \langle e_1 \rangle$ ve $z = \langle e_2 \rangle$ olan $(e_1, f_1)$ ve $(e_2, f_2)$ hiperbolik ikilileri vardır. $w = \langle f_1 + f_2 \rangle$ noktası izotroptur ve ne $x$ ile ne $z$ ile doğrudaştır. Demek ki $w \in Y$ ve $z \in Y$'dir. İki durumda da $Y$ bütün noktaları içerir.
:::

::: proposition prop:liet-sp-perfect (Mükemmel simplektik gruplar) {lean="none: not in Mathlib"}
$\mathrm{Sp}_2(2)$, $\mathrm{Sp}_2(3)$ ve $\mathrm{Sp}_4(2)$ dışında $\mathrm{Sp}_{2m}(q)$ grubu mükemmeldir.
:::

::: proof
$G = \mathrm{Sp}_{2m}(q)$ olsun ve $e_1, f_1, \dots, e_m, f_m$ simplektik bir taban olsun. $G'$ komütatör alt grubu normaldir ve $G$ sıfırdan farklı vektörler üzerinde geçişlidir. Demek ki @eq:liet-sp-rules ve @thm:liet-sp-generate gereğince bütün $c$'ler için $\tau_{e_1,c} \in G'$ olduğunu göstermek yeter.

*$q \ge 4$ durumu.* $g \in \mathrm{SL}_2(q)$, $\langle e_1, f_1 \rangle$ üzerinde etki etsin ve öbür taban vektörleri üzerinde birim dönüşüm olsun. Düzlem üzerinde $B(gv, gw) = \det(g)B(v, w)$'dir, çünkü orada $B$ determinantın bir katıdır. Demek ki $G$'nin $\mathrm{SL}_2(q)$'ya izomorf bir alt grubunu elde ederiz. Bu grup @thm:pslq-perfect gereğince mükemmeldir ve $\tau_{e_1,c}$'leri içerir.

*İki tür eleman.* $m \ge 2$ olsun. Simetrik bir $m \times m$ matris $S = (s_{ij})$ için $u_S$, $u_S(e_j) = e_j$ ve $u_S(f_j) = f_j + \sum_i s_{ij}e_i$ olan doğrusal dönüşüm olsun. Bu $G$'dedir, çünkü $B(u_Sf_j, u_Sf_k) = s_{kj} - s_{jk} = 0$'dır ve öbür değerler değişmez. $A \in \mathrm{GL}_m(q)$ için $d_A$, $\langle e_1, \dots, e_m \rangle$ üzerinde $A$ matrisiyle ve $\langle f_1, \dots, f_m \rangle$ üzerinde $(A^T)^{-1}$ matrisiyle etki etsin. O zaman $B(d_Ae_j, d_Af_k)$, $A^T(A^T)^{-1} = 1$'in $(j, k)$ elemanıdır, bu yüzden $d_A \in G$'dir. $u_Su_{S'} = u_{S+S'}$'dür ve blok matrislerin bir çarpımı şunu verir:
$$
\begin{pmatrix} A & 0 \\ 0 & (A^T)^{-1} \end{pmatrix}\begin{pmatrix} 1 & S \\ 0 & 1 \end{pmatrix}\begin{pmatrix} A^{-1} & 0 \\ 0 & A^T \end{pmatrix} = \begin{pmatrix} 1 & ASA^T \\ 0 & 1 \end{pmatrix}, \qquad\text{yani}\qquad [d_A, u_S] = u_{ASA^T - S} .
$$ {#eq:liet-sp-commutator}
$E_{11}$, $(1, 1)$ yerinde 1, başka yerlerde 0 olan matris olsun. O zaman $\tau_{e_1,c} = u_{cE_{11}}$'dir. Demek ki $cE_{11}$ matrislerini $ASA^T - S$ matrislerinin toplamları olarak yazmak yeter.

*$q$ tek sayı, $m \ge 2$ durumu.* $A$'nın köşegendeki ve $(1, 2)$ yerindeki elemanları 1, öbürleri 0 olsun. $S$'nin $(1, 2)$ ve $(2, 1)$ yerlerindeki elemanları $b$, öbürleri 0 olsun. O zaman $ASA^T - S = 2bE_{11}$ olur. 2, 0 olmadığından bütün $cE_{11}$'leri elde ederiz.

*$q = 2$, $m \ge 3$ durumu.* $\mathbb{F}_2^m$ içindeki $y, z \ne 0$ sütun vektörleri için $Ay = z$ olan bir $A$ vardır. $S = yy^T$ ile $ASA^T - S = zz^T + yy^T$ elde ederiz. $\mathbb{F}_2^m$'nin, üçüncüden sonraki elemanları 0 olan sıfırdan farklı yedi vektörünü alın. Yedi $zz^T$ matrisinin toplamı 0'dır: köşegendeki bir eleman bunların dördünde, köşegen dışındaki bir eleman ikisinde 1'dir. Birinci birim vektör $z$ için $zz^T$ matrisi $E_{11}$'dir. Demek ki $E_{11}$ öbür altısının toplamıdır. Bunları üç çifte böleriz ve her çift $G'$'nün bir elemanını verir.

*İstisnalar.* $\mathrm{Sp}_2(2) = \mathrm{SL}_2(2)$ ve $\mathrm{Sp}_2(3) = \mathrm{SL}_2(3)$ grupları @thm:pslq-perfect gereğince mükemmel değildir. $\mathrm{Sp}_2(q) = \mathrm{SL}_2(q)$ eşitliği, birinci durumdaki hesaptan ve mertebelerin eşitliğinden çıkar. $\mathrm{Sp}_4(2)$ grubu @ex:liet-sp-exception örneğinin konusudur.
:::

::: example ex:liet-sp-exception ($\mathrm{Sp}_4(2)$ istisnası)
$q = 2$, $m = 2$ olsun ve $G = \mathrm{Sp}_4(2)$, mertebesi 720 olan grup olsun. $\mathbb{F}_2^4$ üzerinde, tipi $-$ ve polar formu $B$ olan $Q$ kuadratik formlarına bakalım. Toplam olarak tipi $-$ olan $|\mathrm{GL}_4(2)|/|\mathrm{O}_4^-(2)| = 20\,160/120 = 168$ form ve dejenere olmayan $20\,160/720 = 28$ alterne form vardır. $\mathrm{GL}_4(2)$ grubu 28 form üzerinde geçişlidir. Demek ki bunların her biri, 168 formun $168/28 = 6$ tanesinin polar formudur.

$G$ grubu altı formu permüte eder. $a \ne 0$ olsun. $B(a, v) = 1$ ise $Q(v + a) = Q(v) + Q(a) + 1$'dir. Demek ki $\tau_{a,1}$ ancak ve ancak $Q(a) = 1$ ise $Q$'yu sabit bırakır. Her $Q$'nun beş izotrop vektörü vardır ve öbür onunda 1 değerini alır. Demek ki $Q(a) = 1$ olan $6 \cdot 10 = 60$ tane $(Q, a)$ ikilisi vardır. $G$, 15 tane $a$ vektörü üzerinde geçişli olduğundan her $a$ dört ikilide geçer. Demek ki $\tau_{a,1}$ altı formun dördünü sabit bırakır ve öbür ikisinin yerlerini değiştirir.

Bu dönüşüm, formlar üzerinde bir tek permütasyondur. Çift permütasyonlar indeksi 2 olan bir normal alt grup oluşturur ve $G$ mükemmel değildir.
:::

::: theorem thm:liet-sp-simple (Basit simplektik gruplar) {lean="none: not in Mathlib"}
$\mathrm{PSp}_2(2)$, $\mathrm{PSp}_2(3)$ ve $\mathrm{PSp}_4(2)$ dışında $\mathrm{PSp}_{2m}(q)$ grubu, değişmeli olmayan bir basit gruptur.
:::

::: proof
$G = \mathrm{Sp}_{2m}(q)$, bütün noktaların $X$ kümesi üzerinde etki etsin. @lem:pslq-iwasawa lemmasının varsayımlarını kontrol edelim.

*İlkel.* $m = 1$ için $G = \mathrm{SL}_2(q)$'dur; bu, @lem:pslq-points gereğince $X$ üzerinde 2 kat geçişlidir, dolayısıyla @prop:prim-two-transitive gereğince ilkeldir. $m \ge 2$ olsun. Bütün noktalar izotroptur. Doğrudaş farklı $\langle v \rangle, \langle w \rangle$ noktaları, tabanı $v, w$ olan tümüyle izotrop bir düzlem gerer. Doğrudaş olmayan iki nokta için $v, w$'yi hiperbolik bir ikili olarak seçebiliriz. İki durumda da @thm:liet-witt ikiliyi aynı türden her ikiliye götürür. Demek ki @lem:liet-primitive gereğince $G$ ilkeldir.

*Çekirdek.* Her noktayı sabit bırakan bir eleman @lem:pslq-points gereğince bir skalerdir. $G$'deki skalerler $1$ ve $-1$'dir.

*$A_x$ alt grubu.* Değişmelidir ve $x$'in sabitleyeninde normaldir. Eşlenikleri, bütün $y$ noktaları için $A_y$ gruplarıdır ve @thm:liet-sp-generate gereğince $G$'yi üretirler.

*Mükemmel.* Bu, üç istisna dışındaki bütün gruplar için @prop:liet-sp-perfect önermesidir.

Demek ki $\mathrm{PSp}_{2m}(q)$ basittir ve değişmeli değildir. İstisnaların mertebeleri 6, 12 ve 720'dir. İlk iki grup $\mathrm{PSL}_2(2)$ ve $\mathrm{PSL}_2(3)$'tür ve bunlar çözülebilirdir. Üçüncüsünün @ex:liet-sp-exception gereğince indeksi 2 olan bir normal alt grubu vardır.
:::

::: example ex:liet-psp43 (Mertebesi 25 920 olan bir basit grup)
$q = 3$ ve $m = 2$ olsun. $\mathrm{PSp}_4(3)$ grubu basittir ve mertebesi $25\,920 = 2^6 \cdot 3^4 \cdot 5$'tir. $\mathbb{F}_3^4$'ün 40 noktası üzerinde etki eder. Bir $x$ noktası için $x$ ile doğrudaş olan $(27 - 3)/2 = 12$ başka nokta ve doğrudaş olmayan $40 - 13 = 27$ nokta vardır. $A_x$'in mertebesi 3'tür, bu yüzden 80 transveksiyon vardır. @eq:liet-sp-rules içindeki son kural gereğince $\tau_{a,1}$ ile $\tau_{2a,1}$ eşittir. Demek ki $c = 1$ olan transveksiyonlarla $c = 2$ olanlar, her biri 40 elemanlı iki sınıf oluşturur.
:::

::: check chk:liet-symplectic
1. $\mathrm{Sp}_6(2)$'nin kaç transveksiyonu vardır? Bunların her biri kaç vektörü sabit bırakır?
2. $q$ tek sayı ve $c$ kare olmayan bir eleman olsun. $\tau_{a,1}$ ile $\tau_{a,c}$, $\mathrm{Sp}_{2m}(q)$'da eşlenik midir?
3. @prop:liet-sp-perfect ispatının hangi noktası $\mathrm{Sp}_4(2)$ için geçerli değildir?
:::
