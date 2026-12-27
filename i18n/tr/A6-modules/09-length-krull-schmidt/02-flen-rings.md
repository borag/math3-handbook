---
title: Değişmeli olmayan halkalar
source: content/A6-modules/09-length-krull-schmidt/02-flen-rings.md
source_hash: "296580f7"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Sol ve sağ

Bir $R$ halkası kendi üzerinde bir sol modüldür ve alt modülleri sol idealleridir. Aynı halka kendi üzerinde bir sağ modüldür ve alt modülleri sağ idealleridir.

::: definition def:flen-left-artinian (Sol ve sağ zincir koşulları)
Bir $R$ halkası, kendi üzerinde sol modül olarak Noether (Artin) ise *sol Noether* (*sol Artin*) halkadır. Kendi üzerinde sağ modül olarak Noether (Artin) ise *sağ Noether* (*sağ Artin*) halkadır.
:::

::: lean def:flen-left-artinian
:::

Bir sağ $R$-modül, $R^{\mathrm{op}}$ karşıt halkası üzerinde bir sol modüldür (@prop:lmod-right-is-left). Bu yüzden @sec:flen-chains sağ modüller için de geçerlidir ve $R$ ancak ve ancak $R^{\mathrm{op}}$ sol Artin ise sağ Artin'dir. Değişmeli bir halkada sol ve sağ idealler, ideallerin ta kendisidir ve iki koşul da A4'teki koşullardır. Genel durumda iki taraf birbirinden farklı olabilir.

## Yalnızca bir tarafta Noether olan halka

$R$,
$$ \begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \qquad (a \in \mathbb{Z},\ b, c \in \mathbb{Q}) , $$
matrislerinin halkası olsun. Toplam ve çarpım olağan toplam ve çarpımdır. Bu tür iki matrisin çarpımının elemanları $aa'$, $ab' + bc'$ ve $cc'$ olur, yani çarpım yine $R$ içindedir.

::: proposition prop:flen-left-not-right (Yalnızca sağda Noether) {lean="none: the proof needs a description of the one-sided ideals of the triangular ring, a long argument that is not in Lean yet"}
Yukarıdaki $R$ halkası sağ Noether'dir ve sol Noether değildir. Ne sol Artin ne de sağ Artin'dir.
:::

::: proof
$\mathbb{Q}$'nun bir $B$ alt grubu için, $a = c = 0$ ve $b \in B$ olan matrislerin kümesi $L_B$ olsun. Soldan çarpma şunu verir:
$$ \begin{bmatrix} a & b' \\ 0 & c \end{bmatrix} \begin{bmatrix} 0 & b \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & ab \\ 0 & 0 \end{bmatrix} , $$
ve $a \in \mathbb{Z}$ olduğundan $ab \in B$ olur. Demek ki $L_B$ bir sol idealdir. $\mathbb{Z} \subset \frac{1}{2}\mathbb{Z} \subset \frac{1}{4}\mathbb{Z} \subset \cdots$ zinciri sonsuza kadar yükselen sol idealler verir. $\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$ zinciri de sonsuza kadar alçalan sol idealler verir. Sonra, $a \in 2^k\mathbb{Z}$ olan matrisler bir $J_k$ sağ idealini oluşturur, çünkü bir çarpımın köşe elemanı $aa'$ olur. $J_0 \supset J_1 \supset \cdots$ zinciri durmaz.

Şimdi $R$'nin sağ Noether olduğunu gösterelim. $P$, $c = 0$ olan matrislerin sağ ideali, $Q$ da $a = b = 0$ olanların sağ ideali olsun. O zaman $R = P \oplus Q$ olur. $Q$ üzerinde sağdan çarpma, $c$'nin $\mathbb{Q}$'nun elemanlarıyla çarpılmasıdır. Bu yüzden $Q$'nün alt modülleri $0$ ve $Q$'dür. $P$ içinde $a = 0$ olan matrisler bir $P_0$ alt modülü oluşturur. $P_0$'ın alt modülleri yine $0$ ve $P_0$'dır. $P/P_0 \cong \mathbb{Z}$ içinde sağdan çarpma, $a$'nın tam sayılarla çarpılmasıdır, bu yüzden alt modüller $\mathbb{Z}$'nin idealleridir. $Q$, $P_0$ ve $P/P_0$'ın hepsi Noether'dir. O hâlde $R$, iki kez kullanılan @prop:flen-extension gereğince Noether'dir.
:::

@fig:flen-left-right iki çeşit ideali gösteriyor. Sol idealler $b$'yi, uzun zincirleri olan $\mathbb{Z}$-modül $\mathbb{Q}$'nun bir elemanı olarak görür. Sağ idealler $b$'yi, basit olan $\mathbb{Q}$-modül $\mathbb{Q}$'nun bir elemanı olarak görür.

::: figure fig:flen-left-right {fig=a6-flen-left-right width=0.9}
$a \in \mathbb{Z}$ ve $b, c \in \mathbb{Q}$ olan üst üçgen matrislerin $R$ halkası. Solda: $B = \mathbb{Z}, \frac{1}{2}\mathbb{Z}, \frac{1}{4}\mathbb{Z}, \dots$ için $L_B$ sol idealleri sonsuza kadar yükselir, çünkü soldaki çarpan $b$'yi bir tam sayıyla çarpar. Sağda: $P$ sağ idealinin $P \supset P_0 \supset 0$ zinciri vardır. Burada $P/P_0 \cong \mathbb{Z}$ Noether'dir ve $P_0 \cong \mathbb{Q}$ basittir, çünkü sağdaki çarpan $b$'yi herhangi bir rasyonel sayıyla çarpar.
:::

## Sonlu boyutlu cebirler

$k$ bir cisim olsun. $k$ üzerinde sonlu boyutlu bir $k$-cebiri $A$, sol ve sağ Noether ve Artin'dir. Gerçekten, her sol ya da sağ ideal $\lambda \cdot 1$ skalerleri altında kapalıdır, yani bir alt uzaydır. Alt uzayların kesin bir zinciri en çok $\dim A + 1$ terimlidir. Bu, $M_n(k)$ matris halkası için, $n \times n$ üst üçgen matrislerin $T_n(k)$ halkası için ve sonlu bir grubun $k[G]$ grup cebiri için geçerlidir. @cor:flen-finitely-generated gereğince, böyle bir cebir üzerindeki her sonlu üreteçli modül Noether ve Artin'dir.

Bir bölme halkası $D$ üzerindeki $M_n(D)$ için de aynısı geçerlidir. $M_n(D)$'nin bir $L$ sol ideali, $dI$ skaler matrisleriyle soldan çarpma altında kapalıdır. Bu yüzden $L$, $M_n(D) \cong D^{n^2}$ içinde $D$ üzerinde bir alt uzaydır. Aşağıdaki @prop:flen-vector-space gereğince, $D^m$'in alt uzaylarının kesin bir zinciri en çok $m + 1$ terimlidir. Sağ idealler için $D$'nin sağ etkisini kullanın.

::: check chk:flen-rings
1. $R'$, $a, b \in \mathbb{Q}$ ve $c \in \mathbb{Z}$ olan üst üçgen matrislerin halkası olsun. $R'$ içinde $L_B$ gibi bir sağ ideal bulun ve $R'$'nin hangi tarafta Noether olduğuna karar verin.
2. $M_2(\mathbb{Z})$ halkası sol Noether midir? Sol Artin midir?
3. $T_2(k)$ halkasının $E_{12}$ matrisini içeren sol ideallerini bulun.
:::
