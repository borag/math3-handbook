---
title: "Normlu denklemler"
source: content/T2-algebraic-number-theory/07-unit-theorem/08-unth-norm-equations.md
source_hash: "08be3092"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T1, $x^2 - dy^2 = m$'nin çözümlerini sınıflarla betimler: sonlu sayıda çözüm ve bunların her birinin tek bir birimin kuvvetleriyle çarpımları (T1, @prop:pell-general-classes). Sol taraf $x + y\sqrt d$'nin normudur. Bunu artık her sayı cisminin normu için ispatlayabiliriz.

$E_1 = \{ u \in \mathcal{O}_K^{\times} : \operatorname{N}(u) = 1 \}$ olsun. Bu, $\mathcal{O}_K^{\times}$'in, indeksi $1$ ya da $2$ olan bir alt grubudur, çünkü birimlerin normu $1$ ya da $-1$'dir (@prop:nrmd-units). $\operatorname{N}(\alpha) = m$ ve $u \in E_1$ ise $\operatorname{N}(\alpha u) = m$ olur. Demek ki $E_1$ çözümler üzerinde etki eder ve $\alpha E_1$ kümelerine *sınıflar* deriz.

::: proposition prop:unth-norm-equation (Norm denklemlerinin sonlu sayıda sınıfı vardır) {lean="none: the finite number of classes of solutions of a norm equation needs the unit theorem together with the finiteness of the ideals of a given norm, a long proof that Mathlib does not have"}
$m \neq 0$ bir tam sayı olsun. $\operatorname{N}(\alpha) = m$'nin $\alpha \in \mathcal{O}_K$ çözümleri sonlu sayıda $\alpha E_1$ sınıfı oluşturur. $\alpha E_1 \mapsto (\alpha)$ dönüşümü, sınıflardan, $\mathcal{O}_K$'nin normu $\lvert m\rvert$ olan ve normu $m$ olan bir üreteci bulunan ideallerine bir birebir örten dönüşümdür.
:::

::: proof
$\operatorname{N}(\alpha) = m$ ise $(\alpha)$ idealinin normu $\lvert m\rvert$'dir (@prop:idfn-norm-principal) ve $\alpha E_1$'in bütün elemanları onu üretir. Demek ki dönüşüm tanımlıdır ve hedefin seçimi gereğince örtendir. $\operatorname{N}(\alpha) = \operatorname{N}(\beta) = m$ ve $(\alpha) = (\beta)$ ise $u = \beta/\alpha$, normu $m/m = 1$ olan bir birimdir. Demek ki $\beta \in \alpha E_1$ olur ve dönüşüm birebirdir. Yalnızca sonlu sayıda idealin normu $\lvert m\rvert$'dir (@prop:idfn-finite).
:::

@thm:unth-dirichlet gereğince $E_1$ grubu bilinir: $\mu$, normu $1$ olan birim köklerin grubu olmak üzere $\mu \times \mathbb{Z}^r$'dir. $r \geq 1$ için bir norm denkleminin ya hiç çözümü yoktur ya da sonsuz sayıda çözümü vardır. $r = 0$ için sonlu sayıda çözümü vardır.

İspat bir yöntem verir. Normu $\lvert m\rvert$ olan idealleri, $m$'yi bölen asalların çarpanlara ayrılmasından listeleyin. Her ideal için esas olup olmadığına karar verin ve bir $\alpha$ üreteci bulun. $\operatorname{N}(\alpha) = -m$ ise $\alpha$'yı normu $-1$ olan bir birimle çarpın. Böyle bir birim yoksa ideal çözüm vermez.

::: example ex:unth-norm-seven ($x^2 - 2y^2 = 7$ için iki sınıf)
$K = \mathbb{Q}(\sqrt2)$ olsun. Burada $E_1 = \{\pm(3 + 2\sqrt2)^k\}$'dir, çünkü $\varepsilon = 1 + \sqrt2$'nin normu $-1$'dir ve $\varepsilon^2 = 3 + 2\sqrt2$'dir. $7$ asalı parçalanır, dolayısıyla normu $7$ olan iki ideal vardır. Bunlar $(3 + \sqrt2)$ ve $(3 - \sqrt2)$'dir ve her iki üretecin de normu $7$'dir. Buradan iki sınıf vardır (@fig:unth-norm-equation) ve bütün çözümler şunlardır:
$$ x + y\sqrt2 = \pm(3 + \sqrt2)(3 + 2\sqrt2)^k \quad \text{ve} \quad x + y\sqrt2 = \pm(3 - \sqrt2)(3 + 2\sqrt2)^k . $$
T1 iki sınıfı bir penceredeki aramayla buldu (T1, @ex:pell-general-7). Oradaki ikinci temsilci $5 + 3\sqrt2 = (3 - \sqrt2)(3 + 2\sqrt2)$'dir. $x^2 - 2y^2 = -7$ için, normu $-1$ olan $\varepsilon$ ile çarparız. Bu yine iki sınıf verir: $(3 + \sqrt2)\varepsilon = 5 + 4\sqrt2$ ve $(3 - \sqrt2)\varepsilon = 1 + 2\sqrt2$'nin sınıfları.
:::

::: figure fig:unth-norm-equation {fig=t2-unth-norm-equation width=0.78}
$x^2 - 2y^2 = 7$'nin $\lvert x\rvert \leq 14$ olan tam sayı çözümleri. Noktalar $3 + \sqrt2$'nin sınıfına, çemberler $3 - \sqrt2$'nin sınıfına aittir. $3 + 2\sqrt2$ ile çarpma her çözümü, sınıfının bir sonraki çözümüne taşır. $y \mapsto -y$ yansıması sınıfların yerini değiştirir.
:::

Bir kübik cisimde aynı yöntem üç bilinmeyenli denklemler çözer.

::: example ex:unth-norm-cubic ($x^3 + 2y^3 + 4z^3 - 6xyz = m$ denklemi)
@eq:unth-pure-norm gereğince sol taraf, $\theta = \sqrt[3]2$ için $x + y\theta + z\theta^2$'nin normudur ve $\mathcal{O}_K = \mathbb{Z}[\theta]$'dır. Normu $1$ olan birimler $\varepsilon = 1 + \theta + \theta^2$'nin kuvvetleridir, çünkü $\operatorname{N}(-1) = -1$'dir. $m = 5$ için $x^3 - 2$'yi $5$ modülünde çarpanlarına ayırırız. Basit kökü $3$'tür ve başka kökü yoktur. Demek ki normu $5$ olan tek bir ideal vardır. $1 + \theta^2$ elemanının normu $1 + 4 = 5$'tir ve bu eleman onu üretir. Demek ki bütün tam sayı çözümler şununla verilir:
$$ x + y\theta + z\theta^2 = (1 + \theta^2)\varepsilon^k, \qquad k \in \mathbb{Z} . $$
$m = 7$ için çözüm yoktur. $7$ modülündeki küpler $0, 1, -1$'dir, dolayısıyla $x^3 - 2$'nin $7$ modülünde kökü yoktur. O zaman $7$ atıldır ve normu $7$ olan ideal yoktur.
:::

Üç bilinmeyenden birini sabit tutarsak, örneğin $z = 0$ alırsak, soru değişir. O zaman hangi kuvvetlerde $\theta^2$'nin katsayısının $0$ olduğunu sorarız. Bu, @ex:unth-ranks örneğinin 4. maddesindeki güçlüktür.

$\mathbb{Z}[\sqrt5]$ gibi, $\mathcal{O}_K$'den küçük olan halkalar için ne olur? $R$, $K$'nin bir [[order-in-number-field|düzeni]] ve $f = [\mathcal{O}_K : R]$ olsun. O zaman $f\mathcal{O}_K \subseteq R$ olur. Bir $u$ birimi $f\mathcal{O}_K$ modülünde $1$ ise $u$ ve $u^{-1}$, $R$'dedir. Bu birimler, $\mathcal{O}_K^{\times}$'ten sonlu $(\mathcal{O}_K/f\mathcal{O}_K)^{\times}$ grubuna giden bir homomorfizmanın çekirdeğidir. Demek ki $R^{\times}$'in $\mathcal{O}_K^{\times}$'teki indeksi sonludur ve rankı aynı $r$'dir. Her $\alpha E_1$ sınıfı sonlu sayıda $\beta(E_1 \cap R)$ kümesinin birleşimidir ve bu kümelerin her biri ya $R$'nin içindedir ya da $R$'de hiçbir elemanı yoktur. Demek ki $R$'de de çözümler, bu kez $R$'nin normu $1$ olan birimlerine göre, sonlu sayıda sınıf oluşturur. Bu, T1'deki $x^2 - dy^2 = m$'nin sınıflarının sonluluğunu, kare olmayan her pozitif $d$ için içerir.

::: check chk:unth-norm-equations
1. $\operatorname{N}(\alpha) = 5$ olan bütün $\alpha \in \mathbb{Z}[i]$'yi sınıflarla betimleyin. $E_1$ nedir?
2. $x^2 - 3y^2 = -1$'in tam sayılarda bir çözümü var mıdır? Bu, $x^2 - 3y^2 = 1$ ve $x^2 - 3y^2 = -1$'in sınıfları hakkında ne söyler?
3. $\varphi = (1 + \sqrt5)/2$ için $\varphi^k \in \mathbb{Z}[\sqrt5]$ olan en küçük $k \geq 1$'i bulun.
:::
