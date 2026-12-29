---
title: Hidra ve Peano aritmetiği
source: content/F13-proof-theory/06-indp-unprovable/05-indp-hydra-unprovable.md
source_hash: "6d740c26"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Her savaş biter ve bunun ispatı $\varepsilon_0$'dan küçük ordinallerin azalmasını kullandı. Kısım 6.3'ten sonra ne geleceğini tahmin edebilirsiniz. Savaşları yürüyüş olan bir strateji arar, uzunluğu Hardy hiyerarşisiyle karşılaştırır ve uzunluğu $\mathsf{PA}$ için çok büyük olan hidralar seçeriz.

## Sağdaki baş

Her düğümde çocukların ordinalleri soldan sağa yükselmiyorsa bir hidra *sıralıdır* deriz. Her hidra, ordinali değişmeden sıralı hâle getirilebilir. O zaman koduna benzer: kökteki dallar, soldan sağa, $\omega^{\alpha_1} + \dots + \omega^{\alpha_k}$ toplamının terimleridir.

*Sağdaki baş*, kökten başlayıp hep son çocuğa giderek bulunur. Herkül, kodu $\alpha \ne 0$ olan sıralı bir hidrada $n$ numaralı aşamada bu başı kessin. Sonraki hidra hangisidir? Şunu gösteriyoruz:
$$ \text{sıralıdır ve kodu şudur: } \beta \text{, eğer } \alpha = \beta + 1, \text{ ve } \alpha[n] \text{, eğer } \alpha \text{ bir limitse.} $$ {#eq:indp-right-cut}
Son terimi $\omega^\delta$ olmak üzere $\alpha = \gamma + \omega^\delta$ olsun. İspat hidranın yüksekliği üzerinde tümevarımladır ve @def:onot-fundamental-sequence tanımının üç durumunu izler.

- $\delta = 0$ ise son dal kökte bir baştır. Gider, hiçbir şey büyümez ve geriye $\gamma$ kalır.
- $\delta = \eta + 1$ ise baş, son dalın son çocuğudur ve büyük ebeveyn köktür. Dal başını kaybeder ve kodu $\eta$ olur. $n$ yeni kopyayla birlikte, kodu $\eta$ olan $n + 1$ dal vardır. Demek ki kod $\gamma + \omega^\eta \cdot (n + 1) = \alpha[n]$'dir. Bu dallar sağda durur ve $\eta$, $\gamma$'nın bütün üslerinden küçüktür, demek ki hidra sıralıdır.
- $\delta$ bir limitse başın büyük ebeveyni son dalın içindedir. Demek ki kesim, kendi başına bir hidra olarak görülen bu dalda bir kesimdir ve hipotez gereğince dalın kodu $\delta[n]$ olur. Yeni kod $\gamma + \omega^{\delta[n]} = \alpha[n]$'dir. $\delta[n] < \delta$ olduğundan hidra sıralıdır.

Demek ki savaş kodlar üzerinde bir yürüyüştür ve aşamanın numarası her adımda büyür:
$$ (\beta + 1, \; n) \; \longrightarrow \; (\beta, \; n + 1) , \qquad (\lambda, \; n) \; \longrightarrow \; (\lambda[n], \; n + 1) \; \text{ şu limitler için: } \lambda . $$ {#eq:indp-battle-step}
Bunu @eq:ptot-hardy-step içindeki Hardy adımlarıyla karşılaştırın. Bir fark vardır: sayı bir limit adımında da büyür. Bu, savaşı uzatır.

$n$ numaralı aşamada, kodu $\alpha$ olan sıralı hidrayla bir savaş başlatın ve Herkül her zaman sağdaki başı kessin. $B_\alpha(n)$, yalnızca kökün kaldığı aşama olsun. (Önceki kısımlarda, indisi bir taban olan $B$ harfi artırmaydı. Bu kısımda indis her zaman bir koddur ve $B_\alpha(n)$ her zaman bir aşamadır.) Adım sayısı $B_\alpha(n) - n$'dir. @eq:indp-battle-step gereğince
$$ B_0(n) = n , \qquad B_{\beta + 1}(n) = B_\beta(n + 1) , \qquad B_\lambda(n) = B_{\lambda[n]}(n + 1) . $$ {#eq:indp-battle}

::: example ex:indp-battle-lengths (Uzunluklar)
$\omega$ için $B_\omega(n) = B_{n + 1}(n + 1) = 2n + 2$ elde ederiz. $\omega \cdot c$ ile bir savaşta terimler sağdan başlayarak birbiri ardına tükenir ve bunların her biri aşamayı $n$'den $2n + 2$'ye götürür. 2 eklersek bu bir iki katına çıkarmadır: $2n + 4 = 2(n + 2)$. Demek ki
$$ B_{\omega \cdot c}(n) = 2^c (n + 2) - 2 , \qquad B_{\omega^2}(n) = B_{\omega \cdot (n + 1)}(n + 1) = 2^{n + 1} (n + 3) - 2 . $$ {#eq:indp-battle-omega}
1 numaralı aşamadan başlayarak $2$, $\omega$, $\omega + 1$, $\omega^2$ ve $\omega^\omega$ hidralarıyla savaşlar $2$, $3$, $5$, $13$ ve $37$ adım sürer. $\omega^2$ ile $1, \dots, 5$ aşamalarından başlayan savaş şu tabloyu verir.

| İlk aşama $n$ | $1$ | $2$ | $3$ | $4$ | $5$ |
| --- | --- | --- | --- | --- | --- |
| Adımlar $B_{\omega^2}(n) - n$ | $13$ | $36$ | $91$ | $218$ | $505$ |
| $H_{\omega^2}(n) - n$ | $6$ | $21$ | $60$ | $155$ | $378$ |

$\omega^\omega$ ile savaş 2 numaralı aşamada $\omega^2$'ye gider ve $1 + 36 = 37$. 2 numaralı aşamada başlarsa ne olur? O zaman hidra 3 numaralı aşamada $\omega^3$, 4 numaralı aşamada $\omega^2 \cdot 4$'tür. Dört kez bir $\omega^2$ terimi tüketilmelidir. İlki $B_{\omega^2}(4) = 222$ numaralı aşamada, ikincisi $225 \cdot 2^{223} - 2$ numaralı aşamada biter ve iki tane daha vardır. @fig:indp-hydra-lengths hâlâ çizilebilen uzunlukları gösterir.
:::

::: figure fig:indp-hydra-lengths {fig=f13-indp-hydra-lengths width=0.95}
1-5 numaralı aşamalardan başlayan savaşların, logaritmik ölçekte adım sayıları. Hidralar $\omega$, $\omega \cdot 2$, $\omega \cdot 3$ ve $\omega^2$'dir. İlk üçü için uzunluk aşamadan aşamaya aynı miktarda büyür. $\omega^2$ için her seferinde iki katından fazla olur.
:::

Tablonun ikinci satırında sayılar daha küçüktür. Bu genel olarak geçerlidir:
$$ B_\alpha(n) \ge H_\alpha(n) \quad \text{şunlar için: bütün kodlar } \alpha \text{ ve bütün } n . $$ {#eq:indp-battle-hardy}
Bunu $\alpha$ üzerinde, bütün $n$ için birlikte tümevarımla ispatlarız. $\alpha = 0$ için iki taraf da $n$'dir. Bir ardıl için $B_{\beta + 1}(n) = B_\beta(n + 1) \ge H_\beta(n + 1) = H_{\beta + 1}(n)$. Bir $\lambda$ limiti için
$$ B_\lambda(n) = B_{\lambda[n]}(n + 1) \ge H_{\lambda[n]}(n + 1) > H_{\lambda[n]}(n) = H_\lambda(n) . $$
İlk eşitsizlik, $\lambda[n] < \lambda$ ve $n + 1$ sayısı için hipotezdir. İkincisi @lem:ptot-hardy-monotone lemmasının 1. maddesidir.

## İspatlanamayan cümle

Bir hidra, kod numarası olan sonlu bir nesnedir; sonlu sayıda adımı olan bir savaş da öyledir. Bir kesim, kod numaraları üzerinde ilkel özyinelemeli bir işlemdir. Demek ki “$h$'den 1 numaralı aşamada başlayan, sağdaki başla yapılan savaş $k$ adım sonra bitmiştir” ifadesi, $\mathsf{PRA}$'nın niceleyicisiz bir $r(h, k) = 0$ formülüdür.
$$ \forall h \, \exists k \; r(h, k) = 0 $$ {#eq:indp-hydra-right}
cümlesi, Herkül'ün 1 numaralı aşamadan başlayan bütün savaşları bu stratejiyle kazandığını söyler. Bütün stratejiler için birlikte, önceki kısmın sonlu sınırını kullanırız. *Her $h$ hidrası için öyle bir $k$ sayısı vardır ki $h$'den 1 numaralı aşamada başlayan her savaş en çok $k$ adım sonra bitmiştir*. Bu da bir aritmetik cümlesidir, çünkü $k$ adımlı savaşlar sonlu sayıda sonlu nesnedir.

::: theorem thm:indp-hydra-unprovable (Hidra ve $\mathsf{PA}$) {lean="none: Mathlib has no Peano arithmetic with its proofs"}
$h_n$, kodu $e_{n + 1} + n$ olan sıralı hidra olsun: $n + 3$ ayrıtlı bir yol ve onun sağında, kökte $n$ baş. $h_n$'den 1 numaralı aşamada başlayan, sağdaki başla yapılan savaş, $F_{\varepsilon_0}(n)$'den büyük bir aşamada biter.

@eq:indp-hydra-right cümlesi doğrudur ve $\mathsf{PA}$ onu ispatlamaz. Bütün stratejiler için olan cümle doğrudur ve $\mathsf{PA}$ onu ispatlamaz.
:::

::: proof
İlk $n$ adım kökteki $n$ başı keser ve hiçbir şey büyümez. O zaman aşama $n + 1$, kod $e_{n + 1} = \omega^{e_n}$'dir. @eq:indp-battle-hardy ve @thm:ptot-hardy gereğince savaşın bittiği aşama
$$ B_{e_{n + 1}}(n + 1) \ge H_{\omega^{e_n}}(n + 1) = F_{e_n}(n + 1) > F_{e_n}(n) = F_{\varepsilon_0}(n) , $$
eşitsizliğini sağlar; son eşitsizlik @thm:ptot-domination teoreminin 2. maddesidir.

$\mathsf{PA}$'nın @eq:indp-hydra-right cümlesini ispatladığını varsayalım. O zaman $\forall n \, \exists k \; r(\hat{h}(n), k) = 0$ cümlesini ispatlar; burada $\hat{h}$ fonksiyon sembolü $h_n$'nin kod numarasını verir. @lem:ptot-search gereğince $k$'yi arayan ve $k + 1$'i yazdıran program $\mathsf{PA}$ içinde ispatlanabilir biçimde tamdır. $k$ adım sonra aşama $k + 1$'dir. Demek ki çıktı en az, savaşın bittiği aşama kadardır ve her $n$ için $F_{\varepsilon_0}(n)$'den büyüktür. Bu, @thm:indp-goodstein teoreminin ispatındaki gibi, @cor:ptot-epsilon sonucunun 1. ve 2. maddeleriyle çelişir.

$\mathsf{PA}$ bütün stratejiler için olan cümleyi ispatlasaydı @eq:indp-hydra-right cümlesini de ispatlardı, çünkü sağdaki baş seçeneklerden biridir. $\mathsf{PA}$ bunu kontrol edebilir. İki cümle de doğrudur: birincisi @thm:indp-hydra-ends gereğince, ikincisi bütün savaşların sonlu ağacıyla yapılan argüman gereğince.
:::

Sağdaki $n$ başın görevi, @thm:indp-goodstein içinde ikinci kulenin görevidir. Aşama $n$'den büyük olana kadar saati çalıştırırlar. Büyük ağaca ancak o zaman dokunulur.

Tek bir $h$ hidrası için durum, tek bir Goodstein dizisi için olduğu gibidir. $\alpha$, $h$'nin ordinali olsun. $\mathsf{PA}$ doğal toplamın yasalarını ispatlar (@prop:onot-arithmetization) ve böylece her kesimin ordinali küçülttüğünü ispatlar. O zaman uygun bir $A$ formülü için $\mathrm{TI}(\alpha + 1, A)$, $h$'den başlayan her savaşın bittiğini gösterir. $\mathsf{PA}$'da olmayan şey, bütün hidralar için ortak bir ispattır.

Yüksekliğe bakın. Yüksekliği en çok 2 olan bütün hidralar için, yani $\omega^\omega$'dan küçük ordinaller için bir ispat yeter, çünkü bütün bu ordinaller bir kodun altındadır. Aynısı 3 yüksekliği, 4 yüksekliği ve her başka sabit yükseklik için doğrudur. $\mathsf{PA}$'nın gücü ancak yükseklik sınırlı değilse tükenir.

::: check chk:indp-hydra-unprovable

1. $\omega + 1$ hidrasıyla 1 numaralı aşamada başlayan savaşı @eq:indp-battle-step ile izleyin.
2. $B_{\omega \cdot 2 + 1}(1)$'i @eq:indp-battle-omega ile hesaplayın.
3. Hidrayı daha büyük bir sayıdaki $H$ ile, yani $B_\alpha(n)$'yi $H_\alpha(n + 1)$ ile karşılaştırsaydık @eq:indp-battle-hardy ispatı nerede bozulurdu?
4. Herkül sıralı bir hidranın her zaman soldaki başını keser. @eq:indp-right-cut size bu savaş hakkında bir şey söyler mi?
:::
