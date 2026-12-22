---
title: Üç periyot ve Li ile Yorke
source: content/N10-dynamical-systems/07-logistic-family/04-logi-li-yorke.md
source_hash: "04996e4a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$3$ periyodu Sharkovskii düzeninde ilk sıradadır ve lojistik ailede en son, $\mu = 1 + \sqrt8$ değerinde ortaya çıkar. Bu kısım orada açılan pencereye ve Li ile Yorke'un teoremine bakar. Li ve Yorke periyot üç durumunu Sharkovskii'den on bir yıl sonra, onun çalışmasını bilmeden buldular ve ondan bir kaos kavramı çıkardılar.

## Üç periyot penceresi

$f_\mu$ dönüşümünün $3$-çevrimleri, $f_\mu^3$ dönüşümünün $f_\mu$'nün sabit bırakmadığı sabit noktalarıdır. $f_\mu^3(x) - x$ polinomunun derecesi $8$'dir. Sabit noktalara karşılık gelen $x (\mu x - (\mu - 1))$ çarpanı bölünüp atılınca derecesi $6$ olan bir $Q_\mu$ polinomu kalır. Bu polinomun kökleri $3$-çevrimlerinin noktalarıdır. Bir bilgisayar cebir sistemi bu polinomun $x$'e göre diskriminantını bulur:
$$ \mu^{30} (\mu^2 - 5\mu + 7)^2 (\mu^2 + \mu + 1)^2 (\mu^2 - 2\mu - 7)^3 . $$
$Q_\mu$'nün kökleri $\mu$ ile birlikte sürekli hareket eder. Gerçek kökler yalnızca çiftler hâlinde, iki kökün buluştuğu ve diskriminantın sıfır olduğu yerde ortaya çıkabilir ya da yok olabilir. İlk iki ikinci dereceden çarpanın gerçek kökü yoktur. Bu yüzden $\mu > 0$ için bu olay yalnızca $\mu^2 - 2\mu - 7 = 0$ olduğunda, yani $\mu = 1 + \sqrt8 = 3.828427$ değerinde olur. $\mu = 3$ için $Q_\mu$ polinomunun gerçek kökü yoktur ve $\mu = 4$ için altı kökün hepsi gerçektir. Bunlar, çadır dönüşümünün $\{ \frac27, \frac47, \frac67 \}$ ve $\{ \frac29, \frac49, \frac89 \}$ olan iki $3$-çevriminin @prop:orb-tent-logistic ile verilen eşlenikliğin altındaki görüntüleridir. $[0, 1]$ dışındaki bir gerçek kök bir çevrim üzerinde olamaz, çünkü yörüngesi $-\infty$'a ıraksar. Bu yüzden $\mu < 1 + \sqrt8$ için $f_\mu$'nün $3$-çevrimi yoktur ve $1 + \sqrt8 < \mu \le 4$ için iki $3$-çevrimi vardır.

$\mu = 1 + \sqrt8$ değerinde $f_\mu^3$ dönüşümünün grafiği köşegene üç noktada değer, $\mu$ büyüdükçe her değme noktası iki kesişime ayrılır. İki yeni çevrimden birinin çarpanı $1$'den büyüktür ve iter. Öteki çarpan olarak $1$ ile başlar, bu çarpan $\mu$ büyüdükçe düşer ve çevrim çeker. Bölüm 5 bu olaya eyer-düğüm çatallanması der. @thm:logi-sharkovskii gereğince dönüşümün o andan sonra her periyotta çevrimi vardır.

@fig:logi-window içindeki resim pencereyi büyütülmüş olarak gösterir. $1 + \sqrt8$ değerinin biraz altında $\frac12$'nin yörüngesi bantlar üzerinde dolaşır. Biraz üstünde çeken $3$-çevrimine yerleşir. Sonra $3$-çevrimi kendi flip çağlayanından geçer: periyotlar $6$, $12$, $24$ ve böyle sürer. Oranlar ana çağlayanla aynıdır ve $3.857$ yakınında bantlar geri döner. Pencerenin üç dalının her biri bütün diyagramın küçük bir kopyasıdır.

::: figure fig:logi-window {fig=n10-logi-window panels=2 width=1.0}
Üç periyot penceresi. (a) $3.82 \le \mu \le 3.86$ için çatallanma diyagramı. @fig:logi-opening içindeki gibi hesaplanmıştır ve $1 + \sqrt8$ işaretlidir (kesikli). Çeken $3$-çevrimi orada ortaya çıkar, $3.8415$ yakınında $6$ periyoduna ikilenir ve bantlar $3.857$ yakınında geri döner. (b) Orta dal, $0.44 \le x \le 0.56$, büyütülmüş hâlde. @fig:logi-opening içindeki çağlayanı küçük ölçekte tekrarlar.
:::

Başka periyotların pencereleri $\mu_\infty$ ötesinde her yerdedir. `logistic` paketinin testleri $\mu = 3.74$ değerinde bir $5$-çevrimi bulur. Bu çevrim, $3.738$ yakınında açılan bir $5$ periyodu penceresindedir. Graczyk, Świątek ve Lyubich'in 1997 tarihli bir teoremine göre, çeken bir çevrimi olan parametreler $[0, 4]$ içinde yoğundur.

## Karışık kümeler

Pencerenin içinde $f_\mu$'nün, @thm:logi-period-three gereğince, her periyotta çevrimi vardır ama resim yalnızca çeken $3$-çevrimini gösterir. Öteki çevrimler iter ve yörüngeler onların yakınından yalnızca bir süre geçer. Li ve Yorke, periyodu üç olan bir noktası bulunan bir dönüşümün her zaman hiç yerleşmeyen yörüngelerden oluşan geniş bir kümesi olduğunu gösterdi, ama bu yörüngeler bir resimde görünmeyebilir [@li1975].

::: definition def:logi-scrambled (Karışık küme)
$f$, bir $I$ aralığını kendi içine götüren sürekli bir dönüşüm olsun. Bir $S \subseteq I$ kümesindeki her $x \ne y$ için şu koşullar sağlanıyorsa $S$ kümesine $f$ için **karışık küme** (scrambled set) denir:
$$ \limsup_{n \to \infty} |f^n(x) - f^n(y)| > 0 \quad \text{ve} \quad \liminf_{n \to \infty} |f^n(x) - f^n(y)| = 0 . $$
:::

Karışık bir kümeden alınan iki yörünge istenildiği kadar birbirine yaklaşır, sonra yine ayrılır ve bu sonsuza kadar sürer. Karışık bir kümenin en çok bir noktasının yörüngesi bir çevrime yakınsar. Aynı çevrime aynı fazda yakınsayan iki yörüngede $|f^n(x) - f^n(y)| \to 0$ olur. Farklı çevrimlere ya da bir çevrime farklı fazda yakınsayan iki yörünge ayrı kalır, bu yüzden $\liminf$ pozitiftir.

::: theorem thm:logi-li-yorke (Li ve Yorke)
$f$, periyodu $3$ olan bir noktası bulunan ve bir $I$ aralığını kendi içine götüren sürekli bir dönüşüm olsun. O zaman

1. $f$'nin her $n \ge 1$ için asal periyodu $n$ olan bir noktası vardır;
2. sayılamaz bir karışık küme $S \subseteq I$ vardır ve her $x \in S$ ile her periyodik $p$ noktası için
$$ \limsup_{n \to \infty} |f^n(x) - f^n(p)| > 0 . $$
:::

Birinci madde @thm:logi-period-three teoremidir. İkinci maddenin ispatı aynı örten $I$ ve $J$ aralıklarını kullanır. Örtme çizgesindeki geniş bir döngü ailesinin her dizisi için, yörüngesi döngüyü izleyen bir nokta kurar. @exr:logi-li-yorke-chaos alıştırması bu yolu izler. Li ve Yorke sonuca kaos dedi ve makalelerinin başlığı olan “Period three implies chaos”, bu sözcüğe matematikteki kullanımını verdi.

Teorem kaç yörüngenin karışık olduğu hakkında hiçbir şey söylemez. $f_\mu$'nün, $\mu = 3.835$ değerinde olduğu gibi, çeken bir çevrimi olduğunda, $[0, 1]$ içindeki hemen her noktanın yörüngesi, uzunluk anlamında, ona yakınsar [@demelo1993]. Karışık küme vardır ama uzunluğu $0$'dır ve rastgele nokta seçen bir bilgisayar onu hiç görmez. Bölüm 10, kaç yörüngenin ayrıldığını ölçen daha güçlü kaos kavramlarını ele alır.

::: check chk:logi-li-yorke
1. $\mu = 3.835$ için $f_\mu$'nün hangi periyotları vardır? Çevrimlerinden hangileri çeker?
2. $x$ ve $y$, $f_{3.2}$'nin $2$-çevriminin iki noktası olmak üzere, $\{ x, y \}$ kümesi karışık bir küme midir?
3. Asal periyodu $5$ olan bir noktası bulunan bir aralık dönüşümü @thm:logi-li-yorke teoreminin varsayımını sağlar mı?
:::
