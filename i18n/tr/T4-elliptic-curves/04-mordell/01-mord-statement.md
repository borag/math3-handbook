---
title: Teorem ve planı
source: content/T4-elliptic-curves/04-mordell/01-mord-statement.md
source_hash: "f98191b0"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun ve rasyonel katsayılı, $\Delta \neq 0$ olan bir Weierstrass denklemiyle verilsin. Bölüm 2, $E(\mathbb{Q})$ kümesini sıfırı $O$ olan bir değişmeli grup yaptı (@thm:glaw-group-law). Poincaré bu grubun ne kadar büyük olabileceğini sordu ve Mordell cevapladı.

::: theorem thm:mord-mordell (Mordell teoremi)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. O zaman $E(\mathbb{Q})$ grubu sonlu üreteçlidir.
:::

Buna **Mordell teoremi** (Mordell's theorem) denir. İspatı bölümün geri kalanını alır: @sec:mord-weak kısmı ispatı mertebesi 2 olan bir rasyonel noktası bulunan eğriler için tamamlar, @sec:mord-general kısmı ise bir adımı kaynak göstererek bütün eğriler için tamamlar.

## Rank ve burulma

Sonlu üreteçli bir değişmeli grubun standart bir biçimi vardır (@thm:fab-structure). $E(\mathbb{Q})$ grubunun burulma alt grubunu, yani sonlu mertebeli noktaların grubunu $E(\mathbb{Q})_{\mathrm{tors}}$ ile gösterin (@def:fab-torsion). O zaman Mordell teoremi şunu verir:
$$ E(\mathbb{Q}) \cong \mathbb{Z}^r \times E(\mathbb{Q})_{\mathrm{tors}} , $$ {#eq:mord-structure}
burada $E(\mathbb{Q})_{\mathrm{tors}}$ sonludur ve $r \geq 0$ yalnızca $E$'ye bağlı bir tam sayıdır. Mazur teoremine (@thm:tors-mazur) göre burulma kısmı on beş gruptan biridir. $r$ için ise bilinen bir sınır yoktur.

::: definition def:mord-rank (Bir eliptik eğrinin rankı)
$E$, $\mathbb{Q}$ üzerinde bir eliptik eğri olsun. @eq:mord-structure içindeki $r$ tam sayısına $E$ için **eliptik eğrinin rankı** (rank of an elliptic curve) denir; bu sayı, $E(\mathbb{Q})/E(\mathbb{Q})_{\mathrm{tors}}$ serbest değişmeli grubunun rankıdır (@def:fab-rank).
:::

Yani sonsuz mertebeli $P_1, \dots, P_r$ noktaları vardır ve bunlar serbest kısmın bir tabanıdır. Bir de sonlu sayıda $T_j$ burulma noktası vardır. Her rasyonel nokta, $n_i$ tam sayıları ve $T_j$ noktası tek biçimde seçilerek $n_1P_1 + \dots + n_rP_r + T_j$ biçiminde yazılır (@fig:mord-structure).

::: figure fig:mord-structure {fig=t4-mord-structure width=0.85}
Sonsuz mertebeli bir $P$ noktası ve mertebesi 2 olan bir $T$ noktası tarafından üretilen $\Gamma \cong \mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubu, $nP + kT$ noktalarının ızgarası olarak çizilmiştir. Dört renk tonu, $2\Gamma$ grubunun dört yan kümesini gösterir: $n$ çift ya da tek, ve $k = 0$ ya da $1$.
:::

Bölüm 2'deki iki eğri bu iki kısmı gösterir.

- $y^2 = x^3 + 1$ eğrisinde @prop:glaw-e1-z6 içindeki altı nokta, Euler'in gösterdiği gibi $E(\mathbb{Q})$ grubunun tamamıdır. Yani $r = 0$ ve $E(\mathbb{Q}) \cong \mathbb{Z}/6\mathbb{Z}$.
- $y^2 + y = x^3 - x$ eğrisinde $P = (0, 0)$ noktasının mertebesi sonsuzdur. $X = 4x$, $Y = 8y + 4$ izin verilebilir değişken dönüşümü, tam sayı katsayılı $Y^2 = X^3 - 16X + 16$ denklemini verir. Bu dönüşüm $7P$ noktasını $X = -\tfrac{20}{9}$ olan bir noktaya gönderir. Nagell-Lutz teoremine (@thm:tors-nagell-lutz) göre bu modeldeki sonlu mertebeli noktaların koordinatları tam sayıdır. Böylece $7P$ ve onunla birlikte $P$ sonsuz mertebelidir, dolayısıyla $r \geq 1$.

Her eğrinin rankını hesaplayan bir algoritma bilinmemektedir. Bölüm 5, rankı birçok durumda hesaplar.

## İspatın planı

İspat iki bileşeni birleştirir. Birincisi bir *yükseklik*tir: bir noktadaki sayıların büyüklüğünü ölçen $h : E(\mathbb{Q}) \to \mathbb{R}$ fonksiyonu. Üç özelliği vardır:

1. her $M$ için yüksekliği en çok $M$ olan nokta sayısı sonludur;
2. her sabit $Q$ için, her $P$ için $h(P + Q) \leq 2h(P) + \kappa_Q$ olacak biçimde bir $\kappa_Q$ sabiti vardır;
3. her $P$ için $h(2P) \geq 4h(P) - \kappa$ olacak biçimde bir $\kappa$ sabiti vardır.

İkinci bileşen, $E(\mathbb{Q})/2E(\mathbb{Q})$ bölüm grubunun sonlu olmasıdır. @sec:mord-descent, bu dört olgunun birlikte $E(\mathbb{Q})$ grubunun sonlu üreteçli olmasını gerektirdiğini ispatlar (@fig:mord-plan).

::: figure fig:mord-plan {fig=t4-mord-plan width=0.9}
İspatın planı. Yüksekliğin üç özelliği ve $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun sonluluğu, Mordell teoremini veren iniş teoremini besler. Her kutu, ilgili kısmın adını taşır.
:::

Birinci özellik bir saymadır ve bir sonraki kısım onu ispatlar. Diğer ikisi toplama formülleri üzerine kestirimlerdir ve @sec:mord-height-lemmas kısmında ispatlanır. $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun sonluluğu zayıf Mordell teoremidir ve aritmetiği o taşır.

::: check chk:mord-statement
1. $y^2 + y = x^3 - x$ eğrisinde, sonsuz mertebeli tek bir $P = (0, 0)$ noktası neden $r \geq 1$ sonucunu verir?
2. $E(\mathbb{Q}) \cong \mathbb{Z}^2 \times \mathbb{Z}/2\mathbb{Z}$ ise $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun kaç elemanı vardır?
3. $(\mathbb{Q}, +)$ grubu için, $h(p/q) = \log \max(|p|, q)$ alındığında yüksekliğin üç özelliğinden hangisi sağlanmaz?
:::
