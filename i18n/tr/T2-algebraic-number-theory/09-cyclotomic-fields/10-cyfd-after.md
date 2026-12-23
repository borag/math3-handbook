---
title: "Kummer'den sonra"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/10-cyfd-after.md
source_hash: "a7d3b20e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kummer'in çalışması, sonraki matematikçilerin daha güçlü araçlarla yanıtladığı sorular bıraktı. Bu son kısım cevaplardan dördünü betimler. Buradaki hiçbir şey ispatlanmaz ve sonraki bölümlerdeki hiçbir şey ona dayanmaz.

## İdeal sınıfları arasında bağıntılar

$\mathfrak{p}$, $\mathbb{Q}(\zeta_n)$'nin $n$'yi içermeyen bir asalı olsun. Kalan sınıfı cisminin mertebesi $n$ olan karakterleri için Jacobi toplamları aynı biçimde tanımlanır. Asal çarpanları yalnızca $\mathfrak{p}$'nin eşlenikleridir. Demek ki her Jacobi toplamı, $\sigma_a(\mathfrak{p})$ eşleniklerinin esas olan bir çarpımını verir. $n = 3$ için bu, @prop:cyfd-jacobi-prime önermesidir. Genel kuralı Stickelberger buldu [@stickelberger1890]. Onu asal bir üs için ifade ediyoruz.

::: theorem thm:cyfd-stickelberger (Stickelberger 1890) {lean="none: the theorem of Stickelberger needs the factorization of Gauss sums in the field of the p-th and q-th roots of unity, which Mathlib does not have"}
$p$ tek sayı olan bir asal ve $\mathfrak{a}$, $\mathbb{Z}[\zeta_p]$'nin sıfırdan farklı bir ideali olsun. $p \nmid b$, $b \geq 2$ olan her $b$ tam sayısı için
$$ \prod_{a=1}^{p-1}\sigma_a^{-1}(\mathfrak{a})^{\left\lfloor \frac{ab}{p} \right\rfloor} $$ {#eq:cyfd-stickelberger}
ideali esastır.
:::

Gauss toplamlarının çarpanlara ayrılışı olan asıl ifadeye **Stickelberger teoremi** (Stickelberger's theorem) denir ve @eq:cyfd-stickelberger onun bir sonucudur. Bu teorem, diskriminantlar üzerine olan @thm:nrmd-stickelberger teoreminden farklıdır. Değeri, sınıf grubu bilinmeden bütün idealler ve bütün $p$'ler için geçerli olmasıdır.

::: example ex:cyfd-stickelberger ($b = 2$ için bağıntı)
$b = 2$ için $\lfloor 2a/p \rfloor$ üssü $a < p/2$ için $0$, $a > p/2$ için $1$'dir. $p = 23$ için $\mathfrak{P}$, $2$'nin üstündeki bir asal olsun. Ayrışma grubu, $23$ modülündeki karelerin $H$ grubudur. $12, \dots, 22$ sayıları arasında $4$ kare, $12$, $13$, $16$ ve $18$, ve kare olmayan $7$ sayı vardır. Demek ki teorem $\mathfrak{P}^4\bar{\mathfrak{P}}^7$'nin esas olduğunu söyler. $\mathfrak{P}\bar{\mathfrak{P}} = (2)$ olduğundan bu, $\bar{\mathfrak{P}}^3$'ün esas olduğunu söyler. Bu, @prop:cyfd-twenty-three önermesindeki $3$ mertebesidir.
:::

## Hangi sınıf grupları düzensizdir

Kummer ölçütü, bir $B_k$'nin payı $p$'ye bölünüyorsa $p$'nin düzensiz olduğunu söyler. $k$ indisi daha fazla bilgi içerir. $(\mathbb{Z}/p\mathbb{Z})^\times$ Galois grubu, mertebesi $1$ ya da $p$ olan ideal sınıfları üzerinde etki eder. Bu sınıflar grubu $\mathbb{F}_p$ üzerinde bir vektör uzayıdır ve üzerlerinde $\sigma_a$'nın $a^i$ ile çarpma olduğu $C_i$ parçalarına ayrılır. Burada $i$, $p - 1$ modülünde alınır.

::: theorem thm:cyfd-herbrand-ribet (Herbrand 1932, Ribet 1976) {lean="none: the theorem of Herbrand and Ribet needs the Galois representations attached to modular forms, which Mathlib does not have"}
$k$, $2 \leq k \leq p - 3$ olan bir çift sayı olsun. O zaman ancak ve ancak $p$, $B_k$'nin payını bölüyorsa $C_{p-k} \neq 0$ olur.
:::

Herbrand, $C_{p-k} \neq 0$ olmasının bölünebilirliği gerektirdiğini ispatladı [@herbrand1932]. Karşıtını Ribet ispatladı [@ribet1976]. $\mathbb{Q}(\zeta_p)$'nin dallanmamış bir genişlemesini kurmak için modüler formlar kullandı. $p = 37$ için $k = 32$'dir, dolayısıyla mertebesi $37$ olan ve üzerinde $\sigma_a$'nın $a^5$ ile çarpma olarak etki ettiği bir sınıf vardır. Teorem ispatsız ifade edilmiştir.

## Catalan denklemi

$8 = 2^3$ ve $9 = 3^2$ sayıları, farkı $1$ olan kuvvetlerdir. Catalan başka böyle bir çift olmadığı sanısını ortaya attı [@catalan1844].

::: theorem thm:cyfd-mihailescu (Mihailescu 2004) {lean="none: Mathlib does not have the theorem of Mihailescu, which proves the conjecture of Catalan"}
$x^m - y^n = 1$ denkleminin $x, y > 0$ ve $m, n > 1$ tam sayılarındaki biricik çözümü $3^2 - 2^3 = 1$'dir.
:::

İspat, siklotomik cisimlerle yapılan bir çalışmadır [@mihailescu2004]. Fermat denkleminde olduğu gibi çarpanlara ayrılır. Tek sayı olan bir $p$ asalı için $x^p - 1 = y^q$ denklemi $x - \zeta_p^i$ çarpanlarını verir. Yeni fikir, @eq:cyfd-stickelberger gibi bağıntılar kullanmaktır. Bunlar, sınıf grubu üzerine bir varsayım olmadan esas idealler verir, dolayısıyla hiçbir düzenlilik koşulu gerekmez. Teoremi ispatsız ifade ediyoruz.

## Fermat'nın son teoremi

Düzensiz üsler için Kummer'inkine benzer yöntemler teoremi, gittikçe daha çok hesapla, üsleri birbiri ardına ele alarak çözdü. Bundan bütün üsler için bir ispat çıkmadı. Genel ispat, bir parçası Taylor ve Wiles'ın olmak üzere, Wiles'ındır [@wiles1995; @taylorwiles1995]. @eq:cyfd-factor çarpanlara ayrılışını kullanmaz. $p \geq 5$ için bir çözümün, var olamayacak bir eliptik eğri vereceğini gösterir. T4'te ana hatları vardır. Tablo, bu el kitabının teoremin hangi parçasını ispatladığını gösterir.

| Üs | İfade | Buradaki durumu |
|---|---|---|
| $4$ | $xyz \neq 0$ olan çözüm yoktur | T1'de ispatlandı |
| $3$ | $xyz \neq 0$ olan çözüm yoktur | @thm:cyfd-three, ispatlandı |
| düzenli $p$ | $p \nmid xyz$ olan çözüm yoktur | @thm:cyfd-first-case, ispatlandı |
| düzenli $p$ | $xyz \neq 0$ olan çözüm yoktur | @thm:cyfd-regular-flt, ifade edildi |
| her $n \geq 3$ | $xyz \neq 0$ olan çözüm yoktur | ifade edildi |

Siklotomik cisimler teorisi bu ispatla bitmedi. $k = 1, 2, 3, \dots$ için $\mathbb{Q}(\zeta_{p^k})$ cisimlerinin sınıf grupları ortak yasalara uyar ve Washington'ın kitabı bunlara bir giriştir [@washington1997].

::: check chk:cyfd-after
1. $p = 5$ ve $b = 2$ için @thm:cyfd-stickelberger teoremindeki ideali yazın.
2. $p = 3$ ve $b = 2$ için teorem hangi ideale esas der?
3. @thm:cyfd-herbrand-ribet gereğince $p = 157$ için hangi $C_i$ sınıf grupları $0$ değildir?
:::
