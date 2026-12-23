---
title: Rezidü teoremi
source: content/N5-complex-analysis/06-residues/02-res-theorem.md
source_hash: "0e54b035"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Cauchy teoreminin genel biçimi (@thm:cint-general), bir holomorf fonksiyonun bir döngü boyunca integralinin, döngü bölgenin dışındaki hiçbir noktanın etrafında dolanmıyorsa $0$ olduğunu söyler. Fonksiyonun bölgede yalıtılmış tekil noktaları varsa her tekil nokta, döngünün o nokta etrafındaki indisiyle sayılarak kendi rezidüsünü ekler.

## Teorem

::: theorem thm:res-residue-theorem (Rezidü teoremi) {lean="none: Mathlib has no residue theorem for cycles"}
$U \subseteq \mathbb{C}$ açık olsun, $S = \{a_1, \dots, a_k\}$ kümesi $U$'nun sonlu bir alt kümesi olsun ve $f$ fonksiyonu $U \setminus S$ üzerinde holomorf olsun. $\Gamma$, $U \setminus S$ içinde bir döngü olsun ve her $w \notin U$ için $n(\Gamma, w) = 0$ olsun. O zaman
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{j=1}^{k} n(\Gamma, a_j) \operatorname{Res}(f, a_j) . $$ {#eq:res-residue-theorem}
:::

::: proof
$P_j(z) = \sum_{n \ge 1} c^{(j)}_{-n} (z - a_j)^{-n}$, $f$'nin $a_j$ noktasındaki esas kısmı olsun (@def:laur-principal-part). Bu, $\frac{1}{z - a_j}$ cinsinden bir kuvvet serisidir ve her $z \ne a_j$ için yakınsar. Yani $P_j$ fonksiyonu $\mathbb{C} \setminus \{a_j\}$ üzerinde holomorftur ve seri, $\delta > 0$ olmak üzere her $|z - a_j| \ge \delta$ kümesinde düzgün yakınsar.

$U \setminus S$ üzerinde $g = f - P_1 - \dots - P_k$ olsun. $a_j$ yakınında $f - P_j$ farkı, $f$'nin Laurent serisinin kuvvet serisi kısmıdır ve diğer $P_i$ fonksiyonları $a_j$ noktasında holomorftur. Bu yüzden $g$, her $a_j$ yakınında sınırlıdır ve Riemann'ın kaldırılabilir tekil nokta teoremiyle (@thm:laur-riemann-removable) $U$ üzerinde holomorf bir fonksiyona genişler. @thm:cint-general gereğince $\oint_\Gamma g \, dz = 0$ olur.

Geriye her $P_j$'nin integralini almak kalır. $\Gamma^*$ izi kompakttır ve $a_j$ noktasını içermez, bu yüzden bir $|z - a_j| \ge \delta$ kümesinde yer alır. Serinin integralini terim terim alabiliriz (@prop:cint-uniform-limit). $n \ge 2$ için $(z - a_j)^{-n}$ fonksiyonunun $\mathbb{C} \setminus \{a_j\}$ üzerinde $\frac{(z - a_j)^{1-n}}{1 - n}$ ilkeli vardır ve her kapalı eğri boyunca integrali $0$'dır (@thm:cint-primitive-integral). $n = 1$ için integral, @def:cint-index gereğince $2\pi i \, n(\Gamma, a_j)$ olur. Böylece $\oint_\Gamma P_j \, dz = 2\pi i \, n(\Gamma, a_j) \, c^{(j)}_{-1}$ olur ve $j$ üzerinden toplam @eq:res-residue-theorem eşitliğini verir.
:::

@thm:res-residue-theorem teoremine **rezidü teoremi** (residue theorem) deriz. Çoğu kullanımda $\Gamma$ bir çember, bir dikdörtgenin sınırı ya da $\bar D \subseteq U$ olan sınırlı bir $D$ bölgesinin etrafında saat yönünün tersine bir kez dolanan başka bir kapalı eğridir. O zaman $a \in D$ için $n(\Gamma, a) = 1$, $a \notin \bar D$ için $0$ olur ve @eq:res-residue-theorem şu hâli alır:
$$ \oint_\Gamma f(z) \, dz = 2\pi i \sum_{a_j \in D} \operatorname{Res}(f, a_j) . $$ {#eq:res-inside}

::: example ex:res-three-poles (İçte iki kutup, dışta bir kutup)
$f(z) = \frac{1}{z(z - 1)(z - 3)}$ ve $\Gamma = C(0, 2)$ olsun. $0$ ve $1$ kutupları içeridedir, $3$ ise dışarıdadır. @eq:res-simple-pole gereğince $\operatorname{Res}(f, 0) = \frac{1}{(-1)(-3)} = \frac13$ ve $\operatorname{Res}(f, 1) = \frac{1}{1 \cdot (-2)} = -\frac12$ bulunur. Böylece $\oint_{C(0, 2)} f \, dz = 2\pi i \big( \frac13 - \frac12 \big) = -\frac{\pi i}{3}$ olur.
:::

Bölüm 4'teki integral formülü özel bir durumdur. $f$ fonksiyonu $U$ üzerinde holomorfsa ve $w \in U \setminus \Gamma^*$ ise $\frac{f(z)}{z - w}$ fonksiyonunun $w$ noktasında en çok basit bir kutbu vardır ve rezidüsü $f(w)$'dir. @eq:res-residue-theorem de $n(\Gamma, w) f(w) = \frac{1}{2\pi i} \oint_\Gamma \frac{f(z)}{z - w} \, dz$ verir. Bu, @thm:cif-general-formula içindeki formüldür. Yukarıdaki ispat bu formülü değil Bölüm 3'ü kullandı, bu yüzden iki sonuç birbirine bağlı değildir. @exr:res-prove-residue-theorem küçük çemberlerle ikinci bir ispat verir.

## Küre üzerinde rezidüler

::: theorem thm:res-sphere-sum (Bütün rezidülerin toplamı) {lean="none: rests on thm:res-residue-theorem"}
$f$ fonksiyonu, $a_1, \dots, a_k$ noktaları dışında $\mathbb{C}$ üzerinde holomorf olsun. O zaman
$$ \sum_{j=1}^{k} \operatorname{Res}(f, a_j) + \operatorname{Res}(f, \infty) = 0 . $$ {#eq:res-sphere-sum}
:::

::: proof
$\rho > \max_j |a_j|$ alın. $C(0, \rho)$ çemberinin her $a_j$ etrafındaki indisi $1$'dir ve $U = \mathbb{C}$ kümesinin dışında nokta yoktur. @thm:res-residue-theorem gereğince $\oint_{C(0, \rho)} f \, dz = 2\pi i \sum_j \operatorname{Res}(f, a_j)$ olur. @eq:res-residue-infinity gereğince aynı integral $-2\pi i \operatorname{Res}(f, \infty)$'a eşittir.
:::

Bölüm 1'deki genişletilmiş düzlemde $\infty$ fazladan bir noktadır ve teorem, bütün rezidülerin toplamının $0$ olduğunu söyler. $\deg Q \ge \deg P + 2$ olan bir $P/Q$ rasyonel fonksiyonunun $\infty$ noktasındaki rezidüsü $0$'dır, bu yüzden sonlu kutuplarındaki rezidülerin toplamı $0$'dır. $\frac{1}{1 + z^4}$ için bu, $-\frac14 (a_0 + a_1 + a_2 + a_3) = 0$ olur, çünkü $z^4 + 1$ polinomunun dört kökünün toplamı $0$'dır.

Teorem ayrıca birçok rezidüyü tek bir rezidüyle değiştirir. Şu integrali ele alın:
$$ \oint_{C(0, 2)} \frac{dz}{(z^5 - 1)(z - 3)} . $$
Beş birim kök çemberin içindedir, $3$ ise dışındadır. Paydanın derecesi $6$'dır, bu yüzden $\infty$ noktasındaki rezidü $0$'dır. @eq:res-sphere-sum gereğince içerideki beş rezidünün toplamı $-\operatorname{Res}(f, 3) = -\frac{1}{3^5 - 1} = -\frac{1}{242}$ olur ve integral $-\frac{2\pi i}{242} = -\frac{\pi i}{121}$ bulunur.

Rezidüler basit kesirleri de verir. $R = \frac{P}{Q}$ ve $\deg P < \deg Q$ olsun, $Q$'nun $a_1, \dots, a_n$ sıfırları da basit olsun. $a_j$ yakınında $R(z) - \frac{\operatorname{Res}(R, a_j)}{z - a_j}$ fonksiyonu, @prop:res-simple-pole gereğince sınırlıdır. Bu yüzden
$$ D(z) = R(z) - \sum_{j=1}^{n} \frac{\operatorname{Res}(R, a_j)}{z - a_j} $$
rasyonel fonksiyonunun kutbu yoktur ve bir polinomdur. $z \to \infty$ iken $0$'a yakınsar, dolayısıyla $D = 0$ olur. Bu, şu formülü ispatlar:
$$ \frac{P(z)}{Q(z)} = \sum_{j=1}^{n} \frac{P(a_j)}{Q'(a_j)} \cdot \frac{1}{z - a_j} , $$ {#eq:res-partial-fractions}
Bu, N1'deki basit kesirlerin (@thm:partial-fractions) karmaşık biçimidir. Her katsayı tek bir değer hesabıyla bulunur ve çözülecek bir doğrusal denklem sistemi yoktur.

::: example ex:res-partial-fractions (İki ayrıştırma)
$\frac{1}{z^2 - 1}$ için $a = \pm 1$ noktalarındaki $\frac{1}{2a}$ değerleri şunu verir:
$$ \frac{1}{z^2 - 1} = \frac12 \cdot \frac{1}{z - 1} - \frac12 \cdot \frac{1}{z + 1} . $$
$\frac{1}{1 + z^4}$ için @ex:res-quartic içindeki rezidüler $\frac{1}{1 + z^4} = -\frac14 \sum_{k=0}^{3} \frac{a_k}{z - a_k}$ verir; burada $a_k = e^{i\pi(2k+1)/4}$'tür. $a_k$ ve $\bar a_k$ terimlerini toplarsak N1'deki, ikinci dereceden iki çarpanlı gerçek ayrıştırmayı elde ederiz.
:::

::: check chk:res-theorem
1. $\oint_{C(0, 2)} \frac{dz}{z^2 + 1}$ integralini hesaplayın.
2. $\oint_{C(0, 1)} \frac{dz}{\sin z}$ integralini hesaplayın.
3. $\operatorname{Res}(\frac{z^2}{z^3 + 1}, \infty)$ değerini bulun ve bundan $\frac{z^2}{z^3 + 1}$ fonksiyonunun üç kutbundaki rezidülerin toplamını bulun.
:::
