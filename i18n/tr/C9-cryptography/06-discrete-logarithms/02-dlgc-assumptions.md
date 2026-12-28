---
title: Üç problem
source: content/C9-cryptography/06-discrete-logarithms/02-dlgc-assumptions.md
source_hash: "5b90c3f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@sec:dlgc-opening kısmındaki değişimi dinleyen biri $g$, $g^a$ ve $g^b$ değerlerini görür ve ortak $g^{ab}$ değerini ister. Neyi yapamaması gerektiğini ifade etmenin üç yolu vardır. $a$'yı bulamamalıdır. $g^{ab}$ değerini bulamamalıdır. En güçlü istek olarak da $g^{ab}$ değerini rastgele bir elemandan ayırt bile edememelidir. Bu kısım üç problemi ifade eder, sıraya koyar ve üçüncüsünün kolay olduğu bir grup gösterir.

Verimli saldırganlardan söz etmek için bir grup ailesine ihtiyacımız var. Bir grup üretme algoritması, $1^\lambda$ girdisinde devirli bir $\mathbb{G}$ grubunun betimlemesini, mertebesi $q$'yu ve bir $g$ üretecini döndüren verimli bir $\mathrm{Gen}$ algoritmasıdır. Burada $q$, $\lambda$ bitlik bir asaldır ve $\mathbb{G}$ içindeki çarpımlar, tersler ve eşitlik testleri $\lambda$ cinsinden polinom süre alır. Her boyutta güvenli asal varsa ve bunlar hızlı bulunabiliyorsa, bir $p = 2q + 1$ güvenli asalı modülündeki kareler böyle bir ailedir. Sonsuz sayıda güvenli asal bulunduğunu hiç kimse ispatlamamıştır; bununla birlikte uygulamada bir arama onları çabucak bulur. T4'ün nokta grupları da, nokta sayısı asal olduğunda böyle bir ailedir. $q$ asal olduğundan $1$ dışındaki her eleman $\mathbb{G}$'yi üretir (@cor:cos-prime-order) ve $a \mapsto g^a$ dönüşümü $\mathbb{Z}/q\mathbb{Z}$'den $\mathbb{G}$ üzerine birebir örten bir dönüşümdür. Bu yüzden düzgün dağılımlı bir üs, düzgün dağılımlı bir eleman verir.

Birinci problem, T1 ve T4'ün (@def:ord-index, @def:eccr-dlp) [[discrete-logarithm|ayrık logaritma problemidir]]. Bu problemde bir $\mathcal{A}$ algoritması, $(\mathbb{G}, q, g) \leftarrow \mathrm{Gen}(1^\lambda)$ ve $h \leftarrow \mathbb{G}$ olmak üzere $(\mathbb{G}, q, g, h)$ alır ve $g^a = h$ olan $a \in \mathbb{Z}/q\mathbb{Z}$ elemanını bulmalıdır. Bu, $\mathcal{A}$'nın bir dizgi bulması gereken bir oyundur; bu yüzden @def:secd-advantage gereğince $\mathrm{Adv}_{\mathrm{DL}}(\mathcal{A})$ avantajı, $\mathrm{Gen}$'in, $h$'nin ve $\mathcal{A}$'nın seçimleri üzerinden, cevabının doğru olması olasılığıdır. $\mathrm{Gen}$ için ayrık logaritma varsayımı, her verimli $\mathcal{A}$'nın avantajının ihmal edilebilir olduğunu söyler. $a \mapsto g^a$ birebir örten olduğundan, düzgün dağılımlı bir $a$ çekip $h = g^a$ da verebiliriz.

::: definition def:dlgc-cdh (Hesaplamalı Diffie-Hellman problemi)
$\mathrm{Gen}$ bir grup üretme algoritması olsun. Şu probleme **hesaplamalı Diffie-Hellman problemi** (computational Diffie-Hellman problem) denir: bir $\mathcal{A}$ algoritması, $(\mathbb{G}, q, g) \leftarrow \mathrm{Gen}(1^\lambda)$ ve bağımsız $a, b \leftarrow \mathbb{Z}/q\mathbb{Z}$ olmak üzere $(\mathbb{G}, q, g, g^a, g^b)$ alır ve $g^{ab}$ değerini bulmalıdır. $\mathcal{A}$'nın avantajı, $\mathrm{Gen}$'in, $a$ ile $b$'nin ve $\mathcal{A}$'nın seçimleri üzerinden, cevabının doğru olması olasılığıdır:
$$ \mathrm{Adv}_{\mathrm{CDH}}(\mathcal{A}) = \Pr[\mathcal{A}(\mathbb{G}, q, g, g^a, g^b) = g^{ab}] . $$ {#eq:dlgc-cdh}
$\mathrm{Gen}$ için hesaplamalı Diffie-Hellman varsayımı, her verimli $\mathcal{A}$'nın avantajının ihmal edilebilir olduğunu söyler (@def:secd-negligible).
:::

::: definition def:dlgc-ddh (Karar Diffie-Hellman problemi)
$\mathrm{Gen}$ bir grup üretme algoritması olsun. Bir $(X, Y, Z) \in \mathbb{G}^3$ üçlüsü için $X = g^a$, $Y = g^b$ ve $Z = g^{ab}$ olacak şekilde $a$ ve $b$ varsa bu üçlü bir Diffie-Hellman üçlüsüdür. Şu probleme **karar Diffie-Hellman problemi** (decisional Diffie-Hellman problem) denir: bir $\mathcal{D}$ ayırt edicisi, $\mathrm{Gen}(1^\lambda)$ çıktısı olan $(\mathbb{G}, q, g)$ ile bir üçlü alır ve bir bit döndürür. $a$, $b$ ve $c$ bağımsız olsun ve $\mathbb{Z}/q\mathbb{Z}$ üzerinde düzgün dağılsın. $\mathcal{D}$'nin avantajı şudur:
$$ \mathrm{Adv}_{\mathrm{DDH}}(\mathcal{D}) = \bigl\lvert \Pr[\mathcal{D}(g^a, g^b, g^{ab}) = 1] - \Pr[\mathcal{D}(g^a, g^b, g^c) = 1] \bigr\rvert , $$ {#eq:dlgc-ddh}
burada $\mathbb{G}$, $q$ ve $g$ argümanlarını yazmıyoruz ve olasılıklar $\mathrm{Gen}$'in, $a$, $b$ ve $c$'nin ve $\mathcal{D}$'nin seçimleri üzerindendir. $\mathrm{Gen}$ için karar Diffie-Hellman varsayımı, her verimli ayırt edicinin avantajının ihmal edilebilir olduğunu söyler.
:::

Karar problemi, @def:secd-distinguisher içindeki gibi iki dünyalı bir oyundur: gerçek dünya düzgün dağılımlı bir Diffie-Hellman üçlüsü, rastgele dünya ise düzgün dağılımlı bir üçlü verir. Avantaj, $\frac12$ çarpanı olmadan, iki olasılığın farkıdır (@prop:secd-two-forms). Karar varsayımı altında ortak $g^{ab}$ anahtarı, yalnızca $g^a$ ve $g^b$ değerlerini gören herkese düzgün dağılımlı bir eleman gibi görünür. Bu, @sec:dlgc-elgamal kısmında şifrelemenin gerektirdiği özelliktir.

::: proposition prop:dlgc-order (Her problem en az bir önceki kadar kolaydır)
$\mathrm{Gen}$ bir grup üretme algoritması ve $n$, $q$'nun bit sayısı olsun.

1. Ayrık logaritma problemi için süresi $t$ olan bir $\mathcal{A}$ saldırganından, hesaplamalı problem için, süresi $t + O(n)$ grup işlemi olan ve avantajı en az onunki kadar olan bir saldırgan elde ederiz.
2. Hesaplamalı problem için süresi $t$ ve avantajı $\varepsilon$ olan bir $\mathcal{A}$ saldırganından, karar problemi için, süresi $t$ artı bir eşitlik testi ve avantajı en az $\varepsilon - 1/q$ olan bir ayırt edici elde ederiz.

Demek ki karar varsayımı hesaplamalı varsayımı gerektirir; hesaplamalı varsayım da ayrık logaritma probleminin zor olmasını gerektirir.
:::

İki indirgeme de kısadır ve @fig:dlgc-problems onları gösterir. Birincisi için $\mathcal{A}$'yı $g^a$ üzerinde çalıştırıp $a$'yı elde edin ve $(g^b)^a$ döndürün. İkincisi için $\mathcal{A}$'yı $(X, Y)$ üzerinde çalıştırıp $Z'$ elde edin ve $Z' = Z$ olduğunda 1 deyin. Gerçek dünyada bu $\varepsilon$ olasılıkla olur; rastgele dünyada $Z = g^c$ düzgün dağılır ve $Z'$'nden bağımsızdır. Ayrıntılar, kuvvetin ardışık kare almayla maliyeti dâhil, @exr:dlgc-order alıştırmasıdır.

::: figure fig:dlgc-problems {fig=c9-dlgc-problems width=1.0}
Üç problem. Her kutu girdiyi ve soruyu verir. Bir ok, solundaki problemin bir çözücüsünün, sağındaki problemin bir çözücüsünü verdiğini söyler. Bir $a$ logaritması $g^{ab} = Y^a$ verir ve hesaplanan bir $Z'$, üçüncü eleman olan $Z$ ile karşılaştırılır. @prop:dlgc-ddh-fails gereğince karar problemi $p$ modülündeki grubun tamamında kolaydır.
:::

Öteki yöndeki hiçbir indirgeme bu bölümün parçası değildir. Sonraki önerme, son iki problem arasındaki farkın gerçek olabileceğini gösterir: karar probleminin kolay olduğu, oysa hesaplamalı problem için kimsenin verimli bir algoritma bilmediği bir grup vardır. Bölüm 7, eşleşmesi olan eğriler üzerinde ikinci bir örnek verir.

$p$ tek sayı olan bir asal ve $r$, $p$ modülünde bir ilkel kök olsun (@def:ord-primitive-root). O zaman $(\mathbb{Z}/p\mathbb{Z})^\times$, üreteci $r$ olan $p - 1$ mertebeli devirli bir gruptur, ama mertebesi çift sayıdır. Bir elemanın Legendre sembolü (@def:qres-legendre), logaritmasının paritesini söyler.

::: proposition prop:dlgc-ddh-fails (Grubun tamamında karar problemi)
$p$ tek sayı olan bir asal ve $r$, $p$ modülünde bir ilkel kök olsun. Her $e \in \mathbb{Z}$ için şu geçerlidir:
$$ \Bigl( \frac{r^e}{p} \Bigr) = (-1)^e . $$ {#eq:dlgc-legendre-parity}
$\mathcal{D}$, $(X, Y, Z)$ alan ve “$\bigl(\frac{Z}{p}\bigr) = -1$ olması ancak ve ancak $\bigl(\frac{X}{p}\bigr) = \bigl(\frac{Y}{p}\bigr) = -1$ ise geçerlidir” koşulu sağlanıyorsa 1, sağlanmıyorsa 0 döndüren ayırt edici olsun. Üreteci $r$ olan $(\mathbb{Z}/p\mathbb{Z})^\times$ grubunda $\mathcal{D}$ ayırt edicisi $p$ modülünde $O(\log p)$ çarpma kullanır ve avantajı $\frac12$'dir.
:::

::: proof
$s = r^{(p-1)/2}$ olsun. O zaman $s^2 = r^{p-1} = 1$, dolayısıyla $s = \pm 1$ olur; $r$'nin mertebesi $p - 1$ olduğundan da $s \ne 1$'dir. Demek ki $s = -1$. Euler ölçütü (@thm:qres-euler-criterion) şunu verir:
$$ \Bigl( \frac{r^e}{p} \Bigr) \equiv (r^e)^{(p-1)/2} = s^e = (-1)^e \pmod p , $$
iki uç da $\pm 1$'dir ve tek sayı olan bir asal modülünde $1 \not\equiv -1$ olur. Bu, @eq:dlgc-legendre-parity eşitliğini ispatlar.

Gerçek dünyada $X = r^a$, $Y = r^b$ ve $Z = r^{ab}$ olur. @eq:dlgc-legendre-parity gereğince $Z$'nin sembolü $(-1)^{ab}$'dir. Bu, ancak ve ancak $ab$ tek sayı ise, yani $a$ ve $b$'nin ikisi de tek sayı ise, yani $X$ ve $Y$'nin sembollerinin ikisi de $-1$ ise $-1$ olur. Bu yüzden $\mathcal{D}$, 1 olasılıkla 1 döndürür.

Rastgele dünyada $Z = r^c$ olur; burada $c$, $\{0, 1, \ldots, p - 2\}$ üzerinde düzgün dağılır ve $a$ ile $b$'den bağımsızdır. $p - 1$ çift sayı olduğundan bu kümede tek sayılar kadar çift sayı vardır; bu yüzden $c$'nin paritesi düzgün dağılır ve $a$ ile $b$'den bağımsızdır. $X$ ve $Y$'nin sembolleri ne olursa olsun, $Z$'nin sembolü $\mathcal{D}$'nin istediği değeri $\frac12$ olasılıkla alır. Bu yüzden $\mathcal{D}$, $\frac12$ olasılıkla 1 döndürür ve avantajı $1 - \frac12 = \frac12$'dir.

Her sembol, üssü $(p-1)/2$ olan bir kuvvettir ve ardışık kare alma bunu $O(\log p)$ çarpmayla hesaplar. Bunlardan üç tane vardır.
:::

::: example ex:dlgc-legendre (2039 modülünde Legendre testi)
$p = 2039$ alın. $7$'nin $2039$ modülündeki mertebesi $2038$'dir, bu yüzden $7$ bir ilkel köktür ve en küçük ilkel köktür. $a = 123$ ve $b = 456$ ile $X = 7^{123} \bmod 2039 = 176$ ve $Y = 7^{456} \bmod 2039 = 809$ buluruz. Euler ölçütü $-1$ ve $+1$ sembollerini verir; bu, @eq:dlgc-legendre-parity eşitliğinin biri tek, biri çift sayı olan üsler için öngördüğüdür. Gerçek üçüncü eleman $7^{ab} \bmod 2039 = 1420$'dir, sembolü $+1$'dir ve $\mathcal{D}$ 1 döndürür. Rastgele bir üçüncü eleman olan $7^{1000} \bmod 2039 = 318$'in sembolü de $+1$'dir ve o da testten geçer. Ama $7^{1001} \bmod 2039 = 187$'nin sembolü $-1$'dir ve $\mathcal{D}$, $(176, 809, 187)$ üçlüsünün bir Diffie-Hellman üçlüsü olmadığını hemen söyler. @fig:dlgc-legendre, paritenin dört durumunu da gösterir.
:::

::: figure fig:dlgc-legendre {fig=c9-dlgc-legendre width=0.85}
$g = 7$ ilkel kökü için $p = 2039$ modülünde $g^a$, $g^b$ ve $g^{ab}$'nin Legendre sembolleri, $a$ ile $b$'nin dört parite ikilisi için. Üçüncü sembol yalnızca ilk ikisi öyle olduğunda $-1$'dir. Son sütun, düzgün dağılımlı bir elemanın sembolüdür; bu sembol $\frac12$'şer olasılıkla $+1$ ya da $-1$'dir. İşaretli satır $a = 123$, $b = 456$ örneğidir.
:::

Test işe yarar, çünkü $p - 1$'in 2 gibi küçük bir çarpanı vardır. Aynı düşünce, devirli bir grubun $n$ mertebesinin her küçük $\ell$ asal çarpanı için işe yarar. $x \mapsto x^{n/\ell}$ dönüşümü $g^a$'yı $(g^{n/\ell})^a$'ya, yani mertebesi $\ell$ olan bir elemanın bir kuvvetine götürür ve $\ell$ değer üzerinde bir arama $a \bmod \ell$ değerini verir. T4'teki @prop:eccr-pohlig-hellman, $n$'nin bütün asal çarpanları küçük olduğunda logaritmanın tamamını bulmak için bunu kullanır. Asal $q$ mertebeli bir grupta tek asal çarpan $q$'nun kendisidir ve $x \mapsto x^{q/q} = x$ dönüşümü yeni bir şey söylemez. Bölümün asal mertebeli gruplarda çalışmasının nedeni budur. Örnek grup, $2039$ modülündeki kareler grubudur. Bütün elemanlarının sembolü $+1$'dir, bu yüzden @prop:dlgc-ddh-fails içindeki test orada hiçbir şey görmez.

Karar problemi asal mertebeli gruplarda zor mudur? Bunu hiçbir grup üretme algoritması için kimse ispatlamamıştır, çünkü bir ispat $\mathrm{P} \ne \mathrm{NP}$ olduğunu gösterirdi. 2026 itibarıyla, büyük bir güvenli asal modülündeki karelerde ya da Bölüm 7'nin önerdiği eğriler üzerindeki asal mertebeli bir nokta grubunda bu problem için verimli bir algoritma bilinmiyor. Bu bir varsayımdır ve bölümün geri kalanı her sonucu buna bir indirgeme olarak ifade eder.

::: check chk:dlgc-assumptions
$(572, 1777, 348)$ örnek grupta bir Diffie-Hellman üçlüsü müdür? @prop:dlgc-ddh-fails içindeki ayırt edici bu üçlüde ve bu grubun diğer her üçlüsünde ne döndürür?
:::
