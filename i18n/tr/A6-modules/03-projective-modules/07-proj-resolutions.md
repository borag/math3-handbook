---
title: Çözülümler
source: content/A6-modules/03-projective-modules/07-proj-resolutions.md
source_hash: "66bf385c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Bir modülü çözmek

@eq:proj-presentation ile verilen bir sunum, bir modülü üreteçler ve bağıntılarla anlatır. Bağıntıların da kendi bağıntıları vardır ve bu böyle sürer. Bu işlemi sürdürmek bir çözülüm verir.

::: definition def:proj-resolution (Projektif çözülüm)
Her $P_i$ projektif olmak üzere şu biçimdeki bir tam diziye, bir sol $R$-modülü $M$'nin **projektif çözülüm**ü (projective resolution) denir:
$$ \cdots \to P_2 \xrightarrow{d_2} P_1 \xrightarrow{d_1} P_0 \xrightarrow{\varepsilon} M \to 0 $$
Her $P_i$ serbest olduğunda buna serbest çözülüm denir. $P_t \neq 0$ ve $i > t$ için $P_i = 0$ ise çözülümün uzunluğu $t$'dir.
:::

::: lean def:proj-resolution
:::

$M$'yi dışarıda bırakın. O zaman $P$, @def:exsq-chain-complex anlamında bir zincir kompleksidir ve tamlık, $k \geq 1$ için $H_k(P) = 0$ ve $H_0(P) = P_0 / \operatorname{im} d_1 \cong M$ olduğunu söyler. Yani bir çözülüm, $M$'yi aynı homolojiye sahip projektif modüllerden oluşan bir kompleksle değiştirir. A10 bu tür komplekslerle hesap yapar.

Her modülün bir serbest çözülümü vardır. Serbest bir modülden $M$'ye örten bir $\varepsilon: F_0 \to M$ dönüşümü seçin (@prop:modh-quotient-of-free). Serbest bir $F_1$ modülünden $\ker \varepsilon$'a örten bir dönüşüm seçin ve $d_1$, bu dönüşümün $\ker \varepsilon \to F_0$ kapsama dönüşümüyle bileşkesi olsun. O zaman $\operatorname{im} d_1 = \ker \varepsilon$ olur. Aynı işlemi $\ker d_1$ ile sürdürün ve böyle devam edin. $R$ değişmeli ve Noether halkası, $M$ de sonlu üreteçli ise her çekirdek sonlu üreteçlidir, dolayısıyla her $F_i$ için $R^{n_i}$ alınabilir.

::: example ex:proj-resolution-zn (Tam sayılar üzerinde)
$n \geq 1$ için $0 \to \mathbb{Z} \xrightarrow{\ n\ } \mathbb{Z} \to \mathbb{Z}/n \to 0$ dizisi, $\mathbb{Z}/n$'nin uzunluğu $1$ olan bir serbest çözülümüdür. Daha genel olarak $R$ bir esas ideal bölgesi ve $M = R^p / AR^q$ olsun. $AR^q$ görüntüsü $R^p$'nin bir alt modülüdür, dolayısıyla serbesttir (@thm:snf-submodule-free), diyelim ki rankı $r$'dir. Onun bir tabanı, görüntüsü $AR^q$ olan birebir bir $d_1: R^r \to R^p$ dönüşümü verir ve şu dizi, uzunluğu en çok $1$ olan bir serbest çözülümdür:
$$ 0 \to R^r \xrightarrow{d_1} R^p \to M \to 0 $$
Yani bir esas ideal bölgesi üzerinde her sonlu üreteçli modülün, uzunluğu en çok $1$ olan bir serbest çözülümü vardır.
:::

Smith normal biçimi $d_1$'i bulur. $P$ ve $Q$ tersinir, $D$ de rankı $r$ olan köşegen bir matris olmak üzere $D = PAQ$ ise $AQ = P^{-1}D$ olur. İlk $r$ sütundan sonraki sütunları $0$'dır. İlk $r$ sütunu ise $d_j \neq 0$ olmak üzere $d_je_j$ vektörlerine $P^{-1}$ uygulanarak bulunur, dolayısıyla doğrusal bağımsızdır. $Q$ tersinir olduğundan $AQ$ ile $A$'nın görüntüleri aynıdır.

::: algorithm alg:proj-resolution (Bir Öklid bölgesi üzerinde serbest çözülüm) {lean="none: this library has not stated the steps of the algorithm yet"}
Girdi: $\mathbb{Z}$ ya da $\mathbb{Q}[x]$ üzerinde $n \times m$ türünde bir $A$ matrisi. Çıktı: sütunları doğrusal bağımsız olan ve $A$ ile aynı görüntüye sahip $n \times r$ türünde bir $d_1$ matrisi; böylece $0 \to R^r \xrightarrow{d_1} R^n \to R^n/AR^m \to 0$ bir serbest çözülüm olur.

1. $D = PAQ$ Smith normal biçimini ve rankı $r$'yi hesaplayın.
2. $AQ$'yu hesaplayın ve ilk $r$ sütundan sonraki sütunların $0$ olduğunu kontrol edin.
3. $AQ$'nun ilk $r$ sütununu döndürün.
:::

`examples/A6/projective` içindeki adımlar, `examples/A4/smith` içindeki Smith normal biçimiyle birlikte:

```go file=examples/A6/projective/projective.go region=resolution
s := smith.Smith(R, a)
aq := smith.MatMul(R, a, s.Q)
d1 := make([][]T, len(a))
for i := range a {
    for j := range aq[i] {
        if j >= s.Rank && !R.IsZero(aq[i][j]) {
            return nil, errors.New("projective: a Q has a nonzero column after the rank")
        }
    }
    d1[i] = aq[i][:s.Rank]
}
```

Testler, @ex:proj-presentations içindeki $A$ matrisi için $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/2 \oplus \mathbb{Z}/4$ modülünü çözer. Burada $d_1$ karedir ve $|\det d_1| = 8$ olur; bu, modülün mertebesidir. Testler ayrıca $(2\ 4)$ satırıyla sunulan $\mathbb{Z}/2$'yi ve $(2\ 3)$ ile sunulan sıfır modülünü de çözer; ikincisinde $d_1 = (\pm 1)$ çıkar. $\mathbb{Q}[x]$ üzerinde $(x^2\ x^3)$ satırı $\mathbb{Q}[x]/(x^2)$'yi sunar ve test, bir tersinir eleman çarpanı farkıyla $d_1 = (x^2)$ bulur.

## İki değişken

$R = k[x, y]$ üzerinde, $x$ ve $y$'nin $0$ olarak etki ettiği $k = R/(x, y)$ modülü daha uzun bir çözülüm ister.

::: theorem thm:proj-koszul (Koszul çözülümü) {lean="none: exactness of the Koszul complex needs the complex and a long homotopy argument, which are not in Lean yet"}
$k$ bir cisim olmak üzere $R = k[x, y]$ olsun ve $\varepsilon: R \to k$, bir polinomu sabit terimine götürsün. Şu dizi tamdır:
$$ 0 \to R \xrightarrow{d_2} R^2 \xrightarrow{d_1} R \xrightarrow{\varepsilon} k \to 0, \qquad d_2(r) = \begin{pmatrix} -yr \\ xr \end{pmatrix}, \quad d_1\begin{pmatrix} a \\ b \end{pmatrix} = xa + yb , $$ {#eq:proj-koszul}
Yani bu dizi, $k$'nin uzunluğu $2$ olan bir serbest çözülümüdür.
:::

::: proof
$\varepsilon$ örtendir ve çekirdeği, sabit terimi $0$ olan polinomların kümesidir; bu da $(x, y) = \operatorname{im} d_1$ idealidir. $d_2$ birebirdir, çünkü $R$ bir bölge olduğundan $xr = 0$ olması $r = 0$ demektir. Ayrıca $d_1d_2(r) = -xyr + yxr = 0$ olduğundan $\operatorname{im} d_2 \subseteq \ker d_1$ olur. Tersine, $xa + yb = 0$ olsun. $R$ bir tek türlü çarpanlama bölgesidir (@thm:pring-ufd) ve $y$, $x$'i bölmeyen bir asal elemandır. $y$, $xa = -yb$'yi böldüğü için $a$'yı da böler: $a = yc$. O zaman $xyc = -yb$ eşitliği $b = -xc$ verir ve $(a, b) = (yc, -xc) = d_2(-c)$ olur.
:::

@fig:proj-koszul içindeki resim çözülümü tek terimliler üzerinde gösterir. $\ker \varepsilon = (x, y)$ ideali esas değildir, çünkü bir üreteç hem $x$'i hem $y$'yi bölerdi ve bu yüzden sıfırdan farklı bir sabit olurdu. Bu nedenle $P_1$'in rankı $2$ olmalıdır; $xR$ ile $yR$'nin kesişimi, $d_2$'nin kaydettiği şeydir.

::: figure fig:proj-koszul {fig=a6-proj-koszul width=0.95}
$R = k[x, y]$ üzerinde $0 \to R \to R^2 \to R \to k \to 0$ Koszul kompleksi; dönüşümler $(-y, x)^{\mathsf{T}}$ ve $(x\ y)$'dir. $xR$ ve $yR$ görüntüleri, $1$ dışındaki her tek terimliyi kapsar; bu yüzden koçekirdek $k$'dir. Bunlar $xyR$ içinde kesişir; $xyR$, $\ker (x\ y) = R(-y, x)$ ile izomorftur ve bu da ilk dönüşümün görüntüsüdür.
:::

@eq:proj-koszul çözülümü, genel bir kurulumun $n = 2$ durumudur. Değişmeli bir $R$ halkasının $x_1, \dots, x_n$ elemanları için **Koszul kompleksi** (Koszul complex), $p$ derecesinde $\Lambda^p R^n$ dış kuvvetini taşır. Bu kuvvet, vektör uzayları için A2'de olduğu gibi tanımlanır. @thm:wedge-basis ispatı, $\Lambda^p R^n$'nin $e_S$ tabanını kelimesi kelimesine verir. Kompleksin diferansiyeli şöyledir:
$$ d(e_{i_1} \wedge \cdots \wedge e_{i_p}) = \sum_{j = 1}^{p} (-1)^{j + 1} x_{i_j} \, e_{i_1} \wedge \cdots \wedge \widehat{e_{i_j}} \wedge \cdots \wedge e_{i_p} , $$
burada şapka, dışarıda bırakılan çarpanı işaretler. $n = 2$ için $e_1 \wedge e_2$'yi $x_1e_2 - x_2e_1$'e, $e_i$'yi $x_i$'ye götürür; böylece @eq:proj-koszul elde edilir. $R = k[x_1, \dots, x_n]$ için $x_1, \dots, x_n$'nin Koszul kompleksi, $k$'nin uzunluğu $n$ olan bir serbest çözülümüdür. Hilbert, hiçbir modülün bundan fazlasına ihtiyaç duymadığını ispatladı [@hilbert1890].

::: theorem thm:proj-syzygy (Hilbert'in syzygy teoremi) {lean="none: the Hilbert syzygy theorem is not in Mathlib"}
$k$ bir cisim olsun. $k[x_1, \dots, x_n]$ üzerindeki her sonlu üreteçli modülün, sonlu üreteçli serbest modüllerden oluşan ve uzunluğu en çok $n$ olan bir serbest çözülümü vardır.
:::

Teoremi ispatsız veriyoruz; A10 ispatlar.

## Hiç durmayan bir çözülüm

::: proposition prop:proj-periodic (Periyodik bir çözülüm) {lean="none: the periodic resolution needs an infinite complex and a proof that it is exact, which are not in Lean yet"}
$k$ bir cisim, $R = k[x]/(x^2)$ ve $\varepsilon: R \to k$, $a + bx \mapsto a$ olsun.

1. $\varepsilon$'dan sonraki her dönüşümü $x$ ile çarpma olan $\cdots \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$ dizisi, $k$'nin bir serbest çözülümüdür.
2. $k$'nin, sonlu üreteçli serbest $R$-modüllerinden oluşan sonlu uzunlukta bir serbest çözülümü yoktur.
:::

::: proof
1. $x$ ile çarpma, $a + bx$'i $ax$'e götürür. Dolayısıyla hem çekirdeği hem görüntüsü $kx$ doğrusudur ve $kx$ aynı zamanda $\varepsilon$'un çekirdeğidir. Yani dizi her yerde tamdır.

2. $0 \to R^{n_t} \to \cdots \to R^{n_0} \to k \to 0$ dizisinin tam olduğunu varsayalım. Her terim $k$ üzerinde sonlu boyutlu bir vektör uzayıdır ve $\dim_k R^{n_i} = 2n_i$ olur. Tam bir dizide boyutların dönüşümlü toplamı $0$'dır (@exr:exsq-alternating); dolayısıyla $1 = \dim_k k = 2n_0 - 2n_1 + 2n_2 - \cdots \pm 2n_t$ olur. Sağ taraf çifttir, bu da imkânsızdır.
:::

@fig:proj-periodic içindeki resim çözülümü çizer. $k[x]/(x^2)$ halkası bir polinom halkası değildir ve Hilbert'in teoremi onun için geçerli değildir. $R$ yereldir (@exr:proj-kaplansky, madde 4), dolayısıyla sonlu üreteçli her projektif $R$-modülü @exr:proj-kaplansky gereğince serbesttir; bu yüzden madde 2, sonlu üreteçli modüllerle sonlu projektif çözülümleri de dışarıda bırakır. A10 bunu projektif boyutla ölçer: $k$'nin projektif boyutu $k[x]$ üzerinde $1$, $k[x, y]$ üzerinde $2$, $k[x]/(x^2)$ üzerinde ise sonsuzdur.

::: figure fig:proj-periodic {fig=a6-proj-periodic width=0.95}
$R = k[x]/(x^2)$ üzerinde $x$ ile çarpma $1 \mapsto x$ ve $x \mapsto 0$ yapar. Hem çekirdeği hem görüntüsü $kx$ doğrusudur; bu doğru aynı zamanda $\varepsilon: R \to k$ artırma dönüşümünün çekirdeğidir. Yani $\cdots \to R \xrightarrow{x} R \xrightarrow{x} R \xrightarrow{\varepsilon} k \to 0$, $k$'nin hiç durmayan bir serbest çözülümüdür.
:::

::: check chk:proj-resolutions
1. $\mathbb{Z}$ üzerinde $\mathbb{Z}/4 \oplus \mathbb{Z}/6$ için bir serbest çözülüm yazın.
2. @eq:proj-koszul içinde $(y, -x)$ elemanının $d_1$ altındaki görüntüsünü ve $d_2(r) = (y, -x)$ olacak biçimde bir $r$ elemanını bulun.
3. $R = k[x]/(x^2)$ üzerinde $0 \to kx \to R \to k \to 0$ dizisi, $k$'nin bir serbest çözülümü müdür?
:::
