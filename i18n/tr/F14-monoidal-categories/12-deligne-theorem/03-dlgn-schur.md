---
title: Schur funktörleri
source: content/F14-monoidal-categories/12-deligne-theorem/03-dlgn-schur.md
source_hash: "018685b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$X \otimes X$ karesi, $S_2$'nin her indirgenemez temsili için bir tane olmak üzere iki parçaya ayrılır. $X^{\otimes 3}$ için grup, indirgenemez temsillerinin boyutları 1, 2, 1 olan $S_3$'tür. Hangi parçaları elde ederiz ve $\dim X = \frac{1}{2}$ ise boyutları nedir?

Bu kısımda $K$'nin karakteristiği 0'dır. $\mathcal{C}$, sonlu direkt toplamları olan ve idempotentleri parçalanan, $K$ üzerinde doğrusal bir simetrik monoidal kategori olsun. $w \mapsto P_w$'yi doğrusal olarak bir $P \colon K[S_n] \to \operatorname{End}(X^{\otimes n})$ cebir homomorfizmasına genişletiriz.

$\lambda \vdash n$, $n$'nin bir bölüntüsü olsun. $S^\lambda$ [[specht-module|Specht modülünün]], $S_n$'nin tam sayı matrisleriyle etki ettiği bir tabanı vardır (@cor:ytab-dimension). Demek ki $K$ üzerinde tanımlıdır. Boyutu, standart tabloların $f^\lambda$ sayısıdır. Bütün $S^\lambda$'lar üzerindeki etkiler şu cebir homomorfizmasını verir:
$$ K[S_n] \to \prod_{\lambda \vdash n} \operatorname{End}_K(S^\lambda) . $$ {#eq:dlgn-group-algebra}
Bu bir izomorfizmadır. $K = \mathbb{C}$ için bu, @thm:ytab-irreducible ile birlikte @cor:artw-closed sonucudur. $\mathbb{C}$ üzerinde tersinir olan bir rasyonel sayılar matrisi $\mathbb{Q}$ üzerinde de tersinirdir, dolayısıyla iddia $K = \mathbb{Q}$ için ve sonra her $K \supseteq \mathbb{Q}$ cismi için geçerlidir.

Dallanma kuralı (@thm:ytab-branching) A8'de $\mathbb{C}$ üzerinde ispatlanır ve $K$ üzerinde de geçerlidir. $n - 1$ için izomorfizma gereğince $S^\lambda$'nın $S_{n - 1}$'e kısıtlanışı $\mathbb{Q}$ üzerinde bazı $S^\mu$'lerin bir toplamıdır. Hangi $\mu$'lerin ve kaç kez ortaya çıktığını $\mathbb{C}$ üzerinde görürüz. $n = 1$ için kural, $S^{(1)}$'in kısıtlanışının $S^\varnothing = K$ olduğunu söyler.

Her $S^\lambda$'nın bir tabanını seçin ve $E^\lambda_{ij} \in K[S_n]$, $S^\lambda$ üzerinde, $i$ satırı ve $j$ sütunundaki elemanı 1 olan matris birimi olarak etki etsin. $\mu \neq \lambda$ için $S^\mu$ üzerinde $0$ olarak etki eder. O zaman $e_\lambda = E^\lambda_{11}$ bir idempotenttir.

::: definition def:dlgn-schur-functor (Schur funktörü)
$\lambda \vdash n$ olsun. $S_\lambda \colon \mathcal{C} \to \mathcal{C}$ **Schur funktörü** (Schur functor), $X$'i, $X^{\otimes n}$ üzerindeki $P(e_\lambda)$ idempotentinin $S_\lambda(X)$ görüntüsüne gönderir. $f \colon X \to Y$'yi, bütün $P_w$'lerle değişmeli olan $f^{\otimes n}$'nin kısıtlanışına gönderir. Boş bölüntü için $S_\varnothing(X) = I$'dır.
:::

$\lambda = (n)$ için idempotent $\frac{1}{n!} \sum_w w$'dir ve $S_\lambda(X)$ simetrik kuvvettir. $\lambda = (1^n)$ için idempotent $\frac{1}{n!} \sum_w \operatorname{sgn}(w) w$'dir ve @eq:tnag-antisymmetrizer içindeki $\Lambda^n X$ dış kuvvetini elde ederiz. $S^\lambda$'nın başka bir tabanı, $a$, $K[S_n]$'de tersinir olmak üzere, bir $a e_\lambda a^{-1}$ idempotentini verir ve $P(a)$ iki görüntü arasında bir izomorfizmadır.

Güçlü monoidal, simetrik ve $K$-doğrusal bir $F$ funktörü bu inşayı korur: $F(S_\lambda(X)) \cong S_\lambda(F(X))$.

::: theorem thm:dlgn-schur-decomposition (Tensör kuvvetleri Schur funktörlerine ayrılır)
$K$'nin karakteristiği 0 olsun, $\mathcal{C}$ yukarıdaki gibi olsun ve $X$ bir nesne olsun. O zaman
$$ X^{\otimes n} \cong \bigoplus_{\lambda \vdash n} S^\lambda \otimes S_\lambda(X) , $$ {#eq:dlgn-schur-decomposition}
olur; burada $S^\lambda \otimes Y$, $Y$'nin $f^\lambda$ kopyasının direkt toplamıdır. İzomorfizma $S_n$ ile uyumludur: sağda $w$, $S^\lambda$ üzerindeki matrisiyle etki eder.
:::

::: proof
Matris birimleri $E^\lambda_{ij} E^\mu_{kl} = \delta_{\lambda \mu} \delta_{jk} E^\lambda_{il}$ ve $\sum_{\lambda, i} E^\lambda_{ii} = 1$ eşitliklerini sağlar. Demek ki $P(E^\lambda_{ii})$'ler, toplamı 1 olan ortogonal idempotentlerdir ve $X^{\otimes n}$ bunların görüntülerinin direkt toplamıdır. $\iota \colon S_\lambda(X) \to X^{\otimes n}$ ve $\pi$, $P(e_\lambda)$'nın parçalanışı olsun; böylece $\iota \pi = P(E^\lambda_{11})$ ve $\pi \iota = 1$ olur. Şunları tanımlayın:
$$ \iota_i = P(E^\lambda_{i1}) \circ \iota , \qquad \pi_i = \pi \circ P(E^\lambda_{1i}) . $$
O zaman $\pi_i \iota_i = \pi P(E^\lambda_{11}) \iota = 1$ ve $\iota_i \pi_i = P(E^\lambda_{i1} E^\lambda_{11} E^\lambda_{1i}) = P(E^\lambda_{ii})$ olur. Demek ki $P(E^\lambda_{ii})$'nin görüntüsü, her $i = 1, \dots, f^\lambda$ için $S_\lambda(X)$'in bir kopyasıdır.

$w \in S_n$, $S^\lambda$ üzerinde $(w_{ij})$ matrisiyle etki etsin. O zaman $w E^\lambda_{j1} = \sum_i w_{ij} E^\lambda_{i1}$ ve $P_w \circ \iota_j = \sum_i w_{ij} \, \iota_i$ olur. Bu, etki hakkındaki iddiadır.
:::

::: example ex:dlgn-odd-line (Paritesi tek olan doğruyu hangi Schur funktörleri sıfırlar)
$L^{\otimes n}$ üzerinde her $w$, $\operatorname{sgn}(w)$ olarak etki eder. Demek ki $P(e_\lambda)$, işaret karakteri altında $e_\lambda$'nın değeridir. $\lambda = (1^n)$ için $1$, öbür her $\lambda$ için $0$'dır. Derecesi çift olan bir doğru için yalnızca $\lambda = (n)$ sıfırdan farklı bir nesne verir.
:::

## Boyut formülü

$(i, j)$, $\lambda$ diyagramının $i$ satırı ve $j$ sütunundaki kutusu olsun. *İçeriği* $c(i, j) = j - i$'dir; $h(i, j)$ [[hook-length|kanca uzunluğu]] ise, kutunun kendisi bir kez sayılmak üzere, satırında sağındaki ve sütununda altındaki kutuların sayısıdır (@fig:dlgn-contents).

::: figure fig:dlgn-contents {fig=f14-dlgn-contents width=0.85}
$\lambda = (4, 2, 1)$ diyagramı. Solda: köşegenler üzerinde sabit olan içerikler; ana köşegen boyalıdır. Sağda: kanca uzunlukları; birinci kutunun kancası boyalıdır. $S_\lambda(X)$'in boyutu, soldaki $t + c$ sayılarının çarpımının sağdaki sayıların çarpımına bölümüdür; bu ikinci çarpım $6 \cdot 4 \cdot 2 \cdot 3 = 144$'tür.
:::

::: theorem thm:dlgn-dimension (Bir Schur funktörünün boyutu)
$K$'nin karakteristiği 0 olsun. $\mathcal{C}$, sonlu direkt toplamları olan, idempotentleri parçalanan ve $\operatorname{End}(I) = K$ sağlayan, $K$ üzerinde doğrusal bir monoidal kategori olan bir kompakt kapalı kategori olsun. $\dim X = t$ olan her $X$ nesnesi ve her $\lambda$ bölüntüsü için
$$ \dim S_\lambda(X) = \prod_{(i, j) \in \lambda} \frac{t + c(i, j)}{h(i, j)} . $$ {#eq:dlgn-dimension}
:::

*İspatın planı.* Boyut, bir idempotentin izidir ve @prop:dlgn-cycles onu grup cebirinde hesaplar. Orada boyut, $\sum_w t^{\operatorname{cyc}(w)} w$'nin $S^\lambda$ üzerinde etki ettiği skalerin $f^\lambda / n!$ katıdır. @lem:dlgn-product gereğince bu eleman, $t + J_i$'lerin bir çarpımıdır. Skaleri, $S_n$'den $S_{n - 1}$'e kısıtlayarak, her seferinde bir kutuyla buluruz.

::: lemma lem:dlgn-contents (Transpozisyonlar ve içerikler)
$n \geq 1$ olmak üzere $\lambda \vdash n$, $T_n$ de $S_n$'nin bütün transpozisyonlarının toplamı olsun. $T_n$, $S^\lambda$ üzerinde $\sum_{(i, j) \in \lambda} c(i, j)$ skaleri olarak etki eder. $S^\mu$, $S^\lambda$'nın $S_{n - 1}$'e kısıtlanışının bir toplam terimi ise $J_n$ onun üzerinde, $\lambda$'nın $\mu$'de olmayan kutusunun içeriği olarak etki eder.
:::

::: proof
*Adım 1.* $T_n$ elemanı $S_n$ ile değişmelidir. @eq:dlgn-group-algebra gereğince $\operatorname{End}_{S_n}(S^\lambda) = K$'dir, dolayısıyla $T_n$ bir $c_\lambda$ skaleri olarak etki eder. Onu bulmak için şekli $\lambda$ olan bir $T$ tablosu ve onun $e_T = \sum_{q \in C_T} \operatorname{sgn}(q) \{q T\}$ politabloidini (@def:ytab-polytabloid) alırız; burada $C_T$ ve $R_T$ sütun grubu ve satır grubudur. $\{T\}$'nin $e_T$ içindeki katsayısı $1$'dir. Demek ki $c_\lambda$, $\{T\}$'nin $\tau e_T = \sum_q \operatorname{sgn}(q) \{\tau q T\}$ içindeki katsayısının $\tau$ transpozisyonları üzerinden toplamıdır. Ancak ve ancak $r = \tau q$, $R_T$'nin içindeyse $\{\tau q T\} = \{T\}$ olur. $R_T \cap C_T = 1$ olduğundan her $\tau$ için böyle en çok bir $q$ vardır. $\tau = (a \ \ b)$ olsun.

- $a$ ve $b$, $T$'nin aynı satırındaysa $q = 1$ işe yarar. Katsayı $1$'dir.
- Aynı sütundalarsa $q = \tau$ işe yarar. Katsayı $-1$'dir.
- Aksi hâlde böyle bir $q$ yoktur ve katsayı $0$'dır. $\tau = q r^{-1}$ olduğunu varsayalım. Burada $r^{-1}$ her sayıyı satırında, $q$ ise her sayıyı sütununda tutar. $a$, $i$ satırında ve $b$, $j$ sütununda olsun. O zaman $x = r^{-1}(a)$, $i$ satırındadır ve $q(x) = b$ olduğundan $j$ sütunundadır. Demek ki $x \neq a$ ve $x \neq b$'dir ve $\tau(x) = x$ olur. $r^{-1}(x)$ sayısı $i$ satırındadır ve $q$ onu $x$'e gönderdiğinden $j$ sütunundadır. Demek ki $r^{-1}(x) = x = r^{-1}(a)$ olur. Bu, $x \neq a$ ile çelişir.

Demek ki $c_\lambda$, aynı satırdaki ikililerin sayısından aynı sütundaki ikililerin sayısının çıkarılmasıdır. $(i, j)$ kutusunun solunda $j - 1$, üstünde $i - 1$ kutu vardır. Buna göre $c_\lambda = \sum ((j - 1) - (i - 1)) = \sum c(i, j)$ olur.

*Adım 2.* $T_0 = T_1 = 0$ olmak üzere, $K[S_n]$ içinde $J_n = T_n - T_{n - 1}$'dir. Adım 1 gereğince $T_n$, $S^\mu \subseteq S^\lambda$ üzerinde $c_\lambda$ olarak, $T_{n - 1}$ ise $c_\mu$ olarak etki eder. Dallanma kuralı gereğince $\mu$, bir kutusu eksik $\lambda$'dır ve $c_\lambda - c_\mu$ bu kutunun içeriğidir. $n = 1$ için ikisi de $0$'dır.
:::

*@thm:dlgn-dimension için ispat.* $z = \sum_w t^{\operatorname{cyc}(w)} w \in K[S_n]$ yazın. Eşlenik permütasyonların devir sayıları aynı olduğundan $z$, $S_n$ ile değişmelidir.

*Adım 1: kategoriden grup cebirine.* Yukarıdaki $\iota$ ve $\pi$ ile $\dim S_\lambda(X) = \operatorname{tr}(\pi \iota) = \operatorname{tr}(\iota \pi) = \operatorname{tr}(P(e_\lambda))$ olur. $e_\lambda = \sum_w e(w) \, w$ olsun. @prop:dlgn-cycles gereğince
$$ \dim S_\lambda(X) = \sum_w e(w) \, t^{\operatorname{cyc}(w)} . $$
$\operatorname{cyc}(w^{-1}) = \operatorname{cyc}(w)$ olduğundan bu toplam, $1 \in S_n$'nin $e_\lambda z$ çarpımındaki katsayısıdır.

*Adım 2: 1'in katsayısı.* $w \neq 1$ için, $K[S_n]$ üzerinde $w$ ile çarpma hiçbir taban elemanını sabit bırakmaz. Demek ki her $a \in K[S_n]$ için, $K[S_n]$ üzerinde $a$ ile çarpmanın izi 1'in katsayısının $n!$ katıdır. @eq:dlgn-group-algebra gereğince $K[S_n]$, her $S^\mu$'nün $f^\mu$ kopyasının toplamıdır. $e_\lambda z$ elemanı $\mu \neq \lambda$ için $S^\mu$ üzerinde $0$ olarak etki eder. $z$, $S^\lambda$ üzerinde $z_\lambda$ skaleri olarak etki etsin. O zaman $e_\lambda z$, $S^\lambda$ üzerinde, izi $z_\lambda$ olan $z_\lambda E^\lambda_{11}$ olarak etki eder. Demek ki
$$ \dim S_\lambda(X) = \frac{f^\lambda}{n!} \, z_\lambda = \frac{z_\lambda}{\prod_{(i, j) \in \lambda} h(i, j)} , $$
burada ikinci eşitlik kanca uzunluğu formülünden (@thm:ytab-hook-length) gelir.

*Adım 3: skaler.* $z_\lambda = \prod_{(i, j) \in \lambda} (t + c(i, j))$ olduğunu $n$ üzerinde tümevarımla gösteririz. $n = 0$ için her iki yan $1$'dir. $n > 0$ için $S^\lambda$'nın $S_{n - 1}$'e kısıtlanışının bir $S^\mu$ toplam terimini alın. @lem:dlgn-product gereğince, $z'$, $S_{n - 1}$ için olan $z$ elemanı olmak üzere, $z = z' (t + J_n)$'dir. @lem:dlgn-contents gereğince $t + J_n$, $S^\mu$ üzerinde, $c$, $\mu$'de olmayan kutunun içeriği olmak üzere, $t + c$ olarak etki eder. Tümevarım gereğince $z'$, $S^\mu$ üzerinde, $t + c(i, j)$'lerin $\mu$'nün kutuları üzerinden çarpımı olarak etki eder.

::: example ex:dlgn-three-factors (Üç çarpan)
$n = 3$ için şekiller $(3)$, $(2, 1)$ ve $(1^3)$'tür; içerikleri sırasıyla $0, 1, 2$, sonra $0, 1, -1$, sonra $0, -1, -2$'dir. Kanca uzunluklarının çarpımları $6$, $3$ ve $6$'dır. Bu şunu verir:

| $t$ | $\frac{1}{6} t(t + 1)(t + 2)$ | $\frac{1}{3} t(t + 1)(t - 1)$ | $\frac{1}{6} t(t - 1)(t - 2)$ |
|---|---|---|---|
| $2$ | $4$ | $2$ | $0$ |
| $-1$ | $0$ | $0$ | $-1$ |
| $\frac{1}{2}$ | $\frac{5}{16}$ | $-\frac{1}{8}$ | $\frac{1}{16}$ |

Her satırda birinci sayının, ikincinin iki katının ve üçüncünün toplamı, @eq:dlgn-schur-decomposition formülünün gerektirdiği gibi, $t^3$'tür. $t = \frac{1}{2}$ için bu, $\frac{5}{16} - \frac{4}{16} + \frac{1}{16} = \frac{1}{8}$'dir.
:::

## Hangi Schur funktörleri sıfır verir?

::: corollary cor:dlgn-rows (Bir vektör uzayının Schur funktörleri)
$K$'nin karakteristiği 0 olsun. O zaman ancak ve ancak $\lambda$'nın en çok $d$ satırı varsa $S_\lambda(K^d) \neq 0$ olur.
:::

::: proof
$S_\lambda(K^d)$ uzayının boyutu bir doğal sayıdır ve $K$'nin karakteristiği 0'dır. Demek ki uzay ancak ve ancak @eq:dlgn-dimension $t = d$ için $0$ veriyorsa, yani bir kutunun içeriği $-d$ ise $0$'dır. $d + 1$ satırındaki ilk kutunun içeriği budur. $\lambda$'nın en çok $d$ satırı varsa her kutu için $j - i \geq 1 - d$ olur.
:::

Bir süper uzay için boyut yetmez. $V$'nin paritesi çift olan $p$ ve paritesi tek olan $q$ taban vektörü olsun. $V$'nin *$p|q$ boyutlu* olduğunu söyleriz. $p|q = 1|1$ için $t = 0$'dır ve @eq:dlgn-dimension her $\lambda \neq \varnothing$ için $0$ verir. Ama $V \otimes V \neq 0$'dır. Cevap bilinmektedir ve onu ispatsız ifade ediyoruz: ancak ve ancak $\lambda$, $(p + 1, q + 1)$ kutusunu içermiyorsa $S_\lambda(V) \neq 0$ olur [@berelleregev1987]; ayrıca bakınız: [@deligne2002, Sonuç 1.9]. Demek ki $\lambda$'nın şekli, @fig:dlgn-hook-shape içindeki gibi, $p$ satır ile $q$ sütunun birleşimindedir. $q = 0$ için bu, @cor:dlgn-rows, $p|q = 0|1$ için ise @ex:dlgn-odd-line sonucudur.

::: figure fig:dlgn-hook-shape {fig=f14-dlgn-hook-shape width=0.85}
$p|q = 2|1$ için kural. Boyalı bölgenin iki sonsuz satırı ve bir sonsuz sütunu vardır. Soldaki $(5, 3, 1, 1)$ diyagramı bölgeye sığar, dolayısıyla Schur funktörü $2|1$ boyutlu bir süper uzayı sıfırlamaz. Sağdaki $(4, 2, 2)$ diyagramı işaretlenmiş $(3, 2)$ kutusunu içerir ve Schur funktörü uzayı sıfırlar.
:::

::: check chk:dlgn-schur
1. $\lambda = (2, 2)$ için $\dim S_\lambda(X)$'i hesaplayın. Hangi $t$'ler için $0$'dır?
2. $J_3$, $S^{(2, 1)}$'in $e_{12|3}, e_{13|2}$ tabanı üzerinde nasıl etki eder? Özdeğerlerini önce @lem:dlgn-contents ile bulun.
3. $\lvert \lambda \rvert \leq 4$ olan hangi Schur funktörleri $1|1$ boyutlu bir süper uzayı sıfırlar?
:::
