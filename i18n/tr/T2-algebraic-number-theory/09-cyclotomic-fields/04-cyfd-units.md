---
title: "Birimler"
source: content/T2-algebraic-number-theory/09-cyclotomic-fields/04-cyfd-units.md
source_hash: "e44e236d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bundan sonra $p$ tek sayı olan bir asaldır, $\zeta = \zeta_p$ ve $\lambda = 1 - \zeta$'dır. 1847 ispatı, $\mathbb{Z}[\zeta]$'nın birimleri hakkında bilgi gerektirir. Bu kısımda önce birçok birim yazıyoruz. Sonra her birimin, $\zeta$'nın bir kuvveti ile gerçek bir sayının çarpımı olduğunu ispatlıyoruz.

## Yazılabilen birimler

$p \nmid a$ için $(1 - \zeta^a)/(1 - \zeta)$ oranı @eq:cyfd-ratio gereğince bir birimdir ve aynı formül gereğince $p \nmid ab$ için $(1 - \zeta^a)/(1 - \zeta^b)$ oranı bir birimdir. $a = 2$ ve $b = 1$ için bu, $1 + \zeta$'dır.

::: definition def:cyfd-cyclotomic-unit (Siklotomik birim)
$\pm\zeta^k$ sayılarının ve $p \nmid a$ olan $(1 - \zeta^a)/(1 - \zeta)$ sayılarının ve bunların terslerinin bir çarpımına, $\mathbb{Q}(\zeta_p)$'de bir **siklotomik birim** (cyclotomic unit) denir.
:::

::: lean def:cyfd-cyclotomic-unit
:::

::: example ex:cyfd-units-five ($p = 5$ için birimler)
$\gamma = \frac{1 + \sqrt5}{2}$ olsun. $1 + e^{it} = 2\cos\frac t2 \, e^{it/2}$'dir. $t = \frac{2\pi}{5}$ ve $2\cos\frac{\pi}{5} = \gamma$ ile $1 + \zeta_5 = \gamma e^{i\pi/5}$ elde ederiz. Ayrıca $e^{i\pi/5} = -e^{6\pi i/5} = -\zeta_5^3$'tür. Demek ki şu geçerlidir:
$$ 1 + \zeta_5 = -\zeta_5^3 \, \gamma . $$ {#eq:cyfd-one-plus-zeta}
$1 + \zeta_5$ birimi, bir birim kök ile $\gamma$ gerçek biriminin çarpımıdır. $\gamma$'nın kuvvetlerinin hepsi birbirinden farklıdır, dolayısıyla $\mathbb{Z}[\zeta_5]$'in sonsuz sayıda birimi vardır. $\zeta_5$ için başka bir ilkel beşinci birim kök seçersek $\gamma$, eşleniği olan $\frac{1 - \sqrt5}{2}$'ye değişebilir.
:::

Tek sayı olan her $p$ için $(1 - \zeta^a)/(1 - \zeta)$ birimini $\zeta$'nın bir kuvvetiyle çarpıp gerçek bir sayı elde edebiliriz. $s$, $2s \equiv 1 - a \pmod p$ olan bir tam sayı olsun. O zaman
$$ \varepsilon_a = \zeta^s \, \frac{1 - \zeta^a}{1 - \zeta} $$ {#eq:cyfd-real-unit}
gerçektir. Gerçekten $\frac{1 - \zeta^{-a}}{1 - \zeta^{-1}} = \zeta^{1-a}\,\frac{1 - \zeta^a}{1 - \zeta}$'dır, dolayısıyla $\bar\varepsilon_a = \zeta^{-s + 1 - a}\,\frac{1 - \zeta^a}{1 - \zeta} = \varepsilon_a$ olur. İşaret farkıyla $\varepsilon_a$, $\sin\frac{\pi a}{p}/\sin\frac{\pi}{p}$'dir.

## Kummer lemması

Şimdi $u$ herhangi bir birim olsun. Bir siklotomik birimden uzak olabilir, ama $u/\bar u$ oranı her zaman birim çemberin üzerindedir ve bütün eşlenikleri de oradadır. İspatın fikri budur ve @fig:cyfd-units bir örnek gösterir.

::: lemma lem:cyfd-kummer-units (Birimler üzerine Kummer lemması) {lean="none: the lemma of Kummer on units needs the real subfield and an argument of Kronecker on conjugates, a long proof that Mathlib does not have"}
$u$, $\mathbb{Z}[\zeta]$'nın bir birimi olsun. O zaman bir $k$ tam sayısı için $u/\bar u = \zeta^k$ olur. $u = \zeta^r\varepsilon$ olacak biçimde bir $r$ tam sayısı ve $\mathbb{Z}[\zeta]$'nın gerçek bir $\varepsilon$ birimi vardır.
:::

::: proof
Karmaşık eşlenik alma, $\sigma_{-1}$ otomorfizmasıdır. Demek ki $\bar u$, $\mathbb{Z}[\zeta]$'nın bir birimidir ve $v = u/\bar u$ bir tam sayıdır. Galois grubu değişmelidir, dolayısıyla her $\sigma_a$ için $\sigma_a(\bar u) = \overline{\sigma_a(u)}$ olur. Dolayısıyla $\sigma_a(v)$, karmaşık bir sayının kendi eşleniğine bölünmüş hâlidir ve mutlak değeri $1$'dir. Kronecker teoremi (@thm:nfld-kronecker) gereğince $v$ bir birim köktür. $\mathbb{Q}(\zeta)$'daki birim kökler $\pm\zeta^k$ sayılarıdır (@ex:nfld-cyclotomic-w). Demek ki $u = \zeta^k\bar u$ ya da $u = -\zeta^k\bar u$ olur.

İkinci durumu dışlıyoruz. $a_i$ tam sayılarıyla $u = \sum a_i\zeta^i$ yazın. $\zeta \equiv 1 \pmod\lambda$ olduğundan $u$ da $\bar u = \sum a_i\zeta^{-i}$ de $\lambda$ modülünde $\sum a_i$'ye denktir. Demek ki $u \equiv \bar u \pmod\lambda$ olur. $u = -\zeta^k\bar u$ ise $u \equiv -\bar u \equiv -u$ olur ve $\lambda$, $2u$'yu böler. O zaman $\lambda$, $2$'yi böler ve $\operatorname{N}(\lambda) = p$, $\operatorname{N}(2) = 2^{p-1}$'i böler. Bu, tek sayı olan $p$ için yanlıştır.

Demek ki $u = \zeta^k\bar u$ olur. $p$ tek sayı olduğundan $2r \equiv k \pmod p$ olan bir $r$ vardır. $\varepsilon = \zeta^{-r}u$ koyun. O zaman $\bar\varepsilon = \zeta^r\bar u = \zeta^{r-k}u = \zeta^{-r}u = \varepsilon$ olur.
:::

Buna **birimler üzerine Kummer lemması** (Kummer's lemma on units) denir. Benzer bir adı olan ikinci bir ifade vardır; o, bir birimin ne zaman bir $p$-inci kuvvet olduğunu söyler. Onu, ikinci durumun ona gerek duyduğu Kısım 8'de ifade ediyoruz.

::: figure fig:cyfd-units {fig=t2-cyfd-units width=0.95}
$\mathbb{Z}[\zeta_5]$'in $u = 1 + \zeta - \zeta^3$ birimi ve $\sigma_2(u)$ görüntüsü, karmaşık eşlenikleriyle birlikte. $u/\bar u$ oranı $\zeta$'dır, bunun $\sigma_2(u)/\sigma_2(\bar u)$ görüntüsü ise $\zeta^2$'dir. İkisi de birim çemberin üzerindedir.
:::

Birim olmayan bir sayının bu özelliği olmayabilir. $x = 2 + \zeta_5$ için $x/\bar x$ oranının mutlak değeri $1$'dir, ama bir tam sayı değildir, çünkü $x$ ile $\bar x$, normu $11$ olan farklı asallar üretir.

::: remark rem:cyfd-hypothesis (Varsayımların kullanıldığı yerler)
$\mathbb{Z}[i]$'de işareti dışlayan adım işlemez, çünkü $1 - i$ asalı $2$'yi böler. Bileşik $n$ için sonuç da geçersiz olabilir. $u = 1 - \zeta_{15}$ sayısı $u/\bar u = -\zeta_{15}$ olan bir birimdir ve bu, cismin bir birim kökünün karesi değildir. İspat, karmaşık eşlenik almanın bütün otomorfizmalarla değişmeli olduğunu da kullanır. $\mathbb{Q}(\sqrt[3]{2}, \zeta_3)$ cisminde bu yanlıştır ve orada bir $u$ biriminin, birim kök olmayan bir $u/\bar u$ oranı olabilir.
:::

## Gerçek alt cisim

$\mathbb{Q}(\zeta)$'nın gerçek elemanları, derecesi $\frac{p-1}{2}$ olan $K^+ = \mathbb{Q}(\zeta + \zeta^{-1})$ cismini oluşturur. Lemma, $\mathbb{Z}[\zeta]$'nın birimlerinin, $\zeta$'nın bir kuvveti ile $K^+$'nın bir biriminin çarpımları olduğunu söyler. $p = 3$ için gerçek cisim $\mathbb{Q}$'dur ve birimler altı $\pm\zeta_3^j$ sayısıdır.

$p = 5$ için $K^+$ cismi $\mathbb{Q}(\sqrt5)$'tir. $\varepsilon = \frac{a + b\sqrt5}{2} > 1$, $a$ ve $b$ tam sayılarıyla, onun bir birimi olsun. $\varepsilon'$ eşleniği $\pm1/\varepsilon$'dur, dolayısıyla $a = \varepsilon + \varepsilon' > 0$ ve $b\sqrt5 = \varepsilon - \varepsilon' > 0$ olur. Dolayısıyla $a, b \geq 1$ ve $\varepsilon \geq \gamma$ olur. Demek ki $\gamma$, $1$'den büyük olan en küçük birimdir. Herhangi bir $\varepsilon > 0$ birimi için $\gamma^k \leq \varepsilon < \gamma^{k+1}$ olan bir $k$ seçin. O zaman $\varepsilon\gamma^{-k}$, $[1, \gamma)$ içinde bir birimdir, dolayısıyla $1$'dir. Demek ki $\mathbb{Z}[\zeta_5]$'in birimleri tam olarak $\pm\zeta_5^j\gamma^k$ sayılarıdır ve hepsi siklotomik birimdir.

::: corollary cor:cyfd-units-integer (Eşlenikle bir denklik) {lean="none: the proof uses the lemma of Kummer on units, which Mathlib does not have"}
$x$ ve $y$ tam sayılar, $\alpha \in \mathbb{Z}[\zeta]$ olsun ve $u$, $x + \zeta y = u\alpha^p$ olan bir birim olsun. O zaman şu koşulu sağlayan bir $k$ tam sayısı vardır:
$$ x + \zeta y \equiv \zeta^k(x + \zeta^{-1}y) \pmod p . $$ {#eq:cyfd-conjugate-congruence}
:::

::: proof
$\alpha = \sum a_i\zeta^i$ yazın. $p$ modülünde $p$-inci kuvvet toplamsaldır, dolayısıyla $\alpha^p \equiv \sum a_i^p\zeta^{ip} = \sum a_i^p$ olur. Bu bir $c$ tam sayısıdır. Demek ki $\bar\alpha^p \equiv c$ de olur. $u = \zeta^k\bar u$ ile $x + \zeta y \equiv \zeta^k\bar u c \equiv \zeta^k\bar u\bar\alpha^p$ elde ederiz ve $\bar u\bar\alpha^p$, $x + \zeta y$'nin eşleniğidir.
:::

@eq:cyfd-conjugate-congruence denkliğinin tam sayı katsayılı dört terimi vardır ve birinci durumdaki çelişki bu olacaktır. $u$ birimi ortadan kalkmıştır. İspat onun hakkında yalnızca tek bir bilgi parçası, $k$ üssünü kullandı.

::: check chk:cyfd-units
1. $\mathbb{Z}[\zeta_7]$'nin $1 + \zeta_7$ birimini, gerçek bir $\varepsilon$ birimi ve $0 \leq r < 7$ ile $\zeta_7^r\varepsilon$ olarak yazın.
2. $1 - \zeta$, $\zeta$'nın bir kuvveti ile gerçek bir sayının çarpımına eşit midir? Bu neden lemma ile çelişmez?
3. $u = \zeta_5 + \zeta_5^2$ için $r$'yi ve gerçek bir $\varepsilon$ birimini bulun.
:::
