---
title: Düzgün tekil noktalar
source: content/N4-ordinary-differential-equations/06-series-solutions/04-frob-regular-singular.md
source_hash: "a1b25497"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir tekil noktada çözümlerin analitik olması gerekmez. @prop:lvar-euler-cauchy önermesindeki $t^2 y'' + a t y' + b y = 0$ Euler-Cauchy denklemi, $t = 0$ noktasında neler olabileceğini gösterir: gerçek ya da karmaşık bir $r$ kuvvetiyle $t^r$ biçimindeki çözümler ve $t^r \ln t$ biçimindeki çözümler. Bu kısım, denklemin bir Euler-Cauchy denklemine yakın olduğu tekil noktaları ayırır ve olası kuvvetleri bulur.

## Düzgün ve düzgün olmayan tekil noktalar

@eq:frob-second-order denklemini $t^2$ ile çarpın. $t p(t)$ ve $t^2 q(t)$, $0$ noktasında analitikse denklemi şöyle yazabiliriz:
$$ t^2 y'' + t \, \tilde p(t) \, y' + \tilde q(t) \, y = 0 , \qquad \tilde p(t) = \sum_m \tilde p_m t^m , \quad \tilde q(t) = \sum_m \tilde q_m t^m , $$ {#eq:frob-regular-form}
Burada $\tilde p = t p$ ve $\tilde q = t^2 q$ analitiktir. Sabit $\tilde p$ ve $\tilde q$ için bu, Euler-Cauchy denklemidir. Genel durumda ise bir Euler-Cauchy denklemine, $0$ yakınında $t$ çarpanı kadar daha küçük olan terimlerin eklenmesiyle elde edilen denklemdir.

::: definition def:frob-regular-singular (Düzgün ve düzgün olmayan tekil noktalar)
$y'' + p(t) y' + q(t) y = 0$ denkleminin bir $t_0$ tekil noktasında $(t - t_0) p(t)$ ve $(t - t_0)^2 q(t)$ fonksiyonları analitikse, $t_0$ noktasına bir **düzgün tekil nokta** (regular singular point) denir. Düzgün olmayan bir tekil noktaya **düzgün olmayan tekil nokta** (irregular singular point) denir.
:::

::: lean def:frob-regular-singular
:::

$t_0 \ne 0$ olan bir düzgün tekil nokta için değişkeni $s = t - t_0$ ile kaydırır ve $s$ cinsinden @eq:frob-regular-form denklemini kullanırız. Bundan sonra nokta $0$'dır ve tilde işaretlerini bırakırız: bundan böyle $p$ ve $q$, @eq:frob-regular-form denkleminin analitik katsayılarını gösterir:
$$ t^2 y'' + t \, p(t) \, y' + q(t) \, y = 0 . $$ {#eq:frob-regular}

::: example ex:frob-singular-kinds (Üç tekil nokta)
1. $t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ denklemi, $p = 1$ ve $q = t^2 - \nu^2$ ile @eq:frob-regular biçimindedir. Yani $0$ bir düzgün tekil noktadır.
2. @eq:frob-legendre Legendre denklemi $t_0 = 1$ noktasında: $1 - t^2$ ile bölününce katsayıları $-2t/(1 - t^2)$ ve $\lambda/(1 - t^2)$ olur. Bu durumda $(t - 1) \cdot \frac{-2t}{1 - t^2} = \frac{2t}{1 + t}$ ve $(t - 1)^2 \cdot \frac{\lambda}{1 - t^2} = -\frac{\lambda (t - 1)}{1 + t}$ fonksiyonları $1$ noktasında analitiktir ve $1$ bir düzgün tekil noktadır. Simetri nedeniyle $-1$ de öyledir.
3. $t^2 y'' + (3t - 1) y' + y = 0$ denkleminde $t p(t) = (3t - 1)/t$ olur ve bu, $0$ noktasında analitik değildir. $0$ noktası düzgün olmayan bir tekil noktadır.
:::

Düzgün olmayan bir tekil noktada bir seri tamamen işe yaramayabilir. Üçüncü denklem için $y = \sum_k a_k t^k$ deneyin. $t^k$ katsayısı $k(k - 1) a_k + 3k a_k - (k + 1) a_{k+1} + a_k$ olur, dolayısıyla $(k + 1) a_{k+1} = (k + 1)^2 a_k$ ve $a_k = k! \, a_0$ bulunur. $\sum_k k! \, t^k$ serisi denklemi terim terim sağlar, ama yalnızca $t = 0$ noktasında yakınsar. Bu tür ıraksak seriler yine de tekil nokta yakınındaki çözümler hakkında bilgi taşır ve N23 onları asimptotik açılımlar olarak ele alır.

## İndis denklemi

@eq:frob-regular için bir kuvvet çarpı bir seri deneriz:
$$ y = t^r \sum_{k \ge 0} a_k t^k , \qquad a_0 \ne 0 , \quad t > 0 . $$ {#eq:frob-ansatz}
$a_k t^{r+k}$ terimi, $t^2 y''$ ifadesine $(r + k)(r + k - 1) a_k t^{r+k}$ ve $t y'$ ifadesine $(r + k) a_k t^{r+k}$ katkısını yapar. $p$ ve $q$ serileriyle çarpın ve $t^{r+k}$ katsayısını toplayın. Şu tanımla
$$ F(r) = r(r - 1) + p_0 r + q_0 $$ {#eq:frob-indicial}
sonuç şudur:
$$ F(r + k) \, a_k + \sum_{j=0}^{k-1} \big( (r + j) \, p_{k-j} + q_{k-j} \big) a_j = 0 , \qquad k \ge 0 . $$ {#eq:frob-frobenius-recurrence}
$k = 0$ için toplam boştur ve $a_0 \ne 0$ olduğundan $F(r) = 0$ olması gerekir.

::: definition def:frob-indicial (İndis denklemi)
$p_0 = p(0)$ ve $q_0 = q(0)$ olmak üzere $F(r) = r(r - 1) + p_0 r + q_0 = 0$ ikinci dereceden denklemine @eq:frob-regular denkleminin $0$ noktasındaki **indis denklemi** (indicial equation) denir. Kökleri, $0$ noktasındaki üslerdir.
:::

::: lean def:frob-indicial
:::

@eq:frob-regular denkleminin indis denklemi, katsayıları $0$ noktasındaki değerlerinde dondurulmuş $t^2 y'' + p_0 t y' + q_0 y = 0$ Euler-Cauchy denkleminin @eq:lvar-indicial denklemidir. Dolayısıyla üsler, @eq:frob-regular denkleminin $0$ yakınında benzediği Euler-Cauchy denkleminin kuvvetlerini verir. Köklerin toplamı $1 - p_0$, çarpımı $q_0$'dır.

Bir $r$ kökü için @eq:frob-frobenius-recurrence bağıntısı, $F(r + k) \ne 0$ olduğu sürece $a_k$ değerini $a_0, \dots, a_{k-1}$ değerlerinden belirler. Bir $k \ge 1$ için $r + k$ öbür kök olursa, yani iki kök pozitif bir tam sayı kadar farklıysa bağıntı bozulur. Bu, $r_1$ ve $r_2$ kökleri için üç duruma götürür; kökler gerçekse $r_1 \ge r_2$ alınır:

1. $r_1 - r_2$ bir tam sayı değildir. Her iki kök de bir seri verir.
2. $r_1 = r_2$. Yalnızca bir kök vardır ve ikinci çözümün başka bir biçimde olması gerekir.
3. $r_1 - r_2 = N$ pozitif bir tam sayıdır. $r_1$ kökü bir seri verir. $r_2$ için $k = N$ adımında $F(r_2 + N) = 0$ olur ve bağıntı, yalnızca içindeki toplam sıfırsa $a_N$ için çözülebilir.

@fig:frob-indicial, $F(r) = r^2 - \nu^2$ olan, @ex:frob-singular-kinds örneğindeki denklemin üç durumunu gösterir.

::: figure fig:frob-indicial {fig=n4-frob-indicial width=1.0}
$t^2 y'' + t y' + (t^2 - \nu^2) y = 0$ denkleminin $F(r) = r^2 - \nu^2$ indis polinomu. Kökler daire içine alınmıştır; $r_2 + k$, $k = 0, 1, 2, 3$ noktaları nokta olarak işaretlenmiştir ve alt kök $r_2 = -\nu$ ile kurulan bağıntı bu noktalardaki $F$ değerlerine böler. Solda $\nu = \frac13$: $k \ge 1$ olan hiçbir $r_2 + k$ noktası bir köke denk gelmez. Ortada $\nu = 0$: iki kök çakışır. Sağda $\nu = 1$: $r_2 + 2$ noktası üst köktür ve orada $F = 0$ olur.
:::

## Karmaşık üsler

$F$ fonksiyonunun kökleri karmaşık olabilir; örneğin $F(r) = r^2 + 1$ olan $t^2 y'' + t y' + y = 0$ Euler-Cauchy denkleminde olduğu gibi. $t > 0$ için $t^r = e^{r \ln t}$ tanımlarız ve @eq:frob-frobenius-recurrence hesabı karmaşık $r$ ve karmaşık $a_k$ için de geçerlidir. Katsayılar gerçekse bir çözümün eşleniği de bir çözümdür, dolayısıyla $t^r \sum a_k t^k$ çözümünün gerçek ve sanal kısımları gerçek çözümlerdir. $\alpha \pm i\beta$ karmaşık kökleri $2i\beta$ kadar farklıdır ve bu bir tam sayı değildir, bu yüzden birinci durumdadırlar. Bölümün geri kalanında kökler gerçektir.

::: check chk:frob-regular-singular
1. $t^3 y'' + y = 0$ ve $t^2 (1 - t) y'' + t y' - y = 0$ denklemlerinin tekil noktalarını sınıflandırın.
2. $t^2 y'' + 3 t y' + (1 + t) y = 0$ denkleminin $0$ noktasındaki indis denklemini ve üslerini bulun.
3. Adi bir noktadaki bir denklemin üslerinin, @eq:frob-regular biçiminde yazıldığında $0$ ve $1$ olduğunu gösterin.
:::
