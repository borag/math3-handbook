---
title: "Alıştırmalar"
source: content/G13-schemes/09-line-bundles-and-divisors/exercises.md
source_hash: "095c8561"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:lbd-number {level=1}
$12/35$'in $\operatorname{Spec}\mathbb{Z}$ üzerindeki bölenini bulun. Hangi rasyonel sayıların böleni $0$'dır?
:::

::: exercise exr:lbd-line-function {level=1}
Homojen koordinatları $x, y$ olan $\mathbb{P}^1_k$ üzerinde $xy/(x + y)^2$'nin bölenini bulun ve derecesini kontrol edin.
:::

::: exercise exr:lbd-cubic {level=1}
$C \subset \mathbb{P}^2_k$, derecesi $3$ olan indirgenemez bir $F$ formunun eğrisi olsun. $\operatorname{Cl}(\mathbb{P}^2_k)$'deki sınıfını ve üç doğru için $C \sim L_1 + L_2 + L_3$ olduğunu gösteren bir fonksiyon bulun.
:::

::: exercise exr:lbd-two-lines {level=1}
Farklı iki doğrusu çıkarılmış $\mathbb{P}^2_k$'nin sınıf grubunu ve bu açık küme üzerindeki bütün tersinir elemanları bulun.
:::

::: exercise exr:lbd-square {level=2}
@sec:lbd-opening kısmındaki gibi $A = \mathbb{Z}[\sqrt{-5}]$, $w = 1 + \sqrt{-5}$ ve $P = (2, w)$ olsun.

1. $P^2$'yi hesaplayın ve bir üreteç bulun.
2. $\widetilde{P}$'nin geçiş fonksiyonu $D(6)$ üzerinde $g = w/2$'dir. $D(2)$ üzerinde tersinir bir $v_2$ ve $D(3)$ üzerinde tersinir bir $v_3$ ile $g^2 = v_3/v_2$ olduğunu gösterin.
:::

::: exercise exr:lbd-quadric-class {level=2}
$k$ bir cisim olsun. $\operatorname{Cl}(\mathbb{P}^1_k \times_k \mathbb{P}^1_k) \cong \mathbb{Z}^2$ olduğunu gösterin ve üreteçler bulun. Köşegenin sınıfını bulun.
:::

::: exercise exr:lbd-open-affine-space {level=2}
$U$, $\mathbb{A}^n_k$'nin boş olmayan bir açık alt kümesi olsun. $\operatorname{Cl}(U) = 0$ ve $\operatorname{Pic}(U) = 0$ olduğunu gösterin. Aynısı, $\mathbb{A}^n_k$'nin normal bir tamlık şeması olan her kapalı alt şeması için doğru mudur?
:::

::: exercise exr:lbd-two-sections {level=2}
$\mathbb{P}^1_k$ üzerinde $\mathcal{O}(2)$'nin $x_0^2, x_0x_1, x_1^2$ kesitlerinden ikisini alın. Her seçim için bunların $\mathcal{O}(2)$'yi üretip üretmediğine karar verin. Verdikleri, $\mathbb{P}^1_k$'ye giden, $\mathbb{P}^1_k$ üzerinde ya da taban noktaları dışında tanımlı morfizmayı ve görüntüsünü betimleyin.
:::

::: exercise exr:lbd-segre {level=2}
$\mathcal{O}(1)$'in $\mathbb{P}^m_k \times_k \mathbb{P}^n_k \to \mathbb{P}^{mn + m + n}_k$ Segre gömmesi altındaki ve derecesi $d$ olan bütün tek terimlilerle verilen $\mathbb{P}^n_k \to \mathbb{P}^N_k$ Veronese gömmesi altındaki geri çekmesini bulun. $\mathbb{P}^n_k$ üzerindeki hangi bölenler, hiperdüzlemlerin Veronese gömmesi altındaki geri çekmeleridir?
:::

::: exercise exr:lbd-random-functions {level=2 compute=true}
$k = \mathbb{F}_p$ ve $f, g \in k[t]$, derecesi en çok $8$ olan sıfırdan farklı polinomlar olsun.

1. $f/g$'nin $\mathbb{P}^1_k$ üzerindeki bölenini, her monik indirgenemez polinom için bir elemanla ve $\infty$ noktası için bir elemanla bulan bir program yazın. $1000$ rastgele ikili ve $p = 2, 3, 5$ için derecenin $0$ olduğunu test edin.
2. $[\kappa(x) : k]$ çarpanları olmadan mertebelerin toplamı $0$ olmayan bir fonksiyon bulun.
3. Derecesi en çok $8$ olan, $0$'ın da dahil edildiği rastgele bir polinomun $\mathbb{F}_p$'de, çok katlı sıfırlar bir kez sayılmak üzere, ortalama olarak bir tane sıfırı olduğunu gösterin. Programla karşılaştırın.
:::

::: exercise exr:lbd-lean {level=2 lean=true}
Bir ayrık değerleme halkasının, $0$'daki değeri $\infty$ olan $v$ mertebesi için $v(ab) = v(a) + v(b)$ olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:lbd-lean
:::

::: exercise exr:lbd-cone-n {level=3}
$k$ bir cisim, $n \geq 1$ ve $A = k[u, v, w]/(uv - w^n)$ olsun.

1. $u \mapsto s^n$, $v \mapsto t^n$, $w \mapsto st$'nin, $A$ ile $k[s, t]$'nin, $a \equiv b \pmod n$ olan $s^at^b$ tek terimlilerinin gerdiği alt halkası arasında bir izomorfizma verdiğini gösterin.
2. $k$'nin karakteristiği $n$'yi böldüğünde de $A$'nın tam kapalı olduğunu gösterin.
3. @eq:lbd-cone-n eşitliklerini ve $\operatorname{Cl}(\operatorname{Spec} A) \cong \mathbb{Z}/n$ olduğunu ispatlayın.
:::

::: exercise exr:lbd-ample-quadric {level=3}
$k$ bir cisim ve $X = \mathbb{P}^1_k \times_k \mathbb{P}^1_k$ olsun. $\mathcal{O}(a, b)$'nin, ancak ve ancak $a, b \geq 0$ ise global üreteçli, ancak ve ancak $a, b > 0$ ise bol olduğunu gösterin. Bol olan her $\mathcal{O}(a, b)$'nin $k$'ye göre çok bol olduğunu gösterin.
:::

::: exercise exr:lbd-cusp {level=3}
$C \subset \mathbb{P}^2_k$, $c = (0 : 0 : 1)$ sivri noktasıyla $y^2z = x^3$ eğrisi ve $\nu : \mathbb{P}^1_k \to C$, $t \mapsto (t^2 : t^3 : 1)$ morfizması olsun. $C$ üzerindeki bir $\mathcal{L}$ tersinir demetinin *derecesi*, $\nu^\ast\mathcal{L} \cong \mathcal{O}(d)$ olan $d$'dir.

1. $\nu$'nün $C \setminus \{c\}$ üzerinde bir izomorfizma olduğunu ve $\mathcal{O}_{C, c}$'nin, $g'(0) = 0$ olan $g \in k[t]_{(t)}$'lerden oluştuğunu gösterin.
2. $a \in k^\times \cup \{\infty\}$ için $P_a = \nu(a)$ olsun. $\mathcal{O}_C(P_a) \cong \mathcal{O}_C(P_b)$'nin yalnızca $a = b$ için geçerli olduğunu gösterin. Her $k$ cismi için $\operatorname{Pic}(C)$'nin $\mathbb{Z}$'ye izomorf olmadığı sonucunu çıkarın.
3. Derecenin çekirdeğinin $k$'nin toplamsal grubuna izomorf olduğunu gösterin.
:::

::: exercise exr:lbd-point-ideal {level=3}
$k$ bir cisim olsun.

1. $k[x, y]$'nin hiçbir maksimal idealinin tersinir olmadığını gösterin.
2. $\widetilde{X}$, $E$ istisnai böleniyle, $\mathbb{A}^2_k$'nin orijindeki patlatması olsun. $\operatorname{Pic}(\widetilde{X}) \cong \mathbb{Z}$ olduğunu ve $\mathcal{O}(E)$'nin bir üreteç olduğunu gösterin.
3. Orijinden geçen hangi $C$ eğrilerinin geri çekmesi, $C'$ $E$'yi içermemek üzere, $b^{-1}(C) = E + C'$ biçimindedir?
:::

::: exercise exr:lbd-constant-maps {level=3}
$k$ bir cisim ve $0 \leq m < n$ olsun. Her $\mathbb{P}^n_k \to \mathbb{P}^m_k$ $k$-morfizmasının sabit olduğunu, yani $\mathbb{P}^m_k$'nin bir rasyonel noktası üzerinden çarpanlandığını gösterin.
:::

::: exercise exr:lbd-two-origins {level=3}
$X$, $k$ üzerinde, $o_1$ ve $o_2$ olmak üzere iki orijinli doğru olsun (@ex:schm-two-origins).

1. $\operatorname{Pic}(X) \cong \mathbb{Z}$ olduğunu gösterin.
2. $\mathcal{O}_X(o_1)$ ve $\mathcal{O}_X(o_2)$'nin sınıflarını bulun.
3. $X$ üzerindeki hangi tersinir demetler global üreteçlidir? İçlerinde bol olan var mıdır?
:::

::: exercise exr:lbd-claborn {level=4 source=claborn1966}
$A$, kesirler cismi $K$ olan bir Dedekind bölgesi ve $T$, $A$'nın maksimal ideallerinin bir kümesi olsun; ama $T$ bunların hepsinden oluşmasın. $B$, bütün $\mathfrak{p} \notin T$ maksimal idealleri için $v_{\mathfrak{p}}(x) \geq 0$ olan $x \in K$'lerin kümesi olsun.

1. $\mathfrak{p} \in T$ için $\mathfrak{p}B = B$, $\mathfrak{p} \notin T$ için ise $\mathfrak{p}B \neq B$ olduğunu gösterin.
2. $B$'nin her $J$ ideali için $J = (J \cap A)B$ olduğunu gösterin. $B$'nin, maksimal idealleri $\mathfrak{p} \notin T$ olan $\mathfrak{p}B$'ler olan bir Dedekind bölgesi olduğu sonucunu çıkarın.
3. $\operatorname{Cl}(B)$'nin, $\operatorname{Cl}(A)$'nın, $\mathfrak{p} \in T$'lerin sınıflarının ürettiği alt gruba göre bölüm grubu olduğunu gösterin.
4. Kaynaktan şunu alın: her $F$ serbest değişmeli grubu için, $\operatorname{Cl}(A) \cong F$ olan ve $0$ dışındaki her sınıfı bir maksimal ideal içeren bir $A$ Dedekind bölgesi vardır. Her değişmeli grubun bir Dedekind bölgesinin sınıf grubu olduğu sonucunu çıkarın.
:::

## Konuşalım

1. “Bir doğru demetinin fonksiyonları yoktur, ama oranları vardır.” Bu cümleyi $\mathcal{O}(1)$ ile ve $(2, 1 + \sqrt{-5})$ idealiyle açıklayın.
2. Weil bölenlerini çizmek, Cartier bölenlerini ise geri çekmek kolaydır. Bir Weil böleninin geri çekmesinin sorun çıkardığı bir örnek bulun. Koniyi kullanın.
3. Bir tam sayılar halkasının sınıf grubunun ve bir eğrinin sınıf grubunun artık tek bir tanımı vardır. Birincisi hakkındaki hangi olguların ikincisi için bir karşılığı vardır, hangilerinin yoktur?

Proje: $n \leq 6$ olan $uv = w^n$ konileri için, $0 \leq m < n$ olmak üzere $mL$'nin ideallerinin üreteçlerini ve bunların tepe noktasındaki liflerinin rankını bulun. Bir kural tahmin edin ve onu $s^at^b$ tek terimlileriyle ispatlayın. Sonra aynısını, $k[s, t]$'nin, derecesi $3$ ile bölünen tek terimlilerin gerdiği alt halkası için yapın.
