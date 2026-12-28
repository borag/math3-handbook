---
title: Yapı teoremi
source: content/A3-groups/08-abelian-groups/04-fab-structure.md
source_hash: "9f8af116"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$G$, $x$ ve $y$ üreteçleri ve şu iki bağıntıyla verilen değişmeli grup olsun:
$$ 2x + 4y = 0, \qquad 6x + 8y = 0 . $$
Yani $G = \mathbb{Z}^2 / L$ olur. Burada $L$, $(2, 4)$ ve $(6, 8)$ tarafından gerilen alt gruptur. Bu hangi gruptur? Cevap okunabilir hâle gelene kadar bağıntıları ve üreteçleri değiştiririz. İkinci bağıntıdan birinci bağıntının 3 katını çıkarın: $-4y = 0$. $x' = x + 2y$ koyun. Böylece birinci bağıntı $2x' = 0$ olur. Bağıntılar artık $2x' = 0$ ve $4y = 0$'dır ve $x'$ ile $y$ hâlâ $G$'yi üretir. Demek ki $G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$. Bunlar, üreteçlere ve bağıntılara uygulanan Smith biçiminin adımlarıdır.

## Bağıntı matrisleri

$G$, $g_1, \dots, g_n$ ile üretilsin ve @prop:fab-quotient-of-zn içindeki gibi $K \leq \mathbb{Z}^n$ bağıntıların alt grubu olsun. @thm:fab-subgroup-free gereğince $K$'nin $k_1, \dots, k_m$ sonlu tabanı vardır. Satırları $k_1, \dots, k_m$ olan $m \times n$ türündeki $A$ matrisi, $G$'nin bir *bağıntı matrisi* olur. Tam sayılardan oluşan $m \times n$ türündeki her $A$ matrisi için satırların gerdiği alt grubu şöyle yazın:
$$ R(A) = \{ aA : a \in \mathbb{Z}^m \} \leq \mathbb{Z}^n $$
O zaman $G \cong \mathbb{Z}^n / R(A)$ olur. Bir bağıntı matrisinin satırları $K$'yi gerdiği sürece, matrisin $K$'nin bir tabanından daha fazla satırı da olabilir.

::: lemma lem:fab-change-presentation (Bağıntıları ve üreteçleri değiştirmek)
$A$, tam sayılardan oluşan $m \times n$ türünde bir matris olsun ve $P$ ile $Q$ unimodüler olsun. O zaman şu izomorfizma vardır:
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}^n / R(PAQ) . $$
:::

::: proof
$PA$'nın satırları, $A$'nın satırlarının tam sayı katsayılı bileşimleridir, bu yüzden $R(PA) \subseteq R(A)$ olur. $A = P^{-1}(PA)$ olduğundan $R(A) \subseteq R(PA)$ de vardır ve ikisi eşittir. $\psi(v) = vQ$ ile tanımlı $\psi \colon \mathbb{Z}^n \to \mathbb{Z}^n$ dönüşümü bir izomorfizmadır ve tersi $v \mapsto v Q^{-1}$'dir. $(aA) Q = a(AQ)$ olduğundan $\psi$, $R(A)$'yı $R(AQ)$ üzerine gönderir. Böylece $\psi$, $\mathbb{Z}^n / R(A) \to \mathbb{Z}^n / R(AQ) = \mathbb{Z}^n / R(PAQ)$ izomorfizmasını indükler.
:::

$A$ üzerindeki bir satır işlemi, bağıntıları aynı alt grubu geren başka bağıntılarla değiştirir. Bir sütun işlemi, üreteçlerin değişmesidir. Örnekte “2. sütundan 1. sütunun 2 katını çıkarın” sütun işlemi, $x' = x + 2y$ yeni üretecine karşılık gelir.

## Teorem

$D = PAQ$, $A$'nın Smith biçimi olsun. Köşegen elemanları $d_1, \dots, d_r$ olsun ve $r = \min(m, n)$ olsun. $D$'nin satırları $d_1 e_1, \dots, d_r e_r$ ve belki sıfır satırlardır, dolayısıyla şu eşitlik vardır:
$$ R(D) = d_1 \mathbb{Z} \times \dots \times d_r \mathbb{Z} \times \{0\} \times \dots \times \{0\} , $$
burada $n > r$ ise $n - r$ tane $\{0\}$ çarpanı vardır. Bir çarpımın, alt grupların çarpımına göre bölüm grubu, bölüm gruplarının çarpımıdır. Yani şu izomorfizma elde edilir:
$$ \mathbb{Z}^n / R(A) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_r \times \mathbb{Z}^{n - r} . $$ {#eq:fab-quotient}
$d_i = 1$ olan çarpan aşikârdır ve atılabilir. $d_i = 0$ olan çarpan ise $\mathbb{Z}/0 = \mathbb{Z}$'dir.

::: theorem thm:fab-structure (Sonlu üreteçli değişmeli gruplar)
Her sonlu üreteçli değişmeli $G$ grubu, bir $s \geq 0$ tam sayısı ve $d_1 \mid d_2 \mid \dots \mid d_t$ olacak biçimde $d_1, \dots, d_t \geq 2$ tam sayıları için şu gruba izomorftur:
$$ \mathbb{Z}^s \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t $$
$s$ sayısı ve $d_1, \dots, d_t$ sayıları $G$ tarafından belirlenir.
:::

::: proof
Varlık. Üreteçleri ve bir $A$ bağıntı matrisini seçin, böylece $G \cong \mathbb{Z}^n / R(A)$ olsun. @thm:fab-smith ve @lem:fab-change-presentation gereğince, $A$'nın Smith biçimi $D$ için $G \cong \mathbb{Z}^n / R(D)$ olur. @eq:fab-quotient denklemi çarpımı verir. $d_i = 1$ olan çarpanları atın ve $\mathbb{Z}$ çarpanlarını, yani hem $d_i = 0$ olanları hem de son $n - r$ tanesini bir araya toplayın. Kalan $d_i \geq 2$ sayıları hâlâ sırayla birbirini böler.

Teklik. Çarpımda burulma alt grubu $\{0\} \times \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$'dir, çünkü bir elemanın mertebesi, ancak ve ancak $\mathbb{Z}^s$ içindeki koordinatı $0$ ise sonludur. Bir izomorfizma burulma elemanlarını burulma elemanlarına gönderir. Bu yüzden $T(G)$, izomorfizma farkıyla $G$ tarafından belirlenir ve $G / T(G) \cong \mathbb{Z}^s$ de öyledir. @thm:fab-rank-invariant gereğince $s$ belirlidir. Sonlu $T(G) \cong \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ grubu, bir sonraki kısımdaki @thm:fab-uniqueness ile $d_i$ sayılarını belirler.
:::

::: lean thm:fab-structure
:::

::: definition def:fab-invariant-factors (Değişmez çarpanlar)
@thm:fab-structure içindeki $d_1, \dots, d_t$ sayıları $G$'nin **değişmez çarpanlar**ıdır (invariant factors) ve $s$, $G$'nin *rank*ıdır.
:::

Serbest bir Abel grubu için rankın iki anlamı örtüşür. Yapı teoreminin sık kullandığımız üç sonucu vardır.

::: corollary cor:fab-torsion-free (Burulmasız gruplar serbesttir)
$G$, rankı $s$ olan sonlu üreteçli bir değişmeli grup olsun.

1. Burulma alt grubu $T(G)$ sonludur ve $G \cong \mathbb{Z}^s \times T(G)$ olur.
2. $G$ burulmasızsa, $G$ rankı $s$ olan serbest bir gruptur.
3. $G$ sonluysa, $s = 0$ olur ve $|G| = d_1 d_2 \cdots d_t$ olur.
:::

::: proof
@thm:fab-structure içindeki gibi $G \cong \mathbb{Z}^s \times H$ yazın, burada $H = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$'dir. Teklik ispatı $T(G) \cong H$ olduğunu gösterir. $H$ sonludur ve bu, 1. maddeyi verir. $G$ burulmasızsa $H$ aşikârdır ve $G \cong \mathbb{Z}^s$ olur. $G$ sonluysa $\mathbb{Z}^s$ sonludur, yani $s = 0$ olur ve $|G| = |H| = d_1 \cdots d_t$ olur.
:::

::: lean cor:fab-torsion-free
:::

İkinci madde, sonlu üreteçli olmayan gruplar için geçerli değildir: $\mathbb{Q}$ burulmasızdır ama serbest değildir (@exr:fab-q-not-free).

## Grubu okumak

::: algorithm alg:fab-structure (Bir bağıntı matrisinin grubu)
Girdi: tam sayılardan oluşan $m \times n$ türünde bir $A$ matrisi. Çıktı: $\mathbb{Z}^n / R(A)$ grubunun $s$ rankı ve değişmez çarpanları.

1. @alg:fab-smith ile $A$'nın Smith biçimi $D$'yi hesaplayın.
2. $s$, $n$ eksi $D$'nin sıfırdan farklı köşegen elemanlarının sayısı olsun.
3. $s$ sayısını ve $D$'nin en az 2 olan köşegen elemanlarını sırayla döndürün.
:::

`smith` paketinin `Structure` fonksiyonu bu adımları izler.

::: example ex:fab-structure (Bağıntılardan gruplar)
1. Kısmın başındaki $(2, 4)$ ve $(6, 8)$ bağıntıları için $A = \begin{pmatrix} 2 & 4 \\ 6 & 8 \end{pmatrix}$ olur. 2. satırdan 1. satırın 3 katını çıkarmak, sonra 2. sütundan 1. sütunun 2 katını çıkarmak, sonra 2. satırı $-1$ ile çarpmak $D = \operatorname{diag}(2, 4)$ verir. Yani $G \cong \mathbb{Z}/2 \times \mathbb{Z}/4$ ve $|G| = 8 = |\det A|$ olur. Sütun işleminde $Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$ vardır. Böylece $(a, b) \mapsto (a, b - 2a)$ dönüşümü ve ardından 2 ve 4 modülünde indirgeme, $\mathbb{Z}^2$'yi $\mathbb{Z}/2 \times \mathbb{Z}/4$ üzerine götüren, çekirdeği $L$ olan bir homomorfizmadır.
2. $\mathbb{Z}^3$ içindeki $(2, 4, 4)$ ve $(-6, 6, 12)$ satırlarının Smith biçiminin köşegeni $2, 6$'dır. Yani $\mathbb{Z}^3 / R(A) \cong \mathbb{Z}/2 \times \mathbb{Z}/6 \times \mathbb{Z}$ olur ve rankı 1'dir.
3. $\mathbb{Z}/6 \times \mathbb{Z}/10 \times \mathbb{Z}/15$ grubunun bağıntı matrisi $\operatorname{diag}(6, 10, 15)$'tir. Bu matris köşegendir ama Smith biçiminde değildir. Elemanlarının $\gcd$'si $1$'dir, $60$, $90$ ve $150$ olan $2 \times 2$ minörlerinin $\gcd$'si $30$'dur ve determinantı $900$'dür. Yani Smith biçimi $\operatorname{diag}(1, 30, 30)$'dur ve grup $\mathbb{Z}/30 \times \mathbb{Z}/30$'dur.
:::

## Bir alt kafesin indeksi

::: proposition prop:fab-index-det (İndeks determinanttır)
$A$, tam sayılardan oluşan $n \times n$ türünde bir matris olsun. $\det A \neq 0$ ise $\mathbb{Z}^n / R(A)$ sonludur ve mertebesi $|\det A|$'dır. $\det A = 0$ ise sonsuzdur.
:::

::: proof
$D = PAQ$ Smith biçimi olsun. O zaman $\det D = \det P \det A \det Q = \pm \det A$ olur. $\det A \neq 0$ ise bütün $d_i$ pozitiftir ve @eq:fab-quotient gereğince bölüm grubunun $d_1 \cdots d_n = |\det A|$ elemanı vardır. $\det A = 0$ ise $d_n = 0$ olur ve bölüm grubunun bir $\mathbb{Z}$ çarpanı vardır.
:::

::: lean prop:fab-index-det
:::

Önermenin bir resmi vardır. $A$'nın satırları bir paralelkenarı, daha yüksek boyutlarda bir paralelyüzü gerer ve hacmi @thm:det-volume gereğince $|\det A|$'dır. $a_1, \dots, a_n$ satırlar olmak üzere, $0 \leq s_i < 1$ olan $s_1 a_1 + \dots + s_n a_n$ noktalarını alın. $R(A)$'nın her yan kümesi bu kutuyla tek bir noktada kesişir: $v$'den $s_i$ koordinatlarının tam kısımlarını çıkarın. Böylece kutu, $\mathbb{Z}^n$'nin $|\det A|$ noktasını içerir. Bunların her biri $\mathbb{Z}^n / R(A)$'nın bir elemanına karşılık gelir. @fig:fab-opening içinde kutu 5 nokta içerir, @fig:fab-torus içinde 12 nokta içerir.

$L$, $(2, 4)$ ve $(4, 2)$ ile gerilsin, $\det = 4 - 16 = -12$ olur. 2. sütundan 1. sütunun 2 katını çıkarın, sonra 2. satırdan 1. satırın 2 katını çıkarın:
$$ \begin{pmatrix} 2 & 4 \\ 4 & 2 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 4 & -6 \end{pmatrix} \to \begin{pmatrix} 2 & 0 \\ 0 & -6 \end{pmatrix} . $$
Yani $\mathbb{Z}^2 / L \cong \mathbb{Z}/2 \times \mathbb{Z}/6$ olur. $Q = \begin{pmatrix} 1 & -2 \\ 0 & 1 \end{pmatrix}$ ile
$$ f(x, y) = (x \bmod 2, \ (y - 2x) \bmod 6) $$
dönüşümü, $\mathbb{Z}^2$'yi çekirdeği $L$ olacak biçimde $\mathbb{Z}/2 \times \mathbb{Z}/6$ üzerine gönderir. @fig:fab-torus, kutudaki 12 noktayı görüntülerine göre etiketler. Kutunun karşılıklı kenarlarını yapıştırırsak bir simit elde ederiz ve üzerindeki 12 nokta $\mathbb{Z}/2 \times \mathbb{Z}/6$ grubunu oluşturur.

::: figure fig:fab-torus {fig=a3-fab-torus width=1.0}
$L$, $(2, 4)$ ve $(4, 2)$ ile gerildiğinde $\mathbb{Z}^2 / L$ bölüm grubu. (a) $\mathbb{Z}^2$'nin, iki vektörün gerdiği kutudaki 12 noktası, $f(x, y) = (x \bmod 2, (y - 2x) \bmod 6)$ ile etiketlenmiştir. Hiçbir etiket tekrarlanmaz. (b) $\mathbb{Z}/2 \times \mathbb{Z}/6$ grubu. Kesikli oklar $(0, 1)$ ekler ve bir satırın sonunda başa sarar, düz çizgiler $(1, 0)$ ekler.
:::

::: check chk:fab-structure
1. $A = \begin{pmatrix} 3 & 6 \\ 6 & 3 \end{pmatrix}$ için $\mathbb{Z}^2 / R(A)$ grubunu bulun.
2. Üreteçleri $x, y, z$ ve bağıntıları $2x = 0$, $3y = 0$ ve $x + y + z = 0$ olan grubu bulun.
3. $A$, @fig:fab-smith-steps içindeki matris olduğunda $\mathbb{Z}^3 / R(A)$ grubunun kaç elemanı vardır?
:::
