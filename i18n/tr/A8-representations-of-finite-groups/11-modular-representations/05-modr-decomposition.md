---
title: "Ayrışım matrisi"
source: content/A8-representations-of-finite-groups/11-modular-representations/05-modr-decomposition.md
source_hash: "511ac526"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $k \supseteq F$ cebirsel kapalıdır ve $S_1, \dots, S_l$, Brauer karakterleri $\varphi_1, \dots, \varphi_l$ olan basit $k[G]$-modülleridir. @thm:modr-number-simples gereğince $l$, $p$-düzenli sınıfların sayısıdır.

::: theorem thm:modr-brauer-basis (Brauer karakterleri bir tabandır) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$\varphi_1, \dots, \varphi_l$ fonksiyonları, $G$'nin $p$-düzenli elemanları üzerindeki karmaşık sınıf fonksiyonlarının uzayının bir tabanıdır.
:::

::: proof
@thm:modr-brauer-nesbitt gereğince doğrusal bağımsızdırlar ve bu uzayın boyutu $l$'dir.
:::

İspat, ispatlamadığımız @thm:modr-brauer-nesbitt teoremine dayanır.

## D matrisi

::: definition def:modr-decomposition (Ayrışım matrisi) {lean="none: the definition counts the composition factors of a reduction modulo p, and Mathlib has no such counts for representations, so it is left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ için $d_{\chi j}$, $S_j$'nin, $\chi$'nin bir mod $p$ indirgemesinin bileşim çarpanı olarak kaç kez geçtiği olsun. Her $\chi$ için bir satırı ve her $S_j$ için bir sütunu olan $D = (d_{\chi j})$ matrisine $G$'nin $p$'deki **ayrışım matrisi** (decomposition matrix) denir.
:::

@thm:modr-brauer-nesbitt gereğince $d_{\chi j}$ indirgemeye bağlı değildir. @prop:modr-reduction-character gereğince şu denklemle verilir:
$$ \chi(g) = \sum_{j=1}^l d_{\chi j}\varphi_j(g) \qquad (g \text{ elemanı } p\text{-düzenli}) . $$
Demek ki $D$'nin bir satırı, $\chi$'nin $p$-düzenli sınıflara kısıtlamasının @thm:modr-brauer-basis teoremindeki tabanda yazılışıdır.

::: algorithm alg:modr-brauer (Ayrışım matrisleri)
Girdi: $G$'nin bazı temsillerinde üreteçlerinin tam sayı matrisleri ve bir $p$ asalı. Çıktı: $p$ modülündeki bileşim çarpanlarının Brauer karakterleri, $D$ matrisi ve @sec:modr-cartan kısmındaki $C$ matrisi.

1. Matrisleri $p$ modülünde indirgeyin ve bileşim çarpanlarını @alg:modr-spin ile bulun. Bu adım $\mathbb{F}_p$ üzerinde çalışır, dolayısıyla her basit modülün $\mathbb{F}_p$ üzerinde tanımlı olmasını gerektirir. Bu, simetrik gruplar için geçerlidir.
2. Her çarpan için ve elemanlarının mertebesi $e$ olan her $p$-düzenli sınıf için Brauer değerini hesaplayın. Her $d \mid e$ için $\Phi_d$, $p$ modülünde indirgenemezse, $F$'deki kökleri mertebesi $d$ olan özdeğerlerdir. Bunlar ilkel $d$. birim köklerinin hepsine yükseltilir; bu köklerin toplamı @prop:bpq-primitive-sums önermesindeki $r_d(1)$'dir.
3. Brauer karakterleri eşit olan çarpanları eşleyin ve sayın; bunlar @thm:modr-brauer-nesbitt gereğince eşit modüllerdir.
:::

Adım 2'de, $A$ elemanın matrisi olmak üzere, $n_d$, $\Phi_d(A)$'nın çekirdeğinin boyutu olsun. O zaman $\Phi_d$'nin her kökü $n_d/\phi(d)$ kez özdeğerdir ve Brauer değeri $r_d(1)n_d/\phi(d)$'lerin toplamıdır.

```go file=examples/A8/modular/modular.go region=brauer
for d := 1; d <= m; d++ {
    if m%d != 0 {
        continue
    }
    if orderMod(p, d) != totient(d) {
        return 0, false
    }
    f := cyclotomic(d)
    fa := make(fingroup.Mat, n) // Phi_d(a), by Horner's rule
    for i := range fa {
        fa[i] = make([]int, n)
    }
    for k := len(f) - 1; k >= 0; k-- {
        fa = fingroup.MulMod(fa, a, p)
        for i := range fa {
            fa[i][i] = mod(fa[i][i]+f[k], p)
        }
    }
    nd := n - rank(fa, p)
    val += mobius(d) * nd / totient(d)
}
```

Program, bir $\Phi_d$, $\Phi_7$'nin $2$ modülünde olduğu gibi, $p$ modülünde indirgenebilirse o sınıfı reddeder. Aşağıdaki gruplar için bu durum ortaya çıkmaz.

::: proposition prop:modr-small (Küçük ayrışım matrisleri) {lean="none: the statement is a computation with a concrete character table, which is left to a later pass"}
Karakterler, Bölüm 4'teki gibi, $S_3$ için $1, \operatorname{sgn}, \chi_2$ ve $S_4$ için $1, \operatorname{sgn}, \chi_2, \chi_3, \chi_3'$ olarak sıralandığında matrisler şunlardır:
$$ D_{S_3, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \end{pmatrix}, \quad D_{S_3, 3} = \begin{pmatrix} 1 & 0 \\ 0 & 1 \\ 1 & 1 \end{pmatrix}, \quad D_{S_4, 2} = \begin{pmatrix} 1 & 0 \\ 1 & 0 \\ 0 & 1 \\ 1 & 1 \\ 1 & 1 \end{pmatrix}, $$
ve $D_{S_4, 3}$'ün satırları $(1, 0, 0, 0)$, $(0, 1, 0, 0)$, $(1, 1, 0, 0)$, $(0, 0, 1, 0)$ ve $(0, 0, 0, 1)$'dir.
:::

::: proof
Basit modüller @sec:modr-count kısmındakilerdir. $p = 2$'de $S_3$ için ve $p = 2$'de $S_4$ için $1$ ve $(1\,2\,3)$'ün sınıflarını alın. $V_0$ modülü, $\mathbb{Z}^3$'te koordinatlarının toplamı $0$ olan vektörlerin kafesinin indirgemesidir, dolayısıyla $\varphi_{V_0}$ bu sınıflar üzerinde $S_3$'ün $\chi_2$'si, yani $(2, -1)$'dir; $\varphi_1 = (1, 1)$'dir. $S_4$ için orada $\chi_2 = (2, -1)$ ve $\chi_3 = \chi_3' = (3, 0) = \varphi_1 + \varphi_{V_0}$'dır. $p = 3$'te $S_3$ için $1$ ve $(1\,2)$'yi alın: $\chi_2 = (2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$ olur. $p = 3$'te $S_4$ için $W$, $\mathbb{Z}^4$'te koordinatlarının toplamı $0$ olan vektörlerin kafesinin indirgemesidir, dolayısıyla $p$-düzenli sınıflar üzerinde $\varphi_W = \chi_3$ ve $\varphi_{W \otimes \operatorname{sgn}} = \chi_3'$ olur. $1$, $(1\,2)$, $(1\,2)(3\,4)$ ve $(1\,2\,3\,4)$'ün sınıfları üzerinde $\chi_2 = (2, 0, 2, 0) = \varphi_1 + \varphi_{\operatorname{sgn}}$'dir.
:::

Paketin testleri bu matrisleri ve @exr:modr-specht alıştırmasında $S_5$'inkileri bulur. @fig:modr-decomposition, $S_4$'ün iki matrisini çizer.

::: figure fig:modr-decomposition {fig=a8-modr-decomposition width=0.9}
$S_4$'ün $p = 2$ ve $p = 3$'teki ayrışım matrisleri, ızgara olarak. Bir satır bir karakter, bir sütun bir basit modüldür ve dolu bir hücre $1$ olan bir elemandır.
:::

::: corollary cor:modr-coprime (Aralarında asal durum) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$p \nmid |G|$ ise her $\chi \in \operatorname{Irr}(G)$'nin indirgemesi basittir ve $\chi \mapsto \bar\chi$, basit modüllerin kümesine birebir ve örten bir eşlemedir. Demek ki sütunların uygun bir sırası için $D$ birim matristir.
:::

::: proof
Burada @thm:msk-maschke gereğince $k[G]$ yarı basittir, dolayısıyla $n_j = \dim S_j$ ve $\sum_j n_j^2 = |G|$ olmak üzere $k[G] \cong \bigoplus_j S_j^{n_j}$'dir (@cor:artw-closed). Ayrıca $k[G]$, düzenli temsilin $R[G]$ kafesinin indirgemesidir; bu temsilin karakteri $\sum_\chi \chi(1)\chi$'dir. Brauer karakterlerini karşılaştırınca $n_j = \sum_\chi d_{\chi j}\chi(1)$ olur. $D$'nin her satırında sıfırdan farklı bir eleman vardır. Demek ki
$$ |G| = \sum_j n_j^2 \ge \sum_j\sum_\chi d_{\chi j}^2\chi(1)^2 \ge \sum_\chi \chi(1)^2 = |G| . $$
Eşitlik, her satırda sıfırdan farklı tam olarak bir eleman bulunmasını ve bunun $1$ olmasını, her sütunda da sıfırdan farklı en çok bir eleman bulunmasını zorunlu kılar. Her sınıf $p$-düzenli olduğundan $D$ karedir, dolayısıyla bir permütasyon matrisidir.
:::

::: check chk:modr-decomposition
1. $S_4$'ün $p = 2$'deki basit modüllerinin boyutlarını, karakterlerin ilk sütunundan ve $D_{S_4, 2}$'den okuyun.
2. $D$'nin her satırının, $\dim S_j$ ile ağırlıklandırılmış toplamı neden $\chi(1)$'e eşittir?
3. $p = 3$'te $C_3$ için $D$ nedir?
:::
