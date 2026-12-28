---
title: Çoklu erişim kanalı
source: content/P5-information-theory/12-multiuser-channels/02-mbch-mac.md
source_hash: "34bc5afd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu bölümde, bir kısım başka bir şey söylemedikçe, bütün alfabeler sonludur ve boş değildir. İki göndericili bir kanalın her harf *çifti* için bir olasılık satırı vardır.

::: definition def:mbch-mac (Çoklu erişim kanalı, kapasite bölgesi) {lean="none: not in Mathlib"}
Ayrık belleksiz bir **çoklu erişim kanalı** (multiple access channel), bütün $x_1 \in \mathcal{X}_1$ ve $x_2 \in \mathcal{X}_2$ için $\sum_y W(y \mid x_1, x_2) = 1$ olan bir $W(y \mid x_1, x_2) \ge 0$ tablosudur. Uzunluğu $n$ olan iki girdi kelimesi verildiğinde $n$ çıktı bağımsızdır ve $Y_i$'nin dağılımı $W(\cdot \mid x_{1i}, x_{2i})$'dir.

Bir $(n, M_1, M_2)$ kodunun her $m_1 \in \{1, \ldots, M_1\}$ için bir $x_1^n(m_1)$ kelimesi, her $m_2 \in \{1, \ldots, M_2\}$ için bir $x_2^n(m_2)$ kelimesi ve her $y^n$'yi bir $(\hat m_1, \hat m_2)$ sayı çiftine gönderen bir çözücüsü vardır. Çözücü vazgeçebilir de; bunu $(0, 0)$ çifti olarak yazarız. $m_1$ ve $m_2$ mesajları bağımsızdır ve düzgün dağılır. Kodun *ortalama hatası* şudur:
$$ e = \mathbb{P}\big( (\hat m_1, \hat m_2) \ne (m_1, m_2) \big) . $$ {#eq:mbch-average-error}

$R_1, R_2 \ge 0$ olan bir $(R_1, R_2)$ çifti şu durumda *ulaşılabilir*dir: her $n \ge 1$ için $M_1 \ge 2^{n R_1}$ ve $M_2 \ge 2^{n R_2}$ olan bir $(n, M_1, M_2)$ kodu vardır ve bu kodların ortalama hataları $n \to \infty$ için 0'a yakınsar. Bütün ulaşılabilir çiftlerin kümesinin kapanışına **kapasite bölgesi** (capacity region) denir.
:::

$M_1$, $M_2$ sayıları ve kodlar $n$'ye bağlıdır. Bütün büyük $n$'ler için kodlar yeterlidir, çünkü sonlu sayıda $n$ için herhangi bir kod işe yarar. Gönderici 1, $m_2$'yi bilmez; gönderici 2 de $m_1$'i bilmez. İki kelime listesinin her birinin indis olarak yalnızca bir numarasının olması bundandır. Bu yüzden $x_1^n(m_1)$ ve $x_2^n(m_2)$ girdileri bağımsız rastgele kelimelerdir. Bütün bölüm bu olguya dayanır.

$(R_1, R_2)$ ulaşılabilirse $0 \le R_1' \le R_1$ ve $0 \le R_2' \le R_2$ olan her $(R_1', R_2')$ çifti de aynı kodlarla ulaşılabilirdir. Demek ki bölge her noktasıyla birlikte, bu nokta ile eksenler arasındaki bütün dikdörtgeni içerir.

## Beşgen

$X_1$ ve $X_2$ bağımsız ve dağılımları herhangi $p_1$ ve $p_2$ olsun, $Y$ de çıktı olsun. Bunlara üç sayı aittir:
$$ a = I(X_1; Y \mid X_2) , \qquad b = I(X_2; Y \mid X_1) , \qquad c = I(X_1, X_2; Y) . $$ {#eq:mbch-three-bounds}
$a$ sayısı, $X_2$ bilindiğinde çıktının $X_1$ hakkında söylediğidir. Demek ki $X_2$'yi alıcının kulağına bağıran dost bir yardımcı, gönderici 1'e $a$ bit bırakır. $c$ sayısı, çıktının iki harf hakkında birlikte söylediğidir. Bu, oranlar için üç sınır akla getirir ve bunlar düzlemden bir beşgen keser.

::: lemma lem:mbch-pentagon (Beşgen) {lean="none: Mathlib has convexHull, but not this statement"}
1. Bağımsız $X_1$ ve $X_2$ için @eq:mbch-three-bounds içindeki sayılar şunu sağlar:
$$ \max(a, b) \le c \le a + b . $$ {#eq:mbch-three-order}
2. $a, b, c \ge 0$, @eq:mbch-three-order koşulunu sağlayan herhangi sayılar olsun ve $\mathcal{P}(a, b, c)$, aşağıdaki koşulu sağlayan bütün $(r_1, r_2)$ çiftlerinin kümesi olsun:
$$ 0 \le r_1 \le a , \qquad 0 \le r_2 \le b , \qquad r_1 + r_2 \le c . $$ {#eq:mbch-pentagon}
O zaman $\mathcal{P}(a, b, c)$, $(0, 0)$, $(a, 0)$, $(a, c - a)$, $(c - b, b)$ ve $(0, b)$ beş noktasının dışbükey örtüsüdür.
3. $i = 1, \ldots, k$ için $a_i, b_i, c_i \ge 0$, @eq:mbch-three-order koşulunu sağlasın ve $\lambda_i \ge 0$ sayılarının toplamı 1 olsun. O zaman $\mathcal{P}\big( \sum_i \lambda_i a_i, \sum_i \lambda_i b_i, \sum_i \lambda_i c_i \big)$ kümesinin her noktası, $q_i \in \mathcal{P}(a_i, b_i, c_i)$ noktalarıyla $\sum_i \lambda_i q_i$ biçimindedir.
:::

::: proof
*Madde 1.* İki sırada da @thm:mutu-chain-rule gereğince
$$ c = I(X_2; Y) + a = I(X_1; Y) + b . $$ {#eq:mbch-corner-chain}
Demek ki $c \ge a$ ve $c \ge b$'dir. $X_1$ ve $X_2$ bağımsız olduğundan @eq:mutu-independent-condition, $I(X_2; Y) \le I(X_2; Y \mid X_1) = b$ verir. Buradan $c \le a + b$'dir.

*Madde 2.* Beş nokta @eq:mbch-pentagon koşulunu sağlar: $0 \le c - a \le b$ ve $0 \le c - b \le a$ kullanın. Küme dışbükeydir, demek ki bunların örtüsünü içerir. Şimdi kümenin bir $(r_1, r_2)$ noktasını alın. $r_1 \le c - b$ ise nokta, köşeleri $(0, 0)$, $(c - b, 0)$, $(c - b, b)$ ve $(0, b)$ olan dikdörtgendedir. İkinci köşe $(0, 0)$ ile $(a, 0)$ arasındadır. $r_1 > c - b$ ise $0 \le r_2 \le c - r_1$'dir, demek ki nokta $(r_1, 0)$ ile $(r_1, c - r_1)$ arasındadır. Bu iki noktadan birincisi $(0, 0)$ ile $(a, 0)$ arasındadır. İkincisinin toplamı $c$'dir ve $(c - b, b)$ ile $(a, c - a)$ arasındadır.

*Madde 3.* $a = \sum_i \lambda_i a_i$ olsun, $b$ ve $c$ de aynı biçimde tanımlansın. Madde 2 gereğince $\mathcal{P}(a, b, c)$'nin bir $r$ noktası, beş $v_j$ köşesinin, toplamı 1 olan $t_j \ge 0$ ağırlıklarıyla bir $\sum_{j=1}^5 t_j v_j$ ortalamasıdır. Her köşe $(a, b, c)$'ye doğrusal olarak bağlıdır. Demek ki $v_j = \sum_i \lambda_i v_{ij}$'dir; burada $v_{ij}$, $\mathcal{P}(a_i, b_i, c_i)$'nin köşesidir. $q_i = \sum_j t_j v_{ij}$ koyun. O zaman $q_i \in \mathcal{P}(a_i, b_i, c_i)$ ve $\sum_i \lambda_i q_i = r$'dir.
:::

@eq:mbch-corner-chain gereğince iki üst köşe şunlardır:
$$ \big( I(X_1; Y \mid X_2), \; I(X_2; Y) \big) \qquad \text{ve} \qquad \big( I(X_1; Y), \; I(X_2; Y \mid X_1) \big) . $$ {#eq:mbch-corners}
Birinci köşede gönderici 2'nin oranı yalnızca, $X_1$ salt gürültü olsaydı sahip olacağı orandır. Gönderici 1'in oranı ise, $X_2$ biliniyormuş gibi, tam orandır. @fig:mbch-pentagon iki köşeyi gösteriyor.

::: figure fig:mbch-pentagon {fig=p5-mbch-pentagon width=0.8}
Bağımsız hilesiz girdiler için iki bitin toplamının beşgeni. Üç sınır 1, 1 ve 1.5'tir. İşaretli iki köşe $(1, \frac12)$ ve $(\frac12, 1)$'dir. Kesikli doğru, yalnızca bir göndericinin konuştuğu iki planın uçlarını birleştirir.
:::

::: example ex:mbch-adder (Toplayıcı)
Bağımsız hilesiz bitlerle $Y = X_1 + X_2$ için $a = H(Y \mid X_2) = H(X_1) = 1$'dir ve aynı biçimde $b = 1$'dir. $c = H(Y) = 1.5$ de @ex:mutu-two-bits sonucudur. Köşeler $(1, \frac12)$ ve $(\frac12, 1)$'dir.

$(1, \frac12)$ köşesinin yalın bir anlamı vardır. Eren'in bitleri için Anna'nın hilesiz bitleri gürültüdür. 0 ve 2 toplamları Eren'in bitini gösterir, 1 toplamı onu gizler. Demek ki Eren'in, gürültüsü $\frac12$ ve kapasitesi $\frac12$ olan bir silinti kanalı vardır. Eren'in kelimesi bilinince alıcı onu çıkarır ve Anna'nın bitlerini hiç hatasız okur.
:::

::: example ex:mbch-two-erasures (Karşılaşmayan iki gönderici)
Çıktı bir $Y = (Y_1, Y_2)$ çifti olsun; $Y_1$, $x_1$'den gürültüsü 0.3 olan bir silinti kanalıyla, $Y_2$ ise $x_2$'den gürültüsü 0.5 olan başka bir silinti kanalıyla gelsin. İki gürültü bağımsızdır. Hilesiz bitler için sınırlar $a = 0.7$, $b = 0.5$ ve $c = 1.2$'dir. Demek ki $c = a + b$'dir, iki üst köşe aynı $(0.7, 0.5)$ noktasıdır ve beşgen bir dikdörtgendir.
:::

## Bölge

Bir girdi dağılımları çifti bir beşgen verir. Başka dağılımlar başka beşgenler verir ve bunların hiçbirinin bütün ötekileri içermesi gerekmez. İki noktaya ulaşılabiliyorsa bu ikisinin bir ortalamasına da ulaşılabilir: birinci kodu yerlerin bir parçasında, ikinci kodu geri kalanında kullanın. Buna **zaman paylaşımı** (time sharing) denir. Demek ki aşağıdaki küme, kapasite bölgesi için doğal bir adaydır.

$\mathcal{R}$, @eq:mbch-three-bounds yoluyla $(p_1, p_2)$ dağılım çiftlerine ait olan bütün $\mathcal{P}(a, b, c)$ beşgenlerinin birleşiminin dışbükey örtüsü olsun. @fig:mbch-hull örtünün ne eklediğini gösteriyor.

::: figure fig:mbch-hull {fig=p5-mbch-hull width=0.75}
@ex:mbch-clash kanalı için, 1 harfinin girdi olasılıkları $(0.5, 0.1)$ ve $(0.1, 0.5)$ olan iki beşgen. Açık renkli parça bunların dışbükey örtüsündedir, ama ikisinden hiçbirinde değildir. Kesikli doğru $R_1 + R_2 = 1$'dir.
:::

::: proposition prop:mbch-region-compact (Küme kompakttır) {lean="none: Mathlib has the hull of a finite set as Set.Finite.isCompact_convexHull"}
$\mathcal{R}$ kümesi kompakttır ve her noktası, beşgenlerin en çok üç noktasının bir ortalamasıdır.
:::

::: proof
*Üç nokta yeterlidir.* $k \ge 4$, bütün $t_i > 0$, toplam 1 ve $q_i$'ler düzlemin noktaları olmak üzere $r = \sum_{i=1}^k t_i q_i$ olsun. $\sum_i s_i = 0$ ve $\sum_i s_i q_i = 0$ üç doğrusal denkleminin $k$ bilinmeyeni vardır, demek ki 0 olmayan bir çözüm vardır. Bir $s_i$ pozitiftir. $\theta$, $s_i > 0$ olan $\frac{t_i}{s_i}$ bölümlerinin en küçüğü olsun. O zaman $t_i - \theta s_i$ ağırlıkları en az 0'dır, toplamları 1'dir, aynı $r$ noktasını verirler ve biri 0'dır. Bunu üç nokta kalana kadar tekrarlayın.

*Beşgenlerin $K$ birleşimi kompakttır.* @lem:mbch-pentagon, madde 2 gereğince $K$'nin bir noktası beş köşenin bir ortalamasıdır. Demek ki $K$, $t$'nin beş harf üzerinde bir dağılım olduğu bütün $(p_1, p_2, t)$'lerin kümesinin görüntüsüdür. Bu küme bir $\mathbb{R}^m$ içinde kapalı ve sınırlıdır, demek ki @thm:cpt-heine-borel gereğince kompakttır. $a$, $b$ ve $c$ sayıları, $(p_1, p_2)$'ye sürekli olarak bağlı dağılımların entropilerinin toplam ve farklarıdır. Demek ki @prop:mutu-continuous ispatındaki gibi süreklidirler ve dönüşüm süreklidir. O zaman $K$, @thm:mcont-compact-image gereğince kompakttır.

*Örtü.* Örtü, $t$'nin üç harf üzerinde bir dağılım ve $q_i \in K$ olduğu bütün $(t, q_1, q_2, q_3)$'lerin kompakt kümesinin, sürekli $\sum_i t_i q_i$ dönüşümü altındaki görüntüsüdür.
:::

Sonraki iki kısım $\mathcal{R}$'nin kapasite bölgesi olduğunu ispatlar. Önce $\mathcal{R}$'nin her noktasına ulaşılabileceğini gösteriyoruz.

::: example ex:mbch-clash (Bir çakışma)
İki bit girer. Çıktı $\max(x_1, x_2)$'dir; yalnızca $x_1 = x_2 = 1$ için iki sinyal çakışır ve çıktı hilesiz bir paradır. $\alpha$ ve $\beta$, 1 harfinin olasılıkları olsun. O zaman $c = H(Y) - \alpha \beta$'dır. Demek ki her zaman $c \le 1$'dir ve $c = 1$, $\alpha \beta = 0$ gerektirir. O zaman bir gönderici susar ve oranı 0'dır.

Demek ki hiçbir beşgenin, $r_1 + r_2 = 1$ olan ve iki oranı da pozitif olan bir noktası yoktur. $(1, 0)$ ve $(0, 1)$ noktaları ise, $(\alpha, \beta) = (\frac12, 0)$ ve $(0, \frac12)$ için, beşgenlerde bulunur. Buradan $\mathcal{R}$, bütün $r_1 + r_2 \le 1$ üçgenidir ve üst kenarının iki uç arasındaki her noktası zaman paylaşımı gerektirir.
:::

::: check chk:mbch-mac
1. Toplayıcı için bir kodda gönderici 2 için $M_2 = 1$'dir. $R_2$ nedir ve $R_1$ ne kadar büyük olabilir?
2. @eq:mbch-three-order içindeki üç sınırdan hangisi $X_1$ ve $X_2$'nin bağımsız olmasını gerektirir? Onu ispatta bulun.
3. $a = 0.6$, $b = 0.4$ ve $c = 0.7$ olsun. Beş köşeyi yazın.
4. $X_1 = X_2$ tek bir hilesiz bit ve $Y = X_1$ olsun. $a$, $b$ ve $c$'yi hesaplayın. Neresi ters gider?
:::
