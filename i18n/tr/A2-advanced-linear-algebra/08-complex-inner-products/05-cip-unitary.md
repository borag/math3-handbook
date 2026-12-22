---
title: Üniter operatörler
source: content/A2-advanced-linear-algebra/08-complex-inner-products/05-cip-unitary.md
source_hash: "effac30d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

A1'deki [[orthogonal-matrix|ortogonal matrisler]] uzunlukları ve açıları korur. $\mathbb{C}$ üzerinde aynı fikir üniter operatörleri verir. Bunlar, karmaşık bir iç çarpım uzayının simetrileridir. Kuantum mekaniğinde kapalı bir sistem zaman içinde bir üniter operatörle ilerler ve Fourier dönüşümü üniterdir.

## Altı denk test

::: definition def:cip-unitary (Üniter operatör)
$V$ sonlu boyutlu karmaşık bir iç çarpım uzayı olsun. $V$ üzerindeki bir $U$ operatörü $V$'deki bütün $u$ ve $v$ için $\langle Uu, Uv \rangle = \langle u, v \rangle$ eşitliğini sağlıyorsa $U$'ya **üniter operatör** (unitary operator) denir. Kare bir karmaşık $U$ matrisi $U^*U = I$ eşitliğini sağlıyorsa $U$'ya **üniter matris** (unitary matrix) denir.
:::

::: lean def:cip-unitary
:::

Sonraki teorem gereğince bir operatör, ancak ve ancak bir ortonormal tabandaki matrisi üniter ise üniterdir.

::: theorem thm:cip-unitary-equivalent (Üniter operatör için testler)
$U$, sonlu $n$ boyutlu karmaşık bir $V$ iç çarpım uzayı üzerinde bir operatör olsun. Şunlar denktir:

1. $U$ üniterdir: bütün $u$ ve $v$ için $\langle Uu, Uv \rangle = \langle u, v \rangle$;
2. her $v$ için $\lVert Uv \rVert = \lVert v \rVert$;
3. $U^*U = I$;
4. $U$ tersinirdir ve $U^{-1} = U^*$;
5. $U$, $V$'nin her ortonormal tabanını bir ortonormal tabana gönderir;
6. $U$'nun bir ortonormal tabandaki matrisinin sütunları ortonormaldir.
:::

::: proof
(1)'den (2) çıkar: $u = v$ alın. (2)'den (1), @sec:cip-orthonormal kısmında @prop:cip-polarization sonrasında gösterildiği gibi kutuplama özdeşliğiyle çıkar.

(1)'den (3) çıkar: bütün $u$ ve $v$ için şu eşitlik geçerlidir:
$$ \langle U^*Uu, v \rangle = \langle Uu, Uv \rangle = \langle u, v \rangle , $$
Burada ilk eşitlik, $w = Uu$ alınarak @eq:cip-adjoint eşitliğinden gelir. Yani her $v$ için $\langle (U^*U - I)u, v \rangle = 0$ olur ve $U^*Uu = u$ çıkar. (3)'ten (1) çıkar: $\langle Uu, Uv \rangle = \langle U^*Uu, v \rangle = \langle u, v \rangle$.

(3) ve (4) denktir, çünkü $V$ sonlu boyutludur: $U^*U = I$ ise $U$ birebirdir, dolayısıyla $U$ tersinirdir ve $U^* = U^*UU^{-1} = U^{-1}$ olur.

(1)'den (5) çıkar: $e_1, \dots, e_n$ ortonormal ise $\langle Ue_j, Ue_k \rangle = \langle e_j, e_k \rangle$ olur. Böylece $Ue_1, \dots, Ue_n$, $n$ vektörlü ortonormal bir listedir ve bu liste bir tabandır.

(5)'ten (6) çıkar: bir $e_1, \dots, e_n$ ortonormal tabanı seçin. $U$'nun matrisinin $k$. sütunu, $Ue_k$'nın koordinatlarını taşır. @eq:cip-parseval gereğince iki sütunun iç çarpımı, $Ue_j$ ve $Ue_k$ vektörlerinin iç çarpımına eşittir ve bu da 1 ya da 0'dır.

(6)'dan (3) çıkar: $M$, $U$'nun bir ortonormal tabandaki matrisi olsun ve sütunları ortonormal olsun. $M^*M$'nin $(j, k)$ elemanı, $j$ ve $k$ sütunlarının iç çarpımıdır, dolayısıyla $M^*M = I$ olur. @sec:cip-adjoint kısmında gösterildiği gibi $U^*$'ın aynı tabandaki matrisi $M^*$'dır. Bu yüzden $U^*U$'nun matrisi $M^*M = I$ olur ve $U^*U = I$ çıkar.
:::

::: lean thm:cip-unitary-equivalent
:::

Bir matris için en kullanışlı test 6. testtir. 2. test, $U$'nun uzaklıkları koruduğunu söyler. 4. test ise tersi hiç hesap yapmadan verir.

::: check chk:cip-unitary
$\frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ matrisi üniter midir? 6. testi kullanın.
:::

Üniter operatörlerin çarpımları ve tersleri üniterdir, çünkü $(UV)^*UV = V^*U^*UV = V^*V = I$ ve $(U^{-1})^* = (U^*)^* = U$. Böylece $n \times n$ üniter matrisler bir grup oluşturur: [üniter grup]{.idx} $\mathrm{U}(n)$. $n = 1$ için bu, birim çemberdir. Gerçek bir üniter matris, ortogonal bir matristir (@def:orthogonal-matrix, A1). 3. testten $|\det U|^2 = 1$ çıkar.

## Birim çember üzerindeki özdeğerler

$v \neq 0$ olmak üzere $Uv = \lambda v$ olsun. O zaman $\lVert v \rVert = \lVert Uv \rVert = |\lambda|\,\lVert v \rVert$ olur, yani $|\lambda| = 1$. Bir üniter operatörün her özdeğeri birim çember üzerindedir. @fig:cip-unitary-spectrum içindeki resim bunu 10. mertebeden rastgele bir üniter matris için ve @sec:cip-fourier kısmındaki Fourier matrisi için gösterir.

::: figure fig:cip-unitary-spectrum {fig=a2-cip-unitary-spectrum width=0.95}
İki üniter matrisin özdeğerleri, birim çemberle birlikte karmaşık düzlemde çizilmiştir. Solda: 10. mertebeden rastgele bir üniter matrisin on özdeğeri (renkli) vardır ve hepsi çember üzerindedir. Sağda: 8. mertebeden Fourier matrisinin dördüncü kuvveti $I$ olduğu için yalnızca $1$, $-1$, $i$ ve $-i$ özdeğerleri vardır; katlılıklar yanlarına yazılmıştır.
:::

Farklı özdeğerlere ait özvektörler ortogonaldir. $\lambda \neq \mu$ olmak üzere $Uu = \lambda u$ ve $Uv = \mu v$ olsun. O zaman şu eşitlik geçerlidir:
$$ \langle u, v \rangle = \langle Uu, Uv \rangle = \overline{\lambda}\mu\,\langle u, v \rangle . $$
$|\lambda| = 1$ olduğundan $\overline{\lambda} = 1/\lambda$ olur, yani $\overline{\lambda}\mu = \mu/\lambda \neq 1$. Böylece $\langle u, v \rangle = 0$ çıkar.

::: example ex:cip-rotation ($\mathbb{C}$ üzerinde bir dönme)
$R = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ dönmesi ortogonaldir, dolayısıyla üniterdir. $0 < \theta < \pi$ için gerçek bir özvektörü yoktur, çünkü $\mathbb{R}^2$'nin her doğrusunu döndürür. $\mathbb{C}$ üzerinde iki özvektörü vardır:
$$ R\begin{pmatrix} 1 \\ -i \end{pmatrix} = \begin{pmatrix} \cos\theta + i\sin\theta \\ \sin\theta - i\cos\theta \end{pmatrix} = e^{i\theta}\begin{pmatrix} 1 \\ -i \end{pmatrix}, \qquad R\begin{pmatrix} 1 \\ i \end{pmatrix} = e^{-i\theta}\begin{pmatrix} 1 \\ i \end{pmatrix} . $$
Özvektörler ortogonaldir: $\langle (1, -i), (1, i) \rangle = 1 + i^2 = 0$. $(1, \mp i)/\sqrt2$ ortonormal tabanında dönme köşegendir.
:::

Bölüm 9'daki spektral teorem gereğince her üniter operatörün özvektörlerden oluşan bir ortonormal tabanı vardır. $\mathbb{R}$ üzerinde bu bozulur; dönme bunu gösterir.

## Üniter denklik

$T$, $V$ üzerinde bir operatör olsun ve bir $e_1, \dots, e_n$ ortonormal tabanındaki matrisi $A$ olsun. İkinci bir $f_1, \dots, f_n$ ortonormal tabanında matrisi $B = P^{-1}AP$ olur; burada $P$'nin $k$. sütunu, $f_k$'nın $e$ tabanındaki koordinatlarını taşır. @eq:cip-parseval gereğince $P$'nin sütunları ortonormaldir, dolayısıyla $P$ üniterdir ve şu eşitlik geçerlidir:
$$ B = P^*AP . $$ {#eq:cip-unitary-equivalence}
Bu biçimde ilişkili iki matris [üniter denk]{.idx}tir. Üniter denklik eşlenik devriği korur: $B^* = P^*A^*P$. Sıradan benzerlik korumaz. Bölüm 9, bir matrisin ancak ve ancak $A^*A = AA^*$ ise köşegen bir matrise üniter denk olduğunu gösterir.
