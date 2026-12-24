---
title: Tam sayılara ve tam eşlenik kümelerine indirgeme
source: content/T8-diophantine-approximation/04-lindemann-weierstrass/03-dlwt-reduction.md
source_hash: "20762a9e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$e^{\sqrt2} + e^{\sqrt3} = 0$ olduğunu varsayalım. $\sqrt2$ ve $-\sqrt2$ sayılarının cebirsel özellikleri aynıdır, bu yüzden $e^{-\sqrt2} + e^{\sqrt3} = 0$ bağıntısını da kullanmak isteriz. Bunu yapmaya iznimiz yoktur. Bir sayı cisminin $\sqrt2$'yi $-\sqrt2$'ye gönderen bir otomorfizması sürekli değildir ve $e^x$ ile uyumlu değildir. Ama Kısım 4.1'deki gibi, bağıntıyı eşlenik toplamlarla çarpabiliriz. Bir çarpanın değeri sıfırdır ve bu yeterlidir.

## İndirgenmiş bağıntı

::: definition def:dlwt-complete (Tam biçimsel toplamlar)
Bir $C$ biçimsel toplamının katsayıları rasyonel tam sayılarsa, üsleri cebirselse ve eşlenik üslerin katsayıları eşitse, $C$'ye *tam* denir. Son koşul şunu söyler: $\alpha$, $C$'nin bir üssü ve $\alpha'$, $\alpha$'nın $\mathbb{Q}$ üzerinde bir eşleniği ise, $\alpha'$ de $C$'nin aynı katsayılı bir üssüdür.
:::

Örneğin $5 - 2[2\sqrt2] - 2[-2\sqrt2]$ tamdır, $[\sqrt2] - [-\sqrt2]$ ise tam değildir. $0$ üssüne izin verilir. Bu üssün kendisinden başka eşleniği yoktur, bu yüzden katsayısı herhangi bir tam sayı olabilir.

::: proposition prop:dlwt-reduction (Tam bir toplama indirgeme) {lean="none: a step of the proof on paper"}
$A \neq 0$, katsayıları ve üsleri cebirsel olan ve $\operatorname{ev}(A) = 0$ koşulunu sağlayan bir biçimsel toplam olsun. O zaman öyle bir tam biçimsel toplam $C = \beta_1[\alpha_1] + \dots + \beta_n[\alpha_n]$ vardır ki $\operatorname{ev}(C) = 0$ olur, $n \geq 2$ tane farklı üs vardır ve $\beta_i \neq 0$ sayıları tam sayıdır.
:::

İspat iki kez çarpar: önce katsayıların eşlenikleri üzerinden, sonra üslerin eşlenikleri üzerinden. Her çarpımdan sonra üç şeyi kontrol ederiz: biçimsel toplam sıfır değildir, değeri sıfırdır ve katsayıları rasyoneldir.

::: proof
*Katsayılar için çarpım.* $K \subset \mathbb{C}$, $\mathbb{Q}$ üzerinde Galois olan ve $A$'nın katsayılarını içeren bir sayı cismi olsun. Böyle bir cisim vardır: katsayıları ve onların bütün eşleniklerini ekleyin. $G$ bu cismin Galois grubu olsun. $\sigma \in G$ ve katsayıları $K$ içinde olan bir $E$ biçimsel toplamı için $E^\sigma$, $\sigma$'nın katsayılara uygulandığı ve üslerin değiştirilmediği biçimsel toplam olsun. $\sigma$, $K$'nin bir otomorfizması olduğundan $(EE')^\sigma = E^\sigma E'^\sigma$ olur. Şunu tanımlayalım:
$$ B_0 = \prod_{\sigma \in G}A^\sigma . $$

- $B_0 \neq 0$. Her $A^\sigma$ sıfırdan farklıdır, çünkü $\beta \neq 0$ için $\sigma(\beta) \neq 0$ olur. Şimdi @lem:dlwt-no-zero-divisors kullanılır.
- $\operatorname{ev}(B_0) = 0$. @eq:dlwt-value gereğince $B_0$'ın değeri, çarpanların değerlerinin çarpımıdır. $\sigma = \operatorname{id}$ için çarpan, değeri sıfır olan $A$'dır.
- $B_0$'ın katsayıları rasyoneldir. $\tau \in G$ için $B_0^\tau = \prod_\sigma A^{\tau\sigma} = B_0$ olur, çünkü $\sigma$ bütün $G$'yi dolaşırsa $\tau\sigma$ da dolaşır. Demek ki $B_0$'ın her katsayısı $G$ tarafından sabit bırakılır ve @thm:ftgt-galois-equiv gereğince rasyoneldir.

$B$, $B_0$'ın katsayılarının bir ortak paydasıyla çarpımı olsun. O zaman $B \neq 0$ biçimsel toplamının katsayıları tam sayı, değeri sıfırdır.

*Üsler için çarpım.* $L \subset \mathbb{C}$, $\mathbb{Q}$ üzerinde Galois olan ve $B$'nin üslerini içeren bir sayı cismi olsun. $H$ bu cismin Galois grubu olsun. $\rho \in H$ ve üsleri $L$ içinde olan bir $E$ biçimsel toplamı için $E_\rho$, her $\alpha$ üssünün yerine $\rho(\alpha)$ konan ve katsayıları değiştirilmeyen biçimsel toplam olsun. $\rho$ birebir olduğundan farklı üsler farklı kalır. $\rho(\alpha + \alpha') = \rho(\alpha) + \rho(\alpha')$ olduğundan $(EE')_\rho = E_\rho E'_\rho$ olur. Şunu tanımlayalım:
$$ C = \prod_{\rho \in H}B_\rho . $$

- $C \neq 0$, çünkü her $B_\rho$'nun sıfırdan farklı katsayıları $B$'ninkilerle aynıdır ve sıfır bölen yoktur.
- $\operatorname{ev}(C) = 0$, çünkü $\rho = \operatorname{id}$ için çarpan $B$'dir.
- $C$'nin katsayıları tam sayıdır, çünkü bütün çarpanların katsayıları tam sayıdır.

*$C$ tamdır.* $\tau \in H$ için $C_\tau = \prod_\rho B_{\tau\rho} = C$ olur. $\tau(\alpha)$'nın $C_\tau$ içindeki katsayısı, $\alpha$'nın $C$ içindeki katsayısıdır. Demek ki $\alpha$ ve $\tau(\alpha)$'nın $C$ içindeki katsayıları aynıdır. @prop:ftgt-orbit-minpoly gereğince $\alpha$'nın $\mathbb{Q}$ üzerindeki eşlenikleri, $\tau \in H$ olmak üzere $\tau(\alpha)$ sayılarıdır. Dolayısıyla eşlenik üslerin katsayıları eşittir.

*En az iki terim.* $C$'nin bir terimi vardır, çünkü $C \neq 0$. $\beta \neq 0$ olmak üzere $C = \beta[\alpha]$ ise değeri $\beta e^\alpha \neq 0$ olur. Demek ki $n \geq 2$.
:::

Yalnızca $\sigma = \operatorname{id}$ ve $\rho = \operatorname{id}$ için olan çarpanların değerinin sıfır olduğu bilinir. Diğerlerinin değerleri hakkında hiçbir iddiada bulunmuyoruz. İlk çarpım üsleri değiştirebilir: yeni üsler eskilerin toplamları olur. Bu nedenle $L$ cismi ilk çarpımdan sonra seçilir. @fig:dlwt-reduction bir biçimsel toplam için her iki çarpımı gösteriyor.

::: figure fig:dlwt-reduction {fig=t8-dlwt-reduction width=0.95}
$A = 1 - \sqrt2[\sqrt2]$ için iki çarpım. Birincisi katsayıları rasyonel yapar, ikincisi üsler kümesini tam yapar.
:::

::: example ex:dlwt-both-products (Bir toplam için her iki çarpım)
$A = 1 - \sqrt2[\sqrt2]$ olsun. Katsayılar, iki otomorfizması olan $K = \mathbb{Q}(\sqrt2)$ içindedir. İlk çarpım $B = (1 - \sqrt2[\sqrt2])(1 + \sqrt2[\sqrt2]) = 1 - 2[2\sqrt2]$ olur. Şimdi $0$ ve $2\sqrt2$ üsleri $L = \mathbb{Q}(\sqrt2)$ içindedir. İkinci çarpım $C = (1 - 2[2\sqrt2])(1 - 2[-2\sqrt2]) = 5 - 2[2\sqrt2] - 2[-2\sqrt2]$ olur. $2\sqrt2$ ve $-2\sqrt2$ eşleniklerinin katsayısı aynıdır: $-2$. $A$, $B$ ve $C$'nin değerleri sırasıyla şunlardır: $-4.8170\ldots$, $-32.8376\ldots$ ve $-28.9558\ldots$ Bunların hiçbiri sıfır değildir. $\operatorname{ev}(A)$ sıfır olsaydı üçü de sıfır olurdu.
:::

::: example ex:dlwt-four-sums (Dört eşlenik toplam)
$A = [\sqrt2] + [\sqrt3]$ olsun. Katsayılar tam sayıdır, bu yüzden $B = A$ olur. $L = \mathbb{Q}(\sqrt2, \sqrt3)$ cisminin, iki kökün işaretleriyle verilen dört otomorfizması vardır. Dört çarpan ve değerleri şunlardır:
$$ \begin{aligned} [\sqrt2] + [\sqrt3]&: \quad 9.7654\ldots, & [\sqrt2] + [-\sqrt3]&: \quad 4.2901\ldots, \\ [-\sqrt2] + [\sqrt3]&: \quad 5.8953\ldots, & [-\sqrt2] + [-\sqrt3]&: \quad 0.4200\ldots \end{aligned} $$
Çarpımları şudur:
$$ C = 4 + [2\sqrt2] + [-2\sqrt2] + [2\sqrt3] + [-2\sqrt3] + 2\sum[\pm\sqrt2 \pm \sqrt3] , $$
burada toplamın, işaretlerin her seçimi için bir tane olmak üzere dört terimi vardır. Dört eşlenik kümesinde $n = 9$ üs bulunur: $\{0\}$, iki sayılık iki küme ve dört sayılık bir küme. Katsayıların toplamı $4 + 4 + 8 = 16 = 2^4$ olur. Değer, dört değerin çarpımı olan $103.7448\ldots$ sayısıdır.
:::

İndirgeme açık bir biçimde yapılır, ama yeni bağıntı uzun olabilir. $A$'nın $r$ terimi varsa ve grupların $g$ ve $h$ elemanı varsa, $C$'nin en çok $r^{gh}$ terimi vardır. İspat için yalnızca sonluluk önemlidir.

::: pitfall pit:dlwt-conjugate-value (Eşlenik bir toplam, eşlenik bir sayı değildir)
$e^{-\sqrt2}$ sayısının $e^{\sqrt2}$'nin bir eşleniği olduğunu söylemek çekici gelir. Ama ispatlayacağımız gibi $e^{\sqrt2}$ aşkındır, bu yüzden minimal polinomu yoktur. Bu kısımdaki eşlenikler, biçimsel toplamların üslerine ve katsayılarına aittir. $\operatorname{ev}$ dönüşümü ancak cebir bittikten sonra uygulanır.
:::

::: check chk:dlwt-reduction
1. $A = 2 - [\sqrt5]$ toplamından tam bir biçimsel toplam bulun. $n$ ve katsayılar nedir?
2. Bunlardan hangileri tamdır: $3[\frac12] + [i] + [-i]$, $\ [\sqrt[3]{2}]$, $\ 1 + \sqrt2[1]$?
3. İspat, $\operatorname{ev}$ dönüşümünün çarpımsal olduğunu nerede kullanır?
:::
