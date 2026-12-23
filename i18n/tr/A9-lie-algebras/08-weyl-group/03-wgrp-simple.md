---
title: "Basit yansımalar"
source: content/A9-lie-algebras/08-weyl-group/03-wgrp-simple.md
source_hash: "d02a0394"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$W$ grubu bütün yansımalarla tanımlanır. Bir taban bize, her basit kök için yalnız bir tane olmak üzere, daha küçük bir üreteç kümesi verir.

::: definition def:wgrp-simple-reflection (Basit yansıma)
$\Delta = \{\alpha_1, \dots, \alpha_\ell\}$, $\Phi$'nin bir tabanı olsun. $1 \leq i \leq \ell$ için $s_i = s_{\alpha_i}$ dönüşümlerinin her birine $\Delta$'nın bir **basit yansıma**sı (simple reflection) denir.
:::

::: lean def:wgrp-simple-reflection
:::

## Bir basit yansıma tek bir pozitif kökü dışarı taşır

::: lemma lem:wgrp-simple-permutes (Bir basit yansıma ve pozitif kökler)
$s_i$ basit yansıması $\alpha_i$'yi $-\alpha_i$'ye gönderir ve öteki pozitif kökleri permüte eder: $s_i(\Phi^+ \setminus \{\alpha_i\}) = \Phi^+ \setminus \{\alpha_i\}$.
:::

::: proof
$\beta = \sum_j k_j\alpha_j$, $\beta \neq \alpha_i$ olan bir pozitif kök olsun. (R2) gereğince $\beta$, $\alpha_i$'nin bir katı değildir. Demek ki $k_j > 0$ olan bir $j \neq i$ vardır. $s_i(\beta) = \beta - \langle\beta, \alpha_i\rangle\alpha_i$ kökünün $\alpha_j$'deki katsayısı aynı $k_j > 0$'dır. (B2) gereğince bu bir pozitif köktür. $k_j \neq 0$ olduğundan $\alpha_i$ değildir. Demek ki $s_i$, sonlu $\Phi^+ \setminus \{\alpha_i\}$ kümesini kendi içine götürür ve birebirdir.
:::

::: lean lem:wgrp-simple-permutes
:::

Bu, odalar için şu anlama gelir. $\gamma \in C$ olsun. Bir $\beta \neq \alpha_i$ pozitif kökü için $(s_i\gamma, \beta) = (\gamma, s_i\beta) > 0$ ve $(s_i\gamma, \alpha_i) < 0$'dır. Demek ki $C$ ve $s_iC$, $\alpha_i$'nin aynası dışında her aynanın aynı tarafındadır. @exr:wgrp-simple-permutes öteki yönde ilerler ve lemmayı odaların resminden ispatlar.

## Basit yansımalar $W$'yi üretir

::: theorem thm:wgrp-generated (Basit yansımalarla üretme) {lean="none: Mathlib does not prove that the simple reflections of a base generate the Weyl group"}
$\Delta$, $\Phi$'nin bir tabanı olsun.

1. Her $\beta$ kökü için, $\beta = w\alpha_i$ olacak biçimde bir $\alpha_i \in \Delta$ ve basit yansımaların bir $w$ çarpımı vardır.
2. $W$'yi $s_1, \dots, s_\ell$ üretir.
:::

::: proof
1. $\beta$ pozitif ise bu, @prop:rsys-add-simple önermesinin 3. maddesidir. $\beta$ negatif ise basit yansımaların bir $w$ çarpımıyla $-\beta = w\alpha_i$ ve $\beta = w(-\alpha_i) = ws_i\alpha_i$'dir.

2. $\beta \in \Phi$ olsun. 1. maddeye göre basit yansımaların bir $w$ çarpımıyla $\beta = w\alpha_i$'dir. @prop:wgrp-finite önermesinin 3. maddesine göre $s_\beta = ws_iw^{-1}$'dir. Basit yansımaların bir çarpımının tersi, ters sıradaki çarpımdır. Demek ki $s_\beta$, basit yansımaların bir çarpımıdır. $s_\beta$ yansımaları $W$'yi üretir.
:::

Demek ki rankı $\ell$ olan bir kök sisteminin, $\ell$ üreteçli bir Weyl grubu vardır. $A_n$ için basit yansımalar, komşu harflerin $(i\ \ i{+}1)$ transpozisyonlarıdır ve 2. madde, @prop:alt-transpositions-generate önermesinin 2. maddesidir. $B_n$ ve $C_n$ için komşu koordinatların aynı transpozisyonları ve son koordinatta tek bir işaret değişikliği vardır. $D_n$ için son basit yansıma, son iki koordinatın yerlerini ve her ikisinin işaretini değiştirir.

1\. madde, $W$'nin $\Phi$'deki her yörüngesinin bir basit kök içerdiğini söyler. $B_2$'de, $W$ uzunlukları koruduğundan, iki yörünge vardır: uzun kökler ve kısa kökler. $A_2$'de tek bir yörünge vardır: $s_1s_2(\alpha_1) = \alpha_2$.

## Bir yörüngeyi hesaplama

$W$ ile hesap yapmak için yalnızca $a_{ij} = \langle\alpha_i, \alpha_j\rangle$ tam sayıları gerekir. Bir $v$ vektörünü, $1 \leq j \leq \ell$ için $p_j = \langle v, \alpha_j\rangle$ tam sayılarıyla ya da gerçek sayılarıyla betimleriz. $\Delta$, $E$ vektör uzayının bir tabanı olduğundan bunlar $v$'yi belirler. $s_iv = v - p_i\alpha_i$ vektörünün sayıları şunlardır:
$$ \langle s_iv, \alpha_j\rangle = p_j - p_ia_{ij} . $$ {#eq:wgrp-point}

```go file=examples/A9/weyl/weyl.go region=reflect
q := make([]int, len(p))
for j := range p {
    q[j] = p[j] - p[i]*a[i][j]
}
```

::: algorithm alg:wgrp-orbit (Bir vektörün yörüngesi)
Girdi: $a_{ij}$ tam sayıları ve $p_j$ sayılarıyla verilen bir $v$ vektörü. Çıktı: $Wv$ yörüngesi ve her nokta için, $v$'den o noktaya götüren basit yansımaların en küçük sayısı.

1. $v$'yi $0$ sayısıyla bir listeye koyun.
2. Listenin noktalarını sıralarıyla alın. Her $u$ noktası ve her $i$ için $s_iu$'yu @eq:wgrp-point ile hesaplayın. Yeni ise onu, $u$'nun sayısı artı $1$ sayısıyla listenin sonuna ekleyin.
3. Listenin her noktası işlenmiş olduğunda durun.
:::

Yörünge sonludur, dolayısıyla algoritma durur. O zaman liste her $s_i$ altında kapalıdır, dolayısıyla @thm:wgrp-generated gereğince $W$ altında kapalıdır. Bu, A3'ün yörünge algoritmasıdır (@alg:act-orbit), yani bir genişlik öncelikli aramadır. Noktalar sayılarının sırasıyla gelir ve sayılar olanaklı en küçük sayılardır. Programda `k`, kullanılan basit yansımaların sayısıdır, dolayısıyla grubun tamamı için `k`, $\ell$'dir.

```go file=examples/A9/weyl/weyl.go region=orbit
orbit, steps = [][]int{p}, []int{0}
found := map[string]bool{fmt.Sprint(p): true}
for n := 0; n < len(orbit); n++ {
    for i := 0; i < k; i++ {
        q := Reflect(a, orbit[n], i) // s_i applied to the point
        if !found[fmt.Sprint(q)] {
            found[fmt.Sprint(q)] = true
            orbit = append(orbit, q)
            steps = append(steps, steps[n]+1)
        }
    }
}
```

::: example ex:wgrp-orbit-a2 ($A_2$'nin iki yörüngesi)
Burada $a_{11} = a_{22} = 2$ ve $a_{12} = a_{21} = -1$'dir, dolayısıyla $s_1(p_1, p_2) = (-p_1, p_1 + p_2)$ ve $s_2(p_1, p_2) = (p_1 + p_2, -p_2)$'dir. $(1, 0)$'dan $s_1$ dönüşümü $(-1, 1)$'i, sonra $s_2$, $(0, -1)$'i verir ve yeni bir şey çıkmaz. Yörüngenin $3$ noktası vardır. $(1, 1)$'den bir adım sonra $(-1, 2)$ ve $(2, -1)$'i, iki adım sonra $(1, -2)$ ve $(-2, 1)$'i, üç adım sonra $(-1, -1)$'i elde ederiz. Bu yörüngenin $6$ noktası vardır.
:::

::: check chk:wgrp-simple
1. $\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = \varepsilon_2$ ile, $B_2$'nin her pozitif kökünün $s_1$ altındaki görüntüsünü bulun.
2. $A_2$'nin $\alpha_1 + \alpha_2$'sine göre yansımayı basit yansımaların bir çarpımı olarak yazın.
3. $B_2$'de algoritmayı $(p_1, p_2) = (0, 1)$'den başlatın. Yörüngenin kaç noktası vardır?
:::
