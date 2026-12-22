---
title: İntegral formülü
source: content/N5-complex-analysis/04-integral-formula/01-cif-formula.md
source_hash: "1c2da256"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3'teki Cauchy teoremi, bir diskte holomorf bir fonksiyonun kapalı bir eğri boyunca integralinin $0$ olduğunu söyler. Aynı teorem bir bölüme uygulanınca çok daha fazlasını verir: fonksiyonun bir çemberin içindeki değerleri, çember üzerindeki değerleriyle belirlenir. Bu bölümün bütün sonuçları bu formülden çıkar.

## Disk üzerinde formül

İlk adım, açık kümeler hakkında bir olgudur. $U$ açıksa ve $\bar D(a, r)$ kapalı diski $U$ içinde yer alıyorsa, $R > r$ olmak üzere biraz daha büyük bir $D(a, R)$ açık diski de $U$ içinde yer alır. Kapalı disk kompakttır, $U$'nun tümleyeni kapalıdır ve kompakt bir küme ile ondan ayrık kapalı bir küme arasındaki uzaklık pozitiftir (@cor:mcont-nearest-point). Bu uzaklık $\delta$ ise $R < r + \delta$ olan her $R$ işe yarar.

::: theorem thm:cif-integral-formula (Cauchy integral formülü)
$U$ açık olsun, $f$ fonksiyonu $U$ üzerinde holomorf olsun ve $\bar D(a, r) \subseteq U$ olsun. O zaman $|z - a| < r$ olan her $z$ için
$$ f(z) = \frac{1}{2\pi i} \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta . $$ {#eq:cif-formula}
:::

::: proof
$D(a, R) \subseteq U$ olacak şekilde $R > r$ seçin ve $|z - a| < r$ olan bir $z$ sabitleyin. $D(a, R)$ üzerinde $g$ fonksiyonunu şöyle tanımlayın:
$$ g(\zeta) = \frac{f(\zeta) - f(z)}{\zeta - z} \quad (\zeta \neq z), \qquad g(z) = f'(z) . $$
$g$ fonksiyonu @prop:hol-rules gereğince $D(a, R) \setminus \{z\}$ üzerinde holomorftur ve $f$ orada karmaşık türevlenebilir olduğu için $z$ noktasında süreklidir. @thm:cint-cauchy-disc, tek istisna noktası $p = z$ ile uygulanınca, $g$'nin $C(a, r)$ boyunca integrali $0$ olur. Dolayısıyla şunu buluruz:
$$ \oint_{C(a, r)} \frac{f(\zeta)}{\zeta - z} \, d\zeta = f(z) \oint_{C(a, r)} \frac{d\zeta}{\zeta - z} = 2\pi i \, n\big(C(a, r), z\big) f(z) . $$
$n(C(a, r), z)$ indisi, bağlantılı olan ve çemberi kesmeyen $D(a, r)$ diski üzerinde sabittir (@thm:cint-index-integer). Merkezde, @prop:cint-circle-powers gereğince $1$'dir. O hâlde $z$ noktasında da $1$'dir ve formül çıkar.
:::

::: lean thm:cif-integral-formula
:::

@eq:cif-formula formülüne **Cauchy integral formülü** (Cauchy's integral formula) denir. Bu, gerçek fonksiyonlarda karşılığı olmayan bir ifadedir. Bir aralıkta türevlenebilir bir fonksiyon iki uçtaki değerleriyle belirlenmez, ama bir diskte holomorf bir fonksiyon sınır çemberi üzerindeki değerleriyle belirlenir. Formülün çember üzerindeki değerlere verdiği ağırlıklar, @fig:cif-opening içindeki $1/|\zeta - z|$ modülleridir.

Kapalı diskin dışındaki bir $z$ noktası için aynı integral $0$'dır. O zaman $\zeta \mapsto f(\zeta)/(\zeta - z)$ fonksiyonu, $R' = \min(R, |z - a|) > r$ olmak üzere $D(a, R')$ diski üzerinde holomorftur ve @thm:cint-cauchy-disc uygulanır. Çemberin kendisi üzerinde integral genel olarak yoktur.

::: example ex:cif-integrals (Formülle integraller)
Formül integralleri değerlere dönüştürür. $|\zeta| = 2$ çemberi ve $1$ noktası için
$$ \oint_{|\zeta| = 2} \frac{e^\zeta}{\zeta - 1} \, d\zeta = 2\pi i \, e . $$
$\oint_{|\zeta| = 2} \frac{d\zeta}{\zeta^2 + 1}$ için $\frac{1}{\zeta^2 + 1} = \frac{1}{2i} \big( \frac{1}{\zeta - i} - \frac{1}{\zeta + i} \big)$ yazın. $f = 1$ ile formül her terim için $2\pi i$ verir, dolayısıyla integral $0$'dır. $|\zeta| = 1$ çemberi için $\frac{1}{\zeta + i}$ çarpanı sorun çıkarmaz, ama $\frac{1}{\zeta - i}$ çarpanının kutbu çember üzerindedir ve integral yoktur.
:::

::: pitfall
Formül yalnızca açık diskin değil, kapalı diskin $U$ içinde olmasını ister. $f(z) = 1/(1 - z)$ fonksiyonu $\mathbb{D}$ üzerinde holomorftur, ama $C(0, 1)$ çemberi üzerinde $1$ noktasında tanımlı bile değildir. $r < 1$ olan bir $C(0, r)$ çemberi alın ve $r$'yi ancak formül uygulandıktan sonra büyütün.
:::

## Ortalama değer

Merkezde, yani $z = a$ için, $\zeta = a + re^{it}$ parametrizasyonu $d\zeta = i r e^{it} \, dt = i(\zeta - a) \, dt$ verir. $\zeta - a$ çarpanı sadeleşir ve formül bir ortalamaya dönüşür.

::: proposition prop:cif-mean-value (Ortalama değer özelliği)
$f$ fonksiyonu, $\bar D(a, r)$ kapalı diskini içeren bir açık küme üzerinde holomorf olsun. O zaman
$$ f(a) = \frac{1}{2\pi} \int_0^{2\pi} f(a + re^{it}) \, dt . $$ {#eq:cif-mean-value}
Aynısı $f$'nin gerçek kısmı $u$ ve sanal kısmı $v$ için de geçerlidir.
:::

::: proof
@eq:cif-formula formülünde $z = a$ koyun ve $d\zeta = i(\zeta - a) \, dt$ eşitliğini kullanın. Bir integralin gerçek ve sanal kısımları, gerçek ve sanal kısımların integralleridir.
:::

::: lean prop:cif-mean-value
:::

Demek ki bir çemberin merkezindeki değer, çember üzerindeki değerlerin ortalamasıdır. @fig:cif-mean-value, $e^z$ fonksiyonunun birim çember üzerindeki on iki değerini gösteriyor. Bunların ortalaması @eq:cif-mean-value için bir yamuk toplamıdır ve $e^0 = 1$ ile sekiz basamağa kadar uyuşur. Bu kadar az noktanın neden bu kadar çok basamak verdiğini @sec:cif-computing açıklar.

::: figure fig:cif-mean-value {fig=n5-cif-mean-value width=1}
(a) Birim çember üzerinde eşit aralıklı on iki nokta: $z_k = e^{2\pi i k/12}$. (b) Çemberin $e^z$ altındaki görüntüsü ve on iki değer $e^{z_k}$. Bunların ortalaması $1 + 1/12! + 1/24! + \dots$ olup $e^0 = 1$ değerinden yaklaşık $2 \cdot 10^{-9}$ kadar farklıdır.
:::

Gerçek kısım için @eq:cif-mean-value, $u(a)$ değerinin, tanım bölgesi içinde $a$ merkezli her çember üzerindeki $u$ ortalaması olduğunu söyler. Bölüm 8 bu özelliği bütün harmonik fonksiyonlar için inceler. Bu özelliğin burada da ilk bir sonucu vardır. Bir gerçek kısım, $U$'nun bir noktasında kesin maksimuma sahip olamaz, çünkü o zaman küçük bir çember üzerindeki ortalama merkezdeki değerden küçük olurdu.

::: check chk:cif-formula
1. $\oint_{|\zeta| = 3} \frac{\cos \zeta}{\zeta - \pi} \, d\zeta$ ve $\oint_{|\zeta| = 3} \frac{\zeta^2}{\zeta - 4} \, d\zeta$ integrallerini hesaplayın.
2. $f$ tam fonksiyon olsun ve her $t$ için $f(e^{it}) = e^{2it}$ olsun. $f(0)$ ve $f(1/2)$ değerlerini bulun.
3. $\frac{1}{2\pi} \int_0^{2\pi} \cos(\cos t) \cosh(\sin t) \, dt = 1$ olduğunu gösterin. $f(z) = \cos z$ kullanın.
:::
