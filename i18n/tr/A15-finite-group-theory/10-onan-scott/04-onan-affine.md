---
title: Afin ve hemen hemen basit gruplar
source: content/A15-finite-group-theory/10-onan-scott/04-onan-affine.md
source_hash: "ea32901b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlkel grupların ilk iki türü, kaidesi değişmeli ya da basit olanlardır. Bölüm 1 birinci türü bütünüyle ele aldı.

## Afin tip

Kaidesi değişmeli olan ilkel bir $G$ grubu *afin tiplidir*. O zaman @thm:prim-two-minimal ve @thm:prim-affine gereğince $V$ kaidesi, mertebesi $p^d$ olan elemanter değişmeli düzenli bir gruptur. Noktalar $V$'nin vektörleridir ve $\mathrm{GL}_d(p)$'nin indirgenemez bir $G_0$ alt grubuyla $G = V \rtimes G_0$'dır. Tersine, her indirgenemez alt grup böyle bir grup verir. Demek ki afin tipli ilkel gruplar, asal cisimler üzerindeki indirgenemez doğrusal gruplarla aynı şeydir.

Bu, @lem:onan-maximal-invariant ile uyumludur. $V$ grubu düzenlidir, bu yüzden $G$ ancak ve ancak $V$'nin $G_0$-değişmez alt grupları yalnızca $0$ ve $V$ ise ilkeldir.

## Hemen hemen basit tip

::: theorem thm:onan-almost-simple (Kaidesi basit olan ilkel gruplar) {lean="none: not in Mathlib"}

1. $G \le \operatorname{Sym}(X)$ ilkel olsun ve $T = \operatorname{Soc}(G)$, değişmeli olmayan bir basit grup olsun. O zaman eşleme, $G$'den $\operatorname{Inn}(T)$ ile $\operatorname{Aut}(T)$ arasındaki bir gruba bir izomorfizma verir. Demek ki $G$ hemen hemen basittir. $G_x$ nokta sabitleyeni, $G$'nin $T$'yi içermeyen maksimal bir alt grubudur ve $|X| = |T : T \cap G_x|$'tir.
2. Tersine, değişmeli olmayan bir $T$ basit grubu için $\operatorname{Inn}(T) \le G \le \operatorname{Aut}(T)$ olsun ve $M$, $G$'nin $\operatorname{Inn}(T)$'yi içermeyen maksimal bir alt grubu olsun. O zaman $G$'nin $M$'nin yan kümeleri üzerindeki etkisi sadık ve ilkeldir, kaidesi de $\operatorname{Inn}(T)$'dir.
:::

::: proof
1. $T$ grubu $G$'de normaldir ve $1$ ile kendisinden başka normal alt grubu yoktur, bu yüzden bir minimal normal alt gruptur. İkinci bir tanesi $T$ kaidesinin içinde olurdu. Demek ki tek minimal normal alt grup $T$'dir ve @prop:onan-embedding gereğince $C_G(T) = 1$'dir. Dolayısıyla $G \to \operatorname{Aut}(T)$ birebirdir ve $T$'yi $\operatorname{Inn}(T)$ üzerine gönderir. @cor:prim-maximal gereğince $G_x$ grubu $G$'de maksimaldir. $T$ grubu geçişlidir, bu yüzden $G_x$'in içinde değildir ve $|X| = |T : T_x|$'tir.
2. $G/M$ üzerindeki etki @cor:prim-maximal gereğince ilkeldir. $R \ne 1$, $G$'nin bir normal alt grubu olsun. $R \cap \operatorname{Inn}(T) = 1$ ise @lem:sdp-commute gereğince $R$, $\operatorname{Inn}(T)$'yi merkezler. @eq:gfit-inner-conjugate gereğince, bütün $c_t$'lerle değişmeli olan bir otomorfizma $c_{\alpha(t)} = c_t$'yi, dolayısıyla bütün $t$'ler için $\alpha(t) = t$'yi sağlar. Bu $R = 1$ verir ve bir çelişkidir. Demek ki $R \cap \operatorname{Inn}(T) \ne 1$'dir ve $R$, $\operatorname{Inn}(T)$ basit grubunu içerir. Dolayısıyla $\operatorname{Inn}(T)$ tek minimal normal alt gruptur ve kaidedir. Etkinin çekirdeği $M$'nin içinde bir normal alt gruptur. $\operatorname{Inn}(T)$'yi içermez, bu yüzden $1$'dir.
:::

Kaidesi değişmeli olmayan bir basit grup olan ilkel bir grup *hemen hemen basit tiplidir*. Teorem, bu grupların aranmasını hemen hemen basit grupların maksimal alt gruplarının aranmasına çevirir. Bir liste vermez. Tek bir basit grup için bu uzun bir çalışma olabilir ve Bölüm 11 cevabı yalnızca indeksi bir asalın kuvveti olan alt gruplar için verir.

2\. madde, $M$'nin $\operatorname{Inn}(T)$'yi içermemesini gerektirir. $M = A_5$ grubu $S_5$'te maksimaldir, ama $S_5$'in onun iki yan kümesi üzerindeki etkisi sadık değildir.

Burada bir soru açık kalıyor: $T$ düzenli olabilir mi, yani $T \cap G_x = 1$ olabilir mi? Yanıt hayırdır. İspatımız Schreier sanısını varsayar, dolayısıyla sonunda sonlu basit grupların sınıflandırılmasına dayanır. Bkz. @prop:onan-inner.

## Derecesi 5, 6, 7 ve 8 olan ilkel gruplar

::: example ex:onan-small (5'ten 8'e kadar dereceler)
Tabloda, permütasyon izomorfizması farkıyla, bu derecelerin bütün ilkel grupları vardır. 5, 4, 7 ve 7 sayıları [@oeisa000019] ile aynıdır.

| Derece | Afin tip | Hemen hemen basit tip |
| --- | --- | --- |
| 5 | $\mathbb{Z}/5$, $D_5$, $\mathrm{AGL}_1(5)$ | $A_5$, $S_5$ |
| 6 | yok | $\mathrm{PSL}_2(5)$, $\mathrm{PGL}_2(5)$, $A_6$, $S_6$ |
| 7 | $\mathbb{Z}/7$, $D_7$, $7{:}3$, $\mathrm{AGL}_1(7)$ | $\mathrm{PSL}_3(2)$, $A_7$, $S_7$ |
| 8 | $\mathrm{AGL}_1(8)$, $\mathrm{A\Gamma L}_1(8)$, $\mathrm{AGL}_3(2)$ | $\mathrm{PSL}_2(7)$, $\mathrm{PGL}_2(7)$, $A_8$, $S_8$ |

Burada $7{:}3$, $a \in \{1, 2, 4\}$ olmak üzere $\mathbb{F}_7$'nin $x \mapsto ax + b$ dönüşümlerinin grubudur. $\mathrm{A\Gamma L}_1(8)$ grubu, $a \ne 0$ olmak üzere $\mathbb{F}_8$'in $x \mapsto ax^{2^i} + b$ dönüşümlerinden oluşur, bu yüzden mertebesi $8 \cdot 7 \cdot 3 = 168$'dir. $\mathrm{PSL}_2(5)$ ve $\mathrm{PSL}_2(7)$ grupları bir projektif doğrunun 6 ve 8 noktası üzerinde, $\mathrm{PSL}_3(2)$ ise $\mathbb{F}_2^3$'ün sıfırdan farklı 7 vektörü üzerinde etki eder.

Asal bir $p$ derecesi için afin grupları elle bulmak kolaydır. Bunlar, $p - 1$'in her böleni için bir tane olmak üzere, $H \le \mathrm{GL}_1(p)$ olan $V \rtimes H$ gruplarıdır. Bu, $p = 5$ için üç, $p = 7$ için dört grup verir. 8 derecesi için, mertebesi 168 olan $\mathrm{GL}_3(2)$ grubunun indirgenemez alt grupları gerekir. Bunların mertebeleri 7, 21 ve 168'dir. 6 derecesinde afin grup yoktur, çünkü 6 bir asal kuvveti değildir.

`Small` programı bu grupların üreteçlerini yazar, `TestSmall` ise her birinin ilkel olduğunu kontrol eder ve tipini bulur. $n \le 7$ için `TestPairs` testi bütün permütasyon ikililerini de tarar. Bulduğu ilkel grupların mertebeleri tam olarak tablodaki mertebelerdir.
:::

Mertebe ve derece tipi belirlemez. $\mathrm{A\Gamma L}_1(8)$ ve $\mathrm{PSL}_2(7)$ gruplarının ikisinin de derecesi 8, mertebesi 168'dir. Biri çözülebilir, öbürü basittir.

## İki minimal normal alt grup

@thm:prim-two-minimal teoreminin 3. durumunda kaidenin iki parçası vardır. Sıradaki önerme bu durumda $N_x$ sabitleyenini bulur.

::: proposition prop:onan-two-minimal (İki minimal normal alt grup) {lean="none: not in Mathlib"}
$G$, $M$ ve $C$ olmak üzere iki minimal normal alt grubu olan ilkel bir grup ve $N = \operatorname{Soc}(G) = M \times C$ olsun. O zaman bir $\theta \colon M \to C$ izomorfizması için $N_x$ şudur:
$$
N_x = \{(u, \theta(u)) : u \in M\}
$$ {#eq:onan-graph}
Basit çarpanlarla $M = T_1 \times \dots \times T_m$ ise $C = \theta(T_1) \times \dots \times \theta(T_m)$'dir ve $N_x$, $i = 1, \dots, m$ için $T_i \times \theta(T_i)$'nin tam köşegen alt gruplarının çarpımıdır. $G$ grubu $m$ tane $\{T_i, \theta(T_i)\}$ çiftini geçişli olarak permüte eder.
:::

::: proof
@thm:prim-two-minimal gereğince $M$ ve $C$'nin ikisi de düzenlidir. Demek ki $|N_x| = |N|/|X| = |M|$'dir. $N_x \to M$ izdüşümünün çekirdeği $N_x \cap C = C_x = 1$'dir ve mertebeler gereğince $N_x \to M$ bir izomorfizmadır. Aynı biçimde $N_x \to C$ de öyledir. Demek ki $N_x$, bir $\theta$ izomorfizmasının grafiğidir. $C$'nin basit normal alt grupları $M$'ninkilerin görüntüleridir ve grafik, $T_i \to \theta(T_i)$ dönüşümlerinin grafiklerine ayrılır.

Bu grafikler, @lem:onan-scott anlamında $N_x$'in bloklarıdır. Bloklara bölüntü tektir, bu yüzden $G_x$ blokları permüte eder. $G$, $T_1, \dots, T_m$'yi geçişli olarak permüte ettiğinden @lem:onan-maximal-invariant, $G_x$'in de bunu yaptığını gösterir. Demek ki $G_x$ çiftler üzerinde geçişlidir. $N$'nin bir elemanı her çarpanı kendisine gönderir ve $G = NG_x$'tir.
:::

$m = 1$ için $N \cong T^2$'dir ve $N_x$ bir tam köşegen alt gruptur. 60 nokta üzerindeki $A_5 \times A_5$ örneği bu türdendir. Böyle gruplar sonraki kısmın köşegen tipine girer. $m \ge 2$ için grup, @thm:onan-scott ispatının gösterdiği gibi, çarpım tiplidir.

::: check chk:onan-affine
1. Afin tipli kaç ilkel grubun derecesi 13'tür? Kaçının derecesi 4'tür?
2. $S_5$'in hangi maksimal alt grubu derecesi 10 olan ilkel bir etki verir?
3. $A_5$ grubunun, mertebeleri 12, 10 ve 6 olan maksimal alt grupları vardır. İlkel etkilerinin dereceleri nedir?
:::
