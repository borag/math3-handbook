---
title: "Bir idealin normu"
source: content/T2-algebraic-number-theory/03-ideal-factorization/03-idfn-norm.md
source_hash: "341a5dd5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\operatorname{N}(\alpha)$ normu bir sayının büyüklüğünü ölçer ve çarpımsaldır. Bölüm 1'de çarpanların indirgenemez olduğunu ispatladı. Bu kısımda her ideale, aynı özelliği olan bir büyüklük veriyoruz.

## Kalan sınıflarının sayısı

::: definition def:idfn-norm (Bir idealin normu)
$\mathcal{O}_K$'nin bir $\mathfrak{a} \neq 0$ ideali için, $\mathcal{O}_K/\mathfrak{a}$'nın elemanlarının $\operatorname{N}\mathfrak{a}$ sayısına bu **idealin normu** (norm of an ideal) denir.
:::

::: lean def:idfn-norm
:::

@cor:nfld-ideal-rank gereğince bu sayı sonludur. Örneğin @prop:idfn-primes önermesinde $\operatorname{N}\mathfrak{p} = p^f$'dir ve yalnızca $\mathfrak{a} = \mathcal{O}_K$ için $\operatorname{N}\mathfrak{a} = 1$ olur. @fig:idfn-norm, normu $6$ olan bir ideali gösterir.

::: figure fig:idfn-norm {fig=t2-idfn-norm width=0.75}
$\mathbb{Z}[\sqrt{-5}]$'in $\mathfrak{a} = (1 + \sqrt{-5})$ ideali ve altı yan kümesi. $a + b\sqrt{-5}$ noktası, $a - b$'nin $6$ modülündeki kalanını taşır. Eşit rakamlar aynı yan kümedir ve $0$ rakamı $\mathfrak{a}$'yı işaretler. $\mathfrak{a}$'nın bir hücresinin alanı, halkanın bir hücresinin alanının altı katıdır.
:::

İdealin bir tabanı, normu bir determinant olarak verir.

::: proposition prop:idfn-norm-determinant (Bir tabandan norm)
$\omega_1, \dots, \omega_n$, $K$'nin bir tam tabanı olsun; $\alpha_1, \dots, \alpha_n$, $\mathfrak{a} \neq 0$ idealinin değişmeli grup olarak bir tabanı olsun ve $\alpha_i = \sum_j a_{ij}\omega_j$ olsun. O zaman $\operatorname{N}\mathfrak{a} = \lvert \det(a_{ij}) \rvert$ olur.

Ayrıca bir $\eta_1, \dots, \eta_n$ tam tabanı ve $d_1 \mid d_2 \mid \dots \mid d_n$ pozitif tam sayıları vardır, öyle ki $d_1\eta_1, \dots, d_n\eta_n$, $\mathfrak{a}$'nın bir tabanıdır. O zaman grup olarak $\mathcal{O}_K/\mathfrak{a} \cong \mathbb{Z}/d_1 \oplus \dots \oplus \mathbb{Z}/d_n$ ve $\operatorname{N}\mathfrak{a} = d_1 \cdots d_n$ olur.
:::

::: proof
$\omega_j$ tabanının koordinatlarında $\mathfrak{a}$ ideali, $\mathbb{Z}^n$'nin, matrisin satırlarının gerdiği alt grubudur. İndeksi sonludur, dolayısıyla determinant $0$ değildir. A3, @prop:fab-index-det gereğince indeks, determinantın mutlak değeridir. İkinci iddia, $r = n$ ile A4, @prop:snf-stacked ve @cor:snf-quotient-of-stacked sonucudur, çünkü $\mathfrak{a}$'nın rankı $n$'dir (@cor:nfld-ideal-rank).
:::

::: lean prop:idfn-norm-determinant
:::

::: proposition prop:idfn-norm-principal (Bir esas idealin normu)
Sıfırdan farklı her $\alpha \in \mathcal{O}_K$ için $\operatorname{N}(\alpha\mathcal{O}_K) = \lvert \operatorname{N}(\alpha) \rvert$ olur.
:::

::: proof
$\alpha\omega_1, \dots, \alpha\omega_n$ sayıları $\alpha\mathcal{O}_K$'nin bir tabanıdır. Koordinatları, $x \mapsto \alpha x$ dönüşümünün $\omega_1, \dots, \omega_n$ tabanındaki matrisini ya da onun devriğini oluşturur. A5, @def:fext-norm-trace gereğince bunun determinantı $\operatorname{N}(\alpha)$'dır. Şimdi @prop:idfn-norm-determinant önermesini kullanın.
:::

::: lean prop:idfn-norm-principal
:::

Demek ki ideallerin normu, A5'in duyurduğu gibi, sayıların normunun mutlak değerini genişletir. Özel olarak, pozitif bir $m$ tam sayısı için $\operatorname{N}(m\mathcal{O}_K) = m^n$ olur. $\mathfrak{a}$'nın bir üreteci, $\mathfrak{a}$'nın normu $\pm\operatorname{N}\mathfrak{a}$ olan bir elemanıdır ve karşıtı da doğrudur. $\alpha \in \mathfrak{a}$'nın normu böyleyse $\alpha\mathcal{O}_K \subseteq \mathfrak{a}$'nın $\mathcal{O}_K$ içindeki indeksleri aynıdır, dolayısıyla bunlar eşittir. Bu testi birçok kez kullanıyoruz. $\mathbb{Z}[\sqrt{-26}]$ içinde $\mathfrak{q}$ idealinin normu, A7, @prop:dede-quadratic-primes gereğince $3$'tür. $a^2 + 26b^2 = 3$'ün ise çözümü yoktur, dolayısıyla $\mathfrak{q}$ esas değildir.

## Norm çarpımsaldır

::: theorem thm:idfn-norm-multiplicative (Norm çarpımsaldır)
$\mathcal{O}_K$'nin sıfırdan farklı bütün $\mathfrak{a}$ ve $\mathfrak{b}$ idealleri için $\operatorname{N}(\mathfrak{a}\mathfrak{b}) = \operatorname{N}\mathfrak{a} \cdot \operatorname{N}\mathfrak{b}$ olur.
:::

::: lean thm:idfn-norm-multiplicative
:::

A7, @lem:dede-norm lemmasının, her defasında bir asal çarpanla ilerleyen bir ispatı vardır. Aşağıdaki ispat iki bölüm grubunu tek bir dönüşümle karşılaştırır.

::: proof
A7, @prop:dede-two-generators önermesi $\mathfrak{a}$'ya ve $\mathfrak{a}\mathfrak{b} \subseteq \mathfrak{a}$'nın sıfırdan farklı bir elemanına uygulanınca, şu koşulu sağlayan bir $\alpha \in \mathfrak{a}$ vardır:
$$ \mathfrak{a} = \alpha\mathcal{O}_K + \mathfrak{a}\mathfrak{b} . $$ {#eq:idfn-one-generator}
$x$'i $\alpha x$'in yan kümesine gönderen $\mathcal{O}_K \to \mathfrak{a}/\mathfrak{a}\mathfrak{b}$ grup homomorfizmasını düşünün. @eq:idfn-one-generator gereğince örtendir. $\alpha\mathfrak{b} \subseteq \mathfrak{a}\mathfrak{b}$ olduğundan çekirdeği $\mathfrak{b}$'yi içerir. Tersine $\alpha x \in \mathfrak{a}\mathfrak{b}$ olsun. @eq:idfn-one-generator eşitliğini $x$ ile çarpın. O zaman $x\mathfrak{a} \subseteq \mathfrak{a}\mathfrak{b}$ olur ve $\mathfrak{a}^{-1}$ ile çarpmak $x \in \mathfrak{b}$ verir. Demek ki çekirdek $\mathfrak{b}$'dir ve $\mathfrak{a}/\mathfrak{a}\mathfrak{b}$'nin $\operatorname{N}\mathfrak{b}$ elemanı vardır. $\mathfrak{a}\mathfrak{b}$'nin $\mathcal{O}_K$ içindeki indeksi, $\mathfrak{a}$'nın indeksi ile $\mathfrak{a}\mathfrak{b}$'nin $\mathfrak{a}$ içindeki indeksinin çarpımıdır; bu da $\operatorname{N}\mathfrak{a} \cdot \operatorname{N}\mathfrak{b}$'dir.
:::

Demek ki $\operatorname{N}\mathfrak{a}$, $\operatorname{N}\mathfrak{p}^{v_{\mathfrak{p}}(\mathfrak{a})}$'ların çarpımıdır ve aynı formül kesirli bir idealin normunu, pozitif bir rasyonel sayıyı, tanımlar. Norm orada da çarpımsaldır ve sıfırdan farklı bütün $\alpha \in K$ için $\operatorname{N}(\alpha\mathcal{O}_K) = \lvert \operatorname{N}(\alpha) \rvert$ olur; bu, $\alpha$'yı tam sayıların bir oranı olarak yazınca görülür.

Normlar $p$'nin üstündeki asalları sınırlar. Bu asalların normları $p$'nin $1$'den büyük kuvvetleridir ve her biri $p\mathcal{O}_K$'deki üssüyle alındığında çarpımları $\operatorname{N}(p\mathcal{O}_K) = p^n$'dir. Demek ki $K$'nin en çok $n$ asalı $p$'nin üstündedir.

::: pitfall pit:idfn-norm-generators
$(\alpha, \beta)$'nın normu $\operatorname{N}(\alpha)$'yı ve $\operatorname{N}(\beta)$'yı böler, ama onların en büyük ortak böleni olmayabilir. $\mathbb{Z}[i]$ içinde $1 + 2i$ ve $1 - 2i$ sayılarının ikisinin de normu $5$'tir ve ürettikleri ideal $5$'i ve toplamları olan $2$'yi içerir, dolayısıyla $(1)$'dir. Ayrıca normları eşit olan idealler, $\mathfrak{p}_3$ ve $\mathfrak{p}_3'$ gibi, farklı olabilir.
:::

## Her norm için sonlu sayıda ideal

::: proposition prop:idfn-finite (Normu sınırlı olan sonlu sayıda ideal)
Her $X > 0$ için $\mathcal{O}_K$'nin yalnızca sonlu sayıda $\mathfrak{a}$ ideali $\operatorname{N}\mathfrak{a} \leq X$ koşulunu sağlar.
:::

::: lean prop:idfn-finite
:::

İspat @exr:idfn-finite alıştırmasıdır. Nedeni, $\mathfrak{a}$'nın $\operatorname{N}\mathfrak{a}$ sayısını içermesidir (@exr:idfn-norm-inside). Sayılar için aynı ifade geçersizdir: $\mathbb{Z}[\sqrt 2]$'nin, hepsinin normu $\pm 1$ olan sonsuz sayıda birimi vardır.

::: example ex:idfn-cubic-norms (Kübik bir cisimde normu küçük idealler)
$\theta = \sqrt[3]{2}$ ve $K = \mathbb{Q}(\theta)$ olsun. O zaman @ex:nrmd-cube-root-10 gereğince $\mathcal{O}_K = \mathbb{Z}[\theta]$ olur. Normu bir $p$ asalı olan bir ideal, $\theta$'yı $x^3 - 2$'nin $\mathbb{F}_p$'deki bir köküne gönderen, örten bir $\mathbb{Z}[\theta] \to \mathbb{F}_p$ halka homomorfizmasının çekirdeğidir. Her kök tek bir ideal verir. Biricik kök $2$ modülünde $0$, $3$ modülünde $2$ ve $5$ modülünde $3$'tür. $7$ modülünde küpler $0, 1, 6$'dır, dolayısıyla hiçbir idealin normu $7$ değildir. $10$'a kadar olan öteki normların her biri için bir program tek bir ideal bulur, dolayısıyla normu en çok $10$ olan $9$ ideal vardır. @fig:idfn-counting sayımı $100$ normuna kadar sürdürür.
:::

::: figure fig:idfn-counting {fig=t2-idfn-counting width=0.8}
$X \leq 100$ için, $\mathbb{Z}[\sqrt[3]{2}]$ içinde normu en çok $X$ olan ideallerin sayısı. Bu sayı $X = 10$'da $9$, $X = 50$'de $43$ ve $X = 100$'de $82$'dir.
:::

Merdiven, orijinden geçen bir doğrunun yakınında kalır. Bölüm 10 bunun her sayı cismi için geçerli olduğunu ispatlar ve eğimi hesaplar.

::: check chk:idfn-norm
1. $\mathbb{Z}[\sqrt{-5}]$ içinde $\operatorname{N}\mathfrak{p}_2$, $\operatorname{N}\mathfrak{p}_3$ ve $\operatorname{N}(\mathfrak{p}_2^3\mathfrak{p}_3)$'ü bulun.
2. $\mathbb{Z}[\sqrt{-5}]$'in $(2)$ ve $(1 + \sqrt{-5})$ idealleri için @prop:idfn-norm-determinant önermesindeki $d_1 \mid d_2$ tam sayılarını bulun.
3. $\mathbb{Z}[i]$'nin $(5, 1 + 2i)$ idealinin normu $25$ olabilir mi?
:::
