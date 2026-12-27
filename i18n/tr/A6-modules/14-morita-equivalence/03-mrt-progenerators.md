---
title: Proüreteçler
source: content/A6-modules/14-morita-equivalence/03-mrt-progenerators.md
source_hash: "73c91208"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:mrt-matrix içinde $S = M_n(R)$ halkasının $S E_{11}$ modülü işi görmüştü: $E_{11}N$, $\operatorname{Hom}_S(SE_{11}, N)$'dir.

## Üreteçler

::: definition def:mrt-generator (Üreteç)
Bir sol $R$-modül $P$ için, bir $n \geq 1$ değerinde $R$, $P^n$'nin bir direkt toplam terimine izomorfsa $P$'ye **modül kategorisinin üreteci** (generator of a module category) denir; burada kategori $R\text{-Mod}$'dur. Bu durumda $P$'ye üreteç diyoruz.
:::

::: lean def:mrt-generator
:::

::: lemma lem:mrt-generator (Üreteçler ve bölüm modülleri) {lean="none: the three forms of a generator need direct sums of copies of a module and a lift of the unit, a long argument that is not in Lean yet"}
Bir sol $R$-modül $P$ için aşağıdakiler denktir.

1. $P$ bir üreteçtir.
2. Her sol $R$-modül, $P$'nin kopyalarından oluşan bir direkt toplamın bölüm modülüdür.
3. Bir $n \geq 1$ için $R$, $P^n$'nin bir bölüm modülüdür.
:::

::: proof
Madde 1'den madde 3 çıkar; toplam terimi üzerine izdüşüm almak yeter. Madde 3'ten madde 2 çıkar: her $M$ modülü bir $R^{(I)}$ serbest modülünün bölüm modülüdür, dolayısıyla $(P^n)^{(I)}$'nin de bölüm modülüdür. Madde 2 geçerliyse örten bir $g \colon P^{(I)} \to R$ dönüşümü vardır. $1$ elemanı, sonlu sayıda sıfırdan farklı bileşeni olan bir elemanın görüntüsüdür; bu yüzden $g$'nin bir $P^n$ üzerine kısıtlaması örtendir ve madde 3 geçerlidir. Madde 3 geçerliyse örten $P^n \to R$ dönüşümü parçalanır, çünkü $R$ projektiftir; böylece $R$, $P^n$'nin bir toplam terimidir.
:::

Sıfırdan farklı her serbest $R^m$ modülü bir üreteçtir. $\mathbb{Z}$ üzerinde sonlu üreteçli her projektif modül @thm:proj-pid-free gereğince serbesttir; dolayısıyla sonlu üreteçli projektif üreteçler, $m \geq 1$ olmak üzere $\mathbb{Z}^m$ modülleridir. $\mathbb{Q}$ ve $\mathbb{Z}/2$ modülleri üreteç değildir, çünkü $\mathbb{Q}^n$ ya da $(\mathbb{Z}/2)^n$'den $\mathbb{Z}$'ye giden her dönüşüm $0$'dır.

::: definition def:mrt-progenerator (Proüreteç)
Sonlu üreteçli projektif bir üretece **proüreteç** (progenerator) denir.
:::

::: lean def:mrt-progenerator
:::

## Bir idempotentin ürettiği modüller

$e$, $R$'nin bir idempotenti olsun. $R = Re \oplus R(1 - e)$ olduğundan $Re$ sol ideali $R$'nin bir toplam terimidir; bu yüzden sonlu üreteçli ve projektiftir. İki yanlı $ReR$ ideali, $\sum_i a_i e b_i$ toplamlarının kümesidir. $ReR = R$ ise $e$'ye tam diyoruz.

::: proposition prop:mrt-full-idempotent ($Re$ modülü) {lean="none: this library has stated only part 1, on the maps out of the module"}
$e$, $R$ halkasının bir idempotenti ve $M$ bir sol $R$-modül olsun.

1. $f \mapsto f(e)$ dönüşümü, $\operatorname{Hom}_R(Re, M) \to eM$ biçiminde bir grup izomorfizmasıdır.
2. $\operatorname{End}_R(Re) \cong (eRe)^{\mathrm{op}}$; $ebe$ elemanı $x \mapsto xebe$ ile etki eder.
3. $Re$, ancak ve ancak $e$ tam ise bir üreteçtir.
:::

::: proof
1. $f(e) = f(ee) = ef(e)$ elemanı $eM$ içindedir. Her $a$ için $f(ae) = af(e)$ olduğundan dönüşüm birebirdir. $m \in eM$ için $ae \mapsto aem = am$ dönüşümü iyi tanımlıdır, çünkü $ae = 0$ ise $aem = 0$ olur; ayrıca bu dönüşüm $e$'yi $em = m$'ye gönderir.

2. Madde 1'de $M = Re$ alın: bir $f$ endomorfizması, $f(e) \in eRe$ olmak üzere $x \mapsto xf(e)$ dönüşümüdür. $f \mapsto f(e)$ dönüşümü $f \circ g$'yi $g(e)f(e)$'ye gönderir, çünkü $(f \circ g)(e) = f(g(e)) = g(e)f(e)$. Böylece bu dönüşüm $(eRe)^{\mathrm{op}}$ üzerine bir izomorfizmadır.

3. Madde 1 gereğince $Re \to R$ dönüşümleri, $c \in eR$ olmak üzere $x \mapsto xc$ biçimindedir; bu yüzden her $(Re)^n \to R$ dönüşümünün görüntüsü $ReR$ içindedir. $Re$ bir üreteçse, böyle bir dönüşüm @lem:mrt-generator gereğince örtendir; yani $ReR = R$. Tersine, $1 = \sum_{i=1}^n a_i e b_i$ ise $(Re)^n$'den $R$'ye giden $(x_i) \mapsto \sum_i x_i e b_i$ dönüşümü $(a_1e, \dots, a_ne)$'yi $1$'e gönderir. Dolayısıyla örtendir ve $Re$ bir üreteçtir.
:::

::: example ex:mrt-matrix-progenerator (Bir matris halkasının tam idempotenti)
$S = M_n(R)$ içinde $e = E_{11}$ alın. Her matris birimi $E_{ij} = E_{i1}E_{11}E_{1j}$ biçimindedir ve $rE_{ij}$ elemanları $S$'yi gerer; dolayısıyla $E_{11}$ tamdır. $E_{11}SE_{11}$ halkası $rE_{11}$ matrislerinin kümesidir ve $R$'ye izomorftur. Böylece $SE_{11}$, yani ilk sütun dışındaki elemanları $0$ olan matrisler, endomorfizma halkası $R^{\mathrm{op}}$ olan bir proüreteçtir ve $\operatorname{Hom}_S(SE_{11}, N) \cong E_{11}N$ olur.
:::

::: example ex:mrt-triangular-not-full (Tam olmayan idempotentleri olan bir üçgensel halka)
$\Lambda = T_2(k)$, bir $k$ cismi üzerinde üst üçgen $2 \times 2$ matrislerin halkası olsun; tabanı $E_{11}$, $E_{12}$, $E_{22}$'dir. Taban elemanlarının sıfırdan farklı $aE_{11}b$ çarpımları $E_{11}$ ve $E_{11}E_{11}E_{12} = E_{12}$'dir; bu yüzden $\Lambda E_{11}\Lambda = kE_{11} + kE_{12}$ olur. Sıfırdan farklı $aE_{22}b$ çarpımları $E_{22}$ ve $E_{12}E_{22}E_{22} = E_{12}$'dir; bu yüzden $\Lambda E_{22}\Lambda = kE_{12} + kE_{22}$ olur. İki ideal de $1$'i içermez. Dolayısıyla $\Lambda E_{11} = kE_{11}$ ve $\Lambda E_{22} = kE_{12} + kE_{22}$ projektif modülleri üreteç değildir.
:::

$R = M_2(k)$ ve $P = RE_{11}$ için @fig:mrt-progenerator, $R$'nin $P^n$'nin bir toplam terimi olduğunu gösterir; burada $n = 2$'dir.

::: figure fig:mrt-progenerator {fig=a6-mrt-progenerator width=0.9}
$R = M_2(k)$ halkasının $P = RE_{11}$ üreteci, matris yerlerinin kümeleri olarak çizilmiştir. Solda: $P$ ilk sütundur. Ortada: $x \mapsto xE_{12}$, $P$'yi ikinci sütun $RE_{22}$ üzerine gönderir ve birebirdir, dolayısıyla $RE_{22} \cong P$ olur. Sağda: $R = RE_{11} \oplus RE_{22} \cong P^2$.
:::

::: check chk:mrt-progenerators
1. $\mathbb{Z}/3$, $\mathbb{Z}$ üzerinde bir üreteç midir? Nedenini söyleyin.
2. $M_2(k)$ halkasının $E_{22}$ idempotenti tam mıdır?
3. @prop:mrt-full-idempotent içinde $e = 1$ alındığında $\operatorname{End}_R(R)$ nedir?
:::
