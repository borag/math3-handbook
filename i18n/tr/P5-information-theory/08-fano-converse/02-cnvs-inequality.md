---
title: Fano eşitsizliği
source: content/P5-information-theory/08-fano-converse/02-cnvs-inequality.md
source_hash: "67015a56"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $X$ harfini tahmin ediyorsunuz ve tahminden sonra ne kadar belirsizlik kaldığını soruyorsunuz. Dört harf alın ve birincinin olasılığının 0.7, ötekilerin her birininkinin 0.1 olduğunu varsayın. Birinci harfi tahmin edersiniz ve 0.3 olasılıkla yanılırsınız. Entropi iki adımda sayar. Önce biri size yanılıp yanılmadığınızı söyler ve bu cevap $h(0.3) = 0.881$ bit değerindedir. Yanılıyorsanız geriye eşit olasılıklı üç harf kalır ve bunlar $\log 3 = 1.585$ bit değerindedir. Demek ki
$$ H(X) = 0.881 + 0.3 \cdot 1.585 = 1.357 . $$
Hatası aynı olan başka dağılımlarda bu üç harfin eşit olasılıklı olması gerekmez ve o zaman son terim daha küçüktür. İspatın tamamı budur. Yalnızca tahminin bir gözleme bağlı olmasına izin vermemiz gerekir.

Bir $k \ge 2$ tam sayısı ve $0 \le e \le 1$ için şöyle tanımlayın:
$$ \varphi_k(e) = h(e) + e \log (k - 1) . $$ {#eq:cnvs-phi}

::: theorem thm:cnvs-fano (Fano eşitsizliği) {lean="none: Mathlib has the function as Real.qaryEntropy, but not the inequality"}
$X$, $k \ge 2$ harfli sonlu bir $\mathcal{X}$ alfabesinde değer alsın. $\hat X$, bir $Y$ gözleminden elde edilen ve $\mathcal{X}$'te değer alan bir tahmin olsun; yani $X \to Y \to \hat X$ bir Markov üçlüsü olsun (@def:mutu-markov-triple). $e = \mathbb{P}(\hat X \ne X)$ olsun. O zaman **Fano eşitsizliği** (Fano's inequality) geçerlidir:
$$ H(X \mid Y) \le H(X \mid \hat X) \le \varphi_k(e) = h(e) + e \log (k - 1) . $$ {#eq:cnvs-fano}
Tahmin $\mathcal{X}$'in dışında da değer alabiliyorsa aynısı $\log (k - 1)$ yerine $\log k$ ile geçerlidir.
:::

::: proof
@thm:mutu-data-processing gereğince $I(X; \hat X) \le I(X; Y)$'dir. @prop:mutu-forms gereğince ikisi de $H(X)$ eksi bir koşullu entropidir. Bu, birinci eşitsizliği verir.

$\hat X \ne X$ ise $E = 1$, değilse $E = 0$ olsun. $H(X, E \mid \hat X)$'i @thm:entr-chain-rule teoreminin 3. maddesiyle iki biçimde açarız:
$$ H(X \mid \hat X) + H(E \mid X, \hat X) = H(X, E \mid \hat X) = H(E \mid \hat X) + H(X \mid E, \hat X) . $$
$(X, \hat X)$ ikilisi $E$'yi belirler, bu yüzden $H(E \mid X, \hat X) = 0$'dır. @thm:entr-conditioning gereğince $H(E \mid \hat X) \le H(E) = h(e)$'dir. Geriye son terimi sınırlamak kalır. $E = 0$ ve $\hat X = \hat x$ ise $X = \hat x$'tir ve hiç entropi kalmaz. $E = 1$ ve $\hat X = \hat x$ ise $X$, $\hat x$ dışındaki $k - 1$ harften biridir, bu yüzden entropisi @thm:entr-bounds gereğince en çok $\log (k - 1)$'dir. $(E, \hat X)$'in değerleri üzerinden ortalama şudur:
$$ H(X \mid E, \hat X) \le \mathbb{P}(E = 1) \log (k - 1) = e \log (k - 1) . $$
$\hat X$'in değeri $\mathcal{X}$'in dışındaysa $X$ için $k$ harfin hepsi mümkündür ve $\log k$ elde ederiz.
:::

Tahmin, Markov üçlüsünde olduğu gibi, kendi rastgeleliğini kullanabilir. Gözlem yoksa sabit bir $Y$ alın. O zaman teorem $H(X)$'i, kör bir tahminin hatasıyla sınırlar. İki harf için $\log (k - 1) = 0$'dır ve sınır $h(e)$'dir.

$\varphi_k$ fonksiyonu kılık değiştirmiş bir ıraksamadır. $d(e \,\Vert\, 1 - \frac1k)$'yi açık yazın ve $\log k$ ile $\log (k - 1)$'i içeren terimleri toplayın:
$$ \varphi_k(e) = \log k - d\big(e \,\big\Vert\, 1 - \tfrac1k \big) . $$ {#eq:cnvs-phi-divergence}
Demek ki $\varphi_k \le \log k$'dir ve eşitlik yalnızca $e = 1 - \frac1k$ için geçerlidir. Bu, rastgele bir tahminin hatasıdır ve orada eşitsizlik hiçbir şey söylemez. $0 < e < 1$ için $\varphi_k$'nin türevi $\log \frac{(1 - e)(k - 1)}{e}$'dir. $e < 1 - \frac1k$ için pozitiftir, dolayısıyla $\varphi_k$ bu noktaya kadar artar ve ondan sonra azalır.

::: example ex:cnvs-four-letters (Dört harf arasında bir tahmin)
$k = 4$, dolayısıyla $\varphi_4(e) = h(e) + 1.585 \, e$ olsun. Sınırın değerleri şunlardır:
$$ \varphi_4(0.1) = 0.627 , \qquad \varphi_4(0.3) = 1.357 , \qquad \varphi_4(0.75) = 2 . $$
$(0.7, 0.1, 0.1, 0.1)$ dağılımının, 1 tahminiyle, hatası 0.3 ve entropisi 1.357'dir; demek ki burada Fano eşitsizliği bir eşitliktir. $(0.7, 0.3, 0, 0)$ dağılımının hatası aynı, entropisi ise $h(0.3) = 0.881$'dir.

Şimdi sınırı öteki taraftan okuyun. Bir gözlem $H(X \mid Y) = 1.5$ bit bırakıyor. O zaman $\varphi_4(e) \ge 1.5$'tir ve $\varphi_4$, $\frac34$'e kadar arttığından bir hesap makinesi $e \ge 0.354$ verir. Bu gözlemden tahmin etmenin hiçbir yolunun hatası daha küçük değildir.
:::

@fig:cnvs-fano dört harf için hata ve entropi ikililerini gösteriyor. Gözlem olmadan en iyi tahmin, olasılığı en büyük olan harftir, bu yüzden $e = 1 - \max_x p(x)$'tir. Entropinin her teriminde $\log \frac1{p(x)} \ge \log \frac1{1 - e}$'dir. Demek ki noktalar Fano eğrisi ile $\log \frac1{1 - e}$ eğrisi arasındadır.

::: figure fig:cnvs-fano {fig=p5-cnvs-fano width=1.0}
Dört harf için hata ve entropi. Her nokta, dört harf üzerinde rastgele bir $p$ dağılımıdır. Hatası $e = 1 - \max p(x)$, yüksekliği entropidir. Üst eğri $\varphi_4(e)$, alt eğri $\log \frac1{1 - e}$'dir.
:::

Çoğu kullanımda bilinmeyen harf düzgün dağılır ve alfabe büyüktür. O zaman hata için, hemen okunabilen bir sınır isteriz.

::: corollary cor:cnvs-uniform-guess (Eşit olasılıklı $M$ değerden birini tahmin etmek) {lean="none: not in Mathlib"}
$X$, $M \ge 2$ elemanlı bir küme üzerinde düzgün dağılsın ve $X \to Y \to \hat X$ bir Markov üçlüsü olsun. Tahmin, kümenin dışında değer alabilir. O zaman
$$ \mathbb{P}(\hat X \ne X) \ge 1 - \frac{I(X; Y) + 1}{\log M} . $$ {#eq:cnvs-uniform-guess}
:::

::: proof
$e$ hata olsun. @prop:mutu-forms ve @thm:cnvs-fano gereğince
$$ \log M - I(X; Y) = H(X \mid Y) \le h(e) + e \log M \le 1 + e \log M . $$
$\log M > 0$'a bölün ve $e$ için çözün.
:::

1000 sayı ve 3 bitlik ipucu için bu $1 - \frac4{9.97} = 0.599$'dur. Sınırın bir bedeli vardır: $\frac1{\log M}$ terimi. $M = 2$ için yalnızca $e \ge -I(X; Y)$ der, bu yüzden küçük bir küme için işe yaramaz.

## Yakın dağılımların entropileri yakındır

Sıradaki sonuç iki dağılımı karşılaştırır. $p$ ve $q$, $\mathcal{X}$ üzerinde toplam varyasyon uzaklığı $t = d_{TV}(p, q)$ olan dağılımlar olsun. $X$'in dağılımı $p$, $X'$'nün dağılımı $q$ ise ve ikisi aynı olasılık uzayında yaşıyorsa @lem:coupling-inequality gereğince $\mathbb{P}(X \ne X') \ge t$'dir. Bu sınıra ulaşan bir ikiliye, bir *en iyi bağlaşıma* ihtiyacımız var.

::: lemma lem:cnvs-best-coupling (Bir en iyi bağlaşım) {lean="none: not in Mathlib"}
$p$ ve $q$, sonlu bir alfabe üzerinde uzaklığı $t = d_{TV}(p, q)$ olan dağılımlar olsun. Dağılımı $p$ olan bir $X$ ve dağılımı $q$ olan bir $X'$ rastgele değişkeni vardır, öyle ki $\mathbb{P}(X \ne X') = t$'dir.
:::

::: proof
$r(x) = \min(p(x), q(x))$ olsun. $p(x) - r(x) = \max(p(x) - q(x), 0)$'dır. @prop:markov-tv-formula gereğince bu sayıların toplamı $t$'dir ve simetri gereğince $q(x) - r(x)$ sayılarının toplamı da $t$'dir. $t = 0$ ise $p = q$'dur ve $X' = X$ alırız. $t > 0$ ise $(x, x')$ ikilisine şu olasılığı verin:
$$ J(x, x') = r(x) \mathbf{1}_{x = x'} + \frac{(p(x) - r(x)) (q(x') - r(x'))}t . $$ {#eq:cnvs-coupling}
$x'$ üzerinden toplam $r(x) + (p(x) - r(x)) = p(x)$, $x$ üzerinden toplam $q(x')$'dür. Her $x$ için $p(x) - r(x)$ ve $q(x) - r(x)$ sayılarından biri 0'dır. Demek ki $x = x'$ için ikinci terim 0'dır ve $\mathbb{P}(X = X') = \sum_x r(x) = 1 - t$'dir.
:::

@fig:cnvs-coupling bu kuruluşu gösteriyor. İki dağılım, ağırlığı $1 - t$ olan $r$ parçasını paylaşır. Bu olasılıkla iki değişken de ortak parçadan aynı harfi alır. Aksi hâlde $X$, $p$'den arta kalandan, $X'$ de $q$'dan arta kalandan gelir.

::: figure fig:cnvs-coupling {fig=p5-cnvs-coupling width=1.0}
Beş harf üzerinde, üst üste çizilmiş iki dağılım. Boyalı parça ikisine de aittir ve ağırlığı $1 - t$'dir. $p$'den arta kalanın ve $q$'dan arta kalanın her birinin ağırlığı $t$'dir ve bunlar farklı harflerin üstündedir.
:::

::: theorem thm:cnvs-continuity (Entropi süreklidir, bir sınırla) {lean="none: not in Mathlib"}
$p$ ve $q$, $k \ge 2$ harfli bir alfabe üzerinde dağılımlar ve $t = d_{TV}(p, q)$ olsun. O zaman
$$ | H(p) - H(q) | \le \varphi_k(t) = h(t) + t \log (k - 1) . $$ {#eq:cnvs-continuity}
Yalnızca bir $s \le 1 - \frac1k$ için $t \le s$ olduğunu biliyorsanız $|H(p) - H(q)| \le \varphi_k(s)$'dir.
:::

::: proof
$X$ ve $X'$'yü @lem:cnvs-best-coupling sonucundan alın. @thm:entr-chain-rule gereğince $H(X) \le H(X, X') = H(X') + H(X \mid X')$'dür. $X'$'yü $X$ için bir tahmin olarak okuyun. Hatası $t$'dir, bu yüzden $Y = \hat X = X'$ ile @thm:cnvs-fano bize $H(X \mid X') \le \varphi_k(t)$ verir. Buradan $H(p) - H(q) \le \varphi_k(t)$ çıkar ve aynısı $p$ ile $q$ yer değiştirince de geçerlidir. Son iddia doğrudur, çünkü $\varphi_k$, 0'dan $1 - \frac1k$'ye kadar olan aralıkta artar.
:::

::: example ex:cnvs-ten-letters (On harf üzerinde iki dağılım)
$k = 10$ ve $t = 0.1$ olsun. O zaman entropilerin farkı en çok şudur:
$$ \varphi_{10}(0.1) = 0.469 + 0.1 \cdot \log 9 = 0.469 + 0.317 = 0.786 . $$
Sınıra ulaşılır. Birinci harfe 1 olasılığını veren dağılımın entropisi 0'dır. Birinci harfte 0.9, öteki harflerin her birinde $\frac{0.1}9$ olan dağılımın ondan uzaklığı 0.1, entropisi 0.786'dır.

Demek ki $\%10$'luk bir değişiklik, bir bitin dörtte üçünden fazlasını yaratabilir. Küçük $t$ için bunun büyük kısmı, $t$'nin kendisinden çok daha büyük olan $h(t)$'den gelir. $t = 0.001$ için sınır 0.0146'dır.
:::

Sınır alfabeyle birlikte büyür ve büyümek zorundadır. $k$ sınırlı değilse çok küçük bir $t$ büyük bir entropiyi gizleyebilir, çünkü $t \log (k - 1)$'in bir üst sınırı yoktur. Sonsuz bir alfabede entropi, toplam varyasyon uzaklığı için sürekli değildir ve @exr:cnvs-best-error bir örnek verir.

::: pitfall pit:cnvs-wrong-direction (Hata küçük, ama belirsizlik küçük değil)
$2^{1000}$ değerden biri olan bir harf için Fano eşitsizliği, hata 0.01 iken $H(X \mid Y) = 10$ bite izin verir. Demek ki “hata küçüktür” sözü, belirsizliğin bit olarak küçük olduğunu söylemez. Belirsizlik $\log |\mathcal{X}|$ ile karşılaştırınca küçüktür.
:::

::: check chk:cnvs-inequality
1. Bir harf 32 değer üzerinde düzgün dağılıyor ve bir gözlem onun hakkında 2 bit taşıyor. @cor:cnvs-uniform-guess hata için hangi sınırı verir?
2. $X$ hilesiz bir bit ve $e = \frac14$, $Y$'den en iyi tahminin hatası olsun. $H(X \mid Y)$ ne kadar büyük olabilir?
3. @thm:cnvs-fano içinde $e > 1 - \frac1k$ durumu neden mümkündür ve $k = 2$ için böyle bir tahminle ne yapardınız?
4. $(\frac12, \frac12, 0)$ ve $(\frac12, 0, \frac12)$ dağılımları için $t$'yi ve @thm:cnvs-continuity sınırını bulun. Entropilerin farkıyla karşılaştırın.
:::
