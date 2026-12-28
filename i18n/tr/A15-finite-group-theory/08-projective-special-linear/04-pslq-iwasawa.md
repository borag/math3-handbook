---
title: "Iwasawa lemması ve basitlik"
source: content/A15-finite-group-theory/08-projective-special-linear/04-pslq-iwasawa.md
source_hash: "c0069eb4"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İlkel bir grubun bir normal alt grubu ya geçişlidir ya da bütün noktaları sabit bırakır. Bu güçlü bir kısıtlamadır, ama $S_4$ ilkeldir ve basit değildir. Iwasawa 1941'de hangi ek bilginin basitliği verdiğini buldu: bir noktanın sabitleyeninde, yeterince çok eşleniği olan değişmeli bir normal alt grup [@iwasawa1941]. Onun ispatının arkasındaki genel ifadeye **Iwasawa lemması** (Iwasawa's lemma) diyoruz.

::: lemma lem:pslq-iwasawa (Iwasawa lemması) {lean="none: Mathlib has MulAction.IwasawaStructure, and the tie is not made yet"}
$G$, bir $X$ kümesi üzerinde ilkel olarak etki eden ve çekirdeği $K = \{g \in G : gy = y \text{, her } y \in X\}$ olan bir grup olsun. $x \in X$ ve $A$, $G_x$ sabitleyeninin bir normal alt grubu olsun. Şunları varsayalım:

1. $A$ değişmelidir,
2. $g \in G$ olmak üzere $gAg^{-1}$ eşlenikleri $G$'yi üretir ve
3. $G$ mükemmeldir.

O zaman $G$'nin her $N$ normal alt grubu için $N \le K$ ya da $N = G$'dir. $G \ne K$ ise $G/K$ değişmeli olmayan bir basit gruptur.
:::

::: proof
$N$, $N \not\le K$ olan bir normal alt grup olsun. $N$'nin $G/K$'deki görüntüsü, ilkel bir permütasyon grubunun 1'den farklı bir normal alt grubudur. @thm:prim-normal-transitive gereğince $X$ üzerinde geçişlidir. Demek ki @lem:prim-transitive gereğince $G = NG_x$'tir.

$NA$'nın $A$'nın bütün eşleniklerini içerdiğini gösteriyoruz. $n \in N$ ve $h \in G_x$ ile $g = nh$ yazın. $A$, $G_x$'te normal olduğundan $gAg^{-1} = nAn^{-1}$ olur. Her $nan^{-1} = (nan^{-1}a^{-1})a$ elemanı $NA$'dadır, çünkü $N$ normaldir. 2. koşul gereğince bu, $G = NA$ verir. O zaman $G/N = NA/N$, $A$'nın bir bölüm grubudur ve 1. koşul gereğince değişmelidir. Demek ki $G' \le N$ ve 3. koşul gereğince $N = G$ olur.

$G/K$'nin 1'den farklı bir normal alt grubu, $G$'nin $N \ne K$ olan bir $N \ge K$ normal alt grubunun görüntüsüdür, dolayısıyla $N = G$'dir. Demek ki $G/K$, 1 değilse basittir. Mükemmel bir grubun bir bölüm grubu mükemmeldir ve 1'den farklı mükemmel bir grup değişmeli değildir.
:::

Lemma bir makinedir: hesaplayabildiğimiz üç koşul girer, bütün normal alt gruplar üzerine bir ifade çıkar. $\mathrm{SL}_n(q)$ gibi gruplar için yapılmıştır. Nokta, projektif uzayın bir noktasıdır ve $A$, merkezi bu nokta olan transveksiyonlardan oluşur.

::: theorem thm:pslq-simple (Basitlik) {lean="none: Mathlib has rank two over fields with at least four elements"}
$n \ge 3$ olsun ya da $n = 2$ ve $q \ge 4$ olsun.

1. $\mathrm{SL}_n(q)$ grubunun bir normal alt grubu ya skaler matrislerden oluşur ya da $\mathrm{SL}_n(q)$'dur.
2. $\mathrm{PSL}_n(q)$ grubu, değişmeli olmayan bir basit gruptur.
:::

::: proof
@lem:pslq-iwasawa lemmasını $G = \mathrm{SL}_n(q)$ grubuna ve noktaların $X$ kümesine uyguluyoruz. Etki @lem:pslq-points gereğince 2 kat geçişlidir ve $|X| \ge 3$'tür, dolayısıyla @prop:prim-two-transitive gereğince ilkeldir. Aynı lemma gereğince etkinin $K$ çekirdeği, determinantı 1 olan skaler matrislerin grubudur ve $G/K = \mathrm{PSL}_n(q)$'dur.

$x = \langle a \rangle$ olsun ve şunu alalım:
$$
A_x = \{t_{a,f} : f \text{ bir doğrusal form ve } f(a) = 0\} .
$$ {#eq:pslq-root-group}
Bu, merkezi $x$ olan transveksiyonların 1 ile birlikte oluşturduğu gruptur. $a$'nın $x$ doğrusu üzerindeki seçimine bağlı değildir, çünkü $t_{ca,f} = t_{a,cf}$'dir.

1. @eq:pslq-rules gereğince $A_x$ grubu değişmelidir.
2. @eq:pslq-rules içindeki ikinci kural gereğince $g \in G$ için $gA_xg^{-1} = A_{gx}$'tir. Demek ki $A_x$, $G_x$'te normaldir. $G$, $X$ üzerinde geçişli olduğundan $A_x$'in eşlenikleri, bütün $y$ noktaları için $A_y$ gruplarıdır. Bunlar bütün transveksiyonları içerir ve @thm:pslq-generate gereğince $G$'yi üretir.
3. @thm:pslq-perfect gereğince $G$ grubu mükemmeldir. $n$ ve $q$ üzerindeki varsayıma burada gerek duyuyoruz.
:::

@fig:pslq-iwasawa, $A_x$ alt gruplarını en küçük durumda gösterir.

::: figure fig:pslq-iwasawa {fig=a15-pslq-iwasawa width=0.95}
$0, 1, \omega, \omega^2, \infty$ beş noktası üzerindeki $\mathrm{PSL}_2(4)$ için lemmanın koşulları. Her satır $A_x$ gruplarından biridir: $x$ noktasını sabit bırakır ve 1'den farklı üç elemanı, öteki dört noktanın ikişer ikişer yerlerini değiştirir. Beş grup eşleniktir ve birlikte, mertebesi 60 olan grubu üretirler.
:::

::: example ex:pslq-class-sums (168 eleman için ikinci bir ispat)
Küçük bir grup için eşlenik sınıfları da bir ispat verir. $\mathrm{GL}_3(2)$'yi alıyor ve @ex:pslq-gl3 içindeki olguları kullanıyoruz.

- Mertebesi 2 olan 21 eleman transveksiyonlardır. @thm:pslq-perfect gereğince bir sınıf oluştururlar.
- Mertebesi 4 olan bir elemanı bir $v, Nv, N^2v$ tabanı belirler ve her taban ortaya çıkar. Grubun bir elemanı herhangi bir tabanı herhangi başka birine gönderir. Demek ki 42 eleman bir sınıf oluşturur.
- Mertebesi 3 olan bir $g$ elemanının, $gl = l$ ve $g(ge) = e + ge$ olan bir $l, e, ge$ tabanı vardır. Demek ki bu tabandaki matrisi her zaman aynıdır ve 56 eleman bir sınıf oluşturur.
- Mertebesi 7 olan bir eleman yalnızca kendi kuvvetleriyle değişmelidir. Demek ki sınıfının $168/7 = 24$ elemanı vardır ve böyle iki sınıf vardır.

Bir normal alt grup, sınıfların bir birleşimidir ve bu sınıflardan biri $\{1\}$'dir. Demek ki mertebesi, 1 ile $21, 24, 24, 42, 56$ sayılarından bazılarının toplamıdır. 168'in 168'den farklı bir böleni en çok 84'tür. 84'e kadar yalnızca $1, 22, 25, 43, 46, 49, 57, 64, 67, 70, 78, 81$ mertebelerini elde edebiliriz ve bunlardan yalnızca 1, 168'i böler. Demek ki grup basittir. Iwasawa lemması bunu aynı anda sonsuz sayıda grup için verir ve sınıfları bilmemiz gerekmez.
:::

İki istisnaya yeniden bakın. $\mathrm{SL}_2(2) \cong S_3$ grubu üç nokta üzerinde ilkeldir, $A_x$'in mertebesi 2'dir ve üç transpozisyon grubu üretir. $\mathrm{SL}_2(3)$ için 1. ve 2. koşullar aynı biçimde sağlanır. Yalnızca 3. koşul sağlanmaz ve iki grubun da skaler olmayan bir normal alt grubu vardır.

Demek ki alterne olmayan ve mertebesi asal olan devirli gruplardan da olmayan sonsuz sayıda basit grubumuz var. Gerçekten de $p \ge 7$ asal olsun. $\mathrm{PSL}_2(p) \cong A_n$ ise $p$, $n!$'yi böler, dolayısıyla $n \ge p$'dir. Ama $p!/2$, $p(p^2 - 1)/2$'den büyüktür. @ex:pslq-small-orders gereğince @eq:tnsf-survivors içindeki kalın yazılmış beş sayı basit grupların mertebeleridir: $60$, $168$, $360$, $504$ ve $660$, $q = 5, 7, 9, 8, 11$ için $\mathrm{PSL}_2(q)$ gruplarının mertebeleridir. O liste için fazla büyük olan $5616$ sayısı $\mathrm{PSL}_3(3)$'e aittir; bu, $n = 3$ ve $q > 2$ olan bu grupların ilkidir.

::: check chk:pslq-iwasawa
1. $S_4$ grubu dört nokta üzerinde ilkel olarak etki eder. Bir noktanın sabitleyeninin hangi değişmeli $A \ne 1$ normal alt grupları vardır? Lemmanın hangi koşulları sağlanmaz?
2. $\mathrm{SL}_3(3)$ için $A_x$ grubunun kaç elemanı vardır?
3. $\mathrm{SL}_2(5)$'in ve $\mathrm{SL}_3(4)$'ün bütün normal alt gruplarını bulun.
:::
