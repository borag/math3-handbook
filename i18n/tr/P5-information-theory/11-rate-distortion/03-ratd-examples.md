---
title: İki formül
source: content/P5-information-theory/11-rate-distortion/03-ratd-examples.md
source_hash: "6816b913"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki kaynak için $R(D)$'yi kalemle bulabiliriz: bir para ve düzgün dağılımlı bir harf. İki durumda da hasar, hataların payıdır. İspatların iki yarısı vardır. Bir eşitsizlik, hiçbir test kanalının daha az bilgi içermediğini gösterir. Sonra sınıra ulaşan bir kanal veririz.

## Bir para

İkinci yarıda bir hile vardır. $X$'ten $\hat X$'e bir kanala ihtiyacımız var, ama onu *geriye doğru* kurarız. $\hat X$ cevabıyla başlar, ona gürültü ekler ve $\hat X$'in dağılımını, toplamın dağılımı kaynağınki olacak biçimde seçeriz. @fig:ratd-backward bunu bir para için gösteriyor.

::: figure fig:ratd-backward {fig=p5-ratd-backward width=1.0 panels=2}
$p = 0.2$ olan para ve $D = 0.1$ için en iyi kanal. (a) Geriye doğru: $\hat X$ cevabı 0.125 olasılıkla 1'dir ve 0.1 gürültüsü onu $X$'e dönüştürür. (b) İleriye doğru: aynı harf çifti, $X$'ten $\hat X$'e okunmuş. Bir 0 neredeyse her zaman korunur, bir 1 ise 0.4375 olasılıkla kaybolur.
:::

::: theorem thm:ratd-binary (Bir para) {lean="none: a new tie, not in Mathlib"}
$X$, $\mathbb{P}(X = 1) = p$ ve $0 \le p \le \frac12$ olan bir bit, $d$ de hataların payı olsun. O zaman
$$ R(D) = \begin{cases} h(p) - h(D) & \text{şu değerler için: } 0 \le D \le p , \\ 0 & \text{şu değerler için: } D \ge p . \end{cases} $$ {#eq:ratd-binary}
:::

::: proof
$D \ge p$ için sabit 0 cevabına izin vardır, demek ki $R(D) = 0$'dır. $D = p$ için bu, $h(p) - h(p)$ ile uyuşur.

*Sınır.* $D \le p$ olsun ve $W$, $e = \mathbb{P}(\hat X \ne X) \le D$ olan bir test kanalı olsun. $Z = X \oplus \hat X$, 2 modülünde toplam olsun, demek ki $\mathbb{P}(Z = 1) = e$'dir. $\hat X$ biliniyorsa $X$ ve $Z$ birbirini belirler. Demek ki
$$ I(X; \hat X) = H(X) - H(X \mid \hat X) = h(p) - H(Z \mid \hat X) \ge h(p) - H(Z) = h(p) - h(e) \ge h(p) - h(D) . $$ {#eq:ratd-binary-bound}
Birinci eşitsizlik @thm:entr-conditioning sonucudur. İkincisi, $h$ fonksiyonu $[0, \frac12]$ üzerinde arttığı ve $e \le D \le \frac12$ olduğu için geçerlidir.

*Kanal.* $D < p$ olsun. O zaman $1 - 2D > 0$'dır ve
$$ r = \frac{p - D}{1 - 2D} $$ {#eq:ratd-backward}
sayısı $[0, 1]$ içindedir, çünkü $p - D \le 1 - 2D$ ile $p + D \le 1$ aynı şeydir. $\hat X$, $r$ olasılıkla bir olsun. $Z$, $\hat X$'ten bağımsız ve $\mathbb{P}(Z = 1) = D$ olan bir bit olsun. $X = \hat X \oplus Z$ koyun. O zaman
$$ \mathbb{P}(X = 1) = r (1 - D) + (1 - r) D = D + r (1 - 2D) = p . $$
Demek ki $X$'in dağılımı kaynağınkidir ve $(X, \hat X)$ çifti bir test kanalına aittir. Hatalarının payı $\mathbb{P}(Z = 1) = D$'dir. $Z$, $\hat X$'ten bağımsız ve $e = D$ olduğundan @eq:ratd-binary-bound içindeki iki eşitsizlik de eşitliktir.
:::

$p > \frac12$ için tura ile yazının yerlerini değiştiririz, demek ki $p$'nin yerini $1 - p$ alır. Hilesiz para için formül $R(D) = 1 - h(D)$'dir. Bu, açılıştaki @eq:ratd-half denklemidir.

::: example ex:ratd-coin (Olasılığı 0.2 olan para)
1000 atışı hatasız saklamak için yaklaşık $1000 \cdot h(0.2) = 722$ bit gerekir. Hataların payının 0.1 olmasını kabul ederiz. O zaman $R(0.1) = h(0.2) - h(0.1) = 0.7219 - 0.4690 = 0.2529$'dur, demek ki yaklaşık 253 bit yeterlidir. Körlemesine bir tahminin hasarının yarısı, bitlerin üçte ikisinden tasarruf ettirir.

Burada $r = \frac{0.1}{0.8} = 0.125$'tir. Para, durumların $\%20$'sinde 1 gösterir, ama en iyi cevapların harflerinin yalnızca $\%12.5$'i 1'dir. Seyrek harf cevaplarda daha da seyrektir. İleriye doğru kanal bir 0'ı $\frac{0.125 \cdot 0.1}{0.8} = 0.0156$ olasılıkla 1'e, bir 1'i $\frac{0.875 \cdot 0.1}{0.2} = 0.4375$ olasılıkla 0'a dönüştürür. Hilesiz bir para ve $D = 0.1$ için $R = 0.5310$ elde ederiz; bu, 0.1 gürültülü kanalın kapasitesidir.
:::

## Düzgün dağılımlı bir harf

::: proposition prop:ratd-uniform (Düzgün dağılımlı bir harf) {lean="none: not in Mathlib"}
$X$, $m \ge 2$ harf üzerinde düzgün dağılsın, cevaplar aynı harfler ve $d$ hataların payı olsun. O zaman
$$ R(D) = \log m - h(D) - D \log(m - 1) \qquad \text{şu değerler için: } 0 \le D \le 1 - \frac1m , $$ {#eq:ratd-uniform}
ve $D \ge 1 - \frac1m$ için $R(D) = 0$'dır.
:::

::: proof
Sabit bir cevap $1 - \frac1m$ olasılıkla yanlıştır. Bu, son iddiayı verir.

$D \le 1 - \frac1m$ olsun ve $W$, $e = \mathbb{P}(\hat X \ne X) \le D$ olan bir test kanalı olsun. $\hat X$'i $X$ için bir tahmin olarak okuyun. Fano eşitsizliği (@thm:cnvs-fano), $\varphi_m(e) = h(e) + e \log(m - 1)$ ile $H(X \mid \hat X) \le \varphi_m(e)$ olduğunu söyler. $\varphi_m$ fonksiyonu $[0, 1 - \frac1m]$ üzerinde artar, bu yüzden $I(X; \hat X) \ge \log m - \varphi_m(D)$'dir.

Eşitlik için $\hat X$ düzgün dağılsın. $\hat X$ verildiğinde, $1 - D$ olasılıkla $X = \hat X$ olsun ve $X$, öteki harflerin her birine $\frac D{m-1}$ olasılıkla eşit olsun. Simetri gereğince $X$ düzgün dağılır. Hataların payı $D$'dir ve $H(X \mid \hat X) = \varphi_m(D)$'dir. $D = 1 - \frac1m$ için $\hat X$ verildiğinde bütün harflerin olasılığı $\frac1m$'dir ve formül 0 verir.
:::

Hilesiz bir zar ve $D = \frac12$ için bu $2.585 - 1 - \frac12 \cdot 2.322 = 0.424$ bittir. Demek ki 1000 atışın yaklaşık 500'ünü tekrarlamak için 424 bit yeterlidir. Hiç bit kullanmayan bir tahmin bunların 167'sini tutturur.

## Hilesiz para için bir resim

$1 - h(D)$ sayısı bir sayımdan da gelir. $n$ bitlik $2^n$ kelime bir uzayın noktalarıdır ve Hamming uzaklığı iki kelimenin farklı olduğu yerleri sayar. $M$ kelimeli bir tablo alın. Bir satırdan uzaklığı en çok $Dn$ olan kelimeler bir yuvar oluşturur. Her kelime için bu uzaklık içinde bir satır varsa yuvarlar uzayı örter.

@fig:ratd-cover aşikâr olmayan en küçük durumu, $n = 3$ ve iki yuvarla gösteriyor. Bu, @ex:ratd-three-bits içindeki çoğunluk kodudur.

::: figure fig:ratd-cover {fig=p5-ratd-cover width=1.0 panels=2}
Üç bitlik sekiz kelime, bir küpün köşeleri olarak. (a) 000 çevresindeki yuvar, en çok bir hatası olan kelimeleri içerir. (b) 000 ve 111 çevresindeki yuvarlar küpü örter ve örtüşmezler.
:::

::: proposition prop:ratd-cover (Örten yuvarlar) {lean="none: not in Mathlib"}
$0 \le a \le \frac12$ olsun. $n$ bitlik $2^n$ kelimenin her birinin, $M$ kelimeden birine uzaklığı en çok $an$ ise $M \ge 2^{n (1 - h(a))}$'dır.
:::

::: proof
@cor:aepr-ball gereğince bir yuvarda en çok $2^{n h(a)}$ kelime vardır. $M$ yuvar birlikte $2^n$ kelimenin hepsini içerir, demek ki $M \cdot 2^{n h(a)} \ge 2^n$'dir.
:::

$n = 1000$ ve $a = 0.1$ için bir yuvarda $2^{464.6}$ kelime vardır, bu yüzden bir tablo en az $2^{535.4}$ satır gerektirir. Önermenin sınırı $2^{531.0}$'dır. Önerme *her* kelime için küçük bir uzaklık ister. $R(D)$ fonksiyonu yalnızca küçük bir ortalama ister. @thm:ratd-converse gereğince oranın alt sınırı ortalama için de aynıdır.

::: check chk:ratd-examples
1. $R(\frac14)$'ü önce $p = \frac12$ olan para, sonra $p = \frac14$ olan para için hesaplayın.
2. @thm:ratd-binary ispatında $D = 0$ için $\hat X$ nedir?
3. Bir harf 4 harf üzerinde düzgün dağılıyor ve cevapların yarısı yanlış olabilir. Her harf için kaç bit gerekir?
4. 5 bitlik üç kelime verilmiştir. Bunların çevresindeki 1 yarıçaplı yuvarlar 32 kelimenin hepsini örtebilir mi?
:::
