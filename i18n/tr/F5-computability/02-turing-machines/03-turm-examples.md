---
title: Örnekler ve uzay-zaman diyagramları
source: content/F5-computability/02-turing-machines/03-turm-examples.md
source_hash: "1f0955c6"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir Turing makinesi bir tablo olarak yazılır, ama çalışmalarını resim olarak görmek daha kolaydır. Bu kısımda üç makineyi çalıştıracağız: biri ikili düzende $1$ ekler, biri bir kelimeyi kopyalar, biri de palindromlara karar verir. Çalışmalarını uzay-zaman diyagramları olarak çizeceğiz ve adımlarını sayacağız.

## İkili düzende ardıl

Succ makinesinin durumları $\mathit{right}$, $\mathit{carry}$, $\mathit{back}$ ve $h$'dir. Başlangıç durumu $\mathit{right}$'tır ve makinenin dokuz satırı vardır:

$$ \begin{array}{lll} \mathit{right}, 0 \mapsto 0, \mathrm{R}, \mathit{right} & \mathit{carry}, 1 \mapsto 0, \mathrm{L}, \mathit{carry} & \mathit{back}, 0 \mapsto 0, \mathrm{L}, \mathit{back} \\ \mathit{right}, 1 \mapsto 1, \mathrm{R}, \mathit{right} & \mathit{carry}, 0 \mapsto 1, \mathrm{L}, \mathit{back} & \mathit{back}, 1 \mapsto 1, \mathrm{L}, \mathit{back} \\ \mathit{right}, \sqcup \mapsto \sqcup, \mathrm{L}, \mathit{carry} & \mathit{carry}, \sqcup \mapsto 1, \mathrm{L}, \mathit{back} & \mathit{back}, \sqcup \mapsto \sqcup, \mathrm{R}, h \end{array} $$ {#eq:turm-succ}

::: proposition prop:turm-binary-successor (İkili düzende ardıl) {lean="none: the proof follows the runs of the machine on every input, and it is long"}
$w$, $\{ 0, 1 \}$ üzerinde uzunluğu $n \ge 1$ olan bir kelime olsun. Bu kelime, belki baştaki sıfırlarla birlikte, bir $x$ sayısının ikili düzendeki yazılışı olsun. Succ'ın $w$ üzerindeki çalışması, kafa $x + 1$ sayısının ikili yazılışının ilk simgesinin üzerindeyken durur. Bu yazılışın uzunluğu $n$'dir, $w = 1^n$ ise $n + 1$'dir. Diğer bütün hücreler boştur. Çalışma $2n + 2$ adım sürer, $w = 1^n$ ise $2n + 3$ adım sürer.
:::

::: proof
$w = u\,0\,1^s$ yazalım, burada $0 \le s < n$'dir. Ya da $w = 1^n$ olsun. $\mathit{right}$ durumunda makine $n$ simgeyi $n$ adımda geçer ve boşlukta bir adımla döner. Böylece $n + 1$ adım sonra son simgenin üzerinde $\mathit{carry}$ durumundadır. $\mathit{carry}$ durumunda her $1$, birer adımla $0$ olur. Bu, okuldaki toplamanın eldesidir: $x$ sonunda $s$ tane bir ile biter, $x + 1$ ise sonunda $s$ tane sıfırla biter. $w = u\,0\,1^s$ ise sonraki adım $0$'ı $1$ yapar ve yazılış artık $u\,1\,0^s$ olur. Bu, $x + 1$ sayısının yazılışıdır. Kafa o zaman $u$'nun son simgesinin üzerindedir. $\mathit{back}$ durumu $u$'nun $|u| = n - s - 1$ simgesini geçer ve boşlukta döner, bu $n - s$ adımdır. Toplam $(n + 1) + (s + 1) + (n - s) = 2n + 2$ olur. $w = 1^n$ ise $n$ tane birin hepsi sıfıra dönüşür, onların solundaki boşluk $1$ olur, yazılış $1\,0^n$ olur ve $\mathit{back}$ bir sonraki boşlukta hemen döner: $(n + 1) + (n + 1) + 1 = 2n + 3$ adım.
:::

$1011$, yani on bir üzerinde çalışma $2 \cdot 4 + 2 = 10$ adım sürer ve @fig:turm-opening ile gösterildiği gibi $1100$, yani on iki bırakır. Konfigürasyonları şunlardır:
$$ \mathit{right}\,1011,\ 1\,\mathit{right}\,011,\ 10\,\mathit{right}\,11,\ \dots,\ 1011\,\mathit{right}\,\sqcup,\ 101\,\mathit{carry}\,1,\ \dots,\ \mathit{back}\,\sqcup 1100,\ h\,1100 . $$
Paketin `TestPrint` testi bütün izi ve diyagramı yazdırır. Succ'ın adımları girdinin uzunluğuyla doğrusal olarak artar, yani $\log x$ ile doğrusaldır. Birli düzende $1$ ekleyen bir makinenin sona tek bir yürüyüşü yeter, ama $x$ için birli düzendeki kelimenin uzunluğu $x$'tir ve bu, ikili yazılışından üstel olarak daha uzundur.

## Uzay-zaman diyagramları

Bir konfigürasyon, birinin üzerinde bir kafa bulunan bir hücre satırıdır. Bu yüzden bir çalışma, satırların bir listesidir. Satırları zaman sayfada aşağı akacak biçimde alt alta çizmek bir **uzay-zaman diyagramı** (space-time diagram) verir. $t$. satır, $t$ adım sonraki şerittir. Kafanın altındaki hücre işaretlenir ve durum satırın yanına yazılır. @fig:turm-opening içindeki resim, Succ'ın $1011$ üzerindeki uzay-zaman diyagramıdır. Kafanın diyagramdaki yolu makinenin planını bir bakışta gösterir: sona kadar sağa, eldeyle sola, başlangıca kadar sola.

Bir diyagram bir çalışmanın maliyetini de gösterir. Yüksekliği adım sayısıdır, genişliği ise çalışmanın uğradığı hücrelerin sayısıdır. @fig:turm-copy içindeki resim, $\{ 0, 1 \}$ üzerindeki bir $w$ kelimesini $w \sqcup w$ kelimesine dönüştüren Copy makinesinin diyagramıdır. Makine her turda $w$'nin sonraki simgesini $0$ için $X$, $1$ için $Y$ ile işaretler ve simgeyi durumunda taşıyarak kopyanın sonuna götürür. Simgeyi orada yazar ve işarete geri yürüyüp işareti eski hâline getirir. Her tur, kelime ile kopyası arasındaki boşluğu iki kez geçer. Bu yüzden kafa diyagramda zikzak çizer ve uzunluğu $n$ olan bir kelimede her tur $2n + 3$ adım tutar. $n$ tur ve sonda bir geri yürüyüşle çalışma $2(n + 1)^2$ adım sürer (@exr:turm-copy-count).

::: figure fig:turm-copy {fig=f5-turm-copy width=1.0}
Copy'nin $011$ üzerindeki uzay-zaman diyagramı, iki sütunda: $0$'dan $16$'ya ve $17$'den $32$'ye kadar olan adımlar. Her tur $q_0$ durumunda, $0$, $9$ ve $18$. satırlarda başlar, $w$'nin bir simgesini $X$ ya da $Y$ ile işaretler ve onu sağa, boşluğun ötesine taşır. Simgeyi kopyanın sonuna yazar, geri yürür ve işareti eski hâline getirir. Çalışma $32 = 2 (3 + 1)^2$ adım sonra, kafa ilk simgenin üzerindeyken $011 \sqcup 011$ ile durur.
:::

## Palindromlar

Palindrom, tersten okunduğunda da aynı olan kelimedir, örneğin $0110$ ya da $10101$. Bir kelimenin palindrom olup olmadığına karar vermek için Pal makinesi ilk ve son simgeleri karşılaştırır, ikisini de siler ve geriye kalan kelimeyle devam eder. @fig:turm-state-diagram içindeki resim, makinenin tablosunu bir durum diyagramı olarak çizer: her durum için bir daire ve her satır için bir ok vardır. Oklar, “$a$'yı oku, $b$'yi yaz, $D$ yönünde git” anlamında $a / b, D$ ile etiketlenir.

::: figure fig:turm-state-diagram {fig=f5-turm-state-diagram width=1.0}
Pal'in durum diyagramı. $q_0$ durumunda makine ilk simgeyi siler ve onu sona kadar sağa yürüyen $r_0$ ya da $r_1$ durumunda hatırlar. $t_0$ ya da $t_1$ durumunda son simgeyi karşılaştırır: eşleşirse simgeyi siler ve $b$ durumunda geri yürür, eşleşmezse $x$ durumunda geri kalanı siler ve $0$ yazar. Hiç simge kalmayınca $1$ yazar. $f$ durumu kafayı cevabın üzerine getirir ve $h$ durma durumuna girer.
:::

::: proposition prop:turm-palindromes (Palindromlar kümesi karar verilebilirdir) {lean="none: the proof follows the runs of the machine on every input, and it is long"}
$\{ 0, 1 \}$ üzerindeki her $w$ kelimesinde Pal makinesi, $w$ bir palindromsa kafanın altında $1$, değilse $0$ ile durur ve diğer bütün hücreler boş kalır. Uzunluğu $n$ olan bir kelimede çalışma en çok $\frac{(n + 1)(n + 2)}{2} + 1$ adım sürer. $w$ bir palindromsa eşitlik sağlanır.
:::

::: proof
$T(m)$, iki yanı boş olan ve uzunluğu $m$ olan bir kelimenin ilk simgesi üzerinde $q_0$ durumundan durmaya kadar geçen adım sayısı olsun. $m = 0$ ise makine $1$ yazar ve $2$ adımda durur. $m = 1$ ise simgeyi siler, döner, boşluğa $1$ yazar ve $4$ adımda durur. Uzunluğu $0$ ya da $1$ olan bir palindrom kabul edilir.

$m \ge 2$ olsun ve $w = a\,u\,c$ yazalım. Makine $a$'yı siler, $u\,c$ kelimesinin $m - 1$ simgesini geçer, boşlukta döner ve $t_a$ durumunda $c$'yi okur, bu $m + 1$ adımdır. $c = a$ ise $c$'yi siler, $u$'nun üzerinden sola yürür ve boşlukta döner, bu $m$ adım daha sürer ve makine $u$'nun ilk simgesi üzerinde $q_0$ durumundadır. Böylece $T(m) = 2m + 1 + T(m - 2)$ olur ve $w$ ancak ve ancak $u$ kabul edilirse kabul edilir. Bu doğrudur, çünkü $w$ ancak ve ancak $a = c$ ise ve $u$ bir palindromsa palindromdur. $c \ne a$ ise makine $x$ durumunda $c$'yi ve $u$'nun $m - 2$ simgesini siler, boşluğa $0$ yazar ve $m + 1$ adım daha sürerek durur. $w$ reddedilir, bu da doğrudur. O zaman $T(m) = 2m + 2 \le 2m + 1 + T(m - 2)$ olur.

$T(0) = 2$, $T(1) = 4$ ve palindromlar için $T(m) = 2m + 1 + T(m - 2)$ değerleri, tümevarımla $T(n) = \frac{(n + 1)(n + 2)}{2} + 1$ verir, çünkü $\frac{(n + 1)(n + 2)}{2} - \frac{(n - 1) n}{2} = 2n + 1$'dir. Diğer kelimeler daha az adım sürer.
:::

Yani Pal, palindromlara yaklaşık $n^2/2$ adımda karar verir: $0^{40}$ üzerinde $862$ adım sürer. Kare, yürüyüşlerden gelir: her tur kelimenin geriye kalanını iki kez geçer. Tek şeritle bundan çok daha iyisi yapılamaz. Hennie, palindromlara karar veren tek şeritli her makinenin, uzunluğu $n$ olan bazı kelimelerde $n^2$ mertebesinde adım sürdüğünü ispatladı [@hennie1965]. İkinci bir şeritle kare ortadan kalkar; bu, @sec:turm-variants kısmında gösterilir.

::: check chk:turm-examples
1. Succ, $0111$ ve $111$ üzerinde kaç adım sürer? Şeritte ne bırakır?
2. Pal'in $0110$ üzerindeki uzay-zaman diyagramının ilk altı satırını çizin.
3. Uzunluğu $5$ olan hangi kelimelerde Pal en az adım sürer ve kaç adım?
:::
