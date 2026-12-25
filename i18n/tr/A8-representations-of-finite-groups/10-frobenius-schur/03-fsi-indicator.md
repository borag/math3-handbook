---
title: "Frobenius-Schur göstergesi"
source: content/A8-representations-of-finite-groups/10-frobenius-schur/03-fsi-indicator.md
source_hash: "174bcba3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Gösterge

Kısım 4.8, tabloda kuvvet dönüşümünün, yani $g$'nin sınıfını $g^2$'nin sınıfına gönderen dönüşümün bulunmadığını belirtti (@sec:ctab-limits). Aşağıdaki sayı, tabloyu kare alma dönüşümüyle birlikte kullanır.

::: definition def:fsi-indicator (Frobenius-Schur göstergesi)
$\chi$, $G$'nin bir karakteri olsun. Bunun **Frobenius-Schur göstergesi** (Frobenius-Schur indicator) şudur:
$$ \nu(\chi) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2). $$
:::

::: lean def:fsi-indicator
:::

Sınıflar $C_1, \dots, C_r$ ve $g_t \in C_t$ olmak üzere $\nu(\chi) = \frac{1}{|G|}\sum_t |C_t|\,\chi(g_t^2)$'dir ve $\chi(g_t^2)$, $g_t^2$'nin sınıfının sütunundaki elemandır.

::: theorem thm:fsi-indicator (Gösterge tipi verir) {lean="none: the proof needs the invariant bilinear forms on an irreducible representation and Schur's lemma for them, which is long and left to a later pass"}
$\chi$, $G$'nin bir indirgenemez karakteri olsun. O zaman
$$ \nu(\chi) = \begin{cases} 1 & \text{eğer } \chi \text{ gerçek tipliyse,} \\ 0 & \text{eğer } \chi \text{ karmaşık tipliyse,} \\ -1 & \text{eğer } \chi \text{ kuaterniyonik tipliyse.} \end{cases} $$
:::

::: proof
$V$'nin karakteri $\chi$ olsun; $a$ ve $b$, $V$ üzerindeki değişmez simetrik formların ve değişmez alterne formların uzaylarının boyutları olsun. Bir $B$ formu, $\beta(u \otimes v) = B(u, v)$ olan bir $\beta : V \otimes V \to \mathbb{C}$ doğrusal dönüşümüdür. Form ancak ve ancak $\beta$, $g(u \otimes v) = gu \otimes gv$ olmak üzere, aşikâr temsile giden bir örgüleyen dönüşümse değişmezdir.

$B$ formu ancak ve ancak $\beta$, $\mathrm{Alt}$'ı geren $u \otimes v - v \otimes u$ tensörleri üzerinde sıfırsa simetriktir. A2, @prop:wedge-tensor-square gereğince $V \otimes V = \mathrm{Sym} \oplus \mathrm{Alt}$ olur; yer değiştirme dönüşümü $g$ ile değişmeli olduğundan iki parça da alt temsildir. Demek ki değişmez simetrik formlar $\mathrm{Sym} \to \mathbb{C}$ örgüleyen dönüşümlerine karşılık gelir. $\mathrm{Sym} \cong S^2 V$ olduğundan @prop:chor-hom-dim, $a = \langle \chi_{S^2 V}, 1 \rangle$ verir. Aynı şekilde $b = \langle \chi_{\Lambda^2 V}, 1 \rangle$ olur. @prop:chor-sym-alt gereğince
$$ a - b = \frac{1}{|G|}\sum_{g \in G}\bigl(\chi_{S^2 V}(g) - \chi_{\Lambda^2 V}(g)\bigr) = \frac{1}{|G|}\sum_{g \in G}\chi(g^2) = \nu(\chi). $$
@prop:fsi-form-type gereğince $(a, b)$ ikilisi $(0, 0)$, $(1, 0)$ ya da $(0, 1)$'dir. @prop:fsi-self-dual gereğince ikili ancak ve ancak $\chi$ karmaşık tipliyse $(0, 0)$'dır. @thm:fsi-real-realizable gereğince gerçek tip için $(1, 0)$, kuaterniyonik tip için $(0, 1)$'dir.
:::

@fig:fsi-types üç durumu yan yana koyar. Kuaterniyonik tipli bir temsil $\mathbb{H}$ üzerinde bir modüldür, dolayısıyla derecesi çift sayıdır (@exr:fsi-quaternionic-even). Demek ki derecesi tek sayı olan gerçek değerli indirgenemez bir karakter gerçek tiplidir.

::: figure fig:fsi-types {fig=a8-fsi-types width=0.95}
$D_4$, $C_3$ ve $Q_8$'den örneklerle üç tip. Gerçek: $\nu = 1$ ve simetrik bir form. Karmaşık: $\nu = 0$ ve form yok. Kuaterniyonik: $\nu = -1$, alterne bir form ve $\mathbb{H}$'nin bir etkisi.
:::

## Algoritma

@sec:ctab-dixon kısmındaki algoritma tabloyu ve kare alma dönüşümünü verir; bundan sonra $\nu$ bir toplamdır.

::: algorithm alg:fsi-indicator (Bir tablodan Frobenius-Schur göstergesi)
Girdi: büyüklükleriyle birlikte $C_t$ sınıfları, her $t$ için $g_t^2$'nin sınıfı ve bir $\chi$ karakteri. Çıktı: $\nu(\chi)$.

1. $s = 0$ alın.
2. Her $C_t$ sınıfı için, $\chi$'nin $g_t^2$'nin sınıfındaki değerinin $|C_t|$ katını $s$'ye ekleyin.
3. $s / |G|$'yi döndürün.
:::

```go file=examples/A8/indicator/indicator.go region=indicator
s := characters.Int(chi[0].M, 0)
for c, size := range cl.Size {
    s = s.Add(chi[cl.Square(c)].Scale(big.NewRat(int64(size), 1)))
}
s = s.Scale(big.NewRat(1, int64(len(cl.G.Elems))))
```

Değerler, @alg:ctab-dixon algoritmasındaki gibi, $\mathbb{Q}(\zeta_e)$'nin kesin sayılarıdır. Testler, kitabın her grubu için $\nu$'nün bir tam sayı olduğunu ve ancak ve ancak satır gerçek değilse $0$ olduğunu kontrol eder.

## Beş tablo

$S_3$ için $1$, $(1\ 2)$ ve $(1\ 2\ 3)$'ün sınıflarının büyüklükleri $1$, $3$, $2$'dir ve kareler $1$, $1$ ve $(1\ 2\ 3)$'ün sınıflarındadır. Demek ki
$$ \nu(\chi) = \tfrac{1}{6}\bigl(4\chi(1) + 2\chi((1\ 2\ 3))\bigr) , $$
ve bu, üç indirgenemez karakterin her biri için $1$'dir. $D_4$ için $1$, $r^2$, $r$, $s$, $rs$'nin kareleri $1$, $1$, $r^2$, $1$, $1$'dir. Demek ki $\nu(\chi) = \frac{1}{8}(6\chi(1) + 2\chi(r^2))$'dir ve $D_4$'ün her indirgenemez karakteri için $\nu = 1$ olur. $Q_8$ için $1$, $-1$, $i$, $j$, $k$'nin kareleri $1$, $1$, $-1$, $-1$, $-1$'dir. Demek ki $\nu(\chi) = \frac{1}{8}(2\chi(1) + 6\chi(-1))$ olur. Bu, dört doğrusal karakter için $1$, $\psi$ için $\frac{1}{8}(4 - 12) = -1$'dir.

$A_4$ için (@sec:ctab-small) $(1\ 2)(3\ 4)$'ün karesi $1$, $(1\ 2\ 3)$'ün karesi $(1\ 3\ 2)$'dir. Demek ki $\nu(\chi) = \frac{1}{12}(4\chi(1) + 4\chi((1\ 2\ 3)) + 4\chi((1\ 3\ 2)))$ olur. Bu, $1 + \omega + \omega^2 = 0$ olduğundan, $1$, $\chi_2$, $\chi_3$ ve $\psi$ karakterleri için $1$, $0$, $0$, $1$ verir. $A_5$'in her indirgenemez karakteri için $\nu = 1$'dir (@exr:fsi-a5). @fig:fsi-indicator-tables beş tabloyu $\nu$ sütunuyla birlikte gösterir.

::: figure fig:fsi-indicator-tables {fig=a8-fsi-indicator-tables width=0.95}
$S_3$, $D_4$, $Q_8$, $A_4$ ve $A_5$'in tabloları; sınıfların altında kare alma dönüşümü, sağda $\nu$ vardır. Burada $\varphi = (1 + \sqrt 5)/2$ ve $\varphi' = 1 - \varphi$'dir.
:::

::: check chk:fsi-indicator
1. Herhangi bir grubun aşikâr karakteri için $\nu(1)$'i hesaplayın.
2. $\nu(\overline{\chi}) = \nu(\chi)$ olduğunu gösterin.
3. İndirgenemez bir $\chi$ için $\sum_g \chi(g^2)$'nin $|G|$, $0$ ya da $-|G|$ olduğunu gösterin.
:::
