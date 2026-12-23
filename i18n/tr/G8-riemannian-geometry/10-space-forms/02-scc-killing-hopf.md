---
title: "Killing ve Hopf teoremi"
source: content/G8-riemannian-geometry/10-space-forms/02-scc-killing-hopf.md
source_hash: "4423c744"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$n \ge 2$ ve $k \in \mathbb{R}$'yi sabitleyin. $M_k^n$ *model uzay*ı, $k > 0$ için $\mathbb{R}^{n+1}$'de yarıçapı $1/\sqrt{k}$ olan küre, $k = 0$ için $\mathbb{R}^n$ uzayı, $k < 0$ için ise metriği $1/|k|$ ile çarpılmış $\mathbb{H}^n$'dir. Tam ve basit bağlantılıdır ve eğriliği $k$ sabitidir. $k > 0$ için $D_k = \pi/\sqrt{k}$, $k \le 0$ için $D_k = \infty$ olsun. Her $p$ için $\exp_p$ dönüşümü, $T_pM_k^n$'deki $D_k$ yarıçaplı yuvardan $M_k^n$ üzerine ya da $k > 0$ için $-p$ noktası çıkarılmış $M_k^n$ üzerine bir difeomorfizmadır.

::: definition def:scc-space-form (Uzay formu)
Kesit eğriliği sabit olan, boyutu $n \ge 2$ olan tam ve bağlantılı bir Riemann manifolduna **uzay formu** (space form) denir.
:::

$1$ boyutta eğrilik yoktur. Boyutu $1$ olan tam ve bağlantılı bir manifold bir doğru ya da bir çemberdir ve $\mathbb{R}$ onu bir yerel izometriyle örter.

$M_k^n$'nin izometrilerinden oluşan bir $\Gamma$ grubu bir örtü uzayı etkisiyle etki ediyorsa $M_k^n/\Gamma$ bir uzay formudur (@prop:rmet-covering-metric, @thm:hori-covering). Başkalarının olmadığını söyleyen teorem **Killing-Hopf teoremi**dir (Killing-Hopf theorem).

::: theorem thm:scc-killing-hopf (Killing, Hopf)
$M$, boyutu $n$ ve eğriliği $k$ olan bir uzay formu olsun.

1. Bir $F \colon M_k^n \to M$ yerel izometrisi vardır. Bu, $M$'nin evrensel örtüsüdür. $\Gamma \cong \pi_1(M)$ güverte grubu izometrilerden oluşur ve $M$, $M_k^n/\Gamma$'ya izometriktir.
2. $\Gamma$ ve $\Gamma'$, $M_k^n$'nin örtü uzayı etkileri olan izometri grupları olsun. O zaman $M_k^n/\Gamma$ ve $M_k^n/\Gamma'$, ancak ve ancak $M_k^n$'nin bir $\psi$ izometrisi için $\psi \Gamma \psi^{-1} = \Gamma'$ ise izometriktir.
:::

*1 için plan:* $T_pM$'deki bir yuvara, $\exp_p$'nin geri çektiği metriği verin. Bu yuvar modelin bir kopyasıdır. $k > 0$ için tek bir nokta eksiktir ve ikinci bir merkez deliği doldurur.

::: proof
*Madde 1. Tek bir merkezden bir yerel izometri.* $p \in M$ olsun ve $B \subseteq T_pM$, $0$ çevresindeki $D_k$ yarıçaplı açık yuvar olsun. @prop:jac-constant gereğince $p$'den çıkan bir jeodezik boyunca $0$'da sıfır olan ve jeodeziğe ortogonal olan bir Jacobi alanı $\mathrm{sn}_k(t)E(t)$'dir. $0 < t < D_k$ için sıfırı yoktur. Demek ki $\exp_p$, $B$ üzerinde bir yerel difeomorfizmadır (@thm:jac-conjugate-critical) ve $h = \exp_p^* g$, $B$ üzerinde eğriliği $k$ sabiti olan bir metriktir. $t \mapsto tv$ ışınları $h$'nin jeodezikleridir, çünkü $\exp_p \colon (B, h) \to M$ bir yerel izometridir. Demek ki $h$'nin $0$'daki üstel dönüşümü $B$'nin birim dönüşümüdür.

$\bar{p} \in M_k^n$ olsun ve $L \colon T_pM \to T_{\bar{p}}M_k^n$ doğrusal bir izometri olsun. Her $\rho < D_k$ için, $(B, h)$'nin $0$'daki ve $M_k^n$'nin $\bar{p}$'deki üstel dönüşümleri $\rho$ yarıçaplı yuvarlar üzerinde difeomorfizmadır. @thm:jac-local-isometry gereğince bu yuvarlar arasında $0$'ı $\bar{p}$'ye götüren ve türevi $L$ olan tam olarak bir izometri vardır. Teklik gereğince bu izometriler bütün $\rho < D_k$ için birbirine uyar. Sonuç, $(B, h)$'den, $k \le 0$ için $M_k^n$ üzerine, $k > 0$ için ise $M_k^n \setminus \{-\bar{p}\}$ üzerine bir $\varphi$ izometrisidir. O zaman $F = \exp_p \circ \varphi^{-1}$, $F(\bar{p}) = p$ ve $dF_{\bar{p}} = L^{-1}$ olan, $M$'ye bir yerel izometridir.

*Eksik nokta.* $k > 0$ olsun ve $\bar{q} \ne \pm\bar{p}$ olan bir $\bar{q} \in M_k^n$ seçin. $\bar{q}$ merkezli kuruluş, $F'(\bar{q}) = F(\bar{q})$ ve $dF'_{\bar{q}} = dF_{\bar{q}}$ olan bir $F' \colon M_k^n \setminus \{-\bar{q}\} \to M$ yerel izometrisi verir. İki noktası çıkarılmış, boyutu $n \ge 2$ olan bir küre bağlantılıdır. Dolayısıyla @thm:rgeo-isometry-rigidity gereğince $M_k^n \setminus \{-\bar{p}, -\bar{q}\}$ üzerinde $F = F'$'dür. İkisi birlikte kürenin tamamı üzerinde bir yerel izometri tanımlar; buna yine $F$ diyoruz.

*Bölüm uzayı.* $M_k^n$ tam ve $M$ bağlantılı olduğundan $F$, $M$ üzerine bir örtü dönüşümüdür (@thm:hori-covering). $M_k^n$ basit bağlantılıdır, dolayısıyla bu, evrensel örtüdür ve onun $\Gamma$ güverte grubu $\pi_1(M)$'ye izomorftur ve her lif üzerinde geçişlidir (@thm:covr-deck-group). @prop:rmet-covering-metric gereğince $\Gamma$'nın elemanları izometrilerdir. Düzgün örtülen bağlantılı bir açık kümenin üzerindeki yapraklar, sabit kalan bir yaprak olmadan yer değiştirir, dolayısıyla $\Gamma$'nın bir örtü uzayı etkisi vardır. $M_k^n/\Gamma \to M$ dönüşümü birebir örtendir ve bir yerel izometridir, dolayısıyla bir izometridir.

*Madde 2.* $q$ ve $q'$ iki bölüm dönüşümü olsun. $\psi\Gamma\psi^{-1} = \Gamma'$ ise $\psi$, $\Gamma$'nın yörüngelerini $\Gamma'$'nün yörüngelerine götürür. Dolayısıyla bölüm uzayları arasında birebir örten bir yerel izometri indükler. Tersine, $f \colon M_k^n/\Gamma \to M_k^n/\Gamma'$ bir izometri olsun. @cor:covr-simply-connected-lift gereğince $f \circ q$ dönüşümü, $q' \circ \psi = f \circ q$ olan bir $\psi \colon M_k^n \to M_k^n$ dönüşümüne yükselir. Bu bir yerel izometridir, dolayısıyla @thm:hori-covering gereğince bir örtüdür ve $M_k^n$ basit bağlantılı olduğundan birebir örtendir. $\gamma \in \Gamma$ için
$$ q' \circ \psi\gamma\psi^{-1} = f \circ q \circ \gamma\psi^{-1} = f \circ q \circ \psi^{-1} = q' . $$
Demek ki $\psi\gamma\psi^{-1}$, $q'$'nün bir güverte dönüşümü, yani $\Gamma'$'nün bir elemanıdır. Aynı biçimde $\psi^{-1}\Gamma'\psi \subseteq \Gamma$'dır.
:::

Demek ki bir uzay formunun geometrisi grubundadır. $k > 0$ için $M$ manifoldu kompakttır ve $\Gamma$ sonludur. $k \le 0$ için modelde $K \le 0$'dır, dolayısıyla @cor:chad-torsion-free gereğince $\Gamma$'nın $1$ dışındaki her elemanının mertebesi sonsuzdur.

::: pitfall pit:scc-conjugate (Grupların bir izomorfizması yetmez)
$k$'leri aynı, boyutları aynı ve grupları izomorf olan iki uzay formu izometrik olmak zorunda değildir. Gruplar, $M_k^n$'nin *bütün* izometrilerinin grubunda eşlenik olmalıdır. Kare kafesin ve altıgen kafesin simitlerinin ikisinin de grubu $\mathbb{Z}^2$'dir. Kısım 10.5 bu özelliği taşıyan mercek uzaylarını gösterir.
:::

::: check chk:scc-killing-hopf
1. İspat, $M$'nin tam olmasını nerede kullanır? $K = 0$ olan ve $\mathbb{R}^2$'nin bir bölüm uzayı olmayan bir manifold verin.
2. $k > 0$ için ispat neden ikinci bir merkez gerektirir?
3. Eğriliği $k > 0$ olan hangi uzay formları basit bağlantılıdır?
:::
