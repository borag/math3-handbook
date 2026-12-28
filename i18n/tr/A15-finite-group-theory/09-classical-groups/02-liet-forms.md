---
title: Sonlu cisimler üzerinde formlar
source: content/A15-finite-group-theory/09-classical-groups/02-liet-forms.md
source_hash: "842f24ef"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sonlu bir cisim üzerinde, izometri farkıyla, dejenere olmayan az sayıda form vardır: her boyutta ya bir alterne form ya da hiç, bir Hermitsel form ve en çok iki kuadratik form.

## Üç tür form

::: definition def:liet-forms (Formlu uzaylar) {lean="none: Mathlib has the three kinds of forms separately, and the ties are not made yet"}
$V$, sonlu $n$ boyutlu bir vektör uzayı olsun ve üç durumu ele alalım.

1. *Alterne:* $V$, $\mathbb{F}_q$ üzerinde bir uzaydır ve $B$, $V$ üzerinde bir [[alternating-form|alterne formdur]].
2. *Hermitsel:* $V$, $\mathbb{F}_{q^2}$ üzerinde bir uzaydır. $\bar a = a^q$ yazarız. $B$ formu ikinci değişkende doğrusal, birincide toplamsaldır; ayrıca $B(av, w) = \bar aB(v, w)$ ve $B(w, v) = \overline{B(v, w)}$'dir. Bu, karmaşık sayılar üzerindeki bir [[hermitian-form|Hermitsel formun]] $\mathbb{F}_{q^2}$ üzerindeki benzeridir.
3. *Kuadratik:* $V$, $\mathbb{F}_q$ üzerinde bir uzaydır ve $Q$, polar formu $B(v, w) = Q(v + w) - Q(v) - Q(w)$ olan bir [[quadratic-form-field|kuadratik formdur]].

$V$'nin bir $W$ alt kümesi için $W^\perp = \{v \in V : B(w, v) = 0 \text{ şunların hepsi için: } w \in W\}$ olsun. 1. ve 2. durumda $V^\perp = 0$ ise, 3. durumda ise $V^\perp$'deki bütün $v \ne 0$'lar için $Q(v) \ne 0$ ise form *dejenere değildir*.

Bir $v \ne 0$ vektörü, 1. ve 2. durumda $B(v, v) = 0$ ise, 3. durumda $Q(v) = 0$ ise *izotroptur*. Bir alt uzayın üzerinde $B$, 3. durumda ayrıca $Q$, 0 ise alt uzay *tümüyle izotroptur*. Hiçbir izotrop vektör içermiyorsa *anizotroptur*. Bir *hiperbolik ikili*, $B(e, f) = 1$ olan iki izotrop $e, f$ vektöründen oluşur. Bir *izometri*, $B$'yi, 3. durumda ayrıca $Q$'yu koruyan birebir bir doğrusal dönüşümdür.
:::

Sıfır uzayı dejenere olmayan ve anizotrop bir uzay sayılır. $a \mapsto \bar a$ dönüşümü $\mathbb{F}_{q^2}$'nin mertebesi 2 olan otomorfizmasıdır, çünkü $a^{q^2} = a$'dır (@prop:pslq-finite-field). 1. durumda her $v \ne 0$ vektörü izotroptur. 3. durumda $B(v, v) = Q(2v) - 2Q(v) = 2Q(v)$ olur. Demek ki $q$ tek sayı ise $B$ formu $Q$'yu belirler. $q$ çift sayı ise belirlemez ve $B$ alternedir. O zaman birçok kitap $Q(v) = 0$ olan vektörlere tekil der.

::: pitfall pit:liet-radical (Karakteristik 2'de boyutun tek sayı olması)
$q$ çift sayı olsun ve $\mathbb{F}_q^3$ üzerinde $Q(x, y, z) = xy + z^2$ olsun. Polar form $x_1y_2 + x_2y_1$'dir ve $(0, 0, 1)$ bütün vektörlere ortogonaldir. Yine de form bizim anlamımızda dejenere değildir, çünkü $Q(0, 0, 1) = 1$'dir. $V^\perp = 0$ koşuluyla, bu cisimler üzerinde boyutu tek sayı olan bütün uzayları kaybederdik.
:::

::: lemma lem:liet-hyperbolic (Hiperbolik ikililer) {lean="none: not in Mathlib in this form"}
$V$, dejenere olmayan bir formu olan bir uzay olsun.

1. 3. durumda $q$'nun çift, $n$'nin tek sayı olması dışında $V^\perp = 0$'dır. O durumda $\dim V^\perp = 1$'dir.
2. Her izotrop $e$ vektörü bir $(e, f)$ hiperbolik ikilisine aittir.
3. $(e, f)$ bir hiperbolik ikili ise $V = \langle e, f \rangle \oplus \{e, f\}^\perp$'dir ve form $\{e, f\}^\perp$ üzerinde dejenere değildir.
4. $e_1, \dots, e_k$, tümüyle izotrop bir $T$ alt uzayının bir tabanı olsun. O zaman öyle $f_1, \dots, f_k$ vardır ki $(e_i, f_i)$'ler hiperbolik ikilidir ve $\langle e_i, f_i \rangle$ düzlemleri ikişer ikişer ortogonaldir. Demek ki $2k \le n$'dir.
:::

::: proof
1 için 3. durumu ele alalım. $q$ tek sayı ve $v \in V^\perp$ ise $2Q(v) = B(v, v) = 0$'dır, bu yüzden $v = 0$ olur. $q$ çift sayı olsun. O zaman kare alma $\mathbb{F}_q$'nun birebir örten bir dönüşümüdür. Sıfırdan farklı $u, v \in V^\perp$ için $a^2 = Q(v)/Q(u)$ olan bir $a$ vardır. $B(u, v) = 0$ olduğundan $Q(au + v) = a^2Q(u) + Q(v) = 2Q(v) = 0$ elde ederiz. Demek ki $au + v = 0$ ve $\dim V^\perp \le 1$'dir. $B$ formu alternedir ve $V/V^\perp$ üzerinde radikali 0 olan bir alterne form indükler. @thm:form-symplectic-basis gereğince bu uzayın boyutu çift sayıdır. Demek ki ancak ve ancak $n$ tek sayı ise $\dim V^\perp = 1$'dir.

2 için: $e$ vektörü $V^\perp$'de değildir. Demek ki $B(e, w) = 1$ olan bir $w$ vardır. 1. durumda $f = w$ olsun. 3. durumda $f = w - Q(w)e$ olsun. O zaman $Q(f) = Q(w) - Q(w)B(e, w) = 0$ olur. 2. durumda $f = w + ae$ olsun. O zaman $B(w, e) = \bar 1 = 1$ olduğundan $B(f, f) = B(w, w) + a + \bar a$'dır. $a + \bar a = -B(w, w)$ gerekir ve burada $\overline{B(w, w)} = B(w, w)$, $B(w, w) \in \mathbb{F}_q$ demektir. $a \mapsto a + a^q$ dönüşümü toplamsaldır, değerleri $\mathbb{F}_q$'dadır ve çekirdeğinde en çok $q$ eleman, $X^q + X$'in kökleri vardır. Demek ki görüntüsünde en az $q^2/q = q$ eleman vardır ve dönüşüm $\mathbb{F}_q$ üzerine örtendir.

3 için $\delta = B(f, e)$ olsun; bu, 1. durumda $-1$, öbür durumlarda 1'dir. $w \in V$ için $w - \delta^{-1}B(f, w)e - B(e, w)f$ vektörü $e$ ve $f$'ye ortogonaldir. Demek ki $U = \{e, f\}^\perp$ olmak üzere $V = \langle e, f \rangle + U$'dur. Kesişim 0'dır, çünkü $B(e, ae + bf) = b$ ve $B(f, ae + bf) = \delta a$'dır. $U$'nun $U$'ya ortogonal olan bir vektörü $V$'ye ortogonaldir. Demek ki 1. ve 2. durumda 0'dır, 3. durumda ise ya 0'dır ya da $Q$ onun üzerinde 0 değildir.

4 için: $T \cap V^\perp$ uzayı 0'dır, çünkü form dejenere değildir. Demek ki $B(e_i, \cdot)$ doğrusal formları $V$ üzerinde doğrusal bağımsızdır: $\sum_i \bar a_iB(e_i, \cdot) = 0$ ise $\sum_i a_ie_i \in V^\perp$ olur. Dolayısıyla $B(e_1, w) = 1$ ve $i > 1$ için $B(e_i, w) = 0$ olan bir $w$ vardır. 2. maddedeki gibi $w$'ye $e_1$'in bir katını ekler ve aynı $B(e_i, f_1)$ değerlerini veren izotrop bir $f_1$ elde ederiz. $e_2, \dots, e_k$ vektörleri $\{e_1, f_1\}^\perp$'dedir. 3. madde gereğince bu uzayda devam edebiliriz.
:::

Tümüyle izotrop alt uzayların boyutlarının en büyüğüne uzayın *Witt indeksi* denir. 4. madde gereğince bu en çok $n/2$'dir.

Alterne formlar için @thm:form-symplectic-basis elimizdedir. Dejenere olmayan bir alterne form, boyutu bir $n = 2m$ çift sayısına eşit olan bir uzay üzerindedir ve ikişer ikişer ortogonal $m$ hiperbolik ikiliden oluşan bir taban vardır. Demek ki her $m$ için izometri farkıyla tek bir form vardır ve Witt indeksi $m$'dir. Bu taban bir [[symplectic-basis|simplektik tabandır]].

## Kuadratik formlar

::: example ex:liet-two-planes (Bir düzlem üzerinde iki form)
$\mathbb{F}_2^2$ üzerinde $xy$ formu $(0, 0)$, $(1, 0)$ ve $(0, 1)$'de 0'dır. $x^2 + xy + y^2$ formu yalnızca $(0, 0)$'da 0'dır, bu yüzden anizotroptur. $b = 0$ olan bir $ax^2 + bxy + cy^2$ kuadratik formu bir doğrusal formun karesidir ve dejeneredir. Demek ki dejenere olmayan dört form vardır. Bunların üçü, $xy$, $x^2 + xy$ ve $xy + y^2$, iki doğrusal formun çarpımıdır; dördüncüsü $x^2 + xy + y^2$'dir.

$\mathbb{F}_3^2$ üzerinde $x^2 - y^2 = (x - y)(x + y)$ formunun beş sıfırı vardır. $x^2 + y^2$ formunun ise yalnızca bir sıfırı vardır, çünkü $-1$, $\mathbb{F}_3$'te bir kare değildir. @fig:liet-forms iki türü $q = 5$ için gösterir.
:::

::: figure fig:liet-forms {fig=a15-liet-forms width=0.9}
$\mathbb{F}_5^2$ düzlemi üzerinde iki kuadratik form. Her hücrede formun $(x, y)$ noktasındaki değeri vardır. Solda: $x^2 - y^2$ iki doğru üzerinde 0'dır ve bu 9 sıfır verir. Sağda: $x^2 - 2y^2$ yalnızca orijinde 0'dır, çünkü 2, 5 modülünde bir kare değildir.
:::

Her $\mathbb{F}_q$ üzerinde anizotrop bir düzlem vardır. $N(z) = z\bar z = z^{q+1}$ *normu* $\mathbb{F}_{q^2}$'yi $\mathbb{F}_q$'ya gönderir. $\mathbb{F}_q$ üzerinde 2 boyutlu bir uzay olan $\mathbb{F}_{q^2}$ üzerinde bu, polar formu $z\bar w + \bar zw$ olan bir kuadratik formdur. Yalnızca $z = 0$'da 0'dır. Norm, $\mathbb{F}_{q^2}^\times$'i $\mathbb{F}_q^\times$ üzerine gönderir. @prop:fab-field-cyclic gereğince $\mathbb{F}_{q^2}^\times$ grubu devirlidir ve mertebesi $(q - 1)(q + 1)$'dir, bu yüzden $z \mapsto z^{q+1}$'in çekirdeğinin $q + 1$ elemanı, görüntüsünün $q - 1$ elemanı vardır.

::: theorem thm:liet-forms (Sonlu bir cisim üzerinde kuadratik formlar) {lean="none: Mathlib has no classification of quadratic forms over finite fields"}
$V$, $\mathbb{F}_q$ üzerinde, dejenere olmayan bir kuadratik formu olan $n$ boyutlu bir uzay olsun.

1. $n = 2m$ ise $V$, formları $Q^+ = x_1y_1 + \cdots + x_my_m$ ve $z \in \mathbb{F}_{q^2}$ olmak üzere $Q^- = x_1y_1 + \cdots + x_{m-1}y_{m-1} + N(z)$ olan iki uzayın tam olarak birine izometriktir. $V$'nin *tipinin* $+$ ya da $-$ olduğunu söyleriz. Witt indeksi $+$ tipi için $m$, $-$ tipi için $m - 1$'dir.
2. $n = 2m + 1$ ise $V$, $c \ne 0$ olmak üzere formu $Q_c = x_1y_1 + \cdots + x_my_m + cz^2$ olan bir uzaya izometriktir ve Witt indeksi $m$'dir. $Q_c$ ve $Q_d$ formları ancak ve ancak $c/d$ bir kare ise izometriktir. Demek ki $q$ çift sayı ise tek bir sınıf vardır. $q$ tek sayı ise iki sınıf vardır ve biri, öbüründeki formların kare olmayan bir elemanla çarpılmış hâllerinden oluşur.
:::

::: proof
*İspatın planı.* İzotrop vektör bulundukça hiperbolik ikilileri ayırırız. Geriye kalan anizotroptur ve boyutu en çok 2'dir; böyle bütün uzayları buluruz. Sıfırların sayılması iki tipin farklı olduğunu gösterir.

*Adım 1: boyutu $n \ge 3$ olan bir uzayın izotrop bir vektörü vardır.* $q$ tek sayı olsun. @thm:form-orthogonal-basis gereğince ortogonal bir taban vardır ve üç vektörü için $a, b, c \ne 0$ olmak üzere $Q(xv_1 + yv_2 + zv_3) = ax^2 + by^2 + cz^2$ elde ederiz. $\mathbb{F}_q$'da, 0 ile birlikte, $(q + 1)/2$ kare vardır. Demek ki $\{ax^2\}$ ve $\{-c - by^2\}$ kümelerinin her birinin $(q + 1)/2$ elemanı vardır ve ortak bir elemanları vardır. Bu, bir $(x, y, 1)$ sıfırı verir. $q$ çift sayı ve $u \ne 0$ olsun. $\{u\}^\perp$ uzayı $u$'yu içerir ve boyutu en az $n - 1 \ge 2$'dir. $\langle u \rangle$'nun dışında bir $w \in \{u\}^\perp$ alın. $Q(u) \ne 0$ ise $a^2 = Q(w)/Q(u)$ olan bir $a$ seçin. O zaman $Q(au + w) = a^2Q(u) + Q(w) = 0$ ve $au + w \ne 0$ olur.

*Adım 2: ayırma.* Adım 1 ve @lem:liet-hyperbolic gereğince $V$, hiperbolik ikilileri olan $\langle e_i, f_i \rangle$ düzlemlerinin ve anizotrop bir $V_0$ uzayının ortogonal toplamıdır. $V_0$'ın boyutu 0, 1 ya da 2'dir. Düzlem üzerindeki form $Q(xe_i + yf_i) = xy$'dir.

*Adım 3: anizotrop bir düzlem, $N$ ile birlikte $\mathbb{F}_{q^2}$'ye izometriktir.* Önce $Q(u) = 1$ olan bir $u$ buluruz. $q$ çift sayı ise herhangi bir $u \ne 0$'ı bir skalerle çarparız. $q$ tek sayı ise $\{ax^2\}$ ve $\{1 - by^2\}$ kümeleri Adım 1'deki gibi kesişir. $w$, $\langle u \rangle$'nun dışında bir vektör olsun. O zaman bazı $s, t \in \mathbb{F}_q$ için $Q(xu + yw) = x^2 + sxy + ty^2$'dir. Düzlem anizotrop olduğundan $X^2 + sX + t$ polinomunun $\mathbb{F}_q$'da kökü yoktur. Demek ki indirgenemezdir ve $\mathbb{F}_{q^2}$ cisminde bir $-\omega$ kökü vardır. Öbür kök $-\bar\omega$'dır. Dolayısıyla $x^2 + sxy + ty^2 = (x + \omega y)(x + \bar\omega y) = N(x + \omega y)$ olur. $xu + yw \mapsto x + \omega y$ dönüşümü doğrusaldır ve $\omega \notin \mathbb{F}_q$ olduğundan birebirdir. Demek ki bir izometridir.

*Adım 4: liste.* $n = 2m$ ise $\dim V_0$, 0 ya da 2'dir ve form $Q^+$ ya da $Q^-$'dir. $n = 2m + 1$ ise $\dim V_0 = 1$'dir ve $V_0 = \langle v \rangle$ üzerinde $Q(zv) = cz^2$'dir.

*Adım 5: iki tip farklıdır.* $Z(V)$, sıfır vektörüyle birlikte, $Q(v) = 0$ olan $v \in V$'lerin sayısı olsun. $V = \langle e, f \rangle \oplus V'$ olsun; burada $(e, f)$, $V'$'ye ortogonal bir hiperbolik ikilidir. $xy$ değeri $2q - 1$ tane $(x, y)$ ikilisi için 0'dır ve $c \ne 0$ ise $q - 1$ ikili için $c$'dir. Demek ki $Z(V) = (2q - 1)Z(V') + (q - 1)(q^{n-2} - Z(V'))$ olur. Bu, $Z(V) - q^{n-1} = q\,(Z(V') - q^{n-3})$ demektir. $Z - q$ farkı $xy$ formlu düzlem için $q - 1$, $N$ için $1 - q$'dur. $n = 1$ için $Z = 1$'dir ve fark 0'dır. $m$ üzerinden tümevarımla
$$
Z(V) = q^{2m-1} \pm (q^m - q^{m-1}) \ \text{ şunlar için: } n = 2m \text{ ve tip } \pm, \qquad Z(V) = q^{2m} \ \text{ şunun için: } n = 2m + 1 .
$$ {#eq:liet-zeros}
Demek ki $+$ ve $-$ tipleri izometrik değildir.

*Adım 6: Witt indeksi.* Adım 2'deki $e_i$ vektörleri tümüyle izotrop bir alt uzay gerer. Demek ki indeks, ifadedeki gibi, en az $m$ ya da $m - 1$'dir. @lem:liet-hyperbolic gereğince en çok $n/2$'dir. $n = 2m$ ve boyutu $m$ olan tümüyle izotrop bir alt uzay için, lemmanın 4. maddesi $m$ hiperbolik ikiliden oluşan bir taban verir. O zaman tip $+$'dır.

*Adım 7: boyutun tek sayı olması.* $z \mapsto az$ dönüşümü $cz^2$ ile $ca^2z^2$'nin izometrik olduğunu gösterir. $q$ çift sayı ise her eleman bir karedir ve tek bir sınıf vardır. $q$ tek sayı olsun. Bir taban değişikliği $(B(v_i, v_j))$ matrisinin determinantını sıfırdan farklı bir kareyle çarpar. $Q_c$ için bu determinant $(-1)^m2c$'dir. Demek ki ancak $c/d$ bir kare olduğunda $Q_c \cong Q_d$ olabilir. Son olarak, $aQ_c = \sum (ax_i)y_i + acz^2$, $Q_{ac}$'ye izometriktir.
:::

Verilen bir formun tipini bulmak için onu ayırmamız gerekmez. $q$ tek sayı ise determinant yeter, $q$ çift sayı ise Arf değişmezi vardır [@arf1941].

::: proposition prop:liet-type (Tipi tanımak) {lean="none: not in Mathlib"}
$V$, $\mathbb{F}_q$ üzerinde, dejenere olmayan bir kuadratik formu olan $2m$ boyutlu bir uzay olsun.

1. $q$ tek sayı olsun ve $\Delta$, $(B(v_i, v_j))$ matrisinin bir tabandaki determinantı olsun. Tip ancak ve ancak $(-1)^m\Delta$ bir kare ise $+$'dır.
2. $V$, boyutları çift sayı olan iki uzayın ortogonal toplamıysa tipi onların tiplerinin çarpımıdır. Özellikle $N(z) + N(w)$'nin tipi $+$'dır.
3. $q$ çift sayı olsun, $e_1, f_1, \dots, e_m, f_m$, $B(e_i, f_i) = 1$ ve öbür bütün çiftler için $B = 0$ olan bir taban olsun ve $D = \{t^2 + t : t \in \mathbb{F}_q\}$ olsun. Tip ancak ve ancak $\sum_i Q(e_i)Q(f_i) \in D$ ise $+$'dır.
:::

::: proof
1 için: hiperbolik bir ikilinin matrisi, determinantı $-1$ olan $\begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$'dır. Demek ki $+$ tipi için $(-1)^m\Delta$'nın 1 ile bir karenin çarpımı olduğunu buluruz. Anizotrop bir düzlemin, Adım 3'teki gibi, determinantı $4t - s^2$ olan bir $x^2 + sxy + ty^2$ formu vardır. $-$ tipi için $(-1)^m\Delta$, $s^2 - 4t$ ile bir karenin çarpımıdır. Bu, $\mathbb{F}_q$'da kökü olmayan bir polinomun diskriminantıdır, dolayısıyla bir kare değildir.

2 için, formu $N$ olan iki düzlemin toplamının tipinin $+$ olduğunu gösterelim. $N(c) = -1$ olan bir $c \in \mathbb{F}_{q^2}$ seçin. $\{(cw, w) : w \in \mathbb{F}_{q^2}\}$ alt uzayının $\mathbb{F}_q$ üzerindeki boyutu 2'dir ve $N(cw) + N(w) = 0$ olduğundan tümüyle izotroptur. Demek ki Witt indeksi 2'dir. Şimdi iki uzayı da son ispatın Adım 2'sindeki gibi ayırın. İkisinin de tipi $-$ ise iki anizotrop düzlemin birlikte tipi $+$'dır. Birinin tipi $+$ ise gösterilecek başka bir şey yoktur.

3 için: $a = Q(e_i)$ ve $b = Q(f_i)$ olmak üzere $\langle e_i, f_i \rangle$ düzleminin formu $ax^2 + xy + by^2$'dir. Tipi ancak ve ancak $(0, 0)$'dan başka bir sıfır varsa $+$'dır. $a = 0$ ise $(1, 0)$ bir sıfırdır ve $ab = 0 \in D$'dir. $a \ne 0$ ise bir sıfırda $y \ne 0$'dır ve $y = 1$ alabiliriz. $ax^2 + x + b = 0$'ı $a$ ile çarpın ve $t = ax$ alın. Denklem $t^2 + t = ab$ olur. Demek ki tip ancak ve ancak $ab \in D$ ise $+$'dır. $t \mapsto t^2 + t$ dönüşümü toplamsaldır ve çekirdeği $\{0, 1\}$'dir, dolayısıyla $D$, $\mathbb{F}_q$'nun indeksi 2 olan bir alt grubudur. 2. madde gereğince $V$'nin tipi ancak ve ancak tek sayıda $i$ için $Q(e_i)Q(f_i) \notin D$ ise $-$'dir. Bu, toplamın $D$'de olmadığı anlamına gelir.
:::

$q = 2$ için taban gerektirmeyen bir kural vardır. @eq:liet-zeros gereğince $Q$, 0 değerini 1'den daha sık alıyorsa tip $+$, değilse $-$'dir.

## Hermitsel formlar

::: theorem thm:liet-hermitian (Sonlu bir cisim üzerinde Hermitsel formlar) {lean="none: not in Mathlib"}
$V$, $\mathbb{F}_{q^2}$ üzerinde, dejenere olmayan bir $B$ Hermitsel formu olan $n$ boyutlu bir uzay olsun.

1. Ortonormal bir taban, yani $i \ne j$ için $B(u_i, u_j) = 0$ ve $B(u_i, u_i) = 1$ olan bir $u_1, \dots, u_n$ tabanı vardır. Demek ki boyutları aynı olan böyle iki uzay izometriktir.
2. $V$, hiperbolik ikilileri olan $\lfloor n/2 \rfloor$ düzlemin ve, $n$ tek sayı ise, $B(u, u) = 1$ olan bir $\langle u \rangle$ doğrusunun ortogonal toplamıdır. Witt indeksi $\lfloor n/2 \rfloor$'dir.
:::

::: proof
1 için önce $B(v, v) \ne 0$ olan bir $v$ buluruz. Bütün $v$'ler için $B(v, v) = 0$ olduğunu varsayalım. O zaman bütün $v, w$'ler için $0 = B(v + w, v + w) = B(v, w) + \overline{B(v, w)}$ olur. $B(v, w) \ne 0$ olan $v, w$ seçin ve $w$'nin yerine katlarını koyun. O zaman $B(v, w)$, $\mathbb{F}_{q^2}$'deki bütün değerleri alır, ama @lem:liet-hyperbolic lemmasının ispatı gereğince $a + \bar a$ her zaman 0 değildir. Bu bir çelişkidir. $B(v, v)$ sayısı $\mathbb{F}_q^\times$'tedir. Norm örten olduğundan $a\bar a = B(v, v)^{-1}$ olan bir $a$ vardır ve $u_1 = av$ için $B(u_1, u_1) = 1$'dir. Şimdi $V = \langle u_1 \rangle \oplus \{u_1\}^\perp$'dir, çünkü her $w$ için $w - B(u_1, w)u_1 \in \{u_1\}^\perp$ olur. $\{u_1\}^\perp$ üzerindeki form dejenere değildir ve tümevarımla devam ederiz.

2 için $n \ge 2$ olsun ve $c\bar c = -1$ olan bir $c$ seçin. O zaman $B(u_1 + cu_2, u_1 + cu_2) = 1 + \bar cc = 0$ olur. Demek ki $V$'nin izotrop bir vektörü vardır ve @lem:liet-hyperbolic gereğince bir hiperbolik ikili ayrılır. Boyut 0 ya da 1 olana kadar devam ederiz. Aynı lemma gereğince indeks en çok $n/2$'dir.
:::

İki olguyu yeniden kullanacağız. $a \mapsto a + \bar a$ dönüşümü $\mathbb{F}_q$'daki her değeri tam olarak $q$ kez alır. $a \mapsto a\bar a$ dönüşümü $\mathbb{F}_q^\times$'teki her değeri tam olarak $q + 1$ kez alır.

::: check chk:liet-forms
1. $x^2 + y^2$ formunun tipi $\mathbb{F}_5$ üzerinde nedir, $\mathbb{F}_7$ üzerinde nedir?
2. $x_1y_1 + x_2^2 + x_2y_2 + y_2^2$'nin $\mathbb{F}_2^4$ üzerinde kaç sıfırı vardır? Bu formun Witt indeksi nedir?
3. $\mathbb{F}_3$ üzerindeki $x_1^2 + x_2^2 + x_3^2 + x_4^2$ formu iki anizotrop düzlemin toplamıdır. Tipi nedir?
:::
