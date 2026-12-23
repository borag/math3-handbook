---
title: "Bir matrise sığan bir kod"
source: content/D5-coding-theory/02-linear-codes/01-lcod-opening.md
source_hash: "0b87cc43"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

200 bitlik bloklar için uzunluğu 400 olan bir kod alın. $2^{200} \approx 1.6 \cdot 10^{60}$ kod kelimesinin bir tablosu söz konusu olamaz, @alg:chan-nearest algoritmasının araması da öyle. Çözücüye yardım eden kısa bir betimlemesi olan kodlara ihtiyacımız var.

A1'in Hamming kodu yolu gösterir. O, $\mathbb{F}_2$ üzerindeki bir matrisin sıfır uzayıdır, bu yüzden kod kelimelerinin toplamları da kod kelimeleridir. D2, Kısım 4.6 bu türden kodlar hakkında bir cilt vaat etmişti.

## Alt uzay olan kodlar

Bu ciltte $q$ bir asalın kuvvetidir ve $\mathbb{F}_q$, $q$ elemanlı [[finite-field|cisimdir]] (@thm:ffld-existence). Bölüm 5, $q$ asal olmadığında onda nasıl hesap yapılacağını gösterir. O zamana kadar örnekler, kalan sınıflarıyla, $q = 2$ ve $q = 3$ kullanır. Uzunluğu $n$ olan kelimeler $\mathbb{F}_q^n$'nin satır vektörleridir.

::: definition def:lcod-linear-code (Doğrusal kod)
$\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir **doğrusal kod** (linear code), $\mathbb{F}_q^n$'nin bir $C$ alt uzayıdır. $C$'nin [[dimension|boyutu]] $k$ ise ona bir $[n, k]_q$ kodu deriz. $C \ne \{0\}$ kodunun en küçük uzaklığı $d$ ise o bir $[n, k, d]_q$ kodudur. $q = 2$ için indisi atarız ve $[n, k]$ ve $[n, k, d]$ yazarız.
:::

::: lean def:lcod-linear-code
:::

Demek ki $C$, sıfır kelimesini, iki kod kelimesinin toplamını ve bir kod kelimesinin her katını içerir. $q = 2$ için $c$'nin katları yalnızca $0$ ve $c$'dir, dolayısıyla boş olmayan bir ikili kelimeler kümesi ancak ve ancak toplama altında kapalıysa bir doğrusal koddur.

Bir $[n, k]_q$ kodunun $q^k$ kod kelimesi vardır. $C$'nin bir $g_1, \dots, g_k$ [[basis|tabanını]] alın. Her kod kelimesi, $\mathbb{F}_q$'daki $k$ katsayının tek bir seçimi için $m_1 g_1 + \dots + m_k g_k$'dir (@prop:unique-combination) ve $q^k$ seçim vardır. Demek ki kodun oranı $(\log_q q^k)/n = k/n$'dir. Bölüm 1'in gösterimiyle bir $[n, k, d]_q$ kodu bir $(n, q^k, d)_q$ kodudur.

::: example ex:lcod-first (Dört doğrusal kod)
1. Uzunluğu $n$ olan $\{00 \dots 0, 11 \dots 1\}$ tekrar kodu bir $[n, 1, n]$ kodudur.
2. Çift ağırlık kodu, uzunluğu $n \ge 2$ olan ve çift sayıda 1 içeren, yani $\mathbb{F}_2$'de $x_1 + \dots + x_n = 0$ olan ikili kelimeleri içerir. Bu bir tek doğrusal denklemdir, dolayısıyla kod, boyutu $n - 1$ olan bir alt uzaydır. Ağırlığı 1 olan kelimesi yoktur ve $110 \dots 0$'ın ağırlığı 2'dir. Demek ki o bir $[n, n - 1, 2]$ kodudur. $n = 3$ için bu, @ex:parity-code örneğindeki koddur.
3. A1'in Hamming kodu, $3 \times 7$ bir matrisin sıfır uzayı, yani 16 kelimelik bir alt uzaydır. Demek ki o bir [7,4] kodudur ve Bölüm 1'e göre en küçük uzaklığı 3'tür.
4. $a, b \in \mathbb{F}_3$ olmak üzere $(a, b, a + b, a + 2b)$ kelimeleri 9 kod kelimeli bir $[4, 2]_3$ kodu, tetrakodu oluşturur. En küçük uzaklığını aşağıda hesaplıyoruz.
:::

$\{000, 110, 101\}$ kümesi doğrusal değildir, çünkü $110 + 101 = 011$ eksiktir.

## En küçük uzaklık bir ağırlıktır

$M$ kelimeli bir kodun en küçük uzaklığını bulmak için $M(M - 1)/2$ ikiliyi karşılaştırmamız gerekir. Doğrusal bir kod için kod kelimelerinin üzerinden bir kez geçmek yeter.

::: theorem thm:lcod-min-weight (En küçük uzaklık ve en küçük ağırlık)
$C \ne \{0\}$ bir doğrusal kod olsun. O zaman
$$ d(C) = \min \{ \operatorname{wt}(c) : c \in C, \ c \ne 0 \} . $$ {#eq:lcod-min-weight}
:::

::: proof
$w$, sağdaki en küçük değer olsun. $c \ne c'$ kod kelimeleri olsun. $C$ bir alt uzay olduğu için $c - c'$ farkı sıfırdan farklı bir kod kelimesidir. @prop:chan-weight-distance gereğince $d(c, c') = \operatorname{wt}(c - c') \ge w$ olur. Demek ki $d(C) \ge w$. Öte yandan $c$, ağırlığı $w$ olan sıfırdan farklı bir kod kelimesi olsun. Sıfır kelimesi de bir kod kelimesidir ve $d(c, 0) = \operatorname{wt}(c) = w$'dir. Demek ki $d(C) \le w$.
:::

::: lean thm:lcod-min-weight
:::

::: example ex:lcod-weights (Hamming kodunun ve tetrakodun ağırlıkları)
A1'in Hamming kodunun ağırlığı 0 olan bir, ağırlığı 3 olan yedi, ağırlığı 4 olan yedi ve ağırlığı 7 olan bir kelimesi vardır. Demek ki 120 uzaklık yerine 15 ağırlıktan sonra $d = 3$ bulunur.

Tetrakodda $(a, b, a + b, a + 2b)$ kelimesi $a = 0$ için $(0, b, b, 2b)$, $b = 0$ için $(a, 0, a, a)$'dır. $a$ ve $b$'nin ikisi de sıfırdan farklıysa $b = a$ ya da $b = 2a$'dır ve $a + 2b$ ile $a + b$'den tam olarak biri sıfırdır. Sıfırdan farklı 8 kelimenin hepsinin ağırlığı 3'tür ve tetrakod bir $[4, 2, 3]_3$ kodudur.
:::

::: check chk:lcod-opening
1. $\{0000, 1100, 0011, 1111\}$ kümesi bir doğrusal kod mudur? Öyleyse $[n, k, d]$ parametrelerini bulun.
2. Bir $[10, 4]_3$ kodunun kaç kod kelimesi vardır ve oranı kaçtır?
3. Doğrusal bir kod ağırlığı 5 ve 7 olan kelimeler içeriyor, ağırlığı 1, 2 ya da 3 olan hiçbir kelime içermiyor. $d$ hangi değerleri alabilir?
:::
