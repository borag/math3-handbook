---
title: Bir genişlemenin otomorfizmaları
source: content/A5-galois-theory/02-splitting-fields/06-splf-automorphisms.md
source_hash: "6909f572"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Karmaşık eşlenik alma, yani $a + bi \mapsto a - bi$, toplamları ve çarpımları koruyan birebir örten bir $\mathbb{C} \to \mathbb{C}$ dönüşümüdür ve her gerçek sayıyı sabit bırakır. $x^2 + 1$ polinomunun $\pm i$ köklerinin yerini değiştirir. Bu kısım, herhangi bir genişleme için bu tür dönüşümleri inceler.

::: definition def:splf-automorphism (Bir genişlemenin otomorfizması)
$L/K$ bir genişleme olsun. Her $c \in K$ için $\sigma(c) = c$ koşulunu sağlayan bir $\sigma \colon L \to L$ cisim izomorfizmasına $L/K$ için bir **genişlemenin otomorfizması** (automorphism of an extension) ya da $L$'nin bir **K-otomorfizma**sı (K-automorphism) denir. $L$'nin K-otomorfizmaları bileşke işlemiyle bir grup oluşturur ve bu grup $\operatorname{Aut}(L/K)$ ile yazılır.
:::

::: lean def:splf-automorphism
:::

Birim dönüşüm bir K-otomorfizmadır, iki K-otomorfizmanın bileşkesi $K$'yi sabit bırakır ve bir K-otomorfizmanın tersi de öyledir. Bu yüzden $\operatorname{Aut}(L/K)$, $L$'nin bütün [[automorphism|otomorfizmalarının]] grubunun bir alt grubudur. Bir K-otomorfizma, $K$ üzerinde bir vektör uzayı olarak görülen $L$'nin doğrusal bir dönüşümüdür de, çünkü $\sigma(c\beta) = \sigma(c)\sigma(\beta) = c\,\sigma(\beta)$.

::: proposition prop:splf-roots-permuted (Otomorfizmalar kökleri permüte eder)
$\sigma \in \operatorname{Aut}(L/K)$ ve $f \in K[x]$ olsun.

1. $\alpha \in L$, $f$'nin bir kökü ise $\sigma(\alpha)$ da bir köküdür. Yani $\sigma$, $f$'nin $L$ içindeki köklerinin $R$ kümesini permüte eder.
2. $L = K(\alpha_1, \dots, \alpha_n)$ ise $\sigma$, $\sigma(\alpha_1), \dots, \sigma(\alpha_n)$ değerleriyle belirlenir.
3. $L$, $K$ üzerinde $R$ kümesiyle üretiliyorsa, $\sigma$'yı onun $R$'ye kısıtlamasına götüren dönüşüm, $\operatorname{Aut}(L/K)$ grubundan $R$'nin permütasyonları grubuna giden birebir bir grup homomorfizmasıdır.
:::

::: proof
1. $f = \sum a_i x^i$ olsun. $\sigma$ her $a_i$'yi sabit bıraktığı için $f(\sigma(\alpha)) = \sum a_i\sigma(\alpha)^i = \sigma\bigl(\sum a_i\alpha^i\bigr) = \sigma(0) = 0$ olur. Demek ki $\sigma$, $R$'yi $R$'ye götürür. Bu dönüşüm birebirdir ve $R$ sonludur, bu yüzden $R$'yi permüte eder.
2. $L$'nin her elemanı, $\alpha_i$'lerin $K$ katsayılı iki polinomunun oranıdır (@prop:fext-adjoin-quotients). $\sigma$ katsayıları sabit bırakır ve toplamayı, çarpmayı ve bölmeyi korur; bu yüzden $\sigma(\alpha_i)$ değerleri onun görüntüsünü belirler.
3. Kısıtlama bileşkeyi korur, bu yüzden bir homomorfizmadır. 2. madde gereğince birebirdir.
:::

::: lean prop:splf-roots-permuted
:::

Bu yüzden, derecesi $n$ olan bir polinomun parçalanma cismi için $\operatorname{Aut}(L/K)$, $S_n$'nin bir alt grubuna izomorftur (A3, @def:grp-symmetric-group). Lagrange teoremine göre (A3, @thm:cos-lagrange) mertebesi $n!$'i böler. Sıradaki teorem daha keskin bir sınır verir.

::: theorem thm:splf-aut-bound (Otomorfizma grubunun mertebesi)
$L$, $f \in K[x]$ polinomunun $K$ üzerindeki bir parçalanma cismi olsun. O zaman $\lvert\operatorname{Aut}(L/K)\rvert \le [L : K]$ olur; $f$'nin $L$'deki kökleri farklıysa eşitlik sağlanır.
:::

::: proof
$K' = K$, $L' = L$ ve $\sigma$ birim dönüşüm alarak @thm:splf-uniqueness uygulanır. $K$'nin birim dönüşümünü genişleten $L \to L$ izomorfizmaları, $\operatorname{Aut}(L/K)$ grubunun elemanlarıdır.
:::

::: lean thm:splf-aut-bound
:::

## Üç grup

::: example ex:splf-v4 (Q(√2, √3) için dört otomorfizma)
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olsun; bu, $(x^2 - 2)(x^2 - 3)$ polinomunun parçalanma cismidir. Dört kök $\pm\sqrt 2, \pm\sqrt 3$ birbirinden farklıdır ve $[L : \mathbb{Q}] = 4$ olduğu için $\lvert\operatorname{Aut}(L/\mathbb{Q})\rvert = 4$ olur. Bir $\mathbb{Q}$-otomorfizma, $\sqrt 2$'yi $x^2 - 2$'nin bir köküne, $\sqrt 3$'ü de $x^2 - 3$'ün bir köküne götürür. Yani dört otomorfizma şu dört işaret değişikliğidir:
$$ \sigma_{\epsilon, \eta} \colon \sqrt 2 \mapsto \epsilon\sqrt 2, \quad \sqrt 3 \mapsto \eta\sqrt 3, \qquad \epsilon, \eta \in \{1, -1\} , $$
bunlar @fig:splf-v4 içinde çizilmiştir. $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanında $\sigma_{\epsilon, \eta}$ dönüşümü koordinatları $1, \epsilon, \eta, \epsilon\eta$ ile çarpar. Her birinin kendisiyle bileşkesi birim dönüşümdür. Demek ki $\operatorname{Aut}(L/\mathbb{Q})$, [[klein-four-group|Klein dörtlü grubu]] $V_4$'tür (A3, @def:grp-klein-four).
:::

::: figure fig:splf-v4 {fig=a5-splf-v4 width=0.9}
$\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminin $\mathbb{Q}$ üzerindeki dört otomorfizması, $\sqrt 2$'nin (sütunlar) ve $\sqrt 3$'ün (satırlar) işaretine göre 2'ye 2'lik bir ızgarada. Her hücre $\sqrt 2$, $\sqrt 3$ ve $\sqrt 6$'nın görüntülerini sıralar. $\sqrt 2$ ile $\sqrt 3$'ten yalnızca biri işaret değiştirdiğinde $\sqrt 6$ işaret değiştirir.
:::

::: example ex:splf-cbrt2-trivial (Birim dönüşümden başka otomorfizması olmayan bir cisim)
$\theta = \sqrt[3]{2}$ olmak üzere $L = \mathbb{Q}(\theta)$ olsun. Bir $\mathbb{Q}$-otomorfizma, $\theta$'yı 2'nin $L$'deki bir küpköküne götürür. $L$ cismi $\mathbb{R}$ içindedir ve $\theta$, 2'nin tek gerçek küpköküdür. Yani $\sigma(\theta) = \theta$ olur ve $[L : \mathbb{Q}] = 3$ olmasına rağmen $\operatorname{Aut}(L/\mathbb{Q})$ aşikârdır. @thm:splf-aut-bound içindeki eşitlik burada bozulur, çünkü $L$ bir parçalanma cismi değildir.
:::

::: proposition prop:splf-cbrt2-s3 (Q(∛2, ω) için otomorfizmalar) {lean="none: the statement is a computation in the splitting field of x^3 - 2 over Q, which Mathlib does not carry out"}
$L = \mathbb{Q}(\theta, \omega)$ olsun; bu, $x^3 - 2$ polinomunun parçalanma cismidir. Üç kök $\theta, \omega\theta, \omega^2\theta$ üzerine kısıtlama, $\operatorname{Aut}(L/\mathbb{Q})$ grubundan köklerin bütün permütasyonlarının grubu $S_3$'e bir izomorfizmadır. Grup şu iki dönüşümle üretilir:
$$ \rho \colon \theta \mapsto \omega\theta, \ \omega \mapsto \omega \qquad\text{ve}\qquad \kappa \colon \theta \mapsto \theta, \ \omega \mapsto \omega^2 , $$
burada $\rho$'nun mertebesi 3'tür ve $\kappa$ karmaşık eşlenik almadır.
:::

::: proof
Kökler farklıdır ve $[L : \mathbb{Q}] = 6$ olduğu için @thm:splf-aut-bound gereğince $\operatorname{Aut}(L/\mathbb{Q})$'nin mertebesi 6'dır. @prop:splf-roots-permuted gereğince bu grup, mertebesi yine 6 olan $S_3$'e gömülür. Bu yüzden gömme örtendir. Bir otomorfizma $\theta$'yı $x^3 - 2$'nin 3 kökünden birine, $\omega$'yı da $x^2 + x + 1$'in 2 kökünden birine götürür ve bu iki değer onu belirler. Bu, en çok $3 \cdot 2 = 6$ seçim demektir ve 6 otomorfizma vardır, bu yüzden her seçim gerçekleşir. Özellikle $\rho$ vardır ve $\theta \mapsto \omega\theta \mapsto \omega^2\theta \mapsto \theta$ biçiminde etki eder; bu bir 3-devirdir. Karmaşık eşlenik alma $L$'yi kendisine götürür, çünkü $L$'yi üreten $x^3 - 2$'nin köklerini permüte eder. $\theta$'yı sabit bırakır, $\omega\theta$ ile $\omega^2\theta$'nın yerini değiştirir; bu bir transpozisyondur. Bir 3-devir ve bir transpozisyon $S_3$'ü üretir.
:::

$x^3 - 2$'nin kökleri bir eşkenar üçgenin köşeleridir ve altı otomorfizma bunlara üçgenin altı simetrisi olarak etki eder (@fig:splf-s3-triangle). $\rho$ otomorfizması üçte bir tur dönmedir, $\kappa$ ise gerçek eksene göre yansımadır. Bu, A3, @ex:grp-d3-s3 içindeki $D_3 \cong S_3$ izomorfizmasıyla uyuşur.

::: figure fig:splf-s3-triangle {fig=a5-splf-s3-triangle width=0.95}
$\mathbb{Q}(\sqrt[3]{2}, \omega)$ cisminin altı otomorfizması, $x^3 - 2$'nin köklerinden oluşan üçgenin simetrileri olarak. Üst satır: birim dönüşüm, $\rho$ ve $\rho^2$; 0, 120 ve 240 derecelik dönmeler. Alt satır: yansımalar olan $\kappa$, $\rho\kappa$ ve $\rho^2\kappa$. Her panelde her kökten görüntüsüne bir ok gider.
:::

@ex:splf-x4-plus-1 içindeki $\mathbb{Q}(\zeta_8) = \mathbb{Q}(i, \sqrt 2)$ cisminin otomorfizma grubunun da mertebesi 4'tür. Elemanları $\zeta_8$'i $k = 1, 3, 5, 7$ için $\zeta_8^k$'ye götürür. Tek sayı olan $k$ için $k^2 \equiv 1 \pmod 8$ olduğundan her elemanın mertebesi en çok 2'dir ve grup yine $V_4$'tür. Bu grup dört kökü permüte eder, ama $S_4$'ün tamamından çok uzaktır: @prop:splf-roots-permuted içindeki 2. madde gereğince $\zeta_8$'in görüntüsü otomorfizmayı belirler.

::: pitfall pit:splf-aut-not-all-perms (Köklerin bazı permütasyonları otomorfizma değildir)
$\mathbb{Q}(\sqrt 2, \sqrt 3)$ cisminde, $-\sqrt 2$ ve $-\sqrt 3$'ü sabit bırakan $\sqrt 2 \leftrightarrow \sqrt 3$ yer değiştirmesi dört kökün bir permütasyonudur, ama hiçbir otomorfizma bunu yapmaz. Bir otomorfizma, $x^2 - 2$'nin bir kökünü $x^2 - 2$'nin bir köküne götürür. $V_4$ grubunun 4 elemanı vardır, dört kökün ise $4! = 24$ permütasyonu vardır.
:::

::: check chk:splf-automorphisms
1. $\operatorname{Aut}(\mathbb{Q}(i)/\mathbb{Q})$ grubunun elemanlarını yazın.
2. $\mathbb{Q}(\sqrt[3]{2}, \omega)$ cisminde $\rho^2(\sqrt[3]{4})$ ve $\kappa\rho(\omega\sqrt[3]{2})$ değerlerini hesaplayın.
3. $a + b\sqrt 2 \mapsto a + 2b\sqrt 2$ dönüşümü $\mathbb{Q}(\sqrt 2)$ cisminin bir otomorfizması mıdır?
:::
