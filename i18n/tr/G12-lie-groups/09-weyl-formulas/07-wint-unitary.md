---
title: "Üniter grup"
source: content/G12-lie-groups/09-weyl-formulas/07-wint-unitary.md
source_hash: "b0368f2b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$U(n)$ için karakterler simetrik polinomlardır ve her ağırlık uzayı, geriye yalnızca doğrular kalana kadar daha da parçalanır.

## Karakterler

$\lambda = (\lambda_1, \dots, \lambda_n)$ için $|\lambda| = \lambda_1 + \dots + \lambda_n$ yazarız. Bu toplam negatif olabilir.

::: proposition prop:wint-schur ($U(n)$'nin karakterleri) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
$\lambda_1 \ge \dots \ge \lambda_n$ tam sayılar olsun.

1. $z_1, \dots, z_n \in U(1)$ birbirinden farklı ise
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_n)) = \frac{\det\big( z_j^{\lambda_k + n - k} \big)}{\det\big( z_j^{n - k} \big)} . $$ {#eq:wint-schur}
2. $c \in U(1)$ için $\chi_\lambda(cg) = c^{|\lambda|}\chi_\lambda(g)$'dir. $k \in \mathbb{Z}$ için en yüksek ağırlığı $(\lambda_1 + k, \dots, \lambda_n + k)$ olan temsil $V(\lambda) \otimes \det^k$'dır.
3. $\lambda_n \ge 0$ ise $\chi_\lambda$, $z_1, \dots, z_n$'nin derecesi $|\lambda|$ olan simetrik homojen bir polinomudur ve katsayıları $\ge 0$ olan tam sayılardır.
:::

::: proof
*Madde 1.* $\rho$ ağırlığının bileşenleri $\frac{n + 1}2 - k$'dir. $\delta = (n - 1, \dots, 1, 0)$ olsun. O zaman $\delta - \rho = \frac{n - 1}2(1, \dots, 1)$'dir ve $W$ bu vektörü sabit bırakır. Demek ki $A_{\lambda + \delta}$ ve $A_\delta$, $A_{\lambda + \rho}$ ve $A_\rho$'nun, sıfırı olmayan aynı fonksiyonla çarpımlarıdır ve oran değişmez. Burada $W$, bileşenlerin bütün permütasyonlarının grubudur ve bir transpozisyon bir yansımadır. Demek ki $\det(w)$ permütasyonun işaretidir ve $A_{\lambda + \delta}$ alterne toplamı, $\det(z_j^{\lambda_k + n - k})$'yi tanımlayan toplamdır.

*Madde 2.* $z_j$ yerine $cz_j$ koyun. Pay $c^{|\lambda| + |\delta|}$ çarpanını, payda $c^{|\delta|}$ çarpanını alır. Bütün $\lambda_j$'lere $k$ eklersek pay $(z_1 \cdots z_n)^k$ çarpanını alır.

*Madde 3.* $\mu$, $V(\lambda)$'nın baskın bir ağırlığı olsun. O zaman $\mu \le \lambda$'dır, dolayısıyla $|\mu| = |\lambda|$ ve $\mu_1 + \dots + \mu_{n-1} \le \lambda_1 + \dots + \lambda_{n-1}$'dir. Bu nedenle $\mu_n \ge \lambda_n \ge 0$'dır. Demek ki $\mu$'nün bütün bileşenleri $\ge 0$'dır ve bu, $\mu$'nün yörüngesinin tamamı için geçerlidir. Gerisi @eq:wint-character-sum eşitliğidir.
:::

$\lambda_n \ge 0$ için bu polinomlara Schur polinomları denir. Örneğin $n = 3$ için
$$ \chi_{(2,1,0)} = z_1^2z_2 + z_1^2z_3 + z_2^2z_1 + z_2^2z_3 + z_3^2z_1 + z_3^2z_2 + 2z_1z_2z_3 . $$

## $U(n)$'den $U(n-1)$'e

$n \ge 2$ olsun ve $U(n - 1)$, $U(n)$'deki $\operatorname{diag}(h, 1)$ matrislerinin alt grubu olsun.

::: theorem thm:wint-branching (Dallanma kuralı) {lean="none: the proof needs the Weyl character formula, which this library has not stated yet"}
$U(n)$'nin $V(\lambda)$ temsili, $U(n - 1)$ altında, şu koşulu sağlayan $V(\mu)$'lerin direkt toplamıdır:
$$ \lambda_1 \ge \mu_1 \ge \lambda_2 \ge \mu_2 \ge \dots \ge \mu_{n-1} \ge \lambda_n , $$ {#eq:wint-interlace}
Bunların her biri bir kez geçer.
:::

::: proof
@eq:wint-schur içinde $z_n = 1$ koyun; $z_1, \dots, z_{n-1}$ birbirinden ve $1$'den farklı olsun. $l_k = \lambda_k + n - k$ olsun, dolayısıyla $l_1 > \dots > l_n$'dir. $(z_j^{l_k})$ matrisinin son satırı $(1, \dots, 1)$'dir. $k = 1, \dots, n - 1$ için $k$ sütunundan $k + 1$ sütununu çıkarın. Bu, determinantı değiştirmez ve şimdi son satır $(0, \dots, 0, 1)$'dir. $k < n$ sütunundaki öteki elemanlar şunlardır:
$$ z_j^{l_k} - z_j^{l_{k+1}} = (z_j - 1)\sum_{p = l_{k+1}}^{l_k - 1} z_j^p . $$
Her satırdan $z_j - 1$ çarpanını dışarı alın ve determinantın her sütuna göre doğrusal olduğunu kullanın:
$$ \det\big( z_j^{l_k} \big)_{j, k \le n} = \prod_{j < n} (z_j - 1) \cdot \sum_{p_1, \dots, p_{n-1}} \det\big( z_j^{p_k} \big)_{j, k < n} , \qquad l_{k+1} \le p_k < l_k . $$
$p_k = \mu_k + (n - 1) - k$ yazın. O zaman $p_k$ üzerindeki koşul $\lambda_{k+1} \le \mu_k \le \lambda_k$ der; bu, @eq:wint-interlace koşuludur. $\lambda = 0$ için tek terim $\mu = 0$'dır. Demek ki @eq:wint-schur formülünün paydası, aynı çarpımın $\det(z_j^{n - 1 - k})_{j, k < n}$ ile çarpımıdır. Oran şudur:
$$ \chi_\lambda(\operatorname{diag}(z_1, \dots, z_{n-1}, 1)) = \sum_\mu \chi_\mu(\operatorname{diag}(z_1, \dots, z_{n-1})) . $$ {#eq:wint-branch}
İki taraf da süreklidir, dolayısıyla bu, $U(n - 1)$'in simidinin tamamı üzerinde geçerlidir. Bir karakter temsili belirler (@cor:pewe-characters).
:::

Bundan sonra, bütün $z \in U(1)^n$ için, @prop:wint-schur önermesinin 2. maddesi $c = z_n$ ile şunu verir:
$$ \chi_\lambda(z_1, \dots, z_n) = \sum_\mu z_n^{|\lambda| - |\mu|}\,\chi_\mu(z_1, \dots, z_{n-1}) . $$ {#eq:wint-branch-weight}

Yeniden kısıtlarız: $U(n - 2)$'ye ve böyle sürdürerek, bütün indirgenemez temsillerin birer doğru olduğu $U(1)$'e kadar.

::: definition def:wint-gelfand-tsetlin (Desen)
Üst satırı $\lambda = (\lambda_1, \dots, \lambda_n)$ olan bir **Gelfand-Tsetlin deseni** (Gelfand-Tsetlin pattern), tam sayılardan oluşan, satırlarının uzunlukları $n, n - 1, \dots, 1$ ve ilk satırı $\lambda$ olan, komşu herhangi iki satırı @eq:wint-interlace koşulunu sağlayan bir üçgendir.
:::

::: lean def:wint-gelfand-tsetlin
:::

Demek ki $V(\lambda)$'nın boyutu, üst satırı $\lambda$ olan desenlerin sayısıdır. @eq:wint-branch-weight gereğince satırları $r_n = \lambda, r_{n-1}, \dots, r_1$ olan desen, ağırlığı $\mu$ olan bir vektöre aittir; burada
$$ \mu_k = |r_k| - |r_{k-1}| , \qquad |r_0| = 0 . $$ {#eq:wint-pattern-weight}
Demek ki $\mu$'nün katlılığı, ağırlığı bu olan desenlerin sayısıdır. @thm:wint-branching içindeki $V(\mu)$'lerin herhangi ikisi birbirinden farklıdır. Demek ki $U(1) \subset \dots \subset U(n)$ zinciri doğruları belirler ve $V(\lambda)$'nın, her desen için bir vektörü olan, çarpanlar farkıyla biricik bir ortogonal tabanı vardır.

::: example ex:wint-patterns (Boyutu 8 olan temsil)
$\lambda = (2, 1, 0)$ için ikinci satır olan $(p, q)$, $2 \ge p \ge 1 \ge q \ge 0$'ı sağlar. Bu $V(2, 1)$, $V(2, 0)$, $V(1, 1)$ ve $V(1, 0)$'ı verir ve $8 = 2 + 3 + 1 + 2$'dir (@fig:wint-pattern). $SU(3)$ üzerinde $(1, 1, 1)$ ağırlığı $0$'dır, dolayısıyla bu, @ex:wint-characters örneğindeki boyutu $8$ olan temsildir.
:::

::: figure fig:wint-pattern {fig=g12-wint-pattern width=1.0}
Üst satırı $(2, 1, 0)$ olan sekiz desen, ikinci satıra göre dört grup hâlinde. Gruplar $V(2, 1, 0)$'ın $U(2)$ altındaki parçalarıdır ve boyutları $2$, $3$, $1$ ve $2$'dir. Her desenin altında ağırlığı durur. $(1, 1, 1)$ ağırlığı iki kez geçer.
:::

## Tensör kuvvetlerinin parçaları

$W$ grubu $\theta_1, \dots, \theta_n$'yi permüte eder, dolayısıyla
$$ (e^{\theta_1} + \dots + e^{\theta_n})\,A_{\lambda + \rho} = \sum_{w, j} \det(w)\,e^{w(\lambda + \rho) + w\theta_j} = \sum_{j=1}^n A_{\lambda + \theta_j + \rho} . $$ {#eq:wint-add-box}
$\lambda + \theta_j$ baskın değilse $\lambda_{j-1} = \lambda_j$'dir. Bu durumda bir transpozisyon $\lambda + \theta_j + \rho$'yu sabit bırakır ve terim $0$'dır. Demek ki
$$ V(\lambda) \otimes \mathbb{C}^n \cong \bigoplus_j V(\lambda + \theta_j) , \qquad \text{şu koşulu sağlayan bütün } j \text{ üzerinden: } \lambda + \theta_j \text{ baskın} . $$ {#eq:wint-pieri}
$\lambda = 0$ ile başlayın ve bunu $k$ kez yineleyin. $V(\lambda)$'nın $(\mathbb{C}^n)^{\otimes k}$'deki katlılığı, $0$'dan $\lambda$'ya, her adımda bir bileşene $1$ ekleyen ve yalnızca baskın ağırlıklardan geçen yolların $f^\lambda$ sayısıdır. @eq:wint-squares gereğince
$$ M_k(n) = \sum_{|\lambda| = k, \, \lambda_n \ge 0} (f^\lambda)^2 . $$ {#eq:wint-paths}
$n = 3$ ve $k = 4$ için $f^\lambda$ sayıları, $\lambda = (4, 0, 0)$, $(3, 1, 0)$, $(2, 2, 0)$ ve $(2, 1, 1)$ için sırasıyla $1$, $3$, $2$ ve $3$'tür. Demek ki $M_4(3) = 1 + 9 + 4 + 9 = 23$'tür. Ortalamaların saydığı şey budur.

::: check chk:wint-unitary
1. $U(3)$'ün $V(1, 0, -1)$ temsilini $U(2)$'ye kısıtlayın. @fig:wint-pattern ile karşılaştırın.
2. Kaç desenin üst satırı $(1, 1, 0, 0)$'dır? Bu, $U(4)$'ün hangi temsilidir?
3. $M_3(2)$'yi @eq:wint-paths eşitliğinden bulun.
:::
