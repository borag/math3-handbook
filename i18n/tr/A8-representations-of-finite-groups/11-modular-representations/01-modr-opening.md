---
title: "p mertebeyi böldüğünde"
source: content/A8-representations-of-finite-groups/11-modular-representations/01-modr-opening.md
source_hash: "103fe9f9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Maschke teoremi (@thm:msk-maschke), $|G|$'nin $k$'de tersinir olmasını gerektirir. Bu bölümde $k$, karakteristiği $p$ olan bir cisimdir ve $p \mid |G|$'dir. $G$'nin böyle bir cisim üzerindeki bir temsili bir [[modular-representation|modüler temsil]]dir. Bölüm 2, 3 ve 4'ün teorisinden geriye ne kalır?

## $S_3$'ün permütasyon modülü

$S_3$, $k^3$'ün koordinatlarını permüte etsin. $u = (1, 1, 1)$'in gerdiği $L$ doğrusunu ve koordinatlarının toplamı $0$ olan vektörlerin $V_0$ düzlemini korur. $u$ vektörünün koordinatlarının toplamı $3$'tür.

$U$, $0$ olmayan ve $L$ olmayan bir alt modül olsun. O zaman $U$, iki koordinatı farklı, diyelim $v_1 \ne v_2$ olan bir $v$ vektörü içerir. $s = (1\,2)$ ile $v - sv = (v_1 - v_2)(1, -1, 0)$ vektörü $U$'dadır, dolayısıyla $(1, -1, 0) \in U$ olur. Bunun $S_3$ altındaki görüntüleri $V_0$'ı gerer, dolayısıyla $V_0 \subseteq U$'dur. Demek ki her alt modül ya $0$'dır ya $L$'dir ya da $V_0$'ı içerir.

$p = 2$ için $3$ toplamı $1$'dir, dolayısıyla $u \notin V_0$ ve $k^3 = L \oplus V_0$ olur. Alt modüller $0$, $L$, $V_0$ ve $k^3$'tür; $V_0$ basittir. $p = 3$ için $3$ toplamı $0$'dır, dolayısıyla $L \subset V_0$ olur. Alt modüller $0 \subset L \subset V_0 \subset k^3$ zincirini oluşturur ve $L$'nin tümleyeni yoktur (@fig:modr-opening). Çarpanlar sırasıyla aşikâr modül, $s$ elemanı $V_0/L$ üzerinde $-1$ olarak etki ettiğinden işaret modülü ve yine aşikâr modüldür.

Demek ki $p = 3$ için $k^3$ modülü basit modüllerin bir toplamı değildir ve basit de değildir. $\mathbb{F}_2$ üzerinde aynı modül ayrılır, ama @prop:msk-converse gereğince $\mathbb{F}_2[S_3]$ grup cebiri yine de basit modüllerin bir toplamına ayrılmaz.

## Mertebesi $p$ olan devirli grup

$G = C_p$ için teorem tümüyle geçersizdir. A4, @thm:canf-jordan teoremindeki Jordan bloklarını hatırlayın.

::: proposition prop:modr-cyclic-p (Karakteristik $p$'de $C_p$'nin modülleri) {lean="none: the statement needs the structure of the modules over k[x]/((x - 1)^p), which is long and left to a later pass"}
$G = \langle g \rangle$'nin mertebesi $p$ ve $\operatorname{char} k = p$ olsun.

1. $g \mapsto x$ ile $k[G] \cong k[x]/((x - 1)^p)$'dir.
2. $1 \le j \le p$ için $J_j = k[x]/((x - 1)^j)$ olsun. Sonlu boyutlu her $k[G]$-modülü, $J_j$ modüllerinin bir direkt toplamıdır ve her boyuttaki toplam terimlerinin sayısı modül tarafından tek biçimde belirlenir.
3. $J_j$'nin alt modülleri $0 \le i \le j$ için $(x - 1)^i J_j$'lerdir ve bir zincir oluştururlar. Demek ki $J_j$ ayrışmazdır ve yalnızca $j = 1$ için basittir.
:::

::: proof
1. $k[G]$ cebirinin tabanı, $g^p = 1$ olmak üzere $1, g, \dots, g^{p-1}$'dir, dolayısıyla $k[G] \cong k[x]/(x^p - 1)$ olur. $0 < i < p$ olan $\binom{p}{i}$ binom katsayıları $p$ ile bölünür, dolayısıyla $k[x]$'te $(x - 1)^p = x^p - 1$'dir.

2. $g$, $V$ üzerinde $A$ matrisiyle etki etsin. 1. maddeye göre $(A - I)^p = 0$'dır, dolayısıyla $A$'nın karakteristik polinomu, parçalanan $(x - 1)^n$'dir. A4, @thm:canf-jordan gereğince $A$, sıra farkıyla tek olan, $J_e(1)$ Jordan bloklarının bir toplamına benzerdir; $(A - I)^p = 0$ olduğundan $e \le p$'dir. $J_e(1)$ bloğu, $x$'in $J_e$ üzerindeki etkisinin $(x - 1)^{e-1}, \dots, (x - 1), 1$ tabanındaki matrisidir.

3. $N$, $x - 1$'in $J_j$ üzerindeki etkisi olsun. O zaman $\ker N^d = (x - 1)^{j-d} J_j$'nin boyutu $d$'dir. $U$, boyutu $d$ olan bir alt modül olsun. O zaman $N$, $U$ üzerinde nilpotenttir, dolayısıyla $N^d U = 0$ ve $U \subseteq \ker N^d$ olur. Boyutlar eşittir, dolayısıyla $U = \ker N^d$'dir. Sıfırdan farklı iki alt modülün ikisi de $\ker N$'yi içerir, dolayısıyla kesişimleri $0$ değildir ve $J_j$ ayrışmazdır. $j \ge 2$ için $\ker N$ doğrusu, $J_j$'den farklı bir alt modüldür.
:::

@fig:modr-jordan, $p = 5$ durumunu gösterir. `examples/A8/modular` paketi 3. maddeyi $p \le 5$ için bütün durumları deneyerek kontrol eder. Paketin ana aracı, bir vektörün gerdiği alt modülü bulur.

::: algorithm alg:modr-spin (Bir vektörü yayma)
Girdi: $G$'nin üreteçleri için $\mathbb{F}_p$ üzerinde $A_1, \dots, A_r$ matrisleri ve bir $v$ vektörü. Çıktı: $v$'nin gerdiği alt modülün bir tabanı.

1. $v$'yi bir yığına koyun ve boş tabanla başlayın.
2. Yığından bir $w$ vektörü alın. $w$ tabanın gerdiği uzayda değilse onu tabana ekleyin ve $A_1w, \dots, A_rw$'yi yığına koyun.
3. Yığın boşalana kadar 2. adımı tekrarlayın.
:::

```go file=examples/A8/modular/modular.go region=spin
todo := [][]int{v}
for len(todo) > 0 {
    w := todo[len(todo)-1]
    todo = todo[:len(todo)-1]
    if insert(&rows, &piv, w, p) {
        for _, g := range gens {
            todo = append(todo, apply(g, w, p))
        }
    }
}
```

Sonucun gerdiği uzay $v$'yi içerir ve her $A_i$ onu kendi içine gönderir; eklenen her vektör de $v$'yi içeren her alt modüldedir.

::: figure fig:modr-jordan {fig=a8-modr-jordan width=0.95}
$\mathbb{F}_5[C_5]$'in $J_1, \dots, J_5$ beş modülü; burada $J_5 = \mathbb{F}_5[C_5]$'tir. Her nokta bir $(x - 1)^i$ taban vektörüdür ve $x - 1$ bir noktayı bir adım aşağı taşır. $J_5$'in sıfırdan farklı alt modülleri, noktalarının en alttan başlayan beş parçasıdır ve bir zincir oluştururlar.
:::

::: algorithm alg:modr-jordan ($J_j$'nin alt modülleri)
Girdi: $p$ ve $j \le p$. Çıktı: her $d$ için, boyutu $d$ olan bir alt modül geren vektörlerin sayısı ve bu türden her alt modülün, ilk $d$ taban vektörünün gerdiği uzay olup olmadığı.

1. Sıfırdan farklı her $v \in \mathbb{F}_p^j$ için $v$'yi @alg:modr-spin ile yayın; $d$, sonucun boyutu olsun.
2. Bütün taban vektörlerinin $d$ konumundan sonra sıfır olduğunu test edin.
:::

```go file=examples/A8/modular/modular.go region=jordan
for {
    i := 0
    for i < k && v[i] == p-1 {
        v[i] = 0
        i++
    }
    if i == k {
        break
    }
    v[i]++
    S := Spin(g, v, p)
    d := len(S)
    count[d]++
    for _, row := range S {
        for j := d; j < k; j++ {
            ok = ok && row[j] == 0
        }
    }
}
```

Bu sayı her $d$ için $p^d - p^{d-1}$'dir, yani $\ker N^d$'nin $\ker N^{d-1}$'de olmayan vektörlerinin sayısıdır.

## İki üreteç

$C_p$'nin modülleri sınıflandırılabilir, çünkü $k[C_p]$, $k[x]$ esas ideal bölgesinin bir bölüm halkasıdır ve A4, @thm:snf-structure uygulanır. Klein grubu farklıdır. $\mathbb{F}_2$ üzerinde $x = a - 1$ ve $y = b - 1$ alın. O zaman $\mathbb{F}_2[C_2 \times C_2] \cong \mathbb{F}_2[x, y]/(x^2, y^2)$ olur ve @exr:modr-klein, boyutu çift sayı olan ayrışmaz modülleri, her çift boyut için bir tane olmak üzere, kurar. Demek ki A4'ün Bölüm 9'undaki yapı teoreminin bu cebir için bir benzeri yoktur.

::: check chk:modr-opening
1. $\mathbb{F}_5$ üzerinde $L = k(1, 1, 1)$, $S_3$'ün permütasyon modülünün bir toplam terimi midir?
2. $\mathbb{F}_3$ üzerinde $J_3$'ün kaç vektörü bütün $J_3$'ü gerer?
3. $\mathbb{F}_2$ üzerinde $J_2$'nin neden boyutu $1$ olan yalnızca bir alt modülü vardır?
:::
