---
title: Çözümler
source: content/A6-modules/04-pid-modules-at-work/solutions.md
source_hash: "e512fa7f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:pidm-by-hand
1. $\operatorname{diag}(2, 12)$; $P = \begin{pmatrix} 1 & 1 \\ 3 & 2 \end{pmatrix}$ ve $Q = \begin{pmatrix} -1 & 3 \\ 1 & -2 \end{pmatrix}$ ile. İkisinin de determinantı $-1$'dir ve $P \operatorname{diag}(4, 6) Q = \operatorname{diag}(2, 12)$.
2. Elemanların en büyük ortak böleni $\Delta_1 = 2$'dir. $2 \times 2$ minörler $4$, $8$ ve $8$'dir, bu yüzden $\Delta_2 = 4$ ve $d_2 = 4/2 = 2$. Biçim $\begin{pmatrix} 2 & 0 & 0 \\ 0 & 2 & 0 \end{pmatrix}$'dir.
3. Evet. Köşegen elemanlar monik ve $x - 1$, $(x - 1)^2$'yi böler.
:::

::: answer chk:pidm-abelian
1. $e_3 = -e_1 - e_2$ alın. O zaman $6e_3 = 0$ eşitliği $6e_1 + 6e_2 = 0$ verir, yani $2e_2 = 0$, çünkü $6e_1 = 0$ ve $4e_2 = 0$. Bu yüzden grup $\langle e_1, e_2 \mid 2e_1, 2e_2 \rangle = \mathbb{Z}/2 \oplus \mathbb{Z}/2$'dir ve $3 \times 4$ bağıntı matrisinin Smith normal biçimi $\operatorname{diag}(1, 2, 2)$ ve ardından bir sıfır sütunudur.
2. $(16)$, $(2, 8)$, $(4, 4)$, $(2, 2, 4)$ ve $(2, 2, 2, 2)$; $4$'ün her bölüntüsü için bir tane.
3. Mertebesi $2$'yi bölen elemanlar $(\mathbb{Z}/2)^3$ oluşturur, bu yüzden $7$ elemanın mertebesi $2$'dir. Mertebesi $5$ olan elemanlar yalnızca $\mathbb{Z}/30$'da vardır ve bunlardan $4$ tane vardır.
:::

::: answer chk:pidm-hermite
1. $(6, 4) - (4, 6) = (2, -2)$ satırı ve $(4, 6) - 2(2, -2) = (0, 10)$ aynı alt grubu üretir. $-2$'yi $10$ modülünde indirgeyin: $\begin{pmatrix} 2 & 8 \\ 0 & 10 \end{pmatrix}$.
2. Evet. $(3, 4) - 3(1, 2) = (0, -2)$ ve $(1, 2) + (0, -2) = (1, 0)$, bu yüzden iki çiftin de Hermite biçimi $\begin{pmatrix} 1 & 0 \\ 0 & 2 \end{pmatrix}$'dir.
3. $2$'ye bölün: $2x + 3y = 5$; çözüm $(1, 1)$ ve çekirdek $(3, -2)$ ile gerilir. Yani $x = 1 + 3t$, $y = 1 - 2t$, $t \in \mathbb{Z}$.
:::

::: answer chk:pidm-critical
1. $1, 2, 3$ köşeleri bir sırada ve $q = 3$ iken $L_q = \begin{pmatrix} 1 & -1 \\ -1 & 2 \end{pmatrix}$ matrisinin determinantı $1$'dir, bu yüzden $K = 0$.
2. $L_q = \begin{pmatrix} 2 & -1 \\ -1 & 2 \end{pmatrix}$ ve determinantı $3$'tür. İki köşenin de derecesi $2$'dir, bu yüzden kararlı konfigürasyonlar $(0, 0)$, $(1, 0)$, $(0, 1)$ ve $(1, 1)$'dir. Test $(1, 1)$ ekler. $(1, 1)$'den $(2, 2)$, sonra $(0, 3)$, sonra $(1, 1)$ elde ederiz ve her köşe bir kez ateşlenir. $(0, 1)$'den $(1, 2)$, $(2, 0)$, $(0, 1)$ elde ederiz. $(1, 0)$ durumu aynıdır ve $(0, 0)$, kararlı olan $(1, 1)$'i verir. Yani $3$ tanesi kalıcıdır, çünkü $|K(K_3)| = 3$.
3. $v$'yi ateşlemek $c$'yi $-Le_v$ kadar değiştirir. Bu yüzden bütün köşeleri ateşlemek onu $-L\mathbf{1} = 0$ kadar değiştirir, çünkü $L$'nin her satırının toplamı $0$'dır.
:::

::: answer chk:pidm-canonical
1. $xI - J_2(5) = \begin{pmatrix} x - 5 & -1 \\ 0 & x - 5 \end{pmatrix}$ matrisi için $\Delta_1 = 1$ ve $\Delta_2 = (x - 5)^2$ olur, bu yüzden biçimi $\operatorname{diag}(1, (x - 5)^2)$'dir. $xI - 5I = \operatorname{diag}(x - 5, x - 5)$ matrisi Smith biçimindedir. Biçimler farklıdır, bu yüzden matrisler benzer değildir.
2. Rasyonel biçim $C(x) \oplus C(x^2) = (0) \oplus \begin{pmatrix} 0 & 0 \\ 1 & 0 \end{pmatrix}$'dir ve Jordan biçimi $J_1(0) \oplus J_2(0)$'dır.
3. Hayır. Değişmez çarpanlar sırayla birbirini bölmelidir ve $x - 1$, $(x - 2)^2$'yi bölmez.
:::

::: answer chk:pidm-recurrences
1. $x^2 - 6x + 9 = (x - 3)^2$, bu yüzden $a_n = (c_0 + c_1n)3^n$. O zaman $c_0 = 1$ ve $3(1 + c_1) = 6$, yani $a_n = (1 + n)3^n$.
2. Denklem $(D - 1)^3g = 0$'dır ve tabanı $e^t$, $te^t$, $t^2e^t$'dir.
3. $e^t$ ile $te^t$'nin bileşimleri.
:::

::: answer chk:pidm-beyond
1. $r = xy + y^2$ ve $s = -x^2$.
2. Hayır ve evet. $(2, x)$'in bir üreteci $2$'yi ve $x$'i böler, yani $\pm 1$ olur. Ama $(2, x)$'in her elemanının sabit terimi çifttir. Bu yüzden ideal esas değildir ve @prop:pidm-xy-not-free ispatı $\mathbb{Z}[x]$ bölgesinde işler.
3. Sıfırdan farklı $a = p/2^m$ ve $b = r/2^n$ için $2^mr \cdot a = pr = 2^np \cdot b \neq 0$. Yani sıfırdan farklı iki alt grup kesişir ve $\mathbb{Z}[\tfrac12]$ ayrışmazdır. Devirli değildir, çünkü $\mathbb{Z}c$, $c/2$'yi içermez.
:::

## Alıştırmalar

::: solution exr:pidm-smith-three
Sütun $1$'in iki katını sütun $2$'den ve $3$'ten çıkarın, sonra satır $1$'in $3$ katını satır $2$'ye ekleyin ve satır $1$'in $5$ katını satır $3$'ten çıkarın. Bu, $(2) \oplus \begin{pmatrix} 18 & 24 \\ -24 & -36 \end{pmatrix}$ verir. Blokta sütun $1$'i sütun $2$'den çıkarın ve sütunların yerini değiştirin: $\begin{pmatrix} 6 & 18 \\ -12 & -24 \end{pmatrix}$. Sütun $1$'in $3$ katını sütun $2$'den çıkarın ve satır $1$'in iki katını satır $2$'ye ekleyin: $\operatorname{diag}(6, 12)$. Yani biçim $\operatorname{diag}(2, 6, 12)$'dir. Minörler: bütün elemanlar çifttir ve $2$ bulunur, bu yüzden $\Delta_1 = 2$; $2 \times 2$ minörlerin en büyük ortak böleni $\Delta_2 = 12 = 2 \cdot 6$'dır; ve $|\det| = 144 = 2 \cdot 6 \cdot 12$. Grup $\mathbb{Z}/2 \oplus \mathbb{Z}/6 \oplus \mathbb{Z}/12$'dir ve mertebesi $144$'tür.
:::

::: solution exr:pidm-order-72
1. $72 = 2^3 \cdot 3^2$. $2$'nin üssünün $3$, $2 + 1$, $1 + 1 + 1$ bölüntüleri ile $3$'ün üssünün $2$, $1 + 1$ bölüntüleri $(72)$, $(2, 36)$, $(2, 2, 18)$, $(3, 24)$, $(6, 12)$, $(2, 6, 6)$ verir.
2. $\mathbb{Z}/4 \oplus \mathbb{Z}/18 \cong \mathbb{Z}/4 \oplus \mathbb{Z}/2 \oplus \mathbb{Z}/9$ olur ve bu $(2, 36)$'dır. $\mathbb{Z}/6 \oplus \mathbb{Z}/12$ grubu $(6, 12)$'dir.
3. $s$ tane çift değişmez çarpanı olan bir grubun $2^s - 1$ tane mertebesi $2$ olan elemanı vardır. $3$'e bölünen $t$ çarpanı olan bir grubun ise $3^t - 1$ tane mertebesi $3$ olan elemanı vardır. Madde 1'deki sırayla mertebesi $2$ olanların sayıları $1, 3, 7, 1, 3, 7$, mertebesi $3$ olanların sayıları $2, 2, 2, 8, 8, 8$'dir.
:::

::: solution exr:pidm-relations-two
Her bağıntı için bir sütun olan $\begin{pmatrix} 2 & 6 \\ 4 & 2 \end{pmatrix}$ bağıntı matrisi için $\Delta_1 = 2$ ve $|\det| = 20$ olur, bu yüzden biçimi $\operatorname{diag}(2, 10)$'dur ve grup $\mathbb{Z}/2 \oplus \mathbb{Z}/10$'dur.
:::

::: solution exr:pidm-hermite-two
Satır $2$ eksi satır $1$, $(1, -1, -3)$'tür ve satır $1$ eksi bunun $3$ katı $(0, 9, 18)$'dir. Pivotun üstündeki elemanı $[0, 9)$ aralığına getirmek için $(0, 9, 18)$'i $(1, -1, -3)$'e ekleyin: $H = \begin{pmatrix} 1 & 8 & 15 \\ 0 & 9 & 18 \end{pmatrix}$. Eğer $(1, 2, 3) = a(1, 8, 15) + b(0, 9, 18)$ ise $a = 1$ ve $9b = -6$ olur ve bunun tam sayı çözümü yoktur. Yani $(1, 2, 3)$ alt grupta değildir.
:::

::: solution exr:pidm-cycle-four
1. $1, 2, 3$ köşelerinin derecesi $2$'dir, bu yüzden kararlı konfigürasyonlar $\{0, 1\}^3$ içindeki sekiz vektördür.
2. Test $\beta = (1, 0, 1)$ ekler. $(0, 1, 1)$'den: $(1, 1, 2)$; köşe $3$ ateşlenir, $(1, 2, 0)$; köşe $2$ ateşlenir, $(2, 0, 1)$; köşe $1$ ateşlenir, $(0, 1, 1)$. Her köşe bir kez ateşlendi, bu yüzden $(0, 1, 1)$ kalıcıdır. $(1, 0, 0)$'dan: $(2, 0, 1)$, sonra $(0, 1, 1)$ ve $2, 3$ köşeleri hiç ateşlenmez. $(0, 1, 0)$'dan: kararlı olan $(1, 1, 1)$. Bu son ikisi kalıcı değildir.
3. Aynı biçimde $(1, 1, 1)$, $(0, 1, 1)$, $(1, 0, 1)$, $(1, 1, 0)$ kalıcıdır ve iki ya da üç boş köşesi olan konfigürasyonlar kalıcı değildir.
:::

::: solution exr:pidm-integer-solutions
$6 + 10 - 15 = 1$, bu yüzden $(7, 7, -7)$ bir çözümdür. $6a + 10b + 15c = 0$ ise $5 \mid 6a$, yani $a = 5s$. O zaman $6s + 2b + 3c = 0$, bu yüzden $c$ çifttir, $c = -2t$ ve $b = 3t - 3s$. Yani $(a, b, c) = s(5, -3, 0) + t(0, 3, -2)$ ve buradaki $s, t$ tek türlü belirlidir, dolayısıyla bu iki vektör bir tabandır. Çözümler $s, t \in \mathbb{Z}$ için $(7, 7, -7) + s(5, -3, 0) + t(0, 3, -2)$'dir.
:::

::: solution exr:pidm-square-diagonal
1. Dereceler $3, 2, 3, 2$'dir ve $L_4 = \begin{pmatrix} 3 & -1 & -1 \\ -1 & 2 & -1 \\ -1 & -1 & 3 \end{pmatrix}$.
2. Satır $1$ ile satır $2$'nin yerini değiştirin, yeni satır $1$'in $3$ katını satır $2$'ye ekleyin, satır $3$'ten ise yeni satır $1$'in kendisini çıkarın, sonra satır $1$'i sütunlarla temizleyin. Bu, $(-1) \oplus \begin{pmatrix} 5 & -4 \\ -3 & 4 \end{pmatrix}$ verir. Blokta satır $2$'yi satır $1$'e ekleyin: $\begin{pmatrix} 2 & 0 \\ -3 & 4 \end{pmatrix}$, sonra satır $1$'i satır $2$'ye ekleyin: $\begin{pmatrix} 2 & 0 \\ -1 & 4 \end{pmatrix}$. Satırların yerini değiştirin, satır $1$'in iki katını satır $2$'ye ve sütun $1$'in $4$ katını sütun $2$'ye ekleyin: $\operatorname{diag}(-1, 8)$. İşaretler düzeltilince biçim $\operatorname{diag}(1, 1, 8)$'dir, yani $K(G) \cong \mathbb{Z}/8$.
3. $3 \cdot 2 \cdot 3 = 18$ kararlı konfigürasyon vardır. Test $\beta = (1, 0, 1)$ ekler ve kalıcı olanlar $(0, 1, 2)$, $(1, 0, 2)$, $(1, 1, 2)$, $(2, 0, 1)$, $(2, 0, 2)$, $(2, 1, 0)$, $(2, 1, 1)$, $(2, 1, 2)$'dir. `examples/A6/pidwork` testleri bunları sayar.
:::

::: solution exr:pidm-jordan-four
1. Karakteristik polinom $(x - 2)^2(x - 3)^2$ çarpımıdır ve minimal polinom son çarpan olan $(x - 2)(x - 3)^2$'dir.
2. Rasyonel biçim $C(x - 2) \oplus C(x^3 - 8x^2 + 21x - 18)$'dir. Elemanter bölenler $x - 2$, $x - 2$, $(x - 3)^2$'dir, bu yüzden Jordan biçimi $J_1(2) \oplus J_1(2) \oplus J_2(3)$'tür.
3. $A - 2I$, iki $J_1(2)$ bloğunda $0$'dır ve $J_2(3)$'te tersinirdir, bu yüzden rankı $2$'dir. $A - 3I$, $2$'ye ait bloklarda tersinirdir ve $J_2(3)$'te rankı $1$'dir, bu yüzden rankı $3$'tür.
:::

::: solution exr:pidm-repeated-root
$f = x^3 + x^2 - x - 1 = (x - 1)(x + 1)^2$. @thm:pidm-recurrence gereğince $a_n = c_0 + (c_1 + c_2n)(-1)^n$. Başlangıç değerleri $c_0 + c_1 = 1$, $c_0 - c_1 - c_2 = 0$, $c_0 + c_1 + 2c_2 = 3$ verir, bu yüzden $c_2 = 1$, $c_0 = 1$, $c_1 = 0$ ve $a_n = 1 + n(-1)^n$: $1, 0, 3, -2, 5, \dots$ Kural $a_3 = -3 + 0 + 1 = -2$ verir.
:::

::: solution exr:pidm-system-ode
1. $\chi_A = x^2 - 4x + 4 = (x - 2)^2$ ve $A - 2I = \begin{pmatrix} -1 & 1 \\ -1 & 1 \end{pmatrix} \neq 0$, bu yüzden Jordan biçimi $J_2(2)$'dir.
2. $m_A = (x - 2)^2$, bu yüzden koordinatlar $e^{2t}$ ile $te^{2t}$'nin bileşimleridir.
3. $(A - 2I)^2 = 0$ olduğu için $e^{tA} = e^{2t}(I + t(A - 2I))$. Yani $x(t) = e^{2t}(1 - t, -t)$. Kontrol: $x' = e^{2t}(1 - 2t, -1 - 2t)$ ve $Ax = e^{2t}\bigl((1 - t) - t, -(1 - t) - 3t\bigr)$, ikisi aynıdır.
:::

::: solution exr:pidm-compute
Program, $n = 3, \dots, 12$ için şu değişmez çarpanları verir: $(4, 4)$, $(3, 15)$, $(11, 11)$, $(8, 40)$, $(29, 29)$, $(21, 105)$, $(76, 76)$, $(55, 275)$, $(199, 199)$, $(144, 720)$. Tek $n$ için bunlar $L_n, L_n$, çift $n$ için $F_n, 5F_n$'dir. Yani tek $n$ için $K(W_n) \cong (\mathbb{Z}/L_n)^2$, çift $n$ için $\mathbb{Z}/F_n \oplus \mathbb{Z}/5F_n$'dir ve iki durumda da mertebe $L_{2n} - 2$'dir. Biggs bunu bütün $n$ için ispatladı [@biggs1999].
:::

::: solution exr:pidm-lean
$m = 2$ ve $n = 3$ ile `ZMod.chineseRemainder` uygulayın. Lean `2 * 3` ifadesini `6`'ya indirger ve `decide`, $2$ ile $3$'ün aralarında asal olduğunu ispatlar.

```lean
example : ZMod 6 ≃+* ZMod 2 × ZMod 3 :=
  ZMod.chineseRemainder (m := 2) (n := 3) (by decide)
```
:::

::: solution exr:pidm-hermite-count
1. İndeksi $N$ olan bir $\Lambda$ alt grubu rankı $3$ olan serbest bir modüldür (@thm:snf-submodule-free) ve bir tabanın matrisi için $|\det| = N$'dir (@prop:fab-index-det). @thm:pidm-hermite gereğince $\Lambda$'nın bütün bu matrislerinin tek bir Hermite biçimi $H$ vardır ve $\Lambda$ onun satırlarıyla üretilir. Burada $H$ üst üçgendir ve köşegeni $d_1, d_2, d_3$ pozitiftir, bu yüzden $\det H = d_1d_2d_3 = N$.
2. $d_j$ pivotunun üstünde $j - 1$ eleman vardır ve her biri $[0, d_j)$ aralığındadır. $N = p$ için $(p, 1, 1)$, $(1, p, 1)$, $(1, 1, p)$ köşegenleri sırasıyla $1$, $p$ ve $p^2$ matris verir.
3. Bunlar $\{x : x_1 \text{ çift}\}$ ve $\{x : x_3 \equiv ax_1 + bx_2 \pmod 2\}$ ile $\{x : x_2 \equiv ax_1 \pmod 2\}$ biçimindeki altı alt gruptur; her $(a, b)$ ve her $a$ için bir tane. Birlikte, $\mathbb{Z}^3 \to \mathbb{Z}/2$ biçimindeki sıfırdan farklı yedi dönüşümün çekirdekleridir.
:::

::: solution exr:pidm-local-global
Bir tam sayı çözümü her $N$ modülünde bir çözümdür. Tersine, $D = PAQ$ Smith biçimi ve $c = Pb$ olsun. $P$ ve $Q$, $N$ modülünde tersinir olduğu için $Ax \equiv b$ denkleminin ancak ve ancak $Dy \equiv c$ denkleminin çözümü varsa $N$ modülünde çözümü vardır. $Ax = b$ denkleminin tam sayı çözümü yoksa @thm:pidm-integer-systems, $d_i \nmid c_i$ olan bir $i \leq r$ ya da $c_i \neq 0$ olan bir $i > r$ verir. Birinci durumda $N = d_i$ modülünde satır $i$, $0 \equiv c_i$ der ve bu sağlanmaz. İkinci durumda $N = |c_i| + 1$ alın, satır $i$ yine $0 \equiv c_i$ der ve bu da sağlanmaz. $2x = 1$ denkleminin rasyonel çözümü $\tfrac12$'dir, tam sayı çözümü yoktur ve $2$ modülünde da çözümü yoktur.
:::

::: solution exr:pidm-critical-tree
1. $L_q$'nun $u$ satırında $u$ yerinde $1$ vardır ve $w \neq q$ ise $w$ yerinde $-1$ vardır. $w = q$ ise $u$ satırı ve sütunu zaten $(1)$ ve sıfırlardır. $w \neq q$ ise sütun $u$'yu sütun $w$'ya, sonra satır $u$'yu satır $w$'ya ekleyin. $u$ satırı ve sütunu $(1)$ ve sıfırlar olur ve $(w, w)$ elemanı, $w$'nun $T - u$ içindeki derecesi olan $\deg w - 1$ olur. Geri kalanı $L_q(T - u)$'dur.
2. Köşe sayısı üzerinden tümevarımla, $L_q(T)$'nin Smith biçimi $I$'dır: bir ayrıtlı ağaç için $L_q = (1)$. Yani $K(T) = 0$ ve @thm:pidm-recurrent-group gereğince $T$'nin tek bir kalıcı konfigürasyonu vardır. $m_v = \deg v - 1$ olan $m$ konfigürasyonu kalıcıdır. $\beta$ eklendikten sonra köşeler, $q$'nun komşularından başlayarak $q$'ya uzaklıklarına göre sırayla ateşlenir. Gerçekten de her köşe $q$'ya daha yakın komşusundan bir çip alır ve sonra $\deg v$ çipi olur. Her köşe bir kez ateşlenir.
:::

::: solution exr:pidm-recurrence-module
1. $(x^j \cdot u)_i = u_{i+j}$. $i, j < d$ için bu, $i + j < d - 1$ iken $0$ ve $i + j = d - 1$ iken $1$'dir. Yani $u, x \cdot u, \dots, x^{d-1} \cdot u$ dizilerinin ilk $d$ teriminin $d \times d$ matrisinin ters köşegeninde $1$, üstünde $0$ vardır; determinantı $\pm 1$'dir ve tersinirdir. $S_f$ içindeki bir dizi ilk $d$ terimiyle belirlenir, bu yüzden bu $d$ vektör bir tabandır.
2. $g \mapsto g \cdot u$ dönüşümü $k[x]$-doğrusaldır ve madde 1 gereğince $S_f$ üzerine örtendir. $u \in S_f$ olduğu için $f$'yi sıfırlar, bu yüzden $k[x]/(f)$ üzerinden geçer. İki uzayın da boyutu $d$'dir, bu yüzden $k[x]/(f) \to S_f$ dönüşümü bir izomorfizmadır.
3. $k[x]/(f)$'nin sıfırlayanı $(f)$'dir.
:::

::: solution exr:pidm-hermite1851
1. @exr:pidm-hermite-count içindeki gibi, indeksi $N$ olan alt gruplar, köşegeni $d_1, \dots, d_n$ ve $d_1 \cdots d_n = N$ olan $n \times n$ Hermite biçimleriyle eşleşir. Sütun $j$'de pivotun üstünde $j - 1$ serbest eleman vardır ve her biri $d_j$ farklı değer alabilir. Yani $(d_1, \dots, d_n)$ köşegeni $d_2 d_3^2 \cdots d_n^{n-1}$ biçim verir.
2. $n = 2$ için toplam $\sum_{d_1d_2 = N} d_2 = \sigma(N)$'dir.
3. Çarpımı $p^2$ olan köşegenler $(p^2, 1, 1)$, $(1, p^2, 1)$, $(1, 1, p^2)$, $(p, p, 1)$, $(p, 1, p)$, $(1, p, p)$'dir ve sayıları $1$, $p^2$, $p^4$, $p$, $p^2$, $p \cdot p^2$'dir. Toplam $1 + p + 2p^2 + p^3 + p^4$'tür ve $1 + 2 + 8 + 8 + 16 = 35$.
:::

::: solution exr:pidm-sandpile
1. $v$ köşesi $\deg v$ çip kaybeder ve $q$ dışındaki her komşusundan bir çip alır, yani $\deg v - \beta_v$ çip. Böylece $c$, $c - \beta$ olur. $c$ kalıcıysa $c + \beta$'nın kararlılaştırılması her köşeyi bir kez ateşler ve $c + \beta - \beta = c$ ile biter.
2. $v \neq q$ köşesini ateşlemek, $c$'den $L_q$'nun $v$ sütununu çıkarır; $q$'ya gönderilen çip $c$ içinde değildir.
3. $(1, 0, 1)$ konfigürasyonunun tek bir boş köşesi vardır, bu yüzden @exr:pidm-cycle-four gereğince kalıcıdır ve $(1, 0, 1) = L_q(1, 1, 1)$. $\varphi(c) = c_1 + 2c_2 + 3c_3$ dönüşümü $(2, -1, 0)$, $(-1, 2, -1)$, $(0, -1, 2)$ sütunlarını $4$ modülünde sıfırlar ve $(1, 0, 1)$, $(0, 1, 1)$, $(1, 1, 1)$, $(1, 1, 0)$ üzerinde $0, 1, 2, 3$ değerlerini alır.
4. $K_3$ üzerinde $c \mapsto c_1 + 2c_2 \bmod 3$, $L_q$'nun sütunlarını sıfırlar ve @chk:pidm-critical içindeki $(1, 1)$, $(0, 1)$, $(1, 0)$ kalıcı konfigürasyonları üzerinde $0, 2, 1$ değerlerini alır; her yan kümede bir tane.
:::
