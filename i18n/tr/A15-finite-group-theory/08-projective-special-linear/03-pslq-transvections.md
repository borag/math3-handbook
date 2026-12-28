---
title: "Transveksiyonlar"
source: content/A15-finite-group-theory/08-projective-special-linear/03-pslq-transvections.md
source_hash: "6ebae739"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Satır işlemleri bir matrisi basit bir biçime getirir ve her işlem, basit bir matrisle çarpmadır. Satırların yerini değiştirmeden ve ölçeklemeden, tek bir tür matris yeter.

::: definition def:pslq-transvection (Transveksiyon) {lean="none: Mathlib has Matrix.transvection for the matrices 1 + cE_ij only"}
$a \in V$ sıfırdan farklı bir vektör ve $f \colon V \to \mathbb{F}_q$, $f(a) = 0$ olan, sıfırdan farklı bir doğrusal form olsun. Şu doğrusal dönüşüme
$$
t_{a,f}(v) = v + f(v)a
$$ {#eq:pslq-transvection}
*merkezi* $\langle a \rangle$ ve *ekseni* $\ker f$ olan bir **transveksiyon** (transvection) denir.
:::

Bir transveksiyon, $n - 1$ boyutlu bir alt uzay olan ekseninin her vektörünü sabit bırakır. Öteki vektörleri $a$'ya paralel olarak hareket ettirir, bkz. @fig:pslq-transvection. $i \ne j$ için $u_{ij}(c) = 1 + cE_{ij}$ olsun. $c \ne 0$ için bu bir transveksiyondur: merkez $\langle e_i \rangle$'dir ve $f(v) = cv_j$'dir. A1'de bu, [[elementary-matrix|elemanter matris]] türlerinden biriydi.

Tanımdan iki kural çıkar. $f(a) = g(a) = 0$ ise
$$
t_{a,f}\,t_{a,g} = t_{a,f+g}, \qquad\text{ve}\qquad h\,t_{a,f}\,h^{-1} = t_{ha,\,f \circ h^{-1}} \quad\text{şunlar için: } h \in \mathrm{GL}_n(q) ,
$$ {#eq:pslq-rules}
burada $t_{a,0} = 1$'dir. Birinci kural için $f(v + g(v)a) = f(v)$'yi kullanın. İkincisi için sol yanı $v$'ye uygulayın: $h(h^{-1}v + f(h^{-1}v)a)$ elde ederiz.

Birinci kural gereğince, merkezi sabit olan transveksiyonlar 1 ile birlikte değişmeli bir grup oluşturur. $t_{a,f}^k = t_{a,kf}$ olduğundan bu grubun elemanlarının mertebesi 1 ya da $p$'dir.

::: figure fig:pslq-transvection {fig=a15-pslq-transvection width=0.72}
$\mathbb{F}_5$ üzerindeki düzlemin $u_{12}(1)$ transveksiyonu. $y$ yüksekliğindeki bir sıra, 5 modülünde $y$ adım sağa kayar. $y = 0$ sırası eksendir ve burada aynı zamanda merkezdir.
:::

## Üretme

::: theorem thm:pslq-generate (Transveksiyonlar üretir) {lean="none: Mathlib has the decomposition with a diagonal factor, and the tie is not made yet"}
$n \ge 2$ olsun. $\mathrm{SL}_n(q)$ grubunun her elemanı $u_{ij}(c)$ matrislerinin bir çarpımıdır.
:::

::: proof
*İspatın planı.* Soldan $u_{ij}(c)$ ile çarpma, $j$ numaralı satırın $c$ katını $i$ numaralı satıra ekler. Determinantı 1 olan bir $g$ matrisini böyle adımlarla 1 matrisine getiriyoruz. O zaman $u_k \cdots u_2u_1g = 1$'dir, dolayısıyla $g = u_1^{-1}u_2^{-1} \cdots u_k^{-1}$ ve $u_{ij}(c)^{-1} = u_{ij}(-c)$ olur.

*Adım 1: birinci sütun.* $r_1, \dots, r_n$ birinci sütunun elemanları olsun. Hepsi 0 değildir. $r_1 = 1$ olmasını istiyoruz. $r_1 \ne 1$ ise ve bütün $i \ge 2$ için $r_i = 0$ ise $r_1 \ne 0$'dır ve 1. satırı 2. satıra ekleriz. Demek ki bir $i \ge 2$ için $r_i \ne 0$ olduğunu varsayabiliriz. Şimdi $i$ numaralı satırın $(1 - r_1)/r_i$ katını 1. satıra ekleyin. $r_1$ elemanı 1 olur. Sonra, sütunun öteki bütün elemanları 0 olacak biçimde, öteki satırlardan 1. satırın katlarını çıkarın.

*Adım 2: öteki sütunlar.* $2, \dots, n$ numaralı satırlar ve sütunlar, determinantı 1 ve boyutu $n - 1$ olan bir matris oluşturur. Adım 1'i bu matrisle tekrarlayın. Birinci sütun olduğu gibi kalır, çünkü $2, \dots, n$ numaralı satırlardaki elemanları 0'dır. Sonunda boyutu 1 ve determinantı 1 olan bir matris elde ederiz, dolayısıyla elemanı 1'dir. Demek ki $g$, köşegeninde birler olan bir üst üçgensel matris olmuştur.

*Adım 3: köşegenin üstü.* Son sütun $e_n$ olacak biçimde, $n$ numaralı satırın katlarını onun üstündeki satırlardan çıkarın. Aynısını $n - 1$ numaralı satırla yapın ve böyle sürdürün. Sonuç 1'dir.
:::

::: example ex:pslq-product (Beş elemanlı cisim üzerinde bir matris)
Şunu alın:
$$
g = \begin{pmatrix} 3 & 1 & 2 \\ 1 & 0 & 4 \\ 0 & 1 & 4 \end{pmatrix} \in \mathrm{SL}_3(5) .
$$
$r_1 = 3$ elemanı 1 olmalıdır ve $r_2 = 1$'dir. Bu yüzden 2. satırın $1 - 3 = 3$ katını 1. satıra ekliyor, sonra 1. satırı 2. satırdan çıkarıyoruz. Bu şunları verir:
$$
\begin{pmatrix} 1 & 1 & 4 \\ 1 & 0 & 4 \\ 0 & 1 & 4 \end{pmatrix}, \qquad \begin{pmatrix} 1 & 1 & 4 \\ 0 & 4 & 0 \\ 0 & 1 & 4 \end{pmatrix} .
$$
Küçük matriste 3. satırın $1 - 4 = 2$ katını 2. satıra ekliyor, sonra 2. satırı 3. satırdan çıkarıyoruz. Şunu elde ederiz:
$$
\begin{pmatrix} 1 & 1 & 4 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{pmatrix} .
$$
Adım 3 için üç adım daha gerekir. Ters adımlar doğru sırayla alınırsa
$$
g = u_{12}(2)\, u_{21}(1)\, u_{23}(3)\, u_{32}(1)\, u_{13}(4)\, u_{23}(3)\, u_{12}(1) .
$$
:::

## Mükemmel gruplar

$[x, y] = xyx^{-1}y^{-1}$ olduğunu ve komütatörlerinin ürettiği bir gruba [[perfect-group|mükemmel grup]] dendiğini hatırlayın.

::: theorem thm:pslq-perfect (Özel doğrusal grup mükemmeldir) {lean="none: not in Mathlib in this generality"}
1. $n \ge 3$ ise herhangi iki transveksiyon $\mathrm{SL}_n(q)$ grubunda eşleniktir.
2. $n \ge 3$ ise ya da $n = 2$ ve $q \ge 4$ ise $\mathrm{SL}_n(q)$ mükemmeldir, $\mathrm{PSL}_n(q)$ de öyledir.
3. $\mathrm{SL}_2(2)$ ve $\mathrm{SL}_2(3)$ grupları mükemmel değildir.
:::

::: proof
*İspatın planı.* 1. madde için, verilen bir transveksiyonun matrisinin $u_{12}(1)$ olduğu bir taban buluyoruz. 2. madde için, @thm:pslq-generate gereğince her $u_{ij}(c)$'yi bir komütatör olarak yazmak yeter.

*Madde 1.* $t = t_{a,f}$ olsun ve $b_1 = a$ alın. $f(b_2) = 1$ olan bir $b_2$ seçin. $f(a) = 0$ olduğundan $b_3, \dots, b_n$'yi, $b_1, b_3, \dots, b_n$ vektörleri $\ker f$'nin bir tabanı olacak biçimde seçebiliriz. O zaman $b_1, \dots, b_n$, $V$'nin bir tabanıdır. $h$, sütunları bunlar olan matris olsun. Bir $c \ne 0$ determinantı vardır. $n \ge 3$ olduğundan $b_3$'ün yerine $c^{-1}b_3$ koyabiliriz. Bu, yukarıdaki özellikleri değiştirmez ve artık $\det h = 1$'dir. $tb_2 = b_2 + b_1$'dir ve $t$ öteki $b_i$'leri sabit bırakır. Demek ki $h^{-1}th = u_{12}(1)$'dir.

*Madde 2, $n \ge 3$.* $i, j, k$ farklı olsun. $E_{ij}E_{jk} = E_{ik}$ ve $E_{jk}E_{ij} = E_{ik}E_{ij} = E_{ik}E_{jk} = 0$ eşitliklerinden $u_{ij}(c)u_{jk}(1) = u_{ik}(c)u_{jk}(1)u_{ij}(c)$ elde ederiz. Demek ki
$$
[u_{ij}(c), u_{jk}(1)] = u_{ik}(c) .
$$ {#eq:pslq-commutator-three}
$n \ge 3$ olduğundan, verilen $i \ne k$ için üçüncü bir $j$ indisi vardır. Bu, her $q$ için geçerlidir.

*Madde 2, $n = 2$.* $s \in \mathbb{F}_q^\times$ için $h(s)$, elemanları $s$ ve $s^{-1}$ olan köşegen matris olsun. O zaman $h(s)u_{12}(c)h(s)^{-1} = u_{12}(s^2c)$'dir, dolayısıyla
$$
[h(s), u_{12}(c)] = u_{12}\bigl((s^2 - 1)c\bigr) .
$$ {#eq:pslq-commutator-two}
$s^2 = 1$ denkleminin en çok iki çözümü vardır. $q \ge 4$ ise $\mathbb{F}_q^\times$'te en az üç eleman vardır, dolayısıyla $s^2 \ne 1$ olan bir $s$ seçebiliriz. $c$ bütün $\mathbb{F}_q$'yu dolaşırken $(s^2 - 1)c$ de dolaşır. Demek ki her $u_{12}(c)$ bir komütatördür. $s$'nin yerine $s^{-1}$ ile aynısı $u_{21}(c)$ için de geçerlidir. Mükemmel bir grubun bir bölüm grubu mükemmeldir, dolayısıyla $\mathrm{PSL}_n(q)$ üzerine ifade buradan çıkar.

*Madde 3.* $\mathrm{PSL}_2(2)$ ve $\mathrm{PSL}_2(3)$ gruplarının mertebeleri 6 ve 12'dir ve bu gruplar 3 ve 4 nokta üzerinde sadık olarak etki eder. Demek ki ikisi de $S_4$'ün alt gruplarına izomorftur. @thm:solv-sn ve @thm:solv-closure gereğince çözülebilirdirler. 1'den farklı çözülebilir bir grup mükemmel değildir. Demek ki bunlar mükemmel değildir ve aynısı, bölüm grupları bunlar olan $\mathrm{SL}_2(2)$ ve $\mathrm{SL}_2(3)$ için de geçerlidir.
:::

1\. maddede $n \ge 3$ koşulu $b_3$ vektörü için gerekliydi. $n = 2$ ise ve $q$ tek sayı ise $\mathrm{SL}_2(q)$ grubunda iki transveksiyon sınıfı vardır (@exr:pslq-transvection-classes).

::: check chk:pslq-transvections
1. $\mathrm{SL}_2(5)$'te izi 2 olan ve 1'den farklı her matris bir transveksiyon mudur?
2. $\mathbb{F}_5$ üzerinde, elemanları $2$ ve $3$ olan köşegen matrisi dört $u_{12}(c)$, $u_{21}(c)$ matrisinin çarpımı olarak yazın.
3. $n = 2$ ve $q = 3$ için 2. maddenin ispatının hangi adımı geçerli değildir?
:::
