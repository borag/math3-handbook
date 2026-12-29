---
title: Kodlar
source: content/F13-proof-theory/03-ordinal-notations/02-onot-codes.md
source_hash: "862953b2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\omega^\omega + \omega \cdot 2$ ordinali sonsuz bir kümedir. Adı ise birkaç sembolden oluşan bir dizgidir. F3'te $\varepsilon_0$'ın altındaki her ordinal böyle bir ad aldı: Onu Cantor normal biçiminde yazın, sonra üsleri Cantor normal biçiminde yazın ve böyle sürdürün. Üsler ordinalden küçüktür, bu yüzden bu iş biter (@prop:oar-epsilon-zero). Şimdi öteki uçtan başlıyoruz. Adları nesne olarak alıyor, ordinallerden hiç söz etmeden onların üzerinde bir sıralama tanımlıyor ve bu sıralamanın ordinallerin sıralaması olduğunu ispatlıyoruz.

## İfadeler ve kodlar

Bir normal biçimde her terimi, geçtiği sayıda yazarız; böylece $\omega \cdot 3$, $\omega + \omega + \omega$ olur. O zaman bir adın yalnızca tek tür parçası vardır: üsleri.

::: definition def:onot-code ($\varepsilon_0$'ın altındaki kodlar) {lean="none: planned in math3-lean with an own type of codes"}

1. *İfade*, şu biçimde sonlu bir toplamdır:
$$ \omega^{a_1} + \omega^{a_2} + \dots + \omega^{a_k} $$
Burada $k \ge 0$ ve $a_1, \dots, a_k$ ifadelerdir. Bunlara o ifadenin *üsleri* denir. $k = 0$ olan toplam $0$ olarak yazılır.
2. $a$'nın üsleri $a_1, \dots, a_k$, $b$'nin üsleri $b_1, \dots, b_l$ olsun. $a_i \ne b_i$ olan bir $i \le \min(k, l)$ yeri varsa, bu yerlerin ilkini alın. $a_i < b_i$ ise $a < b$, $b_i < a_i$ ise $b < a$ olur. Böyle bir yer yoksa $k < l$ ise $a < b$, $l < k$ ise $b < a$, $k = l$ ise $a = b$ olur.
3. Üsleri kod olan ve $a_1 \ge a_2 \ge \dots \ge a_k$ koşulunu sağlayan bir ifadeye $\varepsilon_0$'ın altında bir **ordinal gösterimi** (ordinal notation), kısaca *kod* denir.
:::

Her madde bir özyinelemedir. Bir ifadenin üslerinde, ifadenin kendisindekinden daha az $\omega$ sembolü vardır; bu yüzden birinci madde her ifadeyi $0$'dan yukarıya doğru sonlu sayıda adımda kurar. $a$ ile $b$'yi karşılaştırmak için $a$'nın üsleri $b$'nin üsleriyle karşılaştırılır ve bunlarda toplam olarak daha az sembol vardır. Dolayısıyla karşılaştırma biter. $a < b$, $a = b$ ve $b < a$ cevaplarından tam olarak birini verir ve $a = b$, iki ifadenin aynı olduğu anlamına gelir.

Kısa yazılışlar kullanırız: $\omega^0$ için $1$, $\omega^1$ için $\omega$, $n$ eşit terim için $\omega^a \cdot n$ ve $1 \cdot n$ için $n$. Demek ki $\omega^2 + \omega \cdot 3 + 1$ şunun kısa yazılışıdır:
$$ \omega^{\omega^0 + \omega^0} + \omega^{\omega^0} + \omega^{\omega^0} + \omega^{\omega^0} + \omega^0 . $$
Bir ifade aynı zamanda sonlu bir ağaçtır. Kök, ifadenin kendisini temsil eder. Kökün, toplamdaki sırayla soldan sağa, her üs için bir dalı vardır ve dalın ucunda bu üssün ağacı bulunur. @fig:onot-codes dört kod gösterir. $0$'ın ağacı yalnızca köktür.

::: figure fig:onot-codes {fig=f13-onot-codes width=0.95}
Ağaç olarak dört kod: $3$, $\omega + 2$, $\omega^2 + \omega$ ve $\omega^{\omega + 1}$. Kök dışındaki her köşe bir $\omega$ sembolünü temsil eder ve bir köşenin üstündeki ağaç, bu $\omega$'nın üssüdür.
:::

::: example ex:onot-codes (Kodlar ve kod olmayan ifadeler)
$\omega^{\omega^2 + 1} + \omega^3$ bir koddur: Üsler $\omega^2 + 1$ ve $3$'tür, ikisi de koddur ve $\omega^2 + 1 > 3$ olur. $1 + \omega$ ifadesinin üsleri $0$ ve $1$'dir; bunlar artar, bu yüzden ifade kod değildir. $\omega^{1 + \omega} + 1$ ifadesi de kod değildir. Kendi üsleri olan $1 + \omega$ ve $0$ azalır, ama $1 + \omega$ kod değildir.
:::

## Karşılaştırma

Tanımın 2. maddesi bir programdır.

::: algorithm alg:onot-compare (İki ifadeyi karşılaştırma) {lean="none: planned in math3-lean with an own type of codes"}
Girdi: üsleri $a_1, \dots, a_k$ ve $b_1, \dots, b_l$ olan $a$ ve $b$ ifadeleri. Çıktı: $<$, $=$ ya da $>$.

1. $i = 1, 2, \dots, \min(k, l)$ için $a_i$ ile $b_i$'yi bu algoritmayla karşılaştırın. Cevap $<$ ya da $>$ ise onu döndürün.
2. $k$ ve $l$ sayılarının karşılaştırılmasının cevabını döndürün.
:::

::: example ex:onot-compare (Bir karşılaştırma)
@fig:onot-compare içindeki gibi $a = \omega^{\omega^2 + 1} + \omega^3$ ile $b = \omega^{\omega^2 + 1} + \omega^2 \cdot 5$ kodlarını karşılaştırın. Birinci üslerin ikisi de $\omega^2 + 1$'dir. İkinci üsler $3 = 1 + 1 + 1$ ve $2 = 1 + 1$'dir. İkisinde de bulunan iki yerde aynıdırlar ve $3$'ün bir terimi daha vardır. Demek ki $2 < 3$, dolayısıyla $b < a$. $b$ kodunun altı, $a$ kodunun iki terimi vardır, ama algoritma 2 ile 6'yı karşılaştıracağı noktaya hiç gelmez.
:::

::: figure fig:onot-compare {fig=f13-onot-compare width=0.95}
$\omega^{\omega^2 + 1} + \omega^3$ ve $\omega^{\omega^2 + 1} + \omega^2 \cdot 5$ kodlarının ağaçları. Birinci dallar aynıdır. İkinci dallar farklıdır ve soldaki işaretli köşenin sağda bir eşi yoktur. Karşılaştırmayı bu köşe belirler.
:::

## Kodlar, $\varepsilon_0$'ın altındaki ordinallerdir

Bir ifadenin sembollerini F3'ün işlemleri olarak okursak ifade bir ordinale dönüşür. Onun *değeri* $o(a)$ şöyle verilir:
$$ o(0) = 0, \qquad o(\omega^{a_1} + \dots + \omega^{a_k}) = \omega^{o(a_1)} + \dots + \omega^{o(a_k)} . $$ {#eq:onot-value}
Solda bir ifade, sağda ise ordinallerin bir toplamı ve kuvvetleri vardır.

::: theorem thm:onot-order-type (Kodların sıralaması) {lean="none: planned in math3-lean with an own type of codes"}
$a$ ve $b$ kodları için:

1. ancak ve ancak $o(a) < o(b)$ ise $a < b$, ancak ve ancak $o(a) = o(b)$ ise $a = b$ olur;
2. $o(a) < \varepsilon_0$ olur ve $\varepsilon_0$'ın altındaki her ordinal, tam olarak bir kodun değeridir.

Demek ki kodlar, @def:onot-code içindeki sıralamayla, tipi $\varepsilon_0$ olan iyi sıralı bir kümedir.
:::

::: proof
Ordinaller hakkında bir olguya ihtiyacımız var. $\xi < \omega^\gamma$ ve $\eta < \omega^\gamma$ ise, @prop:oar-add-laws içindeki madde 3 ve @lem:oar-absorb gereğince $\xi + \eta < \xi + \omega^\gamma = \omega^\gamma$ olur. Dolayısıyla $\omega^\gamma$'nın altındaki ordinallerin sonlu bir toplamı $\omega^\gamma$'nın altındadır.

*Madde 1.* $a < b$ ise $o(a) < o(b)$ olduğunu göstermek yeterlidir. O zaman $b < a$ ise $o(b) < o(a)$, $a = b$ ise $o(a) = o(b)$ olur. Her iki yanda da üç durumdan tam olarak biri geçerlidir, bu yüzden koşullu önermeler tersine çevrilebilir.

$a$ ve $b$ içindeki $\omega$ sembollerinin toplam sayısı üzerinde tümevarım kullanırız. $a < b$ olsun ve üsleri $a_1, \dots, a_k$ ve $b_1, \dots, b_l$ olsun.

*Durum 1: $j \le k$ için $a_j = b_j$ ve $k < l$.* O zaman $o(b) = o(a) + \sigma$ olur; burada $\sigma$, $b_{k + 1}, \dots, b_l$ üslerine karşılık gelen kuvvetlerin toplamıdır. $\sigma > 0$ olduğundan $o(b) > o(a)$ elde ederiz.

*Durum 2: $j < i$ için $a_j = b_j$ ve $a_i < b_i$.* $\delta$, $a$ ile $b$'nin ortak olan ilk $i - 1$ kuvvetinin toplamı olsun. O zaman $o(a) = \delta + \rho$ olur; burada $\rho$, $a_i, \dots, a_k$ üslerine karşılık gelen kuvvetlerin toplamıdır. $a$ bir kod olduğundan $j \ge i$ için $a_j \le a_i < b_i$ olur. Eşit kodların değerleri eşittir, daha küçük kodlar için ise tümevarım hipotezi kullanılır. Bu yüzden $o(a_j) \le o(a_i) < o(b_i)$. $\rho$'nun her terimi $\omega^{o(b_i)}$'nin altındadır, dolayısıyla $\rho$ da öyledir. Böylece
$$ o(a) = \delta + \rho < \delta + \omega^{o(b_i)} \le o(b) . $$

*Madde 2.* Birinci iddia için $a$ kodu üzerinde tümevarım kullanın. $\varepsilon_0$'ın, $e_0 = \omega$, $e_{n + 1} = \omega^{e_n}$ ordinallerinin supremumu olduğunu anımsayın (@eq:oar-epsilon-zero). $a$'nın sonlu sayıdaki üssünün değerleri $\varepsilon_0$'ın altındadır, bu yüzden hepsi ortak bir $e_n$'nin altındadır. O zaman $o(a)$'nın her terimi $\omega^{e_n}$'nin altındadır, toplam da öyledir. Demek ki $o(a) < e_{n + 1} < \varepsilon_0$.

Her $\alpha < \varepsilon_0$ ordinalinin bir değer olduğunu [[transfinite-induction|sonlu ötesi tümevarımla]] ispatlarız. $\alpha = 0$ için $0$ kodunu alın. $\alpha > 0$ olsun ve normal biçimi $\omega^{\beta_1} \cdot c_1 + \dots + \omega^{\beta_m} \cdot c_m$ olsun. @prop:oar-epsilon-zero içindeki madde 2 gereğince $\beta_i < \alpha$. Bu yüzden hipotez gereğince $\beta_i = o(b_i)$ olan bir $b_i$ kodu vardır. $\beta_1 > \dots > \beta_m$ koşulundan ve madde 1'den $b_1 > \dots > b_m$ elde ederiz. Dolayısıyla
$$ \omega^{b_1} \cdot c_1 + \dots + \omega^{b_m} \cdot c_m $$
bir koddur ve değeri $\alpha$'dır. Madde 1 gereğince başka hiçbir kodun değeri bu değildir.

Demek ki $o$, kodlardan $\varepsilon_0$'ın altındaki ordinaller üzerine birebir bir dönüşümdür ve sırayı korur.
:::

İspat, bir kodun üslerinin artmadığını kullandı. Bu koşul yalnızca teklik için değil, başka nedenlerle de gereklidir.

::: pitfall pit:onot-falling (Bütün ifadeler)
@def:onot-code içindeki sıralama, kod olmayanlar da dahil olmak üzere bütün ifadeleri karşılaştırır. Bütün ifadeler üzerinde yine bir doğrusal sıralamadır, ama bir iyi sıralama değildir:
$$ \omega > 1 + \omega > 1 + 1 + \omega > 1 + 1 + 1 + \omega > \dots $$
İlk ikisini karşılaştırın. $\omega$'nın birinci üssü $1$, $1 + \omega$'nın birinci üssü $0$'dır. İkinci ve üçüncü ifade birinci yerde aynıdır ve ikinci yerde aynı biçimde ayrılır. Bu ifadelerin hepsinin değeri $\omega$'dır. Demek ki kodlarla çalışan bir program, girdisinin bir kod olduğunu kontrol etmelidir.
:::

## Bir adın iki okunuşu

Bundan sonra kodlar için $\alpha, \beta, \gamma$ Yunan harflerini kullanır, $o(\alpha)$ değeri için de $\alpha$ yazarız. Teorem gereğince bunun sıralama açısından bir zararı yoktur. Sonlu nesneye gerek duyduğumuzda, örneğin onu bir makine okuduğunda “kod” deriz. Yalnızca sıralamadaki yeri önemli olduğunda “ordinal” deriz.

@fig:onot-line ilk kodların nerede durduğunu gösterir. $e_0 = \omega$, $e_1 = \omega^\omega$, $e_2 = \omega^{\omega^\omega}$ ve bunları izleyen ordinaller kodların değerleridir ve ispat, her kodun bunların en az birinin altında olduğunu gösterdi. $\varepsilon_0$ ordinali hiçbir kodun değeri değildir.

::: figure fig:onot-line {fig=f13-onot-line width=1.0}
$\varepsilon_0$'a kadar olan ordinaller. Resim ölçekli değildir: İşaretli iki kule arasındaki her parçanın sıra tipi, sağ ucundaki kuledir. $e_0, e_1, e_2, \dots$ kuleleri $\varepsilon_0$'a istediğimiz kadar yaklaşır; $\varepsilon_0$'ın kendisinin ise kodu yoktur.
:::

::: check chk:onot-codes

1. $\omega^{\omega + 1} + 2$ kodunu yalnızca $0$, $+$ ve üslü $\omega$ sembolleriyle yazın.
2. Şu ifadelerden hangileri koddur: $\omega + \omega^2$, $\omega^\omega + \omega^\omega$, $\omega^{\omega + \omega^2}$?
3. $\omega^\omega \cdot 7 + \omega^5$ ile $\omega^{\omega + 1}$'den hangisi daha büyüktür? Algoritma hangi yerde karar verir?
4. Durum 2'nin ispatı, $a$'nın kod olmasını nerede gerektirir?
:::
