---
title: Birleşme özelliği
source: content/T4-elliptic-curves/02-group-law/03-glaw-associativity.md
source_hash: "ba68bf75"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@thm:glaw-group-law ispatı bir yasayı açık bıraktı: $(P + Q) + R = P + (Q + R)$. İki taraf farklı doğrulardan kurulur ve resimdeki hiçbir şey onların aynı noktada bittiğini söylemez.

Bu kısımda $E$, $K$ üzerinde $y^2 = x^3 + ax + b$ tekil olmayan kübiktir. Projektif denklemi $F_E = 0$'dır ve $F_E = y^2z - x^3 - axz^2 - bz^3$ olur.

## Plan

1. $A + B = O * (A * B)$ olduğundan şunu ispatlamak yeterlidir:
$$ (P + Q) * R = P * (Q + R) . $$ {#eq:glaw-assoc-star}
2. $P$, $Q$, $R$ noktalarından kurulan dokuz nokta birbirinden farklı olduğunda @eq:glaw-assoc-star eşitliğini ispatlayın.
3. Süreklilikle $\mathbb{C}$ üzerindeki bütün üçlülere genişletin.
4. Bütün cisimlere genişletin.

## Formlar ve noktalar

$d$ dereceli bir *form*, $x, y, z$ değişkenlerinde $d$ dereceli bir homojen polinomdur. $K$ üzerinde $d$ dereceli formlar, 0 ile birlikte, bir $S_d$ vektör uzayı oluşturur ve $\dim S_1 = 3$, $\dim S_2 = 6$, $\dim S_3 = 10$ olur. Bir noktada sıfır olmak tek bir doğrusal koşuldur. $P_1, \dots, P_n$ noktaları için, hepsinde sıfır olan $d$ dereceli formların uzayını $S_d(P_1, \dots, P_n)$ ile gösterin. Bu uzayın boyutu en az $\dim S_d - n$'dir.

::: lemma lem:glaw-line-divides (Bir doğru üzerinde çok sıfırı olan form)
$L$ sıfırdan farklı bir doğrusal form olsun ve $G$, $L = 0$ doğrusunun $d + 1$ farklı noktasında sıfır olan $d$ dereceli bir form olsun. O zaman $d - 1$ dereceli bir $H$ formu için $G = L \cdot H$ olur.
:::

::: proof
Koordinatları $L = z$ olacak biçimde değiştirin ve $G = z H + G_0(x, y)$ yazın. $z = 0$ doğrusu üzerinde $G$, $d$ dereceli ikili form $G_0$ ile aynıdır ve $G_0$'ın $d + 1$ sıfırı vardır. Dolayısıyla $G_0 = 0$ olur.
:::

Demek ki $E$'nin bileşeni olmayan bir doğru, $E$ ile en çok üç noktada kesişir.

::: lemma lem:glaw-conic-five (Beş nokta bir koniği belirler)
$P_1, \dots, P_5$, $\mathbb{P}^2(K)$'nin farklı noktaları olsun ve bunlardan hiçbir dördü bir doğru üzerinde olmasın. O zaman $S_2(P_1, \dots, P_5)$ uzayının boyutu 1'dir: bu beş noktadan geçen tek bir konik vardır.
:::

::: proof
Boyut en az $6 - 5 = 1$'dir. Şimdi boyutun en çok 1 olduğunu gösterelim.

Önce $P_1$, $P_2$, $P_3$ noktalarının bir $L$ doğrusu üzerinde olduğunu varsayalım ve $M$, $P_4$ ile $P_5$'ten geçen doğru olsun. @lem:glaw-line-divides gereğince her $Q$ için $Q = L \cdot M'$ olur ve $M'$, $M$'nin bir katıdır.

Sonra hiçbir üçünün doğrudaş olmadığını ve $Q_1$, $Q_2$'nin bağımsız olduğunu varsayalım. Bir doğrusal birleşim $Q$, $P_1$ ile $P_2$'den geçen $L$ doğrusunun üçüncü bir noktasında sıfır olur. Bu durumda $Q = L \cdot M$ olur ve $P_3$, $P_4$, $P_5$ noktaları $M = 0$ üzerinde bulunur. Bu bir çelişkidir.
:::

::: lemma lem:glaw-eight-points (Sekiz nokta bağımsız koşullar koyar)
$P_1, \dots, P_8$, $\mathbb{P}^2(K)$'nin farklı noktaları olsun. Hiçbir dördü bir doğru üzerinde, hiçbir yedisi bir konik üzerinde olmasın. O zaman $S_3(P_1, \dots, P_8)$ uzayının boyutu 2'dir.
:::

::: proof
Değerlendirme dönüşümü $S_3 \to K^8$ örtense çekirdeğinin boyutu $10 - 8 = 2$ olur. Her $j$ için, diğer yedi noktada sıfır olan ama $P_j$'de sıfır olmayan bir kübik varsa dönüşüm örtendir.

$j$'yi sabitleyin, $S = P_j$ yazın ve diğer noktalara $R_1, \dots, R_7$ deyin. $R_1, \dots, R_7$ noktalarından geçen her kübiğin $S$'de de sıfır olduğunu varsayalım. Bir $\{a, b\}$ çifti için $L_{ab}$, $R_a$ ile $R_b$'den geçen doğru olsun ve $Q_{ab}$, @lem:glaw-conic-five içindeki, diğer beş $R_k$ noktasından geçen konik olsun. $L_{ab} Q_{ab}$ kübiği yedi $R_k$ noktasının hepsinde sıfırdır, dolayısıyla $S$, $L_{ab}$ üzerinde ya da $Q_{ab}$ üzerindedir.

$b \ne c$ için $S$ hem $L_{1b}$ hem $L_{1c}$ üzerinde olsaydı, iki doğru da $R_1$ ve $S$'den geçerdi. O zaman $R_1$, $R_b$, $R_c$, $S$ bir doğru üzerinde dört nokta olurdu. Bu yüzden $S$, en az beş $b$ değeri için $Q_{1b}$ üzerindedir. Bunlardan ikisini, $b$ ve $c$'yi alın. İki konik de $S$'yi ve $k \ne 1, b, c$ olan dört $R_k$ noktasını içerir, dolayısıyla @lem:glaw-conic-five gereğince $Q_{1b} = Q_{1c}$ olur. Bu konik $S$ ile $R_2, \dots, R_7$ noktalarını, yani sekiz noktadan yedisini içerir. Bu bir çelişkidir.
:::

## Cayley ve Bacharach teoremi

::: theorem thm:glaw-cayley-bacharach (Genel konumda kübikler için Cayley-Bacharach)
$F_1$ ve $F_2$, $K$ üzerinde biri ötekinin skaler katı olmayan kübik formlar olsun. İkisi de $\mathbb{P}^2(K)$'nin dokuz farklı $P_1, \dots, P_9$ noktasında sıfır olsun. Bu noktalardan hiçbir dördü bir doğru üzerinde, hiçbir yedisi bir konik üzerinde olmasın. O zaman $P_1, \dots, P_8$'de sıfır olan her kübik form $P_9$'da da sıfırdır.
:::

::: proof
@lem:glaw-eight-points gereğince $S_3(P_1, \dots, P_8)$ uzayının boyutu 2'dir. Bu uzay bağımsız $F_1$ ve $F_2$ formlarını içerir, dolayısıyla onlar uzayı gerer. $P_1, \dots, P_8$'den geçen bir $G$ kübiği $\alpha F_1 + \beta F_2$ biçimindedir ve iki terim de $P_9$'da sıfırdır.
:::

Bu, düzlem kübikleri için **Cayley-Bacharach teoremi**dir (Cayley-Bacharach theorem): iki kübik dokuz noktada kesişiyorsa, bunlardan sekizinden geçen her kübik dokuzuncudan da geçer. @exr:glaw-cayley-bacharach-distinct, iki kübiğin ortak bileşeni olmadığında doğrular ve koniklerle ilgili varsayımların her zaman sağlandığını gösterir.

## Genel konumda birleşme özelliği

$P, Q, R \in E(K)$ alın (@fig:glaw-associativity). Altı doğru rol oynar, @eq:glaw-assoc-star eşitliğinin her tarafı için üçer tane.

| doğru | $E$ üzerindeki üç noktası | doğru | $E$ üzerindeki üç noktası |
|:---|:---|:---|:---|
| $\ell_1$ | $P$, $Q$, $P * Q$ | $m_1$ | $Q$, $R$, $Q * R$ |
| $\ell_2$ | $P + Q$, $R$, $X$ | $m_2$ | $P * Q$, $O$, $P + Q$ |
| $\ell_3$ | $Q * R$, $O$, $Q + R$ | $m_3$ | $P$, $Q + R$, $Y$ |

Burada $X = (P + Q) * R$ ve $Y = P * (Q + R)$, @eq:glaw-assoc-star eşitliğinin iki tarafıdır.

::: figure fig:glaw-associativity {fig=t4-glaw-associativity width=0.95}
Birleşme yasasının iki tarafı, gerçek kübik $y^2 = x^3 - 2x + 2$ üzerinde. Solda: $P + Q$ ve sonra $(P + Q) + R$. Sağda: $Q + R$ ve sonra $P + (Q + R)$. İki kuruluş da, daha büyük çizilen aynı noktada biter.
:::

$P$, $Q$, $R$, $P * Q$, $P + Q$, $Q * R$, $Q + R$, $O$, $X$ dokuz noktasının birbirinden farklı olduğunu varsayalım. @thm:glaw-cayley-bacharach teoremini $F_1 = F_E$, $F_2 = \ell_1 \ell_2 \ell_3$ ve dokuzuncu nokta olarak $X$ ile uygulayın.

- Dokuz noktanın her biri bir $\ell_i$ üzerindedir, dolayısıyla $F_E$ gibi $F_2$ de dokuzunda sıfırdır.
- $F_E$'nin hiçbir $L$ doğrusal çarpanı yoktur, çünkü öyle olsaydı $L = 0$ doğrusu $E$'nin geri kalanıyla tekil bir noktada kesişirdi. Bu yüzden $F_2$, $F_E$'nin katı değildir ve $E$ indirgenemezdir.
- Dokuz noktadan hiçbir dördü bir doğru üzerinde değildir, çünkü bir doğru $E$ ile en çok üç noktada kesişir.
- Hiçbir yedisi bir konik üzerinde değildir. $\overline{K}$ üzerinde @prop:cubc-bezout-conic gereğince, bir doğru çifti için ise @thm:cubc-line-cubic gereğince, böyle bir konik indirgenemez $E$ eğrisiyle bir bileşen paylaşırdı.

Şimdi ilk sekiz noktada sıfır olan $G = m_1 m_2 m_3$ alın (@fig:glaw-nine-points). Teorem $G(X) = 0$ verir. $m_1$ doğrusu $E$ ile yalnızca $Q$, $R$ ve $Q * R$ noktalarında kesişir, dolayısıyla $X$, $m_1$ üzerinde değildir. Aynı biçimde $m_2$ üzerinde de değildir. O hâlde $X$, $E$ üzerindeki noktaları $P$, $Q + R$ ve $Y$ olan $m_3$ üzerindedir. $X \ne P$ ve $X \ne Q + R$ olduğundan $X = Y$ elde ederiz.

::: figure fig:glaw-nine-points {fig=t4-glaw-nine-points width=0.8}
@fig:glaw-associativity içindeki üçlü için Cayley-Bacharach akıl yürütmesinin dokuz noktası. Düz çizgili $\ell_1$, $\ell_2$, $\ell_3$ doğruları dokuzundan da geçer. Kesikli çizgili $m_1$, $m_2$, $m_3$ doğruları ilk sekizinden geçer, dolayısıyla dokuzuncu nokta $X$'ten de geçer. $O$'dan geçen doğrular düşeydir.
:::

## Dejenere durumlar

Dokuz nokta çakışabilir, örneğin $P = Q$ olduğunda, ve o zaman akıl yürütme bozulur.

$\mathbb{C}$ üzerinde simit her durumu çözer. $g_2 = -4a$ ve $g_3 = -4b$ koyun. $(x, y) \mapsto (x, 2y)$ dönüşümü $E$'yi $y^2 = 4x^3 - g_2x - g_3$ eğrisine taşır ve doğruları doğrulara götürür. @thm:ell-uniformization ve @eq:ell-group-law gereğince $z \mapsto (\wp(z), \wp'(z))$, $\mathbb{C}/\Lambda$'dan bu eğriye, kiriş-teğet yasası için bir grup izomorfizmasıdır. Dolayısıyla $E(\mathbb{C})$ üzerindeki yasa birleşmelidir.

Karakteristik 0'da, katsayılar ile $P$, $Q$, $R$ noktalarının koordinatları $\mathbb{C}$'ye gömülen bir cisim üretir. @prop:glaw-formulas içindeki formüller gömmelerle uyumludur, dolayısıyla yasa $E(K)$'de de geçerlidir.

Karakteristik $p$'de formüller üzerinden gidilir. Genel konumda @eq:glaw-assoc-star eşitliğinin her tarafı, $a$, $b$ ve $P$, $Q$, $R$ koordinatlarının tam sayı katsayılı rasyonel bir fonksiyonudur. Bir bilgisayar cebir sistemi, farklarının $y_i^2 = x_i^3 + ax_i + b$ bağıntıları modülünde sıfır olduğunu bulur. Bu *sembolik kontrol* tam sayı katsayılıdır, dolayısıyla her karakteristikte geçerlidir. Dejenere durumlar aynı türden özdeşlikler gerektirir ve onları atlıyoruz. [@silverman2009, Önerme III.3.4(e)] birleşme özelliğini her durumda ve her karakteristikte ispatlar.

::: pitfall pit:glaw-assoc-numbers (Bin kontrol bir ispat değildir)
@exr:glaw-assoc-thousand alıştırması, birleşme yasasını rasyonel noktalardan oluşan 1000 üçlü için kesin aritmetikle kontrol eder. Böyle bir deneme bir formüldeki hatayı hemen bulur ama atladığı üçlüler hakkında hiçbir şey ispatlamaz.
:::

::: check chk:glaw-associativity
1. $(P + Q) * R = P * (Q + R)$ eşitliği neden $(P + Q) + R = P + (Q + R)$ eşitliğini gerektirir?
2. Dokuz noktadan hangileri $\ell_2$ üzerindedir, hangileri $m_3$ üzerindedir?
3. Dokuz noktadan dördünden geçen bir doğru neden olamaz?
:::
