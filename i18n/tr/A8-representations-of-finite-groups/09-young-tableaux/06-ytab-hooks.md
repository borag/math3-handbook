---
title: "Kanca uzunluğu formülü"
source: content/A8-representations-of-finite-groups/09-young-tableaux/06-ytab-hooks.md
source_hash: "4bbac128"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$f^\lambda$ derecesi standart tabloları sayar ve @sec:symr-lattice kısmındaki indirgeme bağıntısı onu düzey düzey hesaplar. Bu kısım, Frame, Robinson ve Thrall'ın bulduğu kapalı bir formülü, Greene, Nijenhuis ve Wilf'in olasılıksal ispatıyla verir.

## Kancalar

Bir diyagramın $i$ satırındaki ve $j$ sütunundaki kutusu için $(i, j)$ yazın.

::: definition def:ytab-hook (Kanca uzunluğu)
$\lambda$ bir bölüntü ve $(i, j)$, $\lambda$'nın bir kutusu olsun. $(i, j)$'nin kancası, $j' \ge j$ olan $(i, j')$ kutularının ve $i' \ge i$ olan $(i', j)$ kutularının kümesidir. Kancadaki kutuların $h(i, j)$ sayısına **kanca uzunluğu** (hook length) denir:
$$ h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1 . $$
:::

::: lean def:ytab-hook
:::

İki terim, $(i, j)$'nin sağındaki kutuları ve altındaki kutuları sayar. Bir kutu için $h(i, j) = 1$ ancak ve ancak kutu bir köşe ise geçerlidir. Köşegene göre yansıma, $(i, j)$'nin $\lambda$'daki kancasını $(j, i)$'nin $\lambda'$'deki kancasına gönderir. @fig:ytab-hooks, $(4, 3, 2, 1)$'in kanca uzunluklarını gösterir.

::: figure fig:ytab-hooks {fig=a8-ytab-hooks width=0.95}
$(4, 3, 2, 1)$'in kutuların içine yazılmış kanca uzunlukları. Boyalı kutular $(1, 2)$'nin kancasını oluşturur; bu kancanın uzunluğu $5$'tir. On kanca uzunluğunun çarpımı $4725$'tir.
:::

## Kanca yürüyüşü

$\lambda \vdash n$ için $F(\lambda) = n!/\prod h(i, j)$ ve $F(\emptyset) = 1$ olsun. $F(\lambda) = f^\lambda$ olduğunu ispatlamak istiyoruz. @sec:symr-lattice kısmına göre $f^\lambda$, $f^\emptyset = 1$ ve $\lambda$'nın $c$ köşeleri üzerinden $f^\lambda = \sum_c f^{\lambda - c}$ indirgeme bağıntısıyla belirlenir; burada $\lambda - c$, $c$'si çıkarılmış $\lambda$'dır. Demek ki şunu göstermek yeter:
$$ \sum_c \frac{F(\lambda - c)}{F(\lambda)} = 1 . $$ {#eq:ytab-hook-sum}
Greene, Nijenhuis ve Wilf, bu sayıların toplamının neden $1$ olduğunu buldu: bunlar, bir rastgele yürüyüşün bitiş yerlerinin olasılıklarıdır.

$\lambda$ üzerindeki kanca yürüyüşü, $\lambda$'nın bir kutusunu, her birini $1/n$ olasılıkla, seçer. $(a, b)$ kutusu bir köşe olmadığı sürece yürüyüş, kancasının öteki $h(a, b) - 1$ kutusundan birine, her birine $1/(h(a, b) - 1)$ olasılıkla, geçer. Her adım sağa ya da aşağı gider, dolayısıyla yürüyüş bir köşede biter. @fig:ytab-hook-walk bir yürüyüş gösterir.

::: figure fig:ytab-hook-walk {fig=a8-ytab-hook-walk width=0.95}
$(4, 3, 2, 1)$ üzerinde bir kanca yürüyüşü. $(1, 1)$'de başlar, $(1, 1)$'in kancası boyunca $(1, 3)$'e, sonra $(1, 3)$'ün kancası boyunca $(2, 3)$ köşesine gider. Olasılığı $\frac{1}{10} \cdot \frac{1}{6} \cdot \frac{1}{2}$'dir.
:::

::: theorem thm:ytab-hook-length (Kanca uzunluğu formülü) {lean="none: Mathlib does not have the hook length formula, and its proof is long and left to a later pass"}
$n$'nin her $\lambda$ bölüntüsü için
$$ f^\lambda = \frac{n!}{\prod_{(i, j) \in \lambda} h(i, j)} . $$ {#eq:ytab-hook-length}
:::

::: proof
Bir $c = (\alpha, \beta)$ köşesini sabitleyin. $c$'yi çıkardığımızda $n!$ çarpanı $(n - 1)!$ olur, $h(\alpha, \beta) = 1$ kanca uzunluğu yok olur ve $\alpha$ satırındaki ve $\beta$ sütunundaki kanca uzunlukları $1$ azalır. Öteki kanca uzunlukları aynı kalır. Demek ki
$$ \frac{F(\lambda - c)}{F(\lambda)} = \frac{1}{n}\prod_{i < \alpha}\Big(1 + \frac{1}{h(i, \beta) - 1}\Big)\prod_{j < \beta}\Big(1 + \frac{1}{h(\alpha, j) - 1}\Big) . $$ {#eq:ytab-hook-ratio}
Bunun, yürüyüşün $c$'de bitme olasılığı olduğunu gösteriyoruz. O zaman, yürüyüş her zaman bir köşede bittiğinden, @eq:ytab-hook-sum geçerlidir ve $n$ üzerinde tümevarımla $F(\lambda) = f^\lambda$ olur.

$c$'ye giden bir yürüyüş, $\max A = \alpha$ ve $\max B = \beta$ olmak üzere, satırların bir $A$ kümesine ve sütunların bir $B$ kümesine uğrar ve $(\min A, \min B)$'de başlar. $p(A, B)$, $(a, b) = (\min A, \min B)$'de başlayan yürüyüşün $A$ satırlarına ve $B$ sütunlarına uğrayıp $c$'de bitme olasılığı olsun. Şunu öne sürüyoruz:
$$ p(A, B) = \prod_{i \in A, i \ne \alpha}\frac{1}{h(i, \beta) - 1}\prod_{j \in B, j \ne \beta}\frac{1}{h(\alpha, j) - 1} . $$
$|A| + |B|$ üzerinde tümevarım kullanıyoruz. $A = \{\alpha\}$ ve $B = \{\beta\}$ ise yürüyüş $c$'de başlar ve durur, iki taraf da $1$'dir. Aksi hâlde $(a, b) \ne c$'dir ve ilk adım ya $b$ sütununda $A$'nın sonraki satırına ya da $a$ satırında $B$'nin sonraki sütununa gider. Demek ki
$$ p(A, B) = \frac{1}{h(a, b) - 1}\big(p(A \setminus \{a\}, B) + p(A, B \setminus \{b\})\big) , $$
olur; burada $a = \alpha$ ise ya da $b = \beta$ ise bir terim atılır. Tümevarımla, parantezin içindeki birinci terim $p(A, B)$ çarpı $h(a, \beta) - 1$, ikincisi $p(A, B)$ çarpı $h(\alpha, b) - 1$'dir. Kanca uzunluklarının formülünden
$$ h(a, \beta) + h(\alpha, b) = h(a, b) + h(\alpha, \beta) = h(a, b) + 1 . $$
Demek ki parantezin içi $p(A, B)\,(h(a, b) - 1)$'dir ve öne sürdüğümüz eşitlik çıkar. Bir terim atılırsa aynı hesap yine geçerlidir, çünkü o zaman $h(a, \beta) - 1 = h(a, b) - 1$ ya da $h(\alpha, b) - 1 = h(a, b) - 1$ olur.

Şimdi $\frac{1}{n}p(A, B)$'yi, $\alpha \in A$ olan bütün $A \subseteq \{1, \dots, \alpha\}$ ve $\beta \in B$ olan bütün $B \subseteq \{1, \dots, \beta\}$ kümeleri üzerinden toplayın. @eq:ytab-hook-ratio içindeki çarpımları açmak aynı toplamı verir.
:::

Bu, **kanca uzunluğu formülü**dür (hook length formula). $\lambda = (3, 2)$ için kanca uzunlukları $4, 3, 1$ ve $2, 1$'dir, dolayısıyla $f^{(3, 2)} = 120/24 = 5$ olur; bunlar @fig:ytab-opening içindeki beş tablodur. $(4, 3, 2, 1)$ için @fig:ytab-hooks, $f^{(4, 3, 2, 1)} = 10!/4725 = 768$ verir. Bu, $n = 10$ için en büyük $f^\lambda$'dır. Formül ayrıca $f^{\lambda'} = f^\lambda$ olduğunu gösterir, çünkü $\lambda'$'nün kanca uzunlukları $\lambda$'nınkilerle aynıdır.

## Dereceleri hesaplama

::: algorithm alg:ytab-hook (Kanca uzunluğu formülüyle dereceler)
Girdi: $n$'nin bir $\lambda$ bölüntüsü. Çıktı: $f^\lambda$.

1. Her $(i, j)$ kutusu için $h(i, j) = (\lambda_i - j) + (\lambda'_j - i) + 1$'i hesaplayın.
2. $n!$'in $h(i, j)$'lerin çarpımına oranını döndürün.
:::

```go file=examples/A8/young/young.go region=hook
f := new(big.Int).MulRange(1, int64(size(lam)))
p := big.NewInt(1)
for _, row := range Hooks(lam) {
    for _, h := range row {
        p.Mul(p, big.NewInt(int64(h)))
    }
}
f.Quo(f, p)
```

$n \ge 21$ için $n!$, $64$ bite sığmadığından program büyük tam sayılar kullanır. Test, $f^{(3, 2)} = 5$'i, $f^{(4, 3, 2, 1)} = 768$'i, @alg:ytab-standard ile elde edilen tablo sayısını ve $n = 10$ için @prop:ytab-sum-squares önermesini kontrol eder.

::: check chk:ytab-hooks
1. $(2, 2, 1)$'in kanca uzunluklarını ve $f^{(2, 2, 1)}$'i bulun.
2. Formülü kullanarak $f^{(n - 1, 1)} = n - 1$ olduğunu gösterin.
3. @fig:ytab-hook-walk içindeki diyagramda, $(1, 1)$'de başlayan bir yürüyüşün ilk adımda $(1, 3)$'e gitme olasılığı nedir?
:::
