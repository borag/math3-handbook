---
title: "Karakterler ve istisnai sıfır"
source: content/T3-analytic-number-theory/06-zero-free-regions/05-anzr-characters.md
source_hash: "2430f9f7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## İspatın durduğu yer

$\chi$, $\chi \neq \chi_0$ olan, $q$ modülünde bir karakter ve $\sigma > 1$ olsun. $\gcd(n, q) = 1$ ise bir $\theta$ için $\chi(n) n^{-it} = e^{i\theta}$'dır. @eq:anzr-angle eşitsizliklerini bu $n$'ler üzerinden $\Lambda(n) n^{-\sigma}$ ağırlıklarıyla toplayın:
$$ -\operatorname{Re} \Big( 3 \, \frac{L'}{L}(\sigma, \chi_0) + 4 \, \frac{L'}{L}(\sigma + it, \chi) + \frac{L'}{L}(\sigma + 2it, \chi^2) \Big) \ge 0 . $$ {#eq:anzr-three-characters}
Üçüncü terim $\chi^2$ karakterine aittir. $\chi$ gerçek ise $\chi^2 = \chi_0$'dır ve $L(s, \chi_0)$'ın $1$'de bir kutbu vardır. $t = 0$ için üçüncü terim $\sigma = 1 + \delta$'da yaklaşık $\frac1\delta$'dır. O zaman gerçek bir $\beta$ sıfırı $\frac{4}{\delta + 1 - \beta} \le \frac3\delta + \frac1\delta + \dots$ eşitsizliğini verir ve bu her $\beta < 1$ için doğrudur. İspat hiçbir şey söylemez. $1 + \chi(n) \ge 0$ eşitsizliği de daha iyisini yapmaz: $\frac{1}{\delta + 1 - \beta} \le \frac1\delta + \dots$ verir.

Demek ki bu yöntem, gerçek bir karakterin $1$ yakınındaki bir gerçek sıfırını dışlayamaz. İki tanesini dışlayabilir, çünkü $\frac2\delta$, $\frac1\delta$'dan büyüktür.

## Karakterler için yerel formül

@lem:anzr-local lemmasına bütün $L(s, \chi)$'ler için aynı sabitle ihtiyacımız var.

::: lemma lem:anzr-near-zeros (L-fonksiyonları için yerel formül)
Şu özelliği olan bir $C_1 \ge 12$ mutlak sabiti vardır. $\chi$, $q \ge 1$ modülünde bir karakter ve $t$ gerçek olsun; $s_0 = \frac{17}{16} + it$ ve $\mathcal{L} = \log(q (|t| + 2))$ koyun. $\chi = \chi_0$ ise $E_0 = 1$, aksi hâlde $E_0 = 0$ olsun. O zaman $|s - s_0| \le \frac18$ için, $s$, $L(s, \chi)$'nin bir sıfırı değilse ve $\chi = \chi_0$ için $s \neq 1$ ise,
$$ \Big| \frac{L'}{L}(s, \chi) + \frac{E_0}{s - 1} - \sum_{|\rho - s_0| \le 1/4} \frac{1}{s - \rho} \Big| \le C_1 \mathcal{L} , $$ {#eq:anzr-near-zeros}
burada $\rho$, $L(s, \chi)$'nin sıfırlarını dolaşır.
:::

::: proof
Önce $\chi \neq \chi_0$ olsun. $|s - s_0| \le \frac12$ diskinde $\sigma \ge \frac{9}{16}$ ve $|s| \le |t| + 3$'tür. @eq:anch-l-tail gereğince $|L(s, \chi)| \le \frac{q |s|}{\sigma} \le 2q (|t| + 3)$'tür. Ayrıca $\frac{1}{|L(s_0, \chi)|} \le \sum_n n^{-17/16} \le 17$'dir. Demek ki @lem:anzr-local içinde $M = \log(34 q (|t| + 3))$ alabiliriz. $\mathcal{L} \ge \log 2$ olduğundan bu, en çok bir sabit çarpı $\mathcal{L}$'dir.

$\chi = \chi_0$ için, tam fonksiyon olan $f(s) = (s - 1) \zeta(s)$'yi kullanın. @cor:anzf-polynomial-growth gereğince ve $1$'in altındaki yüksekliklerde süreklilik gereğince, diskteki mutlak değeri en çok bir sabit çarpı $|t| + 2$'nin bir kuvvetidir. Ayrıca $|f(s_0)| \ge \frac{1}{16} \cdot \frac{1}{17}$'dir. Demek ki formül $\frac{f'}{f} = \frac{\zeta'}{\zeta} + \frac{1}{s - 1}$ için geçerlidir. $\sigma > 0$'da $L(s, \chi_0)$'ın sıfırları $\zeta(s)$'ninkilerdir ve @eq:anch-l-induced gereğince
$$ \frac{L'}{L}(s, \chi_0) = \frac{\zeta'}{\zeta}(s) + \sum_{p \mid q} \frac{\log p}{p^s - 1} . $$ {#eq:anzr-principal}
$\sigma \ge \frac{15}{16}$ için son toplam en çok $\sum_{p \mid q} \frac{\log p}{2^{15/16} - 1} \le 1.1 \log q$'dur. Şimdi iki sabitin büyüğünü alın.
:::

@eq:anzr-one-sided içindeki gibi sıfırları atabiliriz. $1 < \sigma \le \frac{19}{16}$ ve $|\rho - s_0| \le \frac14$ olan sıfırların herhangi bir $S$ kümesi için
$$ -\operatorname{Re} \frac{L'}{L}(\sigma + it, \chi) \le \operatorname{Re} \frac{E_0}{\sigma + it - 1} - \sum_{\rho \in S} \operatorname{Re} \frac{1}{\sigma + it - \rho} + C_1 \mathcal{L} . $$ {#eq:anzr-one-sided-l}
$s = \sigma$'da ve $\chi = \chi_0$ için, $C_1$ içermeyen daha iyi bir sınır vardır. @eq:anzr-principal ve @eq:anzr-pole gereğince $-\frac{L'}{L}(\sigma, \chi_0) \le -\frac{\zeta'}{\zeta}(\sigma) < \frac{1}{\sigma - 1}$'dir.

## İki gerçek karakter

::: lemma lem:anzr-two-characters (İki gerçek karakter)
$q_1$ modülünde $\chi_1$ ve $q_2$ modülünde $\chi_2$ gerçek karakterler olsun ve $\chi_1 \chi_2$, $q_1 q_2$ modülündeki $n \mapsto \chi_1(n) \chi_2(n)$ karakteri olsun. O zaman $\sigma > 1$ için
$$ -\frac{\zeta'}{\zeta}(\sigma) - \frac{L'}{L}(\sigma, \chi_1) - \frac{L'}{L}(\sigma, \chi_2) - \frac{L'}{L}(\sigma, \chi_1 \chi_2) \ge 0 . $$ {#eq:anzr-two-characters}
$\chi_1$ ve $\chi_2$'yi farklı ilkel karakterler indüklüyorsa $\chi_1 \chi_2$ esas karakter değildir.
:::

::: proof
Sol taraf $\sum_n \Lambda(n) n^{-\sigma} (1 + \chi_1(n))(1 + \chi_2(n))$'dir ve her $1 + \chi_i(n)$ çarpanı $0$, $1$ veya $2$'dir. $\chi_1 \chi_2$ esas karakter ise $q_1 q_2$ ile aralarında asal olan bütün $n$'ler için $\chi_1(n) = \chi_2(n)$'dir. Demek ki $\chi_1$ ve $\chi_2$, $q_1 q_2$ modülünde aynı karakteri indükler ve @thm:anch-primitive gereğince ikisinin de ardında aynı ilkel karakter vardır.
:::

## Teorem

::: theorem thm:anzr-characters (Karakterler için sıfırsız bölge)
$0 < c \le \frac{1}{4100}$ olan öyle bir $c$ mutlak sabiti vardır ki, her $q \ge 1$ için, $q$ modülündeki bütün karakterler üzerinden $\prod_\chi L(s, \chi)$ çarpımının şu bölgede en çok bir sıfırı vardır:
$$ \sigma \ge 1 - \frac{c}{\log(q (|t| + 2))} . $$ {#eq:anzr-characters}
Böyle bir sıfır varsa gerçektir, basittir ve gerçek bir $\chi \neq \chi_0$ karakteri için $L(s, \chi)$'nin bir sıfırıdır.
:::

::: proof
*Seçim.* $a = \frac{1}{24 C_1}$ ve $c = \frac{a}{20} = \frac{1}{480 C_1}$ olsun. $C_1 \ge 12$ olduğundan $c < \frac{1}{4100}$'dür. Demek ki @thm:anzr-zeta gereğince $L(s, \chi_0)$ fonksiyonunun bölgede sıfırı yoktur. $\rho = \beta + i\gamma$, $\chi \neq \chi_0$ ile $L(s, \chi)$'nin bölgedeki bir sıfırı olsun ve $\mathcal{L} = \log(q (|\gamma| + 2))$, $\delta = \frac{a}{\mathcal{L}}$ ve $\sigma = 1 + \delta$ koyun. O zaman $1 - \beta \le \frac{\delta}{20}$'dir ve Euler çarpımı gereğince $\beta \le 1$'dir. Demek ki $\rho$, @eq:anzr-one-sided-l içinde kullanılacak kadar yakındır ve $\operatorname{Re} \frac{1}{\sigma + i\gamma - \rho} = \frac{1}{\sigma - \beta} \ge \frac{1}{1.05 \, \delta}$'dır. Ayrıca $C_1 \mathcal{L} = \frac{1}{24 \delta}$ olduğunu not ediyoruz. $2\gamma$ yüksekliğinde logaritma en çok $2 \mathcal{L}$'dir.

*Karmaşık karakterler.* $\chi^2 \neq \chi_0$ olsun. O zaman $t = \gamma$'da @eq:anzr-three-characters, $\frac{4}{1.05 \, \delta} < \frac3\delta + 4 C_1 \mathcal{L} + 2 C_1 \mathcal{L} = \frac{3.25}{\delta}$ verir. Bu yanlıştır, çünkü $\frac{4}{1.05} > 3.8$'dir.

*Gerçek karakterler, büyük $|\gamma|$.* $\chi^2 = \chi_0$ ve $|\gamma| \ge \frac\delta2$ olsun. Üçüncü terimde $\operatorname{Re} \frac{1}{\delta + 2i\gamma} = \frac{\delta}{\delta^2 + 4\gamma^2} \le \frac{1}{2\delta}$ ek parçası vardır. Demek ki sağ taraf $\frac{3.75}{\delta}$ olur ve bu yine de $\frac{3.8}{\delta}$'dan küçüktür.

*Gerçek karakterler, küçük $|\gamma|$.* $0 < |\gamma| < \frac\delta2$ olsun. Şimdi $\bar\rho$ da bir sıfırdır. $1 + \chi(n) \ge 0$ eşitsizliğini gerçek $\sigma$ noktasında, $\frac{17}{16}$ merkezli diskle ve iki sıfırın ikisiyle birden kullanın. İki terim, $x = \sigma - \beta \in [\delta, 1.05 \, \delta]$ ile $\frac{2x}{x^2 + \gamma^2}$ verir. $|\gamma| < x$ için bu ifade, $x$ veya $|\gamma|$ büyüdükçe azalır. Demek ki en az $\frac{2 \cdot 1.05}{1.05^2 + 0.25} \cdot \frac1\delta > \frac{1.55}{\delta}$'dır. Buradan
$$ 0 \le -\frac{L'}{L}(\sigma, \chi_0) - \frac{L'}{L}(\sigma, \chi) < \frac1\delta - \frac{1.55}{\delta} + \frac{1}{24 \delta} < 0 , $$
bir çelişkidir. Demek ki bölgedeki bütün sıfırlar gerçektir.

*Aynı karakterin iki gerçek sıfırı.* $\delta = \frac{a}{\log 2q}$ olsun. $L(s, \chi)$'nin bölgede iki gerçek sıfırı veya çift katlı bir sıfırı varsa, aynı eşitsizlikte $\frac{1.55}{\delta}$ yerine $\frac{2}{1.05 \, \delta} > \frac{1.9}{\delta}$ vardır. Bu imkânsızdır.

*İki gerçek karakter.* $\chi_1 \neq \chi_2$, $q$ modülünde, esas olmayan gerçek karakterler olsun ve bölgede $\beta_1$ ve $\beta_2$ sıfırları bulunsun. O zaman $\chi_1 \chi_2$, $q$ modülünde bir karakterdir ve esas karakter değildir. Demek ki gerçek $\sigma$ noktasında @lem:anzr-two-characters, @eq:anzr-pole ve @eq:anzr-one-sided-l şunu verir:
$$ 0 \le \frac1\delta - \frac{1}{\sigma - \beta_1} - \frac{1}{\sigma - \beta_2} + 3 C_1 \log 2q < \frac{1 - 1.9 + 0.125}{\delta} < 0 . $$ {#eq:anzr-two-zeros}
Demek ki en çok bir karakterin bölgede sıfırı vardır.
:::

İspat ilkel karakter istemez. Öbürlerinin, $1 - \chi^*(p) p^{-s}$ çarpanlarından gelen ek sıfırları $\sigma = 0$ üzerindedir.

::: definition def:anzr-exceptional (İstisnai sıfır)
Bu kitapta bundan sonra $c$, son ispattaki $\frac{1}{480 C_1}$ sabitidir. $\chi \neq \chi_0$, $q$ modülünde gerçek bir karakter olsun. $L(s, \chi)$'nin
$$ \beta_1 \ge 1 - \frac{c}{\log 2q} $$ {#eq:anzr-exceptional}
olan bir $\beta_1$ gerçek sıfırına **istisnai sıfır** (exceptional zero) denir. O zaman $\chi$'ye istisnai karakter, $q$'ya da istisnai modül denir.
:::

Her $q$ için en çok bir istisnai sıfır (@fig:anzr-exceptional) ve en çok bir istisnai karakter vardır. Bu sıfır $1$'den küçüktür, çünkü $L(1, \chi) \neq 0$'dır (@thm:anpr-nonvanishing). İstisnai sıfırlara *Siegel sıfırları* da denir. Neyin istisnai sayıldığı $c$'ye bağlıdır: daha küçük bir $c$ ile bir sıfır istisnai olmaktan çıkabilir. Bölüm 7 ve 8 aynı $c$'yi kullanır. Bilinen hiçbir istisnai sıfır yoktur ve uygun bir $c$ için hiç olmadığı bir sanıdır. OpenAI'ın 1 Ekim 2026 tarihli bir ön baskısı, bir ispat verdiğini öne sürüyor [@openai2026n]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu cilt onu kullanmaz.

::: figure fig:anzr-exceptional {fig=t3-anzr-exceptional width=0.7}
Sabit tutulan bir $q$ için @thm:anzr-characters teoreminin bölgesi (gölgeli). Gerçek eksenin kalın çizilmiş parçası üzerinde belki bulunan tek bir basit sıfır dışında bölgede sıfır yoktur. Ölçek gerçek ölçek değildir.
:::

::: example ex:anzr-minus-163 (Tehlikeli görünen bir karakter)
$L(\frac12 + it, \chi_{-163})$ fonksiyonunun ilk sıfırı $t = 0.2029$'dadır; bu, $\zeta$'nın ilk sıfırından çok daha alçaktadır. Gerçek eksen üzerinde değerler küçüktür:

| $\sigma$ | $0.5$ | $0.55$ | $0.6$ | $0.7$ | $0.8$ | $0.9$ | $1$ |
|---|---|---|---|---|---|---|---|
| $L(\sigma, \chi_{-163})$ | $0.0685$ | $0.0677$ | $0.0739$ | $0.1020$ | $0.1439$ | $0.1933$ | $0.2461$ |

En küçük değer yaklaşık $0.067$'dir. Kısım 6.9, yuvarlama hataları dışında, fonksiyonun $[\frac12, 1]$ üzerinde sıfırı olmadığını gösterir.
:::

## Karakterler için sınırlar

::: proposition prop:anzr-bounds-l (Karakterler için bölgede sınırlar)
$\chi \neq \chi_0$, $q$ modülünde bir karakter olsun ve $\mathcal{L} = \log(q (|t| + 2))$ ile $\sigma \ge 1 - \frac{c}{2 \mathcal{L}}$ olsun.

1. $L(s, \chi)$'nin istisnai sıfırı yoksa $\frac{L'}{L}(s, \chi) = O(\mathcal{L})$ ve $\frac{1}{L(s, \chi)} = O(\mathcal{L})$'dir.
2. $\beta_1$, $L(s, \chi)$'nin istisnai sıfırı ise $s \neq \beta_1$ için
$$ \frac{L'}{L}(s, \chi) - \frac{1}{s - \beta_1} = O(\mathcal{L}) , \qquad \frac{1}{L(s, \chi)} = O\Big( \mathcal{L} \Big( 1 + \frac{1}{|s - \beta_1| \mathcal{L}} \Big) \Big) . $$ {#eq:anzr-bounds-l}

Sabitler yalnızca $c$'ye bağlıdır.
:::

::: proof
@prop:anzr-bounds önermesinin ispatını $\ell = \mathcal{L}$, $\eta = \frac{c}{\mathcal{L}}$, $s' = 1 + \eta + it$ ve @lem:anzr-near-zeros ile izleyin. $\sigma \ge 1 + \eta$ için $\big| \frac{L'}{L} \big| \le \frac1\eta$, $\frac{1}{|L|} \le 1 + \frac1\eta$ ve $\frac{1}{|s - \beta_1|} \le \frac1\eta$'dır.

*Logaritmik türev.* $1 - \frac\eta2 \le \sigma \le 1 + \eta$ olsun. Yakın bir $\rho \neq \beta_1$ sıfırı için $|\gamma| \le |t| + \frac14$'tür ve $q \ge 3$ olduğundan $\log(q (|t| + \frac94)) \le \mathcal{L} + 0.12 < \frac{\mathcal{L}}{0.9}$'dur. Demek ki $\beta \le 1 - 0.9 \eta$'dır ve @eq:anzr-compare geçerlidir. Birinci durumda başka hiçbir şey değişmez. İkinci durumda karşılaştırmada $\beta_1$'in terimini dışarıda bırakın. $s'$'de bütün terimlerin gerçek kısımları pozitiftir, dolayısıyla öbür sıfırlar üzerinden toplam yine $O(\mathcal{L})$'dir ve $\frac{1}{|s' - \beta_1|} \le \frac1\eta$'dır. $\beta_1$ yakın sıfırlardan biri değilse $|s - \beta_1| \ge \frac18$'dir ve $\frac{1}{s - \beta_1}$ sınırlıdır. Her iki durumda da $\frac{L'}{L}(s, \chi) - \frac{1}{s - \beta_1} = O(\mathcal{L})$'dir.

*Çarpmaya göre ters.* 1\. madde önceki gibidir. 2\. madde için $G(s) = \frac{L(s, \chi)}{s - \beta_1}$ olsun. Bu fonksiyonun, $\beta_1$ üzerinde olsa bile, $s$'den $s'$'ye giden doğru parçası üzerinde sıfırı yoktur. Orada $\frac{G'}{G} = O(\mathcal{L})$'dir ve uzunluk en çok $1.5 \eta$'dır. Demek ki $\big| \frac{G(s')}{G(s)} \big| = O(1)$'dir ve bu şu demektir:
$$ \frac{1}{|L(s, \chi)|} = O(1) \cdot \frac{1}{|L(s', \chi)|} \cdot \frac{|s' - \beta_1|}{|s - \beta_1|} = O\Big( \frac1\eta \Big( 1 + \frac{1.5 \eta}{|s - \beta_1|} \Big) \Big) , $$
çünkü $|s' - \beta_1| \le |s - \beta_1| + 1.5 \eta$'dır. Bu, istenen sınırdır.
:::

Esas karakter kutbu nedeniyle dışarıda bırakılmıştır. $\chi_0$ için aynı ispat $\frac{L'}{L}(s, \chi_0) + \frac{1}{s - 1} = O(\mathcal{L})$ verir ve istisnai sıfır yoktur.

## Hipotez

::: definition def:anzr-grh (Genelleştirilmiş Riemann hipotezi)
Şu iddiaya **genelleştirilmiş Riemann hipotezi** (generalized Riemann hypothesis) denir: her $q \ge 1$ ve $q$ modülündeki her $\chi$ karakteri için, $L(s, \chi)$'nin $0 < \sigma < 1$ olan her sıfırında $\sigma = \frac12$'dir.
:::

$q = 1$ durumu [[riemann-hypothesis|Riemann hipotezidir]]. $0 < \sigma < 1$ koşulu, aşikâr sıfırları ve ilkel olmayan karakterlerin $\sigma = 0$ üzerindeki sıfırlarını dışarıda bırakır. Açık şeritte $L(s, \chi)$ ile $L(s, \chi^*)$'ın sıfırları aynıdır. Demek ki bunu ilkel karakterler için istemek yeterlidir. Hipotez altında istisnai sıfır yoktur. Onu kullanan bir teorem bunu belirtir.

::: check chk:anzr-characters
1. @thm:anzr-characters teoreminin ispatında, seçimden sonraki beş durumdan hangisi $q = 5$ için gerekmez?
2. $\beta_1$, $q$ modülü için bir istisnai sıfır olsun. $3q$ modülündeki bir karakter için sıfır mıdır? Orada istisnai midir?
3. Genelleştirilmiş Riemann hipotezinin neden $s = \frac12$ noktası hakkında bir ifadeye ihtiyacı yoktur?
:::
