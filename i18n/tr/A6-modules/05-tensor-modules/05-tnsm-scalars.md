---
title: Skalerlerin genişletilmesi
source: content/A6-modules/05-tensor-modules/05-tnsm-scalars.md
source_hash: "9a99423d"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Daha büyük bir halka üzerinde modül

Bir tam sayı matrisini $p$ modülünde okumak ya da bir gerçek matrisi $\mathbb{C}$ üzerinde okumak için, elemanlarına bir halka dönüşümü $R \to S$ uygularız. Tensör çarpımı bunu her modül için yapar.

$\varphi : R \to S$, değişmeli halkalar arasında bir homomorfizma olsun. O zaman $S$, $r \cdot s = \varphi(r)s$ ile bir $R$-modüldür. Bir $R$-modül $M$ ve $s' \in S$ için, $(s, m) \mapsto s's \otimes m$ çift doğrusal dönüşümü, $S \otimes_R M$ üzerinde $t \mapsto s't$ toplamsal dönüşümünü verir (@thm:tnsm-universal). Modül aksiyomları $S \otimes_R M$'yi üreten saf tensörler üzerinde geçerlidir (@sec:tnsm-construction), bu yüzden her yerde geçerlidir.

::: definition def:tnsm-extension-of-scalars (Skalerlerin genişletilmesi)
$\varphi : R \to S$, değişmeli halkalar arasında bir homomorfizma ve $M$ bir $R$-modül olsun. $s'(s \otimes m) = s's \otimes m$ ile tanımlı $S \otimes_R M$ $S$-modülüne, $M$ için $\varphi$ boyunca **skalerlerin genişletilmesi** (extension of scalars) denir. Buna $M$'nin $S$'ye **baz değişimi** (base change) de denir. Bir $R$-doğrusal $f : M \to N$ dönüşümü için, $f$'nin baz değişimi şu dönüşümdür:
$$ \mathrm{id}_S \otimes f : S \otimes_R M \to S \otimes_R N, \qquad s \otimes m \mapsto s \otimes f(m) . $$
:::

::: lean def:tnsm-extension-of-scalars
:::

$\mathrm{id}_S \otimes f$ dönüşümü $S$-doğrusaldır, çünkü $s's \otimes m$ elemanını $s's \otimes f(m)$ elemanına gönderir. $m \mapsto 1 \otimes m$ dönüşümünün birebir olması gerekmez: sonlu bir değişmeli grup $M$ için @prop:tnsm-q-torsion, $\mathbb{Q} \otimes_{\mathbb{Z}} M = 0$ verir.

## Serbest modüller ve matrisler

@thm:tnsm-free gereğince baz değişimi, serbest modülleri aynı rankta serbest modüllere gönderir:
$$ S \otimes_R R^n \cong S^n, \qquad s \otimes (r_1, \dots, r_n) \mapsto (s\varphi(r_1), \dots, s\varphi(r_n)) . $$ {#eq:tnsm-base-change-free}
Bu $S$-doğrusal dönüşüm $1 \otimes e_j$ elemanını $e_j$'ye gönderir, bu yüzden $1 \otimes e_j$ elemanları $S$ üzerinde bir taban oluşturur.

$f : R^n \to R^m$ dönüşümünün matrisi $A = [a_{ij}]$ olsun. O zaman şu eşitlik geçerlidir:
$$ (\mathrm{id}_S \otimes f)(1 \otimes e_j) = 1 \otimes \sum_i a_{ij} e_i = \sum_i \varphi(a_{ij}) (1 \otimes e_i) . $$
Yani $f$'nin baz değişiminin matrisi $\varphi(A) = [\varphi(a_{ij})]$ olur: baz değişimi $\varphi$'yi her elemana uygular. $\varphi$ bir halka homomorfizması olduğundan $\varphi(AB) = \varphi(A)\varphi(B)$ ve $\det \varphi(A) = \varphi(\det A)$ olur.

::: example ex:tnsm-base-change-matrix ($p$ modülünde bir tam sayı matrisi)
$\mathbb{Z}$ üzerinde $A = \begin{bmatrix} 2 & 1 \\ 1 & 3 \end{bmatrix}$ olsun. Smith normal biçimi $\operatorname{diag}(1, 5)$'tir, bu yüzden koçekirdeği $\mathbb{Z}^2/A\mathbb{Z}^2 \cong \mathbb{Z}/5$ olur. $\det A = 5$ olduğundan, $A$'nın $\mathbb{Q}$'ya ya da $p \neq 5$ için $\mathbb{F}_p$'ye baz değişimi tersinirdir. $\mathbb{F}_5$ üzerinde çekirdek $(1, 3)$ ile gerilir, çünkü $2 + 3$ ve $1 + 9$ sayıları $5$ modülünde $0$'dır.

Baz değişimi koçekirdekleri korur (@thm:tnsm-right-exact): @prop:tnsm-cyclic-groups ile $\varphi(A)$'nın koçekirdeği $\mathbb{F}_p \otimes \mathbb{Z}/5 \cong \mathbb{Z}/\gcd(p, 5)$ olur. Bu, $p = 5$ için $\mathbb{F}_5$, diğer durumlarda $0$'dır. Baz değişimi çekirdekleri korumaz: $A$, $\mathbb{Z}$ üzerinde birebirdir ama $\mathbb{F}_5$ üzerinde değildir.
:::

## Karmaşıklaştırma

Bir cisim üzerinde @def:tnsm-tensor-product, vektör uzaylarının tensör çarpımıyla uyuşur (@thm:tp-universal, @thm:tnsm-universal). Bu yüzden A2'deki $V_{\mathbb{C}} = \mathbb{C} \otimes_{\mathbb{R}} V$ karmaşıklaştırması (@def:tp-complexification), @prop:tp-complex-basis içindeki matris kuralıyla birlikte $\mathbb{R} \to \mathbb{C}$ boyunca baz değişimidir. Örneğin $J = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ dönmesinin gerçek özdeğeri yoktur, ama $\mathbb{C}$ üzerinde $i$ için $(1, -i)$ ve $-i$ için $(1, i)$ özvektörleri vardır.

## $p$ modülünde Gauss tam sayıları

Gauss tam sayıları $\mathbb{Z}[i]$, tabanı $1, i$ olan serbest bir $\mathbb{Z}$-modül oluşturur. @thm:tnsm-quotient gereğince şu izomorfizma vardır:
$$ \mathbb{Z}[i] \otimes_{\mathbb{Z}} \mathbb{Z}/p \cong \mathbb{Z}[i]/p\mathbb{Z}[i] . $$
@eq:tnsm-base-change-free eşitliğinden bu, her asal $p$ için $\mathbb{F}_p^2$'dir. Halka olarak ise $p$'ye bağlıdır. $\mathbb{Z}[i] \cong \mathbb{Z}[x]/(x^2 + 1)$ olduğundan (@ex:rquo-integer-adjoin), @ex:rquo-two-steps içindeki argüman şunu verir:
$$ \mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1) . $$
Yani halka, $x^2 + 1$ polinomunun $\mathbb{F}_p$ üzerinde nasıl çarpanlarına ayrıldığına bağlıdır. @fig:tnsm-scalars bunu gösterir.

::: example ex:tnsm-gaussian-mod-p (Aynı vektör uzayında üç halka)
1. $p = 2$ için $x^2 + 1 = (x + 1)^2$. Bu yüzden $1 + i \neq 0$ bir [[nilpotent-element|nilpotent eleman]]dır: $(1 + i)^2 = 2i = 0$ (@ex:rquo-f2-not-field).
2. $p = 3$ için $x^2 + 1$ polinomunun $\mathbb{F}_3$ içinde kökü yoktur, bu yüzden $\mathbb{Z}[i]/(3) \cong \mathbb{F}_9$ bir cisimdir (@ex:rquo-f9).
3. $p = 5$ için $x^2 + 1 = (x - 2)(x + 2)$. Çin kalan teoremi gereğince (@thm:rcrt-crt) şu izomorfizma vardır:
$$ \mathbb{Z}[i]/(5) \cong \mathbb{F}_5 \times \mathbb{F}_5, \qquad a + bi \mapsto (a + 2b, \ a - 2b) , $$
burada $i$, $-1$'in karekökleri olan $2$ ve $-2$'ye gider. $e = 3 + 4i$ ve $1 - e = 3 + i$ [[idempotent-element|idempotent elemanları]], $(1, 0)$ ve $(0, 1)$'e gider.
:::

::: figure fig:tnsm-scalars {fig=a6-tnsm-scalars width=0.9}
$p = 2, 3, 5$ için $\mathbb{Z}[i]/(p)$ içindeki $a + bi$ elemanları; $a$ yatay, $b$ düşey eksendedir. $0$ noktası içi boştur, tersinir elemanlar siyahtır. (a) Nilpotent $1 + i$. (b) Sıfırdan farklı sekiz elemanın hepsi tersinirdir, çünkü $\mathbb{Z}[i]/(3)$ bir cisimdir. (c) Tersinir olmayan sıfırdan farklı elemanlar $a + 2b = 0$ ve $a - 2b = 0$ doğruları üzerindedir; bunlar $1 - e$ ve $e$ elemanlarının katlarıdır. Diğer $16 = 4 \cdot 4$ nokta $\mathbb{F}_5 \times \mathbb{F}_5$ halkasının tersinir elemanlarıdır.
:::

@sec:tnsm-algebras bu çarpımı açıklar ve @sec:tnsm-fields, $\mathbb{F}_p$ yerine bir $L$ cismini koyar.

::: check chk:tnsm-scalars
1. $\mathbb{Z}$-modülü $\mathbb{Z}/6 \oplus \mathbb{Z}$'nin $\mathbb{Q}$'ya ve $\mathbb{F}_3$'e baz değişimini bulun.
2. Hangi asal $p$ sayıları için $\begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$ matrisinin $\mathbb{F}_p$'ye baz değişimi tersinirdir?
3. $\mathbb{Z}[i]/(5)$ içinde $2 + i$ ve $2 - i$ elemanlarının $\mathbb{F}_5 \times \mathbb{F}_5$ içindeki görüntülerini bulun ve çarpımlarının neden $0$ olduğunu açıklayın.
:::
