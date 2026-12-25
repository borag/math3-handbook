---
title: "Türetilmiş kategori"
source: content/A10-homological-algebra/12-derived-categories/02-dcat-definition.md
source_hash: "3c3f4187"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Asiklik komplekslere göre bölüm kategorisi

$\mathcal{A}$ bir Abel kategorisi, $\mathcal{N}$ de $\mathsf{K}(\mathcal{A})$'daki asiklik komplekslerin tam alt kategorisi olsun. $\mathcal{N}$, kaydırmalar ve izomorfizmalar altında kapalıdır. Seçkin bir üçgen için uzun tam kohomoloji dizisi, öteki ikisi asiklik ise üçüncü kompleksin de asiklik olduğunu gösterir. $\mathcal{N}$ direkt toplam terimleri altında da kapalıdır. Dolayısıyla $\mathcal{N}$ kalın bir alt kategoridir. Verdier'nin bölümünün tersinir yaptığı morfizmalar, konisi asiklik olanlardır ve bunlar kuazi izomorfizmalardır (@cor:lexh-cone-qis).

::: definition def:dcat-derived-category (Türetilmiş kategori)
$\mathcal{A}$'nın **türetilmiş kategori**si (derived category) şu Verdier bölümüdür:
$$ \mathsf{D}(\mathcal{A}) = \mathsf{K}(\mathcal{A})/\mathcal{N} , \qquad Q\colon \mathsf{K}(\mathcal{A}) \to \mathsf{D}(\mathcal{A}) . $$ {#eq:dcat-quotient}
$\mathsf{D}^+(\mathcal{A})$, $\mathsf{D}^-(\mathcal{A})$ ve $\mathsf{D}^b(\mathcal{A})$ tam alt kategorileri, sırasıyla, kohomolojisi alttan sınırlı, üstten sınırlı ve sınırlı olan komplekslerden oluşur. Bir $R$ halkası için, sol modüllerle, $\mathsf{D}(\mathsf{Mod}_R)$ yerine $\mathsf{D}(R)$ yazarız.
:::

::: lean def:dcat-derived-category
:::

$s$'si bir kuazi izomorfizma olan bir $A \xleftarrow{s} W \xrightarrow{f} B$ çiftine $A$'dan $B$'ye bir **çatı** (roof) denir ve bu çift $Q(f)Q(s)^{-1}$ morfizmasının yerini tutar. İki çatının bileşkesini almak için, @fig:dcat-roof içindeki gibi, orta kısım bir kareye tamamlanır.

::: figure fig:dcat-roof {fig=a10-dcat-roof width=0.95}
İki çatının bileşkesi. Renkli oklar kuazi izomorfizmalardır. Üstteki kare, homotopi kategorisindeki kuazi izomorfizmalar bir kesirler hesabına izin verdiği için vardır ve homotopi farkıyla değişmelidir.
:::

::: proposition prop:dcat-roofs (Türetilmiş kategorinin morfizmaları)
1. $\mathsf{D}(\mathcal{A})$'daki her $A \to B$ morfizması bir $A \leftarrow W \to B$ sol çatısıdır ve aynı zamanda bir $A \to W' \leftarrow B$ sağ çatısıdır; geriye giden oklar kuazi izomorfizmalardır.
2. $\mathsf{K}(\mathcal{A})$'daki $f\colon A \to B$ için şunlar denktir: $Q(f) = 0$'dır; $fs = 0$ olan bir $s$ kuazi izomorfizması vardır; $tf = 0$ olan bir $t$ kuazi izomorfizması vardır; $f$ asiklik bir kompleks üzerinden çarpanlara ayrılır.
3. $H^i$ funktörleri $\mathsf{D}(\mathcal{A})$ üzerinde tanımlıdır. Bir morfizma ancak ve ancak bütün $H^i$ görüntüleri izomorfizma ise bir izomorfizmadır ve ancak ve ancak $X$ asiklik ise $Q(X) = 0$ olur.
:::

::: proof
*Madde 1.* Birinci yarı @thm:tria-fractions teoremidir. İkinci yarı için $\mathcal{A}^{\mathrm{op}}$'u kullanın. $\mathsf{K}(\mathcal{A})^{\mathrm{op}} \cong \mathsf{K}(\mathcal{A}^{\mathrm{op}})$'dur; burada $X$, $i$ derecesinde $X^{-i}$ olan komplekse gider ve asiklik kompleksler asiklik komplekslere karşılık gelir. Dolayısıyla $\mathsf{K}(\mathcal{A})$'nın kuazi izomorfizmaları, bütün okları ters çevrilmiş olarak da @def:tria-calculus koşullarını sağlar. İki kurma da aynı morfizmalardaki yerelleştirmeyi verir.

*Madde 2.* İlk üçü, $\mathcal{A}$'ya ve $\mathcal{A}^{\mathrm{op}}$'a uygulanan @thm:tria-fractions gereğince denktir. $fs = 0$ ise $s$'yi seçkin bir $W \xrightarrow{s} A \to N \to W[1]$ üçgenine koyun. O zaman $N$ asikliktir ve $f$, @prop:tria-long-exact gereğince $N$ üzerinden çarpanlara ayrılır. $f$ asiklik bir $N$ üzerinden çarpanlara ayrılıyorsa $Q(f)$, $Q(N) = 0$ üzerinden çarpanlara ayrılır.

*Madde 3.* $H^i$ kuazi izomorfizmaları izomorfizmalara gönderir, dolayısıyla $Q$ üzerinden çarpanlara ayrılır. Bütün $H^i(Q(f)Q(s)^{-1})$'ler izomorfizma ise bütün $H^i(f)$'ler de öyledir, dolayısıyla $Q(f)$ bir izomorfizmadır. Son ifade, kalın $\mathcal{N}$ alt kategorisi için @prop:tria-verdier-kernel önermesidir.
:::

::: lean prop:dcat-roofs
:::

Madde 3 bir morfizma gerektirir. Kohomolojileri izomorf olan iki kompleks izomorf olmayabilir, çünkü izomorfizmaları indükleyen hiçbir morfizma bulunmayabilir.

## Üçgenler

::: theorem thm:dcat-triangulated (Türetilmiş kategori üçgenlenmiştir)
$\mathsf{D}(\mathcal{A})$ üçgenlenmiş bir kategoridir ve $Q$ üçgenlenmiş bir funktördür. $0 \to A \xrightarrow{f} B \xrightarrow{g} C \to 0$ komplekslerin kısa bir tam dizisi olsun, $\varphi\colon \operatorname{cone}(f) \to C$ ve $\pi\colon \operatorname{cone}(f) \to A[1]$ de $(a, b) \mapsto gb$ ve $(a, b) \mapsto a$ morfizmaları olsun. O zaman
$$ A \xrightarrow{f} B \xrightarrow{g} C \xrightarrow{h} A[1], \qquad h = Q(\pi)Q(\varphi)^{-1} , $$ {#eq:dcat-triangle}
dizide doğal olan seçkin bir üçgendir. Kohomolojide $H^i(h) = -\delta$'dır.
:::

::: proof
Birinci cümle, @thm:tria-homotopy-category teoremindeki üçgenlenmiş $\mathsf{K}(\mathcal{A})$ kategorisiyle, @thm:tria-verdier-quotient teoremidir.

$A \xrightarrow{f} B \xrightarrow{\iota} \operatorname{cone}(f) \xrightarrow{\pi} A[1]$ üçgeni $\mathsf{K}(\mathcal{A})$'da seçkindir, dolayısıyla görüntüsü seçkindir. @prop:lexh-ses-cone gereğince $\varphi$ bir kuazi izomorfizmadır ve $\varphi\iota = g$'dir. Dolayısıyla $(1, 1, Q(\varphi))$ bu görüntüden @eq:dcat-triangle üçgenine bir izomorfizmadır. Kısa tam dizilerin bir morfizması, konilerin $\varphi$ ve $\pi$ ile değişmeli olan bir morfizmasını verir, dolayısıyla $h$ doğaldır. @eq:lexh-sign gereğince $H^i(h) = H^i(\pi)H^i(\varphi)^{-1} = -\delta$'dır.
:::

::: lean thm:dcat-triangulated
:::

$\mathsf{K}(\mathcal{A})$'da kısa bir tam dizi, her derecede parçalanıyorsa bir üçgen verir, ama genel olarak vermez. Şimdi her kısa tam dizi bir üçgen verir. Tek bir $X$ kompleksi için @prop:chcx-truncation şu *kesme üçgenini* verir:
$$ \tau^{\le n}X \to X \to \tau^{\ge n+1}X \to (\tau^{\le n}X)[1] . $$ {#eq:dcat-truncation}
Kesmeler kuazi izomorfizmaları kuazi izomorfizmalara gönderir, dolayısıyla $\mathsf{D}(\mathcal{A})$ üzerinde funktörlerdir ve @eq:dcat-truncation doğaldır. Özel olarak $\mathsf{D}^+(\mathcal{A})$'nın her nesnesi alttan sınırlı bir komplekse, yani küçük bir $n$ için $\tau^{\ge n}X$'e izomorftur. Aynısı $\mathsf{D}^-(\mathcal{A})$ ve $\mathsf{D}^b(\mathcal{A})$ için de geçerlidir.

Modüller için sonsuz toplamlara da ihtiyacımız vardır.

::: lemma lem:dcat-coproducts (Direkt toplamlar) {lean="none: the proof is long and is left to a later pass"}
$R$-modül komplekslerinden oluşan bir ailenin direkt toplamı $\mathsf{D}(R)$'deki koçarpımdır ve komplekslerin çarpımı oradaki çarpımdır.
:::

::: proof
$X = \bigoplus X_j$, $u_j$ içermeleriyle birlikte olsun; $f_j\colon X_j \to Y$ de $X_j \xleftarrow{s_j} W_j \xrightarrow{g_j} Y$ çatıları olsun. Modüllerin direkt toplamları iki yandan tamdır, dolayısıyla $\bigoplus s_j$ bir kuazi izomorfizmadır. $X \leftarrow \bigoplus W_j \to Y$ çatısının kısıtlaması her $j$ için $f_j$'dir. Şimdi $f\colon X \to Y$, her $j$ için $fu_j = 0$ eşitliğini sağlasın. Onu bir $X \xrightarrow{g} Y' \leftarrow Y$ sağ çatısı olarak yazın. O zaman $Q(gu_j) = 0$'dır ve $gu_jt_j = 0$ olan $t_j\colon V_j \to X_j$ kuazi izomorfizmaları vardır. Dolayısıyla $g \circ \bigoplus t_j = 0$ ve $Q(g) = 0$ olur. Çarpımlar için ispat, bütün okları ters çevrilmiş olarak aynıdır, çünkü modüllerin çarpımları iki yandan tamdır.
:::

## Morfizmalar bir küme midir?

$A$'dan $B$'ye çatılar bütün $W \to A$ kuazi izomorfizmalarını kullanır ve bunlar bir küme oluşturmaz. Dolayısıyla kurmanın içindeki hiçbir şey, $\mathsf{D}(\mathcal{A})$'nın $A \to B$ morfizmalarının bir küme oluşturduğunu söylemez. Genel bir $\mathcal{A}$ için bunu, @def:tria-calculus tanımındaki gibi, varsayarız. Bu cildin durumlarında bu doğrudur. Sonraki iki kısım, $B$, $\mathsf{D}^+(\mathcal{A})$'da ise ve $\mathcal{A}$'nın yeterince injektif nesnesi varsa $\operatorname{Hom}(A, B)$'nin bir küme olduğunu gösterir. @sec:dcat-unbounded kısmı aynısını bütün modül kompleksleri için verir. Araç her zaman şu önermedir.

::: proposition prop:dcat-hom (Çatı gerekmediğinde)
$P$, her asiklik $N$ için $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, N) = 0$ olan bir kompleks olsun. O zaman her $X$ kompleksi için
$$ Q\colon \operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(P, X) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(P, X) $$ {#eq:dcat-hom}
birebir örtendir. Aynı biçimde, her asiklik $N$ için $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(N, I) = 0$ ise $\operatorname{Hom}_{\mathsf{K}(\mathcal{A})}(X, I) \to \operatorname{Hom}_{\mathsf{D}(\mathcal{A})}(X, I)$ birebir örtendir.
:::

::: proof
$s\colon W \to P$, konisi $N$ olan bir kuazi izomorfizma olsun. $P \to N$ dönüşümü $0$'dır, dolayısıyla $1_P$, $\mathsf{K}(\mathcal{A})$'da $su = 1$ olan bir $u\colon P \to W$'ye kaldırılır (@prop:tria-long-exact). O zaman $P$'den $X$'e bir $(s, f)$ çatısı $Q(f)Q(s)^{-1} = Q(f)Q(u) = Q(fu)$'dur, dolayısıyla $Q$ örtendir. $Q(f) = 0$ ise böyle bir $s$ için $fs = 0$ ve $f = fsu = 0$ olur. İkinci ifade, $\mathcal{A}^{\mathrm{op}}$ için birinci ifadedir.
:::

::: lean prop:dcat-hom
:::

::: check chk:dcat-definition
1. $f\colon A \to B$ komplekslerin bir monosu olsun. $Q(f)$ üzerindeki üçgende üçüncü nesne hangisidir?
2. $X$'in kesme üçgenindeki üçüncü morfizma ne zaman kohomolojide $0$'a eşittir?
3. $\mathcal{A}$ bir cisim üzerindeki vektör uzayları olsun. $\mathsf{K}(\mathcal{A}) \to \mathsf{D}(\mathcal{A})$'nın bir denklik olduğunu gösterin.
:::
