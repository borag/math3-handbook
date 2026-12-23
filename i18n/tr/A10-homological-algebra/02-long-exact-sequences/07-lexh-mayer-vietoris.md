---
title: "Mayer-Vietoris ve limitler"
source: content/A10-homological-algebra/02-long-exact-sequences/07-lexh-mayer-vietoris.md
source_hash: "ec473c4c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir geri çekme karesinin dizisi

$f\colon B \to D$ ve $g\colon C \to D$ komplekslerin iki morfizması olsun ve $p\colon P \to B$ ve $q\colon P \to C$ ile $P$ geri çekmesine bakın (@def:lim-pullback). Bu, her derecede, şu morfizmanın çekirdeği olarak hesaplanır:
$$ (f, -g)\colon B \oplus C \to D, \qquad (b, c) \mapsto fb - gc . $$ {#eq:lexh-difference}

::: proposition prop:lexh-mayer-vietoris (Mayer-Vietoris dizisi) {lean="none: the proof is long and is left to a later pass"}
$p\colon P \to B$, $q\colon P \to C$, $f\colon B \to D$ ve $g\colon C \to D$'nin oluşturduğu kare, bir Abel kategorisinde komplekslerin bir geri çekme karesi olsun ve @eq:lexh-difference epi olsun.

1. Şu uzun tam dizi vardır:
$$ \cdots \to H^i(P) \xrightarrow{(p,\, q)} H^i(B) \oplus H^i(C) \xrightarrow{(f,\, -g)} H^i(D) \xrightarrow{\ \delta\ } H^{i+1}(P) \to \cdots . $$ {#eq:lexh-mayer-vietoris}
$fb - gc$, $D$'nin bir koçevrimi ise $\delta$ onun sınıfını, $pw = db$ ve $qw = dc$ olan $w$'nin sınıfına gönderir.
2. $f$ epi ve bir kuazi izomorfizma ise $q\colon P \to C$ de öyledir.
:::

::: proof
Madde 1 için: $0 \to P \to B \oplus C \to D \to 0$ komplekslerin bir kısa tam dizisidir ve $H^i$ toplamsaldır. Formül, $(b, c)$ kaldırmasıyla @prop:lexh-delta-formula önermesidir.

Madde 2 için $c\colon X \to C^i$ olsun. $f$ epi olduğundan bir örtüden sonra $gc = fb$'dir ve $(b, c)$, $P$ üzerinden çarpanlara ayrılır. Demek ki $q$ epidir. $qw = 0$ olan, $P$'ye giden bir $w$ morfizması, $fb = 0$ olan, $B$'ye giden bir $b$ morfizmasıyla aynı şeydir, dolayısıyla $\ker q \cong \ker f$ olur. $f$'nin uzun tam dizisi gereğince $\ker f$ kompleksi asikliktir. $q$'nun uzun tam dizisi gereğince $q$ bir kuazi izomorfizmadır.
:::

$f$ ya da $g$ epi olduğunda varsayım sağlanır. Bir $K$ kompleksinin iki $A'$ ve $A''$ alt kompleksi için de, $D = A' + A''$ ve $P = A' \cap A''$ ile, sağlanır. Diziye adını veren durum budur. @fig:lexh-square kareyi ve uzun dizisini gösterir.

::: figure fig:lexh-square {fig=a10-lexh-square width=0.95}
Solda: komplekslerin bir geri çekme karesi. Sağda: onun uzun tam dizisi. $H^i(D)$'ye giden morfizma karenin iki morfizmasının farkıdır ve renkli $\delta$, $P$'nin bir sonraki derecesine götürür.
:::

::: example ex:lexh-circle (İki yaydan çember)
$K$, yüzü olmayan üçgenin zincir kompleksi olsun. Köşeleri $v_0, v_1, v_2$, ayrıtları $e_{01}, e_{12}, e_{02}$'dir ve $d(e_{jk}) = v_k - v_j$'dir. $A'$, $e_{01}$, $e_{12}$ ve bütün köşelerin alt kompleksi, $A''$ ise $e_{02}$, $v_0$ ve $v_2$'nin alt kompleksi olsun. Her biri bir yoldur ve homolojisi $0$ derecesinde $\mathbb{Z}$'dir. $A' + A'' = K$'dir ve $A' \cap A''$, $v_0$ ve $v_2$'den oluşur. Demek ki dizi şudur:
$$ 0 \to H_1(K) \xrightarrow{\ \delta\ } \mathbb{Z}^2 \to \mathbb{Z} \oplus \mathbb{Z} \to H_0(K) \to 0, \qquad (x, y) \mapsto (x + y,\ x + y) . $$
Ortadaki dönüşümün çekirdeği $v_2 - v_0$ tarafından üretilir, dolayısıyla $H_1(K) \cong \mathbb{Z}$ ve $H_0(K) \cong \mathbb{Z}$ olur. $z = e_{01} + e_{12} - e_{02}$ çevrimi, $A'$'de $b = e_{01} + e_{12}$ ve $A''$'de $c = e_{02}$ ile, $b - c$'dir. O zaman $db = dc = v_2 - v_0$'dır, dolayısıyla $\delta[z] = [v_2 - v_0]$ olur.
:::

## Bir bileşkenin örgüsü

Komplekslerin iki $A \to B \to C$ monomorfizmasının üç bölüm kompleksi vardır. Demek ki dört kısa tam dizimiz ve dört uzun tam dizimiz vardır. Altı grup ailesinin her biri bunların ikisinde geçer.

::: proposition prop:lexh-triple (Bir üçlünün dizisi) {lean="none: the proof is long and is left to a later pass"}
$A \to B \to C$ bir Abel kategorisinde komplekslerin monomorfizmaları olsun.

1. $0 \to B/A \to C/A \to C/B \to 0$ dizisi tamdır. $H^i(C/B) \to H^{i+1}(B/A)$ bağlantı morfizması, $H^i(C/B) \to H^{i+1}(B)$ bağlantı morfizması ile $H^{i+1}(B) \to H^{i+1}(B/A)$ morfizmasının bileşkesidir.
2. $A \to B$'nin, $A \to C$'nin, $B \to C$'nin ve $B/A \to C/A$'nın uzun tam dizileri @fig:lexh-braid içindeki örgüyü oluşturur ve oradaki her üçgen ve her kare değişmelidir.
:::

İspat @exr:lexh-triple alıştırmasıdır. Değişmeli her parça, @prop:lexh-natural önermesinin tek bir kullanımıdır, dolayısıyla işaret yoktur.

::: figure fig:lexh-braid {fig=a10-lexh-braid width=0.95}
İki $A \to B \to C$ monomorfizmasının örgüsü. Dört çizgi biçiminin her biri tek bir uzun tam dizidir. Her grup bunların ikisi üzerindedir.
:::

Örgü, bölüm komplekslerinin konilere dönüştüğü Bölüm 11'de sekizyüzlü aksiyomu olarak geri gelir.

## Filtreli kolimitler

$J$ küçük bir [[filtered-category|filtreli kategori]] (@def:lim-filtered) ve $j \mapsto C_j$, $J$'den bir $R$ halkası üzerindeki modüllerin komplekslerine bir funktör olsun. Kolimit her derecede ayrı ayrı alınır.

::: proposition prop:lexh-filtered (Kohomoloji ve filtreli kolimitler) {lean="none: the proof is long and is left to a later pass"}
$J$ küçük bir filtreli kategori ve $R$ bir halka olsun.

1. $A_j \to B_j \to C_j$ her $j$ için $R$-modüllerin bir tam dizisi ve $j$'ye göre doğal ise $\operatorname{colim} A_j \to \operatorname{colim} B_j \to \operatorname{colim} C_j$ tamdır.
2. $\mathsf{Ch}(\mathsf{Mod}_R)$'ye giden bir $j \mapsto C_j$ funktörü için $\operatorname{colim} H^i(C_j) \to H^i(\operatorname{colim} C_j)$ kanonik homomorfizması bir izomorfizmadır.
3. $J$'den komplekslerin kısa tam dizilerine giden bir funktör için, uzun tam dizilerin kolimiti, kolimitin uzun tam dizisidir.
:::

İspat @exr:lexh-filtered alıştırmasıdır.

::: example ex:lexh-telescope (Devirli grupların bir kolimiti)
$j \geq 0$ için $C_j$, $0$ ve $1$ derecelerinde $\mathbb{Z} \xrightarrow{2^j} \mathbb{Z}$ olsun; $C_j \to C_{j+1}$ morfizması $0$ derecesinde $1$, $1$ derecesinde $2$ olsun. $H^1(C_j) = \mathbb{Z}/2^j$ grubu $2$ ile $\mathbb{Z}/2^{j+1}$'e gider. $1$ derecesinde $\mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{2} \cdots$'nin kolimiti $\mathbb{Z}[1/2]$'dir; burada $j$ numaralı gruptaki $x$, $x/2^j$ olur. Demek ki $\operatorname{colim} C_j$, $\mathbb{Z} \to \mathbb{Z}[1/2]$ içermesidir. $1$ derecesindeki kohomolojisi $\mathbb{Z}[1/2]/\mathbb{Z}$'dir ve bu, $\mathbb{Z}/2^j$'lerin kolimitidir.
:::

Limitler farklı davranır: bir limitin kohomolojisinde fazladan bir terim vardır ve bunu Bölüm 4 hesaplar.

::: check chk:lexh-mayer-vietoris
1. @prop:lexh-mayer-vietoris önermesinde $C = 0$ olsun. Hangi uzun tam diziyi elde ederiz?
2. @ex:lexh-circle örneğinde $A'$ ile $A''$ yer değiştirsin. Şimdi $\delta[z]$ nedir?
3. @prop:lexh-triple önermesinde bütün $i$'ler için $H^i(B/A) = 0$ olsun. Örgüdeki hangi gruplar izomorftur?
:::
