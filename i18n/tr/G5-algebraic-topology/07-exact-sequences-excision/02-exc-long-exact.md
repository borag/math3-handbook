---
title: "Uzun tam dizi"
source: content/G5-algebraic-topology/07-exact-sequences-excision/02-exc-long-exact.md
source_hash: "dd3d93be"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Zincir komplekslerinin bir kısa tam dizisi, üç kompleksin homolojisini tek bir uzun tam diziye bağlar. Bir uzaya ve bir alt uzaya uygulandığında çiftin homolojisini verir. Bu kısım diziyi kurar ve böyle iki diziyi karşılaştıran beş lemmasını ispatlar.

## Bağlantı homomorfizması

$A_\bullet$, $B_\bullet$ ve $C_\bullet$ değişmeli grupların zincir kompleksleri (@def:shom-chain-complex), $i \colon A_\bullet \to B_\bullet$ ve $j \colon B_\bullet \to C_\bullet$ zincir dönüşümleri (@def:shom-chain-map) olsun. Her $n$ için $0 \to A_n \to B_n \to C_n \to 0$ tamsa $0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$ dizisi *kısa tamdır*. Bir $X$ uzayının bir $A$ alt uzayı için $A$'nın tekil zincirleri $X$'inkilerin bir alt kompleksini oluşturur ve içerme dönüşümü ile bölüm dönüşümü böyle bir dizi verir.

$c \in C_n$ bir çevrim olsun. Ondan, diyagramda bir takiple, $A_{n-1}$'in bir çevrimini kurarız (@fig:exc-zigzag). $j$ örten olduğundan bir $b \in B_n$ için $c = j(b)$'dir. O zaman $j(\partial b) = \partial j(b) = \partial c = 0$ olur, dolayısıyla tek bir $a \in A_{n-1}$ için $\partial b = i(a)$'dır. Şimdi $i(\partial a) = \partial i(a) = \partial \partial b = 0$'dır ve $i$ birebirdir, dolayısıyla $\partial a = 0$'dır. Şöyle tanımlayın:
$$ \partial [c] = [a] \in H_{n-1}(A_\bullet) , \quad \text{burada } j(b) = c \text{ ve } i(a) = \partial b . $$ {#eq:exc-connecting}

::: figure fig:exc-zigzag {fig=g5-exc-zigzag width=0.75}
Bağlantı homomorfizması. Üç sütunda, sınır dönüşümleri aşağı inmek üzere, $A_\bullet$, $B_\bullet$ ve $C_\bullet$ kompleksleri vardır. Yol $C_n$'deki $c$ çevriminden başlar, $j$ boyunca geri $b$'ye, $\partial$ boyunca aşağı $B_{n-1}$'deki $\partial b$'ye ve $i$ boyunca geri $A_{n-1}$'deki $a$'ya gider.
:::

$[a]$ sınıfı seçimlere bağlı değildir. $c$'nin ikinci bir $b'$ ters görüntüsü için $j(b' - b) = 0$'dır, dolayısıyla bir $a' \in A_n$ için $b' = b + i(a')$ olur. O zaman $\partial b' = i(a + \partial a')$ olur ve bu, $a$'yı bir sınır kadar değiştirir. $c$'nin yerine $c + \partial c''$ konursa $c'' = j(b'')$ yazın. O zaman $b + \partial b''$, $c + \partial c''$'nün, sınırı aynı $\partial b$ olan bir ters görüntüsüdür. Demek ki @eq:exc-connecting bir $\partial \colon H_n(C_\bullet) \to H_{n-1}(A_\bullet)$ dönüşümü tanımlar. Bu bir homomorfizmadır, çünkü iki seçim takımının toplamı, toplam için bir seçim takımıdır. Dizinin *bağlantı homomorfizması* budur.

::: theorem thm:exc-long-exact (Homolojide uzun tam dizi)
$0 \to A_\bullet \xrightarrow{i} B_\bullet \xrightarrow{j} C_\bullet \to 0$ zincir komplekslerinin bir kısa tam dizisi olsun.

1. Şu dizi
$$ \cdots \to H_n(A_\bullet) \xrightarrow{i_*} H_n(B_\bullet) \xrightarrow{j_*} H_n(C_\bullet) \xrightarrow{\partial} H_{n-1}(A_\bullet) \xrightarrow{i_*} H_{n-1}(B_\bullet) \to \cdots $$
tamdır.
2. Dizi doğaldır. $0 \to A'_\bullet \to B'_\bullet \to C'_\bullet \to 0$ ikinci bir kısa tam dizi olsun ve $\alpha$, $\beta$ ve $\gamma$, birinci diziden ikinciye giden, $\beta i = i' \alpha$ ve $\gamma j = j' \beta$ olan zincir dönüşümleri olsun. O zaman $\beta_* i_* = i'_* \alpha_*$, $\gamma_* j_* = j'_* \beta_*$ ve $\alpha_* \partial = \partial' \gamma_*$ olur.
:::

::: proof
Madde 1'i ispatlıyoruz. Madde 2, @exr:exc-natural alıştırmasıdır. Üç yerin her birinde önce görüntünün çekirdeğin içinde olduğunu, sonra karşıtını gösteririz.

$H_n(B_\bullet)$'de: $j_* i_* = (j i)_* = 0$'dır. $b$, $j_* [b] = 0$ olan bir çevrim olsun; yani bir $c' \in C_{n+1}$ için $j(b) = \partial c'$ olsun. $c' = j(b')$ yazın. O zaman $j(b - \partial b') = 0$ olur, dolayısıyla bir $a$ için $b - \partial b' = i(a)$'dır. Ayrıca $i(\partial a) = \partial b = 0$'dır, dolayısıyla $a$ bir çevrimdir ve $i_* [a] = [b]$ olur.

$H_n(C_\bullet)$'de: $b$ bir çevrim olmak üzere $c = j(b)$ ise $\partial b = 0 = i(0)$'dır, dolayısıyla $\partial [c] = 0$'dır. Tersine, $b$ ve $a$ @eq:exc-connecting eşitliğindeki gibi ve $a = \partial a'$ olmak üzere $\partial [c] = 0$ olsun. O zaman $\partial (b - i(a')) = i(a) - i(\partial a') = 0$ olduğundan $b - i(a')$ bir çevrimdir. $c$'ye gider, dolayısıyla $[c] = j_* [b - i(a')]$ olur.

$H_{n-1}(A_\bullet)$'de: $i_* \partial [c] = [i(a)] = [\partial b] = 0$'dır. Tersine, $a$, $i(a) = \partial b$ olan bir çevrim olsun. O zaman $\partial c = j(i(a)) = 0$ olduğundan $c = j(b)$ bir çevrimdir ve @eq:exc-connecting gereğince $\partial [c] = [a]$'dır.
:::

::: lean thm:exc-long-exact
:::

Madde 1'deki diziye, kısa tam dizinin verdiği **homolojide uzun tam dizi** (long exact sequence in homology) denir. Madde 2, kısa tam dizilerin bir dönüşümünün, her karesi değişmeli olan bir uzun tam diziler dönüşümü verdiğini söyler.

## Beş lemması

Dönüşümlerle birleştirilmiş iki uzun tam diziyi beş lemması karşılaştırır. Şunlar
$$ A_1 \xrightarrow{\alpha_1} A_2 \xrightarrow{\alpha_2} A_3 \xrightarrow{\alpha_3} A_4 \xrightarrow{\alpha_4} A_5 , \qquad B_1 \xrightarrow{\beta_1} B_2 \xrightarrow{\beta_2} B_3 \xrightarrow{\beta_3} B_4 \xrightarrow{\beta_4} B_5 $$ {#eq:exc-five-rows}
değişmeli grupların tam dizileri olsun ve $f_k \colon A_k \to B_k$, $k = 1, \dots, 4$ için $f_{k+1} \alpha_k = \beta_k f_k$ olan homomorfizmalar olsun.

::: proposition prop:exc-five-lemma (Beş lemması)
Bu durumda $f_1$ örten, $f_2$ ve $f_4$ izomorfizma ve $f_5$ birebir ise $f_3$ bir izomorfizmadır.
:::

::: proof
Birebir: $x \in A_3$ ve $f_3(x) = 0$ olsun. O zaman $f_4(\alpha_3 x) = \beta_3 f_3(x) = 0$ olur, dolayısıyla $\alpha_3 x = 0$'dır ve bir $y \in A_2$ için $x = \alpha_2 y$'dir. Şimdi $\beta_2 f_2(y) = f_3(x) = 0$'dır, dolayısıyla $z \in B_1$ olmak üzere $f_2(y) = \beta_1 z$'dir ve $f_1$ örten olduğundan $z = f_1(w)$'dir. O zaman $f_2(\alpha_1 w) = \beta_1 f_1(w) = f_2(y)$ olur, dolayısıyla $f_2$ birebir olduğundan $y = \alpha_1 w$'dir. Demek ki $x = \alpha_2 \alpha_1 w = 0$'dır.

Örten: $z \in B_3$ olsun. $f_4$ örten olduğundan bir $y \in A_4$ için $\beta_3 z = f_4(y)$'dir. O zaman $f_5(\alpha_4 y) = \beta_4 \beta_3 z = 0$ olur, dolayısıyla $\alpha_4 y = 0$'dır ve bir $x \in A_3$ için $y = \alpha_3 x$'tir. Şimdi $\beta_3 (z - f_3(x)) = f_4(y) - f_4(\alpha_3 x) = 0$'dır. Demek ki $u \in B_2$ olmak üzere $z - f_3(x) = \beta_2 u$'dur ve $f_2$ örten olduğundan $u = f_2(v)$'dir. O zaman $f_3(x + \alpha_2 v) = f_3(x) + \beta_2 f_2(v) = z$ olur.
:::

::: lean prop:exc-five-lemma
:::

İspatın ilk yarısı yalnızca $f_1$'in örten, $f_2$ ve $f_4$'ün birebir olduğunu kullanır. İkinci yarısı yalnızca $f_2$ ve $f_4$'ün örten, $f_5$'in birebir olduğunu kullanır. Çoğu kullanımda dıştaki dört dönüşümün hepsi izomorfizmadır.

## Bağıl homoloji

$A$, $X$'in bir alt uzayı olsun. $A$'nın bir tekil zincirinin sınırı $A$'nın bir zinciridir, dolayısıyla $C_\bullet(A)$, $C_\bullet(X)$'in bir alt kompleksidir (@def:shom-singular).

::: definition def:exc-relative (Bağıl homoloji) {lean="none: Mathlib has singular homology, but not relative homology"}
Bir $A \subseteq X$ alt uzayı için $C_n(X, A) = C_n(X) / C_n(A)$ bölüm grupları, $\partial$'nın indüklediği sınır dönüşümleriyle, bir zincir kompleksi oluşturur. Onun $H_n(X, A)$ homoloji gruplarına $(X, A)$ çiftinin **bağıl homoloji grupları** (relative homology groups) denir.
:::

$C_n(X, A)$ grubu, görüntüsü $A$'nın içinde olmayan tekil simpleksler üzerinde serbest Abel grubudur. $H_n(X, A)$'nın bir sınıfı, $X$'in, $\partial z$ sınırı $A$'da olan bir $z$ zinciriyle, yani bir *bağıl çevrimle* verilir. $a$ $A$'nın bir zinciri olmak üzere $z = \partial w + a$ olduğunda sınıfı $0$'dır. *Çiftlerin bir* $f \colon (X, A) \to (Y, B)$ *dönüşümü*, $f(A) \subseteq B$ olan bir $f \colon X \to Y$ dönüşümüdür. $f_\#$ zincir dönüşümü $C_\bullet(A)$'yı $C_\bullet(B)$'nin içine gönderir, dolayısıyla $f_* \colon H_n(X, A) \to H_n(Y, B)$'yi indükler. $F \colon X \times I \to Y$, $F(A \times I) \subseteq B$ olan bir homotopi ise @prop:shom-prism önermesindeki prizma operatörü $A$'nın zincirlerini $B$'nin zincirlerine gönderir. Demek ki $F_0$ ve $F_1$ bölüm komplekslerinin zincir homotop dönüşümlerini, dolayısıyla @prop:shom-chain-homotopy gereğince $H_n(X, A)$ üzerinde aynı dönüşümü indükler.

::: proposition prop:exc-pair-sequence (Bir çiftin ve bir üçlünün dizileri) {lean="none: the statement uses relative homology, which Mathlib does not have"}
$A \subseteq X$ olsun; $i \colon A \to X$ içerme dönüşümü ve $j$ bölüm zincir dönüşümü olsun.

1. $\cdots \to H_n(A) \xrightarrow{i_*} H_n(X) \xrightarrow{j_*} H_n(X, A) \xrightarrow{\partial} H_{n-1}(A) \to \cdots \to H_0(X, A) \to 0$ dizisi tamdır ve bir $z$ bağıl çevrimi için $\partial [z] = [\partial z]$'dir.
2. $A$ boş değilse aynısı $H_n(A)$ ve $H_n(X)$ yerine $\tilde{H}_n(A)$ ve $\tilde{H}_n(X)$ ile geçerlidir.
3. $B \subseteq A \subseteq X$ alt uzayları için, üçlünün, dönüşümleri içerme dönüşümlerinin indüklediği dönüşümler olan $\cdots \to H_n(A, B) \to H_n(X, B) \to H_n(X, A) \to H_{n-1}(A, B) \to \cdots$ dizisi tamdır.
4. Çiftlerin ve üçlülerin dönüşümleri, bu dizilerin, her karesi değişmeli olan dönüşümlerini verir.
:::

::: proof
1. @thm:exc-long-exact teoremini $0 \to C_\bullet(A) \to C_\bullet(X) \to C_\bullet(X, A) \to 0$ dizisine uygulayın. Bir $z$ bağıl çevrimi kendi sınıfının bir ters görüntüsüdür ve $\partial z$, $C_{n-1}(A)$'dadır, dolayısıyla @eq:exc-connecting eşitliği $\partial [z] = [\partial z]$ verir. $C_{-1}(A) = 0$ olduğundan dizi $H_0(X, A) \to 0$ ile biter.
2. @def:shom-reduced tanımındaki genişletilmiş kompleksleri, hem $A$ hem $X$ için $-1$ derecesinde $\mathbb{Z}$ ile kullanın. $X$'in genişletme dönüşümünün $A$'ya kısıtlaması $A$'nınkidir, dolayısıyla bölüm kompleksi yine, $-1$ derecesinde $0$ ile, $C_\bullet(X, A)$'dır.
3. $0 \to C_n(A) / C_n(B) \to C_n(X) / C_n(B) \to C_n(X) / C_n(A) \to 0$ dizileri üçüncü izomorfizma teoremi gereğince tamdır.
4. Bu, @thm:exc-long-exact teoreminin 2. maddesidir.
:::

Madde 1'deki bağlantı dönüşümü, bir bağıl çevrimi, $A$'nın bir çevrimi olan sınırına götürür. Madde 1'in ve madde 2'nin dizileri *çiftin uzun tam dizileridir*. Üç durum nasıl işlediklerini gösterir.

1. Bir $x_0 \in X$ noktası için madde 2 ve $\tilde{H}_n(x_0) = 0$ (@thm:shom-point), bütün $n$ için $H_n(X, x_0) \cong \tilde{H}_n(X)$ verir.
2. $A \to X$ içerme dönüşümü bir homotopi denkliği ise @thm:shom-homotopy-invariance gereğince her $i_*$ bir izomorfizmadır. $i_*$ örten olduğundan $j_* = 0$'dır, dolayısıyla $\partial$ birebirdir. $i_*$ birebir olduğundan $\partial = 0$'dır. Demek ki bütün $n$ için $H_n(X, A) = 0$'dır.
3. $I = [0, 1]$ ve $\partial I = \{ 0, 1 \}$ olsun. Madde 2, $0 = \tilde{H}_1(I) \to H_1(I, \partial I) \to \tilde{H}_0(\partial I) \to \tilde{H}_0(I) = 0$ tam dizisini verir. $\tilde{H}_0(\partial I) \cong \mathbb{Z}$ grubunu $[1] - [0]$ üretir. $I = \Delta^1$'in birim dönüşümü, sınırı bu olan bir bağıl çevrimdir, dolayısıyla sınıfı $H_1(I, \partial I) \cong \mathbb{Z}$'yi üretir. Öteki $H_n(I, \partial I)$ grupları $0$'dır.

Dizi bir bandı bir Möbius şeridinden de ayırır. $M$ Möbius şeridi ve $\partial M$ onun sınır çemberi olsun. @ex:htpy-mobius örneğindeki karede $\partial M$, $y = \pm 1$ kenarlarının görüntüsüdür. Orta çember üzerine olan retraksiyon bu kenarları orta çember üzerine gönderir ve orta çemberi iki kez örter. Demek ki $i_* \colon H_1(\partial M) \to H_1(M)$, $\mathbb{Z}$ üzerinde $2$ ile çarpmadır (@ex:htpy-mobius, @thm:shom-hurewicz). İki uzay da yol bağlantılıdır, dolayısıyla indirgenmiş dizi şudur:
$$ 0 \to H_2(M, \partial M) \to \mathbb{Z} \xrightarrow{2} \mathbb{Z} \to H_1(M, \partial M) \to 0 , $$
ve $H_2(M, \partial M) = 0$, $H_1(M, \partial M) \cong \mathbb{Z}/2$ olur. İki sınır çemberiyle $N = S^1 \times I$ dairesel halkası için her çember $H_1(N)$'nin üretecine gider. Burada $H_1(\partial N) \cong \mathbb{Z}^2$'den $\mathbb{Z}$ üzerine $(s, t) \mapsto s + t$ dönüşümü vardır ve aynı dizi, sınırı iki çemberin farkı olan bir sınıfın ürettiği $H_2(N, \partial N) \cong \mathbb{Z}$'yi verir. Bölüm 11 bu farkı yönlendirilebilirlik olarak okur.

::: check chk:exc-long-exact
1. $0 \to A_\bullet \to B_\bullet \to C_\bullet \to 0$ kısa tam olsun ve bütün $n$ için $H_n(A_\bullet) = 0$ olsun. Bütün $n$ için $j_* \colon H_n(B_\bullet) \to H_n(C_\bullet)$'nin bir izomorfizma olduğunu gösterin.
2. $H_n(X, \varnothing)$'yi hesaplayın.
3. $X$ yol bağlantılı ve $A \subseteq X$ boş olmayan bir alt küme olsun. $H_0(X, A) = 0$ olduğunu gösterin.
:::
