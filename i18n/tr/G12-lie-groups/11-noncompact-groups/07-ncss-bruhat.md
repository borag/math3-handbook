---
title: "Parabolik alt gruplar ve Bruhat ayrışımı"
source: content/G12-lie-groups/11-noncompact-groups/07-ncss-bruhat.md
source_hash: "1e5436b8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir matrisi, bir satırı daha yukarıdaki bir satıra ve bir sütunu daha sonraki bir sütuna ekleyen işlemlerle sadeleştiriyoruz. Geriye bir permütasyon kalır. Bu kısım onun ne anlama geldiğini bulur.

$M = Z_K(\mathfrak{a})$ ve $B = MAN$ olsun. $SL(n, \mathbb{R})$ için $M$ grubu, elemanları $\pm1$ olan köşegen matrislerden oluşur ve $B$, determinantı $1$ olan bütün üst üçgen matrislerin grubudur.

::: definition def:ncss-parabolic (Standart parabolik alt gruplar) {lean="none: the definition uses a base of the restricted root system, which this library has not defined yet"}
$I$, $\{\alpha_1, \dots, \alpha_r\}$ tabanının bir alt kümesi ve $\Phi_I$, $I$'nın gerdiği uzaydaki kısıtlanmış köklerin kümesi olsun. Şunlar tanımlansın:
$$ \mathfrak{q}_I = \mathfrak{g}_0 \oplus \bigoplus_{\alpha \in \Phi^+ \cup \Phi_I} \mathfrak{g}_\alpha , \qquad P_I = \{ g \in G : \operatorname{Ad}(g)\mathfrak{q}_I = \mathfrak{q}_I \} . $$ {#eq:ncss-parabolic}
$P_I$ gruplarının her birine $G$'nin bir **standart gerçek parabolik alt grup**u (standard real parabolic subgroup) ya da kısaca standart parabolik alt grubu denir.
:::

::: proposition prop:ncss-parabolic (En küçük ve en büyük) {lean="none: the statement uses standard parabolic subgroups, which this library has not defined yet"}
$P_I$, Lie cebiri $\mathfrak{q}_I$ olan kapalı bir alt gruptur. Boş küme için $B = MAN$, tabanın tamamı için $G$'dir.
:::

::: proof
$P_I$'nın Lie cebiri $\{X : [X, \mathfrak{q}_I] \subseteq \mathfrak{q}_I\}$'dır. $\mathfrak{q}_I$ alt cebirini içerir. $\operatorname{ad}\mathfrak{a}$ onu korur, dolayısıyla daha büyükse, $\mathfrak{q}_I$'nın içinde olmayan bir $\mathfrak{g}_\beta$ uzayından bir $E \ne 0$ içerir. $\beta(H) = 1$ olan $H \in \mathfrak{a}$ için $[E, H] = -E \notin \mathfrak{q}_I$ elde ederiz; bu bir çelişkidir. $I$ tabanın tamamıysa $\mathfrak{q}_I = \mathfrak{g}$'dir.

$I$ boş olsun. @lem:ncss-root-spaces gereğince $M$, $A$ ve $N$ grupları $P_I$'nın içindedir. $g = kan \in P_I$ olsun. O zaman $k \in P_I$'dır. $\operatorname{Ad}(k)$, $\theta$ ile değişmeli olduğundan $\mathfrak{q}_I \cap \theta\mathfrak{q}_I = \mathfrak{g}_0$'ı ve $\mathfrak{g}_0 \cap \mathfrak{p} = \mathfrak{a}$'yı korur. Demek ki $k \in N_K(\mathfrak{a})$'dır ve $\Phi^+$'daki kökleri permüte eder. Dolayısıyla $\mathfrak{a}^+$ odasını korur. @thm:ncss-restricted-system gereğince $\mathfrak{a}$ üzerinde $W$'nin bir elemanıyla etki eder ve $\mathfrak{a}^+$'yı koruyan biricik böyle eleman $1$'dir. Demek ki $k \in M$'dir.
:::

$SL(n, \mathbb{R})$ için $I$ kümesi, komşu $t_i, t_{i + 1}$'lerden hangilerinin aynı bloğa ait olduğunu söyler. O zaman $P_I$, bu bloklar için blok üst üçgen matrislerin grubudur. Bunlardan $2^{n - 1}$ tane vardır.

## Çift yan kümeler {#sec:ncss-double-cosets}

$\mathbb{F}$, $\mathbb{R}$ ya da $\mathbb{C}$ olsun, $G = SL(n, \mathbb{F})$ olsun ve $B$, $G$'deki bütün üst üçgen matrislerin grubu olsun. $1, \dots, n$'nin bir $w$ permütasyonu için $\dot we_j = \pm e_{w(j)}$ olan bir $\dot w \in G$ matrisi seçin. $BwB = B\dot wB$ kümesi işaretlere bağlı değildir. $w$'nin bir *inversiyon*u, $w(i) > w(j)$ olan bir $i < j$ ikilisidir ve $\ell(w)$ inversiyonların sayısıdır. Bir $g$ matrisi için $r_{ij}(g)$, satırları $i, \dots, n$ ve sütunları $1, \dots, j$ olan *sol alt* köşesinin rankı olsun. $i = n + 1$ için ve $j = 0$ için $0$'dır.

::: theorem thm:ncss-bruhat ($SL(n)$'nin Bruhat ayrışımı) {lean="none: the proof is long and is left to a later pass"}
1. $SL(n, \mathbb{F})$, $n!$ tane $w$ permütasyonu üzerinden $BwB$ kümelerinin ayrık birleşimidir.
2. Bir $g$ matrisi tam olarak şu $w$ için $BwB$'dedir: $w(j) = i$ ancak ve ancak şu geçerliyse doğrudur:
$$ r_{ij}(g) - r_{i + 1, j}(g) - r_{i, j - 1}(g) + r_{i + 1, j - 1}(g) = 1 . $$ {#eq:ncss-corners}
3. Her $g \in BwB$, tek bir $b \in B$ ile ve $i < k$ olan $u_{ik}$ elemanı, $w^{-1}(i) > w^{-1}(k)$ olmadıkça $0$ olan unipotent üst üçgen matrislerin $N_w$ grubundan tek bir $u$ ile $u\dot wb$'dir. Sıfırdan farklı olabilen elemanların sayısı $\ell(w)$'dir.
:::

Buna, burada gerçek bir Lie grubu olarak $SL(n, \mathbb{F})$ için, **gerçek grubun Bruhat ayrışımı** (Bruhat decomposition of a real group) denir.

::: proof
*Varlık.* $b \in B$ olan $gb$ çarpımı, sütunları ölçekler ve bir sütunun katlarını daha sonraki sütunlara eklersek $g$'den elde edilir. $w(1)$, birinci sütunun sıfırdan farklı en alttaki elemanının satırı olsun. Onu $\dot w$'nin $\pm1$ elemanına ölçekleyin ve $w(1)$ satırının geri kalanı $0$ olana kadar, birinci sütunun katlarını sonraki sütunlardan çıkarın. İkinci sütunla devam edin. Sıfırdan farklı en alttaki elemanı başka bir $w(2)$ satırındadır. İkinci sütunun $w(1)$ satırındaki elemanı $0$'dır, dolayısıyla oradaki sıfırlar kalır. $n$ adımdan sonra $w(j)$ satırının $j$ sütununda $\dot w$'nin elemanı, onun sağında sıfırlar vardır. $j$ sütununda $w(j)$ satırının altındaki bütün elemanlar $0$'dır. Demek ki sonuç $u\dot w$'dir; burada $u$'nun köşegeninde birler vardır. $k = w(j)$ ile $u_{ik}$ elemanı, işaret farkıyla, $i$ satırındaki ve $j$ sütunundaki elemandır. $i \le k$ ve $j \le w^{-1}(i)$ olmadıkça $0$'dır. Demek ki $u \in N_w$'dir. $\det u\dot w = 1$ olduğundan ölçeklemelerin çarpımı $1$'dir. Dolayısıyla $g \in N_w\dot wB$'dir.

*Kümeler birbirinden ayrıktır.* Soldan $B$'nin bir elemanıyla çarpma, bir satıra daha alttaki satırların katlarını ekler ve onu ölçekler. Sağdan çarpma aynı şeyi sütunlarla ve daha önceki sütunlarla yapar. Demek ki ikisi de $r_{ij}$ sayılarını korur. $\dot w$ için $r_{ij}$, $w(l) \ge i$ olan $l \le j$'lerin sayısıdır. Demek ki @eq:ncss-corners eşitliğinin sol tarafı $w(j) = i$ ise $1$, değilse $0$'dır. Dolayısıyla $g$, $w$'yi belirler.

*Teklik.* $\dot wE_{jl}\dot w^{-1} = \pm E_{w(j)w(l)}$'dir. Demek ki $N_w = N \cap \dot wN^-\dot w^{-1}$'dir; burada $N^-$, unipotent alt üçgen matrislerin grubudur. Özel olarak $N_w$ bir gruptur. $u\dot wb = u'\dot wb'$ olsun. O zaman $\dot w^{-1}(u'^{-1}u)\dot w = b'b^{-1}$, $N^- \cap B = \{1\}$'in içindedir. Sıfırdan farklı olabilen $u_{ik}$ elemanları, $w^{-1}(i) > w^{-1}(k)$ olan $i < k$ ikililerine aittir ve bunların sayısı $w$'nin inversiyonlarının sayısıdır.
:::

$G/B$ kümesine *bayrak manifoldu* denir. $gB$ yan kümesi, $V_j$'si $g$'nin ilk $j$ sütununun gerdiği uzay olan $V_1 \subset V_2 \subset \dots \subset \mathbb{F}^n$ bayrağına karşılık gelir. Madde 3 gereğince $n!$ tane $BwB/B$ *hücresi*nin ayrık birleşimidir. $w$'nin hücresi, birebir bir $\mathbb{F}^{\ell(w)} \to G/B$ polinom dönüşümünün görüntüsüdür, dolayısıyla $\mathbb{F}$ üzerindeki boyutu $\ell(w)$'dir.

::: example ex:ncss-flags ($\mathbb{R}^3$'te bayraklar)
Bir bayrak, projektif düzlemin bir $p$ noktası ve ondan geçen bir $L$ doğrusudur. $(p_0, L_0)$, $e_1, e_2, e_3$'ün bayrağı olsun. Altı hücrenin boyutları $0, 1, 1, 2, 2, 3$'tür (@fig:ncss-bruhat). $w$'yi $w(1)w(2)w(3)$ olarak yazıyoruz.

| $w$ | boyut | $(p, L)$ bayrağının konumu |
| --- | --- | --- |
| $123$ | $0$ | $p = p_0$ ve $L = L_0$ |
| $213$ | $1$ | $p \ne p_0$ ve $L = L_0$ |
| $132$ | $1$ | $p = p_0$ ve $L \ne L_0$ |
| $231$ | $2$ | $p \in L_0$, $p \ne p_0$ ve $L \ne L_0$ |
| $312$ | $2$ | $p \notin L_0$ ve $p_0 \in L$ |
| $321$ | $3$ | $p \notin L_0$ ve $p_0 \notin L$ |
:::

::: figure fig:ncss-bruhat {fig=g12-ncss-bruhat width=1.0}
$\mathbb{R}^3$'teki bayrakların altı hücresi. Siyah nokta ve doğru $p_0$ ve $L_0$'dır. Renkli nokta ve doğru, hücrenin bir bayrağıdır.
:::

En büyük hücre, sırayı ters çeviren $w$'ye aittir. Açık ve yoğundur ve sol alt köşelerinin hepsinin rankı en büyük olan $g$'lerden oluşur (@exr:ncss-big-cell).

Genel bir $G$ için aynı teorem, kısıtlanmış köklerin Weyl grubuyla geçerlidir: $G$, $w \in W$ olan $B\dot wB$ kümelerinin ayrık birleşimidir; burada $\dot w \in N_K(\mathfrak{a})$, $w$ olarak etki eder. $w$'nin hücresinin boyutu, $w^{-1}\alpha \notin \Phi^+$ olan $\alpha \in \Phi^+$'lar üzerinden $\sum m_\alpha$'dır. Bunu ispatsız ifade ediyoruz [@bruhat1956; @knapp2023].

::: check chk:ncss-bruhat
1. $n = 2$ için iki $BwB$ kümesini matrisin bir elemanıyla betimleyin.
2. $SL(3, \mathbb{R})$'nin hangi $P_I$'sı $p_0$ noktasını, hangisi $L_0$ doğrusunu sabit bırakır?
3. $\begin{pmatrix} 1 & 2 & 0 \\ 1 & 2 & -1 \\ 0 & 1 & 1 \end{pmatrix}$ matrisinin köşe ranklarını ve $w$'sini hesaplayın.
:::
