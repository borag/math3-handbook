---
title: "18 değişkenli bir form"
source: content/T5-local-fields/10-positive-characteristic/08-lpos-terjanian.md
source_hash: "a569ff48"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Emil Artin $\mathbb{Q}_p$'nin bir $C_2$ cismi olduğunu bekliyordu. Belirtiler iyiydi. $d = 2$ için bu Hasse'den beri biliniyordu ve Lewis $d = 3$ durumunu 1952'de ispatladı [@lewis1952]. 1966'da Terjanian, $\mathbb{Q}_2$ üzerinde $18 > 4^2$ değişkenli, derecesi $4$ olan ve aşikâr olmayan sıfırı bulunmayan bir form yazdı [@terjanian1966]. Onu kontrol etmek için yalnızca $16$ modülündeki kalanlar gerekir.

## Terjanian'ın formu

Üç değişkenli, derecesi $4$ olan bir formla başlıyoruz:
$$ h(x, y, z) = x^2yz + xy^2z + xyz^2 + x^2y^2 + y^2z^2 + z^2x^2 - x^4 - y^4 - z^4 . $$ {#eq:lpos-terjanian-block}

::: lemma lem:lpos-terjanian (Bloğun kalanları) {lean="none: the proof is long and is left to a later pass"}
$x, y, z \in \mathbb{Z}_2$ olsun. Bunların en az biri tek sayıysa $h(x, y, z) \equiv 3 \pmod 4$'tür. Üçü de çift sayıysa $h(x, y, z) \equiv 0 \pmod{16}$'dır.
:::

::: proof
İkinci ifade, derecenin $4$ olmasından bellidir. Birincisi için $h = xyz(x + y + z) + (x^2y^2 + y^2z^2 + z^2x^2) - (x^4 + y^4 + z^4)$ yazıyoruz. Bir tek sayının karesi $4$ modülünde $1$, bir çift sayının karesi $0$'dır. Form $x$, $y$ ve $z$'ye göre simetriktir, dolayısıyla yalnızca tek sayı olan elemanların sayısı önemlidir.

- *Biri tek sayıdır.* O zaman $xyz$, $4$'e bölünür ve $h \equiv 0 + 0 - 1 = -1$'dir.
- *İkisi, diyelim $x$ ve $y$, tek sayıdır.* O zaman $z$ ve $x + y + z$ çift sayıdır ve birinci terim $4$'e bölünür. Demek ki $h \equiv 0 + 1 - 2 = -1$'dir.
- *Üçü de tek sayıdır.* Her biri $4$ modülünde $1$ ya da $-1$'dir. Bunlardan $-1$ olanların sayısı çift sayıysa $xyz \equiv 1$ ve $x + y + z \equiv 3$'tür. $-1$ olanların sayısı tek sayıysa $xyz \equiv -1$ ve $x + y + z \equiv 1$'dir. İki durumda da çarpım $-1$'dir. Demek ki $h \equiv -1 + 3 - 3 = -1$'dir.
:::

Üç blok dokuz değişkenli bir form verir ve bunun, çarpanları $1$ ve $4$ olan iki kopyası $18$ değişken verir (@fig:lpos-terjanian):
$$ \begin{aligned} f(x_1, \dots, x_9) &= h(x_1, x_2, x_3) + h(x_4, x_5, x_6) + h(x_7, x_8, x_9) , \\ F(x_1, \dots, x_{18}) &= f(x_1, \dots, x_9) + 4f(x_{10}, \dots, x_{18}) . \end{aligned} $$ {#eq:lpos-terjanian}

::: theorem thm:lpos-terjanian (Terjanian'ın formu) {lean="none: the proof needs the lemma on the residues of the block, which this library has not stated yet"}
$18$ değişkenli, derecesi $4$ olan $F$ formunun $\mathbb{Q}_2$'de yalnızca aşikâr sıfırı vardır. Demek ki $\mathbb{Q}_2$ bir $C_2$ cismi değildir.
:::

::: proof
Önce $f$'yi, $\mathbb{Z}_2^9$'un en az bir elemanı tek sayı olan bir noktasında ele alıyoruz. $k$, içinde tek sayı olan bir eleman bulunan blokların sayısı olsun, dolayısıyla $1 \leq k \leq 3$'tür. Lemma gereğince $f \equiv 3k \pmod 4$'tür ve bu, $3$, $2$ ya da $1$'dir. Demek ki $f \not\equiv 0 \pmod 4$'tür.

$F$'nin aşikâr olmayan bir sıfırı olduğunu varsayın. Onu $2$'nin bir kuvvetiyle çarpıyor ve $u, v \in \mathbb{Z}_2^9$ olan ve en az bir elemanı tek sayı olan bir $(u, v)$ sıfırı elde ediyoruz. $4$ modülünde $0 = F(u, v) \equiv f(u)$'dur, dolayısıyla $u$'nun bütün elemanları çift sayıdır. O zaman $f(u)$, $16$'ya bölünür. Buradan $4f(v) = -f(u)$'nun $16$'ya, $f(v)$'nin ise $4$'e bölündüğü çıkar. Demek ki $v$'nin de bütün elemanları çift sayıdır; bu bir çelişkidir.
:::

::: figure fig:lpos-terjanian {fig=t5-lpos-terjanian width=0.95}
Terjanian'ın formunun $18$ değişkeni altı blokta. Üstteki üç bloğun çarpanı $1$, alttaki üç bloğun çarpanı $4$'tür. İçinde tek sayı olan bir eleman bulunan bir blok $4$ modülünde $3$, elemanları çift sayı olan bir blok $16$ modülünde $0$ verir. Üç blok $4$ modülünde $0$'a geri dönmek için yetmez, dört blok ise yeterdi.
:::

Burada iki olgu birlikte çalışır. Bir tek sayının karesi $4$ modülünde $1$'dir, dolayısıyla $h$'nin, tek sayı olan bir elemanı bulunan noktalarda $4$ modülünde yalnızca bir değeri vardır. Bütün elemanlar çift sayıysa da $f$'nin değeri $16$'nın bir katına sıçrar. Bu, çarpanı $4$ olan ikinci bir kopyaya yer bırakır. Sıradaki örnek bunun nereye kadar gittiğini gösterir.

::: example ex:lpos-more-copies (Neden daha çok kopya olmaz?)
Dört blokla $f$'nin, tek sayı olan elemanları bulunan bir noktada $4 \cdot 3 \equiv 0 \pmod 4$ değeri olurdu ve ispat çökerdi. Üçüncü bir $16f$ kopyasıyla da çöker. Elemanları çift sayı olan $u$ için $f(u) = 16f(\frac u2)$'dir. Bu, üçüncü kopyayla aynı düzeydedir ve birlikte altı blokları vardır. Demek ki bu yöntem $3 \cdot 3 \cdot 2 = 18$ değişkende durur. $\mathbb{F}_2((t))$ için, $17$ değişkenli, derecesi $4$ olan bir formun @thm:lpos-lang gereğince aşikâr olmayan bir sıfırı vardır.
:::

## Hemen hemen bütün asallar

Artin'in sanısı yanlıştır, ama doğrudan uzak değildir.

::: theorem thm:lpos-ax-kochen (Ax ve Kochen teoremi, ispatsız ifade edildi) {lean="none: the book states this result without a proof"}
Her $d \geq 1$ için asal sayıların, şu özelliği taşıyan sonlu bir $S_d$ kümesi vardır. $p \notin S_d$ ise $\mathbb{Q}_p$ üzerinde derecesi $d$ olan ve $d^2$'den çok değişkeni olan her formun $\mathbb{Q}_p$'de aşikâr olmayan bir sıfırı vardır.
:::

Ax ve Kochen bunu 1965'te, Terjanian'ın örneğinden bir yıl önce ispatladı [@axkochen1965]. İspat mantıktan gelir. $\mathbb{Q}_p$ cismini $\mathbb{F}_p((t))$ ile bütün $p$'ler için birden karşılaştırır. Değerlemeli cisimler üzerine, birinci mertebeden bir dilde yazılabilen bir ifade, sonlu sayıda $p$ dışında bütün $p$'ler için $\mathbb{Q}_p$'de ancak ve ancak sonlu sayıda $p$ dışında bütün $p$'ler için $\mathbb{F}_p((t))$'de geçerliyse geçerlidir. Sabit tutulan bir $d$ için “$d^2 + 1$ değişkenli, derecesi $d$ olan her formun aşikâr olmayan bir sıfırı vardır” ifadesi bu türdendir. $\mathbb{F}_p((t))$'de @thm:lpos-lang gereğince bütün $p$'ler için geçerlidir. $S_2$ kümesi boştur, $S_3$ de öyle. $2 \in S_4$ olduğunu gördük.

Demek ki kalan sınıfı cismi $\mathbb{F}_p$ olan iki cisim ailesi, $p$ büyüdükçe birbirine daha çok benzer. Sabit tutulan tek bir $p$ için de birbirlerine benzemelerinin ikinci bir yolu vardır.

## Bütün mertebelerden kökler

$\mathbb{Q}_p$'ye $p$'nin bir $p$-inci kökünü, bu kökün bir $p$-inci kökünü ekliyor ve böyle devam ediyoruz. $\mathbb{F}_p((t))$'de aynısını $t$ ile yapıyoruz. Şunlar olsun:
$$ K_\infty = \bigcup_n \mathbb{Q}_p(p^{1/p^n}) , \qquad E_\infty = \bigcup_n \mathbb{F}_p((t))(t^{1/p^n}) . $$ {#eq:lpos-towers}
Burada $p^{1/p^{n + 1}}$, $x^p = p^{1/p^n}$'nin bir köküdür ve $t$ için de durum benzerdir.

::: example ex:lpos-same-residue-rings ($p$ modülünde ve $t$ modülünde aynı halkalar)
$x^{p^n} - p$ polinomu bir Eisenstein polinomudur. Demek ki @thm:lunr-eisenstein gereğince $\mathbb{Q}_p(p^{1/p^n})$'nin tam sayılar halkası $\mathbb{Z}_p[x]/(x^{p^n} - p)$'dir. Aynı biçimde $\mathbb{F}_p((t))(t^{1/p^n})$'nin tam sayılar halkası $\mathbb{F}_p[[t]][x]/(x^{p^n} - t)$'dir. Birinci halkayı $p$'ye, ikincisini $t$'ye bölüyoruz:
$$ \mathbb{Z}_p[x]/(x^{p^n} - p,\ p) \cong \mathbb{F}_p[x]/(x^{p^n}) \cong \mathbb{F}_p[[t]][x]/(x^{p^n} - t,\ t) . $$
Demek ki iki halka izomorftur. $n = 0$ için bu yalnızca kalan sınıfı cisimlerinin eşit olduğunu söyler. Daha büyük $n$ için ortak $\mathbb{F}_p[x]/(x^{p^n})$ parçası, bir kuvvet serileri halkasının uzun bir parçasıdır.
:::

Limitte ortak parça bütün sonlu genişlemeleri belirler.

::: theorem thm:lpos-fontaine-wintenberger (Fontaine ve Wintenberger teoremi, ispatsız ifade edildi) {lean="none: the book states this result without a proof"}
$K_\infty$ ve $E_\infty$'un mutlak Galois grupları topolojik gruplar olarak izomorftur.
:::

Teorem 1979 tarihlidir [@fontainewintenberger1979]. $E_\infty$, $\mathbb{F}_p((t))$'nin saf ayrılamaz bir genişlemesidir ve iki cismin mutlak Galois grubu aynıdır. Demek ki $\mathbb{F}_p((t))$'nin grubu, $\mathbb{Q}_p$'nin grubunun kapalı bir alt grubudur. 2012'de Scholze bu karşılaştırmayı eğme adı altında cisimlerden uzaylara genişletti [@scholze2012]. Bu teori T14'tedir. @prop:lwit-tilt önermesinin $R$ halkası onun ilk adımıdır.

::: check chk:lpos-terjanian
1. $h(1, 0, 0)$, $h(1, 1, 0)$, $h(1, 1, 1)$ ve $h(1, 1, -1)$'i hesaplayın.
2. Dokuz değişkenli $f$ formunun $\mathbb{Q}_2$'de aşikâr olmayan bir sıfırı var mıdır? $\mathbb{R}$'de var mıdır?
3. $\mathbb{R}$, bir $r$ için $C_r$ cismi midir?
:::
