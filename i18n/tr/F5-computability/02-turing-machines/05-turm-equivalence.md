---
title: Turing makineleri ve yazmaç makineleri
source: content/F5-computability/02-turing-machines/05-turm-equivalence.md
source_hash: "fcd56887"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 1 ve bu bölüm, hesaplanabilir bir fonksiyonun iki tanımını verir ve bu tanımlar birbirinden farklı görünür. Bir yazmaç makinesinin her büyüklükte sayı tutan birkaç hücresi vardır. Bir Turing makinesinin ise sabit ve sonlu bir kümeden simgeler tutan sınırsız sayıda hücresi vardır. Bu kısım, her makinenin ötekini simüle ettiğini gösterir. Böylece iki tanım aynı kısmi fonksiyonları verir. Kısım, Minsky'nin daha güçlü bir sonucuyla biter: iki yazmaç yeter.

## Şerit üzerinde yazmaçlar

Bir Turing makinesi, bir programın $R_0, \dots, R_m$ yazmaçlarını birli düzende tutar. Bloklar art arda gelir, her bloktan sonra bir $\#$ ayırıcısı bulunur ve sol uçta bir $\$$ işareti durur. Bu düzen @fig:turm-regm-on-tape içindeki resimde gösterilmiştir:
$$ \$\ 1^{r_0}\ \#\ 1^{r_1}\ \#\ \cdots\ \#\ 1^{r_m}\ \# . $$ {#eq:turm-registers}
$3, 2, 0, 1$ yazmaç değerleri için şerit $\$111\#11\#\#1\#$ olur. $0$ tutan bir yazmaç boş bir bloktur: yan yana iki ayırıcı.

::: figure fig:turm-regm-on-tape {fig=f5-turm-regm-on-tape width=1.0}
$R_0 = 3$, $R_1 = 2$, $R_2 = 0$ ve $R_3 = 1$ yazmaçlarının şerit üzerinde, ayırıcılar arasında birli gösterimi. Aşağıda $\mathrm{inc}(2)$ sonrası şerit: $R_2$ bloğunun başına bir $1$ konur (gölgeli) ve sağındaki her hücre bir yer sağa kayar.
:::

::: algorithm alg:turm-from-regm (Bir yazmaç programını bir Turing makinesine derlemek)
1. girdi: $k$ argümanlı fonksiyonlar için, $R_0, \dots, R_m$ yazmaçlarını kullanan bir $P = I_1, \dots, I_n$ programı
2. hazırlık: $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$ üzerinde, bloklar arasındaki ve son bloktan sonraki her boşluğa $\#$ yazın. $R_{k + 1}, \dots, R_m$ yazmaçları için $\#$ ekleyin. Geri yürüyüp solda $\#\$$ yazın, bu $R_0$ yazmacının boş bloğudur; $\$$ işaretinin sağındaki hücrede $I_1$ komutunun durumuna girin
3. $\mathrm{inc}(r)$: $r$ ayırıcıyı geçin; $R_r$ bloğunun ilk hücresine $1$ yazın ve şeridin geri kalanını bir hücre sağa kaydırın, bunu yaparken durumda bir simge taşıyın. $\$$ işaretine geri yürüyün ve sonraki komutun durumuna girin
4. $\mathrm{dec}(r, j)$: $r$ ayırıcıyı geçin. $\#$ görürseniz blok boştur, geri yürüyün ve $I_j$ komutunun durumuna girin. $1$ görürseniz ona $X$ işareti koyun ve $\$$ işaretine geri yürüyün. Şeridi $\$$ ile işaret arasında bir hücre sağa kaydırın, bu $1$'i siler, ve sonraki komutun durumuna girin
5. $\mathrm{halt}$ ya da $1, \dots, n$ dışında bir numara: $R_0$ bloğu dışındaki her bloğu silin, $\$$ işaretini ve ayırıcıları silin ve $R_0$ bloğunun ilk $1$ hücresinde durun
:::

::: theorem thm:turm-simulates-regm (Bir Turing makinesi bir yazmaç makinesini simüle eder) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
Her $P$ programı ve her $k$ için, @alg:turm-from-regm ile elde edilen $M_P$ makinesi, $P$'nin hesapladığı $k$ argümanlı $\varphi^{(k)}_P$ kısmi fonksiyonunu hesaplar. Yani her hesaplanabilir kısmi fonksiyon Turing hesaplanabilirdir.
:::

::: proof
$M_P$ makinesinin bir konfigürasyonuna, $P$ programının $(\ell; r_0, \dots, r_m)$ konfigürasyonuyla *uyumlu* diyelim; bunun için şeridin tam olarak @eq:turm-registers biçiminde olması ve başka hiçbir şey içermemesi gerekir. Durumu $I_\ell$ komutunu başlatan durum olmalı ve kafa $\$$ işaretinin sağındaki hücrede durmalıdır. Hazırlıktan sonra $M_P$, $P$'nin çalışmasının $(1; 0, x_1, \dots, x_k, 0, \dots, 0)$ başlangıcıyla uyumludur.

$M_P$ makinesi $c$ ile uyumlu olsun ve $c$ durma konfigürasyonu olmasın. $I_\ell = \mathrm{inc}(r)$ ise ayırıcıları sayan durumlar, $R_r$ bloğunun ilk hücresinde durur. Kaydırma oraya $1$ yazar ve sonraki her simgeyi bir hücre sağa taşır. Böylece $R_r$ bloğu bir $1$ kazanır ve öteki blokların uzunlukları değişmez. Geri yürüyüş $\$$ işaretinde durur ve makine $I_{\ell + 1}$ komutunun durumuna girer: sonraki $c'$ konfigürasyonuyla uyumludur. $I_\ell = \mathrm{dec}(r, j)$ ve $r_r = 0$ ise makine, $R_r$ bloğunun başladığı yerde $\#$ bulur ve şerit değişmeden $I_j$ komutunun durumuna girer. $r_r > 0$ ise bloğun bir $1$ hücresini işaretler ve kaydırma, $\$$ işaretini ve işarete kadar her hücreyi bir hücre sağa taşır. İşaretli hücre solundaki simgeyi alır ve blok bir $1$ kaybeder. Her durum sonlu sayıda adım alır, bu yüzden tümevarımla $M_P$, $c_0, c_1, c_2, \dots$ ile uyumlu konfigürasyonlardan geçer.

$P$'nin çalışması $R_0$ içinde $r_0$ ile durursa $M_P$ temizlik aşamasına ulaşır ve kafanın altında $1^{r_0}$ olacak, diğer her hücre boş kalacak biçimde durur. $P$'nin çalışması sonsuzsa $M_P$'nin çalışması da sonsuzdur. @def:turm-computable tanımının istediği budur.
:::

`FromRegm` adlı Go fonksiyonu @alg:turm-from-regm algoritmasını uygular. Add programı için $56$ durumlu ve $140$ satırlı bir makine kurar. Bu makine $111 \sqcup 11$ girdisinde $328$ adımdan sonra $11111$ ile durur. `TestFromRegm` testi, Bölüm 1'deki on iki programı derler; bunların arasında Mult, Div, Rem ve eşlemenin tersinin iki parçası vardır. Test, bir sınıra kadar her girdiyi kontrol eder. On ikiden ikisinin, Loop ve HaltsIfEven programlarının, çalışmaları her zaman durmaz. Her komut, şeridin uzunluğu mertebesinde adıma mal olur. Bu yüzden simülasyon yavaştır ama burada hızı önemli değildir.

## İki sayıda bir şerit

Tersine, bir yazmaç makinesi bir Turing makinesinin şeridini tutabilir. Şerit alfabesini $\Gamma = \{ \gamma_0, \gamma_1, \dots, \gamma_{d - 1} \}$ olarak numaralayın, burada $\gamma_0 = \sqcup$ ve $d \ge 2$ olsun. Her simgeyi, indisine eşit bir basamak olarak okuyun. Şeridi kafanın olduğu yerden kesin. Kafadan sağa doğru hücreler, dışarıya doğru okunduğunda, bir $R$ sayısının $d$ tabanındaki basamaklarıdır ve en düşük basamak kafanın altındadır. Kafanın solundaki hücreler, dışarıya doğru okunduğunda, bir $L$ sayısının basamaklarıdır. Sonlu sayıda hücre dışında hepsi boş olduğundan $L$ ve $R$ doğal sayılardır.

Kafa $a = R \bmod d$ basamağını okur. $b$ basamağını yazmak $R$'yi $R - a + b$ yapar. Sağa hareket, kafanın altındaki basamağı sol yarıya taşır. Sola hareket ise sol yarının ilk basamağını kafanın altına getirir:
$$ \begin{aligned} &\text{sağa:}\quad L' = dL + b,\quad R' = \Bigl\lfloor \frac{R - a + b}{d} \Bigr\rfloor ; \\ &\text{sola:}\quad L' = \Bigl\lfloor \frac{L}{d} \Bigr\rfloor,\quad R' = d\,(R - a + b) + (L \bmod d) . \end{aligned} $$ {#eq:turm-move-numbers}
@fig:turm-tape-as-numbers içindeki resim, $3$ tabanında sağa bir hareketi gösterir.

::: figure fig:turm-tape-as-numbers {fig=f5-turm-tape-as-numbers width=1.0}
$3$ tabanında iki sayı olarak şerit; boşluk $0$ basamağıdır. Yukarıda, kafanın solundaki $1, 2$ hücreleri $L = 2 + 1 \cdot 3 = 5$ verir. Kafadan itibaren $1, 0, 2$ hücreleri $R = 1 + 0 \cdot 3 + 2 \cdot 9 = 19$ verir ve kafa $19 \bmod 3 = 1$ okur. Makine $2$ yazar ve sağa gider. Aşağıda $L' = 3 \cdot 5 + 2 = 17$ ve $R' = (19 - 1 + 2) \operatorname{div} 3 = 6$.
:::

::: theorem thm:turm-regm-simulates (Bir yazmaç makinesi bir Turing makinesini simüle eder) {lean="none: the proof builds a simulation of one machine by another, and it is long"}
$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonunu hesaplayan her Turing makinesi $M$ için, $f$'yi hesaplayan bir yazmaç programı vardır. Yani Turing hesaplanabilir her kısmi fonksiyon hesaplanabilirdir.
:::

::: proof
Bir makro program yazarız ve @prop:rgm-macro bunu bir programa çevirir. Program $L$ ve $R$'yi iki yazmaçta, $M$'nin durumunu ise bulunduğu satırın numarasında tutar. $d$ sabitiyle çarpma ve bölme @prop:rgm-mult ve @prop:rgm-div gereğince hesaplanabilirdir. Kalan $x - d \lfloor x / d \rfloor$ da öyledir. Bu yüzden @eq:turm-move-numbers formülleri bir makro programın satırlarıdır.

1. *Girdi.* Program $x_1, \dots, x_k$ değerlerinden $R$'yi hesaplar. $R$, basamakları $1^{x_1} \sqcup \cdots \sqcup 1^{x_k}$ kelimesinin basamakları olan sayıdır ve $1$, $1$ simgesinin basamağıdır. $x_k$'dan $x_1$'e doğru giderek $R$'yi $d$ ile çarpar ve $1$ ekler, bunu $x_i$ kez yapar. İki blok arasında boşluk için bir kez $d$ ile çarpar. $L = 0$ yapar.
2. *Bir adım.* Her $q$ durumu için bir satır bloğu vardır. Blok $a = R \bmod d$ değerini hesaplar ve $a$'nın $0, 1, \dots, d - 1$ ile test edilmesiyle $(q, a)$ ikilisinin bloğuna gider. $\delta(q, a) = (b, D, p)$ ise bu blok, $b$ ve $D$ için @eq:turm-move-numbers hesabını yapar ve $p$ durumunun bloğuna gider. $\delta(q, a)$ tanımsızsa çıktıya gider.
3. *Çıktı.* $M$, kafadan itibaren $1^y$ ile ve diğer her hücre boş olarak durduğunda, $R$'nin basamakları $y$ tane birdir ve sonra sıfırlardır. Program, $R$'nin en düşük basamaklarındaki $1$'leri, her seferinde $d$'ye bölerek sayar ve $R_0$ içinde $y$ ile durur.

Programın bir durumun bloğuna toplamda $(t+1)$-inci kez girdiği anı ele alın. $t$ üzerinden tümevarımla, o anda $L$ ve $R$, $M$'nin $t$ adım sonraki şeridinin iki yarısıdır ve bu durum $M$'nin durumudur. Bu yüzden program ancak ve ancak $M$ duruyorsa durur ve $R_0$ içinde $f(x_1, \dots, x_k)$ bulunur.
:::

::: theorem thm:turm-equivalence (Turing makineleri ile yazmaç makineleri uyuşur) {lean="none: the proof needs the two simulations, which this library has not stated yet"}
Bir $f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ kısmi fonksiyonu ancak ve ancak @def:rgm-computable anlamında hesaplanabilirse Turing hesaplanabilirdir.
:::

::: proof
Bir yönü @thm:turm-simulates-regm, öbür yönü @thm:turm-regm-simulates verir.
:::

Aynısı kelimeler üzerindeki fonksiyonlar için de geçerlidir. $\Sigma$ üzerindeki bir kelime, @prop:rgm-strings önermesindeki birebir örten tabanla bir sayıdır ve iki makine de iki biçim arasında dönüşüm yapar. Bundan sonra “hesaplanabilir” sözü ikisinden birini anlatır ve cilt, akıl yürütmeyi hangisi kısaltıyorsa o makineyi kullanır.

## İki yazmaç yeter

@thm:turm-regm-simulates teoremindeki program, girdi ne olursa olsun sabit sayıda yazmaç kullanır. Minsky, girdi ve çıktı kodlanırsa ikisinin yettiğini gösterdi [@minsky1961].

::: proposition prop:turm-two-counters (İki yazmaç yeter) {lean="none: the proof codes the registers in one number and simulates the machine, and it is long"}
Hesaplanabilir her $f \colon \mathbb{N} \rightharpoonup \mathbb{N}$ kısmi fonksiyonu için aşağıdaki özelliği taşıyan bir program vardır. Program yalnızca $R_0$, $R_1$ ve goto için hiç artırmadığı bir $z$ yazmacını kullanır. $2^x$ girdisindeki çalışması ancak ve ancak $f(x) \downarrow$ ise durur ve o zaman $R_0$ içinde $2^{f(x)}$ bulunur.
:::

İspatın taslağını çizelim. $P$, $R_0, \dots, R_m$ yazmaçlarıyla $f$'yi hesaplasın ve $p_0 = 2$, $p_1 = 3$, $p_2 = 5$, ... asal sayılar olsun. İki yazmaçlı program, $N = p_0^{r_0} p_1^{r_1} \cdots p_m^{r_m}$ sayısını bir yazmaçta tutar ve öbürünü geçici olarak kullanır. $\mathrm{inc}(i)$, $N$'yi $p_i$ ile çarpar: $N$'yi geçici yazmaca taşır ve çıkardığı her birim için oraya $p_i$ ekler. $\mathrm{dec}(i, j)$, $p_i$'nin $N$'yi bölüp bölmediğini test eder: $N$'yi $p_i$'ye bölerek geçici yazmaca taşır ve kalanı bulunduğu satırda tutar, bunun için yalnızca $p_i$ satır gerekir. Kalan $0$ ise bölüm $N / p_i$'dir. Değilse geri çarpar, kalanı ekler ve atlar. Başlangıçta program $2^x$'i $r_1 = x$ kodu olan $3^x$'e çevirir. Sonda son yazmaçların kodunu $2^{r_0}$'a çevirir. Ayrıntılar için @exr:turm-minsky alıştırmasına bakın. Kodlama önemlidir: doğrudan $x$ ile başlayan iki yazmaçlı bir program çok daha zayıftır. Cilt iki yazmaçlı biçimi bir daha kullanmaz ama bir makinenin ne kadar az şeye ihtiyaç duyduğunu gösterir.

::: check chk:turm-equivalence
1. $R_0 = 0$, $R_1 = 2$, $R_2 = 1$ yazmaçları için @eq:turm-registers şeridini yazın. $\mathrm{dec}(1, j)$ sonrasında şerit nedir?
2. $3$ tabanında, @fig:turm-tape-as-numbers içindeki resimdeki gibi $L = 5$ ve $R = 19$ iken makine $0$ yazar ve sola gider. @eq:turm-move-numbers eşitliklerinden $L'$ ve $R'$ değerlerini hesaplayın ve şeritte kontrol edin.
3. İki yazmaçlı program, $r_0 = 1$, $r_1 = 0$, $r_2 = 2$ yazmaçları için hangi $N$ kodunu tutar? $\mathrm{inc}(1)$ sonrasında $N$ nedir?
:::
