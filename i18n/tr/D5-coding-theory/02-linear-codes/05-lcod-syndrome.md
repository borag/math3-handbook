---
title: "Sendromlar ve yan kümeler"
source: content/D5-coding-theory/02-linear-codes/05-lcod-syndrome.md
source_hash: "9a42cbcd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir $c$ kod kelimesi gönderilir ve $y = c + e$ ulaşır. Alıcı $y$'yi bilir ve $e$'yi ister. Denetim matrisi bilinmeyen kod kelimesini ortadan kaldırır, çünkü $H c^{\mathsf T} = 0$'dır.

## Sendrom yalnızca hatayı görür

::: definition def:lcod-syndrome (Sendrom)
$H$, bir $[n, k]_q$ kodu $C$'nin bir parite denetim matrisi olsun. Bir $y \in \mathbb{F}_q^n$ kelimesinin **sendrom**u (syndrome), $\mathbb{F}_q^{n-k}$'deki $s(y) = H y^{\mathsf T}$ sütunudur.
:::

::: lean def:lcod-syndrome
:::

Metin içinde bir sendromu, yukarıdan aşağıya okunan bir satır olarak yazarız. $c \in C$ olan $y = c + e$ için
$$ s(y) = H c^{\mathsf T} + H e^{\mathsf T} = s(e) . $$ {#eq:lcod-syndrome-error}
$y$'yi açıklayan hatalar, $c \in C$ olmak üzere $e = y - c$ kelimeleridir ve bunlar $y + C$ [[coset|yan kümesinin]] elemanlarıdır, çünkü $c$, $C$'yi taradığında $-c$ de $C$'yi tarar (@def:quo-coset). Bunların hepsinin sendromu aynıdır ve başka hiçbir kelimenin sendromu bu değildir: $s(y) = s(y')$, $H (y - y')^{\mathsf T} = 0$, yani $y - y' \in C$ demektir. Demek ki sendromlar yan kümeleri adlandırır.

Yan kümeler, $\mathbb{F}_q^n$'nin $q^k$ kelimelik kümelere bir bölüntüsüdür (@prop:cos-cosets-partition). Bunlardan $q^n/q^k = q^{n-k}$ tane vardır. Onlar, boyutu $n - k$ olan $\mathbb{F}_q^n/C$ bölüm uzayının elemanlarıdır (@thm:quo-dimension) ve $\mathbb{F}_q^{n-k}$'nin her sütunu bunlardan tek birinin sendromudur.

Hamming kodu için bununla @exr:quo-hamming alıştırmasında karşılaştınız: 8 yan kümesinin her biri, ağırlığı en çok 1 olan tek bir kelime içerir.

## Yan küme liderleri ve standart dizilim

En yakın kod kelimesine çözme, yan kümede ağırlığı en küçük olan bir hata seçer.

::: definition def:lcod-coset-leader (Yan küme lideri)
$C$'nin bir yan kümesinin bir **yan küme lideri** (coset leader), o yan kümede ağırlığı en küçük olan bir kelimedir. Bir yan kümede ağırlığı en küçük olan birkaç kelime bulunduğunda bunlardan birini seçer ve bu seçimi sabit tutarız. $C$'nin kendisinin lideri $0$'dır.
:::

::: lean def:lcod-coset-leader
:::

$C$'nin **standart dizilim**i (standard array), her yan küme için bir satırı olan tablodur. İlk satır, $0$ başta olmak üzere kod kelimelerini listeler. Öteki her satır kendi yan kümesinin $e$ lideriyle başlar ve $c$ kod kelimesinin sütunundaki elemanı $e + c$'dir. $\mathbb{F}_q^n$'nin her kelimesi tam olarak bir kez geçer. $y$'yi çözmek için onu dizilimde bulun ve sütununun başındaki kod kelimesine çıkın: $y = e + c$, $c$'ye çözülür.

::: example ex:lcod-array (Bir [5,2] kodunun standart dizilimi)
$C$, $10110$ ve $01011$'in ürettiği kod olsun. Bir $H$ denetim matrisinin satırları $10100$, $11010$ ve $01001$'dir. Kod kelimeleri $00000$, $10110$, $01011$ ve $11101$'dir, dolayısıyla $d = 3$. Her biri 4 kelimelik $2^3 = 8$ yan küme vardır (@fig:lcod-cosets). Ağırlığı 1 olan kelimelerin sendromları $H$'nin beş sütunudur ve bunlar birbirinden farklıdır. Demek ki bu kelimeler beş farklı yan kümenin lideridir. $C$ ile birlikte bu altı eder. Sendromları $101$ ve $111$ olan son iki yan kümenin liderlerinin ağırlığı 2'dir. $11000$'ın yan kümesi $00101$'i de, $01100$'ın yan kümesi $10001$'i de içerir. Burada bir seçim yapabilirdik.
:::

::: figure fig:lcod-cosets {fig=d5-lcod-cosets width=1}
@ex:lcod-array örneğindeki $[5, 2, 3]$ kodunun standart dizilimi. Alınan $11011$ kelimesi (kalın çerçeve) $10000$'ın yan kümesindedir. Ok, uzaklığı 1 olan $01011$ kod kelimesine çıkar.
:::

## Sendromla çözme

Dizilimin ilk sütunu yeter. Sendromla çözmede, her $s$ sendromu için bir $e(s)$ lideri tutan bir tablo yaparız ve $y$'yi $D(y) = y - e(s(y))$'ye çözeriz.

::: theorem thm:lcod-syndrome-decoding (Sendromla çözme)
$C$, $k < n$ olan bir $[n, k]_q$ kodu olsun ve $e(s)$, sendromu $s$ olan yan kümenin seçilmiş lideri olsun.

1. Her $y \in \mathbb{F}_q^n$ için $D(y)$ kelimesi $y$'ye en yakın bir kod kelimesidir.
2. $c \in C$ gönderilirse ve hata $e$ ise, ancak ve ancak $e$ seçilmiş liderlerden biriyse $D(c + e) = c$ olur.
3. $C \neq \{0\}$ kodunun en küçük uzaklığı $d$ ve $2t + 1 \le d$ ise, ağırlığı en çok $t$ olan her kelime kendi yan kümesinin tek lideridir. Demek ki $D$, $t$ hatayı düzeltir.
:::

::: proof
1\. madde için $e = e(s(y))$ olsun. $y$ ve $e$ kelimelerinin sendromu aynıdır, dolayısıyla $D(y) = y - e$, $C$'dedir. Herhangi bir $c$ kod kelimesi için $y - c$ kelimesi $y + C$ yan kümesindedir, dolayısıyla $\operatorname{wt}(y - c) \ge \operatorname{wt}(e)$. Demek ki $d(y, c) \ge \operatorname{wt}(e) = d(y, D(y))$.

2\. madde için: @eq:lcod-syndrome-error gereğince $c + e$'nin sendromu $s(e)$'dir. Demek ki $D(c + e) = c + e - e(s(e))$'dir ve bu, ancak ve ancak $e = e(s(e))$ ise $c$'dir; bu da $e$'nin kendi yan kümesinin seçilmiş lideri olduğunu söyler.

3\. madde için $\operatorname{wt}(e) \le t$ olsun ve $e' \neq e$, $e$'nin yan kümesinde olsun. O zaman $e - e'$ sıfırdan farklı bir kod kelimesidir, dolayısıyla $d \le \operatorname{wt}(e - e') \le \operatorname{wt}(e) + \operatorname{wt}(e')$. Demek ki $\operatorname{wt}(e') \ge d - t \ge t + 1 > \operatorname{wt}(e)$'dir ve $e$, ağırlığı en küçük olan tek kelimedir. 2. madde ispatı tamamlar.
:::

::: lean thm:lcod-syndrome-decoding
:::

::: algorithm alg:lcod-syndrome-table (Lider tablosu)
Girdi: bir $[n, k]_q$ kodunun bir $H$ parite denetim matrisi. Çıktı: her $s$ sendromu için bir $e(s)$ lideri.

1. $q^{n-k}$ sendromun hepsini boş diye işaretleyin
2. hiçbir sendrom boş kalmayana kadar $w = 0, 1, 2, \dots$ için
3. | ağırlığı $w$ olan her $e$ kelimesi için
4. | | $s = H e^{\mathsf T}$'yi hesaplayın
5. | | $s$ boşsa $e(s) \leftarrow e$ olsun ve $s$'yi dolu diye işaretleyin
6. tabloyu döndürün
:::

::: lean alg:lcod-syndrome-table
:::

Kelimeler ağırlıklarının sırasıyla gelir, dolayısıyla sendromu $s$ olan ilk kelimenin ağırlığı kendi yan kümesinde en küçüktür. `examples/D5/linear` içinde bu, `SyndromeTable`'dır.

::: example ex:lcod-hamming-decode (Tabloyla Hamming kodu)
@eq:hamming-matrix için tabloda, $000$ sendromunun karşısında $0$, öteki yedi sendromun her birinin karşısında ise, sendromun sütunu olduğu konumda bir tek 1 içeren kelime vardır. $y = 0110111$ için sendrom, beşinci sütun olan $101$'dir, dolayısıyla $D(y) = 0110011$ olur (@fig:lcod-syndrome). Paketin testi, bir kod kelimesi ile bir tek hatadan oluşan $16 \cdot 7$ ikilinin hepsinin o kod kelimesine çözüldüğünü doğrular.
:::

::: figure fig:lcod-syndrome {fig=d5-lcod-syndrome width=1}
Hamming kodunda $y = 0110111$'in sendromla çözülmesi. Tablonun 8 satırı vardır, oysa kodun 16 kelimesi vardır.
:::

## Maliyet

Tablonun $q^{n-k}$ elemanı vardır, kod üzerinde bir arama ise $q^k$ kod kelimesini karşılaştırır. @ex:lcod-hamming-columns örneğindeki $[63, 57, 3]$ kodunun $2^{57} \approx 1.4 \cdot 10^{17}$ kod kelimesi ve $2^6 = 64$ liderlik bir tablosu vardır.

$1/2$ oranında iki sayı eşittir. Bir $[100, 50]$ kodu için ikisi de $2^{50} \approx 10^{15}$'tir ve iki yöntem de kullanışlı değildir.

::: pitfall pit:lcod-leader-error (Lider bir tahmindir)
Çözücü gerçek hatayı değil, uyan en hafif hatayı bulur. @ex:lcod-array örneğinde $11000$ ve $00101$ hatalarının sendromu aynıdır. Kanal bunlardan tabloda olmayanını yaparsa çözücü, uyarı vermeden yanlış bir kod kelimesi döndürür.
:::

::: check chk:lcod-syndrome
1. $11110$ ve $00111$'i @fig:lcod-cosets içindeki dizilimle çözün.
2. İkili bir $[23, 12, 7]$ kodu vardır (Bölüm 3). Bu kodun kaç yan kümesi vardır? Her yan küme liderinin ağırlığının en çok 3 olduğunu gösterin. $V_2(23, 3) = 2048$ eşitliğini kullanın.
3. $H$'nin satırlarının yerine, $B$ tersinir olmak üzere, $BH$'nin satırları konuyor. Sendrom nasıl değişir? Çözücü değişir mi?
:::
