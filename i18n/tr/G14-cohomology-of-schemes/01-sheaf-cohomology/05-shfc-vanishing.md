---
title: "Grothendieck sıfırlanma teoremi"
source: content/G14-cohomology-of-schemes/01-sheaf-cohomology/05-shfc-vanishing.md
source_hash: "23f06690"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir demetin kohomolojisi hangi derecelerde sıfırdan farklı olabilir? Bu kısım yalnızca uzayı kullanan bir sınır verir. Boyutu $n$ olan bir Noether uzayı üzerinde, her değişmeli grup demeti için $i > n$ iken $H^i = 0$'dır.

## Önce bir doğru

İspattan önce teoremi bir doğru üzerinde, sınıra ulaşan bir demetle birlikte görebilirsiniz.

::: example ex:shfc-sharp (Sınıra ulaşılır)
$X$, bir cisim üzerindeki afin doğru gibi, boyutu $1$ olan ve iki farklı $0$ ve $1$ kapalı noktası bulunan bir indirgenemez uzay olsun. $Y = \{0, 1\}$, onun içermesi $i : Y \to X$ ve $U = X \setminus Y$'nin içermesi $j : U \to X$ olsun. @eq:shfc-open-closed gereğince şu tam dizi vardır:
$$ 0 \to j_!\underline{\mathbb{Z}}_U \to \underline{\mathbb{Z}} \to i_\ast\underline{\mathbb{Z}}_Y \to 0 . $$ {#eq:shfc-sharp}
$X$'in boş olmayan bütün açık alt kümeleri bağlantılıdır, dolayısıyla $\underline{\mathbb{Z}}$'nin bunların her biri üzerindeki kesitleri $\mathbb{Z}$'dir ve $\underline{\mathbb{Z}}$ gevşektir. $i_\ast\underline{\mathbb{Z}}_Y$ demeti iki gökdelen demetinin toplamıdır ve o da gevşektir. Demek ki @eq:shfc-sharp, $j_!\underline{\mathbb{Z}}_U$'nun bir gevşek çözülümüdür ve $1$ derecesinde biter. Global kesitleri $\mathbb{Z} \to \mathbb{Z}^2$, $n \mapsto (n, n)$'dir. Şunları elde ederiz:
$$ H^0(X, j_!\underline{\mathbb{Z}}_U) = 0 , \qquad H^1(X, j_!\underline{\mathbb{Z}}_U) = \mathbb{Z}^2/\mathbb{Z} \cong \mathbb{Z} , \qquad H^i(X, j_!\underline{\mathbb{Z}}_U) = 0 \ \text{ şu dereceler için: } i \geq 2 . $$
Demek ki boyutu $1$ olan bir uzayın $H^1$'i sıfırdan farklı olabilir. Bu, yine Kısım 1.1'in eksik boyutudur, şimdi yerel sabit fonksiyonlar için.
:::

## Teorem

Bir uzayın [[krull-dimension|boyutunun]], [[irreducible-space|indirgenemez]] kapalı alt kümelerin bir $Z_0 \subsetneq Z_1 \subsetneq \cdots \subsetneq Z_n$ zincirinin bulunduğu en büyük $n$ olduğunu hatırlayın. Boş uzayın boyutu $-\infty$'dur.

::: theorem thm:shfc-vanishing (Grothendieck sıfırlanma teoremi) {lean="none: Mathlib has no vanishing theorem for the cohomology of sheaves on Noetherian spaces"}
$X$, sonlu $n$ boyutlu bir Noether topolojik uzayı ya da $n = -\infty$ ile boş uzay olsun. O zaman $X$ üzerindeki her $\mathcal{F}$ değişmeli grup demeti ve $i \geq 0$ olan her $i > n$ için $H^i(X, \mathcal{F}) = 0$'dır.
:::

Buna **Grothendieck sıfırlanma teoremi** (Grothendieck's vanishing theorem) denir [@grothendieck1957]. İspatın dört adımı vardır ve @fig:shfc-induction bunları gösterir.

1. $X$'i, birer birer, indirgenemez bileşenlerine ayırın. Geriye indirgenemez bir uzay durumu kalır.
2. $\mathcal{F}$'yi sonlu sayıda üreteci olan alt demetlerin birleşimi olarak yazın ve üreteçleri birer birer ekleyin. Geriye bir üreteci olan demetler kalır.
3. Böyle bir demet $j_!\underline{\mathbb{Z}}_V$'nin bir bölüm demetidir. Geriye $\underline{\mathbb{Z}}$ sabit demetinin $\mathcal{R}$ alt demetleri kalır.
4. Boş olmayan bir $V$ açık kümesi üzerinde $\mathcal{R}$ demeti, bir $d > 0$ tam sayısı için $d\underline{\mathbb{Z}}_V$'dir. $V$'nin dışında boyut daha küçüktür ve tümevarım uygulanır.

::: figure fig:shfc-induction {fig=g14-shfc-induction width=0.95}
İspatın dört adımı. İlk üç adım uzayı ve demeti basitleştirir ve bunların her biri, okunun altında yazılı olan aracı kullanır. Son adım, daha küçük boyutlu bir $Y$ kapalı alt kümesi için teoreme geri döner.
:::

::: proof
$n$ üzerinde tümevarım kullanırız. Boş uzay üzerinde yalnızca $0$ demeti vardır. $n \geq 0$ ve $X$'in boyutu $n$ olsun; teoremi, boş uzay dahil, boyutu $n$'den küçük olan bütün Noether uzayları için varsayın. Şu açıklamayı sık sık kullanırız. $Y \subseteq X$, içermesi $i : Y \to X$ olan bir kapalı küme olsun ve $\mathcal{G}$'nin $Y$'nin dışındaki bütün noktalardaki sapı $0$ olsun. O zaman @eq:shfc-open-closed gereğince $\mathcal{G} = i_\ast(\mathcal{G}|_Y)$'dir. Demek ki @prop:drvf-closed gereğince $H^i(X, \mathcal{G}) = H^i(Y, \mathcal{G}|_Y)$'dir. $Y$ uzayı bir Noether uzayıdır ve $\dim Y \leq \dim X$'tir.

*Adım 1: indirgenemez uzaylar yeter.* Teoremi boyutu $n$ olan indirgenemez uzaylar için varsayın. Bir Noether uzayının sonlu sayıda [[irreducible-component|indirgenemez bileşeni]] vardır (@thm:prsp-components) ve bunların $r$ sayısı üzerinde tümevarım kullanırız. $r = 1$ için ispatlanacak bir şey yoktur. $r > 1$ olsun; $Z$ bir bileşen, $W$ ötekilerin birleşimi ve, içermesi $j$ olmak üzere, $U = X \setminus Z$ olsun.
$$ 0 \to j_!(\mathcal{F}|_U) \to \mathcal{F} \to i_\ast(\mathcal{F}|_Z) \to 0 $$
dizisinde sağdaki demetin kohomolojisi, $\mathcal{F}|_Z$'nin indirgenemez $Z$ uzayı üzerindeki kohomolojisidir. Soldaki demetin sapları $U$'nun dışında, dolayısıyla $W \supseteq U$ kapalı kümesinin dışında da $0$'dır. Kohomolojisi, $r - 1$ bileşeni olan $W$ üzerindeki bir demetinkidir. $Z$ ve $W$'nin boyutları en çok $n$'dir. Demek ki $i > n$ için dıştaki iki demette $H^i = 0$'dır, ortadakinde de.

*Adım 2: bir üreteç yeter.* $X$ indirgenemez olsun. $V$ açık ve $s \in \mathcal{F}(V)$ olmak üzere $(V, s)$ ikililerinin sonlu bir $A$ kümesi için $\mathcal{F}_A \subseteq \mathcal{F}$, $\bigoplus_{(V, s) \in A} j_!\underline{\mathbb{Z}}_V \to \mathcal{F}$'nin görüntüsü olsun. Sonlu $A$ kümeleri filtreli bir sistem oluşturur ve $\mathcal{F} = \operatorname{colim} \mathcal{F}_A$'dır. @thm:shfc-colimit gereğince $H^i(X, \mathcal{F}_A) = 0$ olduğunu göstermek yeter. $A$'nın ikililerini birer birer ekleyin. Bu, $\mathcal{F}_A$'nın, her katmanı bir $j_!\underline{\mathbb{Z}}_V$ demetinin bir bölüm demeti olan bir filtrasyonunu verir. @lem:shfc-filtration gereğince bu katmanları ele almak yeter.

*Adım 3: $\underline{\mathbb{Z}}$'nin alt demetleri yeter.* $0 \to \mathcal{R} \to j_!\underline{\mathbb{Z}}_V \to \mathcal{F} \to 0$ tam olsun. $H^i(X, \mathcal{F})$ grubu, $H^i(X, j_!\underline{\mathbb{Z}}_V)$ ile $H^{i+1}(X, \mathcal{R})$ arasında durur. Bu iki demet de $\underline{\mathbb{Z}}$ sabit demetinin alt demetleridir. Demek ki şu iddiaya ihtiyacımız vardır: *indirgenemez $X$ uzayı üzerindeki her $\mathcal{R} \subseteq \underline{\mathbb{Z}}$ alt demeti ve her $i > n$ için $H^i(X, \mathcal{R}) = 0$'dır.*

*Adım 4: $\underline{\mathbb{Z}}$'nin bir alt demeti.* İddia $\mathcal{R} = 0$ için doğrudur. Aksi hâlde $0$ olmayan bir $\mathcal{R}_x \subseteq \mathbb{Z}$ sapı vardır. $d$, $\mathcal{R}$'nin saplarından en az birinde bulunan en küçük pozitif tam sayı, $d \in \mathcal{R}_x$ olsun. O zaman $x$'i içeren öyle bir $V$ açık kümesi vardır ki $d$ sabit kesiti $\mathcal{R}(V)$'dedir. $y \in V$ için $\mathcal{R}_y$ sapı, $d$'yi içeren bir $d'\mathbb{Z}$ alt grubudur. Demek ki $0 < d' \leq d$'dir ve $d$ en küçük olduğundan $d' = d$'dir. Buradan $\mathcal{R}|_V = d\,\underline{\mathbb{Z}}_V \cong \underline{\mathbb{Z}}_V$ çıkar.

$Y = X \setminus V$ ve $j : V \to X$ olsun. O zaman $Y$, $Y \neq X$ olan bir kapalı alt kümedir. $Y$'nin indirgenemez kapalı alt kümelerinin bir zinciri, sonuna $X$ eklenince uzar. Demek ki $\dim Y \leq n - 1$'dir ve $n = 0$ için $Y$ kümesi boştur. İki tam dizi vardır:
$$ 0 \to j_!\underline{\mathbb{Z}}_V \xrightarrow{\ d\ } \mathcal{R} \to \mathcal{Q} \to 0 , \qquad 0 \to j_!\underline{\mathbb{Z}}_V \to \underline{\mathbb{Z}} \to i_\ast\underline{\mathbb{Z}}_Y \to 0 . $$ {#eq:shfc-two-vanishing}
$\mathcal{Q}$ demetinin $V$'nin noktalarındaki sapı $0$'dır, dolayısıyla $i > n - 1$ için tümevarımla $H^i(X, \mathcal{Q}) = H^i(Y, \mathcal{Q}|_Y) = 0$'dır. İkinci dizide $\underline{\mathbb{Z}}$, $X$ indirgenemez olduğundan gevşektir (@exr:drvf-irreducible). $i > n$ olsun. $i \geq 2$ ise boyut kaydırma $H^i(X, j_!\underline{\mathbb{Z}}_V) \cong H^{i-1}(Y, \underline{\mathbb{Z}})$ verir ve $i - 1 > n - 1$ olduğundan bu $0$'dır. $i = 1$ ise $n = 0$ ve $Y = \varnothing$'dir ve $j_!\underline{\mathbb{Z}}_V = \underline{\mathbb{Z}}$'nin $H^1$'i $0$'dır. Demek ki birinci dizide dıştaki iki demet için $H^i = 0$'dır. Buradan $H^i(X, \mathcal{R}) = 0$ çıkar.
:::

## Sınır ne söyler

Teorem, kapalı kümelerin az olduğu bir topoloji, yani bir şemanın topolojisi için geçerlidir. Boyutu $n$ olan bir [[noetherian-space|Noether]] şeması üzerinde, her $\mathcal{O}_X$-modülü ve her değişmeli grup demeti için, $i > n$ iken $H^i(X, \mathcal{F}) = 0$ verir. $\mathbb{C}$ üzerinde $n$ boyutlu bir pürüzsüz projektif varyete aynı zamanda gerçek boyutu $2n$ olan bir kompakt manifolddur ve orada sabit demetin $2n$ derecesine kadar kohomolojisi vardır. Şemanın topolojisi bunu görmez: indirgenemez bir şema üzerinde $\underline{\mathbb{Z}}$ gevşektir.

Desteği küçük olan bir demet için daha fazlası doğrudur. $\mathcal{F}$'nin sapları bir $Y$ kapalı alt kümesinin dışında $0$ ise $i > \dim Y$ için $H^i(X, \mathcal{F}) = 0$'dır. Bunu $\mathcal{Q}$ için kullandık.

En üst derecede teorem, funktörü sağdan tam yapar. $\mathcal{G} \to \mathcal{H}$, çekirdeği $\mathcal{F}$ olan örten bir morfizma ise $H^{n+1}(X, \mathcal{F}) = 0$'dır. Demek ki $H^n(X, \mathcal{G}) \to H^n(X, \mathcal{H})$ örtendir.

::: example ex:shfc-top-degree (Bir doğru üzerinde burgular)
@eq:shfc-points dizisinde sağdaki demet, boyutları $0$ olan sonlu sayıda kapalı nokta üzerinde tanımlıdır. Demek ki $H^1(X, \mathcal{O}(d)|_Z) = 0$'dır ve her $e$ için $H^1(\mathbb{P}^1_k, \mathcal{O}(e - 1)) \to H^1(\mathbb{P}^1_k, \mathcal{O}(e))$ dönüşümü örtendir. $e$ büyüdükçe $H^1(\mathbb{P}^1_k, \mathcal{O}(e))$ uzayı ancak küçülebilir. Bütün $i \geq 2$ derecelerinde doğrunun hiç kohomolojisi yoktur.
:::

::: check chk:shfc-vanishing

1. $X$, boyutu $0$ olan bir Noether uzayı olsun. $i > 0$ için $H^i(X, \mathcal{F}) = 0$ olduğunu, teoremi kullanmadan, doğrudan gösterin.
2. $X = \mathbb{A}^1_{\mathbb{Q}}$ doğrusu üzerinde $\mathcal{R} \subseteq \underline{\mathbb{Z}}$, $0$ noktasındaki değeri çift sayı olan ve $1$ noktasındaki değeri $3$'e bölünen kesitlerin alt demeti olsun. Adım 4'teki $d$, $V$ ve $Y$ nedir? $V$ daha büyük olabilir mi?
3. Adım 3'ün neden $i + 1$ derecesine ihtiyacı vardır ve bu neden bir sorun değildir?
4. @ex:shfc-sharp örneğinde iki noktanın yerine $r \geq 1$ nokta koyun. $H^1$'i hesaplayın.
:::
