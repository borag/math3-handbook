---
title: Dehn algoritması
source: content/G17-geometric-group-theory/04-hyperbolic-groups/04-hypg-dehn.md
source_hash: "9444b6c5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $w$ kelimesinin bir $G = \langle S \mid R \rangle$ grubunda $1$ olduğunu göstermek için bağıntı sözcükleri ekleyebilir ve silebiliriz, bu sırada kelime çok daha uzun hâle gelebilir. Dehn, bir adımın böyle her $w$'yi kısalttığı gruplar buldu.

Bir $xy$ kelimesinin devirli eşleniği $yx$ kelimesidir. $r \in R$ olmak üzere $r$ ve $r^{-1}$ kelimelerinin bütün devirli eşleniklerinin sonlu kümesini $R^{\pm}$ ile gösteririz.

::: definition def:hypg-dehn-presentation (Dehn sunumu)
$S$, $G$'nin sonlu bir üreteç kümesi olsun ve $R$, $G$'de $1$ olan kelimelerin sonlu bir kümesi olsun. Boş olmayan ve $G$'de $1$ olan her indirgenmiş $w$ kelimesinin, $\ell(v) < \ell(u)$ koşulunu sağlayan bir $v$ kelimesi için $uv \in R^{\pm}$ olacak şekilde bir $u$ parçası varsa, $\langle S \mid R \rangle$ sunumuna $G$'nin bir **Dehn sunumu** (Dehn presentation) denir.
:::

Böyle bir $w = xuy$ kelimesinde $u$ yerine $v^{-1}$ koyabiliriz. Yeni kelime daha kısadır ve $G$'de aynı değere sahiptir.

::: algorithm alg:hypg-dehn-algorithm (Dehn algoritması)
Girdi: $S^{\pm 1}$ harfleriyle yazılmış bir $w$ kelimesi ve bir Dehn sunumu. Çıktı: aynı değere sahip bir kelime; bu kelime ancak ve ancak $G$'de $w = 1$ ise boştur.

1. $w$ indirgenmiş olana kadar $ss^{-1}$ ve $s^{-1}s$ parçalarını silin.
2. $w$'nin, $uv \in R^{\pm}$ ve $\ell(v) < \ell(u)$ olan bir $u$ parçasını arayın. Böyle bir parça yoksa $w$'yi döndürün.
3. $u$ yerine $v^{-1}$ koyun ve adım 1'e gidin.
:::

Her tur $w$'yi kısaltır, bu yüzden algoritma durur. Tanım gereği, boş olmayan bir son kelime $G$'de $1$ değildir.

::: proposition prop:hypg-dehn-area (Dehn sunumları ve alan)
$\langle S \mid R \rangle$, $G$'nin bir Dehn sunumu olsun. O zaman bu, $G$'nin bir sunumudur ve şu sağlanır:
$$ \operatorname{Area}(w) \leq \ell(w) \qquad \text{her } w \text{ kelimesi için, değeri } 1 \text{ ise; grup: } G . $$ {#eq:hypg-linear}
:::

::: proof
$F(S)$ serbest grubunda $xuy = x(uv)x^{-1} \cdot xv^{-1}y$ olur. Bir devirli eşlenik bir eşlenik olduğundan, her değiştirme bir bağıntı sözcüğünün ya da tersinin bir eşleniğini ayırır. Kelime boş olana kadar en çok $\ell(w)$ değiştirme yapılır. Demek ki $w$, böyle en çok $\ell(w)$ eşleniğin çarpımıdır.
:::

Sonlu bir sunum verilsin. $G$'de $1$ olan bütün $w$ kelimeleri için $\operatorname{Area}(w) \leq K \, \ell(w)$ olacak şekilde $w$'den bağımsız bir $K$ sabiti varsa, bu sunum bir **doğrusal izoperimetrik eşitsizlik** (linear isoperimetric inequality) sağlar. Düzlemde izoperimetrik eşitsizlik, bir alanı sınırın uzunluğunun karesiyle sınırlar. $\mathbb{Z}^2$ grubunun yalnızca bu daha zayıf sınırı vardır (@prop:wmet-area-square).

## Her hiperbolik grubun bir Dehn sunumu vardır

::: theorem thm:hypg-dehn (Hiperbolik grupların Dehn sunumları)
$G$, sonlu $S$ üreteç kümesi için $\delta$-hiperbolik olsun ve $k > 8\delta + 1$ bir tam sayı olsun. $R$, uzunluğu $2k$'den küçük olan, boş olmayan ve $G$'de $1$ olan bütün devirli indirgenmiş kelimelerin kümesi olsun. O zaman $\langle S \mid R \rangle$, $G$'nin bir Dehn sunumudur. Özel olarak $G$ sonlu sunumludur ve Dehn fonksiyonu en çok doğrusaldır.
:::

::: proof
$\ell(u)$, $G$'nin $u$ elemanının uzunluğuysa $u$ kelimesine jeodezik deriz. $w$, boş olmayan ve $G$'de $1$ olan indirgenmiş bir kelime olsun.

*$w$'nin en çok $k$ harfli bir parçası jeodezik değildir.* Bütün bu parçaların jeodezik olduğunu varsayalım. $w$'nin Cayley çizgesindeki yolu bir $c \colon [0, \ell(w)] \to \mathrm{Cay}(G, S)$ dönüşümüdür. $|s - t| \leq k - 1$ ise $s$ ve $t$, uçları tam sayı olan ve uzunluğu en çok $k$ olan bir aralıkta ya da $\ell(w) < k$ ise aralığın tamamında bulunur. Bunun üzerinde $c$ bir jeodeziktir. Demek ki $c$, $k - 1 > 8\delta$ olan bir $(k-1)$-yerel jeodeziktir. @thm:hypg-local-geodesic gereğince uçları farklıdır, yani $G$'de $w \neq 1$ olur; bu bir çelişkidir.

*Bu parça bir bağıntı sözcüğü verir.* $u$, $w$'nin jeodezik olmayan en kısa parçalarından biri olsun ve $v$, $G$'de $u = v$ olan jeodezik bir kelime olsun. O zaman $\ell(v) < \ell(u) \leq k$ olur, bu yüzden $uv^{-1}$ kelimesinin $2k$'den az harfi vardır ve bu kelime $G$'de $1$'dir. Bu kelime devirli indirgenmiştir: $u$ ve $v$ indirgenmiştir. İkisi de aynı harfle bitseydi bu harfi sadeleştirebilirdik ve son harfi atılmış $u$, jeodezik olmayan daha kısa bir parça olurdu. Aynısı ilk harfler için de geçerlidir. $v$ boş ve $u = su's^{-1}$ ise $u'$ boş değildir ve $G$'de $u' = 1$ olur; bu yine bir çelişkidir. Demek ki $uv^{-1} \in R$. Teoremin son cümlesi @prop:hypg-dehn-area ile verilir.
:::

*Süre.* Bir adım bir harfi taşır ya da en çok $k$ harfli bir kelimeyi sabit bir tabloda arar. Tabloda en çok $k$ harfli, jeodezik olmayan $u$ kelimeleri, her biri jeodezik bir $v$ kelimesiyle birlikte bulunur. İki yığın kullanın. Başlangıçta sağ yığın, ilk harf en üstte olacak şekilde $w$'yi tutar ve sol yığın boştur. Sağdan sola bir harf taşıyın. Soldaki son $1, 2, \dots$ ya da $k$ harf tablodaki bir $u$ kelimesini oluşturuyorsa $u$'yu alın ve sağ yığına $v$'yi koyun. Sonunda sağ yığın boştur ve soldaki en çok $k$ harfli bütün parçalar jeodeziktir. Yukarıdaki ispat gereğince sol yığın ancak ve ancak $G$'de $w = 1$ ise boştur.

$n = \ell(w)$ olsun. En çok $n$ değiştirme vardır ve her biri sağ yığına en çok $k - 1$ harf geri koyar. Demek ki sağdan sola en çok $n + (k - 1)n = kn$ harf taşınır ve her taşımadan sonra en çok $k$ arama yapılır. Böylece kelime problemi için adım sayısı en çok bir sabit çarpı $n$'dir.

Tersine, doğrusal izoperimetrik eşitsizliği olan sonlu sunumlu bir grup hiperboliktir [@gromov1987; @bridsonhaefliger1999, Bölüm III.H]. Dehn fonksiyonu $n^2$'den daha yavaş büyüyorsa bile bu geçerlidir [@papasoglu1995]. Bu iki teoremi ispatlamıyoruz ve kullanmıyoruz.

## Bir yüzey için bir bağıntı sözcüğü

Bir yüzey grubu için bir bağıntı sözcüğü yeterlidir. $r = [a, b][c, d]$ olmak üzere $G = \langle a, b, c, d \mid r \rangle$ olsun. Bu, $\pi_1(M_2)$ grubudur. Cins $2$ için @thm:qiso-octagon içindeki $P$ sekizgenini, onun $v_0, \dots, v_7$ köşelerini, $t_k$ hareketlerini ve $\Gamma$ grubunu alalım.

::: lemma lem:hypg-tiling-graph (Döşemenin ayrıtları)
$\Gamma$'nın öyle $a, b, c, d$ üreteçleri vardır ki $g \mapsto gv_0$, $\Gamma$'nın $\{ a, b, c, d \}$ için Cayley çizgesinden $\gamma P$ sekizgenlerinin köşe ve kenarlarının çizgesine bir izomorfizmadır. Her köşede sekiz ayrıt ve sekiz sekizgen vardır. Her sekizgenin kenarları, uygun bir köşeden başlayıp pozitif yönde okunduğunda $[a, b][c, d]$ kelimesini verir.
:::

::: proof
Sekizgenlerin bütün köşeleri $\Gamma$'nın bir yörüngesindedir ve $\Gamma$ serbest olarak etki eder. Demek ki $g \mapsto gv_0$, $\Gamma$'dan köşeler kümesine birebir örten bir dönüşümdür. $h_k \in \Gamma$ ve $h_0 = 1$ olmak üzere $v_k = h_kv_0$ olsun ve indisler $8$ modülüne göre alınarak $x_k = h_k^{-1}h_{k+1}$ olsun. $t_k$ hareketi $j(k)$ kenarını $k$ kenarına ters yönde götürür, bu yüzden $j = j(k)$ ile $t_kh_{j+1} = h_k$ ve $t_kh_j = h_{k+1}$ olur. Demek ki $x_k = h_{j+1}^{-1}h_j = x_{j(k)}^{-1}$. $a = x_0$, $b = x_1$, $c = x_4$, $d = x_5$ için $x_2 = a^{-1}$, $x_3 = b^{-1}$, $x_6 = c^{-1}$, $x_7 = d^{-1}$ elde ederiz. $x_0x_1 \cdots x_7 = h_0^{-1}h_0$ çarpımı $1$'dir, bu yüzden $\Gamma$'da $[a, b][c, d] = 1$ olur.

$\gamma P$'nin $k$ kenarı, $g = \gamma h_k$ olmak üzere $gv_0$'dan $gx_kv_0$'a gider. Demek ki verilen bir $g$ için, her sekizgen pozitif yönde okunduğunda $gv_0$'da başlayan sekiz kenar vardır: her $k$ için bir tane. $gv_0$'daki her ayrıt bunlardan biridir, çünkü iki sekizgeninden biri için orada başlar. Sekiz ayrıtın yönleri farklıdır, bu yüzden $x_k$'ler sekiz farklı elemandır. Her $h_k$, $x_i$ elemanlarının bir çarpımıdır ve $t_k = h_kh_{j+1}^{-1}$ olur. Demek ki $a, b, c, d$, $\Gamma$'yı üretir.
:::

::: lemma lem:hypg-surface-dehn (Cins 2 için Dehn algoritması)
$w$, $a^{\pm1}, b^{\pm1}, c^{\pm1}, d^{\pm1}$ harfleriyle yazılmış, boş olmayan ve $G$'de ya da $\Gamma$'da $1$ olan indirgenmiş bir kelime olsun. O zaman $w$'nin, $r$'nin ya da $r^{-1}$'in bir devirli eşleniğinin parçası olan en az $6$ harfli bir parçası vardır. Demek ki $\langle a, b, c, d \mid r \rangle$, $G$'nin ve $\Gamma$'nın bir Dehn sunumudur ve $G \cong \Gamma$ olur. $G$'de $1$ olan her $w$ kelimesi için $\operatorname{Area}(w) \leq \frac14 \ell(w)$ olur.
:::

::: proof
$\Gamma$'da $r = 1$ olduğundan, $G$'de $1$ olan bir kelime $\Gamma$'da da $1$'dir. Bu yüzden $\Gamma$'da $w = 1$ olsun. @lem:hypg-tiling-graph gereğince $w$, döşemenin çizgesinde kapalı bir yol verir. Bu yol, geldiği ayrıt üzerinden hiçbir zaman geri dönmez. Yolun ikinci kez uğradığı ilk köşede duralım. İki uğrama arasındaki parça, kendini kesmeyen kapalı bir $p$ çokgenidir. $B$ onun ayrıtlarının sayısı olsun. Jordan teoremi (@thm:exc-jordan-brouwer) gereğince bu çokgen kompakt bir $D$ bölgesini sınırlar. Döşemenin hiçbir ayrıtı $p$'yi bir köşe dışında kesmez, bu yüzden $D$, $F \geq 1$ sekizgenin birleşimidir (@fig:hypg-dehn). $F = 1$ ise $r^{\pm1}$'in bir devirli eşleniğinin $8$ harfinin hepsi $w$'de bulunur. $F \geq 2$ olsun.

*Açıların sayımı.* $p$ üzerindeki bir $v$ köşesi için $d(v)$, $D$'nin $v$'deki sekizgenlerinin sayısı olsun. $D$'nin $v$'deki açısı $d(v)\frac{\pi}{4}$'tür. Düzlemdeki bir çokgen, köşegenlerle $B - 2$ üçgene kesilebilir. Aynısı hiperbolik düzlemde de geçerlidir, çünkü diskin $z \mapsto \frac{2z}{1 + |z|^2}$ dönüşümü doğruları düz kirişlere götürür. Demek ki $D$'nin alanı $(B - 2)\pi - \sum_v d(v)\frac{\pi}{4}$ olur (@prop:ccs-hyperbolic-area). Ama $D$, alanı $4\pi$ olan $F$ sekizgenden oluşur (@ex:qiso-octagon-numbers). Buradan şu çıkar:
$$ \sum_{v \in p} \bigl( 4 - d(v) \bigr) = 8 + 16F . $$ {#eq:hypg-angles}

*Öbekler.* $D$'deki bir $f$ sekizgeni için $e(f)$, onun $p$ üzerindeki ayrıtlarının sayısı olsun. Bunlar, $f$'nin ardışık ayrıtlarından oluşan $\rho(f)$ öbek oluşturur. $F \geq 2$ olduğundan $e(f) \leq 7$ olur. $p$'nin her ayrıtı $D$'deki bir sekizgene aittir, bu yüzden $\sum_f e(f) = B$ olur. $p$ üzerindeki bir $v$ köşesi için ancak ve ancak $v$ bir öbeğin içindeyse $d(v) = 1$ olur, bu yüzden böyle $\sum_f (e(f) - \rho(f))$ köşe vardır. Diğerlerinin hepsi için $d(v) \geq 2$ olur. Demek ki @eq:hypg-angles eşitliğinin sol tarafı en çok $2B + \sum_f (e(f) - \rho(f))$ olur ve şu sağlanır:
$$ \sum_f \bigl( 3e(f) - \rho(f) - 16 \bigr) \geq 8 . $$
Bir terim yalnızca $e(f) = 7$ için, $4$ değeriyle, ve $e(f) = 6$ ve $\rho(f) = 1$ için, $1$ değeriyle, pozitiftir. Demek ki en az iki sekizgenin en az $6$ ayrıtlık bir öbeği vardır. $p$'nin başladığı ve bittiği köşe, bu iki öbeğin en çok birinin içindedir. Diğer öbek, $w$'nin en az $6$ harfli bir parçasıdır.

*Sonuçlar.* $uv$, $r^{\pm1}$'in $\ell(u) \geq 6$ olan bir devirli eşleniğiyse $\ell(v) \leq 2$ olur. Demek ki $G$'nin ve $\Gamma$'nın bir Dehn sunumunu elde ederiz ve @prop:hypg-dehn-area gereğince $G \cong \Gamma$ olur. Bir değiştirme kelimeyi en az $4$ kısaltır, bu yüzden en çok $\frac14 \ell(w)$ değiştirme vardır.
:::

::: figure fig:hypg-dehn {fig=g17-hypg-dehn width=1.0}
(a) Sekizgen döşemesinin çizgesinde kapalı bir yol. Bu yol üç sekizgeni sınırlar ve dıştaki iki sekizgenin her birinin $8$ ayrıtından $7$'si yolun üzerindedir. (b) Sağdaki sekizgenin sekizinci ayrıtı bu $7$ ayrıtın yerini alır, böylece yol sekizgenin öbür yanına geçer.
:::

Aynı sayım her $g \geq 2$ cinsi için işler ve $4g$ harfin en az $4g - 2$ tanesinden oluşan bir öbek verir. Cins $1$ için başarısız olmak zorundadır, çünkü $\mathbb{Z}^2$ hiperbolik değildir. Büyük bir dikdörtgende hiçbir karenin dört ayrıtından ikiden fazlası sınırın üzerinde değildir.

::: example ex:hypg-dehn-run (Uzunluğu 16 olan bir kelime)
$w = c\,a\,b\,a^{-1}b^{-1}d^{-1}a\,b\,a^{-1}b^{-1}c\,d\,d\,c^{-1}d^{-1}c^{-1}$ olsun. Bağıntı $[a, b]\,c\,d\,c^{-1}d^{-1} = 1$ olduğunu söyler, bu yüzden $d^{-1}[a, b]\,c\,d = c$ olur. $w$'nin $6$ ile $12$ arasındaki harfleri (uçlar dahil) sol taraftır. Bunların yerine $c$ koyarız ve uzunluğu $10$ olan $c\,[a, b]\,c\,d\,c^{-1}d^{-1}c^{-1}$ kelimesini elde ederiz. Bunun $2$ ile $9$ arasındaki harfleri (uçlar dahil) $r$'dir ve geriye $cc^{-1}$ kalır. Demek ki iki değiştirmeyle $w = 1$ olur. $aca^{-1}c^{-1}$ komütatörünün $6$ harfli bir parçası yoktur, bu yüzden $a$ ile $c$ değişmeli değildir.
:::

::: check chk:hypg-dehn
1. $\langle a, b \mid [a, b] \rangle$ sunumu @def:hypg-dehn-presentation ile verilen özelliğe sahip midir? $w = [a^2, b^2]$ kelimesini deneyin.
2. Uzunluğu en çok $5$ olan hangi kelimeler $\pi_1(M_2)$'de $1$'dir?
3. Tanım yalnızca $R$'nin kelimelerinin $G$'de $1$ olmasını ister. @prop:hypg-dehn-area neden bir sunum verir?
:::
