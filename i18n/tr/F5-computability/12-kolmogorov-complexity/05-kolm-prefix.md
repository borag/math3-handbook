---
title: Önek içermeyen karmaşıklık
source: content/F5-computability/12-kolmogorov-complexity/05-kolm-prefix.md
source_hash: "b26b6e14"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$U$'nun bir $p$ programı ve onun uzantısı $p0$ ikisi de durabilir. Bu yüzden $U$'nun programları yazı tura sonuçları gibi okunamaz. Önek içermeyen makineler bunu düzeltir.

## Önek içermeyen makineler ve Kraft eşitsizliği

Bir $S$ dizgi kümesinde hiçbir eleman başka bir elemanın öz öneki değilse, $S$ kümesi *önek içermeyen* bir kümedir. @sec:kolm-descriptions kısmındaki $\hat{s}$ kodları önek içermeyen bir küme oluşturur.

::: definition def:kolm-prefix-free (Önek içermeyen makine)
Tanım kümesi önek içermeyen olan makineye **önek içermeyen makine** (prefix-free machine) denir. Böyle bir $M$ makinesi için $K_M(x) = \min \{ |p| : M(p) = x \}$ olsun.
:::

::: lean def:kolm-prefix-free
:::

$\{ \varepsilon \}$ dışındaki önek içermeyen bir küme, D12'deki anlamda bir önek kodudur ve oradaki Kraft eşitsizliği (@prop:grd-kraft) onun sonlu kısımlarını sınırlar. Eşitsizlik sonsuz kümelere de geçer.

::: proposition prop:kolm-kraft (Kraft eşitsizliği) {lean="none: the proof is long and is left to a later pass"}
$S$ önek içermeyen bir dizgi kümesi ise $\sum_{p \in S} 2^{-|p|} \le 1$ olur.
:::

::: proof
$F \subseteq S$ sonlu olsun ve $\ell = \max_{p \in F} |p|$ olsun. Her $p \in F$, uzunluğu $\ell$ olan tam olarak $2^{\ell - |p|}$ dizginin önekidir. $F$ önek içermeyen olduğundan, farklı $p$ değerleri için bu kümeler ayrıktır. Uzunluğu $\ell$ olan $2^\ell$ dizgi vardır, bu yüzden $\sum_{p \in F} 2^{\ell - |p|} \le 2^\ell$ olur. $S$ üzerindeki toplam, $S$'nin sonlu alt kümeleri üzerindeki toplamların en küçük üst sınırıdır.
:::

@fig:kolm-kraft içindeki resim $e = 0, \dots, 6$ için $\hat{e}$ kodlarını ikili ağacın yaprakları olarak gösterir. Derinliği $\ell$ olan bir yaprak, altında kalan ve ölçüsü $2^{-\ell}$ olan aralığın sahibidir. Önek içermeyen bir kümenin yaprakları ayrık aralıkların sahibidir. Bütün $\hat{e}$ kodlarının toplam ölçüsü $\sum_{k \ge 0} 2^k \cdot 2^{-(2k + 1)} = 1$ olur.

::: figure fig:kolm-kraft {fig=f5-kolm-kraft width=0.9}
$e = 0, \dots, 6$ için $\hat{e}$ kodları ikili ağacın yaprakları olarak: $0$, $100$, $101$, $11000$, $11001$, $11010$, $11011$. Her yaprağın altında, $[0, 1)$ içindeki ve ölçüsü $2^{-|\hat{e}|}$ olan aralığı görülür. Yedi ölçünün toplamı $7/8$ eder ve $e \ge 7$ için kodlar $111$ aralığını doldurur.
:::

## Önek içermeyen karmaşıklık

Evrensel bir önek içermeyen makine için bir adım daha gerekir, çünkü bir $e$ programının tanım kümesi önek içermeyen olmayabilir. Her $e$ için $M'_e$ şu makine olsun: $p$ girdisinde, $p$ durana kadar dönüşümlü yürütme (@alg:halt-dovetail) ile $M_e$ makinesini bütün dizgilerde aynı anda çalıştırır. $p$'den önce durduğu görülen dizgilerden hiçbiri $p$'nin öneki değilse ve $p$ de bunların hiçbirinin öneki değilse, $M'_e$ çıktı olarak $M_e(p)$ değerini yazar. Aksi durumda sonsuza dek çalışır. $M'_e$ makinesinin tanım kümesi önek içermeyendir ve $M_e$ önek içermeyen olduğunda $M'_e = M_e$ olur. $V(\hat{e} \, p) = M'_e(p)$ olsun. O zaman $V$ önek içermeyen bir makinedir, çünkü $\hat{e} \, p$ ancak $e = e'$ ve $p$, $p'$'nin öneki olduğunda $\hat{e'} \, p'$'nin öneki olabilir.

$x$ için $K(x) = K_V(x)$ sayısına **önek içermeyen karmaşıklık** (prefix-free complexity) denir. $K$ harfi durma kümesini de adlandırır, ama $x$ argümanı ikisini birbirinden ayırır. @thm:kolm-invariance ispatı, her önek içermeyen $M = M_e$ makinesi için $K(x) \le K_M(x) + |\hat{e}|$ eşitsizliğini verir. $V$ bir makine olduğundan $C(x) \le K(x) + c$ olur. Kraft eşitsizliği gereğince $\sum_x 2^{-K(x)} \le 1$ olur. Buna karşılık @prop:kolm-upper gereğince $C(\mathrm{str}(n)) \le \log_2(n + 1) + c$ olduğundan $\sum_x 2^{-C(x)}$ ıraksar.

## Durma olasılığı

::: definition def:kolm-omega (Durma olasılığı)
Önek içermeyen bir $M$ makinesi için $\Omega_M = \sum_{p \in \mathrm{dom}\, M} 2^{-|p|}$ olsun. **Chaitin'in $\Omega$ sayısı** (Chaitin's $\Omega$) $\Omega = \Omega_V$ ile tanımlanır.
:::

::: lean def:kolm-omega
:::

$M$ makinesine hilesiz yazı tura atışlarından bir programı bit bit verin ve makine yalnızca ihtiyaç duyduğunda yeni bir bit istesin. Tanım kümesi önek içermeyen olduğundan, duran çalışmalar ayrık olaylardır ve $\Omega_M$, $M$'nin durması olayının olasılığıdır. Yani $\Omega_M$, $M$'nin *durma olasılığıdır* ve @prop:kolm-kraft gereğince $0 \le \Omega_M \le 1$ olur.

$\Omega_{M, s}$, $|p| < s$ olan ve $M$'nin $s$ adım içinde durduğu $p$ dizgileri üzerinden $2^{-|p|}$ değerlerinin toplamı olsun. Bu rasyonel sayılar $s$'den hesaplanabilir, azalmaz ve limitleri $\Omega_M$'dir. Yani $\Omega_M$'ye aşağıdan yaklaşılır, tıpkı @prop:kolm-from-above içinde $C$'ye yukarıdan yaklaşıldığı gibi. $H$ için aşağıdaki algoritma aşamaları başka bir sırayla dizer ve aynı özellikleri taşır. $n$ girdisinden $|\alpha - q_n| \le 2^{-n}$ olan bir $q_n$ rasyonel sayısını hesaplayan bir program varsa, $\alpha$ gerçek sayısı *hesaplanabilirdir*. $\Omega$ için aşağıdan yaklaşımlar böyle bir sınırla birlikte hiçbir zaman gelmez.

::: theorem thm:kolm-omega-halting ($\Omega$ durmaya karar verir) {lean="none: the statement uses a universal prefix-free machine, which this library has not stated yet"}
$M$, tanım kümesi karar verilemez olan önek içermeyen bir makine olsun.

1. Bir $r$ rasyonel sayısı $\Omega_M - 2^{-n} \le r < \Omega_M$ eşitsizliğini sağlıyorsa, $r$'yi bilen bir program, $|p| \le n$ olan her $p$ için $M$'nin $p$ üzerinde durup durmadığına karar verir.
2. $\Omega_M$ hesaplanabilir değildir. Özel olarak irrasyoneldir.
3. $\Omega_M$ sayısının ikili açılımının ilk $n$ bitinden, bir program $|p| \le n$ olan her $p$ için $M$'nin $p$ üzerinde durup durmadığına karar verir.
:::

::: proof
1. $\Omega_{M, s} > r$ olana kadar $s = 0, 1, \dots$ için $\Omega_{M, s}$ değerini hesaplayın. Limit $r$'nin üstünde olduğundan bu gerçekleşir. $|p| \le n$ olsun. O zaman $M$, ancak ve ancak $p$ dizgisi $\Omega_{M, s}$ toplamında sayılmışsa $p$ üzerinde durur. $M$ sayılmamış bir $p$ üzerinde dursaydı, $\Omega_M \ge \Omega_{M, s} + 2^{-|p|} > r + 2^{-n} \ge \Omega_M$ olurdu.
2. $q_n$ değerlerinin hesaplanabilir gerçek sayı tanımındaki gibi olduğunu varsayın. O zaman $r = q_{n + 2} - 2^{-n - 1}$ sayısı $\Omega_M - 2^{-n}$ ile $\Omega_M - 2^{-n - 2}$ arasında kalır ve $n = |p|$ ile madde 1, $M$'nin $p$ üzerinde durup durmadığına karar verir. Böylece $M$'nin tanım kümesi karar verilebilir olurdu. Her rasyonel sayı hesaplanabilir olduğundan $\Omega_M$ irrasyoneldir.
3. $a$, ilk $n$ bitin ikili kesri $0.\omega_1 \dots \omega_n$ olsun. O zaman $a \le \Omega_M \le a + 2^{-n}$ olur ve $\Omega_M$ irrasyonel olduğundan iki eşitsizlik de kesindir. Madde 1'i $r = a$ ile uygulayın.
:::

s-m-n teoremi (@thm:halt-smn) gereğince, $M_{g(e)}$ makinesinin boş dizgide $\varphi_e(e)$ hesabını çalıştırdığı ve diğer dizgilerde çıktı vermediği tam hesaplanabilir bir $g$ vardır. O zaman $M'_{g(e)} = M_{g(e)}$ olur, yani $V$, ancak ve ancak $e \in K$ ise $\widehat{g(e)}$ üzerinde durur (@def:halt-halting-set). Böylece $V$'nin tanım kümesi karar verilemezdir (@thm:halt-halting) ve @thm:kolm-omega-halting, $\Omega$ için geçerlidir. Chaitin, bir $c$ sabiti ve her $n$ için $K(\omega_1 \dots \omega_n) \ge n - c$ olduğunu ispatladı [@chaitin1975]. Martin-Löf rastgele dizileri etkin testlerle tanımladı [@martinlof1966]. Schnorr ve Levin, bunların tam da bu özelliğe sahip diziler olduğunu gösterdi [@li2019]. Bu sonuçları ispatsız veriyoruz. Levin önek içermeyen karmaşıklığı bağımsız olarak buldu [@levin1974].

## $\Omega$'nın büyümesini izlemek

$\Omega$'nın kendisine ulaşılamaz, ama küçük bir önek içermeyen makine yaklaşımları gösterir. $H$, $H(\hat{e}) = \mathrm{str}(\varphi_e(0))$ olan ve başka hiçbir programda durmayan makine olsun. Tanım kümesi, $\varphi_e(0) \downarrow$ olan $\hat{e}$ kodlarından oluşan önek içermeyen kümedir ve @thm:rice-rice gereğince karar verilemezdir. Her $\hat{e}$ kodunun ağırlığı $2^{-(2 |\mathrm{str}(e)| + 1)}$ değeridir. Go'da `RunH`, $H$ makinesidir ve `OmegaStages` aşağıdaki toplamları hesaplar.

::: algorithm alg:kolm-omega ($\Omega_H$ için aşağıdan yaklaşımlar)
Girdi: son aşama $S$.

1. Her $e < S$ için $P_e$ programını $0$ girdisinde $S$ adım çalıştırın. $t$ adım sonra duruyorsa, $\hat{e}$ kodu $\max(e + 1, t)$ aşamasında girer.
2. $s = 0, \dots, S$ için $\Omega_{H, s}$, $s$ aşamasına kadar girmiş olan $e$ değerleri üzerinden $2^{-(2 |\mathrm{str}(e)| + 1)}$ değerlerinin kesin toplamı olsun.
:::

Boş program $P_0$ hemen durur, bu yüzden $\Omega_{H, 1} = 1/2$ olur. Sonra $\Omega_{H, 4} = 25/32$, $\Omega_{H, 64} = 8017/8192$ ve $\Omega_{H, 1024} = 2\,078\,365/2\,097\,152 \approx 0.991042$ olur. $1024$. aşamada, $e < 1024$ olan programlardan $153$ tanesi $1024$ adım içinde durmamıştır. @fig:kolm-omega içindeki resim aşamaları gösterir. Her $\Omega_{H, s}$ bir alt sınırdır, ama hiçbir aşama toplamın daha ne kadar yükseleceğini söylemez.

::: figure fig:kolm-omega {fig=f5-kolm-omega width=1.0}
`OmegaStages` ile elde edilen $\Omega_{H, s}$ aşağıdan yaklaşımları, $s = 1, \dots, 1024$ için logaritmik ölçekte. $P_e$ programları durdukça $2^{-(2 |\mathrm{str}(e)| + 1)}$ sıçramalarıyla yükselirler ve $\Omega_{H, 1024} \approx 0.991042$ olur.
:::

::: check chk:kolm-prefix
1. $\{ 0, 10, 110, 111 \}$ kümesi önek içermeyen midir? Kraft eşitsizliğindeki toplamını hesaplayın.
2. $U$'nun tanım kümesi neden önek içermeyen değildir?
3. @thm:kolm-omega-halting teoreminin 3. maddesinde, $\Omega_M$'nin irrasyonel olması nerede kullanılıyor?
:::
