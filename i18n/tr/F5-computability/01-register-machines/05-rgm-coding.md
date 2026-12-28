---
title: Kodlama
source: content/F5-computability/01-register-machines/05-rgm-coding.md
source_hash: "dd29ec03"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir yazmaç tek bir doğal sayı tutar. Algoritmalar ise ikililer, listeler, dizgiler ve formüller üzerinde çalışır. Bu kısım bunların her birini tek bir sayıyla kodlar. Kodlama öyle yapılır ki bir program kodu kurabilir ve parçalarını okuyabilir. Bundan sonra listeler ya da dizgiler üzerindeki bir fonksiyon, kodlar üzerindeki karşılığı hesaplanabilir olduğunda hesaplanabilirdir ve cilt yalnızca sayılarla çalışır.

## İkililer

F1, $\mathbb{N}^2$ kümesini
$$ \pi(m, n) = T(m + n) + n, \qquad T(d) = \frac{d(d + 1)}{2}, $$ {#eq:rgm-pairing}
eşleme fonksiyonuyla saymıştı ve $\pi \colon \mathbb{N}^2 \to \mathbb{N}$ dönüşümünün birebir örten olduğunu ispatlamıştı (@prop:card-pairing). $m + n = d$ olan ikililer ızgaranın $d$. köşegenini oluşturur. Bu ikililer $T(d)$'den $T(d) + d = T(d + 1) - 1$'e kadar olan $d + 1$ sayıyı $(d, 0), (d - 1, 1), \dots, (0, d)$ sırasıyla alır. Yani ikililer sayılarının sırasına göre dizildiğinde @fig:rgm-pairing içindeki yürüyüşü oluşturur: $(m, n)$ ikilisinden sonraki ikili
$$ \operatorname{next}(m, n) = \begin{cases} (m - 1, n + 1) & \text{eğer } m > 0, \\ (n + 1, 0) & \text{eğer } m = 0, \end{cases} $$
ikilisidir ve $\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$ olur. Örneğin $\pi(2, 1) = T(3) + 1 = 7$ ve $\pi(3, 5) = T(8) + 5 = 41$ olur.

Tersin iki bileşeni vardır: her $z$ için $z = \pi(\pi_1(z), \pi_2(z))$ olacak biçimde $\pi_1$ ve $\pi_2$ fonksiyonları. Bunları hesaplamak için $z$'nin köşegenini, yani $T(d) \le z$ koşulunu sağlayan en büyük $d$ değerini bulun. Sonra $n = z - T(d)$ ve $m = d - n$ olur.

::: algorithm alg:rgm-pair (Eşleme ve ayırma)
1. eşleme: girdi $m, n$; $T(m + n) + n$ değerini döndürün
2. ayırma: girdi $z$; $d \leftarrow 0$; $T(d + 1) \le z$ olduğu sürece $d \leftarrow d + 1$
3. $n \leftarrow z - T(d)$, $m \leftarrow d - n$; $(m, n)$ ikilisini döndürün
:::

```go file=examples/F5/regm/code.go region=unpair
d := 0
for T(d+1) <= z {
    d++
}
n = z - T(d)
return d - n, n
```

::: figure fig:rgm-pairing {fig=f5-rgm-pairing width=1.0}
Solda: $(m, n)$ noktası $\pi(m, n) = T(m + n) + n$ sayısını taşır. Yürüyüş her $m + n = d$ köşegeninde $(d, 0)$ noktasından $(0, d)$ noktasına çıkar, sonra $(d + 1, 0)$ noktasına sıçrar. Yürüyüşün $z$. noktası, sayısı $z$ olan ikilidir. Sağda: UnpairFst programı noktayı $R_0$ ve $R_2$ içinde tutar ve $R_1$'in her birimi için yürüyüşün bir adımını atarak $z$ adım gider.
:::

::: theorem thm:rgm-pairing-computable (Eşleme fonksiyonu hesaplanabilirdir) {lean="none: the proof needs programs for multiplication and division, which this library has not stated yet"}
$\pi \colon \mathbb{N}^2 \to \mathbb{N}$ eşleme fonksiyonu ve $\pi_1, \pi_2 \colon \mathbb{N} \to \mathbb{N}$ bileşenleri hesaplanabilir fonksiyonlardır.
:::

::: proof
$\pi$ için
$$ \begin{array}{ll} 1 & \mathrm{copy}(2, 0) \\ 2 & R_3 \leftarrow \mathrm{Add}(R_1, R_2) \\ 3 & R_0 \leftarrow \mathrm{Add}(R_0, R_3) \\ 4 & \mathrm{dec}(3, 6) \\ 5 & \mathrm{goto}\ 3 \\ 6 & \mathrm{halt} \end{array} $$
makro programı $n$'yi $R_0$ içine, $d = m + n$'yi $R_3$ içine koyar. 3'ten 5'e kadar olan satırlar sonra $R_0$'a $d$, $d - 1$, ..., $1$ değerlerini ekler ve $R_3$, $0$ olunca durur. Böylece $R_0$ sonunda $n + T(d) = \pi(m, n)$ olur. @prop:rgm-macro gereğince $\pi$ hesaplanabilirdir.

$\pi_1$ için, @fig:rgm-pairing içindeki UnpairFst programı $(R_0, R_2) = (0, 0)$ ikilisinden, yani sayısı $0$ olan ikiliden başlar ve $R_1$'in her birimi için yürüyüşün bir adımını atar:
$$ \begin{array}{llcll} 1 & \mathrm{dec}(1, 9) & \quad & 6 & \mathrm{dec}(2, 1) \\ 2 & \mathrm{dec}(0, 5) & & 7 & \mathrm{inc}(0) \\ 3 & \mathrm{inc}(2) & & 8 & \mathrm{dec}(3, 6) \\ 4 & \mathrm{dec}(3, 1) & & 9 & \mathrm{halt} \\ 5 & \mathrm{inc}(2) & & & \end{array} $$
$R_0 > 0$ ise 2'den 4'e kadar olan komutlar $(m, n)$ ikilisinden $(m - 1, n + 1)$ ikilisine gider. $R_0 = 0$ ise 2. komut 5'e atlar ve 5'ten 8'e kadar olan komutlar $R_2$'ye $1$ ekler, sonra $R_2$'yi $R_0$'a taşır. Bu, $(0, n)$ ikilisinden $(n + 1, 0)$ ikilisine gitmektir. Yürüyüşün $z$ adımından sonra ikili, $\pi(\operatorname{next}(m, n)) = \pi(m, n) + 1$ eşitliği ve tümevarımla, sayısı $z$ olan ikilidir ve $R_1 = 0$ olur. Böylece çalışma, $R_0$ içinde $\pi_1(z)$ ve $R_2$ içinde $\pi_2(z)$ ile durur. UnpairSnd programı $\mathrm{clear}(0)$ ve $R_2$'nin $R_0$'a taşınmasıyla biter, bu yüzden $\pi_2$'yi hesaplar.
:::

$\pi$ için makro programın açılımı $96$ komut içerir ve $3, 4$ girdisinde $4389$ adım sonra $\pi(3, 4) = 32$ ile durur. UnpairFst, $7$ girdisinde $47$ adım sonra $2$ ile, UnpairSnd ise $56$ adım sonra $1$ ile durur, çünkü $7 = \pi(2, 1)$.

Mathlib'in farklı bir eşlemesi vardır: `Nat.pair`. $\pi(3, 5) = 41$ iken `Nat.pair 3 5 = 28` olur. Kendisini bir programın, tersini de bir programın hesapladığı her $\mathbb{N}^2 \to \mathbb{N}$ birebir örten dönüşümü aynı işi görür. Bu bölümün Lean alıştırması Mathlib'inkini kullanır.

## Sonlu diziler

F2, $(a_1, \dots, a_k)$ dizisini $p_1^{a_1 + 1} \cdots p_k^{a_k + 1}$ sayısıyla kodlamıştı; burada $p_i$, $i$. asaldır (@def:inc-godel-number). Bu kod birebirdir ama çoğu sayı hiçbir dizinin kodu değildir: $0$'dan $200$'e kadar olan sayılardan yalnızca $27$'si koddur. Bu bölüm dizileri eşleme fonksiyonuyla kodlar ve her sayı tek bir dizinin kodu olur.

::: theorem thm:rgm-sequence-coding (Dizi kodlaması) {lean="none: the proof needs the computable pairing, which this library has not stated yet"}
Doğal sayıların sonlu bir dizisinin kodunu şöyle tanımlayın:
$$ \operatorname{code}() = 0, \qquad \operatorname{code}(a_1, a_2, \dots, a_k) = 1 + \pi(a_1, \operatorname{code}(a_2, \dots, a_k)) \quad (k \ge 1). $$

1. $\operatorname{code}$ dönüşümü, doğal sayıların sonlu dizileri kümesinden $\mathbb{N}$ üzerine birebir örten bir dönüşümdür.
2. Her $k$ için $(a_1, \dots, a_k) \mapsto \operatorname{code}(a_1, \dots, a_k)$ fonksiyonu hesaplanabilirdir.
3. Kodu $z$ olan dizinin uzunluğu $\operatorname{lh}(z)$, $z$'nin hesaplanabilir bir fonksiyonudur. $i$. terimi olan $\operatorname{entry}(z, i)$ de öyledir; bu değer $i = 0$ ya da $i > \operatorname{lh}(z)$ olduğunda $0$ alınır.
:::

::: proof
1. $z$ sayısının tek bir dizinin kodu olduğunu $z$ üzerinde güçlü tümevarımla gösteririz. Boş dizi, kodu $0$ olan tek dizidir, çünkü diğer her kod en az $1$'dir. $z \ge 1$ olsun ve $(h, w) = (\pi_1(z - 1), \pi_2(z - 1))$ olsun; bu, $\pi(h, w) = z - 1$ olan tek ikilidir. Bir $(a_1, \dots, a_k)$ dizisinin kodu ancak ve ancak $k \ge 1$, $a_1 = h$ ve $\operatorname{code}(a_2, \dots, a_k) = w$ ise $z$'dir. $w \le \pi(h, w) = z - 1 < z$ olduğundan tümevarım, kodu $w$ olan tek bir dizi verir. Dolayısıyla kodu $z$ olan da tek bir dizi vardır.
2. Sabit $k$ için kod, her birinin ardından bir $\mathrm{inc}$ gelen $k$ tane iç içe eşlemedir. Bir makro program bunu @thm:rgm-pairing-computable teoremindeki $\pi$ programına yapılan çağrılarla hesaplar ve @prop:rgm-macro uygulanır.
3. Uzunluk, $0$'a ulaşmadan önce $z$'den $\pi_2(z - 1)$'e kaç kez geçilebileceğini sayar. Şu makro program
$$ 1\ \mathrm{dec}(1, 5),\quad 2\ \mathrm{inc}(0),\quad 3\ R_1 \leftarrow \mathrm{UnpairSnd}(R_1),\quad 4\ \mathrm{goto}\ 1,\quad 5\ \mathrm{halt} $$
bunu sayaç olarak $R_0$ ile yapar ve $\pi_2(z - 1) < z$ olduğundan durur. Terim için, $R_1$ içinde $z$ ve $R_2$ içinde $i$ bulunan bir makro program $R_1$'den $1$ çıkarır. $i > 1$ iken $R_1$'i $\pi_2(R_1)$ ile değiştirir ve ondan, ayrıca $R_2$'den $1$ çıkarır. Sonra $\pi_1(R_1)$ değerini $R_0$'a koyar. $R_1$, $i$'den önce $0$'a ulaştığında ya da $i = 0$ olduğunda $0$ ile durur. Paketteki EntryMacro programı bu programdır.
:::

@fig:rgm-prime-powers, $(1, 0, 2)$ dizisinin iki kodunu karşılaştırır. Yinelenen eşleme sondan başlayarak çalışır: $1 + \pi(2, 0) = 4$, sonra $1 + \pi(0, 4) = 15$, sonra $1 + \pi(1, 15) = 152$.

::: figure fig:rgm-prime-powers {fig=f5-rgm-prime-powers width=1.0}
$(1, 0, 2)$ dizisinin iki kodu. Üstte: F2'nin asal kuvvetlerle kodu, $2^{1 + 1} \cdot 3^{0 + 1} \cdot 5^{2 + 1} = 1500$. Altta: bu bölümün, sondan yinelenen eşlemeyle kodu: $4$, sonra $15$, sonra $152$. Eşlemeyle her sayı tek bir dizinin koduyken, asal kuvvetlerle $0$'dan $200$'e kadar olan sayılardan yalnızca $27$'si koddur.
:::

## Dizgiler

$\{ 1, 2, \dots, b \}$ alfabesi üzerindeki bir dizgi, harflerin sonlu bir dizisidir, bu yüzden @thm:rgm-sequence-coding gereğince bir kodu vardır. Daha kısa bir kod, dizgiyi $0, \dots, b - 1$ yerine $1, \dots, b$ basamaklarıyla $b$ tabanında bir sayı olarak yazar. Bu, *birebir örten $b$ tabanıdır*:
$$ \operatorname{str}_b(c_1 c_2 \cdots c_k) = c_1 b^{k - 1} + c_2 b^{k - 2} + \dots + c_k, $$
ve boş dizginin kodu $0$'dır. Örneğin $\operatorname{str}_2(121) = 4 + 4 + 1 = 9$ ve $\operatorname{str}_3(31) = 9 + 1 = 10$. Olağan $b$ tabanında olduğu gibi $0$ basamağına izin verilseydi $1$ ve $01$ dizgileri aynı kodu alırdı. Bu basamak olmadan kod birebir örtendir.

::: proposition prop:rgm-strings (Sayı olarak dizgiler)
$b \ge 1$ olsun.

1. $\operatorname{str}_b$ dönüşümü, $\{ 1, \dots, b \}$ üzerindeki dizgiler kümesinden $\mathbb{N}$ üzerine birebir örten bir dönüşümdür.
2. Kodu $z > 0$ olan dizginin son harfi $c = ((z - 1) \bmod b) + 1$'dir ve dizginin geri kalanının kodu $(z - c)/b$'dir. Sona $c$ harfini eklemek, $z$ kodunu $bz + c$ koduna götürür.
3. $z$'nin bu fonksiyonları, dizginin uzunluğu ve iki dizginin art arda eklenmesinin kodu, kodların hesaplanabilir fonksiyonlarıdır.
:::

::: proof
1 ve 2. $z > 0$ için, kodu $z$ olan bir dizginin son harfi $c$, $c \equiv z \pmod b$ ve $1 \le c \le b$ koşullarını sağlar ve bunları yalnızca $c = ((z - 1) \bmod b) + 1$ sağlar. Geri kalanın kodu $(z - c)/b < z$'dir. @thm:rgm-sequence-coding teoremindeki gibi $z$ üzerinde güçlü tümevarım, her kod için tek bir dizgi verir. Sona $c$ eklemek, önceki basamakların değerini $b$ ile çarpar ve $c$ ekler.

3. 2\. maddedeki fonksiyonlar $\bmod$, bölme, çıkarma, çarpma ve toplama kullanır. Bunlar @prop:rgm-div ve ondan önceki programlarla hesaplanabilirdir ve @prop:rgm-macro bunları bileştirir. Uzunluk, $0$'a ulaşmadan önce son harfin kaç kez silinebileceğini sayar. $u$ ve $v$ dizgilerinin art arda eklenmesinin kodu $\operatorname{str}_b(u) \cdot b^{|v|} + \operatorname{str}_b(v)$'dir; bu bir çarpım, bir kuvvet ve bir toplamdır.
:::

::: lean prop:rgm-strings
:::

Yani dizgilerden dizgilere giden bir fonksiyon, kodlar üzerindeki karşılığı hesaplanabilir olduğunda, tanım gereği hesaplanabilirdir. 3. madde gereğince kodun seçimi önemli değildir: bu tür iki kod arasındaki dönüşümün kendisi hesaplanabilirdir. $b = 1$ için bir dizginin kodu onun uzunluğudur ve $1^x$ dizgisi, Bölüm 2'deki Turing makinelerinin girdisi olan $x$ sayısının birli sayı yazımıdır.

::: check chk:rgm-coding
1. $\pi(4, 0)$, $\pi(0, 4)$ değerlerini ve sayısı $20$ olan ikiliyi hesaplayın.
2. Kodu $3$ olan dizi hangisidir, kodu $5$ olan hangisidir?
3. $1$, $2$, $11$, $12$, $21$, $22$, $111$ dizgilerinin $\operatorname{str}_2$ değerlerini yazın. $\{ 1, 2 \}$ üzerinde hangi dizginin kodu $13$'tür?
:::
