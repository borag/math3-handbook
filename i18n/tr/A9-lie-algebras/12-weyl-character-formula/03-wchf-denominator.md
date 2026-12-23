---
title: "Weyl vektörü ve payda"
source: content/A9-lie-algebras/12-weyl-character-formula/03-wchf-denominator.md
source_hash: "ce57aec5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_2$ için payda, $\alpha$ pozitif kök ve $x = e^{\alpha/2}$ olmak üzere $x - x^{-1}$'dir. Genel olarak böyle çarpanların bütün pozitif kökler üzerinden çarpımını alırız.

## Weyl vektörü

::: definition def:wchf-weyl-vector (Weyl vektörü)
$\Phi$'nin ve $\Delta$'nın **Weyl vektörü** (Weyl vector), pozitif köklerin toplamının yarısıdır:
$$ \rho = \tfrac12\sum_{\alpha \in \Phi^+} \alpha . $$
:::

::: lean def:wchf-weyl-vector
:::

Onunla @eq:hwm-rho eşitliğinde karşılaştık. Köklerin bir toplamının yarısı bir ağırlık olmayabilir, dolayısıyla sıradaki iddia kendiliğinden doğru değildir.

::: proposition prop:wchf-rho (Temel ağırlıklar cinsinden Weyl vektörü) {lean="none: needs the existence of the fundamental weights, which Mathlib does not give"}
$\rho = \omega_1 + \dots + \omega_\ell$. Özel olarak $\rho \in \Lambda$'dır ve her $i$ için $\langle\rho, \alpha_i\rangle = 1$'dir.
:::

::: proof
$1 \leq i \leq \ell$ olsun. @lem:wgrp-simple-permutes gereğince $s_i$, $\alpha_i$ dışındaki pozitif kökleri permüte eder ve $\alpha_i$'yi $-\alpha_i$'ye götürür. Demek ki $2\rho$ toplamı $-2\alpha_i$ kadar değişir ve $s_i\rho = \rho - \alpha_i$'dir. Oysa $s_i\rho = \rho - \langle\rho, \alpha_i\rangle\alpha_i$'dir. Demek ki $\langle\rho, \alpha_i\rangle = 1$'dir. $\omega_1 + \dots + \omega_\ell$ vektörünün değerleri aynıdır ve $E$'nin bir vektörünü bu değerler belirler.
:::

Demek ki $\rho$ baskındır ve bütün koordinatları $1$'dir. Her $i$ için $\langle\nu, \alpha_i\rangle \geq 1$ ise $\nu \in \Lambda$'ya kesin baskın deriz. Önermeye göre kesin baskın ağırlıklar, $\lambda \in \Lambda^+$ olan $\lambda + \rho$'lardır.

::: example ex:wchf-rho-rank-two (Rank iki)
$A_2$ için $\rho = \alpha_1 + \alpha_2$ elde ederiz. $B_2$ için pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$'dir, dolayısıyla $\rho = \tfrac32\alpha_1 + 2\alpha_2$'dir. Bu, $\Lambda$'dadır ama $Q$'da değildir. $G_2$ için $\rho = 5\alpha_1 + 3\alpha_2$ elde ederiz (@exr:wchf-rho-g2). @fig:wchf-rho üç durumu gösterir.
:::

::: figure fig:wchf-rho {fig=a9-wchf-rho width=0.98}
İnce oklarla $A_2$, $B_2$ ve $G_2$'nin pozitif kökleri, kalın okla $\rho$ Weyl vektörü. Gölgeli parça temel odadır. Her durumda $\rho$, odanın duvarları üzerindeki kesikli doğruların uçları olan iki temel ağırlığın toplamıdır. $A_2$ için $\rho$'nun oku üçüncü kök olan $\alpha_1 + \alpha_2$'yi örter.
:::

## Alterne toplamlar

$w \in W$ için $\varepsilon(w) = \det w = \pm 1$, $E$ üzerindeki determinant olsun. @def:wgrp-length gereğince bu, $\ell(w)$, $w$'nin uzunluğu olmak üzere $(-1)^{\ell(w)}$'dir. $\varepsilon : W \to \{1, -1\}$ dönüşümü, her $\alpha$ kökü için $\varepsilon(s_\alpha) = -1$ olan bir homomorfizmadır. Bu işaret, köşegen matrisler üzerindeki $\varepsilon_i$ fonksiyonlarından biri değildir.

Her $w \in W$ için $w(f) = \varepsilon(w)f$ ise $f \in \mathbb{Z}[\Lambda]$'ya alterne deriz. $\nu \in \Lambda$ için şunu koyalım:
$$ A_\nu = \sum_{w \in W} \varepsilon(w)\, e^{w\nu} . $$ {#eq:wchf-alternating}
Bu alternedir: $w$'nin yerine $u^{-1}w$ koyduğumuzda $u(A_\nu) = \sum_w \varepsilon(w)e^{uw\nu} = \varepsilon(u)A_\nu$ olur.

::: lemma lem:wchf-alternating (Alterne elemanlar) {lean="none: needs the action of the Weyl group on the group ring and the sign of its elements; Mathlib has neither"}
$\mathbb{Z}[\Lambda]$'daki her alterne $f = \sum_\nu f_\nu e^\nu$ şudur:
$$ f = \sum_{\nu} f_\nu A_\nu , $$
burada toplam, kesin baskın $\nu \in \Lambda$'lar üzerindendir.
:::

::: proof
$w(f) = \varepsilon(w)f$ eşitliğinde $e^{w\nu}$'nün katsayılarını karşılaştırın. Bu, $f_\nu = \varepsilon(w)f_{w\nu}$ verir, dolayısıyla her $w$ ve $\nu$ için $f_{w\nu} = \varepsilon(w)f_\nu$'dür.

Bir $\alpha$ kökü için $(\nu, \alpha) = 0$ olduğunu varsayalım. O zaman $s_\alpha\nu = \nu$ ve $f_\nu = -f_\nu$'dür. Demek ki $f_\nu = 0$'dır. Öteki $\nu \in \Lambda$'lar odaların içindedir. @thm:wgrp-regular gereğince $W$ odaları permüte eder ve yalnızca $w = 1$ bir odayı kendisine götürür. Demek ki böyle her ağırlık, tam olarak bir $w \in W$ ve temel odadaki tam olarak bir $\nu \in \Lambda$ için $w\nu$'dür. Bu $\nu$'ler için her $i$'de $\langle\nu, \alpha_i\rangle > 0$'dır, dolayısıyla kesin baskındırlar. Şimdi $f = \sum_\nu\sum_w f_{w\nu}e^{w\nu} = \sum_\nu f_\nu A_\nu$'dür.
:::

## Payda özdeşliği

::: definition def:wchf-denominator (Weyl paydası)
$\Phi$'nin ve $\Delta$'nın **Weyl paydası** (Weyl denominator) şudur:
$$ D = e^\rho\prod_{\alpha \in \Phi^+} (1 - e^{-\alpha}) \in \mathbb{Z}[\Lambda] . $$ {#eq:wchf-denominator}
:::

::: lean def:wchf-denominator
:::

Onu daha simetrik bir biçimde yazabiliriz. $\tfrac12\alpha$ vektörleri $\Lambda$'da olmayabilir: $\mathfrak{sl}_3$ için $\langle\tfrac12\alpha_1, \alpha_2\rangle = -\tfrac12$'dir. Ama $\tfrac12\Lambda$ kafesindedirler. Aynı biçimde tanımlanan $\mathbb{Z}[\tfrac12\Lambda]$ halkası $\mathbb{Z}[\Lambda]$'yı içerir ve $W$ onun üzerinde etki eder. Orada
$$ D = \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) , $$ {#eq:wchf-denominator-half}
çünkü $e^{\alpha/2}(1 - e^{-\alpha}) = e^{\alpha/2} - e^{-\alpha/2}$'dir ve $e^{\alpha/2}$'lerin çarpımı $e^\rho$'dur. Tek tek çarpanlar daha büyük kafesi gerektirir. Çarpım gerektirmez, çünkü $\rho \in \Lambda$'dır.

::: proposition prop:wchf-denominator (Payda özdeşliği) {lean="none: needs alternating elements and the longest element, which Mathlib does not have"}
$$ \prod_{\alpha \in \Phi^+} (e^{\alpha/2} - e^{-\alpha/2}) = \sum_{w \in W} \varepsilon(w)\, e^{w\rho} . $$ {#eq:wchf-identity}
:::

::: proof
Plan, $D$'nin alterne olduğunu, sonra da onda yalnız bir kesin baskın ağırlığın ortaya çıkabileceğini göstermektir.

*$D$ alternedir.* $s_i$'yi @eq:wchf-denominator-half eşitliğine uygulayın. @lem:wgrp-simple-permutes gereğince $s_i$, $\alpha \neq \alpha_i$ olan çarpanları permüte eder. $\alpha_i$'nin çarpanı $e^{-\alpha_i/2} - e^{\alpha_i/2}$ olur, yani işaret değiştirir. Demek ki $s_i(D) = -D$'dir. $s_i$'ler $W$'yi üretir (@thm:wgrp-generated), dolayısıyla her $w$ için $w(D) = \varepsilon(w)D$'dir.

*Yalnız bir ağırlık kalır.* @eq:wchf-denominator eşitliğindeki çarpımı açın. Terimler $\pm e^{\rho - \gamma}$'dır; burada $\gamma$, birbirinden farklı pozitif köklerin bir toplamıdır. Demek ki $D$'deki her ağırlık $\leq \rho$'dur. $e^\rho$'nun katsayısı $1$'dir, çünkü yalnızca boş toplam $\gamma = 0$ verir. $\nu$, $D$'deki katsayısı $\neq 0$ olan kesin baskın bir ağırlık olsun. O zaman $\tau \in \Lambda^+$ olmak üzere $\nu = \rho + \tau$'dur ve $-\tau = \rho - \nu$, $k_i \geq 0$ olan bir $\sum k_i\alpha_i$ toplamıdır. Demek ki
$$ (\tau, \tau) = -\sum_i k_i(\tau, \alpha_i) \leq 0 , $$
ve $\tau = 0$'dır. @lem:wchf-alternating gereğince $D = A_\rho$'dur.
:::

$N$, pozitif köklerin sayısı olmak üzere, özdeşlik, çarpımın $2^N$ teriminden $\lvert W\rvert$ tanesi dışında hepsinin birbirini götürdüğünü söyler. $A_2$, $B_2$ ve $G_2$ için $8$, $16$ ve $64$ terim vardır ve bunların $6$, $8$ ve $12$ tanesi kalır.

::: example ex:wchf-vandermonde ($\mathfrak{sl}_n$'nin paydası)
$x_i = e^{\varepsilon_i}$ olsun, dolayısıyla $x_1 \cdots x_n = 1$'dir. Pozitif kökler, $i < j$ olan $\varepsilon_i - \varepsilon_j$'lerdir. $\varepsilon_1 + \dots + \varepsilon_n = 0$ olduğundan $\rho = \sum_i (n - i)\varepsilon_i$'dir. Demek ki $e^\rho = \prod_{i<j} x_i$'dir ve
$$ D = \prod_{i < j} x_i(1 - x_jx_i^{-1}) = \prod_{i < j} (x_i - x_j), \qquad A_\rho = \sum_{\sigma \in S_n} \operatorname{sgn}(\sigma) \prod_{i=1}^{n} x_{\sigma(i)}^{n-i} . $$
Toplam, $(x_i^{n-j})$ matrisinin determinantıdır. Demek ki $\mathfrak{sl}_n$ için payda özdeşliği, Vandermonde determinantının çarpım formülüdür.
:::

::: algorithm alg:wchf-alternating (Alterne toplam)
Girdi: $\langle\alpha_i, \alpha_j\rangle$ tam sayıları ve kesin baskın bir $\nu$ ağırlığı. Çıktı: $A_\nu$'nün katsayıları.

1. $\nu$'ye $1$ katsayısını verin ve onu bir listeye koyun.
2. Listenin her $\mu$ elemanı için, sırayla, ve her $i$ için $s_i\mu$'yü hesaplayın. Yeniyse ona $\mu$'nün katsayısını ters işaretle verin ve onu listenin sonuna ekleyin.
3. Ağırlıkları katsayılarıyla birlikte döndürün.
:::

Algoritma, @alg:hwm-orbit gibi, $\nu$'nün yörüngesini listeler. @thm:wgrp-regular gereğince $w\nu$ ağırlıkları birbirinden farklıdır, dolayısıyla liste $\lvert W\rvert$ elemanla biter ve $w\nu$'nün katsayısı $\varepsilon(w)$'dir.

```go file=examples/A9/characters/laurent.go region=alternating
sum := Laurent{p: 1}
for list := []Weight{p}; len(list) > 0; list = list[1:] {
    for i := range c {
        q := weyl.Reflect(c, list[0][:], i)
        if image := (Weight{q[0], q[1]}); sum[image] == 0 {
            sum[image] = -sum[list[0]] // one more reflection
            list = append(list, image)
        }
    }
}
return sum
```

::: check chk:wchf-denominator
1. $\mathfrak{sl}_4$ için $\rho$'yu $\alpha_1, \alpha_2, \alpha_3$ cinsinden hesaplayın.
2. $A_2$'de $\nu = \omega_1$ için $A_\nu$ nedir?
3. Payda özdeşliğinde her $e^\mu$'yü $1$'e eşit koyun. İki taraf ne verir?
:::
