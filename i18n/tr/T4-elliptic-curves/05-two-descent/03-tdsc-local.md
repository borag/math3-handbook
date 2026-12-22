---
title: Yerel testler
source: content/T4-elliptic-curves/05-two-descent/03-tdsc-local.md
source_hash: "99a70b86"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$C_{d_1, d_2}$ eğrisinin bir rasyonel noktası aynı zamanda bir gerçek noktadır ve $p$-adik sayıların her $\mathbb{Q}_p$ cismi üzerinde de bir noktadır. Bu yüzden gerçek noktası olmayan ya da bir $\mathbb{Q}_p$ üzerinde noktası olmayan bir örtünün rasyonel noktası yoktur. Bu testler sonlu hesaplardır ve adayların çoğunu eler.

## Yerel çözülebilir örtüler

::: definition def:tdsc-locally-soluble (Yerel çözülebilir)
Rasyonel katsayılı polinom denklemlerle verilen bir eğrinin $\mathbb{R}$ üzerinde bir noktası varsa ve her $p$ asalı için $\mathbb{Q}_p$ üzerinde bir noktası varsa, bu eğriye **yerel çözülebilir** (locally soluble) denir.
:::

@thm:tdsc-descent-hom ve @prop:tdsc-covering-point ispatları yalnızca cisim işlemlerini kullanır. Bu yüzden $\mathbb{R}$ üzerinde ve $\mathbb{Q}_p$ üzerinde de geçerlidir. $C_{d_1, d_2}$ örtüsünün $K = \mathbb{R}$ ya da $K = \mathbb{Q}_p$ üzerinde bir noktası, ancak ve ancak $(d_1, d_2)$ ikilisi $K$ üzerindeki iniş dönüşümünün görüntüsü olan $\delta(E(K))$ içinde ise vardır. Bu görüntülerin her biri bir gruptur.

## Gerçek test

$\mathbb{R}$ üzerinde bir sınıf bir işarettir. Bu yüzden gerçek test, $x - e_1$ ile $x - e_2$ işaretleri $d_1$ ve $d_2$ ile verilen bir gerçek $x$ noktası arar. $n > 0$, $e_1 = 0$, $e_2 = n$ ve $e_3 = -n$ olmak üzere $E_n : y^2 = x^3 - n^2x$ eğrisini alın. Gerçek noktaları ya dal üzerinde $x \geq n$ için ya da oval üzerinde $-n \leq x \leq 0$ için bulunur, çünkü $f(x) = x(x - n)(x + n) \geq 0$ eşitsizliği ancak oralarda sağlanır. Dalda $x > 0$ ve $x - n \geq 0$ olduğundan işaretler $(+, +)$ olur ve $\delta(T_2) = (n, 2n^2)$ de pozitiftir. Ovalde $x \leq 0$ ve $x - n < 0$ olduğundan işaretler $(-, -)$ olur, $T_1$ ve $T_3$'te de böyledir.

Dolayısıyla $C_{d_1, d_2}$ örtüsünün bir gerçek noktası ancak ve ancak $d_1d_2 > 0$ ise vardır. Bu, $E_n$ adaylarının yarısını bir anda eler. Elenen yarının neden başarısız olduğunu @fig:tdsc-real-test gösteriyor. $(+, -)$ ya da $(-, +)$ işaretleri için $x - e_1$, $x - e_2$ ve $x - e_3$ üzerindeki üç koşul, $x$'in boş bir kümede olmasını ister.

::: figure fig:tdsc-real-test {fig=t4-tdsc-real-test width=0.95}
$y^2 = x^3 - 36x$ üzerinde gerçek test. Üstte: $[-6, 0]$ üzerindeki oval ve $[6, \infty)$ üzerindeki dal. Altta: her $(d_1, d_2)$ işaret ikilisi için, $x$, $x - 6$ ve $x + 6$ sayılarının sırasıyla $d_1$, $d_2$ ve $d_1d_2$ işaretlerini taşıdığı gerçek $x$ kümesi. $(+, +)$ ikilisi dalın altında kalan $x > 6$ değerlerini, $(-, -)$ ikilisi ovalin altında kalan $-6 < x < 0$ değerlerini verir. $(+, -)$ ve $(-, +)$ ikilileri boş küme verir, bu yüzden bu örtülerin gerçek noktası yoktur.
:::

## $p$-adik sayılarda kareler

$\mathbb{Q}_p$ hakkında dört olgu kullanırız [@gouvea1997, Bölüm 3]. $v_p$ değerlemesi $\mathbb{Q}_p$'ye genişler ve $v_p(\xi\eta) = v_p(\xi) + v_p(\eta)$ olur. $p$-adik tam sayılar $\mathbb{Z}_p$, $v_p(\xi) \geq 0$ olan $\xi$'lerdir. Tersinir elemanlar $\mathbb{Z}_p^\times$ ise $v_p(\xi) = 0$ olanlardır. Her $\xi \neq 0$ sayısı, $k = v_p(\xi)$ ve $\epsilon$ bir tersinir eleman olmak üzere $p^k\epsilon$ biçimindedir. $p^j$ modülüne indirgeme, çekirdeği $p^j\mathbb{Z}_p$ olan bir halka homomorfizması $\mathbb{Z}_p \to \mathbb{Z}/p^j\mathbb{Z}$'dir.

::: proposition prop:tdsc-local-test ($\mathbb{Q}_p$'de kareler)
$\xi = p^k\epsilon$ olsun ve $\epsilon \in \mathbb{Z}_p^\times$ olsun.

1. $p$ tek sayı ise $\xi$ sayısı $\mathbb{Q}_p$'de ancak ve ancak $k$ çift ve $\epsilon$ mod $p$ bir kare ise bir karedir.
2. $p = 2$ ise $\xi$ sayısı $\mathbb{Q}_2$'de ancak ve ancak $k$ çift ve $\epsilon \equiv 1 \pmod 8$ ise bir karedir.

Bu yüzden $\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$ grubunun tek sayı olan $p$ için dört, $p = 2$ için sekiz elemanı vardır.
:::

::: proof
$\xi = \eta^2$ ise $k = 2v_p(\eta)$ çifttir ve $\epsilon$, $\eta/p^{k/2}$ tersinir elemanının karesidir. $p$ ya da 8 modülüne indirgemek, $\epsilon$'un orada bir kare olduğunu gösterir. Tek olan bir sayının karesi, @prop:qres-mod-2k gereğince 8 modülünde $1$'e denktir.

Tersine, $k$ çift olsun. $\epsilon$'un bir karekökünü bulmak yeter. $p$ tek sayı ise $a^2 \equiv \epsilon \pmod p$ olan bir $a$ tam sayısı alın. $c_j$, $c_j \equiv \epsilon \pmod{p^j}$ olan bir tam sayı olmak üzere @thm:zn-hensel sonucunu $X^2 - c_j$ polinomuna uygulayın. $p \nmid 2a$ olduğundan bu, $a_j^2 \equiv \epsilon \pmod{p^j}$ olan $a_j$ tam sayılarını verir. @thm:zn-hensel içindeki teklik gereğince yükseltmeler uyumludur, yani $a_{j+1} \equiv a_j \pmod{p^j}$ olur. $a_j$ sayıları $p$-adik uzaklık için bir Cauchy dizisi oluşturur ve limiti $\eta$ için $\eta^2 = \epsilon$ olur.

$p = 2$ ve $\epsilon \equiv 1 \pmod 8$ için $a_3 = 1$ ile başlayın. $j \geq 3$ için $a_j^2 \equiv \epsilon \pmod{2^j}$ ise, $a_j$ ya da $a_j + 2^{j-1}$ sayısı mod $2^{j+1}$ bir köktür, çünkü $(a_j + 2^{j-1})^2 \equiv a_j^2 + 2^j \pmod{2^{j+1}}$. Limit yine bir kareköktür.

Sayım için: bir sınıf, $k \bmod 2$ ile ve $\epsilon$'un sınıfı ile belirlenir. $p$ tek sayı ise $p$ modülünde tersinir elemanların iki sınıfı vardır: kareler ve kare olmayanlar. 8 modülünde dört sınıf vardır: 1, 3, 5 ve 7.
:::

Tek sayı olan $p$ için $\epsilon$'un sınıfı $\left(\frac{\epsilon}{p}\right)$ Legendre sembolüdür (@def:qres-legendre) ve Euler ölçütü onu hesaplar. $p = 2$ için sınıf $\epsilon \bmod 8$ değeridir.

## Bir örtüyü engelleyen denklikler

$C_{d_1, d_2}$ örtüsünün $\mathbb{Q}_p$ üzerinde noktası olmadığını göstermek için bir $[u : v : w : t]$ noktası alın ve koordinatları $p$'nin bir kuvvetiyle çarpın. Böylece koordinatlar $\mathbb{Z}_p$ içinde olur ve hepsi birden $p$ ile bölünmez. Böyle bir çözüme ilkel çözüm diyelim. Bunun mod $p^j$ indirgemesi, denkliklerin $u, v, w, t$ sayılarının hepsinin birden $p$ ile bölünmediği bir çözümüdür. Dolayısıyla mod $p^j$ denkliklerin böyle bir çözümü yoksa örtünün $p$-adik noktası yoktur.

$n = 2$ durumunu çözen örnek şudur. $E_2 : y^2 = x^3 - 4x$ eğrisinde $e_1 = 0$, $e_2 = 2$, $e_3 = -2$ olur ve $C_{1,2}$ örtüsü şu sistemdir:
$$ u^2 - 2v^2 = 2t^2 , \qquad u^2 - 2w^2 = -2t^2 . $$
$\mathbb{Z}_2$ üzerinde ilkel bir çözüm alın. İlk denklem $u^2$'yi çift yapar, yani $u$ çifttir ve $4 \mid u^2$. $t$ çift olsaydı $4 \mid 2v^2$ ve $4 \mid 2w^2$ olurdu, yani $v$ ve $w$ çift olurdu ve çözüm ilkel olmazdı. Demek ki $t$ tek sayıdır. O zaman $2(t^2 + v^2) = u^2 \equiv 0 \pmod 4$ eşitliği $v$'nin tek sayı olmasını gerektirir, aynı biçimde $w$ de tek sayıdır.

Şimdi tek olan bir sayının karesi 8 modülünde 1'dir, bir çift sayının karesi ise 0 ya da 4'tür. İki denklemi toplamak $2u^2 = 2v^2 + 2w^2$ verir, yani $u^2 = v^2 + w^2 \equiv 2 \pmod 8$. Hiçbir kare 8 modülünde 2 değildir. Böylece $C_{1,2}$ örtüsünün $\mathbb{Q}_2$ üzerinde noktası yoktur ve $\mathbb{Q}$ üzerinde de yoktur. @fig:tdsc-padic-test aynı engeli bir kalan tablosu olarak gösteriyor.

::: figure fig:tdsc-padic-test {fig=t4-tdsc-padic-test width=0.65}
$y^2 = x^3 - 4x$ eğrisinin $C_{1,2}$ örtüsü mod 8. Her hücre, 0, 1 ve 4 karelerinden seçilen $(u^2, t^2)$ kalan ikilisidir (mod 8). $u^2 - 2t^2$ ve $u^2 + 2t^2$ sayılarının ikisi de $2v^2$ ve $2w^2$ kalanları olan $\{0, 2\}$ içindeyse hücre boyalıdır. Yalnızca $(0, 0)$ ve $(0, 4)$ hücreleri boyalıdır. İkisinde de $u$ ve $t$ çifttir, o zaman $v$ ve $w$ de çifttir.
:::

## Hasse ilkesi

Bir denklem ailesinde yerel çözülebilir her üyenin bir rasyonel noktası varsa, bu aile **Hasse ilkesi**ni (Hasse principle) sağlar. Konikler için ilke geçerlidir. $a$, $b$, $c$ sıfırdan farklı, karesiz ve ikişer ikişer aralarında asal tam sayılar olsun. Legendre'ın @thm:dio-legendre sonucuna göre $ax^2 + by^2 + cz^2 = 0$ denkleminin bir rasyonel noktası ancak ve ancak iki koşul sağlanıyorsa vardır. Birincisi, $a$, $b$, $c$ sayılarının hepsi aynı işareti taşımaz. İkincisi, $-bc$, $-ca$, $-ab$ sayıları sırasıyla $|a|$, $|b|$, $|c|$ modüllerinde karedir. Bu koşullar, gerçek nokta ile $p$-adik noktaların denklik olarak yazılmış hâlidir.

2-örtü bir konik değil, iki kuadriğin kesişimidir. Bu tür eğriler için Hasse ilkesi bozulabilir. Bozulduğunda yerel testler, örtüsünün rasyonel noktası olmayan bir aday bırakır ve iniş rankı belirleyemez. @sec:tdsc-selmer bu bozulmayı ölçer.

## Adaylar ızgarası

Yerel testler adaylar üzerinde bir döngüye oturur. Bir olgu daha döngüyü sonlu tutar. $S \cup \{2\}$ dışındaki bir $p$ asalı için her aday $p$'deki testi geçer, bu yüzden yalnızca $S$'nin asalları ile 2'nin test edilmesi gerekir [@silverman2009, Bölüm X]. Aynı kaynak yerel görüntünün büyüklüğünü de verir: $\delta(E(\mathbb{Q}_p))$ tek sayı olan $p$ için 4, $p = 2$ için 8 elemanlıdır.

::: algorithm alg:tdsc-grid (Adaylar ızgarası)
Girdi: farklı $e_1$, $e_2$, $e_3$ tam sayıları.

1. @thm:tdsc-image-finite içindeki $(d_1, d_2)$ adaylarını ve $S$ kümesini listeleyin.
2. Gerçek test. $f(x) \geq 0$ olan ve $\phi_1$ ile $\phi_2$'ye $d_1$ ve $d_2$ işaretlerini veren bir gerçek $x$ varsa $(d_1, d_2)$ ikilisini tutun.
3. Her $p \in S \cup \{2\}$ için $\delta(E(\mathbb{Q}_p))$ görüntüsünü hesaplayın. Küçük $a$ ve $j$ tam sayıları için $x = a p^j$ noktalarını deneyin ve @prop:tdsc-local-test ile $f(x)$ sayısının kare olup olmadığını test edin. Grup 4 ya da 8 elemanlı olana kadar görüntüleri çarpımlar altında kapatın.
4. $(d_1, d_2)$ ikilisinin $\mathbb{Q}_p^\times/\mathbb{Q}_p^{\times 2}$ içindeki sınıfları, 3. adımdaki her $p$ için $\delta(E(\mathbb{Q}_p))$ içinde ise ikiliyi tutun.
5. Tutulan ikilileri döndürün.
:::

Izgaranın elediği her ikilinin örtüsünün rasyonel noktası yoktur. Tuttuğu her ikilinin örtüsü yerel çözülebilirdir. Bütün yerel görüntüyü ne zaman bulduğunu bilmek için 3. adım anılan büyüklüğe ihtiyaç duyar.

::: check chk:tdsc-local
1. $3$, $-1$, $6$, $17$ sınıflarından hangileri $\mathbb{Q}_2$'de karedir? $2$, $-1$, $3$ sınıflarından hangileri $\mathbb{Q}_3$'te karedir?
2. $y^2 = x^3 - 4x$ eğrisinin $C_{-1,1}$ örtüsünün bir gerçek noktası var mı?
3. Bir örtünün $p$-adik noktasında $u, v, w, t \in \mathbb{Z}_p$ olduğunu ve bunların hepsinin birden $p$ ile bölünmediğini neden varsayabiliriz?
:::
