---
title: "Yük altında bir cisim"
source: content/N11-elliptic-equations/12-elliptic-systems/01-esy-opening.md
source_hash: "3e1498d8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir cismin içindeki kuvvetler

Elastik bir cisim $U \subset \mathbb{R}^3$ açık kümesini doldurur. Bir yük altında $x$ noktası $x + u(x)$'e gider. $u = (u^1, u^2, u^3)$ *yer değiştirmesi* küçüktür, türevleri de öyledir.

Bütün cismin bir ötelemesi hiç kuvvet gerektirmez, bir dönme de gerektirmez. Enerjiye mal olan şey uzunlukların değişmesidir. Birinci mertebeye kadar, $x$ ile $x + tq$ arasındaki uzaklığın karesi $2t^2 \, (\nabla u \, q) \cdot q$ kadar değişir. Bu çarpımda $\nabla u$'nun yalnızca simetrik parçası sayılır. Bu parça *gerinimdir*:
$$ e(u) = \tfrac12 \big( \nabla u + (\nabla u)^T \big) , \qquad e(u)_{ij} = \tfrac12 ( \partial_i u^j + \partial_j u^i ) . $$ {#eq:esy-strain}
Yeğlenen bir yönü olmayan bir malzeme için cismin içindeki kuvvet *gerilme* ile betimlenir; bu, gerinime doğrusal olarak bağlı olan simetrik bir matristir:
$$ \sigma(u) = \lambda \, (\operatorname{div} u) \, I + 2\mu \, e(u) . $$ {#eq:esy-stress}
$\lambda$ ve $\mu$ sayıları malzemenin *Lamé sabitleridir*. Cisme yoğunluğu $f$ olan bir kuvvet etki ediyorsa kuvvetlerin dengesi $-\operatorname{div} \sigma(u) = f$'dir; her satır için bir denklem vardır. Bunlar **doğrusal elastisite** (linear elasticity) denklemleridir. Sabit $\lambda$ ve $\mu$ için şöyledirler:
$$ -\mu \, \Delta u - (\lambda + \mu) \, \nabla \operatorname{div} u = f . $$ {#eq:esy-elasticity}

Birinci denklem $-\mu \, \Delta u^1 - (\lambda + \mu) \, \partial_1 (\partial_1 u^1 + \partial_2 u^2 + \partial_3 u^3) = f^1$'dir. Bilinmeyen üç fonksiyonun hepsini içerir. $\lambda + \mu = 0$ olmadıkça onu önce çözüp ötekileri sonraya bırakamayız.

## Zayıf biçimde sistemler

::: definition def:esy-system (Diverjans biçiminde doğrusal sistemler)
$U \subset \mathbb{R}^n$ açık olsun. $u \colon U \to \mathbb{R}^N$ için $\nabla u$ gradyanı, $\alpha$ satırında ve $i$ sütununda $\partial_i u^\alpha$ elemanı bulunan $N \times n$ matrisidir. $1 \le i, j \le n$ ve $1 \le \alpha, \beta \le N$ için $A_{ij}^{\alpha\beta}$'lar $U$ üzerinde sınırlı ölçülebilir fonksiyonlar olsun. Her $x$ için bunlar $N \times n$ matrislerinin doğrusal bir $A = A(x)$ dönüşümünü tanımlar:
$$ (A \xi)_i^\alpha = \sum_{j, \beta} A_{ij}^{\alpha\beta} \, \xi_j^\beta , \qquad |A \xi| \le a_1 |\xi| . $$ {#eq:esy-coefficients}
$f \in L^2(U; \mathbb{R}^N)$ ve $F \in L^2(U; \mathbb{R}^{N \times n})$ olsun. Bir $u \in H^1(U; \mathbb{R}^N)$ fonksiyonu şu koşulu sağlıyorsa ona $U$'da $-\operatorname{div}(A \nabla u) = f - \operatorname{div} F$'nin bir *zayıf çözümü* denir:
$$ \int_U A \nabla u : \nabla \varphi \, dx = \int_U (f \cdot \varphi + F : \nabla \varphi) \, dx \qquad \text{şunların hepsi için: } \varphi \in H_0^1(U; \mathbb{R}^N) . $$ {#eq:esy-weak}
Bileşenlerle bu, $\alpha = 1, \dots, N$ için $-\sum_{i, j, \beta} \partial_i \big( A_{ij}^{\alpha\beta} \, \partial_j u^\beta \big) = f^\alpha - \sum_i \partial_i F_i^\alpha$ demektir.
:::

$A$, @sec:esy-ellipticity kısmındaki iki koşuldan birini sağlıyorsa bir **eliptik sistem**den (elliptic system) söz ederiz. $N = 1$ için $A$ dönüşümü @def:ewk-elliptic tanımındaki matristir ve bir tek denklemimiz vardır. $H^1(U; \mathbb{R}^N)$ uzayı, bütün bileşenleri $H^1(U)$'da olan fonksiyonlardan oluşur. Sobolev uzayları hakkındaki bütün teoremler onun için bileşen bileşen geçerlidir. @prop:ewk-dual gereğince @eq:esy-weak eşitliğinin sağ tarafı $\varphi$'nin sınırlı bir fonksiyonelidir.

::: example ex:esy-elastic-coefficients (Elastisitenin katsayıları)
$N = n$ olan bir $\xi$ matrisi için $\operatorname{sym} \xi = \frac12 (\xi + \xi^T)$ ve $\operatorname{tr} \xi = \sum_i \xi_i^i$ olsun. Elastisite denklemleri için
$$ A \xi = \lambda (\operatorname{tr} \xi) I + 2\mu \operatorname{sym} \xi , \qquad A_{ij}^{\alpha\beta} = \lambda \, \delta_{i\alpha} \delta_{j\beta} + \mu \, ( \delta_{ij} \delta_{\alpha\beta} + \delta_{i\beta} \delta_{j\alpha} ) , $$ {#eq:esy-lame-coefficients}
burada $\delta_{ij}$, $i = j$ için $1$, değilse $0$'dır. Form $A \xi : \xi = \lambda (\operatorname{tr} \xi)^2 + 2\mu |\operatorname{sym} \xi|^2$'dir. $u$ ve $\varphi$ yer değiştirmeyse $A \nabla u : \nabla \varphi = \sigma(u) : e(\varphi)$'dir.
:::

$\mathbb{R}$ yerine $\mathbb{R}^N$ yazarsak bu kitabın hangi araçları hâlâ işler? Tablo bölümün planıdır.

| Araç | Tek bir denklem | Sistemler için |
| --- | --- | --- |
| Enerji ve Lax-Milgram | Bölüm 3 | evet, form koersifse (@sec:esy-ellipticity, @sec:esy-elasticity) |
| Caccioppoli, fark bölümleri | Bölüm 4 | evet (@sec:esy-linear) |
| Maksimum ilkesi | Bölüm 5 | hayır (@exr:esy-no-maximum) |
| Katsayıları dondurma | Bölüm 6 | evet (@sec:esy-linear) |
| Gehring ve Meyers | Bölüm 7 | evet (@sec:esy-partial) |
| De Giorgi, Nash ve Moser | Bölüm 9 | hayır, $n \ge 3$ için (@sec:esy-counterexample) |

::: check chk:esy-opening
1. @eq:esy-elasticity denklemini düzlem için, $n = N = 2$ ile, iki denklem olarak yazın.
2. Bir $u(x) = b$ ötelemesinin gerinimi ve gerilmesi nedir? $u(x) = \varepsilon x$ için bunlar nedir?
3. $N = 2$ için $A \xi = \xi$ olsun. Sistem hangi iki denklemden oluşur?
:::
