---
title: Karşılıklı bilgi
source: content/P5-information-theory/02-divergence-information/03-mutu-information.md
source_hash: "ba070d69"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir arkadaşa $X$ ve $Y$ harfleri gönderiliyor. Her iki marjinali de bilen ama harflerin birbirine bağlı olduğunu bilmeyen bir oyuncu $P_X(x) P_Y(y)$ dağılımıyla çalışır. Bu yanlış inancın bedeli olarak, gerçek ortak dağılımın çarpımdan ıraksamasını öder. Bu bedel, $X$ ile $Y$'nin birbiri hakkında ne kadar şey söylediğinin bir ölçüsüdür.

::: definition def:mutu-information (Karşılıklı bilgi) {lean="none: not in Mathlib"}
$X$ ve $Y$, sonlu kümelerde değer alan rastgele değişkenler olsun. $X$ ile $Y$'nin **karşılıklı bilgi**si (mutual information) şudur:
$$ I(X; Y) = \sum_{x, y} P_{XY}(x, y) \log \frac{P_{XY}(x, y)}{P_X(x) P_Y(y)} . $$ {#eq:mutu-information}
Bu, $P_{XY}$'nin, aynı marjinallere sahip iki bağımsız değişkenin dağılımından ıraksamasıdır.
:::

$P_{XY}(x, y) > 0$ ise $P_X(x)$ ve $P_Y(y)$ de pozitiftir. Bu yüzden karşılıklı bilgi her zaman sonludur. @thm:mutu-nonnegative gereğince hiçbir zaman negatif değildir ve ancak ve ancak $X$ ile $Y$ bağımsız ise $0$ olur. Simetriktir: $I(X; Y) = I(Y; X)$. Virgül, değişkenleri tek bir değişkende birleştirir; böylece $I(X; Y, Z)$, $X$ ile $(Y, Z)$ ikilisi arasındaki bilgidir.

::: proposition prop:mutu-forms (Karşılıklı bilginin dört biçimi) {lean="none: not in Mathlib"}
Sonlu sayıda değer alan bütün $X$ ve $Y$ için
$$ I(X; Y) = H(X) + H(Y) - H(X, Y) = H(X) - H(X \mid Y) = H(Y) - H(Y \mid X) . $$ {#eq:mutu-forms}
$W_x$, $X = x$ verildiğinde $Y$'nin koşullu dağılımı ise ayrıca
$$ I(X; Y) = \sum_{x : P_X(x) > 0} P_X(x) \, D(W_x \,\Vert\, P_Y) . $$ {#eq:mutu-mean-divergence}
:::

::: proof
@eq:mutu-information toplamının $P_{XY}(x, y) > 0$ olan bütün terimleri sonludur. Logaritmayı $\log \frac1{P_X(x)} + \log \frac1{P_Y(y)} - \log \frac1{P_{XY}(x, y)}$ biçiminde yazın. İlk parçanın beklenen değeri $H(X)$'tir, çünkü $y$ üzerinden $P_{XY}(x, y)$ toplamı $P_X(x)$'tir. Aynı şekilde öbür parçalar $H(Y)$ ve $H(X, Y)$'yi verir. @thm:entr-chain-rule gereğince $H(X, Y) = H(Y) + H(X \mid Y) = H(X) + H(Y \mid X)$. Bu, @eq:mutu-forms eşitliğini verir.

@eq:mutu-mean-divergence için @prop:mutu-divergence-chain önermesini kullanın. $P_{XY}$'nin ve çarpımın birinci marjinallerinin her ikisi de $P_X$'tir, bu yüzden ıraksamaları $0$'dır. $x$ verildiğinde $y$'nin koşullu dağılımları $W_x$ ve $P_Y$'dir.
:::

Demek ki $I(X; Y)$, $Y$'nin $X$'in belirsizliğini ortalama olarak kaç bit azalttığıdır; aynısı ters yönde de geçerlidir. Buradan $I(X; Y) \le \min(H(X), H(Y))$ çıkar. $Y = X$ için $I(X; X) = H(X)$ elde ederiz. @fig:mutu-bars bu niceliklerin birbirine nasıl uyduğunu gösteriyor.

::: figure fig:mutu-bars {fig=p5-mutu-bars width=1.0}
@ex:mutu-table içindeki tablonun nicelikleri, aynı ölçekte şeritler olarak. $H(X, Y) = 2.366$ şeridi $H(X) = 1$ ve $H(Y \mid X) = 1.366$ ile, ayrıca $H(X \mid Y) = 0.785$ ve $H(Y) = 1.581$ ile örtülür. $I(X; Y) = 0.215$ bilgisi, $H(X)$ ve $H(Y)$ şeritlerinin örtüşmesidir.
:::

::: example ex:mutu-table (Bölüm 1'deki tablo)
$X$ iki, $Y$ üç değer alsın ve ortak olasılıklar şunlar olsun:
$$ \begin{array}{c|ccc} & y_1 & y_2 & y_3 \\ \hline x_1 & 0.3 & 0.1 & 0.1 \\ x_2 & 0.05 & 0.25 & 0.2 \end{array} $$
Entropiler $H(X) = 1$, $H(Y) = 1.5813$ ve $H(X, Y) = 2.3660$'tır. Böylece $I(X; Y) = 1 + 1.5813 - 2.3660 = 0.2153$ bittir.

@eq:mutu-mean-divergence biçimi, bilginin nereden geldiğini gösterir. $Y$'nin dağılımı $(0.35, 0.35, 0.3)$'tür. $x_1$ verildiğinde dağılım $(0.6, 0.2, 0.2)$, ıraksama $0.1881$'dir. $x_2$ verildiğinde dağılım $(0.1, 0.5, 0.4)$, ıraksama $0.2426$'dır. Ortalama $0.2153$'tür.
:::

::: example ex:mutu-two-bits (İki bit ve toplamları)
$X$ ve $Y$ bağımsız hilesiz bitler ve $S = X + Y$ olsun. $S$'nin $\{0, 1, 2\}$ üzerindeki dağılımı $(\frac14, \frac12, \frac14)$'dir, bu yüzden $H(S) = 1.5$. $X$ biliniyorsa $S$'de hâlâ $Y$'nin belirsizliği vardır, bu da $1$ bittir. Böylece $I(X; S) = 1.5 - 1 = 0.5$.

Bunu öbür taraftan kontrol edebiliriz. $S = 0$ ya da $S = 2$ için $X$'i biliriz, $S = 1$ için ise onun hakkında hiçbir şey bilmeyiz. Dolayısıyla $H(X \mid S) = \frac12$ ve $I(X; S) = 1 - \frac12$. $(X, Y)$ ikilisi $S$'yi belirler, bu yüzden $I(X, Y; S) = H(S) = 1.5$.
:::

::: example ex:mutu-noisy-bit (Bir bitin gürültülü kopyası)
$X$, $\mathbb{P}(X = 1) = a$ olan bir bit, $Y$ de gürültüsü $p$ olan ikili simetrik kanalın çıktısı olsun. $X$ verildiğinde $Y$'nin dağılımının entropisi her iki girdi için de $h(p)$'dir. Çıktı $a * p$ olasılıkla $1$'dir. Böylece
$$ I(X; Y) = h(a * p) - h(p) . $$ {#eq:mutu-noisy-bit}
$p = 0.1$ için bu değer hilesiz bir bitte $1 - 0.469 = 0.531$, $a = 0.1$ için ise $h(0.18) - h(0.1) = 0.211$'dir.
:::

## Üçüncü bir değişken verildiğinde bilgi

::: definition def:mutu-conditional (Koşullu karşılıklı bilgi) {lean="none: not in Mathlib"}
$X, Y, Z$, sonlu kümelerde değer alan rastgele değişkenler olsun. $\mathbb{P}(Z = z) > 0$ olan $z$ için $I(X; Y \mid Z = z)$, $Z = z$ verildiğindeki koşullu dağılım altında $X$ ile $Y$'nin karşılıklı bilgisi olsun. Şu sayıya **koşullu karşılıklı bilgi** (conditional mutual information) denir:
$$ I(X; Y \mid Z) = \sum_{z : \mathbb{P}(Z = z) > 0} \mathbb{P}(Z = z) \, I(X; Y \mid Z = z) . $$ {#eq:mutu-conditional}
:::

Bu, negatif olmayan sayıların bir ortalamasıdır. Bu yüzden $I(X; Y \mid Z) \ge 0$ olur ve eşitlik ancak ve ancak pozitif olasılıklı her $z$ değeri verildiğinde $X$ ile $Y$ bağımsız ise sağlanır. @prop:mutu-forms önermesini her $z$ için uygulayın ve ortalamayı alın. Bu şunu verir:
$$ I(X; Y \mid Z) = H(X \mid Z) - H(X \mid Y, Z) = H(Y \mid Z) - H(Y \mid X, Z) . $$ {#eq:mutu-conditional-forms}

::: theorem thm:mutu-chain-rule (Bilgi için zincir kuralı) {lean="none: not in Mathlib"}
Sonlu sayıda değer alan $X_1, \ldots, X_n, Y, Z$ rastgele değişkenleri için
$$ I(X_1, \ldots, X_n; Y) = \sum_{i=1}^n I(X_i; Y \mid X^{i-1}) , $$ {#eq:mutu-chain-rule}
$$ I(X_1, \ldots, X_n; Y \mid Z) = \sum_{i=1}^n I(X_i; Y \mid X^{i-1}, Z) . $$ {#eq:mutu-chain-rule-z}
$i = 1$ için $X^{i-1}$ koşulu yoktur.
:::

::: proof
Sabit bir $Z$ ile ikinci formül birinci formüldür. @thm:entr-chain-rule teoreminin 3. maddesini $Z$ koşuluyla ve $(Y, Z)$ koşuluyla kullanın:
$$ H(X^n \mid Z) = \sum_{i=1}^n H(X_i \mid X^{i-1}, Z) , \qquad H(X^n \mid Y, Z) = \sum_{i=1}^n H(X_i \mid X^{i-1}, Y, Z) . $$
Bütün bu sayılar sonludur. @eq:mutu-conditional-forms gereğince sol tarafların farkı $I(X^n; Y \mid Z)$'dir. $i$ indisli terimlerin farkı $I(X_i; Y \mid X^{i-1}, Z)$'dir.
:::

Değişkenlerin sırası serbesttir. Üç değişken için bu, aynı sayının iki açılımını verir:
$$ I(X; Y, Z) = I(X; Y) + I(X; Z \mid Y) = I(X; Z) + I(X; Y \mid Z) . $$ {#eq:mutu-two-expansions}
Bu bölümdeki ispatların büyük kısmı bu iki satırdan başlar. Sonuçlardan biri, daha fazla değişkenin hiçbir zaman daha az şey söylemediğidir: $I(X; Y) \le I(X; Y, Z)$.

@ex:mutu-two-bits örneğinde $I(X, Y; S) = I(X; S) + I(Y; S \mid X)$. Birinci terim $0.5$'tir. $X$ biliniyorsa $S$, $Y$'yi kesin olarak söyler, bu yüzden ikinci terim $1$'dir. Toplam, önceki gibi $1.5$'tir.

::: pitfall pit:mutu-condition (Bir koşul bilgiyi artırabilir ya da azaltabilir)
@thm:entr-conditioning gereğince bir koşul entropiyi ortalamada hiçbir zaman artırmaz. Bilgi için böyle bir kural yoktur. $X$ ve $Y$ bağımsız hilesiz bitler ve $2$ modülünde $Z = X + Y$ olsun. O zaman $I(X; Y) = 0$. Ama $Z$ biliniyorsa $Y$, $X$'i verir, bu yüzden $I(X; Y \mid Z) = 1$. Koşul bilgi yaratır.

Şimdi $X = Y = Z$ bir hilesiz bit olsun. O zaman $I(X; Y) = 1$. $Z$ biliniyorsa öğrenilecek bir şey kalmaz, bu yüzden $I(X; Y \mid Z) = 0$. Burada koşul bilgiyi yok eder.
:::

@fig:mutu-xor iki durumu karşılaştırıyor. Birçok kitap entropileri örtüşen üç disk olarak çizer. Üç diskin hepsine ait olan bölgenin büyüklüğü $I(X; Y) - I(X; Y \mid Z)$ olurdu. İlk üçlü için bu $-1$'dir. Demek ki noktalardan oluşan üç kümeyle çizilen hiçbir resim bütün üçlüler için doğru değildir.

::: figure fig:mutu-xor {fig=p5-mutu-xor width=1.0 panels=2}
Hilesiz bitlerden oluşan iki üçlü için, $X$ ile $Y$ arasındaki bilgi, $Z$ koşulu olmadan ve $Z$ koşuluyla. Sol: $2$ modülünde $Z = X + Y$. Bilgi $0$'dan $1$'e çıkar. Sağ: $X = Y = Z$. Bilgi $1$'den $0$'a iner.
:::

Bir koşul ne zaman bilgiyi yalnızca artırır? $X$ ile $Z$ bağımsız ise @eq:mutu-two-expansions şunu verir:
$$ I(X; Y) \le I(X; Y, Z) = I(X; Z) + I(X; Y \mid Z) = I(X; Y \mid Z) . $$ {#eq:mutu-independent-condition}

::: check chk:mutu-information
1. $X$, $\{1, 2, 3, 4\}$ üzerinde düzgün dağılımlı olsun; $Y$ de $X$ çift ise $1$, değilse $0$ olsun. $I(X; Y)$'yi bulun.
2. Bir özet fonksiyonu her parolayı $20$ bitlik bir kelimeye gönderiyor. $X$, $H(X) = 30$ olan rastgele bir parola, $Y$ de onun özet değeri olsun. $I(X; Y)$ en çok ne kadar büyük olabilir?
3. $X_1, X_2, X_3$ bağımsız hilesiz bitler ve $2$ modülünde $Y = X_1 + X_2 + X_3$ olsun. @eq:mutu-chain-rule eşitliğinin üç terimini bulun.
:::
