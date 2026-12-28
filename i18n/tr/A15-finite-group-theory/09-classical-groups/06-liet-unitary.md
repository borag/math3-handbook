---
title: Üniter gruplar
source: content/A15-finite-group-theory/09-classical-groups/06-liet-unitary.md
source_hash: "10993eeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Plan aynıdır, ama iki şey yenidir. İzometrilerin determinantı 1'den farklı olabilir ve gruplardan birini transveksiyonları üretmez.

$V = \mathbb{F}_{q^2}^n$, dejenere olmayan bir $B$ Hermitsel formuyla alınsın. Kısım 9.2'deki gibi $N(a) = a\bar a$ yazarız.

## Transveksiyonlar

::: definition def:liet-su-transvection (Üniter transveksiyon) {lean="none: not in Mathlib"}
$a \in V$ izotrop olsun ve $c \in \mathbb{F}_{q^2}^\times$ için $c + \bar c = 0$ olsun. $t_{a,c}(v) = v + cB(a, v)a$ dönüşümüne, merkezi $\langle a \rangle$ olan **üniter transveksiyon** (unitary transvection) denir. Ayrıca $t_{a,0} = 1$ alırız.
:::

Bu bir transveksiyondur, bu yüzden determinantı 1'dir. Bir izometridir, çünkü $B(t_{a,c}v, t_{a,c}w) - B(v, w) = (c + \bar c)B(v, a)B(a, w) = 0$'dır. Burada $B(a, a) = 0$'ı kullandık. Önceki gibi $t_{a,c}t_{a,d} = t_{a,c+d}$, $gt_{a,c}g^{-1} = t_{ga,c}$ ve $t_{ba,c} = t_{a,cb\bar b}$'dir. $c + \bar c = 0$ olan $q$ tane $c$ elemanı vardır. Demek ki izotrop bir $x = \langle a \rangle$ noktası için $t_{a,c}$'ler, mertebesi $q$ olan ve yalnızca $x$'e bağlı olan değişmeli bir $A_x$ grubu oluşturur. Bu grup $x$'in sabitleyeninde normaldir.

::: proposition prop:liet-su-two (İki boyut) {lean="none: not in Mathlib"}
$\mathrm{SU}_2(q) \cong \mathrm{SL}_2(q)$'dur ve $\mathrm{SU}_2(q)$'yu üniter transveksiyonları üretir.
:::

::: proof
$(e, f)$, $V$'nin bir hiperbolik ikilisi olsun. $\bar\delta = -\delta$ olan bir $\delta \ne 0$ seçin. $W = \{xe + y\delta f : x, y \in \mathbb{F}_q\}$ kümesi, $\mathbb{F}_q$ üzerinde 2 boyutlu olan ve $V$'yi geren bir uzaydır. $w = xe + y\delta f$ ve $w' = x'e + y'\delta f$ için $B(w, w') = xy'\delta + yx'\bar\delta = \delta(xy' - yx')$'dür. Demek ki $W$ üzerinde form, $\delta$ ile determinantın çarpımıdır. $\mathrm{SL}_2(q)$, $W$ üzerinde $e, \delta f$ tabanıyla etki etsin ve matrisleri $V$'ye genişletin. Bunlar $B$'yi $W$ üzerinde, dolayısıyla $V$ üzerinde korur. Bu, $\mathrm{SL}_2(q)$'yu $\mathrm{SU}_2(q)$'ya gömer. @eq:liet-orders gereğince iki grubun da mertebesi $q(q^2 - 1)$'dir. Demek ki eşittirler.

$W$'nin bir transveksiyonu, $a = xe + y\delta f \in W$, $w = x'e + y'\delta f$ ve $b \in \mathbb{F}_q$ olmak üzere $w \mapsto w + b(xy' - yx')a$ biçimindedir. Bu, $c = b\delta^{-1}$ olan $t_{a,c}$'dir ve $\bar c = -c$'dir. @thm:pslq-generate gereğince bu elemanlar grubu üretir.
:::

Şimdi $n \ge 3$ olsun. $B(v, v) = 1$ ise $v$'ye *birim vektör* deriz. $v, w$ birim vektörler olmak üzere bir $\langle v, w \rangle$ düzlemi ancak ve ancak $N(B(v, w)) \ne 1$ ise dejenere değildir, çünkü $B$'nin onun üzerindeki matrisinin determinantı $1 - B(v, w)B(w, v)$'dir.

::: proposition prop:liet-su-generate (Özel üniter grubun üreteçleri) {lean="none: not in Mathlib"}
$n \ge 2$ ve $(n, q) \ne (3, 2)$ olsun. O zaman $\mathrm{SU}_n(q)$'yu üniter transveksiyonları üretir.
:::

::: proof
*İspatın planı.* $T$, üniter transveksiyonların ürettiği grup olsun. $T$'nin birim vektörler üzerinde geçişli olduğunu gösteririz. Sonra bir birim vektörün sabitleyeniyle $n$ üzerinden tümevarım kullanırız. Tümevarım, $\mathrm{SU}_4(2)$ grubu için $(3, 2)$ durumunu gerektirirdi, bu yüzden bu grup için ayrı bir akıl yürütme veririz. $n = 2$ durumu bitmiştir.

*Adım 1: dejenere olmayan bir düzlemdeki ikililer.* $v, w$, dejenere olmayan bir $P$ düzleminde birim vektörler olsun. @thm:liet-witt gereğince $P$'nin bir $g$ izometrisi $v$'yi $w$'ye götürür. $g$'yi, $P$'nin, $w$'yi sabit bırakan ve ona ortogonal vektörleri $\det(g)^{-1}$ ile çarpan izometrisiyle çarpın. Demek ki $g \in \mathrm{SU}(P)$ alabiliriz. @prop:liet-su-two gereğince $g$, $a \in P$ olan $t_{a,c}$ transveksiyonlarının bir çarpımıdır ve bunlar $V$ üzerinde de tanımlıdır. Demek ki $T$'nin bir elemanı $v$'yi $w$'ye götürür ve $P^\perp$'nin bütün vektörlerini sabit bırakır. Bu, $N(\lambda) = 1$ olan $w = \lambda v$ için de geçerlidir: $y \in \{v\}^\perp$ bir birim vektör olmak üzere $P = \langle v, y \rangle$ alın.

*Adım 2: $n \ge 3$ ve $(n, q) \ne (3, 2)$ için $T$ birim vektörler üzerinde geçişlidir.* $v, w$, $\langle v, w \rangle$ dejenere bir düzlem olacak biçimde birim vektörler olsun. Bu düzlem, bütün düzleme ortogonal olan bir $r \ne 0$ vektörü içerir. Demek ki $r$ izotroptur ve $N(\lambda) = 1$ ve $\rho \ne 0$ olmak üzere $w = \lambda v + \rho r$'dir. Adım 1 gereğince $v$'nin yerine $\lambda v$ koyabiliriz ve $\rho r$ için $r$ yazarız. Demek ki $w = v + r$ ve $B(v, r) = B(r, r) = 0$'dır. $\langle v, y \rangle$ ve $\langle w, y \rangle$ dejenere olmayacak biçimde bir $y$ birim vektörü arıyoruz. O zaman Adım 1, $v$'yi $y$'ye ve $y$'yi $w$'ye götürür. @lem:liet-hyperbolic gereğince $(r, f)$ hiperbolik bir ikili olacak biçimde bir $f \in \{v\}^\perp$ vardır.

$n \ge 4$ ise $y$, $v$, $r$ ve $f$'ye ortogonal bir birim vektör olsun. O zaman $B(v, y) = B(w, y) = 0$'dır.

$n = 3$ ise $q \ge 3$'tür ve $N(\gamma) \ne 1$ olan bir $\gamma \ne 0$ vardır. $\bar\sigma\gamma + \sigma\bar\gamma = 1$ olmak üzere $y = \sigma r + \gamma f$ olsun. Böyle bir $\sigma$ vardır, çünkü $a \mapsto a + \bar a$, $\mathbb{F}_q$ üzerine örtendir. O zaman $B(y, y) = 1$, $B(v, y) = 0$ ve $B(w, y) = B(r, y) = \gamma$'dır.

*Adım 3: tümevarım.* $n \ge 3$ ve $(n, q) \ne (3, 2)$, $(4, 2)$ olsun. $v$ bir birim vektör ve $g \in \mathrm{SU}_n(q)$ olsun. Adım 2 gereğince $tgv = v$ olan bir $t \in T$ vardır. O zaman $tg$, $\{v\}^\perp$'yi kendisine 1 determinantıyla gönderir. Tümevarımla $a \in \{v\}^\perp$ olan $t_{a,c}$ transveksiyonlarının bir çarpımıdır ve bunlar $v$'yi sabit bırakır. Demek ki $tg \in T$ ve $g \in T$ olur.

*Adım 4: $\mathrm{SU}_4(2)$ grubu.* $q = 2$, $n = 4$ olsun ve $T_v$, bir $v$ birim vektörünün $T$ içindeki sabitleyeni olsun. $T_v$'nin $\{v\}^\perp$'nin birim vektörleri üzerinde geçişli olduğunu iddia ediyoruz. Bu geçerliyse $g \in \mathrm{SU}_4(2)$ ve bir $u \in \{v\}^\perp$ birim vektörü alın. $T$'nin bir elemanı ve $T_v$'nin bir elemanıyla, $v$ ve $u$'yu sabit bırakan bir elemana ulaşırız. Bu eleman $\{u, v\}^\perp$ düzlemi üzerinde $\mathrm{SU}_2(2)$'nin bir elemanı olarak etki eder, bu yüzden @prop:liet-su-two gereğince $T$'dedir.

İddia için $u, u'$, $\{v\}^\perp$'de birim vektörler olsun. Orantılılarsa ya da dejenere olmayan bir düzlem geriyorlarsa, $\{v\}^\perp$ uzayındaki Adım 1 $u$'yu $u'$'ye götürür ve $v$'yi sabit bırakır. Değilse Adım 2'deki gibi, $r$ izotrop ve $u$ ile $v$'ye ortogonal olmak üzere $u' = u + r$ olduğunu varsayabiliriz. Bunun için $T$'nin bir elemanını yazalım. Karakteristik 2'dir ve $c = 1$, $c + \bar c = 0$'ı sağlar. $y$ izotrop ve $B(r, y) = 0$ ise $r + y$ de izotroptur ve $s_y = t_{r+y,1}t_{y,1}t_{r,1}$, $x \mapsto x + B(y, x)r + B(r, x)y$ dönüşümüdür. Gerçekten, üç vektör ikişer ikişer ortogonaldir. Demek ki $s_y(x) - x$, $B(r, x)r$, $B(y, x)y$ ve $B(r + y, x)(r + y)$'nin toplamıdır. $\omega \in \mathbb{F}_4$, $\omega^2 = \omega + 1$ olan bir eleman olsun; o zaman $\bar\omega = \omega + 1$ ve $N(\omega) = 1$'dir. $y_1 = \omega u + v$ ve $y_2 = \bar\omega u + v$ vektörleri izotroptur ve $r$'ye ortogonaldir. $B(r, u) = B(r, v) = 0$'dan $s_{y_1}s_{y_2}(v) = v + (1 + 1)r = v$ ve $s_{y_1}s_{y_2}(u) = u + (\bar\omega + \omega)r = u + r$ elde ederiz. Demek ki $s_{y_1}s_{y_2}$, $T_v$'nin gereken elemanıdır.
:::

$(3, 2)$ durumu gerçek bir istisnadır. Mertebesi 216 olan $\mathrm{SU}_3(2)$ grubunda transveksiyonlar yalnızca mertebesi 54 olan bir alt grup üretir. Programımızın testleri bu sayıyı hesaplar ve @exr:liet-psu32 grubun çözülebilir olduğunu gösterir.

## Basit gruplar

$n \ge 3$ olsun, $(r, f)$ hiperbolik bir ikili olsun ve $u$, $r$ ve $f$'ye ortogonal bir birim vektör olsun. $N(\alpha) + s + \bar s = 0$ olan $\alpha, s \in \mathbb{F}_{q^2}$ için $h_{\alpha,s}$, $r \mapsto r$, $u \mapsto u - \bar\alpha r$ ve $f \mapsto f + \alpha u + sr$ olan ve $\{r, f, u\}^\perp$ üzerinde birim dönüşüm olan doğrusal dönüşüm olsun. $B$'yi korur. Örneğin $f$'nin görüntüsünün değeri $N(\alpha) + s + \bar s = 0$'dır ve $u$'nun görüntüsüyle değeri $\alpha - \alpha = 0$'dır. Demek ki $h_{\alpha,s} \in \mathrm{SU}_n(q)$'dur. Her $\alpha$ için bir $s$ vardır, çünkü $s \mapsto s + \bar s$ örtendir. Bir hesap daha $h_{\alpha,s}h_{\beta,t} = h_{\alpha+\beta,\,s+t-\bar\alpha\beta}$ verir. Bunu öbür sıradaki çarpımla karşılaştırırız. $h_{0,c} = t_{r,c}$ olduğundan şunu elde ederiz:
$$
[h_{\alpha,s}, h_{\beta,t}] = t_{r,c} \qquad \text{burada } c = \bar\beta\alpha - \bar\alpha\beta .
$$ {#eq:liet-su-commutator}

::: theorem thm:liet-su-simple (Basit üniter gruplar) {lean="none: not in Mathlib"}
$n \ge 2$ olsun. $\mathrm{PSU}_2(2)$, $\mathrm{PSU}_2(3)$ ve $\mathrm{PSU}_3(2)$ dışında $\mathrm{PSU}_n(q)$ grubu, değişmeli olmayan bir basit gruptur.
:::

::: proof
*$n = 2$ durumu.* @prop:liet-su-two önermesindeki izomorfizma $\pm 1$ skalerlerini $\pm 1$'e gönderir. Demek ki $\mathrm{PSU}_2(q) \cong \mathrm{PSL}_2(q)$'dur ve bu, $q = 2, 3$ istisnalarıyla @thm:pslq-simple teoremidir.

*$n \ge 3$ durumu.* $G = \mathrm{SU}_n(q)$, izotrop noktaların $X$ kümesi üzerinde etki etsin. @lem:pslq-iwasawa lemmasının varsayımlarını kontrol edelim.

*İlkel.* Önce doğrudaş olmayan izotrop noktaların sıralı ikililerine bakalım. @thm:liet-witt gereğince bir $g$ izometrisi $(x, y)$'yi $(x', y')$'ye götürür. $\{x', y'\}^\perp$ uzayı dejenere değildir ve 0 değildir. Demek ki $x'$ ve $y'$'yü sabit bırakan ve bu uzayın bir birim vektörünü $\det(g)^{-1}$ ile çarpan bir izometri vardır. Düzeltmeden sonra $\det g = 1$ olur. Demek ki $G$ bu ikililer üzerinde geçişlidir. $n = 3$ için Witt indeksi 1'dir, bu yüzden farklı hiçbir iki nokta doğrudaş değildir. O zaman $G$, $X$ üzerinde 2 kat geçişlidir ve @prop:prim-two-transitive gereğince ilkeldir.

$n \ge 4$ olsun ve doğrudaş farklı noktalara bakalım. Yine, $N(d) = 1$ olan her $d$ için, $\langle e_1 \rangle$ ve $\langle e_2 \rangle$ noktalarını sabit bırakan ve determinantı $d$ olan bir izometri gerekir. @lem:liet-hyperbolic gereğince ortogonal $(e_1, f_1)$ ve $(e_2, f_2)$ hiperbolik ikilileri vardır. $e_1 \mapsto ae_1$ ve $f_1 \mapsto \bar a^{-1}f_1$ olan ve $\{e_1, f_1\}^\perp$ üzerinde birim dönüşüm olan dönüşüm, determinantı $a\bar a^{-1} = a^{1-q}$ olan bir izometridir. $a^{1-q}$ kuvvetleri, $\mathbb{F}_{q^2}^\times$ devirli grubunun mertebesi $(q^2 - 1)/(q - 1) = q + 1$ olan bir alt grubunu oluşturur. Demek ki bunlar $N(d) = 1$ olan bütün $d$'lerdir. Şimdi @lem:liet-primitive uygulanır.

*Çekirdek.* $g \in G$ her izotrop noktayı sabit bıraksın. @thm:liet-hermitian teoremindeki gibi, $(e_i, f_i)$ hiperbolik ikililerinden ve, $n$ tek sayı ise, bir $u$ birim vektöründen oluşan bir taban alın. Bu $e_i$ ve $f_i$'ler skalerlerle çarpılır. $c \ne 0$ ve $c + \bar c = 0$ ise $e_i + cf_i$ izotroptur, bu yüzden $e_i$ ile $f_i$'nin skalerleri eşittir. $e_1 + e_i$ vektörleri de izotroptur. Demek ki $g$ bütün bu vektörler üzerinde aynı $\lambda$ skalerine sahiptir. $n$ tek sayı ise $a + \bar a = -1$ olsun. O zaman $e_1 + af_1 + u$ izotroptur ve $gu = \lambda u$ olur. Demek ki $g$ bir skaler matristir. Skaler matrisler bütün noktaları sabit bırakır.

*$A_x$ alt grubu.* Değişmelidir ve $x$'in sabitleyeninde normaldir. Eşlenikleri, $y \in X$ olan bütün $A_y$ gruplarıdır. $(n, q) \ne (3, 2)$ olduğundan @prop:liet-su-generate gereğince $G$'yi üretirler.

*Mükemmel.* @eq:liet-su-commutator içinde $\alpha = 1$ alın. O zaman $c = \bar\beta - \beta$'dır. $\beta \mapsto \bar\beta - \beta$ dönüşümü toplamsaldır ve çekirdeği $\mathbb{F}_q$'dur. Demek ki $q$ değeri vardır ve bunlar $c + \bar c = 0$ olan bütün $c$'lerdir. Dolayısıyla $x = \langle r \rangle$ için $A_x \le G'$ olur. $G'$ normal olduğundan bütün $A_y$'leri içerir ve bu yüzden $G' = G$ olur.

*İstisnalar.* $\mathrm{PSU}_2(2)$ ve $\mathrm{PSU}_2(3)$, çözülebilir $\mathrm{PSL}_2(2)$ ve $\mathrm{PSL}_2(3)$ gruplarıdır. $\mathrm{PSU}_3(2)$ grubunun mertebesi 72'dir. Sylow teoremleri gereğince bir ya da dört Sylow 3-alt grubu vardır. Bir tane varsa bu, mertebesi 9 olan bir normal alt gruptur. Dört tane varsa grup bunları geçişli olarak permüte eder. Bu etkinin çekirdeği normal bir alt gruptur ve ne 1'dir ne de bütün gruptur, çünkü $72 > 4!$'dir. Demek ki $\mathrm{PSU}_3(2)$ basit değildir.
:::

::: example ex:liet-psu33 (Yirmi sekiz nokta)
$q = 3$ ve $n = 3$ olsun. $\mathbb{F}_9$ üzerindeki projektif düzlemde $(27 + 1)(9 - 1)/(9 - 1) = 28$ izotrop nokta vardır. Bunların herhangi ikisi, $V$'nin dejenere olmayan bir düzlemini gerer ve bu düzlem $q + 1 = 4$ izotrop nokta içerir. Demek ki 28 nokta, böyle $28 \cdot 27/(4 \cdot 3) = 63$ *kesen doğru* üzerindedir ve her nokta bunların $27/3 = 9$ tanesi üzerindedir. @fig:liet-unitary bunları gösterir.

Mertebesi 6048 olan $\mathrm{SU}_3(3) = \mathrm{PSU}_3(3)$ grubu 28 nokta üzerinde 2 kat geçişlidir. 27 tane $h_{\alpha,s}$ elemanı $\langle r \rangle$'yi sabit bırakır ve $\langle f \rangle$'yi öbür 27 noktaya götürür.
:::

::: figure fig:liet-unitary {fig=a15-liet-unitary width=0.92}
$q = 3$ için 28 izotrop nokta, yedişer noktalı dört halka üzerinde; öyle ki dairenin $1/7$'si kadar bir dönme $\mathrm{SU}_3(3)$'ün mertebesi 7 olan bir elemanına karşılık gelir. Dokuz resmin her biri bir kesen doğruyu, dört noktasıyla birlikte bir dörtgen olarak gösterir. Dokuz doğrunun dönmeleri 63 kesen doğrunun hepsidir.
:::

::: check chk:liet-unitary
1. $\mathbb{F}_{q^2}^3$'ün, bir Hermitsel formla, kaç izotrop noktası vardır ve kaç kesen doğru vardır?
2. 3 boyutta farklı izotrop noktaların hiçbir çifti neden doğrudaş olamaz?
3. @thm:liet-su-simple ispatının hangi adımı $\mathrm{PSU}_3(2)$ için geçerli değildir?
:::
