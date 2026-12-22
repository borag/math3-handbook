---
title: İyi temelli bağıntılar
source: content/F3-set-theory/04-transfinite-recursion/02-tfr-well-founded.md
source_hash: "f8e738cd"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sonlu ötesi tümevarımın ispatı en küçük bir karşı örnek arar. En küçük eleman için doğrusal bir sıralama gerekir. Oysa ispat yalnızca altında hiçbir karşı örnek bulunmayan bir karşı örneğe ihtiyaç duyar. Bu bir minimal elemandır ve her bağıntı için anlamlıdır.

## Tanım

$R$, bir $A$ kümesi üzerinde bir bağıntı olsun, yani $R \subseteq A \times A$ ve $(y, x) \in R$ için $y \mathrel{R} x$ yazalım. $x \in A$ elemanının *öncülleri*, $y \mathrel{R} x$ olan $y \in A$ elemanlarıdır ve bunların kümesini $\operatorname{pred}_R(x)$ ile gösteririz. Bir $X \subseteq A$ kümesinin bir $m$ elemanı, hiçbir $y \in X$ için $y \mathrel{R} m$ değilse $X$ içinde *$R$-minimal*dir.

::: definition def:tfr-well-founded (İyi temelli bağıntı)
Bir $A$ kümesi üzerindeki bir $R$ bağıntısı için, $A$'nın boş olmayan her $X$ alt kümesinin bir $R$-minimal elemanı varsa $R$'ye **iyi temelli bağıntı** (well-founded relation) denir.
:::

::: lean def:tfr-well-founded
:::

Bir iyi sıralama iyi temellidir, çünkü en küçük eleman minimaldir. Ama iyi temelli bir bağıntının bir sıralama olması gerekmez. Geçişken olması da, herhangi iki noktanın karşılaştırılabilir olması da gerekmez.

::: example ex:tfr-wf-examples (İyi temelli ya da değil)
1. $\omega$ üzerindeki $<$ bağıntısı iyi temellidir, her iyi sıralama da öyledir.
2. $\mathbb{Z}$ üzerindeki $<$ bağıntısı iyi temelli değildir: $\mathbb{Z}$'nin minimal elemanı yoktur.
3. Pozitif tam sayılar üzerinde, $y$ sayısı $x$'i bölüyor ve $y \ne x$ ise $y \mathrel{R} x$ olsun. Bu bağıntı iyi temellidir: boş olmayan bir $X$ kümesinde olağan sıralamaya göre en küçük sayı $R$-minimaldir. Doğrusal değildir, çünkü $2$ ile $3$ karşılaştırılamaz.
4. $\mathcal{P}(\omega)$ üzerindeki öz kapsama iyi temelli değildir. $X_n = \{k \in \omega : k \ge n\}$ kümeleri minimal elemanı olmayan bir küme oluşturur, çünkü $X_{n+1} \subsetneq X_n$.
5. İlmeği olan, yani bir $x$ için $x \mathrel{R} x$ sağlayan bir bağıntı iyi temelli değildir: $\{x\}$ kümesinin minimal elemanı yoktur. $x_0 \mathrel{R} x_1 \mathrel{R} \dots \mathrel{R} x_k \mathrel{R} x_0$ biçiminde bir döngüsü olan bağıntı da iyi temelli değildir.
:::

$R$ iyi temelli ise, her $n$ için $x_{n+1} \mathrel{R} x_n$ olan ve $A$ içinde yer alan hiçbir $x_0, x_1, x_2, \dots$ dizisi yoktur: terimlerinin kümesinin minimal elemanı olmazdı. Böyle bir diziye sonsuz azalan dizi denir. Karşıtı da doğrudur, ama ispatı birbiri ardından sonsuz sayıda seçim yapar. Bölüm 7 bu ilkeye bağımlı seçim aksiyomu adını verir ve @exr:tfr-descending alıştırması onu kullanır.

## İyi temelli bir bağıntı üzerinde tümevarım

::: proposition prop:tfr-well-founded-induction (İyi temelli tümevarım)
$R$, bir $A$ kümesi üzerinde iyi temelli bir bağıntı olsun ve $X \subseteq A$ olsun. Her $x \in A$ için, $\operatorname{pred}_R(x) \subseteq X$ ise $x \in X$ olduğunu varsayalım. O zaman $X = A$ olur.
:::

::: lean prop:tfr-well-founded-induction
:::

İspat, @thm:tfr-induction içindeki madde 1'in ispatıdır; yalnızca en küçük elemanın yerine bir minimal eleman gelir. Bunu @exr:tfr-wf-induction-proof alıştırmasında siz yazacaksınız. Her iyi sıralama iyi temelli bir bağıntıdır ve bir iyi sıralama için $\operatorname{pred}_<(a) = W_a$ olur, bu yüzden önerme @thm:tfr-induction içindeki madde 1'i kapsar.

## Elemanlık iyi temellidir

Temel aksiyomu (@def:zfc-foundation), boş olmayan her $x$ kümesinin, $y \cap x = \emptyset$ olan bir $y$ elemanı olduğunu söyler. Böyle bir $y$, $x$'in $\in$-minimal elemanıdır. Demek ki temel aksiyomu, $\in$ bağıntısının her küme üzerinde iyi temelli olduğunu söyler. Aksiyom kümelerden söz eder. Sonraki önerme aynısını sınıflar için verir.

::: proposition prop:tfr-epsilon-well-founded (Elemanlık iyi temellidir)
1. Her $A$ kümesi için, $A$ üzerindeki $\in$ bağıntısı iyi temellidir.
2. Boş olmayan her $C$ sınıfının bir $\in$-minimal elemanı vardır: $m \cap C = \emptyset$ olan bir $m \in C$.
:::

::: proof
1. $X \subseteq A$ boş olmayan bir küme olsun. Temel aksiyomu, $m \cap X = \emptyset$ olan bir $m \in X$ verir ve bu $m$, $X$ içinde $\in$-minimaldir.
2. $x \in C$ alalım. $x \cap C = \emptyset$ ise $x$, $\in$-minimaldir. Değilse, $x$'i alt küme olarak içeren geçişken bir kümeye ihtiyacımız var. $\omega$ üzerindeki özyineleme teoremine (@thm:zrel-recursion) göre $T_0 = x$ ve $T_{n+1} = \bigcup T_n$ olan bir dizi vardır. Değiştirme ve birleşim aksiyomlarıyla $T = \bigcup_{n \in \omega} T_n$ bir kümedir. Geçişkendir: $u \in v \in T_n$ ise $u \in T_{n+1}$ olur. Şimdi ayırma aksiyomuyla $T \cap C$ bir kümedir ve $x \cap C$'yi içerdiği için boş değildir. Temel aksiyomu, $m \cap (T \cap C) = \emptyset$ olan bir $m \in T \cap C$ verir. $T$ geçişken olduğundan $m$'nin her elemanı $T$ içindedir. Böylece $m \cap C = \emptyset$ olur.
:::

::: lean prop:tfr-epsilon-well-founded
:::

İspattaki $T$ kümesi, $x$'in geçişken kapanışıdır; yani $x$'i alt küme olarak içeren en küçük geçişken kümedir. Bölüm 10 onu inceler ve bütün evren üzerinde $\in$ ile tümevarımı ve özyinelemeyi ispatlar. Bu bölüm için madde 1 yeterlidir.

## Sonlu bir bağıntının rankları

$R$, sonlu bir $A$ kümesi üzerinde iyi temelli bir bağıntı olsun. $x \in A$ elemanının *rank*ı şu sayıdır:
$$ \operatorname{rk}_R(x) = \max \{\operatorname{rk}_R(y) + 1 : y \mathrel{R} x\} , $$
ve $x$'in öncülü yoksa $\operatorname{rk}_R(x) = 0$ olur. Tanım, $x$'in rankını vermek için öncüllerin ranklarını kullanır, yani $R$ üzerinde bir özyinelemedir. Kısım 4.3, böyle bir özyinelemenin tek bir çözümü olduğunu gösterir. @fig:tfr-well-founded içindeki resim bir bağıntıyı ranklarıyla gösterir.

::: figure fig:tfr-well-founded {fig=f3-tfr-well-founded width=0.6}
Altı nokta üzerinde iyi temelli bir bağıntı. $y \mathrel{R} x$ olduğunda $y$'den $x$'e bir ok çizilir. Her nokta kendi rankının yüksekliğinde durur. $a$ ve $b$ noktalarının öncülü yoktur. $f$ noktasının rankı $3$'tür ve ondan başlayan en uzun azalan zincir, renkli gösterilen $f, e, c, a$ zinciridir.
:::

$R$ üzerinde tümevarımla, $x$'in rankı, her $i$ için $x_{i+1} \mathrel{R} x_i$ olan $x = x_0, x_1, \dots, x_k$ zincirlerinin en uzununun uzunluğudur. $x$'ten başlayan böyle bir zincir bir $y$ öncülüne gider ve sonra $y$'den başlayan bir zincir olarak devam eder. Bu yüzden en büyük uzunluğu $\max\{y\text{'den uzunluk} + 1\}$ olur; bu da aynı özyinelemedir. Sonlu bir bağıntı, ancak ve ancak döngüsü yoksa iyi temellidir (@exr:tfr-which-well-founded). Aşağıdaki program özyinelemeyi izler. $x$'ten önce öncüllerini ziyaret eder ve bitirmediği bir noktaya geri döndüğünde bir döngü bulur.

::: algorithm alg:tfr-rank (Sonlu bir bağıntının rankları)
1. bütün noktaları ziyaret edilmemiş olarak işaretleyin
2. $x$'i ziyaret etmek için: $x$ bitmişse durun; $x$ işlemdeyse bir döngü bildirin
3. $x$'i işlemde olarak işaretleyin ve $r(x) = 0$ olsun
4. $x$'in her $y$ öncülü için: $y$'yi ziyaret edin, sonra $r(x) = \max(r(x), r(y) + 1)$ olsun
5. $x$'i bitmiş olarak işaretleyin
6. her noktayı ziyaret edin ve $r$'yi döndürün
:::

```go file=examples/F3/wf/wf.go region=rank
visit = func(x int) error {
    switch state[x] {
    case done:
        return nil
    case busy: // x is below itself: a cycle
        return ErrNotWellFounded
    }
    state[x] = busy
    rank[x] = 0 // the supremum of the empty set
    for _, y := range r.Pred[x] {
        if err := visit(y); err != nil { // first the values below x
            return err
        }
        if rank[y]+1 > rank[x] {
            rank[x] = rank[y] + 1 // rank(x) = sup{rank(y) + 1 : y R x}
        }
    }
    state[x] = done
    return nil
}
```

Testler, döngüsü olmayan 300 rastgele bağıntı üzerinde, rankları bütün zincirleri deneyerek bulunan en uzun zincirlerle karşılaştırır. Ayrıca ilmeği ya da döngüsü olan bağıntılarda programın hata bildirdiğini kontrol ederler.

::: check chk:tfr-well-founded
1. $\omega$ üzerinde $y \mathrel{R} x \iff y = x + 1$ bağıntısı iyi temelli midir? Peki $y \mathrel{R} x \iff x = y + 1$ bağıntısı?
2. $\{0, 1, 2, 3\}$ üzerinde $0 \mathrel{R} 1$, $0 \mathrel{R} 2$, $1 \mathrel{R} 3$ ve $2 \mathrel{R} 3$ olan bağıntının noktalarının ranklarını verin.
3. $A$ geçişken bir küme olsun. Her $x \in A$ için $\operatorname{pred}_\in(x) = x$ olduğunu gösterin.
:::
