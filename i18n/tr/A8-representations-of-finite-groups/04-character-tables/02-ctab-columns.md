---
title: "Sütun ortogonalliği"
source: content/A8-representations-of-finite-groups/04-character-tables/02-ctab-columns.md
source_hash: "54992695"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İkinci ortogonallik bağıntısı

Tablonun satırları, Bölüm 3'ün, her sınıfı büyüklüğüyle ağırlıklandıran iç çarpımı için ortonormaldir. $C_1, \dots, C_r$ sınıfları ve $g_k \in C_k$ ile açık yazılınca @thm:chor-orthogonality şunu söyler:
$$ \sum_{k=1}^{r} |C_k|\,\chi_i(g_k)\overline{\chi_j(g_k)} = |G|\,\delta_{ij} . $$
Sütunlar aynı türden, ama hiç ağırlık içermeyen bir bağıntıyı sağlar; buna **sütun ortogonallik bağıntısı** (column orthogonality relation) denir.

::: theorem thm:ctab-column-orthogonality (Sütun ortogonalliği) {lean="none: the proof needs that the irreducible characters form a basis of the class functions, which Mathlib does not have, and is left to a later pass"}
$g, h \in G$ olsun. O zaman
$$ \sum_{\chi \in \operatorname{Irr}(G)} \chi(g)\overline{\chi(h)} = \begin{cases} |C_G(g)| & \text{eğer } h \text{ şununla eşlenikse: } g, \\ 0 & \text{değilse.} \end{cases} $$
:::

::: proof
$X$ tablo, $D$ elemanları $|C_1|, \dots, |C_r|$ olan köşegen matris, $X^*$ da $X$'in eşlenik devriği olsun. Yukarıdaki satır bağıntısı $XDX^* = |G|I$ der. Demek ki $X$ tersinirdir ve $|G|^{-1}DX^*$, $X$'in bir sağ tersidir. Bir kare matrisin sağ tersi aynı zamanda sol tersidir, dolayısıyla $DX^*X = |G|I$ olur. Bu eşitliğin $(k, l)$ elemanı şöyle okunur:
$$ |C_k|\sum_{i=1}^{r}\overline{\chi_i(g_k)}\chi_i(g_l) = |G|\,\delta_{kl} . $$
@prop:act-class-size gereğince $|G|/|C_k| = |C_G(g_k)|$'dir. $g = g_l$ ve $h = g_k$ alalım. İki taraf da yalnızca $g$ ve $h$'nin sınıflarına bağlı olduğundan bu, teoremi ispatlar.
:::

İspatın daha kısa bir biçimi vardır. $U$, elemanları
$$ U_{\chi C} = \chi(g_C)\sqrt{|C|/|G|} , $$
olan $r \times r$ matris olsun; her $\chi \in \operatorname{Irr}(G)$ için bir satırı, her $C$ sınıfı için bir sütunu vardır. Satır bağıntısı $UU^* = I$, sütun bağıntısı $U^*U = I$ der. Bir kare matris için bunların her biri ötekini gerektirir. Demek ki ağırlıklı $U$ tablosu üniter bir matristir. @exr:ctab-column-proof, sınıf fonksiyonlarının tabanı yoluyla ikinci bir ispat verir.

## Sütunlardan merkezleyenler

$h = g$ alın. O zaman teorem, $g$'nin sütunu boyunca $|\chi(g)|^2$ karelerinin toplamının $|C_G(g)|$ olduğunu söyler. Demek ki tablo her merkezleyenin mertebesini, onunla birlikte her sınıfın $|G|/|C_G(g)|$ büyüklüğünü verir. Birinci sütun $|C_G(1)| = |G| = \sum_\chi \chi(1)^2$, yani @cor:chor-sum-squares formülünü verir. @fig:ctab-columns bunu $S_4$ için yapar.

::: figure fig:ctab-columns {fig=a8-ctab-columns width=0.95}
$S_4$ için sütun ortogonalliği. Beş sütun boyunca karelerin toplamları $24, 4, 8, 3, 4$'tür ve $24/|C|$'ye, yani merkezleyenlerin mertebelerine eşittir. Ayraçla birleştirilen iki sütunun çarpımlarının toplamı $0$'dır. Sağda: ağırlıklı $U$ tablosu üniterdir.
:::

$(1\ 2)$'nin sütunu $1 + 1 + 0 + 1 + 1 = 4$ verir. $(1\ 2)$'nin merkezleyeni $\{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$'tür ve sınıfının $24/4 = 6$ elemanı vardır. $(1\ 2)(3\ 4)$'ün sütunu $1 + 1 + 4 + 1 + 1 = 8$ verir; merkezleyeni, mertebesi $8$ olan bir dihedral gruptur. $(1\ 2\ 3)$'ün sütunu $3$ verir ve merkezleyeni $\langle (1\ 2\ 3) \rangle$'tür.

Farklı sütunlar ortogonaldir. $(1\ 2)$ ve $(1\ 2\ 3\ 4)$ için toplam $1 \cdot 1 + (-1)(-1) + 0 \cdot 0 + 1 \cdot (-1) + (-1) \cdot 1 = 0$'dır. İki sonucu belirtmeye değer.

- Farklı sınıfların sütunları farklıdır, çünkü ortogonaldirler ve $0$ değildirler. Demek ki tablo sınıfları birbirinden ayırt eder.
- @prop:chor-basic gereğince $g^{-1}$'in sütunu, $g$'nin sütununun karmaşık eşleniğidir. Demek ki $g$ ile $g^{-1}$ ancak ve ancak $g$'nin sütunu gerçek ise eşleniktir.

İkinci nokta, $S_4$'ün her elemanının tersiyle eşlenik olduğunu gösterir; bunu Kısım 4.1'de doğrudan görmüştük. $A_4$'te $(1\ 2\ 3)$'ün sütunu gerçek değildir, bu yüzden $(1\ 2\ 3)$ ile $(1\ 3\ 2)$, $A_4$'te eşlenik değildir.

## Bir tabloyu bitirme

Bir satır dışında bütün satırların bilindiğini varsayalım. Eksik karaktere $\psi$ diyelim. $\psi(1)^2 = |G| - \sum_{\chi \ne \psi}\chi(1)^2$ olduğundan derecesi birinci sütundan gelir. $g \ne 1$ için $1$'in ve $g$'nin sütunları ortogonaldir; bu şunu verir:
$$ \psi(g) = -\frac{1}{\psi(1)}\sum_{\chi \ne \psi}\chi(1)\chi(g) . $$
Bu, Kısım 4.1'de $\chi_2$'yi veren adımdır. İki ya da daha çok satır eksik olduğunda sütunlar yine de eksik satırlar üzerinden $\sum \chi(g)\overline{\chi(h)}$ değerlerini verir ve bunlar çoğu kez yalnızca az sayıda seçenek bırakır. @exr:ctab-s3-last-row, $S_3$'ün son satırını bu yolla ister.

Formül, eksik satırın bir karakter olduğunu ispatlamaz. Yalnızca şunu söyler: öteki satırlar indirgenemez karakterler ise ve tablonun bir satırı daha varsa o satır $\psi$'dir. Satır sayısı sınıf sayısıdır, bu yüzden kaç satırın eksik olduğunu her zaman biliriz.

::: check chk:ctab-columns
1. $(1\ 2\ 3\ 4)$'ün sütununu kullanarak $S_4$'teki merkezleyeninin mertebesini bulun ve merkezleyenin adını söyleyin.
2. Birinci sütunu kullanarak, sonlu bir grubun ancak ve ancak her indirgenemez karakterinin derecesi $1$ ise değişmeli olduğunu gösterin.
3. Mertebesi $8$ olan bir grubun beş sınıfı vardır. İndirgenemez karakterlerinin dereceleri nedir?
:::
