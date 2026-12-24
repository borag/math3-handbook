---
title: Kontrastlar ve çoklu karşılaştırmalar
source: content/P2-statistics/11-analysis-of-variance/04-anova-contrasts.md
source_hash: "0dcb89aa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$F$ testi gübrelerin birbirinden farklı olduğunu söyler, hangilerinin farklı olduğunu söylemez. Canan'ın dört gübresi iki bileşenden oluşur: A'da hiçbiri yok, B'de azot var, C'de potas var, D'de ikisi de var. Canan azotun etkisini, potasın etkisini ve çiftler arasındaki altı farkı bilmek istiyor. Bunların her biri grup ortalamalarının bir doğrusal bileşimidir.

## Kontrastlar

::: definition def:anova-contrast (Kontrast)
$\sum_i c_i = 0$ olmak üzere $\psi = \sum_i c_i\mu_i$ biçimindeki bir ifadeye grup ortalamalarının bir **kontrast**ı (contrast) denir. Kestirimi $\hat\psi = \sum_i c_i\overline{Y}_{i\cdot}$ olur.
:::

::: lean def:anova-contrast
:::

$\sum_i c_i = 0$ olduğu için bir kontrast $\mu$'ye bağlı değildir: $\psi = \sum_i c_i\alpha_i$. $\mu_2 - \mu_1$ farkı $c = (-1, 1, 0, 0)$ olan bir kontrasttır. Azotun etkisi olan $\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$ de öyledir. Grup ortalamaları bağımsızdır ve varyansları $\frac{\sigma^2}{n_i}$'dir. Bu yüzden $\hat\psi$ yansızdır ve varyansı $\sigma^2\sum_i \frac{c_i^2}{n_i}$ olur.

::: proposition prop:anova-contrast-interval (Bir kontrast için aralık)
@def:anova-one-way-model modeli altında, $s^2 = \operatorname{MSW}$ için şu doğrudur:
$$ T = \frac{\hat\psi - \psi}{s\sqrt{\sum_i c_i^2/n_i}} \sim t(N - k) , $$
Ayrıca $\hat\psi \pm t_{N-k,\alpha/2}\, s\sqrt{\sum_i c_i^2/n_i}$ aralığı $\psi$ için $1 - \alpha$ düzeyinde bir güven aralığıdır.
:::

::: proof
$\hat\psi$, normal grup ortalamalarının doğrusal bir fonksiyonudur. Bu yüzden $U = \frac{\hat\psi - \psi}{\sigma\sqrt{\sum_i c_i^2/n_i}} \sim \mathcal{N}(0, 1)$ olur. @thm:anova-f-null gereğince $V = \frac{(N - k)s^2}{\sigma^2} \sim \chi^2(N - k)$ ve $V$ grup ortalamalarından, dolayısıyla $U$'dan bağımsızdır. Bu durumda $T = \frac{U}{\sqrt{V/(N - k)}}$ değişkeni, @def:sdist-t içindeki $t(N - k)$ dağılımına sahiptir.
:::

::: lean prop:anova-contrast-interval
:::

## Ortogonal kontrastlar

$\sum_i \frac{c_id_i}{n_i} = 0$ ise $c$ ve $d$ kontrastları ortogonaldir. Grup büyüklükleri eşitse bu, $c$ ve $d$ için alışılmış ortogonalliktir.

::: proposition prop:anova-orthogonal-contrasts (Ortogonal kontrastlar kareler toplamını ayırır)
Normal model altında:

1. iki ortogonal kontrastın kestirimleri bağımsızdır;
2. $c^{(1)}, \ldots, c^{(k-1)}$ ikişer ikişer ortogonal kontrastlarsa $\operatorname{SSB} = \sum_{l=1}^{k-1} \operatorname{SS}_l$ olur. Burada $\operatorname{SS}_l = \frac{\hat\psi_l^2}{\sum_i (c^{(l)}_i)^2/n_i}$'dir.
:::

::: proof
Bir $c$ kontrastı için $\mathbf{v}_c$, $\mathbb{R}^N$ içinde $i$. grubun her yerinde $\frac{c_i}{n_i}$ elemanına sahip vektör olsun. O zaman $\hat\psi_c = \mathbf{v}_c^{\mathsf T}\mathbf{Y}$ olur. $\mathbf{v}_c$ vektörü gruplar üzerinde sabittir, bu yüzden $V_T$ içindedir. Ayrıca $\mathbf{v}_c^{\mathsf T}\mathbf{1} = \sum_i c_i = 0$ olduğundan @thm:anova-f-null ispatındaki $L$ uzayındadır. Ayrıca $\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = \sum_i \frac{c_id_i}{n_i}$ olur.

1. $\operatorname{Cov}(\hat\psi_c, \hat\psi_d) = \sigma^2\mathbf{v}_c^{\mathsf T}\mathbf{v}_d = 0$. İkili normaldir, bu yüzden kestirimler bağımsızdır (@thm:sdist-mvn-independence).
2. $\operatorname{SS}_l = \frac{(\mathbf{v}_l^{\mathsf T}\mathbf{Y})^2}{\lVert\mathbf{v}_l\rVert^2}$, $\mathbf{Y}$'nin $\mathbf{v}_l$ doğrusu üzerindeki izdüşümünün uzunluğunun karesidir. $k - 1$ tane ortogonal $\mathbf{v}_l$ vektörü, boyutu $k - 1$ olan $L$'yi gerer. Böylece $\operatorname{SS}_l$ değerlerinin toplamı, $L$ üzerindeki izdüşümün uzunluğunun karesidir ve bu $\operatorname{SSB}$'dir.
:::

::: lean prop:anova-orthogonal-contrasts
:::

::: example ex:anova-factorial-contrasts (Azot ve potas)
$n_i = 5$ ve $s^2 = 3$ için şu üç ortogonal kontrastı alın:
$$ \text{azot: } \tfrac12(-1, 1, -1, 1), \qquad \text{potas: } \tfrac12(-1, -1, 1, 1), \qquad \text{ikisi birlikte: } \tfrac12(1, -1, -1, 1) . $$
Kestirimler $\hat\psi = 4$, 1 ve 0 kg'dır ve her birinin standart hatası $\sqrt{3 \cdot 1/5} = 0.775$'tir. Kareler toplamları $\frac{16}{0.2} = 80$, 5 ve 0'dır ve toplamları $\operatorname{SSB} = 85$ eder. Azot için 16 serbestlik derecesinde $t = 5.16$ bulunur. Potas için $t = 1.29$ bulunur ve iki bileşen etkileşmez. Her kareler toplamının bir serbestlik derecesi vardır ve kendi $F$ testini verir.
:::

## Aynı anda birçok kontrast

@prop:anova-contrast-interval içindeki her aralık $1 - \alpha$ düzeyindedir, ama aralıklardan oluşan bir ailenin düzeyi bu değildir. Üç yöntem, aynı anda geçerli olan aralıklar verir.

*Bonferroni.* Önceden belirlenmiş $m$ kontrast için $t_{N-k,\alpha/2}$ yerine $t_{N-k,\alpha/(2m)}$ kullanın. @prop:cint-bonferroni gereğince ailenin düzeyi en az $1 - \alpha$'dır.

*Tukey.* Grup büyüklükleri eşit ve $n$ iken ortalamaların tüm $\binom{k}{2}$ farkı için studentlaştırılmış açıklık dağılımı kullanılır. $Z_1, \ldots, Z_k$ bağımsız $\mathcal{N}(0, 1)$ olsun ve $V \sim \chi^2(\nu)$ bunlardan bağımsız olsun. $Q = \frac{\max_i Z_i - \min_i Z_i}{\sqrt{V/\nu}}$ değişkeninin dağılımı $k$ ve $\nu$ parametreli studentlaştırılmış açıklık dağılımıdır ve $q_{k,\nu,\alpha}$ onun üst $\alpha$ noktasıdır.

::: proposition prop:anova-tukey (Tukey aralıkları) {lean="none: the quantile of the studentized range is defined by this law; the module has no law of the studentized range"}
Normal model altında, her biri $n$ birimlik $k$ grup için, $s^2 = \operatorname{MSW}$ ve $\nu = k(n - 1)$ ile şu eşitlik geçerlidir:
$$ \mathbb{P}\Big(|(\overline{Y}_{i\cdot} - \overline{Y}_{j\cdot}) - (\mu_i - \mu_j)| \le q_{k,\nu,\alpha}\frac{s}{\sqrt n} \text{ şu değerlerin her biri için: } i < j\Big) = 1 - \alpha . $$
:::

::: proof
$Z_i = \frac{\sqrt n(\overline{Y}_{i\cdot} - \mu_i)}{\sigma}$ bağımsız $\mathcal{N}(0, 1)$ olsun ve $V = \frac{\nu s^2}{\sigma^2} \sim \chi^2(\nu)$ olsun. @thm:anova-f-null gereğince $V$, bunlardan bağımsızdır. $|Z_i - Z_j|$ değerlerinin en büyüğü $\max_i Z_i - \min_i Z_i$'dir. Bu yüzden bütün eşitsizlikler ancak ve ancak $Q \le q_{k,\nu,\alpha}$ ise geçerlidir.
:::

$Q$'nun dağılımının kapalı bir formu yoktur. Dağılım fonksiyonu bir çift integraldir ve tablolar ve programlar onu sayısal olarak hesaplar. Bu aralıklara **Tukey yöntemi** (Tukey's method) denir. $k = 4$ ve $\nu = 16$ için $q_{4,16,0.05} = 4.046$'dır.

*Scheffé.* Veriye bakıldıktan sonra seçilenler dahil, tüm kontrastlar için aynı anda geçerli olan yönteme **Scheffé yöntemi** (Scheffé's method) denir.

::: theorem thm:anova-scheffe (Scheffé aralıkları)
Normal model altında, $s^2 = \operatorname{MSW}$ ve $S^2 = (k - 1)F_{k-1,N-k,\alpha}$ ile şu eşitlik geçerlidir:
$$ \mathbb{P}\Big(|\hat\psi_c - \psi_c| \le S\, s\sqrt{\textstyle\sum_i c_i^2/n_i} \text{ şu kontrastların her biri için: } c\Big) = 1 - \alpha . $$
:::

::: proof
$D_i = \overline{Y}_{i\cdot} - \mu_i$ ve $\overline{D} = \frac1N\sum_i n_iD_i$ olsun. $\sum_i c_i = 0$ olduğundan $\hat\psi_c - \psi_c = \sum_i c_iD_i = \sum_i \frac{c_i}{\sqrt{n_i}} \cdot \sqrt{n_i}(D_i - \overline{D})$ olur. Cauchy-Schwarz eşitsizliği (@thm:cauchy-schwarz) gereğince şu eşitsizlik geçerlidir:
$$ (\hat\psi_c - \psi_c)^2 \le \Big(\sum_i \frac{c_i^2}{n_i}\Big) \sum_i n_i(D_i - \overline{D})^2 , $$
Eşitlik, bir kontrast olan $c_i = n_i(D_i - \overline{D})$ için sağlanır. Bu yüzden şu eşitlik geçerlidir:
$$ \max_c \frac{(\hat\psi_c - \psi_c)^2}{s^2\sum_i c_i^2/n_i} = \frac{\sum_i n_i(D_i - \overline{D})^2}{s^2} = (k - 1)F^* , $$
Burada $F^*$, $Y_{ij} - \mu_i$ verisinin $F$ istatistiğidir. Bu veri, bütün etkilerin 0 olduğu modele uyar ve aynı $\operatorname{SSW}$'ye sahiptir. @thm:anova-f-null gereğince $F^* \sim F(k - 1, N - k)$ olur. Bütün aralıklar ancak ve ancak $F^* \le F_{k-1,N-k,\alpha}$ ise geçerlidir.
:::

::: lean thm:anova-scheffe
:::

@fig:anova-scheffe ispatı üç grup için çiziyor. İspat ayrıca şunu da gösterir: $F$ testi $H_0$'ı ancak ve ancak en az bir kontrastın Scheffé aralığı 0'ı içermiyorsa reddeder.

::: figure fig:anova-scheffe {fig=p2-anova-scheffe width=0.6}
$k = 3$ grup için Scheffé sınırı. Kontrastlar bir düzlem oluşturur ve her $\frac{\hat\psi_c - \psi_c}{\sigma\sqrt{\sum_i c_i^2/n_i}}$ istatistiği, tek bir $\mathbf{w}$ vektörünün $c$ yönü üzerindeki izdüşümüdür. Bütün izdüşümler en çok $\lVert\mathbf{w}\rVert$ kadardır ve $\lVert\mathbf{w}\rVert^2$, $\chi^2(2)$ dağılımına sahiptir. Yarıçapı $\sqrt{\chi^2_{2,0.05}} = 2.45$ olan çember bütün yönleri aynı anda sınırlar.
:::

::: example ex:anova-lan-pairs (Canan'ın altı farkı)
Bir farkın standart hatası $s\sqrt{2/5} = 1.095$ kg'dır. $\%95$'lik aralıkların yarı genişlikleri şöyledir: düzeltmesiz tek bir aralık için $t_{16,0.025} \cdot 1.095 = 2.32$, $m = 6$ ile Bonferroni için $3.30$, Tukey için $\frac{4.046}{\sqrt2} \cdot 1.095 = 3.13$ ve Scheffé için $\sqrt{3 \cdot 3.239} \cdot 1.095 = 3.41$. $B - A = 4$, $D - A = 5$ ve $D - C = 4$ farkları bunların hepsini aşar. $B - C = 3$ yalnızca düzeltme yapılmazsa anlamlıdır (@fig:anova-contrasts).
:::

::: figure fig:anova-contrasts {fig=p2-anova-contrasts width=1}
Canan'ın ortalamalarının altı farkı ve $\%95$'lik aralıkları: düzeltmesiz $t$, Bonferroni, Tukey ve Scheffé, her grupta soldan sağa. Dikey çizgi 0'dır. Ortalama çiftleri için Tukey aralıkları, eşzamanlı üç yöntem arasında en kısa olanlardır.
:::

Ortalama çiftleri için Tukey yöntemi üçünün en iyisidir. Önceden belirlenmiş birkaç kontrast için Bonferroni kazanır. Scheffé genelliğinin bedelini öder, ama üçü arasında, veriye bakıldıktan sonra seçilen kontrastlara izin veren tek yöntem odur.

::: example ex:anova-lan-holm (Altı çift üzerinde Holm yöntemi)
Canan aralık değil test istiyorsa, @alg:hyt-holm içindeki [[holm-procedure|Holm yöntemi]] Bonferroni'den daha çok hipotez reddeder ve aile bazında hata düzeyini korur. 16 serbestlik derecesindeki altı $t$ istatistiğinin iki yönlü p-değerleri şöyledir: $D - A$ için 0.0003, $B - A$ ve $D - C$ için 0.0022, $B - C$ için 0.015, $C - A$ ve $D - B$ için 0.37. Holm bunları sırayla $\frac{0.05}{6}$, $\frac{0.05}{5}$, $\frac{0.05}{4}$, $\frac{0.05}{3}$ ve $\frac{0.05}{2}$ ile karşılaştırır. İlk dördü sınırlarının altındadır ve $0.37 > 0.025$ yöntemi durdurur. Böylece Holm, @ex:anova-lan-pairs aralıklarının kaçırdığı $B - C$ farkını da bulur. Bedeli, Holm'un her fark için bir aralık vermemesidir.
:::

::: pitfall pit:anova-data-snooping (Veriye bakıldıktan sonra seçilen kontrastlar)
Canan $B$ ve $D$'nin yüksek olduğunu görür ve $\frac12(\mu_B + \mu_D) - \frac12(\mu_A + \mu_C)$ kontrastını sade bir $t$ aralığıyla test eder. Kontrast büyük olduğu için seçildi, bu yüzden aralığının kapsaması belirtilenden düşüktür. Veride bulunan bir kontrast için Scheffé aralığını kullanın.
:::

::: check chk:anova-contrasts
1. $c = (1, 1, -2)$ bir kontrast mıdır? $n_1 = n_2 = n_3$ iken $(1, -1, 0)$ ile ortogonal midir?
2. $k = 3$, $n_i = 4$ ve $s^2 = 2$ ile $\hat\mu_1 - \hat\mu_2$'nin standart hatasını bulun.
3. $k = 4$ ve $N - k = 16$ iken hangi çarpan daha büyüktür: $t_{16,0.05/12} = 3.008$ mi, $\sqrt{3F_{3,16,0.05}} = 3.117$ mi? Hangi yöntem onu kullanır?
:::
