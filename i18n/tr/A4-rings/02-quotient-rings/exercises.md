---
title: Alıştırmalar
source: content/A4-rings/02-quotient-rings/exercises.md
source_hash: "6f6d4938"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

::: exercise exr:rquo-tables-z2x {level=1}
$R = \mathbb{Z}[x]/(2, x^2)$ olsun ve $x$'in sınıfına $\alpha$ deyin.

1. $R$'nin tam olarak dört elemanı olduğunu gösterin: $0$, $1$, $\alpha$ ve $1 + \alpha$.
2. Toplamın ve çarpımın tablolarını yazın.
3. $R$'nin tersinir elemanlarını, sıfır bölenlerini ve nilpotent elemanlarını bulun.
4. $R$, $\mathbb{Z}/4$ ile izomorf mudur? @ex:rquo-f4 içindeki $\mathbb{F}_4$ cismi ile izomorf mudur?
:::

::: exercise exr:rquo-x2-plus-1 {level=1}
$(x^2 + 1)$ idealinin $\mathbb{R}[x]$, $\mathbb{C}[x]$, $\mathbb{F}_2[x]$, $\mathbb{F}_3[x]$ ve $\mathbb{F}_5[x]$ halkalarının her birinde maksimal ideal olup olmadığına karar verin. Maksimal olmadığı her durumda bölüm halkasının bir sıfır bölenini verin.
:::

::: exercise exr:rquo-order-zi-3 {level=1}
$n \geq 1$ bir tam sayı olsun. $\mathbb{Z}[i]$'nin $(n)$ modülündeki her sınıfının, $0 \leq a, b \leq n - 1$ olan tek bir $a + bi$ temsilcisi olduğunu gösterin. Buradan $\mathbb{Z}[i]/(n)$ halkasının $n^2$ elemanı olduğunu çıkarın ve $n = 3$ durumunu @fig:rquo-gaussian-classes ile karşılaştırarak kontrol edin.
:::

::: exercise exr:rquo-zx-mod-x {level=2}
1. Her $a$ tam sayısı için $\mathbb{Z}[x]/(x - a) \cong \mathbb{Z}$ olduğunu gösterin.
2. $\mathbb{Z}[x]/(x^2)$ halkasının tamlık bölgesi olmadığını gösterin ve nilpotent elemanlarını bulun.
3. $\mathbb{Z}[x]/(x^2 - x)$ bir tamlık bölgesi midir?
:::

::: exercise exr:rquo-primes-zn {level=2}
$n \geq 2$ olsun. @thm:rquo-correspondence ve @prop:rquo-third-isomorphism sonuçlarını kullanarak $\mathbb{Z}/n$ halkasının asal ideallerinin, $n$'yi bölen $p$ asalları için $(\bar p)$ idealleri olduğunu ve bunların her birinin maksimal olduğunu gösterin. $n = 60$ için bunları listeleyin.
:::

::: exercise exr:rquo-zi-mod-1-plus-i {level=2}
$\varphi(a + bi) = \overline{a + b}$ dönüşümünün $\mathbb{Z}[i]$ halkasından $\mathbb{F}_2$'ye giden, örten ve çekirdeği $(1 + i)$ olan bir halka homomorfizması olduğunu gösterin. Buradan $\mathbb{Z}[i]/(1 + i) \cong \mathbb{F}_2$ olduğunu ve $(1 + i)$ idealinin $\mathbb{Z}[i]$ içinde maksimal ideal olduğunu çıkarın.
:::

::: exercise exr:rquo-build-f8 {level=2}
$K = \mathbb{F}_2[x]/(x^3 + x^2 + 1)$ olsun ve $x$'in sınıfına $\beta$ deyin.

1. $K$'nin sekiz elemanlı bir cisim olduğunu gösterin.
2. $\beta^0, \dots, \beta^6$ kuvvetlerini $a + b\beta + c\beta^2$ biçiminde listeleyin ve $\beta$'nın mertebesinin 7 olduğunu kontrol edin.
3. $\alpha$, @ex:rquo-f8 içindeki $\mathbb{F}_2[x]/(x^3 + x + 1)$ cisminde $x$'in sınıfı olsun. $\gamma = \alpha^2 + 1$ elemanının $x^3 + x^2 + 1$ polinomunun bir kökü olduğunu gösterin ve $a + b\beta + c\beta^2 \mapsto a + b\gamma + c\gamma^2$ dönüşümünün $K$'den bu cisme bir izomorfizma olduğunu çıkarın.
:::

::: exercise exr:rquo-third-proof {level=2}
@prop:rquo-third-isomorphism önermesini ispatlayın. Önce $J/I$ kümesinin $R/I$ içinde bir ideal olduğunu gösterin. Sonra @prop:rquo-universal sonucunu $R \to R/J$ bölüm dönüşümüne uygulayın ve @thm:rquo-first-isomorphism teoremini kullanın.
:::

::: exercise exr:rquo-preimage-prime {level=2}
$\varphi : R \to S$ değişmeli halkalar arasında bir homomorfizma olsun.

1. $S$ içindeki bir asal idealin ters görüntüsünün $R$ içinde bir asal ideal olduğunu gösterin.
2. $\varphi$ örten ise $S$ içindeki bir maksimal idealin ters görüntüsünün $R$ içinde bir maksimal ideal olduğunu gösterin.
3. Madde 1'i kullanarak $\{f \in \mathbb{Z}[x] : f(i) \in (2 + i)\}$ kümesinin $\mathbb{Z}[x]$ içinde bir asal ideal olduğunu gösterin.
:::

::: exercise exr:rquo-prime-maximal-proof {level=3}
@thm:rquo-prime-maximal teoreminin 2. maddesini karşılık teoremini kullanmadan ispatlayın.

1. $M$ maksimal olsun ve $a \notin M$ olsun. $M + (a) = R$ olduğunu, yani bir $m \in M$ ve bir $r \in R$ için $1 = m + ra$ olduğunu gösterin. Buradan $\bar a$ elemanının $R/M$ içinde bir tersi olduğunu çıkarın.
2. $R/M$ bir cisim olsun ve $J$, $M \subsetneq J$ olan bir ideal olsun. $a \notin M$ olan bir $a \in J$ seçin ve $1 \in J$ olduğunu gösterin.
:::

::: exercise exr:rquo-finite-prime-maximal {level=3}
1. @exr:rng-finite-domain alıştırmasını kullanarak sonlu bir değişmeli halkada her asal idealin maksimal olduğunu gösterin.
2. $\mathbb{Z} \times \mathbb{Z}$ içinde maksimal olmayan bir asal ideal verin.
:::

::: exercise exr:rquo-sum-quotient {level=3}
$I$ ve $J$, $R$ değişmeli halkasının idealleri olsun.

1. $J$'nin $R/I$ içindeki görüntüsünün $(I + J)/I$ ideali olduğunu ve $R/(I + J) \cong (R/I)/((I + J)/I)$ olduğunu gösterin.
2. Buradan $\mathbb{Z}/(m) \big/ (\bar n) \cong \mathbb{Z}/(\gcd(m, n))$ olduğunu çıkarın.
3. $\mathbb{Z}[x]/(x^2 + 1, x - 2)$ halkasını iki yolla belirleyin: bir kez önce $x^2 + 1$'i, bir kez de önce $x - 2$'yi sıfırlayarak. @ex:rquo-gaussian-z5 ile karşılaştırın.
:::

::: exercise exr:rquo-2x-not-principal {level=3}
$\mathbb{Z}[x]$ içindeki $(2, x)$ idealinin esas ideal olmadığını gösterin. İpucu: $(2, x) = (g)$ ise $g$, $2$'yi ve $x$'i böler. Olası $g$ elemanlarını bulun ve her birini elemek için @ex:rquo-zx-chain örneğini kullanın.
:::

::: exercise exr:rquo-kronecker {level=4 source=kronecker1887}
Kronecker, polinomların köklerini, polinomlarla aynı anda hem bir asal modülünde hem bir polinom modülünde hesap yaparak kurdu; önceden verilmiş bir kökler cismi kullanmadı. $p$ bir asal olsun ve $f \in \mathbb{Z}[x]$, $p$ modülündeki $\bar f$ indirgemesi $\mathbb{F}_p$ üzerinde indirgenemez ve derecesi $n$ olan bir monik polinom olsun.

1. $\mathbb{Z}[x]/(p, f) \cong \mathbb{F}_p[x]/(\bar f)$ olduğunu gösterin. Buradan $(p, f)$ idealinin $\mathbb{Z}[x]$ içinde maksimal ideal olduğunu ve bölüm halkasının $p^n$ elemanlı bir cisim olduğunu çıkarın.
2. $\mathbb{Z}[i]/(p) \cong \mathbb{F}_p[x]/(x^2 + 1)$ olduğunu gösterin.
3. $x^2 + 1$ polinomunun $\mathbb{F}_p$ üzerinde ancak ve ancak $p \equiv 3 \pmod 4$ ise indirgenemez olduğunu gösterin. İpucu: $p \equiv 1 \pmod 4$ için $(p - 1)! \equiv -1 \pmod p$ Wilson teoremini kullanarak $\bigl(\tfrac{p - 1}{2}\bigr)!$ sayısının $-1$'in bir karekökü olduğunu gösterin. $p \equiv 3 \pmod 4$ için, $x^2 + 1$ polinomunun bir kökünün, mertebesi $p - 1$ olan $\mathbb{F}_p^{\times}$ grubunda mertebesi 4 olurdu.
4. Buradan $(p)$ idealinin $\mathbb{Z}[i]$ içinde ancak ve ancak $p \equiv 3 \pmod 4$ ise maksimal ideal olduğunu çıkarın.
:::

::: exercise exr:rquo-primes-zx {level=4 source=dummitfoote2004}
Bu alıştırma $\mathbb{Z}[x]$ halkasının asal ideallerini bulur. $P$ bunlardan biri olsun.

1. $P \cap \mathbb{Z}$ kümesinin $\mathbb{Z}$ içinde bir asal ideal olduğunu, yani $(0)$ ya da bir $p$ asalı için $(p)$ olduğunu gösterin.
2. $\mathbb{F}_p[x]$ içindeki her idealin bir $g$ için $(g)$ olduğunu gösterin. İpucu: sıfırdan farklı, derecesi en küçük bir eleman alın ve onunla bölün.
3. $P \cap \mathbb{Z} = (p)$ olsun. Madde 2'yi, @thm:rquo-correspondence teoremini ve @prop:rquo-irreducible-maximal önermesini kullanarak $P = (p)$ olduğunu ya da $p$ modülünde indirgenemez bir monik $f$ için $P = (p, f)$ olduğunu gösterin. Bu ideallerden hangileri maksimaldir?
4. $P \cap \mathbb{Z} = (0)$ ve $P \neq (0)$ olsun. Bölüm 5'teki Gauss lemmasından gelen şu bilgiyi kabul edin: $P = (f)$ olur, burada $f$, $\mathbb{Z}[x]$ içinde indirgenemez ve derecesi en az 1 olan bir polinomdur. $P$'nin maksimal olmadığını gösterin. İpucu: $(p, f)$ idealinin has ideal olduğu bir $p$ asalı bulun.
:::

::: exercise exr:rquo-compute-tables {level=2 compute=true}
Bir $p$ asalını ve $\mathbb{F}_p$ üzerinde bir monik $f$ polinomunu alan, $\mathbb{F}_p[x]/(f)$ halkasının toplam ve çarpım tablolarını yazdıran ve sıfırdan farklı her elemanın tersi olup olmadığını deneyen bir program yazın. `examples/A4/fpoly` paketini kullanabilirsiniz.

1. Programı $x^2 + 1$ için $p = 2, 3, 5, 7, 11, 13$ ile çalıştırın. Hangi $p$ değerleri için bölüm halkası bir cisimdir? @exr:rquo-kronecker ile karşılaştırın.
2. Programı $\mathbb{F}_2$ üzerindeki derecesi 3 olan sekiz monik polinom için çalıştırın. Hangileri cisim verir?
:::
