---
title: Uzunluk
source: content/A6-modules/09-length-krull-schmidt/04-flen-length.md
source_hash: "f7ac277c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Uzunluk toplamsaldır

::: theorem thm:flen-length-additive (Uzunluk toplamsaldır)
$0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ modüllerin bir kısa tam dizisi olsun. O zaman $B$, ancak ve ancak $A$ ve $C$ sonlu uzunluklu ise sonlu uzunlukludur ve bu durumda
$$ \ell(B) = \ell(A) + \ell(C) . $$ {#eq:flen-additive}
:::

::: proof
$N = f(A) = \ker g$ olsun. O zaman $N \cong A$ ve birinci izomorfizma teoremi gereğince $B/N \cong C$. İki zincir koşuluna da uygulanan @thm:flen-finite-length ve @prop:flen-extension gereğince $B$, ancak ve ancak $N$ ve $B/N$ sonlu uzunluklu ise sonlu uzunlukludur.

$N = N_0 \supset \dots \supset N_r = 0$ ve $B/N = Q_0 \supset \dots \supset Q_s = 0$ bileşim serileri olsun. Karşılık gereğince $B = P_0 \supset \dots \supset P_s = N$ alt modülleri için $Q_i = P_i/N$ olur ve üçüncü izomorfizma teoremi gereğince $P_{i-1}/P_i \cong Q_{i-1}/Q_i$. Böylece
$$ B = P_0 \supset \dots \supset P_s = N_0 \supset \dots \supset N_r = 0 $$
$B$'nin bir bileşim serisidir ve uzunluğu $s + r = \ell(C) + \ell(A)$'dır.
:::

::: lean thm:flen-length-additive
:::

$B$'nin bileşim çarpanları, $A$'nın ve $C$'nin bileşim çarpanlarının birleşimidir. Bundan üç kural çıkar.

::: corollary cor:flen-length-rules (Uzunluk için kurallar)
$M$ ve $N$ sonlu uzunluklu olsun.

1. $\ell(M \oplus N) = \ell(M) + \ell(N)$.
2. $N \subseteq M$ ve $\ell(N) = \ell(M)$ ise $N = M$.
3. $M$'nin bir endomorfizması $f$ için şu üç koşul denktir: $f$ birebirdir, $f$ örtendir ve $f$ bir izomorfizmadır.
:::

::: proof
Madde 1, $0 \to M \to M \oplus N \to N \to 0$ için @eq:flen-additive eşitliğidir. 2. maddede $\ell(M/N) = 0$ olduğundan $M/N = 0$. 3. madde için $0 \to \ker f \to M \to f(M) \to 0$ dizisi $\ell(M) = \ell(\ker f) + \ell(f(M))$ verir. $f$ birebir ise $\ell(f(M)) = \ell(M)$ olur ve 2. madde gereğince $f(M) = M$. $f$ örten ise $\ell(\ker f) = 0$ olur, yani $\ker f = 0$.
:::

::: lean cor:flen-length-rules
:::

Madde 3, $\mathbb{Z}$ için bozulur: 2 ile çarpma birebirdir ama örten değildir. $\mathbb{Z}(p^\infty)$ içinde $p$ ile çarpma, grup bölünebilir olduğundan örtendir ama birebir değildir.

## Esas ideal bölgesi üzerinde devirli modüller

::: proposition prop:flen-zn-length ($R/(a)$'nın uzunluğu) {lean="none: the proof needs a composition series built from a prime factorization, a long argument that is not in Lean yet"}
$R$ bir esas ideal bölgesi olsun ve $a = p_1 p_2 \cdots p_t$ olsun; burada $p_i$'ler asaldır ve hepsi farklı olmak zorunda değildir.

1. $R/(a)$'nın uzunluğu $t$'dir ve bileşim çarpanları $R/(p_i)$'dir; her biri $a$ içinde kaç kez geçiyorsa o kadar kez yer alır.
2. Özel olarak, $n \geq 1$ için $\ell(\mathbb{Z}/n)$, $n$'nin asal çarpanlarının katlılıklarıyla sayılmış sayısı $\Omega(n)$'dir ve $\ell(k[x]/(f))$, $f \neq 0$ polinomunun monik indirgenemez çarpanlarının katlılıklarıyla sayılmış sayısıdır.
3. Sonlu bir değişmeli $G$ grubu için $\ell(G) = \Omega(|G|)$.
:::

::: proof
$R/(p)$'nın alt modülleri, $I \supseteq (p)$ olan idealler için $I/(p)$'dir. $(p)$ maksimal olduğundan (@prop:ufd-pid-irreducible-maximal) $R/(p)$ basittir. 1. madde için $t$ üzerinden tümevarım kullanın. $t = 0$ ise $R/(a) = 0$. Aksi hâlde $a = p_1 b$ olur ve $p_1$ ile çarpma $R/(b)$'yi $(p_1)/(a)$ üzerine götürür. $R$ bir tamlık bölgesi olduğundan bu dönüşüm birebirdir. Böylece
$$ 0 \to R/(b) \xrightarrow{p_1} R/(a) \to R/(p_1) \to 0 $$
tamdır ve @thm:flen-length-additive 1. maddeyi verir. 2. madde, $\mathbb{Z}$ ve $k[x]$ için 1. maddedir. 3. madde için $G$ sonlu olduğundan sonlu uzunluklu olur. Basit bir $\mathbb{Z}$-modülü sıfırdan farklı her elemanıyla üretilir; bu yüzden $n \neq 0$ olmak üzere $\mathbb{Z}/n$ biçimindedir, çünkü $\mathbb{Z}$ basit değildir. 1. madde gereğince $n$ asaldır. Bir bileşim serisinin çarpanlarının mertebeleri Lagrange teoremi gereğince çarpıldığında $|G|$ verir, dolayısıyla $\Omega(|G|)$ tane çarpan vardır.
:::

Örneğin @ex:flen-z60 içindeki gibi $\ell(\mathbb{Z}/60) = \Omega(2^2 \cdot 3 \cdot 5) = 4$. $\mathbb{Q}$ üzerinde $x^4 - x^2 = x^2(x - 1)(x + 1)$ olduğundan $\ell(\mathbb{Q}[x]/(x^4 - x^2)) = 4$. $\mathbb{Q}$ üzerinde $x^2 + 1$ indirgenemezdir, bu yüzden $\ell(\mathbb{Q}[x]/(x^2 + 1)) = 1$ olur ve $\mathbb{C}$ üzerinde uzunluk $2$'dir. Uzunluk halkaya bağlıdır: bir $\mathbb{Q}$-vektör uzayı olarak $\mathbb{Q}[x]/(x^2 + 1)$'nın uzunluğu $2$'dir. @fig:flen-length içindeki resim $n \leq 30$ için $\Omega(n)$ değerini gösterir.

::: figure fig:flen-length {fig=a6-flen-length width=0.95}
$n = 1, \dots, 30$ için $\ell(\mathbb{Z}/n) = \Omega(n)$ uzunluğu, sütunlar olarak. Vurgu rengi, uzunluğu $1$ olan asalları işaretler. En yüksek sütunlar uzunluğu $4$ olan $n = 16$ ve $n = 24$'tür.
:::

Madde 3 gereğince mertebesi $n$ olan bütün değişmeli gruplar aynı uzunluğa ve aynı bileşim çarpanlarına sahiptir. Bu yüzden uzunluk, $\mathbb{Z}/4$'ü $\mathbb{Z}/2 \oplus \mathbb{Z}/2$'den ayırt etmez.

::: algorithm alg:flen-length (Bir çarpanlamadan uzunluk) {lean="none: the proof that the method is correct rests on the length of a quotient of a principal ideal domain, which is not in Lean yet"}
Girdi: sonlu bir değişmeli $G = \bigoplus \mathbb{Z}/d_i$ grubunun değişmez çarpanları $d_1, \dots, d_s \geq 1$. Çıktı: $\ell(G)$ ve bileşim çarpanları.

1. $\ell \gets 0$ olsun ve her asal $p$ için $c(p) \gets 0$ olsun
2. $i = 1, \dots, s$ için: $\quad m \gets d_i$
3. $\quad$ $p = 2, 3, \dots$ için $p^2 \leq m$ iken: $p \mid m$ iken $m \gets m/p$, $c(p) \gets c(p) + 1$, $\ell \gets \ell + 1$
4. $\quad$ $m > 1$ ise: $c(m) \gets c(m) + 1$, $\ell \gets \ell + 1$
5. $\ell$ değerini ve $c(p) > 0$ olan $\mathbb{Z}/p$ çarpanlarını, her birini $c(p)$ kez olmak üzere döndürün
:::

@cor:flen-length-rules ve @prop:flen-zn-length gereğince çıktı doğrudur. İş, her $i$ için $O(\sqrt{d_i})$ bölmedir. `examples/A6/length` paketi bunu izler ve $\mathbb{F}_p[x]/(f)$ için de aynısını yapar; bunun için her derecenin monik polinomlarıyla sırayla deneme bölmesi uygular:

```go file=examples/A6/length/length.go region=factors
for _, d := range inv {
    m := d
    for p := int64(2); p*p <= m; p++ {
        for m%p == 0 {
            m /= p
            c[p]++
        }
    }
    if m > 1 {
        c[m]++ // the last prime factor is larger than the square root
    }
}
```

## Bölme halkası üzerinde vektör uzayları

::: proposition prop:flen-vector-space (Bölme halkası üzerinde uzunluk)
$D$ bir bölme halkası olsun.

1. $D$, kendi üzerinde bir sol modül olarak basittir.
2. $\ell(D^n) = n$. Dolayısıyla $D^m \cong D^n$ yalnızca $m = n$ iken olur ve $D^n$'nin alt uzaylarından oluşan kesin bir zincirin en çok $n + 1$ terimi vardır.
:::

::: proof
$D$'nin $L \neq 0$ olan bir sol ideali, $d \neq 0$ olan bir $d$ içerir; dolayısıyla $d^{-1}d = 1$ de içerir ve $L = D$ olur. Bu, 1. maddedir. 2. madde, @cor:flen-length-rules sonucunun 1. maddesinden ve @thm:flen-jordan-holder teoreminin 2. maddesinden çıkar.
:::

::: lean prop:flen-vector-space
:::

Yani $D$ üzerinde bir uzayın boyutu, cisimlerde olduğu gibi, onun uzunluğudur. Bu, @thm:lmod-ibn-division teoreminin gösterdiği gibi, bir bölme halkasının değişmez taban sayısına sahip olduğunu bir kez daha verir.

::: check chk:flen-length
1. $\ell(\mathbb{Z}/72)$ değerini ve bileşim çarpanlarını bulun.
2. $\mathbb{F}_2[x]/(x^4 + x)$ modülünün bir $\mathbb{F}_2[x]$-modülü olarak uzunluğunu bulun.
3. $0 \to \mathbb{Z}/4 \to B \to \mathbb{Z}/6 \to 0$ tam olsun. $\ell(B)$ ve $|B|$ değerlerini bulun.
:::
