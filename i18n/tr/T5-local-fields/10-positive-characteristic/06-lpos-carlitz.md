---
title: "Carlitz modülü"
source: content/T5-local-fields/10-positive-characteristic/06-lpos-carlitz.md
source_hash: "ab383899"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{Q}(\zeta_p)$ cisminin, tümüyle bildiğimiz bir grubu vardır. Bu grup $(\mathbb{Z}/p)^\times$'tır ve $b$, $\zeta \mapsto \zeta^b$ ile etki eder. Bunun arkasında $\mathbb{Z}$ halkasının $\bar{\mathbb{Q}}^\times$ grubu üzerindeki bir etkisi vardır; burada $n$, $x \mapsto x^n$ ile etki eder. Mertebesi $p$ olan birim kökler, $p$'nin $1$'e götürdüğü elemanlardır. $p$ karakteristiğinde bu etki işimize yaramaz, çünkü $x^p = 1$'in yalnızca $1$ çözümü vardır. $A$ halkası benzer bir biçimde etki edebilir mi?

Carlitz böyle bir etkiyi 1935'te buldu. Grup şimdi, $F = \mathbb{F}_q(t)$'nin cebirsel kapanışı olan $\bar F$'nin toplamsal grubudur. Bir sabit çarpmayla etki eder ve geriye $t$'nin ne yaptığını söylemek kalır.

## Polinomlar

$C_t(x) = tx + x^q$ koyuyoruz. $A$'daki $a = a_0 + a_1t + \dots + a_nt^n$ için şu olsun:
$$ C_a(x) = a_0x + a_1C_t(x) + a_2C_t(C_t(x)) + \dots + a_n\underbrace{C_t(\cdots C_t}_{n}(x)\cdots) . $$ {#eq:lpos-carlitz-definition}

::: lemma lem:lpos-carlitz ($C_a$ için kurallar) {lean="none: Mathlib has no Carlitz module"}
$a, b \in A$ ve $c \in \mathbb{F}_q$ olsun.

1. $C_{a + b} = C_a + C_b$, $C_{ab}(x) = C_a(C_b(x))$ ve $C_c(x) = cx$'tir.
2. $a$'nın derecesi $n \geq 1$ ve başkatsayısı $a_n$ olsun. O zaman $g_1, \dots, g_{n - 1} \in A$ ile $C_a(x) = ax + g_1x^q + \dots + g_{n - 1}x^{q^{n - 1}} + a_nx^{q^n}$'dir.
3. $P$ monik, indirgenemez ve derecesi $d$ olsun. O zaman $C_P(x) \equiv x^{q^d} \pmod P$'dir.
:::

::: proof
*Madde 1.* $\bar F$ üzerindeki $x \mapsto x^q$ dönüşümü toplamsaldır ve $c \in \mathbb{F}_q$ için $(cx)^q = cx^q$'dur. Demek ki $C_t$, $\mathbb{F}_q$ üzerinde doğrusal bir dönüşümdür. $\bar F$'nin $\mathbb{F}_q$ üzerindeki doğrusal dönüşümleri, çarpım olarak bileşkeyle bir halka oluşturur ve sabitler $C_t$ ile değişmelidir. Demek ki $\mathbb{F}_q$ üzerindeki polinomlarda $t$'nin yerine $C_t$ koyabiliriz. Bu, halkaların bir homomorfizmasını verir ve $a$'nın görüntüsü $C_a$'dır. $\bar F$ cismi sonsuzdur. Demek ki eşit dönüşümler eşit polinomlara aittir.

*Madde 2.* $a = t^n$ için $n$ üzerinde tümevarım kullanıyoruz. $C_{t^n}(x)$, 2. maddenin biçimindeyse $C_{t^{n + 1}}(x) = t\,C_{t^n}(x) + C_{t^n}(x)^q$ da o biçimdedir. $x$'in katsayısı $t \cdot t^n$'dir ve son terim $(x^{q^n})^q$'dur. Genel durum böyle terimlerin bir toplamıdır.

*Madde 3.* $k = A/(P)$, $q^d$ elemanlı bir cisim, $\bar C_a(x) \in k[x]$ ise $C_a(x)$'in $P$ modülündeki hâli olsun. 1. maddenin kuralları $\bar C_a$ için de geçerlidir. $W$, $\bar C_P(x)$'in, $k$'nin bir cebirsel kapanışındaki sıfırlarının kümesi olsun. 1. madde gereğince $W$, $a \cdot x = \bar C_a(x)$ ile $A$ üzerinde bir modüldür, çünkü $\bar C_P(\bar C_a(x)) = \bar C_a(\bar C_P(x)) = 0$'dır. $P$ elemanı $0$ olarak etki eder. Demek ki $W$, $A/(P)$ üzerinde bir vektör uzayıdır ve eleman sayısı $1$ ya da en az $q^d$'dir.

2\. madde gereğince $\bar C_P(x)$'te $x$'in katsayısı $P$'nin sınıfıdır, dolayısıyla $0$'dır. Öteki bütün üsler $q$'ya bölünür. Demek ki $\bar C_P(x)$'in türevi $0$'dır ve her sıfır çok katlı bir sıfırdır. Derece $q^d$'dir. Buradan $W$'nin $q^d$'den az elemanı olduğu ve $W = \{0\}$ olduğu çıkar. $\bar C_P(x)$ polinomu moniktir ve biricik sıfırı $0$'dır, böylece $x^{q^d}$'dir.
:::

$A$'nın $a \cdot x = C_a(x)$ etkisiyle $\bar F$ cismine **Carlitz modülü** (Carlitz module) denir. 3. madde $(x - 1)^p \equiv x^p - 1 \pmod p$'nin benzeridir. $P$'nin, $P$ modülünde $x \mapsto x^{\lvert P \rvert}$ dönüşümü gibi etki ettiğini söyler.

::: example ex:lpos-carlitz ($q = 2$ için bir polinom)
$q = 2$ ve $P = t^2 + t + 1$ olsun. O zaman $C_t(x) = tx + x^2$'dir ve şu geçerlidir:
$$ C_{t^2}(x) = t(tx + x^2) + (tx + x^2)^2 = t^2x + (t^2 + t)x^2 + x^4 . $$
Demek ki $C_P(x) = C_{t^2}(x) + C_t(x) + x = Px + Px^2 + x^4$'tür. 3. maddenin söylediği gibi, içteki iki katsayı $P$'ye bölünür. $0$ dışındaki sıfırlar şu denklemin kökleridir:
$$ x^3 + Px + P = 0 . $$ {#eq:lpos-carlitz-cubic}
$\lambda$ bunlardan biriyse ötekiler $C_t(\lambda) = t\lambda + \lambda^2$ ve $C_{t + 1}(\lambda) = (t + 1)\lambda + \lambda^2$'dir. Toplamları $0$'dır, çünkü $1 + t + (t + 1) = 0$'dır. @fig:lpos-carlitz içinde dört sıfırı ve etkiyi görüyoruz.
:::

::: figure fig:lpos-carlitz {fig=t5-lpos-carlitz width=0.85}
$q = 2$ ve $P = t^2 + t + 1$ için $C_P(x)$'in sıfırları. $t$ elemanı $0$'ı sabit bırakır ve öteki üçünü bir çember boyunca döndürür. Noktalar, dört elemanlı $A/(P)$ cismi üzerinde bir doğru oluşturur.
:::

## Sıfırların cismi

::: theorem thm:lpos-carlitz (Carlitz'in genişlemeleri) {lean="none: Mathlib has no Carlitz module"}
$P$ monik, indirgenemez ve derecesi $d$ olsun ve $\Lambda_P \subseteq \bar F$, $C_P(x)$'in sıfırlarının kümesi olsun.

1. $\Lambda_P$, $A/(P)$ cismi üzerinde boyutu $1$ olan bir vektör uzayıdır.
2. $\lambda \neq 0$ olan $\lambda \in \Lambda_P$ alalım. O zaman $F(\lambda)$, $\Lambda_P$'yi içerir ve $F$'nin, derecesi $q^d - 1$ olan bir Galois genişlemesidir. Her $b \in (A/P)^\times$ için şunu sağlayan tam olarak bir $\sigma_b$ otomorfizması vardır:
$$ \sigma_b(\lambda) = C_b(\lambda) , $$ {#eq:lpos-carlitz-group}
ve $b \mapsto \sigma_b$ bir $(A/P)^\times \to \operatorname{Gal}(F(\lambda)/F)$ izomorfizmasıdır.
3. $P$ yeri $F(\lambda)$'da tam dallanır. Başka her monik indirgenemez $Q$ polinomu dallanmamıştır.
:::

::: proof
*Madde 1.* $C_P(x)$'in türevi $P \neq 0$ sabitidir. Demek ki $C_P(x)$'in $q^d$ farklı sıfırı vardır. Lemmanın ispatındaki gibi bunlar $A/(P)$ üzerinde bir vektör uzayı oluşturur. Bu cismin $q^d$ elemanı vardır ve böylece boyut $1$'dir.

*Madde 2.* 1. madde gereğince $\Lambda_P$'nin elemanları $b \in A$ ile $C_b(\lambda)$'lardır. Bunlar $F(\lambda)$'dadır. Demek ki bu cisim, ayrılabilir bir polinomun parçalanma cismidir ve $F$ üzerinde Galois'dır. Lemma gereğince şu geçerlidir:
$$ \frac{C_P(x)}x = P + g_1x^{q - 1} + \dots + g_{d - 1}x^{q^{d - 1} - 1} + x^{q^d - 1} \qquad \text{şu koşulla: } P \mid g_i . $$ {#eq:lpos-carlitz-eisenstein}
Bu, $F_P$ tamlaması üzerinde bir Eisenstein polinomudur. @thm:lunr-eisenstein gereğince $F_P$ üzerinde, dolayısıyla $F$ üzerinde de indirgenemezdir ve derece $q^d - 1$'dir.

$\sigma$ bir otomorfizma olsun. O zaman $\sigma(\lambda) \in \Lambda_P$, $0$ değildir, dolayısıyla tam olarak bir $b \in (A/P)^\times$ ile $\sigma(\lambda) = C_b(\lambda)$'dır. $\tau(\lambda) = C_{b'}(\lambda)$ ise
$$ \tau(\sigma(\lambda)) = \tau(C_b(\lambda)) = C_b(\tau(\lambda)) = C_{bb'}(\lambda) , $$
olur, çünkü $C_b(x)$'in katsayıları $F$'dedir. Demek ki $\sigma \mapsto b$ bir homomorfizmadır. Birebirdir, çünkü $\sigma(\lambda)$, $\sigma$'yı belirler. İki grubun da $q^d - 1$ elemanı vardır. Demek ki bu bir izomorfizmadır ve $b \mapsto \sigma_b$ onun tersidir.

*Madde 3.* $F_P(\lambda)/F_P$'nin tam dallandığını ve derecesinin $q^d - 1$ olduğunu gördük. Demek ki $P$'nin üstünde yalnız bir yer vardır ve $e = q^d - 1$'dir. $Q \neq P$ olsun. $Q$ modülünde $C_P(x)$'in türevi $P$'nin sınıfıdır ve bu, $0$ değildir. Demek ki $C_P(x)$'in $Q$ modülünde, $A/(Q)$'nun sonlu bir $\ell$ genişlemesinde $q^d$ farklı sıfırı vardır. $L$, $F_Q$'nun kalan sınıfı cismi $\ell$ olan dallanmamış genişlemesi olsun (@thm:lunr-unramified). Hensel lemması gereğince bu sıfırların her biri $C_P(x)$'in $L$'deki bir sıfırına yükselir. Demek ki $L$, $q^d$ sıfır içerir ve sıfırların hepsi bunlardır. Buradan, $F(\lambda)$'nın $Q$ üstündeki tamlamalarının, izomorfizma farkıyla, $L$'nin içinde olduğu ve dallanmamış oldukları çıkar.
:::

Teorem ve ispatı, siklotomik cisim için olanlara yakındır. İkisi yan yana şöyledir.

| Özellik | $\mathbb{Q}(\zeta_p)$ cismi | $F(\Lambda_P)$ cismi |
| --- | --- | --- |
| etki | $n$, $x$'i $x^n$'ye götürür | $a$, $x$'i $C_a(x)$'e götürür |
| Eisenstein polinomu | $\frac{(x + 1)^p - 1}x$ | $\frac{C_P(x)}x$ |
| grup | $(\mathbb{Z}/p)^\times$, mertebesi $p - 1$ | $(A/P)^\times$, mertebesi $\lvert P \rvert - 1$ |
| başka bir asalda Frobenius | $\zeta \mapsto \zeta^\ell$ | $\lambda \mapsto C_Q(\lambda)$ (@exr:lpos-frobenius) |
| sonsuz | $\{\pm1\}$ grubu | $\mathbb{F}_q^\times$ grubu (@exr:lpos-carlitz-infinity, $P = t$ için) |
| kuadratik alt cisim | $\mathbb{Q}(\sqrt{\pm p})$ | tek sayı olan $q$ için $F(\sqrt{\pm P})$ (@exr:lpos-reciprocity-again) |

Son satırda işaret solda $(-1)^{\frac{p - 1}2}$, sağda $(-1)^{\deg P}$'dir.

$\mathbb{Q}$'nun her değişmeli genişlemesi bir birim kökler cisminin içindedir. Bu, Kronecker ve Weber'in teoremidir. Carlitz'in cisimleri $F$ için yeterli midir? Onlarda $\infty$, kalan sınıfı derecesi $1$ ile uysal dallanmıştır; bunu ispatlamıyoruz. Demek ki cevap hayırdır: $\mathbb{F}_{q^n}(t)$ genişlemeleri her yerde dallanmamıştır ve $y^p - y = t$ ile genişleme $\infty$'da vahşi dallanmıştır. Hayes 1974'te, bütün $C_a(x)$'lerin sıfırlarının cisimlerinin, sabitlerin ve $t$'nin yerinde $\frac1t$ ile aynı kuruluşun birlikte bütün değişmeli genişlemeleri verdiğini gösterdi [@hayes1974]. [@rosen2002, Bölüm 12] kitabı sıfırların cisimlerini ayrıntılı olarak ele alır.

::: check chk:lpos-carlitz
1. $q = 3$ olsun. $C_{t^2 + 1}(x)$'i hesaplayın ve @lem:lpos-carlitz lemmasının 3. maddesini kontrol edin.
2. $c \in \mathbb{F}_q$ ile $P = t - c$ olsun. $\Lambda_P$'yi ve $F(\Lambda_P)$'yi bulun. Bu, A5'teki hangi tür genişlemedir?
3. @eq:lpos-carlitz-cubic denkleminin üç kökü olan $\lambda$, $t\lambda + \lambda^2$ ve $(t + 1)\lambda + \lambda^2$'yi çarpın ve çarpımın $P$ olduğunu gösterin.
:::
