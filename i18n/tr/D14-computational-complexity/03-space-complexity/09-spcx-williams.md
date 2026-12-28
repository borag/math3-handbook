---
title: Alana karşı zaman
source: content/D14-computational-complexity/03-space-complexity/09-spcx-williams.md
source_hash: "1c978dc2"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$k$ çalışma şeridi olan bir makine $T$ adımda en çok $k(T + 1)$ hücreye uğrar. Demek ki $\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(T)$. İlk tasarruf 1977'de bulundu.

::: theorem thm:spcx-hpv (Hopcroft, Paul ve Valiant, yalnızca ifade) {lean="none: Mathlib has no space classes"}
$T(n) \geq n$ alanda kurulabilir ise $\mathrm{DTIME}(T) \subseteq \mathrm{SPACE}(T / \log T)$ olur [@hopcroftpaulvaliant1977].
:::

2025'te R. Williams, bir logaritma farkıyla, bir karekökün mümkün olduğunu gösterdi.

::: theorem thm:spcx-williams (Williams) {lean="none: Mathlib has no space classes"}
$T(n) \geq n$ olsun ve bir makine, uzunluğu $n$ olan her girdiden $\operatorname{bin}(T(n))$ değerini $O(\sqrt{T(n) \log T(n)})$ alanda hesaplasın. O zaman şu geçerlidir:
$$ \mathrm{DTIME}(T) \subseteq \mathrm{SPACE}\bigl( \sqrt{T \log T} \bigr) . $$
:::

İspat [@williams2025] kaynağındandır. Zamanı aralıklara, şeritleri bloklara böleriz. Bir aralıkta olanlar yalnızca birkaç önceki aralığa bağlıdır. Böylece hesaplama bir ağaçtır ve @thm:spcx-cook-mertz onu değerlendirir.

## Aralıklar ve bloklar

$M$, $A$ kümesine en çok $t = c \, T(n)$ adımda karar versin; burada $c \geq 1$ bir sabittir ve $M$'nin $k \geq 1$ çalışma şeridi vardır. $M$ durduktan sonra konfigürasyonunun aynı kaldığını kabul ederiz. $b$, daha sonra seçeceğimiz bir doğal sayı olsun. Zamanı $b$ adımlık $B = \lceil t / b \rceil$ *aralığa* böleriz. Her çalışma şeridini $b$ hücrelik *bloklara* böleriz: $q$ bloğunun hücreleri $qb, qb + 1, \dots, qb + b - 1$ hücreleridir ve her kafa $0$ hücresinde başlar. Girdi şeridi bölünmez.

Bir kafa bir bloğun sınırını her an, bir aralığın ortasında da geçebilir. Ama $b$ adımda en çok $b$ hücre ilerler. $j$ şeridinin kafasının $i$ aralığının başında $q_j(i)$ bloğunda olduğunu varsayalım. O zaman bütün aralık boyunca, @fig:spcx-blocks içindeki gibi, $q_j(i) - 1$, $q_j(i)$, $q_j(i) + 1$ bloklarının üçünden birindedir. Aralığın sonunda bloğu $q_j(i + 1) = q_j(i) + g_j(i)$ olur; burada $g_j(i) \in \{-1, 0, 1\}$.

::: figure fig:spcx-blocks {fig=d14-spcx-blocks width=0.95}
$b = 4$ hücrelik bloklara bölünmüş bir şerit üzerinde bir kafanın yolu. Zaman aşağıya doğru akar ve $4$ adımlık yedi aralık vardır. Bir nokta, bir aralığın başlangıcını gösterir. Aralık boyunca kafa boyalı üç bloktan hiç çıkmaz.
:::

$i$ aralığının *kaydı*, $i$ aralığının *sonundaki* şu veriler olsun:

- $M$'nin durumu ve bütün kafaların konumları, girdi şeridindeki kafanınki de;
- her $j$ çalışma şeridi için $q_j(i) - 1$, $q_j(i)$, $q_j(i) + 1$ bloklarının üçünün içeriği.

Bir konum, mutlak değeri en çok $t + n + 1$ olan bir tam sayıdır, bu yüzden kayıt $O(b + \log t)$ uzunluğunda bir kelimedir.

$i$ aralığının kaydını hesaplamak için hangi verilere ihtiyacımız var? Önce aralığın başındaki durum ve konumlar. Bunlar $i - 1$'in kaydındadır. Sonra her $j$ şeridinin üç bloğunun aralığın başındaki içerikleri. Bunlardan birini, $e \in \{-1, 0, 1\}$ olmak üzere $r = q_j(i) + e$ bloğunu alalım. $i' < i$, $|q_j(i') - r| \leq 1$ koşulunu sağlayan son önceki aralık olsun. $i'$'den sonra ve $i$'den önce kafa $r$ bloğunda hiç bulunmadı. Demek ki bloğun içeriği $i'$'nin kaydındadır. Böyle bir $i'$ yoksa $r$ bloğuna hiçbir kafa hiç uğramamıştır ve bloğun bütün hücreleri boştur. Son olarak girdinin harflerine ihtiyacımız var ve makine bunları kendi girdi şeridinden okur. Makine bütün bunlarla $M$'nin $b$ adımını simüle eder ve yeni kaydı yazar.

Demek ki $i$'nin kaydı, en çok $3k + 1$ önceki kaydın bir fonksiyonudur. $1$ aralığı başka hiçbir kayda ihtiyaç duymaz.

::: example ex:spcx-blocks (Yedi aralık)
@fig:spcx-blocks içindeki kafa $1, \dots, 7$ aralıklarına $0, 0, 1, 2, 2, 1, 0$ bloklarında başlar. $7$ aralığının ihtiyaç duydukları şunlardır: $6$'dan durum, $6$'dan $0$ ve $1$ blokları ve bir de $-1$ bloğu. Üç bloğu arasında $-1$ bloğu bulunan son önceki aralık $2$'dir. Demek ki $7$'nin çocukları $6$ ve $2$'dir. $6$'nın çocukları $5$ ve $3$'tür. $4$ aralığı $3$ bloğuna ihtiyaç duyar; bu bloğa hiç uğranmamıştır, bu yüzden blok boştur ve $4$'ün yalnız bir çocuğu vardır: $3$. @fig:spcx-tree ağacı gösterir.
:::

::: figure fig:spcx-tree {fig=d14-spcx-tree width=0.85}
@fig:spcx-blocks içindeki yedi aralığın ağacı. Her ayrıtın yanında ebeveynin çocuktan ne aldığı yazar: konumlarla birlikte durum ya da blokların numaraları. Aynı aralık birkaç köşede ortaya çıkar ve kaydı her seferinde yeniden hesaplanır.
:::

## İspat

::: proof (of @thm:spcx-williams)
*Ağaç.* Kök, $B$ aralığıdır. Aralığı $i \geq 2$ olan bir köşenin çocukları, $i - 1$ aralığı ile yukarıdaki $i'$ aralıklarıdır; bunlardan her $j$ şeridi ve her $e$ için, varsa, bir tane alınır. Eşit olanlar bir kez alınır. Aralığı $1$ olan bir köşe yapraktır. Bir ayrıt boyunca aralığın numarası küçülür, bu yüzden yükseklik en çok $B - 1$'dir. Her köşenin en çok $d = 3k + 1$ çocuğu vardır ve bir değer bir kayıttır.

*Hareketler bilinmiyor.* Çocukları bulmak için makine $q_j(i)$ sayılarına ihtiyaç duyar ve bunları hesaplamadan önce bilmez. Bunların hepsi, $1 \leq j \leq k$ ve $1 \leq i < B$ için $g_j(i) \in \{-1, 0, 1\}$ hareketlerinin $G$ tablosundan çıkar, çünkü $q_j(1) = 0$. Bir tablonun $k(B - 1)$ elemanı, yani $O(B)$ biti vardır. Makine $3^{k(B-1)}$ tablonun hepsini bir döngüde, aynı hücrelerde birbiri ardına dener. Tahmin yapmaz, bu yüzden deterministiktir.

*Yanlış bir tablo kendini belli eder.* Bir $G$ tablosu için ağacı, $G$'nin verdiği $q_j(i)$ sayılarıyla tanımlarız. Özel bir $\bot$ değeri ekleriz. Aralığı $i$ olan bir köşenin $f_u$ fonksiyonu şunu yapar:

- bir çocuğun değeri $\bot$ ise ya da doğru biçimde bir kayıt değilse, değer $\bot$ olur;
- en az bir $j$ için $j$ şeridinin kafası $i - 1$'in kaydında $q_j(i)$ bloğunda değilse, değer $\bot$ olur;
- aksi hâlde $i - 1$'in kaydındaki durum ve konumlardan ve yukarıdaki gibi blokların içeriklerinden başlayarak $b$ adımı simüle eder;
- $i < B$ ise ve en az bir $j$ için $j$ şeridinin kafası sonda $q_j(i) + g_j(i)$ bloğunda değilse, değer $\bot$ olur;
- aksi hâlde değer yeni kayıttır.

$b$ adımda hiçbir kafa kendi üç bloğundan çıkmaz, bu yüzden $f_u$, @thm:spcx-cook-mertz için gerektiği gibi, bütün kelimeler için tanımlıdır.

Bir yaprak aynı şeyi başlangıç konfigürasyonundan yapar. $G$ gerçekteki hareketlerin tablosu ise, $i$ üzerinde tümevarımla bütün değerler doğru kayıtlardır. Değilse $i$, yanlış bir $g_j(i)$ elemanı olan ilk aralık olsun. Buraya kadar $q_j$ sayıları doğru sayılardır, bu yüzden $i$'den önceki kayıtlar doğrudur ve $i$ için değer $\bot$ olur. $i$ aralığı $i + 1$'in bir çocuğudur, bu da $i + 2$'nin bir çocuğudur ve böyle devam eder. Demek ki kökün değeri $\bot$ olur.

Böylece tek bir tablo kökte $\bot$ olmayan bir değer verir. Bu değerdeki durum, $M$'nin $Bb \geq t$ adımdan sonraki durumudur ve makine $M$ ile aynı cevabı verir.

*Alan.* @thm:spcx-cook-mertz gereğince ağacın verileri için bir $F$ makinesine ihtiyacımız var. $G$ tablosu ile $b$ ve $B$ sayıları kendilerine ait bir şeritte durur. $F$, bir köşenin adından yola çıkarak, o anki aralık için bir sayaçla kökten aşağıya iner. Yol üzerindeki her köşede çocuğu $G$'den, toplamlar ve aralıklar için sayaçlarla, $O(\log t)$ hücrede bulur. $f_u$'yu hesaplamak için $3k$ bloğu tutar ve $b$ adımı $O(b + \log t)$ alanda simüle eder. Demek ki $\sigma = O(b + B + \log t)$. Değerlerin uzunluğu $O(b + \log t)$'dir, $d$ sayısı bir sabittir ve $h \leq B$. $b \geq \log t$ ise bütün alan şudur:
$$ O(b + B \log b + \sigma) = O\Bigl( b + \Bigl( \frac tb + 1 \Bigr) \log b \Bigr) . $$ {#eq:spcx-balance}

*$b$'nin seçimi.* $b$, $b^2 \geq t \, \ell(t)$ koşulunu sağlayan en küçük doğal sayı olsun. $t \geq \ell(t)$ olduğundan $b \geq \ell(t) \geq \log t$ olur. Ayrıca $b \leq \sqrt{t \, \ell(t)} + 1$ ve $t / b \leq \sqrt{t / \ell(t)}$, bir de $\log b = O(\log t)$ olur. Demek ki her iki terim de $O(\sqrt{t \log t}) = O(\sqrt{T \log T})$ olur, çünkü $t = c \, T(n)$. Makine, varsayım gereğince, $\operatorname{bin}(T(n))$ değerini izin verilen alanda hesaplar, sonra da $t$, $b$ ve $B$ sayılarını $O(\log t)$ basamaklı sayılarla hesaplar. Girdi kafasının konumu $\ell(n + 1) = O(\log t)$ hücre gerektirir, çünkü $T(n) \geq n$.
:::

$T = 10^{12}$ adım için $\sqrt{T \log T}$ yaklaşık $6.3 \cdot 10^6$'dır. Demek ki sabit bir çarpan farkıyla birkaç milyon hücre yeter.

$T$ üzerindeki varsayım olmadan da yapılabilir. Makine $t = 1, 2, 4, 8, \dots$ değerlerini dener ve her seferinde kökteki durumun, $M$'nin durduğu bir durum olup olmadığına bakar. Son $t$, $2c \, T(n)$'den küçüktür.

## Bundan çıkanlar

::: corollary cor:spcx-williams-lower (Doğrusal alan neredeyse karesel zaman gerektirir) {lean="none: Mathlib has no space classes"}
Öyle bir $A \in \mathrm{SPACE}(n)$ kümesi vardır ki $A$, hiçbir $\varepsilon > 0$ için $\mathrm{DTIME}(n^{2 - \varepsilon})$ içinde değildir.
:::

::: proof
$f(n) = \lceil n / \ell(n) \rceil$ olsun; $0$ yerine $1$ alınır. O zaman $f(n) = o(n)$. $n$ fonksiyonu alanda kurulabilirdir, bu yüzden @thm:spcx-hierarchy gereğince $A \notin \mathrm{SPACE}(f)$ olan bir $A \in \mathrm{SPACE}(n)$ kümesi vardır.

En az bir $\varepsilon > 0$ için $A \in \mathrm{DTIME}(n^{2 - \varepsilon})$ olduğunu varsayalım. Daha küçük bir $\varepsilon$ daha büyük bir sınıf verir, bu yüzden $\varepsilon < 1$ olduğunu ve bu sayının rasyonel olduğunu kabul edebiliriz. O zaman $T(n) = \lceil n^{2 - \varepsilon} \rceil \geq n$ olur ve $\operatorname{bin}(T(n))$ değeri $O(\log n)$ alanda hesaplanabilir. @thm:spcx-williams gereğince $A$ kümesi $\mathrm{SPACE}(\sqrt{T \log T})$ içindedir ve şu geçerlidir:
$$ \sqrt{T \log T} = O\bigl( n^{1 - \varepsilon/2} \sqrt{\log n} \bigr) = O\Bigl( \frac n{\log n} \Bigr) . $$
Demek ki $A \in \mathrm{SPACE}(f)$, bu bir çelişkidir.
:::

$\frac12$ üssünün yerine her $\delta > 0$ konabilseydi, benzer bir akıl yürütmeyle $\mathrm{P} \neq \mathrm{PSPACE}$ çıkardı. 24 Aralık 2026 tarihinde, birden fazla şeridi olan makineler için $\frac12$'den daha iyi bir üs bilinmiyordu.

::: check chk:spcx-williams
1. Blokların uzunluğunun $2b$, aralıkların uzunluğunun $b$ olduğunu varsayın. Kafa bir aralıkta bir şeridin kaç bloğuna uğrayabilir?
2. Girdi kafasının konumu neden kayıttadır da girdinin hiçbir parçası kayıtta değildir?
3. @eq:spcx-balance içinde $b = \sqrt T$ alın. Hangi sınırı elde edersiniz?
:::
