---
title: Minding teoremi
source: content/G3-curves-and-surfaces/12-constant-curvature/02-ccs-minding.md
source_hash: "6f395403"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Yerel bir izometri, Theorema Egregium (@thm:egr-theorema-egregium) gereğince Gauss eğriliğini korur. Bunun karşıtı genelde yanlıştır (@prop:egr-same-k-not-isometric), ama eğrilik sabit olduğunda doğrudur. Ferdinand Minding bunu 1839'da ispatladı [@minding1839] ve bu sonuca **Minding teoremi** (Minding's theorem) denir. Teoremi jeodezik kutupsal koordinatlarla ispatlayacağız.

## Kutupsal koordinatlarda metrik

$p \in S$ olsun ve $\varepsilon > 0$ o kadar küçük olsun ki $\exp_p$, $T_pS$ içindeki $\varepsilon$ yarıçaplı açık $B_\varepsilon$ diskini $S$'nin açık bir kümesi üzerine difeomorfizma olarak taşısın (@thm:geo-exp-diffeo). $T_pS$ için bir $\mathbf{e}_1, \mathbf{e}_2$ ortonormal tabanı, @def:geo-polar-coordinates tanımındaki jeodezik kutupsal koordinatları verir:
$$ \mathbf{x}(\rho, \theta) = \exp_p(\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2) , \qquad 0 < \rho < \varepsilon . $$
Bu koordinatlarda $E = 1$ ve $F = 0$ olur ve @thm:geo-jacobi-polar gereğince $g = \sqrt{G}$ fonksiyonu şunu sağlar:
$$ g_{\rho\rho} + K g = 0 , \qquad g \to 0 \ \text{ ve } \ g_\rho \to 1 \ \text{ olur, şu limitte: } \rho \to 0 . $$ {#eq:ccs-jacobi}
$K$ sabit olduğunda @eq:ccs-jacobi, her sabit $\theta$ için sabit katsayılı doğrusal bir denklemdir. Bu denklemin $(0, \varepsilon)$ üzerindeki çözümleri $A\,c(\rho) + B\,s(\rho)$ biçimindedir. Burada $c$ ve $s$, $c(0) = 1$, $c'(0) = 0$ ve $s(0) = 0$, $s'(0) = 1$ koşullarını sağlayan çözümlerdir. İki limit $A = 0$ ve $B = 1$ verir. Böylece
$$ \sqrt{G} = \begin{cases} \sin(\sqrt{K}\rho)/\sqrt{K} , & K > 0 , \\ \rho , & K = 0 , \\ \sinh(\sqrt{-K}\rho)/\sqrt{-K} , & K < 0 . \end{cases} $$ {#eq:ccs-polar-metric}
Aynı sabit eğriliğe sahip bütün yüzeyler için metrik aynıdır. $K = -1$ için metrik $d\rho^2 + \sinh^2\rho\,d\theta^2$ olur.

## Teorem

::: theorem thm:ccs-minding (Minding)
$S$ ve $\bar S$, aynı sabit Gauss eğriliği $K$'ye sahip regüler yüzeyler olsun. $p \in S$, $\bar p \in \bar S$ olsun ve $L \colon T_pS \to T_{\bar p}\bar S$ bir doğrusal izometri olsun. O zaman $p$'nin bir $V$ komşuluğu, $\bar p$'nin bir $\bar V$ komşuluğu ve $\psi(p) = \bar p$ ile $d\psi_p = L$ koşullarını sağlayan bir $\psi \colon V \to \bar V$ izometrisi vardır.
:::

::: proof
$\varepsilon > 0$ sayısını, $\exp_p$ ve $\exp_{\bar p}$, $T_pS$ ve $T_{\bar p}\bar S$ içindeki $B_\varepsilon$ diskleri üzerinde difeomorfizma olacak biçimde seçin. $V = \exp_p(B_\varepsilon)$, $\bar V = \exp_{\bar p}(B_\varepsilon)$ olsun ve şu dönüşümü tanımlayalım:
$$ \psi = \exp_{\bar p} \circ L \circ \exp_p^{-1} \colon V \to \bar V . $$
$L$, $B_\varepsilon$'u $B_\varepsilon$ üzerine taşır, bu yüzden $\psi$, $V$'den $\bar V$ üzerine bir difeomorfizmadır ve $\psi(p) = \bar p$ olur. $\exp_p$'nin $\mathbf{0}$ noktasındaki diferansiyeli birim dönüşümdür, $\exp_{\bar p}$'nin diferansiyeli de öyledir. Dolayısıyla $d\psi_p = L$ olur ve bu iç çarpımları korur.

$\mathbf{e}_1, \mathbf{e}_2$, $T_pS$'nin bir ortonormal tabanı olsun ve $\bar{\mathbf{e}}_i = L\mathbf{e}_i$ olsun; bu, $T_{\bar p}\bar S$'nin bir ortonormal tabanıdır. $\mathbf{x}$ ve $\bar{\mathbf{x}}$, bu tabanlara karşılık gelen kutupsal koordinatlar olsun. $L$ doğrusal olduğundan $\rho\cos\theta\,\mathbf{e}_1 + \rho\sin\theta\,\mathbf{e}_2$ vektörünü $\rho\cos\theta\,\bar{\mathbf{e}}_1 + \rho\sin\theta\,\bar{\mathbf{e}}_2$ vektörüne taşır. Yani $\psi \circ \mathbf{x} = \bar{\mathbf{x}}$ olur. İki haritada da $E = 1$, $F = 0$ ve @eq:ccs-polar-metric ile verilen aynı $G$ vardır. Her $0 < \theta - \theta_0 < 2\pi$ kümesi üzerinde kutupsal koordinatlar birer haritadır, bu yüzden @thm:ffm-isometry-criterion gereğince $\psi$, $V \setminus \{p\}$ kümesinin her noktasında birinci temel formu korur. $p$ noktasında da korur, çünkü $d\psi_p = L$. Böylece $\psi$ bir izometridir.
:::

$\bar S = S$ ve $\bar p = p$ alın. O zaman $L$, $T_pS$'nin herhangi bir dönmesi olabilir ve teorem, $p$'nin bir komşuluğunu $p$ etrafında döndüren bir izometri verir. $\bar p \ne p$ alırsanız teorem, $S$'nin küçük bir parçasını başka herhangi bir noktaya taşır. Yani sabit eğrilikli bir yüzeyde küçük bir şekil, uzunluklarında ve açılarında hiçbir değişiklik olmadan hareket edebilir ve dönebilir. Hermann von Helmholtz bu özelliğe *serbest hareketlilik* adını verdi. Üçgenlerin eşliğinin bu yüzeylerde düzlemdeki gibi işlemesinin nedeni budur. Karşıtı da doğrudur. Bağlantılı bir yüzeyin herhangi iki noktasının izometrik komşulukları varsa, Theorema Egregium gereğince $K$ herhangi iki noktada aynı değere sahiptir, yani $K$ sabittir.

Teorem yereldir. Silindir ve düzlemin $K = 0$ değeri vardır, ama silindir kapalı jeodezikler içerir, düzlem içermez. Bu yüzden izometrik değildirler. Teorem küçük parçaların izometrilerini verir ve sonraki örnek bunlardan bazılarını yazar.

::: example ex:ccs-spindle (İğler ve şişkinlikler kürenin parçalarıdır)
@sec:ccs-revolution kısmındaki iğ ve şişkinliğin $E = 1$, $F = 0$ ve $G = C^2\cos^2 s$ olan @eq:ccs-chart haritası vardır. $\boldsymbol{\sigma}(s, \lambda) = (\cos s\cos\lambda, \ \cos s\sin\lambda, \ \sin s)$, enlemi $s$ ve boylamı $\lambda$ olan birim küre olsun; bunda $E = 1$, $F = 0$ ve $G = \cos^2 s$ olur. $(s, \theta) \mapsto \boldsymbol{\sigma}(s, C\theta)$ dönüşümünde $d\lambda = C\,d\theta$ olduğundan, kürenin $ds^2 + \cos^2 s\,d\lambda^2$ metriğini $ds^2 + C^2\cos^2 s\,d\theta^2$ metriğine taşır. Bu yüzden dönel yüzeyden küreye giden ve $\mathbf{x}(s, \theta)$ noktasını $\boldsymbol{\sigma}(s, C\theta)$ noktasına gönderen dönüşüm, uzunluğu $2\pi$'den küçük bir aralıktaki $\theta$ için yerel bir izometridir. $C < 1$ olan bir iğ, açısı $2\pi C$ olan bir küresel ikigendir ve iki kenarı birleşecek biçimde bükülmüştür. $C > 1$ olan bir şişkinlik, $\lvert \sin s \rvert \le 1/C$ şeridinin, uzunluğu $2\pi C$ olan bir boylam aralığı üzerindeki parçasından gelir ve bu parça kürenin çevresinde bir turdan fazla dolanır.
:::

Aynı fikir, düzlemin bir daire diliminden koniyi verir. @exr:ccs-minding-explicit ise $K = -1$ olan yüzeyleri, sonraki kısımdaki hiperbolik düzlemin parçaları olarak yazar.

::: check chk:ccs-minding
1. Birim kürenin kuzey kutbundaki jeodezik kutupsal koordinatlarda metriğini yazın ve @eq:ccs-polar-metric ile kontrol edin.
2. Yarıçapı $2$ olan kürenin hiçbir parçasının, birim kürenin bir parçası üzerine izometrisi neden yoktur?
3. $S$ için $K = -1$ olsun. Küçük $\rho$ için $p$ etrafındaki $\rho$ yarıçaplı jeodezik çemberin uzunluğu nedir?
:::
