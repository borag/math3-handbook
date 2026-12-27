---
title: "Taban değişimi"
source: content/G13-schemes/04-fibre-products/05-fpr-base-change.md
source_hash: "9678c616"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Yeni bir taban

$X \times_S Y$ çarpımında iki çarpanın hakları eşittir. Sık sık onlara farklı roller veririz. $X$'i ilgilendiğimiz nesne olarak tutar ve öteki çarpanı tabanı değiştirmek için kullanırız.

::: definition def:fpr-base-change (Taban değişimi)
$X$ bir $S$-şeması ve $S' \to S$ bir morfizma olsun. $X$ için $S'$'ye **şemanın taban değişimi** (base change of a scheme), yapı morfizması ikinci izdüşüm olan $X_{S'} = X \times_S S'$ $S'$-şemasıdır. $S' = \operatorname{Spec} A$ için $X_A$ yazarız. Bir $u : X \to Y$ $S$-morfizması $u_{S'} = u \times \mathrm{id}_{S'} : X_{S'} \to Y_{S'}$ $S'$-morfizmasını verir.
:::

::: lean def:fpr-base-change
:::

$T$ bir $S'$-şeması olsun. Bir $T \to X_{S'}$ $S'$-morfizması, bir $T \to X$ $S$-morfizması ile $T \to S'$ yapı morfizmasının bir ikilisidir. Demek ki
$$ \operatorname{Hom}_{S'}(T, X_{S'}) = \operatorname{Hom}_S(T, X) . $$ {#eq:fpr-base-change}
Taban değişiminin, değerleri $S'$-şemalarında olan noktaları $X$'inkilerle aynıdır. Denklemlerle verilen bir $S$-şeması için $X_{S'}$ aynı denklemlerle verilir. Gerçekten, $X = \operatorname{Spec} R[x_1, \dots, x_n]/(F_1, \dots, F_r)$ ve $R \to R'$ için @thm:tnsm-right-exact gereğince $X_{R'} = \operatorname{Spec} R'[x_1, \dots, x_n]/(F_1, \dots, F_r)$'dir.

::: example ex:fpr-three-changes (Taban değişiminin üç kullanımı)
1. *$p$ modülünde indirgeme.* $\mathbb{Z}$ üzerindeki bir $X$ şeması için $X_{\mathbb{F}_p}$ taban değişimi $p$ üzerindeki liftir. Bileşik bir $m$ için $\mathbb{Z}/m$ halkası da bir $X_{\mathbb{Z}/m}$ taban değişimi verir, ama bu bir lif değildir. $C$ çemberi için $C_{\mathbb{Z}/6}$ şeması $C_{\mathbb{F}_2}$ ve $C_{\mathbb{F}_3}$'ün ayrık birleşimidir. $C_{\mathbb{Z}/4}$ şemasının noktaları $C_{\mathbb{F}_2}$'ninkilerle aynıdır ve fonksiyonları daha çoktur.
2. *Cismin genişletilmesi.* Bir $k$ cismi üzerindeki bir $X$ şeması ve $k$ üzerindeki bir $K$ cismi için $X_K$'yi elde ederiz. $k$'nin sonlu bir $K$ Galois genişlemesi için Galois grubu $X_K$ üzerinde ikinci çarpan aracılığıyla etki eder. $X_K \to X$ izdüşümü, bir noktanın hangi eşlenik olduğunu unutur. $k = \mathbb{R}$ için $\mathbb{A}^1_{\mathbb{R}}$'nin kalan sınıfı cismi $\mathbb{C}$ olan bir noktasının üstünde iki nokta, $z$ ve $\bar z$, vardır.
3. *İki lif.* $R$, maksimal ideali $(\pi)$, kalan sınıfı cismi $\kappa$ ve kesirler cismi $K$ olan bir ayrık değerleme halkası olsun. $\operatorname{Spec} R$ şemasının iki noktası vardır. Demek ki bir $X$ $R$-şemasının iki lifi vardır: bir açık alt şema olan $X_K$ *jenerik lifi* ve $X_\kappa$ *özel lifi*.
:::

Özel lif yalnızca jenerik life değil, denklemlere de bağlı olabilir.

::: example ex:fpr-two-models (Jenerik lifi aynı olan iki aile)
$R = \mathbb{Z}_{(5)}$, $X = \operatorname{Spec} R[x, y]/(xy - 1)$ ve $X' = \operatorname{Spec} R[x, y]/(xy - 5)$ olsun. $\mathbb{Q}$ üzerinde $y \mapsto 5y$ yerine koyması jenerik liflerin bir izomorfizmasını verir. $X$'in özel lifi, $\mathbb{F}_5$ üzerinde bir noktası çıkarılmış doğrudur. $X'$'nün özel lifi $xy = 0$ eğrisi, yani iki doğrudur. Demek ki $\mathbb{Q}$ üzerindeki bir eğrinin $5$ modülünde belirli, tek bir indirgemesi yoktur. Önce denklemleri, yani $\mathbb{Z}_{(5)}$ üzerinde bu jenerik life sahip bir şemayı seçmelisiniz.
:::

## Taban değişimi altında korunan özellikler

Morfizmaların bir özelliği için, bu özelliği taşıyan her $X \to S$ ve her $S' \to S$ için $X_{S'} \to S'$ morfizması da özelliği taşıyorsa, özellik *taban değişimi altında korunur* deriz. Böyle bir özellik $X \to S$'den bütün liflere geçer. Ve evrensel bir nesne onu taşıyorsa, ondan gelen bütün nesneler onu taşır. Tablo bu cildin cevaplarını toplar.

| $X \to S$'nin özelliği | Korunur mu? | Nerede |
| --- | --- | --- |
| örten | evet | @exr:fpr-surjective |
| birebir | hayır | @exr:fpr-universally-injective |
| açık daldırma | evet | @ex:fpr-open-intersection |
| kapalı daldırma | evet | @prop:fpr-immersions |
| kuazi kompakt, afin, sonlu tipli, sonlu | evet | Bölüm 5 |
| ayrılmış, has | evet | Bölüm 6 |
| pürüzsüz | evet | Bölüm 10 |
| düz | evet | Bölüm 11 |
| bütün lifler indirgenmiş | hayır | @ex:fpr-fields |
| bütün lifler indirgenemez ya da bağlantılı | hayır | @sec:fpr-geometric |

Son iki satır taban değişimi kavramının kusurları değildir. “İndirgenmiş” ve “indirgenemez”in aileler için yanlış koşullar olduğunu gösterirler. Doğru olanları @sec:fpr-geometric verir.

Bir $S'' \to S' \to S$ zinciri $(X_{S'})_{S''} = X_{S''}$ verir, çünkü ikisinin de noktaları, $X$'in değerleri $S''$-şemalarında olan noktalarıdır. Bu, geri çekme karelerinin yapıştırılmasıdır (@prop:lim-pasting). Özel olarak $X_{S'}$'nün $s' \in S'$ üzerindeki lifi yalnızca $X$'in, $s'$'nün $s$ görüntüsü üzerindeki lifine ve $\kappa(s) \to \kappa(s')$ genişlemesine bağlıdır (@exr:fpr-pasting).

::: check chk:fpr-base-change
1. $X = \operatorname{Spec}\mathbb{Z}[x]/(x^2 - 5)$ olsun. $X_{\mathbb{F}_5}$, $X_{\mathbb{Z}/25}$ ve $X_{\mathbb{Q}}$'yu bulun. Bunların hangileri indirgenmiştir?
2. $U \subseteq S$ açık ve $S' \to S$, görüntüsü $U$'da olan bir morfizma olsun. $X_{S'}$ ile $(X_U)_{S'}$'yü karşılaştırın.
3. $\mathbb{Z}_{(5)}$ üzerinde, jenerik lifi @ex:fpr-two-models örneğindekilere izomorf olan ve özel lifi indirgenmiş olmayan üçüncü bir şema verin.
:::
