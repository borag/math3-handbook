---
title: Gödel'in ikinci teoremi ne söyler
source: content/F13-proof-theory/01-hilberts-program/05-hilp-second.md
source_hash: "2583629e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$T$, Hilbert'in amacı için yeterince güçlü bir teori, örneğin bütün matematik için biçimsel bir sistem olsun. Sonlucu ispatlar $\mathsf{PRA}$'nın ispatlarıysa $T$ onları içerir. Dolayısıyla $\mathrm{Con}_T$'nin sonlucu bir ispatı varsa, $T$'nin kendisi $\mathrm{Con}_T$'yi ispatlar. Gödel, bunun yalnızca $T$'de bir çelişki varsa olabileceğini gösterdi.

## Teorem

F2, ikinci eksiklik teoremini $\mathsf{PA}$'yı içeren teoriler için, üç türetilebilirlik koşulundan ispatladı (@thm:inc-second). Artık bu koşullar $\mathsf{PRA}$'da elimizdedir. Akıl yürütmeyi yineleriz, çünkü her adımın hangi teoride yer aldığını ve hangi teoriler için iş gördüğünü görmek isteriz.

Önce aksiyomların listesi. $T$'nin aksiyomlarının kodlarından oluşan kümenin hesaplanabilir sayılabilir (h.s.) olduğunu ve boş olmadığını varsayalım. O zaman bu küme *ilkel özyinelemeli* bir $\alpha$ fonksiyonunun görüntüsüdür. Gerçekten de $e$ programı tam olarak aksiyomların kodlarında dursun ve $a_0$ bunlardan biri olsun. $s$, $e$'nin $a$ üzerinde duran bir hesabını kodluyorsa $\alpha(\langle a, s \rangle) = a$, bütün öbür durumlarda $\alpha = a_0$ alın. “$s$ bir hesabı kodlar” koşulu ilkel özyinelemeli bir fonksiyonla kontrol edilebilir (@thm:murec-normal-form). Dolayısıyla @cor:hilp-derivability içindeki ilkel özyinelemeli liste koşulu bir kayıp değildir.

İkinci olarak köşegen lemması. $\mathsf{PRA}$'da kısa bir ispatı vardır, çünkü yerine koyma bir fonksiyon sembolüdür.

::: lemma lem:hilp-diagonal ($\mathsf{PRA}$'da köşegen lemması) {lean="none: Mathlib has no arithmetization of proofs"}
$\mathsf{PRA}$'nın her $\psi(y, x)$ formülü için şunu sağlayan bir $\sigma(x)$ formülü vardır:
$$ \mathsf{PRA} \vdash \sigma(x) \leftrightarrow \psi \bigl( \ulcorner \sigma(\dot{x}) \urcorner, x \bigr) . $$
$x$ değişkeni bulunmayabilir. O zaman $\sigma$, $\mathsf{PRA} \vdash \sigma \leftrightarrow \psi(\overline{\ulcorner \sigma \urcorner})$ olan bir cümledir.
:::

::: proof
$u$, serbest değişkenleri $z$ ve $x$ olan bir formülün kodu olsun. $z$'nin yerine $u$'nun sayı terimini, $x$ değişkeninin yerine $x$'in sayı terimini koyun ve sonucun kodu $d(u, x)$ olsun. Bu, ilkel özyinelemelidir. $m$, $\psi(d(z, x), x)$ formülünün kodu olsun ve $\sigma(x)$, $\psi(d(\bar{m}, x), x)$ olsun. $d$'nin tanımı gereğince $d(m, x)$ değeri, $\psi(d(\bar{m}, x), x)$ formülünde $x$'in yerine $x$'in sayı terimi konunca elde edilen formülün kodudur. Bu, $\ulcorner \sigma(\dot{x}) \urcorner$'dir. $\mathsf{PRA}$, $d(\bar{m}, x) = \ulcorner \sigma(\dot{x}) \urcorner$ eşitliğini ispatlar, çünkü iki yan da aynı sabit dizgiye $\operatorname{num}(x)$ koyar. Dolayısıyla $\sigma(x)$, $\psi(\ulcorner \sigma(\dot{x}) \urcorner, x)$'e denktir.
:::

::: theorem thm:hilp-second (İkinci eksiklik teoremi) {lean="none: Mathlib has no arithmetization of proofs"}
$T$, $\mathsf{PRA}$'yı içeren ve aksiyomlarının kümesi h.s. olan tutarlı bir teori olsun. $\mathrm{Con}_T$, $T$'nin aksiyomlarının ilkel özyinelemeli bir listesinden kurulan @eq:hilp-box içindeki cümle olsun. O zaman $T$, $\mathrm{Con}_T^{\circ}$'yi ispatlamaz.
:::

::: proof
$\Box_T$ yerine $\Box$ yazarız. $\operatorname{tr}$, $A$'nın kodunu $A^{\circ}$'nin koduna götüren fonksiyon olsun. @def:hilp-contains-pra gereğince ilkel özyinelemelidir. @lem:hilp-diagonal lemmasını $\neg \exists p \, \mathrm{Prf}_T(p, \operatorname{tr}(y))$ formülüne uygulayın. $\mathsf{PRA}$, $\operatorname{tr}$'yi hesapladığı için (@lem:hilp-computes) $\mathsf{PRA}$'nın şunu sağlayan bir $G$ cümlesi vardır:
$$ \mathsf{PRA} \vdash G \leftrightarrow \neg \Box G . $$ {#eq:hilp-godel-sentence}
Plan, $\mathrm{Con}_T$'nin $G$'yi gerektirdiğini $\mathsf{PRA}$'da göstermektir. O zaman $\mathrm{Con}_T^{\circ}$'nin $T$'de bir ispatı $G^{\circ}$'nin $T$'de bir ispatını verirdi ve $T$ kendini çürütürdü.

*Adım 1.* $G \rightarrow (\Box G \rightarrow \bot)$ formülü $\mathsf{PRA}$'nın bir teoremidir, dolayısıyla çevirisi $T$'nin bir teoremidir. @cor:hilp-derivability içindeki birinci koşul gereğince $\mathsf{PRA}$, $\Box (G \rightarrow (\Box G \rightarrow \bot))$ cümlesini ispatlar. İki kez kullanılan ikinci koşul şunu verir:
$$ \mathsf{PRA} \vdash \Box G \rightarrow (\Box \Box G \rightarrow \Box \bot) . $$

*Adım 2.* Üçüncü koşul $\mathsf{PRA} \vdash \Box G \rightarrow \Box \Box G$ verir. Adım 1 ile birlikte $\mathsf{PRA} \vdash \Box G \rightarrow \Box \bot$. Bu, $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \neg \Box G$ ile aynıdır ve @eq:hilp-godel-sentence gereğince
$$ \mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow G . $$ {#eq:hilp-con-implies-g}

*Adım 3.* $T \vdash \mathrm{Con}_T^{\circ}$ olduğunu varsayalım. @eq:hilp-con-implies-g ve @def:hilp-contains-pra tanımının ikinci koşulu gereğince $T \vdash G^{\circ}$. O zaman birinci türetilebilirlik koşulu gereğince $\mathsf{PRA} \vdash \Box G$, dolayısıyla @eq:hilp-godel-sentence gereğince $\mathsf{PRA} \vdash \neg G$. Böylece $T \vdash \neg G^{\circ}$ olur ve $T$ tutarlı değildir. Bu bir çelişkidir.
:::

@fig:hilp-second adımları gösterir. Yalnızca sonuncusu $\mathsf{PRA}$'dan çıkar. İspat, teoremin söylediğinden fazlasını da gösterir. @eq:hilp-con-implies-g gereğince “$T$ tutarlıysa $T$, $G^{\circ}$'yi ispatlamaz” önermesi $\mathsf{PRA}$'nın bir teoremidir. $\mathsf{PRA}$ bir adım daha ileri de gidebilir. Birinci koşul gereğince $\Box (\mathrm{Con}_T \rightarrow G)$'yi, dolayısıyla ikinci koşul gereğince $\Box \mathrm{Con}_T \rightarrow \Box G$'yi ispatlar. $\mathrm{Con}_T \rightarrow \neg \Box G$ ile birlikte bu, $\mathsf{PRA} \vdash \mathrm{Con}_T \rightarrow \neg \Box \mathrm{Con}_T$ sonucunu, yani teoremin kendisini verir. Demek ki engeli, Hilbert'in kendi sonlu yöntemleri ispatlar.

::: figure fig:hilp-second {fig=f13-hilp-second width=1.0}
İkinci teoremin ispatı. Üstteki kutu $\mathsf{PRA}$'dır. $\Box G$'den çıkan oklardan biri üçüncü koşulla $\Box \Box G$'ye gider, öbürü $G$ için denkliği kullanır. İkisi birlikte $\Box \bot$ verir. Tersine çevrilince bu, $\mathrm{Con}_T$'nin $G$'yi gerektirdiğini söyler. Alttaki kutu $T$'dir. $T$, $\mathrm{Con}_T$'yi ispatlıyorsa $G$'yi, ardından $\neg G$'yi de ispatlar.
:::

## Bunun program için anlamı

Teoremi $T = \mathsf{PRA}$'ya, $\mathsf{PA}$'ya ve $0$ ile sonraki sayı için sembolleri olan bir kümeler teorisi sistemine uygulayın. Kümeler teorisinde değişkenler bütün kümeler üzerinde dolaşır. Bu yüzden $x$ sonlu bir ordinalse $S(x)$ sonraki sayı, değilse $S(0)$ olsun. Çeviri, sonlu ordinal olmayan her kümeyi, bir eşitliğin iki yanında da, 0 olarak okur. O zaman $\mathsf{PRA}$'nın yasaları bütün kümeler için geçerlidir. Bu teoriler tutarlıysa hiçbiri kendi tutarlılığını ispatlamaz. Dolayısıyla $\mathsf{PRA}$, $\mathrm{Con}_{\mathsf{PA}}$'yı ispatlamaz: İspatlasaydı $\mathsf{PA}$ da ispatlardı. Tait tezi doğruysa $\mathsf{PA}$'nın tutarlı olduğunun sonlucu bir ispatı yoktur, $\mathsf{PA}$'yı içeren hiçbir teori için de yoktur. Bu, programı ilk biçimiyle bitirir.

Üç şey iddia edilmiyor.

- Teorem, $\mathsf{PA}$'nın tutarsız olabileceğini söylemez. Tutarlı olduğunu biliyoruz, çünkü doğal sayılar onun bir modelidir. Bu ispat, sonsuz $\mathbb{N}$ kümesini ve bütün formüllerin doğruluğunu kullanır ve $\mathsf{PRA}$ bunu yapamaz.
- Teorem, $\mathrm{Con}_{\mathsf{PA}}$'nın her ispatının değersiz olduğunu söylemez. Böyle bir ispat, $\mathsf{PA}$'nın ispatlamadığı bir şey kullanmak zorundadır ve soru bunun ne olduğudur. Bölüm 4'te bu, $\varepsilon_0$ ordinaline kadar tek bir tümevarım ilkesi olacak ve ispattaki geri kalan her şey sonlucu olacaktır (Kısım 4.8).
- Teorem, ispatların denetlenmesinden @eq:hilp-prf içindeki yolla kurulan tek bir $\mathrm{Con}_T$ formülünden söz eder. Biri denetlemeyi başka bir yolla yazarsa yeniden bakmamız gerekir.

## Formül önemlidir

Rosser ispat kavramını değiştirdi [@rosser1936]. $\neg A$'nın, kodu daha küçük ya da eşit bir ispatı varsa $A$'nın bir ispatına *bozulmuş* denir. $a = \ulcorner A \urcorner$ için $\operatorname{neg}(a)$, $\neg A$'nın kodu olsun ve şöyle tanımlayalım:
$$ \mathrm{Prf}^{R}(p, a) = \mathrm{Prf}_{\mathsf{PA}}(p, a) \wedge \forall q \le p \; \neg \mathrm{Prf}_{\mathsf{PA}}(q, \operatorname{neg}(a)) , \qquad \mathrm{Prov}^{R}(a) = \exists p \; \mathrm{Prf}^{R}(p, a) . $$ {#eq:hilp-rosser}
$\mathsf{PA}$'nın bütün ispatlarını kodlarının sırasıyla listeleyen ve $A$'nın ya da $\neg A$'nın bir ispatını bekleyen bir makine düşünün. $\mathrm{Prov}^{R}$, $A$ önce gelirse sağlanır (@fig:hilp-rosser).

::: figure fig:hilp-rosser {fig=f13-hilp-rosser width=1.0}
Rosser'in araması. $\mathsf{PA}$'nın ispatları $0, 1, 2, \dots$ kodlarına göre listelenmiştir. Arama, $A$'nın ya da $\neg A$'nın ilk ispatında durur. Üst sırada önce $A$ gelir ve $A$'nın bir Rosser ispatı vardır. Alt sırada $A$, $0 = 1$'dir. $k$ yerinde $\neg A$'nın bir ispatı durur ve $\mathsf{PA}$, $k$'den önceki hiçbir yerde $0 = 1$'in bir ispatının bulunmadığını kontrol eder.
:::

$\mathsf{PA}$ tutarlı olduğundan, $\mathsf{PA}$'nın bir $A$ teoreminin hiçbir bozulmuş ispatı yoktur. Dolayısıyla $\mathrm{Prov}^{R}(\ulcorner A \urcorner)$, tam olarak $\mathrm{Prov}_{\mathsf{PA}}(\ulcorner A \urcorner)$'nin doğru olduğu cümleler için doğrudur. İki formül aynı sayı kümesini tanımlar. Yine de $\mathsf{PA}$'nın içinde farklı davranırlar.

::: proposition prop:hilp-rosser-consistency (Rosser anlamında tutarlılık) {lean="none: Mathlib has no arithmetization of proofs"}
$\mathsf{PRA}$, dolayısıyla $\mathsf{PA}$ da, $0 = 1$'in hiçbir Rosser ispatının bulunmadığını ispatlar: $\mathsf{PRA} \vdash \neg \mathrm{Prov}^{R}(\overline{\ulcorner 0 = 1 \urcorner})$.
:::

::: proof
$S(x) \ne 0$ bir aksiyom olduğundan $\mathsf{PA}$, $\neg (0 = 1)$'i ispatlar. $k$ böyle bir ispatın kodu olsun. $\mathsf{PA}$ tutarlıdır, bu yüzden $0, 1, \dots, k$ sayılarının hiçbiri $0 = 1$'in bir ispatının kodu değildir. Bunlar sonlu sayıda doğru, kapalı, niceleyicisiz formüldür ve $\mathsf{PRA}$ @lem:hilp-computes gereğince her birini ispatlar:
$$ \mathrm{Prf}_{\mathsf{PA}}(\bar{k}, \overline{\ulcorner \neg (0 = 1) \urcorner}), \qquad \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{0}, \overline{\ulcorner 0 = 1 \urcorner}), \;\; \dots, \;\; \neg \mathrm{Prf}_{\mathsf{PA}}(\bar{k}, \overline{\ulcorner 0 = 1 \urcorner}) . $$
Şimdi $\mathsf{PRA}$ içinde çalışın ve $p$'nin $0 = 1$'in bir Rosser ispatı olduğunu varsayın. $p \le \bar{k}$ ise $p$, $\bar{0}, \dots, \bar{k}$'den biridir ve bunların hiçbiri $0 = 1$'in bir ispatı değildir. $\bar{k} < p$ ise $q = \bar{k}$, $\neg (0 = 1)$'in $q \le p$ olan bir ispatıdır, dolayısıyla $p$ bozulmuştur. İki durum da olanaksızdır.
:::

Bu, @thm:hilp-second ile çelişmez. Türetilebilirlik koşullarının gerçekten gerekli hipotezler olduğunu gösterir. Birinci koşul $\mathrm{Prov}^{R}$ için sağlanır: $m$, $A$'nın $\mathsf{PA}$'da bir ispatının koduysa hiçbir $q \le m$, $\neg A$'nın bir ispatı değildir ve $\mathsf{PRA}$ bunu kontrol eder. İkinci ve üçüncü koşul da sağlansaydı teoremin ispatı $\mathrm{Prov}^{R}$ için iş görür ve $\mathsf{PA}$, önermedeki tutarlılık ifadesini ispatlamazdı. Demek ki iki koşuldan en az biri sağlanmaz. İspatımız hangisi olduğunu söylemez. Cevap kodlamanın ayrıntılarına bağlı olabilir. $\mathrm{Prov}^{R}$'nin ikinci koşulun sağlandığı biçimleri de, üçüncü koşulun sağlandığı biçimleri de vardır [@arai1990].

Buradan çıkan ders, bir tutarlılık önermesinin sayılar hakkında doğru bir olgudan fazlası olduğudur. O bir formüldür ve formül, kastettiğimiz şeyi söylemelidir. “$p$ bir ispattır” önermesi, aksiyomların listesi boyunca adım adım denetlenir ve $\mathsf{PRA}$ bu denetlemeyi izleyebilir. “$p$ bir ispattır ve bozulmamıştır” başka bir kavramdır. Aynı kaplama sahip olması tutarlılığın bir sonucudur, oysa ispatlamak istediğimiz şey tutarlılığın kendisidir. @exr:hilp-strange-axioms, püf noktasının aksiyomların listesinde olduğu ikinci bir örnek içerir. Bu örnek Feferman'a dayanır [@feferman1960].

::: check chk:hilp-second

1. @thm:hilp-second ispatının hangi adımı $T$'nin tutarlı olduğunu kullanır?
2. $\mathsf{PA}$'nın tutarlı olduğunu varsayın. $\mathsf{PA}$'ya yeni $\neg \mathrm{Con}_{\mathsf{PA}}$ aksiyomu eklenince elde edilen teori tutarlı mıdır?
3. @prop:hilp-rosser-consistency ispatında, $\mathsf{PA}$ hakkında $\mathsf{PA}$'nın kendisinin ispatlamadığı hangi olguyu kullanırız?
:::
