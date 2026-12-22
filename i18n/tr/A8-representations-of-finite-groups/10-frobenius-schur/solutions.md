---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/solutions.md
source_hash: "ed3095ce"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:fsi-opening
1. İşaret karakteri $\pm 1$ olan $1 \times 1$ matrisleri verir ve bunlar gerçektir. Demek ki gerçek tiplidir.
2. $D_4$'ün elemanları, $0 \le k \le 3$ olmak üzere $r^k$ ve $r^k s$'dir. $sr^ks = r^{-k}$ olduğundan her $(r^k s)^2 = r^k r^{-k} = 1$'dir; ayrıca $(r^2)^2 = 1$'dir. Demek ki yalnızca $r$ ve $r^3$'ün mertebesi $4$'tür.
3. @prop:chor-constructions gereğince $\overline{\chi}$, $V^*$'ın karakteridir. $\langle \overline{\chi}, \overline{\chi} \rangle = \langle \chi, \chi \rangle = 1$ olduğundan, @thm:chor-irreducibility gereğince indirgenemezdir. $\chi$ gerçek değerli olmadığından $\overline{\chi} \ne \chi$ olur.
:::

::: answer chk:fsi-forms
1. $\rho(r)$ ve $\rho(s)$ matrisleri ortogonaldir, dolayısıyla $g = r, s$ için $\rho(g)^{\mathsf T} I \rho(g) = I$ olur. $\rho(g)^{\mathsf T}\rho(g) = I$ olan $g$ elemanları bir alt grup oluşturur; $r$ ve $s$ de $D_4$'ü üretir. Demek ki $I$ değişmezdir.
2. Burada $g$, $\chi(g)$ sayısı olarak etki eder. Bu, gerçek bir birim köküdür, dolayısıyla $\chi(g) = \pm 1$ ve $B(gu, gv) = \chi(g)^2 uv = uv$ olur.
3. @prop:fsi-self-dual gereğince sıfırdan farklı bir değişmez form $\chi$'yi gerçek değerli yapar. Karmaşık tipli bir karakter ise gerçek değerli değildir.
:::

::: answer chk:fsi-indicator
1. Burada $\nu(1) = \frac{1}{|G|}\sum_g 1 = 1$'dir.
2. İndirgenemez $\chi_s$'lerle $\chi = \sum_s m_s\chi_s$ yazın. Gösterge $\chi$'ye göre doğrusaldır, dolayısıyla @thm:fsi-indicator gereğince $\nu(\chi) = \sum_s m_s\nu(\chi_s)$ bir tam sayıdır. Demek ki $\nu(\overline{\chi}) = \overline{\nu(\chi)} = \nu(\chi)$ olur.
3. Toplam $|G|\nu(\chi)$'dir ve @thm:fsi-indicator gereğince $\nu(\chi) \in \{1, 0, -1\}$'dir.
:::

::: answer chk:fsi-square-roots
1. $S_3$'ün üç karakterinin hepsi için $\nu = 1$'dir, dolayısıyla $r(1) = 1 + 1 + 2 = 4$ olur. $1$ çıkarılınca mertebesi $2$ olan $3$ eleman, yani üç transpozisyon kalır.
2. $C_4 = \langle g \rangle$ olsun. $1, g, g^2, g^3$'ün kareleri $1, g^2, 1, g^2$'dir, dolayısıyla $r = 2, 0, 2, 0$ olur. $\chi_0$ ve $\chi_2$'nin değerleri gerçek, $\chi_1$ ve $\chi_3$'ünkiler gerçek olmadığından, $\chi_k(g) = i^k$ karakterleri için $k = 0, 1, 2, 3$ sırasıyla $\nu = 1, 0, 1, 0$'dır. O zaman $\chi_0 + \chi_2$, teoremin söylediği gibi $2, 0, 2, 0$ değerlerini alır.
3. Her $x \in G$ tam olarak bir elemanın, $x^2$'nin kareköküdür. Demek ki $\sum_g r(g)$ her $x$'i bir kez sayar.
:::

::: answer chk:fsi-real-classes
1. $D_4$'ün sınıfları $\{1\}$, $\{r^2\}$, $\{r, r^3\}$, $\{s, r^2 s\}$ ve $\{rs, r^3 s\}$'dir. $r^{-1} = r^3$ olduğundan ve öteki elemanların mertebesi en çok $2$ olduğundan, her sınıf elemanlarının terslerini içerir. $Q_8$'in sınıfları $\{1\}$, $\{-1\}$, $\{\pm i\}$, $\{\pm j\}$ ve $\{\pm k\}$'dir; ayrıca $i^{-1} = -i$, $j^{-1} = -j$, $k^{-1} = -k$'dir.
2. $C_6 = \langle g \rangle$ olsun. Grup değişmelidir, dolayısıyla $g^k$'nin sınıfı ancak ve ancak $g^{2k} = 1$ ise, yani $k = 0$ ve $k = 3$ için gerçektir. $\chi_m(g) = e^{2\pi i m/6}$ karakteri ancak ve ancak $e^{2\pi i m/6} = \pm 1$ ise, yani $m = 0$ ve $m = 3$ için gerçek değerlidir. @prop:fsi-real-count önermesinin söylediği gibi, her ikisinden de iki tane vardır.
3. $15$ mertebesi tek sayıdır, dolayısıyla @cor:fsi-odd-order gereğince yalnızca bir tane, aşikâr karakter vardır.
:::

::: answer chk:fsi-real-algebra
1. $C_4$'ün $\chi_0$ ve $\chi_2$ karakterleri gerçek tiplidir; $\chi_1$, $\chi_3 = \overline{\chi_1}$ ise karmaşık tipli bir çift oluşturur. Demek ki $\mathbb{R}[C_4] \cong \mathbb{R} \times \mathbb{R} \times \mathbb{C}$ ve $1 + 1 + 2 = 4$ olur.
2. $M_{\chi_s(1)}(\mathbb{R})$ çarpanının gerçek boyutu $\chi_s(1)^2$'dir. $M_{\psi_t(1)/2}(\mathbb{H})$ çarpanınınki $4(\psi_t(1)/2)^2 = \psi_t(1)^2$'dir. $M_{\theta_u(1)}(\mathbb{C})$ çarpanınınki $2\theta_u(1)^2 = \theta_u(1)^2 + \overline{\theta_u}(1)^2$'dir. Demek ki toplam, bütün indirgenemez $\chi$'ler üzerinden $\sum_\chi \chi(1)^2$'dir ve bu, @thm:msk-regular gereğince $|G|$'dir.
3. Dört doğrusal karakter gerçek tiplidir, dolayısıyla onlar için $m_{\mathbb{R}} = 1$'dir. $\psi$ karakteri kuaterniyonik tiplidir, dolayısıyla $m_{\mathbb{R}}(\psi) = 2$'dir.
:::

## Alıştırmalar

::: solution exr:fsi-cyclic-three
$C_3 = \langle g \rangle$ olsun. $1, g, g^2$'nin kareleri $1, g^2, g$'dir. Demek ki
$$ \nu(\chi) = \tfrac{1}{3}\bigl(\chi(1) + \chi(g^2) + \chi(g)\bigr) . $$
Bu, aşikâr karakter için $1$'dir. $\chi_1$ için $\frac{1}{3}(1 + \omega^2 + \omega) = 0$, $\chi_2$ için $\frac{1}{3}(1 + \omega^4 + \omega^2) = \frac{1}{3}(1 + \omega + \omega^2) = 0$'dır. Demek ki tipler gerçek, karmaşık ve karmaşıktır.
:::

::: solution exr:fsi-s4-involutions
$\sigma^2 = 1$ olan bir permütasyon, ayrık transpozisyonların bir çarpımıdır. Transpozisyonsuz $1$, bir transpozisyonlu $\binom{4}{2} = 6$, iki transpozisyonlu $3$ tane vardır. Demek ki $10$ tane vardır. $4$'ün bölüntüleri $f^{(4)} = 1$, $f^{(3, 1)} = 3$, $f^{(2, 2)} = 2$, $f^{(2, 1, 1)} = 3$ ve $f^{(1^4)} = 1$ verir; toplamları $10$'dur. $S_4$'ün dereceleri $1, 1, 2, 3, 3$'tür (@sec:ctab-small), toplamları $10$'dur. Beş karakterin hepsi için $\nu = 1$ olduğundan bu, @cor:fsi-symmetric-involutions ve @thm:fsi-square-roots ile uyumludur.
:::

::: solution exr:fsi-s3-plane
$\chi$, derecesi $2$ olan ve $1$, $(1\ 2)$ ve $(1\ 2\ 3)$'ün sınıfları üzerinde $2, 0, -1$ değerlerini alan karakter olsun. @sec:fsi-indicator kısmındaki formüle göre $\nu(\chi) = \frac{1}{6}(4 \cdot 2 + 2 \cdot (-1)) = 1$'dir, dolayısıyla $\chi$ gerçek tiplidir.

İkinci yol için $S_3$, $\mathbb{R}^2 = \mathbb{C}$'deki, köşeleri $e^{2\pi i k/3}$ olan üçgen üzerinde etki etsin. @sec:fsi-opening kısmındaki $R$ dönmesi ve $\operatorname{diag}(1, -1)$ yansıması köşeleri permüte eder ve köşeler üzerinde $S_3$ olarak etki eden, $6$ gerçek matristen oluşan bir grup üretir. İzler $1$'de $2$, üç yansımada $0$, iki dönmede $2\cos(2\pi/3) = -1$'dir. Bu $\chi$'dir, dolayısıyla gerçek matrisler veren bir taban vardır.
:::

::: solution exr:fsi-a4-three
$1$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$ ve $(1\ 3\ 2)$'nin sınıfları üzerinde karakter $\psi = 3, -1, 0, 0$'dır. @sec:fsi-indicator kısmındaki formüle göre $\nu(\psi) = \frac{1}{12}(4 \cdot 3 + 4 \cdot 0 + 4 \cdot 0) = 1$ olur.

İkinci yol için köşeleri $v_1 = (1, 1, 1)$, $v_2 = (1, -1, -1)$, $v_3 = (-1, 1, -1)$ ve $v_4 = (-1, -1, 1)$ olan düzgün dörtyüzlüyü alın. $\operatorname{diag}(1, -1, -1)$ matrisi $v_1, v_2, v_3, v_4$'ü $v_2, v_1, v_4, v_3$'e gönderir, dolayısıyla $(1\ 2)(3\ 4)$ olarak etki eder. $P(x, y, z) = (z, x, y)$ olan $P$ matrisi $v_1$'i sabit bırakır ve $v_2, v_3, v_4$'ü $v_3, v_4, v_2$'ye gönderir, dolayısıyla $(2\ 3\ 4)$ olarak etki eder. Bu iki permütasyon $A_4$'ü üretir. Köşeler $\mathbb{R}^3$'ü gerer, dolayısıyla bir matris, köşeler üzerindeki etkisiyle belirlidir. Demek ki iki matrisin ürettiği matris grubu $A_4$'e izomorf olarak gönderilir ve ters dönüşüm, $A_4$'ün gerçek matrislerle verilen bir temsilidir. Karakteri $1$'de $3$, $(1\ 2)(3\ 4)$'te $\operatorname{tr}\operatorname{diag}(1, -1, -1) = -1$ ve $3$-devirlerde $\operatorname{tr} P = 0$'dır. Bu $\psi$'dir, dolayısıyla $\psi$ gerçek tiplidir.
:::

::: solution exr:fsi-self-dual-matrices
$\rho(g)^{\mathsf T}\rho(g^{-1})^{\mathsf T} = (\rho(g^{-1})\rho(g))^{\mathsf T} = I$ olduğundan $(\rho(g)^{\mathsf T})^{-1} = \rho^*(g)$ olur. Demek ki $\rho(g)^{\mathsf T}M\rho(g) = M$ ancak ve ancak $M\rho(g) = \rho^*(g)M$ ise geçerlidir.

$V^*$'ın dual tabanında $g$ elemanı $(gf)(v) = f(g^{-1}v)$ ile, yani $\rho(g^{-1})^{\mathsf T} = \rho^*(g)$ matrisiyle etki eder. Demek ki her $g$ için $M\rho(g) = \rho^*(g)M$ olan $M$ matrisleri $V \to V^*$ örgüleyen dönüşümleridir. $V^*$'ın $\overline{\chi}$ karakterinin normu $1$'dir, dolayısıyla $V^*$ indirgenemezdir (@thm:chor-irreducibility). $V$'nin sıfırdan farklı bir değişmez formu varsa, bunun matrisi sıfırdan farklı bir örgüleyen dönüşümdür ve Schur lemması (A6, @thm:ssm-schur) gereğince tersinirdir, dolayısıyla $V \cong V^*$ olur. $V \cong V^*$ ise tersinir bir $M$ örgüleyen matrisi, sıfırdan farklı bir değişmez formun matrisidir.
:::

::: solution exr:fsi-form-matrices
$\rho(g)^{\mathsf T}M\rho(g) = M$ eşitliğinin devriğini alarak $\rho(g)^{\mathsf T}M^{\mathsf T}\rho(g) = M^{\mathsf T}$ elde edin. @exr:fsi-self-dual-matrices alıştırmasındaki gibi, iki eşitlik $M\rho(g) = \rho^*(g)M$ ve $M^{\mathsf T}\rho(g) = \rho^*(g)M^{\mathsf T}$ der. Birincisinden $M^{-1}\rho^*(g) = \rho(g)M^{-1}$ çıkar. Demek ki
$$ M^{-1}M^{\mathsf T}\rho(g) = M^{-1}\rho^*(g)M^{\mathsf T} = \rho(g)M^{-1}M^{\mathsf T} . $$
O hâlde $C = M^{-1}M^{\mathsf T}$ her $\rho(g)$ ile değişmelidir ve A6, @prop:ssm-schur-closed gereğince $C = cI$'dır. O zaman $M^{\mathsf T} = cM$ olur. Yeniden devrik alın: $M = cM^{\mathsf T} = c^2 M$. $M \ne 0$ olduğundan $c = \pm 1$'dir, dolayısıyla @prop:fsi-form-type önermesindeki gibi $M$ simetrik ya da alternedir.
:::

::: solution exr:fsi-odd-squares
$m$ tek sayı olmak üzere $|G| = m$ olsun. $x \in G$ için $x^m = 1$, dolayısıyla $x = x^{m + 1} = (x^2)^{(m + 1)/2}$ olur. Demek ki $x$, $x^2$ ile belirlidir ve $x \mapsto x^2$ dönüşümü birebirdir. $G$ sonlu olduğundan dönüşüm birebir ve örtendir. Demek ki
$$ \nu(\chi) = \frac{1}{|G|}\sum_{x \in G}\chi(x^2) = \frac{1}{|G|}\sum_{g \in G}\chi(g) = \langle \chi, 1 \rangle . $$
İndirgenemez bir $\chi \ne 1$ için bu, @thm:chor-orthogonality gereğince $0$'dır, dolayısıyla @thm:fsi-indicator gereğince $\chi$ karmaşık tiplidir. Özel olarak $\chi$ gerçek değerli değildir.
:::

::: solution exr:fsi-q8-alternating
$\pm 1$ elemanlarının karesi $1$, $\pm i$, $\pm j$, $\pm k$ altı elemanının karesi $-1$'dir. $\psi(1) = 2$ ve $\psi(-1) = -2$ ile
$$ \nu(\psi) = \tfrac{1}{8}\bigl(2 \cdot 2 + 6 \cdot (-2)\bigr) = -1 . $$
$M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$ olsun. $g = i$ için $\sigma(i)^{\mathsf T}M\sigma(i)$ matrisinin satırları $(-a, b)$ ve $(c, -d)$'dir. Demek ki $i$ altında değişmezlik $a = d = 0$ verir. $g = j$ için, $a = d = 0$ iken, $\sigma(j)^{\mathsf T}M\sigma(j)$ matrisinin satırları $(0, -c)$ ve $(-b, 0)$'dır. Demek ki $j$ altında değişmezlik $c = -b$ verir. $i$ ve $j$'nin koruduğu formlar, bunların ürettiği grup, yani $Q_8$ tarafından korunur. Demek ki değişmez formlar $\delta$'nın $b\,\delta$ katlarıdır; $\delta$'nın matrisinin satırları $(0, 1)$ ve $(-1, 0)$'dır. Bunlar, @thm:fsi-indicator teoreminin öngördüğü gibi, alternedir.
:::

::: solution exr:fsi-a5
$(1\ 2)(3\ 4)$'ün sınıfındaki bir elemanın karesi $1$'dir. $(1\ 2\ 3)$'ün karesi, aynı sınıfta olan $(1\ 3\ 2)$'dir. $g = (1\ 2\ 3\ 4\ 5)$'in karesi $(1\ 3\ 5\ 2\ 4)$'tür. $g^2$'nin karesi $g^4 = g^{-1}$'dir ve bu $g$'ye eşleniktir, çünkü @thm:ctab-a5 teoreminde $g$'nin sütunu gerçektir (@sec:fsi-real-classes). Demek ki kare alma, $5$-devirlerin iki sınıfının yerlerini değiştirir. Sınıf büyüklükleri $1, 15, 20, 12, 12$ ile
$$ \nu(\chi) = \tfrac{1}{60}\bigl(16\chi(1) + 20\chi((1\ 2\ 3)) + 12\chi(g) + 12\chi(g^2)\bigr) . $$
Beş satır için bu, $\frac{1}{60}(16 + 20 + 24) = 1$, iki kez $\frac{1}{60}(48 + 0 + 12(\varphi + 1 - \varphi)) = 1$, $\frac{1}{60}(64 + 20 - 24) = 1$ ve $\frac{1}{60}(80 - 20 + 0) = 1$ verir. Demek ki beşi de gerçek tiplidir. @thm:fsi-square-roots gereğince $r(1) = 1 + 3 + 3 + 4 + 5 = 16$ olur, dolayısıyla $A_5$'in mertebesi $2$ olan $15$ elemanı vardır. Bunlar tipi $(2, 2, 1)$ olan elemanlardır: sabit nokta $5$ yolla seçilir ve öteki dört nokta $3$ yolla ikililere ayrılır.
:::

::: solution exr:fsi-young-real
Şekli $\lambda$ olan tabloitler $W$ gerçek vektör uzayının bir tabanı olsun ve $S_n$ bu tabloitleri permüte etsin. Karmaşıklaştırması, karakteri $\xi^\lambda$ olan $M^\lambda$'dır. @prop:symr-triangular gereğince $\chi^\lambda$, $\xi^\lambda$'da tam olarak bir kez geçer.

@cor:symr-rational gereğince $\chi^\lambda$'nın değerleri tam sayıdır. Demek ki @thm:chor-central-idempotents teoremindeki $e = \frac{\chi^\lambda(1)}{n!}\sum_\sigma \chi^\lambda(\sigma^{-1})\sigma$ merkezî idempotenti $\mathbb{Q}[S_n] \subseteq \mathbb{R}[S_n]$'dedir. $U = eW$ olsun. Bu gerçek bir alt uzaydır ve $e$ merkezî olduğundan $S_n$ onu kendisine gönderir. $e$ dönüşümü gerçek bir matrisle verilir, dolayısıyla $e$'nin $M^\lambda$ üzerindeki görüntüsü $U$'nun karmaşık gerenidir ve $U_{\mathbb{C}} = eM^\lambda$ olur. @thm:chor-central-idempotents gereğince $eM^\lambda$, $M^\lambda$'nın karakteri $\chi^\lambda$ olan indirgenemez alt temsillerinin toplamıdır ve bunlardan yalnızca bir tane vardır. Demek ki $U$, karakteri $\chi^\lambda$ olan temsilin bir gerçek formudur ve $\chi^\lambda$ gerçek tiplidir.
:::

::: solution exr:fsi-every-table
`examples/A8/indicator/indicator_test.go` içindeki `TestBook` testi kitabın her grubunu kurar, tablosunu @alg:ctab-dixon ile, göstergeleri @alg:fsi-indicator ile hesaplar ve @alg:fsi-count-roots algoritmasını çalıştırır. Ayrıca $\nu$'nün ancak ve ancak satır gerçek değilse $0$ olduğunu ve gerçek satırların sayısının gerçek sınıfların sayısı olduğunu kontrol eder. Bütün kontroller başarılıdır. Göstergeler, sıralanmış olarak, şöyledir.

| Grup | $\nu$ |
|---|---|
| $C_6$ | $0, 0, 0, 0, 1, 1$ |
| $S_3$, $D_4$, $S_4$, $A_5$, $S_5$ | hepsi $1$ |
| $Q_8$ | $-1, 1, 1, 1, 1$ |
| $A_4$ | $0, 0, 1, 1$ |
| $F_{20}$ | $0, 0, 1, 1, 1$ |
| $\mathrm{SL}_2(\mathbb{F}_3)$ | $-1, 0, 0, 0, 0, 1, 1$ |
| $\mathrm{GL}_2(\mathbb{F}_3)$ | $0, 0, 1, 1, 1, 1, 1, 1$ |

Yalnızca $Q_8$ ve $\mathrm{SL}_2(\mathbb{F}_3)$'ün kuaterniyonik tipli bir satırı vardır. $\mathrm{SL}_2(\mathbb{F}_3)$'ün dereceleri $1, 1, 1, 2, 2, 2, 3$'tür ve gerçek satırlar; aşikâr satır, derecesi $2$ olan bir satır ve derecesi $3$ olan satırdır. $A^2 = I$ olan bir $A \in \mathrm{SL}_2(\mathbb{F}_3)$ matrisi köşegenleştirilebilir ve özdeğerleri $\pm 1$'dir; çarpımları $1$ olduğundan $A = \pm I$ olur. Demek ki $r(1) = 2$'dir. Derecesi $3$ olan satır, derecesi tek sayı olduğundan gerçek tiplidir. @thm:fsi-square-roots gereğince, derecesi $2$ olan gerçek $\chi$ satırı için $2 = 1 + 3 + 2\nu(\chi)$ olur ve bu $\nu(\chi) = -1$ olmasını zorunlu kılar.
:::

::: solution exr:fsi-lean-quaternion
```lean
import Mathlib.GroupTheory.SpecificGroups.Quaternion

open QuaternionGroup

example (i : ZMod (2 * 2)) :
    orderOf (xa (n := 2) i) = 4 ∧ xa (n := 2) i ^ 2 = a 2 :=
  ⟨orderOf_xa i, xa_sq i⟩
```
`QuaternionGroup.orderOf_xa` lemması her `xa i`'nin mertebesinin $4$ olduğunu, `QuaternionGroup.xa_sq` ise `xa i ^ 2 = a n` olduğunu söyler. $n = 2$ için `a 2` elemanının mertebesi $2$'dir, dolayısıyla bu, $Q_8$'in $-1$ elemanıdır. $\pm i$ olan ve kareleri yine `a 2` olan `a 1` ve `a 3` ile birlikte bu, @sec:fsi-square-roots kısmındaki $r(-1) = 6$ eşitliğinin dediği gibi, $-1$'in altı karekökünü verir.
:::

::: solution exr:fsi-indicator-trace
$\Phi_A(T) = A^{\mathsf T}TA$ ve $E_{kl}$ matris birimleri olsun. $A^{\mathsf T}E_{kl}A$'nın $(k, l)$ elemanı $A_{kk}A_{ll}$'dir. Demek ki $\Phi_A$'nın izi $\sum_{k, l}A_{kk}A_{ll} = \operatorname{tr}(A)^2$'dir. Simetrik matrisler üzerinde, $k < l$ olmak üzere $E_{kk}$ ve $E_{kl} + E_{lk}$ tabanını alın. $E_{kk}$'nin $\Phi_A(E_{kk})$'deki katsayısı $A_{kk}^2$, $E_{kl} + E_{lk}$'nin $\Phi_A(E_{kl} + E_{lk})$'deki katsayısı $A_{kk}A_{ll} + A_{lk}A_{kl}$'dir. Demek ki iz şudur:
$$ \sum_k A_{kk}^2 + \sum_{k < l}\bigl(A_{kk}A_{ll} + A_{kl}A_{lk}\bigr) = \tfrac{1}{2}\Bigl(\sum_{k, l}A_{kk}A_{ll} + \sum_{k, l}A_{kl}A_{lk}\Bigr) = \tfrac{1}{2}\bigl(\operatorname{tr}(A)^2 + \operatorname{tr}(A^2)\bigr) . $$
$\Phi_A$ dönüşümü simetrik matrisleri ve alterne matrisleri korur, dolayısıyla alterne matrisler üzerindeki iz $\frac{1}{2}(\operatorname{tr}(A)^2 - \operatorname{tr}(A^2))$'dir.

$P = \frac{1}{|G|}\sum_g \Phi_{\rho(g)}$ olsun. $\Phi_{\rho(h)}\Phi_{\rho(g)} = \Phi_{\rho(g)\rho(h)} = \Phi_{\rho(gh)}$ olduğundan her $h$ için $\Phi_{\rho(h)}P = P$, dolayısıyla $P^2 = P$ elde ederiz. $P$'nin görüntüsü, her $h$ için $\Phi_{\rho(h)}T = T$ olan $T$'lerin, yani değişmez formların matrislerinin kümesidir. Bir izdüşümün izi, görüntüsünün boyutudur. $\operatorname{tr}\rho(g) = \chi(g)$ ve $\operatorname{tr}\rho(g)^2 = \chi(g^2)$ ile bu, şunları verir:
$$ a = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 + \chi(g^2)\bigr), \qquad b = \frac{1}{|G|}\sum_g \tfrac{1}{2}\bigl(\chi(g)^2 - \chi(g^2)\bigr) . $$
Demek ki $a - b = \nu(\chi)$ olur ve @thm:fsi-indicator teoreminin ispatının son üç cümlesi akıl yürütmeyi tamamlar.
:::

::: solution exr:fsi-roots-center
Her $x$'in tam olarak bir karesi vardır, dolayısıyla $z = \sum_x x^2 = \sum_g r(g)\,g$ olur. $h \in G$ için $x \mapsto hxh^{-1}$ birebir ve örten olduğundan $hzh^{-1} = \sum_x (hxh^{-1})^2 = z$ olur. Demek ki $z$ merkezîdir. $V$, karakteri $\chi$ olan bir indirgenemez temsil olsun. O zaman $z$, $V$ üzerinde bir örgüleyen dönüşüm olarak, dolayısıyla A6, @prop:ssm-schur-closed gereğince bir $c_\chi$ skaleri olarak etki eder. İzi $\sum_x \chi(x^2) = |G|\nu(\chi)$'dir, dolayısıyla $c_\chi = |G|\nu(\chi)/\chi(1)$ olur.

@thm:chor-central-idempotents gereğince $e_\chi$, $V$ üzerinde $1$, öteki indirgenemez temsiller üzerinde $0$ olarak etki eder. Demek ki $z - \sum_\chi c_\chi e_\chi$ her indirgenemez temsil üzerinde, dolayısıyla bunların bir toplamı olan $\mathbb{C}[G]$ üzerinde $0$ olarak etki eder. $1 \in \mathbb{C}[G]$'ye uygulanınca bu, $z = \sum_\chi c_\chi e_\chi$ verir. $e_\chi = \frac{\chi(1)}{|G|}\sum_g \chi(g^{-1})g$ ile $g$'nin katsayısı şudur:
$$ r(g) = \sum_\chi \frac{|G|\nu(\chi)}{\chi(1)} \cdot \frac{\chi(1)}{|G|}\chi(g^{-1}) = \sum_\chi \nu(\chi)\chi(g^{-1}) . $$
$x^2 = g$ ancak ve ancak $(x^{-1})^2 = g^{-1}$ ise geçerli olduğundan $r(g^{-1}) = r(g)$'dir. Demek ki $r(g) = \sum_\chi \nu(\chi)\chi(g)$ olur.
:::

::: solution exr:fsi-real-count-trace
$(hgh^{-1})^{-1} = hg^{-1}h^{-1}$ olduğundan, $f$ bir sınıf fonksiyonuysa $Tf$ de öyledir. Bir $C$ sınıfı için $1_C$ onun gösterge fonksiyonu olsun. O zaman $C^{-1}$ terslerin sınıfı olmak üzere $T1_C = 1_{C^{-1}}$ olur. Demek ki $T$ bu tabanı permüte eder ve izi $C^{-1} = C$ olan sınıfların sayısı, yani gerçek sınıfların sayısıdır. $\operatorname{Irr}(G)$ tabanında (@thm:chor-basis) @prop:chor-basic gereğince $T\chi = \overline{\chi}$'dir ve $\overline{\chi}$ yine indirgenemezdir. Demek ki $T$ bu tabanı da permüte eder ve izi gerçek değerli $\chi$'lerin sayısıdır. İz tabana bağlı değildir.
:::

::: solution exr:fsi-quaternionic-even
1. @thm:fsi-real-realizable gereğince $V$, $\mathbb{H}$ bölme halkası üzerinde bir sol modüldür. Bir bölme halkası üzerindeki sonlu boyutlu bir modülün tabanı vardır, dolayısıyla $V \cong \mathbb{H}^m$ ve $\dim_{\mathbb{R}} V = 4m$ olur. Demek ki $n = \dim_{\mathbb{C}} V = 2m$'dir. İkinci yol için: $\chi$ gerçek değerlidir, dolayısıyla @prop:fsi-self-dual gereğince $V$'nin sıfırdan farklı bir değişmez formu vardır. Bu form @thm:fsi-real-realizable gereğince simetrik değildir, dolayısıyla @prop:fsi-form-type gereğince alternedir ve dejenere değildir. Demek ki rankı $n$'dir ve A2, @thm:form-symplectic-basis gereğince $n$ çift sayıdır.
2. $E = \operatorname{End}_{\mathbb{R}G}(V_{\mathbb{R}})$ olsun. $E$, $i$ skalerini ve @thm:fsi-real-realizable teoremindeki $J$ dönüşümünü içerir; bunlar gerçek doğrusaldır ve $G$ ile değişmelidir. Demek ki $1$, $i$, $J$, $iJ$'nin gerdiği uzayı, yani $\mathbb{H}$'nin bir kopyasını içerir. $V$'nin karmaşık bir $e_1, \dots, e_n$ tabanında, $V_{\mathbb{R}}$'nin $e_1, \dots, e_n, ie_1, \dots, ie_n$ gerçek tabanını alın. Karmaşık bir $X + iY$ matrisi, blokları $X, -Y$ ve $Y, X$ olan ve izi $2\operatorname{tr} X = 2\operatorname{Re}\operatorname{tr}(X + iY)$ olan gerçek matrise dönüşür. Demek ki $V_{\mathbb{R}}$'nin karakteri $2\operatorname{Re}\chi = 2\chi$'dir ve $(V_{\mathbb{R}})_{\mathbb{C}} \cong V \oplus V$ olur. @eq:fsi-hom-complex gereğince $\mathbb{C} \otimes E \cong M_2(\mathbb{C})$'dir, dolayısıyla $\dim_{\mathbb{R}} E = 4$ ve $E \cong \mathbb{H}$ olur.

   $V_{\mathbb{R}}$ basit olmasaydı, @thm:msk-maschke gereğince, $U, U' \ne 0$ olmak üzere $U \oplus U'$ olurdu. $U'$ boyunca $U$ üzerine izdüşüm, $e \ne 0, 1$ olan bir $e \in E$ idempotentidir. Ama $e(e - 1) = 0$'dır ve bir bölme halkasında sıfır bölen yoktur. Demek ki $V_{\mathbb{R}}$ basittir.
:::

::: solution exr:fsi-frobenius-schur1906
Üniter bir $g$ için $g^{-1} = g^* = \overline{g}^{\mathsf T}$, dolayısıyla $(g^{\mathsf T})^{-1} = \overline{g}$ olur. Demek ki $g^{\mathsf T}Sg = S$, $Sg = \overline{g}S$ ile aynıdır ve bunun eşleniği $\overline{S}\,\overline{g} = g\overline{S}$'dir.

1. $S^{\mathsf T} = S$ olduğundan $S^* = \overline{S}$ ve $H^* = S^*\overline{S}^{\,*} = \overline{S}S = H$ olur. $S$ tersinir olduğundan $v \ne 0$ için $v^*Hv = v^*S^*Sv = \lVert Sv \rVert^2 > 0$'dır. Ayrıca $Hg = \overline{S}Sg = \overline{S}\,\overline{g}S = g\overline{S}S = gH$ olur. Son olarak $SH = S\overline{S}S = \overline{H}S$'dir.
2. Spektral teorem gereğince $H$'nin özdeğerleri pozitiftir. Her $\lambda$ özdeğerinde $p(\lambda) = \lambda^{-1/2}$ olan gerçek katsayılı bir $p$ polinomu vardır ve $K = H^{-1/2} = p(H)$ Hermitsel ve pozitif tanımlıdır. O zaman $K$, $G$ ile değişmelidir ve $SH = \overline{H}S$'den $SK = Sp(H) = p(\overline{H})S = \overline{K}S$ elde ederiz. Demek ki $S_1 = SK$, $S_1^{\mathsf T} = K^{\mathsf T}S = \overline{K}S = SK = S_1$ ve $g^{\mathsf T}S_1g = g^{\mathsf T}SgK = S_1$ eşitliklerini sağlar. Ayrıca $\overline{S_1}S_1 = \overline{S}\,\overline{K}SK = \overline{S}SK^2 = HH^{-1} = I$ olur.
3. $U$ simetrik ve üniter olsun; $X$ ve $Y$ gerçek olmak üzere $U = X + iY$ yazın. $U$ simetrik olduğundan bunlar da simetriktir. $I = U^*U = (X - iY)(X + iY) = X^2 + Y^2 + i(XY - YX)$ eşitliğinden $XY = YX$ elde ederiz. Spektral teorem gereğince $\mathbb{R}^n$, $X$'in özuzaylarının ortogonal toplamıdır. $Y$, $X$ ile değişmeli olduğundan her özuzayı kendisine gönderir ve her birinde $Y$ için spektral teorem, $O^{\mathsf T}XO$ ve $O^{\mathsf T}YO$ köşegen olacak biçimde gerçek ortogonal bir $O$ verir. O zaman, $D$ köşegen, üniter ve elemanları $e^{i\theta_k}$ olmak üzere $U = ODO^{\mathsf T}$ olur. $D^{1/2} = \operatorname{diag}(e^{i\theta_k/2})$ ve $W = D^{1/2}O^{\mathsf T}$ alın. O zaman $W$ üniterdir ve $W^{\mathsf T}W = OD^{1/2}D^{1/2}O^{\mathsf T} = U$ olur.
4. $S_1 = W^{\mathsf T}W$ ve $g' = WgW^{-1}$ yazın; $g'$ üniter bir matristir. O zaman
$$ g'^{\mathsf T}g' = (W^{\mathsf T})^{-1}g^{\mathsf T}W^{\mathsf T}WgW^{-1} = (W^{\mathsf T})^{-1}S_1W^{-1} = I . $$
Demek ki $g'^{\mathsf T} = g'^{-1} = g'^*$ olur; bu da $\overline{g'} = g'$ demektir. O hâlde $g'$ gerçek ve ortogonaldir.

Bu, bir üniter matris temsili için, @thm:fsi-real-realizable teoreminin 1. maddesinin ikinci bir ispatıdır.
:::

::: solution exr:fsi-schur-index-q8
1. $I$'nın satırları $(0, -1)$ ve $(1, 0)$, $J$'nin satırları $(a, b)$ ve $(b, -a)$ olsun. O zaman $I^2 = -1$ ve $J^2 = (a^2 + b^2)\cdot 1 = -1$ olur. $IJ$ çarpımının satırları $(-b, a)$ ve $(a, b)$, $JI$'nın satırları $(b, -a)$ ve $(-a, -b)$'dir, dolayısıyla $IJ = -JI$ olur. $K = IJ$ alın. O zaman $K^2 = IJIJ = -I^2J^2 = -1$ ve $IJK = K^2 = -1$ olur. Bunlar, $Q_8$'in çarpım tablosunu veren $i^2 = j^2 = k^2 = ijk = -1$ bağıntılarıdır. Sekiz matris birbirinden farklıdır, çünkü $a^2 + b^2 \ne 0$ ile yapılan kısa bir hesap $1$, $I$, $J$, $K$'nin doğrusal bağımsız olduğunu gösterir. Demek ki $\pm 1$, $\pm I$, $\pm J$, $\pm K$, $Q_8$'in $F$ üzerinde bir temsilini oluşturur. $I$, $J$ ve $K$'nin izleri $0$'dır, dolayısıyla karakter $2, -2, 0, 0, 0$'dır ve bu $\psi$'dir.
2. $\mathbb{Q}(i)$'de $a = i$ ve $b = 0$ alın. $\mathbb{Q}(\sqrt{-2})$'de $a = \sqrt{-2}$ ve $b = 1$ alın. İki durumda da $a^2 + b^2 = -1$'dir, dolayısıyla $m_F(\psi) = 1$ olur.
3. $F \subseteq \mathbb{R}$ olsun. $F$ üzerinde karakteri $\psi$ olan bir temsilin matrisleri gerçek olurdu, ama $\nu(\psi) = -1$ olduğundan $\psi$ kuaterniyonik tiplidir. Demek ki $m_F(\psi) \ge 2$'dir. @sec:fsi-real-algebra kısmına göre $m_F(\psi) \le \psi(1) = 2$'dir. Demek ki $m_F(\psi) = 2$ olur. $\mathbb{R}$'nin içindeki bir cisimde $a^2 + b^2 = -1$ denkleminin çözümü yoktur, dolayısıyla 1. madde orada uygulanamaz.
:::
