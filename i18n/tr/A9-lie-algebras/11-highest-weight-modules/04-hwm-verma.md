---
title: "Verma modülleri"
source: content/A9-lie-algebras/11-highest-weight-modules/04-hwm-verma.md
source_hash: "a7923397"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\lambda \in H^*$ olsun. $\mathfrak{b}$'nin, üzerinde $\lambda$ yoluyla etki ettiği bir doğrudan başlarız ve $\mathfrak{g}$'nin geri kalanının olabildiğince serbest etki etmesine izin veririz.

## Kuruluş

$\mathbb{C}_\lambda$, üzerinde $h \in H$'nin $\lambda(h)$ sayısı olarak, $\mathfrak{n}^+$'nın ise $0$ olarak etki ettiği $\mathbb{C}$ vektör uzayı olsun. Bu, $\mathfrak{b}$ üzerinde bir modüldür. İki sayı birbiriyle değişmelidir, dolayısıyla koşul, $x, y \in \mathfrak{b}$ olan her $[x, y]$ parantezinin $0$ olarak etki etmesidir. @lem:hwm-triangular gereğince parantez $\mathfrak{n}^+$'dadır, dolayısıyla koşul sağlanır.

@prop:pbw-modules gereğince $\mathbb{C}_\lambda$, $U(\mathfrak{b})$ üzerinde bir sol modüldür. @cor:pbw-injective gereğince $U(\mathfrak{b})$, $U(\mathfrak{g})$'nin bir alt cebiridir. Demek ki $U(\mathfrak{g})$, çarpma ile $U(\mathfrak{b})$ üzerinde bir sağ modül ve kendisi üzerinde bir sol modüldür.

::: definition def:hwm-verma (Verma modülü) {lean="none: Mathlib has no Verma modules"}
$\lambda \in H^*$ olsun. En yüksek ağırlığı $\lambda$ olan **Verma modülü** (Verma module), şu $\mathfrak{g}$-modülüdür:
$$ M(\lambda) = U(\mathfrak{g}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda, \qquad x(u \otimes z) = xu \otimes z \quad \text{şu elemanların her biri için: } x \in \mathfrak{g} . $$ {#eq:hwm-verma}
$v_\lambda = 1 \otimes 1$ yazarız.
:::

Bu, skalerlerin $U(\mathfrak{b})$'den $U(\mathfrak{g})$'ye genişletilmesidir. @def:tnsm-extension-of-scalars tanımında halkalar değişmelidir. Değişmeli olmayan halkalar için $U(\mathfrak{g})$'nin sol çarpan üzerindeki etkisini @prop:tnsm-bimodule verir. Tensör çarpımında bir $w \in U(\mathfrak{b})$ elemanı taraf değiştirebilir:
$$ uw \otimes 1 = u \otimes w \cdot 1 . $$ {#eq:hwm-change-sides}

## Bir taban

Bir tensör çarpımı, iki çarpanı da $0$ olmadığı hâlde $0$ olabilir. PBW teoremi burada bunun olmadığını gösterir.

::: proposition prop:hwm-verma-free (Verma modülünün bir tabanı) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
$\lambda \in H^*$ olsun ve $y_1, \dots, y_N$, $\mathfrak{n}^-$'nin @sec:hwm-highest kısmındaki tabanı olsun.

1. $U(\mathfrak{g})$, tabanı $y^a = y_1^{a_1} \cdots y_N^{a_N}$ sıralı tek terimlileri olan bir serbest sağ $U(\mathfrak{b})$-modülüdür.
2. $M(\lambda)$, tabanı $v_\lambda$ olan, rankı $1$ olan bir serbest $U(\mathfrak{n}^-)$-modülüdür. Demek ki $y^av_\lambda$ vektörleri $M(\lambda)$'nın $\mathbb{C}$ üzerinde bir tabanıdır.
3. $M(\lambda)$, en yüksek ağırlığı $\lambda$ olan ve $v_\lambda$ en yüksek ağırlık vektörünün ürettiği bir en yüksek ağırlık modülüdür.
:::

::: proof
1. $U(\mathfrak{g})$'nin @eq:hwm-pbw-order ile verilen tabanında her eleman bir $y^aw$ çarpımıdır; burada $w = h_1^{b_1} \cdots x_N^{c_N}$, $U(\mathfrak{b})$'nin bir PBW tabanını tarar. Demek ki $U(\mathfrak{g})$'nin her elemanı, hemen hemen hepsi $0$ olan biricik $w_a \in U(\mathfrak{b})$'lerle bir $\sum_a y^aw_a$ toplamıdır. İddia budur.

2. 1\. maddeye göre $U(\mathfrak{g}) = \bigoplus_a y^aU(\mathfrak{b})$'dir ve $w \mapsto y^aw$, $U(\mathfrak{b}) \to y^aU(\mathfrak{b})$ sağ modüllerinin bir izomorfizmasıdır. @prop:tnsm-direct-sums ve @prop:tnsm-unit gereğince
$$ M(\lambda) \cong \bigoplus_a \bigl(U(\mathfrak{b}) \otimes_{U(\mathfrak{b})} \mathbb{C}_\lambda\bigr) \cong \bigoplus_a \mathbb{C}, $$
burada $y^a \otimes 1$, $a$ toplam terimindeki $1$ sayısına karşılık gelir. Demek ki $y^a \otimes 1 = y^av_\lambda$ vektörleri $M(\lambda)$'nın bir tabanıdır. $U(\mathfrak{n}^-) \to M(\lambda)$, $u \mapsto uv_\lambda$ dönüşümü $y^a$ PBW tabanını bu tabana götürür, dolayısıyla birebir örtendir.

3. $a = 0$ için 2. maddeye göre $v_\lambda \neq 0$'dır. $h \in H$ ve $x \in \mathfrak{n}^+$ için @eq:hwm-change-sides eşitliği $hv_\lambda = 1 \otimes \lambda(h) = \lambda(h)v_\lambda$ ve $xv_\lambda = 1 \otimes 0 = 0$ verir. Ayrıca $u \otimes z = zuv_\lambda$'dır, dolayısıyla $v_\lambda$, $M(\lambda)$'yı üretir.
:::

2\. madde, $M(\lambda)$'nın her $\lambda$ için, $\lambda = 0$ için de, sonsuz boyutlu olduğunu söyler.

## Evrensel özellik

::: proposition prop:hwm-verma-universal (Bir Verma modülünden çıkan dönüşümler) {lean="none: Mathlib has no Verma modules"}
$V$ bir $\mathfrak{g}$-modülü olsun ve $\mathfrak{n}^+v = 0$ olan bir $v \in V_\lambda$ verilsin. $\varphi(v_\lambda) = v$ olan tam olarak bir $\varphi : M(\lambda) \to V$ homomorfizması vardır ve görüntüsü $U(\mathfrak{g})v$'dir. Demek ki en yüksek ağırlığı $\lambda$ olan her en yüksek ağırlık modülü, $M(\lambda)$'nın bir bölüm modülüne izomorftur.
:::

::: proof
Bir homomorfizma $\varphi(uv_\lambda) = u\varphi(v_\lambda) = uv$'yi sağlar. Demek ki en çok bir tane vardır ve görüntüsü $U(\mathfrak{g})v$'dir. Varlık için $U(\mathfrak{g}) \times \mathbb{C}_\lambda \to V$, $(u, z) \mapsto zuv$ dönüşümüne bakın. $v$ üzerindeki varsayıma göre her $w \in \mathfrak{b}$, $v$ üzerinde, $1 \in \mathbb{C}_\lambda$ üzerindeki sayının aynısı ile etki eder. Demek ki bu, her $w \in U(\mathfrak{b})$ için geçerlidir ve $(uw, z)$ ile $(u, w \cdot z)$'nin görüntüsü aynıdır. @thm:tnsm-universal gereğince $\varphi(u \otimes z) = zuv$ olan bir toplamsal $\varphi$ dönüşümü vardır. $\varphi$, $u' \in U(\mathfrak{g})$ için $\varphi(u'u \otimes z) = u'\varphi(u \otimes z)$'yi sağlar, dolayısıyla bir homomorfizmadır. Ayrıca $\varphi(v_\lambda) = v$'dir.

$V$, $v$'nin ürettiği bir en yüksek ağırlık modülü ise $\varphi$ örtendir ve $V \cong M(\lambda)/\operatorname{Ker} \varphi$'dir.
:::

Özel olarak, sıfırdan farklı $M(\mu) \to V$ homomorfizmaları $V$'de ağırlığı $\mu$ olan en yüksek ağırlık vektörlerine karşılık gelir. Bunu @sec:hwm-sl2 ve @sec:hwm-limits kısımlarında $V = M(\lambda)$ için kullanırız.

## Sayma

$y^av_\lambda$ tabanı ağırlık vektörlerinden oluşur. Bir ağırlığın katlılığını bulmak için üs vektörlerini sayarız.

::: definition def:hwm-partition-function (Kostant bölüntü fonksiyonu)
$\gamma \in H^*$ için $p(\gamma)$, $\sum_{\beta \in \Phi^+} a_\beta\beta = \gamma$ olan $a_\beta \geq 0$ tam sayılarının $(a_\beta)_{\beta \in \Phi^+}$ ailelerinin sayısı olsun. $p$ fonksiyonuna $\Phi^+$'nın **Kostant bölüntü fonksiyonu** (Kostant partition function) denir.
:::

::: lean def:hwm-partition-function
:::

Demek ki sıfırlardan oluşan aileden ötürü $p(0) = 1$'dir ve $\gamma \notin Q^+$ ise $p(\gamma) = 0$'dır.

::: corollary cor:hwm-verma-dims (Ağırlık uzaylarının boyutları) {lean="none: Mathlib has no Verma modules and no PBW theorem"}
Her $\lambda \in H^*$ ve $\gamma \in Q^+$ için $\dim M(\lambda)_{\lambda - \gamma} = p(\gamma)$'dır. En yüksek ağırlığı $\lambda$ olan bir $V$ en yüksek ağırlık modülünde $\dim V_{\lambda - \gamma} \leq p(\gamma)$'dır.
:::

::: proof
$y^av_\lambda$ vektörünün ağırlığı, $\gamma = \sum_j a_j\beta_j$ olmak üzere $\lambda - \gamma$'dır. @prop:hwm-verma-free gereğince bu vektörler $M(\lambda)$'nın bir tabanıdır ve bunların $p(\gamma)$ tanesinin ağırlığı $\lambda - \gamma$'dır. $V$'de aynı tek terimliler, @thm:hwm-structure gereğince, uzayı gerer.
:::

::: example ex:hwm-partition-a2 ($\mathfrak{sl}_3$'ün bölüntü fonksiyonu)
Pozitif kökler $\alpha_1$, $\alpha_2$ ve $\alpha_1 + \alpha_2$'dir. $a, b \geq 0$ tam sayılarıyla $\gamma = a\alpha_1 + b\alpha_2$ olsun. $\alpha_1 + \alpha_2$, $c$ kez geçiyorsa $\alpha_1$, $a - c$ kez, $\alpha_2$ ise $b - c$ kez geçer. Demek ki $c$, $0, 1, \dots, \min(a, b)$ olabilir ve
$$ p(a\alpha_1 + b\alpha_2) = \min(a, b) + 1 . $$ {#eq:hwm-partition-a2}
$\lambda$'nın altında $a = b$ olan doğru üzerinde katlılıklar $1, 2, 3, \dots$'tür (@fig:hwm-verma-sl3). Sınırsız büyürler.
:::

::: figure fig:hwm-verma-sl3 {fig=a9-hwm-verma-sl3 width=0.85}
$\mathfrak{sl}_3$'ün bir Verma modülünün, $\lambda$ en yüksek ağırlığının yakınındaki ağırlıkları, katlılıklarıyla birlikte. Ağırlıklar, $\lambda$'daki açısı $120$ derece olan bir koniyi doldurur. Orta doğru üzerinde $\lambda - k(\alpha_1 + \alpha_2)$'nin katlılığı $k + 1$'dir. Orta doğrunun bir noktasından başlayarak $-\alpha_1$ ve $-\alpha_2$ yönlerinde katlılık sabit kalır.
:::

Öteki cebirler için $p$'yi, pozitif kökleri birer birer ekleyerek hesaplarız. $p_k$, yalnızca $\beta_1, \dots, \beta_k$'yi kullanan aileleri saysın. $\gamma$ için bir aile $\beta_k$'yi ya sıfır kez kullanır ya da $\gamma - \beta_k$ için olan bir ailenin bir $\beta_k$ eklenmiş hâlidir. Demek ki
$$ p_k(\gamma) = p_{k-1}(\gamma) + p_k(\gamma - \beta_k), \qquad p_N = p . $$ {#eq:hwm-recursion}

::: algorithm alg:hwm-verma-dims (Bir Verma modülündeki boyutlar)
Girdi: $\alpha_1, \dots, \alpha_\ell$ üzerindeki katsayılarının vektörleri olarak pozitif kökler ve $\geq 0$ tam sayılarından oluşan bir $m$ vektörü. Çıktı: katsayıları en çok $m$'ninkiler kadar olan bütün $\gamma \in Q^+$ için $p(\gamma)$.

1. $p(0) = 1$ ve kutudaki öteki $\gamma$'lar için $p(\gamma) = 0$ koyun.
2. Her $\beta$ pozitif kökü için kutuyu sözlük sırasıyla dolaşın. $\gamma - \beta$'nın negatif katsayısı yoksa $p(\gamma - \beta)$'yı $p(\gamma)$'ya ekleyin.
3. $p$ tablosunu döndürün.
:::

2\. adımda $\gamma - \beta$, $\gamma$'dan önce gelir. Demek ki tablodaki elemanı, @eq:hwm-recursion eşitliğinin istediği gibi, yeni değerini almıştır bile. Program metninde `box`, vektörlerin sözlük sırasındaki listesidir; `sub` ise farkı ve farkın elemanlarının $\geq 0$ olup olmadığını döndürür.

```go file=examples/A9/weights/weights.go region=vermadims
p, box := newTable(m)
p.values[0].SetInt64(1) // the family of zeros
for _, beta := range positive {
    for k, g := range box {
        if d, ok := sub(g, beta); ok { // one more copy of beta
            p.values[k].Add(p.values[k], p.At(d...))
        }
    }
}
return p
```

$B_2$ için $\alpha_1$ uzun basit kök, $\alpha_2$ kısa basit kök olsun. Pozitif kökler $\alpha_1$, $\alpha_2$, $\alpha_1 + \alpha_2$ ve $\alpha_1 + 2\alpha_2$'dir. Algoritma, tablodaki $p(a\alpha_1 + b\alpha_2)$ değerlerini verir.

| | $b = 0$ | $b = 1$ | $b = 2$ | $b = 3$ | $b = 4$ | $b = 5$ |
|---|---|---|---|---|---|---|
| $a = 0$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $a = 1$ | $1$ | $2$ | $3$ | $3$ | $3$ | $3$ |
| $a = 2$ | $1$ | $2$ | $4$ | $5$ | $6$ | $6$ |

## İndirgenemez bölüm modülleri

@thm:hwm-structure gereğince $M(\lambda)$'nın yalnız bir $N(\lambda)$ maksimal alt modülü vardır. Şöyle yazarız:
$$ L(\lambda) = M(\lambda)/N(\lambda) . $$ {#eq:hwm-irreducible}

::: theorem thm:hwm-classification (İndirgenemez en yüksek ağırlık modülleri) {lean="none: Mathlib has no Verma modules and no irreducible highest weight modules"}
1. Her $\lambda \in H^*$ için $L(\lambda)$, en yüksek ağırlığı $\lambda$ olan indirgenemez bir en yüksek ağırlık modülüdür.
2. En yüksek ağırlığı $\lambda$ olan her indirgenemez en yüksek ağırlık modülü $L(\lambda)$'ya izomorftur.
3. $L(\lambda) \cong L(\mu)$ ise $\lambda = \mu$'dür.
:::

::: proof
1. $N(\lambda)$ bir maksimal alt modüldür, dolayısıyla $L(\lambda)$ indirgenemezdir. Onu $v_\lambda$'nın $\overline{v}$ görüntüsü üretir. $v_\lambda \notin N(\lambda)$ olduğundan bu görüntü $0$ değildir. Ağırlığı $\lambda$'dır ve $\mathfrak{n}^+$ onu sıfırlar.

2. $V$ böyle bir modül olsun. @prop:hwm-verma-universal gereğince bir $K$ alt modülü için $V \cong M(\lambda)/K$'dir ve $V$ indirgenemez olduğundan $K$ maksimaldir. @thm:hwm-structure gereğince $K = N(\lambda)$'dır.

3. $\psi : L(\lambda) \to L(\mu)$ bir izomorfizma olsun. O zaman $\lambda$, $L(\mu)$'nün bir ağırlığıdır, dolayısıyla @thm:hwm-structure gereğince $\lambda \leq \mu$'dür. $\psi^{-1}$ ile $\mu \leq \lambda$ elde ederiz. Demek ki $\lambda = \mu$'dür.
:::

Bu, @sec:hwm-opening kısmındaki ilk soruyu en yüksek ağırlık modülleri için cevaplar: en yüksek ağırlık indirgenemez modülü belirler. $\mathfrak{sl}_2$ için $N(\lambda)$'yı tümüyle betimleyebiliriz.

::: check chk:hwm-verma
1. $\mathfrak{sl}_3$ için, $\gamma = 4\alpha_1 + 2\alpha_2$ iken $\dim M(\lambda)_{\lambda - \gamma}$'yı hesaplayın ve $\gamma = \alpha_1 + \alpha_2$ için $y^av_\lambda$ tek terimlilerini listeleyin.
2. $L(0)$ nedir? $N(0)$'ın hangi ağırlıkları vardır?
:::
