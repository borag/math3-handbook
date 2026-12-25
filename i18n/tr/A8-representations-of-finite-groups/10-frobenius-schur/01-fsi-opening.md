---
title: "Hangi temsiller gerçektir"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/01-fsi-opening.md
source_hash: "397a21cd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tablosu aynı olan iki grup

$D_4$, @sec:rgal-examples kısmındaki gibi, köşeleri $(\pm 1, 0)$ ve $(0, \pm 1)$ olan kare üzerinde etki etsin. $r$ dönmesi ve $s$ yansıması şu gerçek matrislerle etki eder:
$$ \rho(r) = \begin{pmatrix} 0 & -1 \\ 1 & 0 \end{pmatrix}, \qquad \rho(s) = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}. $$
Karakteri $1$, $r^2$, $r$, $s$ ve $rs$'nin sınıfları üzerinde $\psi = (2, -2, 0, 0, 0)$'dır. $Q_8$ kuaterniyon grubunun derecesi $2$ olan bir temsili vardır; matrisleri şunlardır:
$$ \sigma(i) = \begin{pmatrix} i & 0 \\ 0 & -i \end{pmatrix}, \qquad \sigma(j) = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}, \qquad \sigma(k) = \begin{pmatrix} 0 & i \\ i & 0 \end{pmatrix}. $$
Karakteri $1$, $-1$, $i$, $j$ ve $k$'nin sınıfları üzerinde $(2, -2, 0, 0, 0)$'dır. @prop:ctab-d4-q8 önermesindeki eşleme altında iki karakter eşittir. @fig:fsi-opening iki grubu yan yana gösterir.

Bir taban değişikliği $\sigma$'nın matrislerini gerçek yapabilir mi? Bütün $P\sigma(g)P^{-1}$'lerin gerçek olduğunu varsayın. @thm:msk-invariant-inner-product teoremindeki gibi gerçek bir iç çarpımın ortalamasını alarak, bu matrislerin $O(2)$ ortogonal grubunda olduğunu kabul edebiliriz. $\pm\sigma(i)$, $\pm\sigma(j)$, $\pm\sigma(k)$ altı matrisi birbirinden farklıdır ve mertebeleri $4$'tür, dolayısıyla $O(2)$'nin mertebesi $4$ olan altı elemanı olurdu. $O(2)$'nin determinantı $-1$ olan bir elemanı, mertebesi $2$ olan bir yansımadır. Determinantı $1$ olan bir eleman bir dönmedir ve yalnızca $\pm \pi/2$ açılı dönmelerin mertebesi $4$'tür. Demek ki $O(2)$'nin mertebesi $4$ olan tam olarak iki elemanı vardır; bu bir çelişkidir. O hâlde hiçbir taban $\sigma$'yı gerçek yapmaz.

Tablo bu farkı göremez, ama kareleri saymak onu gösterir. $D_4$'te $x^2 = 1$ olan elemanlar $1$, $r^2$ ve dört yansımadır. $Q_8$'de bunlar $1$ ve $-1$'dir. @sec:fsi-square-roots kısmı bu sayıları tiplere bağlar.

## Üç tip

Gerçek matrislerle verilen bir temsilin karakteri gerçek değerlidir. Karşıtı $Q_8$ için geçerli değildir, dolayısıyla üç durum vardır.

::: definition def:fsi-type (Gerçek, karmaşık ve kuaterniyonik tip)
$V$, $G$'nin $\mathbb{C}$ üzerinde, karakteri $\chi$ olan bir indirgenemez temsili olsun.

1. $V$'nin bir tabanı bütün $\rho(g)$ matrislerini gerçek yapıyorsa $V$, **gerçek tip**lidir (real type).
2. $\chi$ gerçek değerli değilse $V$, **karmaşık tip**lidir (complex type).
3. $\chi$ gerçek değerliyse ve $V$ gerçek tipli değilse $V$, **kuaterniyonik tip**lidir (quaternionic type).
:::

::: lean def:fsi-type
:::

Her indirgenemez temsilin tam olarak bir tipi vardır. $V$'nin tipine $\chi$'nin tipi de deriz. Aşikâr karakter gerçek tiplidir; değerleri $\pm 1$ olan her karakter de öyledir. Yukarıdaki akıl yürütmeye göre $D_4$'ün $\psi$ karakteri gerçek tipli, $Q_8$'in $\psi$ karakteri kuaterniyonik tiplidir. Bu ad @thm:fsi-real-realizable teoreminden gelir: kuaterniyonik tipli bir temsil, $\mathbb{H}$ kuaterniyonları üzerinde bir modüldür.

$C_3 = \langle g \rangle$ devirli grubunun karakterleri $1$, $\chi_1$ ve $\chi_2$'dir; burada $\omega = e^{2\pi i/3}$ olmak üzere $\chi_1(g) = \omega$ ve $\chi_2(g) = \omega^2$'dir. Son ikisi karmaşık tiplidir. Toplamları, düzlemin $2\pi/3$ açılı dönmesinin karakteridir:
$$ R = \begin{pmatrix} -\frac{1}{2} & -\frac{\sqrt 3}{2} \\ \frac{\sqrt 3}{2} & -\frac{1}{2} \end{pmatrix}, \qquad \operatorname{tr} R = -1 = \omega + \omega^2 . $$
$R$'nin gerçek özvektörü olmadığından bu temsil $\mathbb{R}$ üzerinde indirgenemezdir. $\mathbb{C}$ üzerinde ise, @fig:fsi-rotation içinde görüldüğü gibi, $\omega$ ve $\omega^2$'nin özvektör doğrularına ayrılır. Bölüm 2 bu örnekle @sec:msk-fields kısmında karşılaştı.

::: figure fig:fsi-rotation {fig=a8-fsi-rotation width=0.9}
Sol: mertebesi $3$ olan $R$ dönmesi $\mathbb{R}^2$'nin her doğrusunu yerinden oynatır. Sağ: $\mathbb{C}$ üzerinde $(1, -i)$ ve $(1, i)$'nin gerdiği doğrular değişmezdir ve $R$ bunları $\omega$ ve $\omega^2$ ile çarpar.
:::

Demek ki $\mathbb{R}$ üzerinde indirgenemez olan gerçek bir temsil, $\mathbb{C}$ üzerinde karmaşık tipli iki temsile ayrılabilir. @sec:fsi-real-algebra kısmı, bunun, her tip için bir tane olmak üzere, olabilecek üç şeyden biri olduğunu gösterir.

::: check chk:fsi-opening
1. $S_3$'ün işaret karakterinin tipini bulun.
2. $D_4$'ün mertebesi $4$ olan her elemanının $r$ ya da $r^3$ olduğunu gösterin.
3. $\chi$ karmaşık tipli olsun. $\overline{\chi}$'nin, $\chi$'den farklı bir indirgenemez karakter olduğunu gösterin.
:::
