---
title: "Sayfalar"
source: content/A10-homological-algebra/08-spectral-sequences/02-spsq-pages.md
source_hash: "a2c2aefe"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tanım

$\mathcal{A}$ bir Abel kategorisi olsun. $\mathcal{A}$'nın, $p, q \in \mathbb{Z}$ olmak üzere $E^{p,q}$ nesnelerinin bir ailesi bir *çift dereceli nesne*dir ve $p + q$, $(p, q)$ konumunun *toplam derece*sidir.

::: definition def:spsq-spectral-sequence (Spektral dizi)
$\mathcal{A}$'da, $a \geq 0$'da başlayan bir **spektral dizi** (spectral sequence), her $r \geq a$ tam sayısı için şu verilerden oluşur:

1. çift dereceli bir $E_r$ nesnesi; $r$ numaralı bu nesneye **spektral dizinin sayfası** (page) denir;
2. bütün $p$ ve $q$ için, $d_rd_r = 0$ olan morfizmalar:
$$ d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1} $$ {#eq:spsq-bidegree}
3. $E_r$'nin kohomolojisinden $E_{r+1}$'e izomorfizmalar, yani
$$ E_{r+1}^{p,q} \cong \ker\left( d_r\colon E_r^{p,q} \to E_r^{p+r,\,q-r+1} \right) \big/ \operatorname{im}\left( d_r\colon E_r^{p-r,\,q+r-1} \to E_r^{p,q} \right) . $$ {#eq:spsq-next-page}

Spektral dizilerin bir $f\colon E \to E'$ *morfizması*, $d_r$'lerle değişmeli olan $f_r\colon E_r^{p,q} \to E_r'^{p,q}$ morfizmalarının, $f_{r+1}$, $f_r$'nin kohomoloji üzerinde indüklediği morfizma olacak biçimde bir ailesidir.
:::

::: lean def:spsq-spectral-sequence
:::

Demek ki $d_r$ sağa $r$ adım ve aşağı $r - 1$ adım gider ve toplam dereceyi $1$ artırır. @fig:spsq-arrows ilk dört sayfayı gösterir. Bir sayfa, diferansiyeliyle birlikte, sıradaki sayfayı belirler, ama sıradaki diferansiyeli belirlemez. Diferansiyeller her sayfada yeni bilgidir ve işin zor kısmıdır. 3\. maddedeki izomorfizmalar verinin parçasıdır ve onları eşitlik olarak kullanırız.

::: figure fig:spsq-arrows {fig=a10-spsq-arrows width=0.95}
Bir konumdan çıkan $d_1$, $d_2$, $d_3$ ve $d_4$ diferansiyelleri. Gri doğrular toplam derecesi aynı olan konumları birleştirir. Her ok sıradaki doğruda biter.
:::

Birçok dizi $a = 1$'de ya da $a = 2$'de başlar. Homoloji için sayfalar $E^r_{p,q} = E_r^{-p,-q}$ biçiminde yazılır. O zaman diferansiyel $d^r\colon E^r_{p,q} \to E^r_{p-r,\,q+r-1}$'dir. Sola ve yukarı gider ve toplam dereceyi $1$ azaltır. Aşağıdaki her ifadenin homoloji için bir sürümü vardır.

## Uzun yaşayan çevrimler ve sınırlar

Tanım, $E_r$'nin yerine tekrar tekrar bir alt bölümünü koyar. Bu alt bölümlerin hepsi ilk sayfanın içinde görülebilir.

::: proposition prop:spsq-cycles-boundaries (Bütün sayfalar birincinin içinde) {lean="none: the proof is long and is left to a later pass"}
Her $(p, q)$ konumunda, her $r \geq a$ için $E_r^{p,q} = Z_r^{p,q}/B_r^{p,q}$ olacak biçimde şu alt nesneler vardır:
$$ 0 = B_a \subseteq B_{a+1} \subseteq B_{a+2} \subseteq \cdots \subseteq Z_{a+2} \subseteq Z_{a+1} \subseteq Z_a = E_a^{p,q} $$ {#eq:spsq-chain}
$d_r$ diferansiyeli şu izomorfizmayı indükler:
$$ Z_r^{p,q}/Z_{r+1}^{p,q} \cong B_{r+1}^{p+r,\,q-r+1}/B_r^{p+r,\,q-r+1} . $$ {#eq:spsq-exchange}
:::

::: proof
$Z_a = E_a$ ve $B_a = 0$ koyun. Bütün konumlarda $E_r = Z_r/B_r$ olduğunu varsayın. $Z_r/B_r$'nin alt nesneleri, $Z_r$'nin $B_r$'yi içeren alt nesnelerine karşılık gelir. $Z_{r+1}$, $\ker d_r$'ye, $B_{r+1}$ de konuma varan $d_r$'nin görüntüsüne karşılık gelsin. $d_rd_r = 0$ olduğundan $B_r \subseteq B_{r+1} \subseteq Z_{r+1} \subseteq Z_r$'dir. @eq:spsq-next-page gereğince $E_{r+1}$, $\ker d_r/\operatorname{im} d_r = Z_{r+1}/B_{r+1}$'dir. $E_r^{p,q}$'nun $\ker d_r$'ye göre bölüm nesnesi $Z_r/Z_{r+1}$'dir ve bu, $d_r$'nin hedefteki görüntüsüne, yani $B_{r+1}/B_r$'ye izomorftur.
:::

$Z_r$'nin bir elemanı *$r$. sayfaya kadar yaşar*. $d_r$'den önceki bütün diferansiyeller için bir koçevrimdir. @eq:spsq-exchange gereğince bir konumdaki her koçevrim kaybı, @fig:spsq-shrinking içindeki resimde olduğu gibi, başka bir konumda bir kosınır kazancıdır.

::: figure fig:spsq-shrinking {fig=a10-spsq-shrinking width=0.95}
Bir konumdaki $E_a$ nesnesi. $Z_r$ koçevrimleri yukarıdan küçülür, $B_r$ kosınırları aşağıdan büyür. $r$. sayfa ikisinin arasındaki parçadır ve limit sayfası hiç kaldırılmayandır.
:::

## Limit sayfası

$(p, q)$ konumunda, çıkan ya da varan bütün $d_r$ diferansiyellerinin, konuma bağlı olabilen bir $r_0$ sayfasından itibaren $0$ olduğunu varsayın. O zaman $E_{r_0}^{p,q} = E_{r_0+1}^{p,q} = \cdots$'dir ve bu nesneye $E_\infty^{p,q}$ deriz. Bu her konumda sağlanıyorsa $E_\infty^{p,q}$'lar $E_\infty$ *limit sayfası*nı oluşturur. Bir modüller kategorisinde her durumda bir limit sayfası vardır. O, $Z_\infty = \bigcap_r Z_r$ ve $B_\infty = \bigcup_r B_r$ olmak üzere $Z_\infty/B_\infty$'dur ve ikisinin de uygulandığı yerde ilk tanımla uyuşur.

Bir *birinci bölge* spektral dizisinde $p < 0$ için ve $q < 0$ için $E_a^{p,q} = 0$'dır. O zaman bu bütün sayfalarda geçerlidir.

::: proposition prop:spsq-first-quadrant (Birinci bölgede limit) {lean="none: the statement uses the convergence of a spectral sequence to a filtered limit, which Mathlib does not have"}
Bir birinci bölge spektral dizisinde $r > \max(p, q + 1)$ olan her $r \geq a$ için $E_\infty^{p,q} = E_r^{p,q}$'dur.
:::

::: proof
$(p, q)$'dan çıkan $d_r$ diferansiyeli $q - r + 1$ satırında biter ve bu, $r > q + 1$ için negatiftir. $(p, q)$'ya varan diferansiyel $p - r$ sütununda başlar ve bu, $r > p$ için negatiftir. Demek ki her $r > \max(p, q + 1)$ için ikisi de $0$'dır.
:::

$a = 2$ için bu, örneğin $E_\infty^{1,0} = E_2^{1,0}$ ve $E_\infty^{0,1} = E_3^{0,1}$ verir. Her $r \geq s$ için $d_r = 0$ ise bir spektral dizi $s$. sayfada *çöker*. O zaman $E_\infty = E_s$'dir. Birçok durumda bunu bir sayfanın biçimi zorunlu kılar. Örneğin $E_s$'nin sıfırdan farklı bütün konumlarının toplam derecesi çift sayı ise $r \geq s$ olan her $d_r$, $0$'da başlar ya da biter.

::: example ex:spsq-pages (Açılış kompleksinin sayfaları)
@sec:spsq-opening kısmının turları, bir spektral dizinin $E_0$, $E_1$, $E_2$ ve $E_3$ sayfalarıdır. $0$. sayfa katmanlardan oluşur ve $d_0$, bir katmanın içindeki diferansiyeldir. Öteki sayfaların boyutları şunlardır.

| $(p, q)$ konumu | $(0, 0)$ | $(0, 1)$ | $(1, 0)$ | $(2, -2)$ | $(2, -1)$ |
| --- | --- | --- | --- | --- | --- |
| $E_1$'deki sınıflar | $x_0, x_0'$ | $y_0$ | $y_1'$ | $x_2$ | $y_2$ |
| $\dim E_1$ | $2$ | $1$ | $1$ | $1$ | $1$ |
| $\dim E_2$ | $1$ | $1$ | $0$ | $1$ | $1$ |
| $\dim E_3$ | $0$ | $1$ | $0$ | $1$ | $0$ |

Burada $d_1\colon E_1^{0,0} \to E_1^{1,0}$, $x_0'$'nü $y_1'$'ne ve $x_0$'ı $0$'a gönderir. $d_2\colon E_2^{0,0} \to E_2^{2,-1}$ diferansiyeli $x_0$'ı $y_2$'ye gönderir. $3$. sayfadan itibaren bütün diferansiyeller $0$'dır, çünkü $p$'yi en az $3$ artırırlardı. Demek ki $E_\infty = E_3$'tür. $a = 1$ ile @eq:spsq-chain zincirinde $(0, 0)$'daki koçevrimler için $\dim Z_1 = 2$, $\dim Z_2 = 1$ ve $Z_3 = 0$'dır. $(2, -1)$'deki kosınırlar için $B_1 = B_2 = 0$ ve $\dim B_3 = 1$'dir.
:::

::: check chk:spsq-pages
1. $a = 2$'de başlayan bir birinci bölge dizisinde $(4, 0)$ konumuna varabilen diferansiyelleri kaynaklarıyla listeleyin.
2. Vektör uzaylarının bir spektral dizisi $a = 2$'de başlar ve $E_2^{0,1}$ ile $E_2^{2,0}$'ın boyutu $1$'dir. Bütün öteki konumlar $0$'dır. Olanaklı limit sayfaları nelerdir?
3. Sonlu boyutlu vektör uzayları için, bütün konumlarda $E_{r+1} \cong E_r$ olması neden $d_r = 0$ olmasını gerektirir?
:::
